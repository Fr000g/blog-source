---
title: "E2B 学习指南：从核心概念到 Firecracker 沙箱底层架构"
date: 2026-12-09T08:12:06+00:00
draft: false
tags: ["dev", "E2B"]
summary: "E2B 是一个开源的云端沙箱平台，专门为 AI Agent 提供安全的代码执行环境。本文结合 E2B 官方文档与开源运行时仓库 e2b-dev/runtime，按由浅入深的顺序全面介绍 E2B 的核心概念、状态持久化、模板系统、周边生态与 Firecracker 底层架构。"
mermaid: true
---

E2B 是一个开源的云端沙箱平台，专门为 AI Agent 提供安全的代码执行环境。它为每个 Agent 会话启动一台独立的 Linux 虚拟机，启动耗时在毫秒级别，并且支持随时暂停、恢复和克隆。

本文结合 [E2B 官方文档](https://docs.e2b.dev/) 与开源运行时仓库 [`e2b-dev/runtime`](https://github.com/e2b-dev/runtime)，按由浅入深的顺序介绍 E2B 的完整知识体系：

- **第一层：核心概念与快速上手** — 建立基本心智模型，用几行代码运行第一个沙箱。
- **第二层：核心能力与使用场景** — 掌握状态持久化、自定义模板、存储、网络、安全机制与典型场景。
- **第三层：周边组件与生态矩阵** — 理清官方 SDK、代码解释器、桌面沙箱、MCP Gateway 与框架集成。
- **第四层：底层项目架构剖析** — 深入控制面、数据面、Firecracker 快照恢复与核心请求链路。
- **第五层：部署形态与技术选型** — 对比云托管、单机自托管、私有云部署，以及与其他沙箱方案的差异。

---

## 为什么 AI Agent 需要专门的沙箱？

早期的 AI 应用只输出文本。现在的 AI Agent 需要编写代码、运行脚本、安装依赖包、读写文件，甚至操作浏览器和桌面软件。

AI 生成的代码属于不可信代码。模型可能产生幻觉，也可能受到提示词注入攻击。直接运行这些代码会带来严重的安全风险，但常见的运行环境各有短板：

- **直接在宿主机执行**：宿主机没有隔离边界。一段错误或恶意代码可以直接删除文件、读取环境变量或访问内网服务。
- **普通 Docker 容器**：容器与宿主机共享同一个 Linux 内核。当多租户并发运行任意不可信代码时，内核漏洞可能导致容器逃逸。此外，普通容器缺少原生的“内存加磁盘毫秒级暂停与克隆”能力。
- **传统云服务器**：虚拟机拥有独立内核，隔离性足够强。但传统云服务器冷启动需要几十秒，成本也高，难以按单次 Agent 会话动态创建和销毁。

E2B 结合了虚拟机的强隔离与容器的快启动。它基于 **Firecracker**（AWS 开源的轻量级虚拟化技术，用于运行极小的虚拟机，称为 **MicroVM**）构建每个沙箱。每个沙箱运行独立的 Linux 内核，启动却只需几百毫秒以内。

---

## 第一层：核心概念与快速上手

### 1.1 三个核心概念

E2B 对外暴露的模型非常简洁，核心由三个概念组成：

- **沙箱（Sandbox）**：E2B 按需创建的独立 Linux MicroVM。每个沙箱拥有独立的文件系统、Shell、网络和进程空间。
- **模板（Template）**：沙箱启动时的初始环境定义。开发者可以基于 Docker 镜像和自定义步骤构建模板。E2B 会把模板预先启动并保存为快照，后续沙箱直接从该快照启动。
- **持久化（Persistence）**：跨轮次保留沙箱状态的能力。开发者可以暂停沙箱以保存内存和磁盘，也可以创建可复用的快照，或者挂载独立于沙箱生命周期的持久卷。

你可以把沙箱理解成一台云端 Linux 笔记本电脑。你可以瞬间打开它，随时合上盖子让它休眠，休眠期间不产生计算费用，需要时再瞬间唤醒并接着之前的状态继续运行。

### 1.2 用几行代码运行第一个沙箱

在 [E2B Console](https://console.e2b.dev/?tab=keys) 创建 API Key 并设置环境变量 `E2B_API_KEY` 后，就可以用 Python 或 JavaScript/TypeScript SDK 启动沙箱。

下面的 Python 示例创建一个基础沙箱，执行一条 Shell 命令，并读写文件：

```python
# pip install e2b
from e2b import Sandbox

with Sandbox.create() as sandbox:  # SDK 自动读取环境变量 E2B_API_KEY
    result = sandbox.commands.run('echo "Hello from E2B Sandbox!"')
    print(result.stdout)

    sandbox.files.write("/home/user/hello.txt", "Agent was here")
    content = sandbox.files.read("/home/user/hello.txt")
    print(content)
```

如果你的任务是让大模型分多轮执行代码，并且需要在多次调用之间保留变量，可以使用上层封装的 **Code Interpreter SDK**：

```python
# pip install e2b-code-interpreter
from e2b_code_interpreter import Sandbox

with Sandbox.create() as sandbox:
    sandbox.run_code("x = 40")
    execution = sandbox.run_code("x += 2; x")
    print(execution.text)  # 输出 42，跨调用保留变量 x
```

基础 SDK 负责沙箱生命周期、Shell 命令和文件操作。Code Interpreter SDK 在此基础上增加了 `run_code()` 接口，支持有状态代码执行和图表结果提取。

---

## 第二层：核心能力与典型使用场景

在生产环境中使用 E2B 时，开发者最常关心四个问题：如何管理长会话状态、如何预装自定义依赖、如何管控存储与网络，以及如何安全使用外部密钥。

### 2.1 沙箱生命周期与状态持久化

每个沙箱默认存活 5 分钟。开发者可以调用 `set_timeout()` 延长存活时间（Hobby 计划最长 1 小时，Pro 计划最长 24 小时），也可以调用 `kill()` 永久销毁沙箱。

针对多轮对话和长耗时任务，E2B 提供了四种状态持久化机制。它们的状态流转关系如下：

```mermaid
stateDiagram-v2
    [*] --> Running: create() 恢复模板快照
    Running --> Paused: pause() 或超时 auto-pause
    Paused --> Running: resume() / connect() / 流量自动唤醒
    Running --> Running: snapshot() 生成可复用快照
    Running --> Running: fork() 克隆出多个新沙箱
    Running --> [*]: kill() 永久销毁
    Paused --> [*]: kill() 或保留期到期
```

下表对比了这四种机制的适用边界：

| 机制                              | 保存内容                | 对原沙箱的影响           | 衍生关系                  | 典型场景                                                                       |
|-----------------------------------|-------------------------|--------------------------|---------------------------|--------------------------------------------------------------------------------|
| **暂停与恢复（Pause / Resume）**  | 内存 + 磁盘             | 原沙箱暂停并停止计费     | 一对一                    | 多轮对话 Agent 挂起与续跑；配合自动唤醒（Auto-Resume），外部请求到达时透明恢复 |
| **仅磁盘暂停（Filesystem-only）** | 仅磁盘                  | 原沙箱暂停，恢复时冷启动 | 一对一                    | 只需保留文件、不需保留运行中进程内存的场景，快照体积更小                       |
| **快照（Snapshot）**              | 内存 + 磁盘（或仅磁盘） | 短暂暂停后继续运行       | 一对多                    | 保存可复用的状态节点，用于回滚或多次从同一状态拉起新沙箱                       |
| **分叉克隆（Fork）**              | 在线快照后派生          | 短暂暂停后继续运行       | 一对多（单次最多 100 个） | 编码 Agent 并行尝试多种修复方案，或强化学习并行探索                            |

> [!NOTE]
> 执行 `snapshot()` 或 `fork()` 时，E2B 会先短暂暂停原沙箱，再恢复原沙箱运行。这个过程会断开 WebSocket、PTY 终端和命令流等活跃长连接，客户端需要处理重连。此外，无论一次 `fork()` 派生多少个新沙箱，E2B 都只对原沙箱拍摄一次快照。

### 2.2 自定义模板（Template）

每次启动沙箱都临时安装依赖会显著拖慢响应速度。E2B 的模板系统允许开发者把依赖提前打包进沙箱镜像。

开发者可以通过 SDK 或 CLI 定义模板。模板可以基于任意 Docker 镜像（支持私有镜像仓库），也可以继承官方模板（例如 `code-interpreter-v1` 或 `desktop`）。构建流程支持分层缓存，每一条构建步骤都会独立计算哈希值；当你只修改最后一步时，E2B 会直接复用前面步骤的缓存层。

模板支持以下运维能力：

- **启动与就绪命令**：配置 `start` 命令和 `ready` 探测命令，确保沙箱创建完成时目标服务已经就绪。
- **别名与标签**：为模板分配稳定的 Alias（别名）和 Tags（标签），方便版本管理与灰度切换。
- **弹性规格（Resizable Templates）**：在构建时声明 `maxCpuCount` 和 `maxMemoryMB`，在启动或恢复沙箱时按需指定实际使用的 CPU 和内存大小。

### 2.3 存储、网络与安全治理

#### 存储

E2B 提供三层存储能力。沙箱内部自带本地文件系统，支持文件上传、下载、目录操作以及目录变更监听（`WatchDir`）。如果数据需要跨越多个沙箱会话持久保存，开发者可以创建<strong>持久卷（Volume）</strong>并挂载到不同沙箱。此外，沙箱也支持挂载外部云对象存储桶（如 S3 或 GCS）。

#### 网络

每个运行中的沙箱都会获得一个独立域名，格式为 `https://<port>-<sandboxID>.<domain>`。外部请求可以通过这个地址访问沙箱内任意监听端口。默认情况下，E2B 还会把沙箱内仅监听 `localhost` 的服务自动转发出来，开发者也可以显式关闭该转发。如果不想公开暴露端口，可以关闭公网流量（`allowPublicTraffic: false`），改用访问令牌鉴权。

在出站方向，E2B 为每个沙箱配置独立的 `nftables` 防火墙，并支持基于 TLS SNI 和 HTTP Host 的域名白名单与黑名单。同时，E2B 默认阻止沙箱访问宿主机内网地址、链路本地地址（Link-local）以及云厂商元数据服务（如 `169.254.169.254`），防止不可信代码通过 SSRF 窃取云凭证。

#### 密钥与工作负载身份

直接把 API Key 塞进环境变量存在泄露风险。一旦沙箱内的代码被诱导打印环境变量，密钥就会暴露。E2B 提供了两套机制来解决这个问题：

- **密钥（Secrets）**：控制面只接受写入和更新，任何读取接口都不会返回密钥明文，日志和链路追踪也不记录密钥值。开发者只需在网络规则中引用密钥名称，当沙箱向指定域名发起请求时，宿主机侧的出站代理（Egress Proxy）会自动把密钥注入请求头。沙箱内的代码可以使用该服务，但永远接触不到密钥明文。
- **工作负载身份（Workload Identity）**：基于 OIDC 与 SPIFFE 标准，E2B 可以为沙箱签发短生命周期的 `JWT-SVID` 身份令牌。每个令牌绑定特定的验证方（Audience，例如 `sts.amazonaws.com`）。沙箱用这个短时令牌向 AWS STS 等云服务换取临时 IAM 凭证，从而避免长期静态密钥。

### 2.4 五大典型使用场景

1. **AI 代码解释器与数据分析**：用户上传 CSV 或 Excel 文件，大模型编写 Python 代码完成数据清洗、建模分析并输出图表。
2. **自主编程 Agent（Coding Agents）**：Agent 在沙箱中克隆代码仓库、修改源码、运行测试并提交 PR，或者在 GitHub Actions 中执行自动化测试与代码评审。
3. **桌面操作（Computer Use）**：在带图形界面的 Linux 桌面沙箱中，多模态模型通过截屏、点击鼠标、输入文本来操作浏览器和办公软件。
4. **强化学习与并行评测（RL Rollouts & Evals）**：高并发启动大量隔离环境，或利用 `fork()` 从同一个中间状态瞬间分叉出数十个分支进行并行试错。
5. **AI 应用实时构建与预览**：Agent 在沙箱中生成 Next.js、Vite 或 Expo 应用并启动开发服务器，产品前端直接通过沙箱公网 URL 嵌入预览页面。

---

## 第三层：周边组件与生态矩阵

E2B 围绕核心运行时构建了一套完整的官方组件和生态集成。下表汇总了主要仓库和工具的定位：

| 组件 / 仓库                    | 定位                         | 核心能力                                                                                                                                     |
|--------------------------------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **`e2b-dev/E2B`**              | 官方 SDK 与 CLI 主仓库       | 包含 `e2b`、`@e2b/code-interpreter`、`@e2b/desktop` 的 Python / JS SDK，以及 `e2b` CLI                                                       |
| **`e2b-dev/runtime`**          | 后端核心运行时（原 `infra`） | Apache-2.0 开源 Go 仓库，包含控制面 API、宿主机调度器、边缘代理、VM 内守护进程与单机 Embed 包                                                |
| **`e2b-dev/code-interpreter`** | 代码解释器模板               | 预装 Jupyter Server、FastAPI、多语言内核（Python/JS/TS/R/Java/Bash）与图表提取库 `e2b-charts`                                                |
| **`e2b-dev/desktop`**          | 桌面沙箱模板                 | 预装 Ubuntu 22.04、XFCE 桌面、Xvfb 虚拟显示、noVNC（6080 端口实时画面流）与 `xdotool`/`scrot`                                                |
| **MCP Gateway**                | 沙箱内工具网关               | 运行在沙箱内（`http://localhost:50005/mcp`），统一接入 Docker MCP Catalog 的 200+ MCP 工具及自定义 MCP 服务                                  |
| **`e2b-dev/dashboard`**        | Web 管理控制台               | 基于 Next.js 构建的管理界面，用于查看沙箱、模板和 API Key，单机 Embed 版默认内置                                                             |
| **`e2b-dev/fragments`**        | AI 应用生成参考模板          | 开源 Next.js 项目，展示如何让 AI 生成代码并在 E2B 沙箱中实时运行预览                                                                         |
| **Agent 框架适配器**           | 第三方框架集成               | 官方支持 OpenAI Agents SDK、Claude SDK（`claude-toolsets`）、LangChain（`langchain-e2b`）、Google ADK（`e2b-adk-plugin`）、Strands Agents 等 |

### 理解上层产品的共同本质

Code Interpreter 和 Desktop 并不是独立于沙箱之外的另一套虚拟化系统。它们都是**标准沙箱 + 专用模板 + 配套 SDK** 的组合：

- **Code Interpreter** 在标准 Linux MicroVM 中预装了 Jupyter Server 和 FastAPI 服务。SDK 调用 `run_code()` 时，请求直达该服务并交由对应语言的 Jupyter Kernel 执行，从而实现变量持久化与图表结构化返回。
- **Desktop Sandbox** 在标准 Linux MicroVM 中运行 Xvfb 虚拟显示器和 XFCE 桌面，通过 `x11vnc` 和 `noVNC` 在 6080 端口输出实时桌面流。SDK 的 `screenshot()`、`left_click()`、`launch()` 等接口底层调用 `scrot` 和 `xdotool` 来驱动界面交互。
- **MCP Gateway**（MCP 即 Model Context Protocol，连接 AI 模型与外部工具的开放协议）则把 200 多个工具服务器封装在沙箱内部，让运行在沙箱里的 Agent（如 Claude Code）可以通过统一接口调用 Browserbase、Exa、GitHub、Notion、Stripe 等外部能力。

---

## 第四层：E2B Runtime 底层项目架构剖析

理解了上层用法与生态后，我们来看开源后端仓库 `e2b-dev/runtime` 的内部设计。这一层回答一个核心工程问题：**E2B 如何在保持虚拟机强隔离的同时，实现毫秒级启动与大规模并发？**

### 4.1 两条核心设计原则

E2B 的整个后端架构围绕两条原则展开。

**第一条原则：创建沙箱本质上是恢复快照。** 传统虚拟机冷启动需要依次初始化内核和系统服务，耗时数秒。E2B 在构建模板时，就把启动完成后的 VM 完整保存为快照（包含内存文件 `memfile`、根文件系统 `rootfs.ext4` 和机器状态 `snapfile`）。创建新沙箱时，宿主机直接恢复这份快照，完全跳过冷启动。

为了避免恢复快照时读取整个内存和磁盘文件，E2B 使用了两项 Linux 底层机制：

- **内存按需加载（`userfaultfd`）**：`userfaultfd` 是 Linux 内核提供的用户态缺页处理机制。恢复 MicroVM 时，宿主机不预先加载整个内存文件。只有当沙箱内程序真正访问某一页内存并触发缺页异常时，宿主机才按需读取该页数据。同时，模板构建的 `optimize` 阶段会记录启动过程访问过的热点内存页，供后续启动时提前预取。
- **根文件系统写时复制（Copy-on-Write，通过 NBD 实现）**：NBD（Network Block Device）允许用户态程序向内核虚拟出一块磁盘设备。模板的 `rootfs.ext4` 保持只读，供同一宿主机上的多个沙箱共享。宿主机通过进程内的用户态 NBD 服务器，为每个沙箱挂载一层独立的写时复制（CoW）缓存。沙箱的所有写入都落入这层私有缓存，暂停时只需导出发生变化的脏块即可。

**第二条原则：控制面与数据面严格分离。** 控制面负责“决定沙箱跑在哪台宿主机”以及“记录沙箱状态”。数据面负责“在宿主机上实际运行和管理 Firecracker 进程”。当用户通过公网 URL 访问沙箱，或者 SDK 调用沙箱内服务执行代码时，流量由边缘代理直接转发给目标宿主机，完全不经过控制面 API。

### 4.2 全局架构与五大核心服务

```mermaid
flowchart TB
    subgraph clients["客户端层"]
        SDK["SDK / CLI"]
        Browser["Browser / HTTP 客户端"]
    end

    LB["Load Balancer / TLS 终结"]

    subgraph controlplane["控制面 (API 节点池)"]
        API["API Service (REST :80, gRPC :5009)"]
        CP["client-proxy (:3002)"]
    end

    subgraph datastores["状态与存储层"]
        PG[("PostgreSQL: 团队/模板/快照元数据")]
        RD[("Redis: 运行态/路由表/限流/幂等")]
        CH[("ClickHouse: 指标/事件/日志")]
        OS[("Object Storage GCS/S3: 模板与快照产物")]
    end

    subgraph sandboxnode["沙箱宿主机 (每台宿主机运行一个 Orchestrator)"]
        ORCH["orchestrator (gRPC :5008, proxy :5007)"]
        subgraph vm["Firecracker MicroVM (每沙箱独立隔离)"]
            ENVD["envd 守护进程 (:49983)"]
            USERPROC["用户进程 / Jupyter / 桌面 / MCP"]
        end
    end

    subgraph buildnode["构建宿主机"]
        TM["template-manager (orchestrator 构建角色)"]
    end

    SDK -->|REST| LB --> API
    Browser -->|"port-sandboxid.domain"| LB --> CP
    API -->|"gRPC Create/Pause/Delete"| ORCH
    API -->|"gRPC TemplateCreate"| TM
    CP -->|"查询 sandbox 到宿主机路由"| RD
    CP -->|"转发流量 :5007"| ORCH
    CP -.->|"缓存未命中时触发 gRPC Auto-Resume"| API
    ORCH --> ENVD --> USERPROC
    API --> PG & RD & CH
    ORCH --> OS & CH
    TM --> OS
```

整个运行时由 Go 语言编写，拆分为五个职责清晰的核心服务：

| 服务                 | 代码目录                | 运行位置               | 核心职责                                                                                                                                                    |
|----------------------|-------------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **API**              | `packages/api`          | 控制面节点             | 对外提供 REST API（Gin + OpenAPI 代码生成）。负责鉴权、限流、请求幂等（`Idempotency-Key`）、Best-of-K 调度选址和生命周期编排                                |
| **Orchestrator**     | `packages/orchestrator` | 每台沙箱宿主机（root） | 驱动 Firecracker MicroVM；管理 cgroup 资源配额、网络命名空间与防火墙（nftables）、UFFD 内存服务、NBD 磁盘层、本地/P2P 模板缓存，并运行节点级代理（`:5007`） |
| **Template Manager** | `packages/orchestrator` | 构建宿主机             | 与 Orchestrator 共用同一份二进制，以构建角色运行。拉取基础镜像、注入 `envd`、在真实 MicroVM 中分层执行构建步骤、采集热点内存页并上传产物                    |
| **Client Proxy**     | `packages/client-proxy` | 控制面边缘             | 无状态边缘路由（`:3002`）。解析 `https://<port>-<sandboxID>.<domain>`，查 Redis 路由表转发请求；命中暂停态沙箱时自动触发唤醒                                |
| **Envd**             | `packages/envd`         | 每个 MicroVM 内部      | 随系统极早启动的轻量守护进程（`:49983`，Connect RPC + REST）。提供进程/PTY 管理、文件系统操作、目录监听和 `localhost` 端口转发                              |

> [!TIP]
> **`envd` 支持同 PID 热升级**：当一个暂停很久的沙箱被恢复时，宿主机 Orchestrator 可以通过内部接口 `POST /upgrade` 将新版 `envd` 二进制推送进虚拟机。旧版 `envd` 会把当前进程表、stdio/PTY 文件描述符、文件监听器和环境变量写入内存文件系统（`tmpfs`），然后调用 `syscall.Exec` 以相同的 PID 原地替换为新版进程。整个过程不会中断沙箱内正在运行的用户任务。

### 4.3 四大存储引擎的职责分工

E2B 把不同特征的数据拆给了四套专用存储系统：

- **PostgreSQL**：控制面的持久化数据源，存储团队、API Key、配额、模板、构建记录、快照元数据和持久卷记录。项目使用 `goose` 管理迁移，用 `sqlc` 生成类型安全的 SQL 代码。
- **Redis**：运行时热状态存储，保存当前运行中的沙箱记录、路由目录（`sandbox:routing:{sandboxID}`）、分布式限流预算、幂等锁以及节点间 P2P 拉取模板分片的注册信息。
- **ClickHouse**：时序与分析数据库，接收 OpenTelemetry 指标、沙箱生命周期事件（`sandbox_events`）、宿主机 cgroup 统计（`sandbox_host_stats`）以及可选的沙箱日志。
- **对象存储（GCS / S3 / 本地存储）**：按 `buildID` 存放模板和快照产物，包括 `memfile`、`rootfs.ext4`、`snapfile`、`metadata.json` 以及 `.header` 差分索引文件。**模板和暂停后的沙箱快照采用完全相同的产物结构**，快照只是记录了相对于父模板的差分层（Diff Chain）。因此，新建沙箱、恢复暂停沙箱和 Fork 沙箱在底层共用同一条极速启动路径。

### 4.4 三条核心执行链路

#### 链路一：创建沙箱

```mermaid
sequenceDiagram
    autonumber
    participant C as SDK / CLI
    participant API as Control Plane API
    participant R as Redis
    participant O as Orchestrator (宿主机)
    participant FC as Firecracker MicroVM
    participant E as envd (VM 内)

    C->>API: POST /sandboxes (templateID)
    API->>API: 鉴权、解析模板别名、签发 envd 访问令牌
    API->>API: Best-of-K 调度算法选出目标宿主机
    API->>O: gRPC SandboxService.Create(SandboxConfig)
    O->>O: 拉取模板 (本地缓存 / NFS / P2P / 对象存储)
    O->>O: 分配网络 Slot + 挂载 NBD 盘 + 启动 UFFD 服务
    O->>FC: 加载快照并恢复 MicroVM
    O->>E: POST /init (下发环境变量、令牌、CPU 核数)
    E-->>O: 204 No Content (就绪)
    O->>R: 写入路由记录 sandbox:routing:{id}
    O-->>API: Create OK
    API->>R: 记录运行中沙箱
    API-->>C: 201 Created (sandboxID, domain, envdAccessToken)
```

API 会等待 `envd` 完成 `/init` 初始化后才向客户端返回 `201`。因此，SDK 拿到响应的那一刻，沙箱就已经完全可用。

#### 链路二：公网流量访问与自动唤醒

```mermaid
sequenceDiagram
    autonumber
    participant U as Client / Browser
    participant CP as client-proxy (:3002)
    participant R as Redis 路由表
    participant API as Control Plane API
    participant OP as Orchestrator Proxy (:5007)
    participant VM as VM 内服务 / envd

    U->>CP: https://3000-sbx123.e2b.app
    CP->>CP: 解析 Host 得 port=3000, sandboxID=sbx123
    CP->>R: 查询 sandbox:routing:sbx123
    alt 沙箱运行中 (命中缓存)
        R-->>CP: 返回目标宿主机 IP
    else 沙箱已暂停 (缓存未命中)
        CP->>API: gRPC ResumeSandbox (并发请求合并为同一次唤醒)
        API-->>CP: 唤醒完成，返回新的宿主机 IP
    end
    CP->>OP: 转发至 http://nodeIP:5007
    OP->>OP: 校验访问令牌与路由策略
    OP->>VM: 经由 veth/tap 转发至 http://slotIP:3000
    VM-->>U: 返回 HTTP / WebSocket 响应
```

如果多个并发请求同时到达一个已暂停的沙箱，`client-proxy` 会把这些请求合并到同一次唤醒流程（Resume Flight）中，避免重复触发恢复。

#### 链路三：暂停与恢复的差分优化

暂停沙箱时，Orchestrator 先探测 `envd` 的健康状态，避免对无响应的虚拟机做破坏性快照。随后，Orchestrator 冻结工作负载 cgroup，让 Firecracker 暂停并拍摄快照，再通过脏页追踪和 NBD 写时复制层导出内存与磁盘的变更差分（支持将磁盘差分打包移到后台异步执行，以降低暂停延迟）。快照先保存在宿主机本地缓存中，再异步上传至对象存储；同时 Orchestrator 删除 Redis 中的路由记录。

恢复沙箱时，调度器**优先选择原宿主机**。只要原宿主机的本地缓存尚未过期，恢复过程不需要读取对象存储，从而实现极低延迟的热唤醒。如果原宿主机容量不足，调度器会把沙箱分配到其他宿主机，并从对象存储或通过节点间 P2P 拉取差分块完成恢复。

---

## 第五层：部署形态与技术选型

### 5.1 三种部署形态

E2B 用同一套开源代码支持三种部署方式，覆盖从个人测试到企业合规的全部需求：

| 部署形态            | 适合人群                         | 核心特点                                                                                                                                                                |
|---------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **E2B Cloud**       | 个人开发者、初创团队             | 官方全托管，注册即得 \$100 免费额度，零运维成本                                                                                                                         |
| **E2B Embed**       | 本地开发、小规模自托管、源码学习 | Apache-2.0 开源单机包。在任意支持 KVM 的 Linux 机器上执行 `docker compose up -d`，即可启动完整 Firecracker 运行时与 Web 控制台（同时提供 Terraform 与 Kubernetes 清单） |
| **Enterprise BYOC** | 金融、医疗及合规要求严格的企业   | 部署在客户自己的 AWS、GCP 或 Azure VPC 内。模板、快照与业务日志全部留在客户内网，支持 SOC 2 Type II 与 HIPAA                                                            |

### 5.2 主流 Agent 沙箱方案对比

| 对比维度         | **E2B**                                                 | **普通 Docker 容器**                       | **gVisor 类方案（如 Modal 等）**     |
|------------------|---------------------------------------------------------|--------------------------------------------|--------------------------------------|
| **隔离层级**     | 硬件虚拟化（Firecracker MicroVM，独立内核）             | 操作系统命名空间隔离（共享宿主机内核）     | 用户态内核拦截系统调用               |
| **启动速度**     | 毫秒级（快照恢复 + 内存按需加载）                       | 百毫秒级（冷启动进程）                     | 亚秒级至秒级                         |
| **状态持久化**   | 原生支持内存+磁盘暂停/恢复、快照与 Fork                 | 较弱（通常仅保留磁盘卷，内存快照落地复杂） | 视平台而定（偏无状态函数或容器模型） |
| **开源与可控性** | 运行时全栈 Apache-2.0 开源，支持单机 Embed 与 BYOC      | 完全开源                                   | 平台调度层多为闭源托管               |
| **最适合场景**   | 通用 AI Agent 沙箱、Coding Agent、桌面操控、RL 并行分支 | 内部可信代码、传统微服务部署               | GPU 推理、Serverless Python 批处理   |

---

## 总结与后续实践建议

E2B 的核心价值体现在两层抽象的统一。对上层开发者而言，它把复杂的虚拟化底层封装成了 `create()`、`run_code()`、`pause()`、`fork()` 等极简接口，并通过 Code Interpreter、Desktop 和 MCP Gateway 覆盖了常见 Agent 场景。对底层基础设施而言，它用“快照恢复 + `userfaultfd` 惰性内存 + NBD 写时复制 + 控制面/数据面分离”同时实现了强安全隔离与毫秒级弹性。

如果你希望继续动手实践，可以按以下三步推进：

1. **跑通最小示例**：阅读 [E2B Quickstart](https://docs.e2b.dev/quickstart)，并在 [e2b-cookbook](https://github.com/e2b-dev/e2b-cookbook) 中选一个你常用大模型的集成案例跑一遍。
2. **构建自定义模板**：基于 `code-interpreter-v1` 或 `desktop` 添加自己的依赖包，体验分层构建缓存与版本别名。
3. **本地精读源码**：在带 KVM 的 Linux 机器上用 [E2B Embed](https://github.com/e2b-dev/runtime/tree/main/embed) 拉起完整栈，对照 [`e2b-dev/runtime/docs/ARCHITECTURE.md`](https://github.com/e2b-dev/runtime/blob/main/docs/ARCHITECTURE.md) 阅读 `packages/orchestrator` 和 `packages/envd` 的实现。
