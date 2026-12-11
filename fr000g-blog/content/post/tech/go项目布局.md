---
title: "Go项目布局"
date: 2023-12-03T17:48:42+00:00
draft: false
tags: ["dev"]
description: "记录一些组织go项目的方法"
---

# Go项目布局

## 官方项目组织推荐

[官方项目地址](https://go.dev/doc/modules/layout)

在官方文档中，没有明确指出什么类型的组件应该被放置什么位置，只是做了一些比较基本的推荐

### Basic package

对于简单的包，使用单个文件封装即可

```text
project-root-directory/
├── go.mod
├── modname.go
└── modname_test.go
```

### Basic command

对于简单的可执行程序，如果程序不太复杂，也可以用单个的go文件来组织

```text
project-root-directory/
├── go.mod
├── auth.go
├── auth_test.go
├── client.go
└── main.go
```

### Package or command with supporting packages

稍微复杂一些的包或可执行程序，可以根据功能拆封成不同目录中。而且官方也推荐创建一个`internal`目录，防止一些开发者不希望暴露的内部方法暴露。

```text
project-root-directory/
├── internal/
│   ├── auth/
│   │   ├── auth.go
│   │   └── auth_test.go
│   └── hash/
│       ├── hash.go
│       └── hash_test.go
├── go.mod
├── modname.go
└── modname_test.go
```

### Multiple packages

如果一个模块由多个可导入的包组成，则每个包有自己的目录

```text
project-root-directory/
├── go.mod
├── modname.go
├── modname_test.go
├── auth/
│   ├── auth.go
│   ├── auth_test.go
│   └── token/
│       ├── token.go
│       └── token_test.go
├── hash/
│   └── hash.go
└── internal/
    └── trace/
        └── trace.go
```

有一个例子，就是net这个包的组织方式，所以导入的时候，可以使用如下方式导入

```go
import (
	"net/http"
	"net/rpc"
)
```

类似的，官方还提到了`Multiple commands` `Packages and commands in the same repository` `Server project`等多种布局，推荐阅读查看。

## 知名非官方项目规范

最近也看到了一个非官方的项目布局的[golang-standards/project-layout](https://github.com/golang-standards/project-layout)的repo，用于大型的复杂项目的文件组织和布局，这里面详细说明了各种组件应该用什么样的方式去组织。

这些建议，如果按照功能分类，可以按照一下来分：

### 应用程序目录

- **/cmd:** 包含项目的主要应用程序。
- **/internal:** 包含私有应用程序和库代码，不希望外部导入。
- **/pkg:** 包含对外公开的库代码。

### 服务应用程序目录

- **/api:** 包含 OpenAPI/Swagger 规范、JSON 模式文件等。

### Web 应用程序目录

- **/web:** 包含 Web 应用程序特定组件，如静态 Web 资产、服务器端模板和单页应用程序。

### 公共应用程序目录

- **/configs:** 配置文件模板或默认配置。
- **/init:** 系统初始化和进程管理器配置。
- **/scripts:** 执行构建、安装、分析等操作的脚本。
- **/build:** 打包和持续集成配置。
- **/deployments:** IaaS、PaaS、系统和容器编排部署配置和模板。

### 测试目录

- **/test:** 包含额外的外部测试应用程序和测试数据。

### 其他目录

- **/docs:** 设计和用户文档。
- **/tools:** 项目的支持工具。
- **/examples:** 应用程序和/或公共库的示例。
- **/third_party:** 外部辅助工具、分叉代码和其他第三方实用程序。
- **/githooks:** Git 钩子。
- **/assets:** 与存储库相关的其他资产（图片、标志等）。
- **/website:** 项目网站数据（如果没有使用 GitHub 页面）。

这个repo还着重强调了，千万不要用`/src`这种类型的目录，这样可能会导致和go本身的`src`目录混淆。

### 存在的问题

但是这个项目被go的官方人员用不太客气的语气锐评了了

> There are two problems with this GitHub repo:
>
> 1.  it claims to host Go standards and does not, in the sense that these are in no way official standards
> 2.  the project-layout standard it puts forth is far too complex and not a standard
>
> Regarding “why not tell us the standard Go project layout and we’ll update the doc?”, that only addresses point 2. If there really were standards, they would be in the main Go project doc tree. The standard for project layout would also be a lot shorter. I appreciate your trying to provide a useful resource, but calling it ‘golang-standards’ is claiming more than it is.
>
> But for the record, the minimal standard layout for an importable Go repo is really:
>
> - Put a LICENSE file in your root
> - Put a go.mod file in your root
> - Put Go code in your repo, in the root or organized into a directory tree as you see fit
>
> That’s it. That’s the “standard”.
>
> In particular:
>
> It is not required to put commands in cmd/. It is not required to put packages in pkg/. It is not required to put web stuff in web/. It is not required to put APIs in api/. It is not required to put web stuff in web/. It is not required to put configurations in configs/. It is not required to put systemd scripts in init/. It is not required to put shell scripts in scripts/. It is not required to put Docker files in build/package/. It is not required to put CI configs in build/ci/. It is not required to put deployment configs in deployments/. It is not required to put test support in test/. It is not required to put documentation in docs/. It is not required to put supporting tools in tools/. It is not required to put examples in examples/. It is not required to put third_party code in third_party/. It is not required to put git hooks in githooks/ It is not required to put static assets in assets/. It is not required to put website data in website/.
>
> The importable golang.org/x repos break every one of these “rules”.

这段话由[Russ Cox](https://github.com/rsc)在一个[issue](https://github.com/golang-standards/project-layout/issues/117)中提出，大致说了两个事情

1. 一个项目只要LICENSE，go.mod，还有go的源码就足够了，可以用目录组织go的源代码
2. 这个repo太鸡儿复杂了，不是官方推荐，也不是什么标准

看来go的开发者不太希望大家受到条条框框的限制，希望开发者们以一种灵活资源的方式去开发。
