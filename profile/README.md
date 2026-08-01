# DDD-4-Go

<p align="center">
  <img alt="DDD4G Logo" src="./assets/logo-512.png" width="220">
</p>

<p align="center">
  <strong>面向 Go 的领域驱动设计（DDD）基础构件 —— 以清晰边界、显式契约和组合式接口承载 DDD / CQRS / Event Sourcing</strong>
</p>

<p align="center">
  <a href="https://github.com/ddd-4-go"><img alt="Status" src="https://img.shields.io/badge/Status-Bootstrapping-00ADD8?style=flat-square&logo=go"></a>
  <a href="https://github.com/ddd-4-java"><img alt="Java Counterpart" src="https://img.shields.io/badge/Counterpart-DDD4J-2563EB?style=flat-square&logo=openjdk"></a>
  <a href="https://github.com/ddd-4-rust"><img alt="Rust Counterpart" src="https://img.shields.io/badge/Counterpart-DDD4R-F97316?style=flat-square&logo=rust"></a>
  <a href="https://github.com/ddd-4-go/.github/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-Apache_2.0-green?style=flat-square"></a>
</p>

---

## 关于我们

**DDD-4-Go** 是 PartMe AI 开源生态中的 Go 语言 DDD 构件组织，目标是在保持 Go 简洁、显式和组合式风格的前提下，沉淀可复用的**领域驱动设计（DDD）/ CQRS / 事件溯源（Event Sourcing）**基础能力。

我们的核心理念是：

> **用小接口表达清晰的领域边界，用组合代替继承，让架构约束自然融入 Go 代码。**

### 设计原则

- **🐹 Idiomatic Go** — 小接口、显式依赖、组合优先，不照搬 Java 或 Rust 的类型结构
- **🏛️ 领域边界优先** — Entity / ValueObject / Aggregate / DomainEvent 保持职责清晰
- **🧩 可替换基础设施** — 仓储、事件总线、序列化和可观测能力通过接口组合
- **📐 多语言语义对齐** — 与 DDD4J、DDD4R 对齐核心概念，而非机械复制实现
- **🧪 测试友好** — 领域逻辑可脱离数据库、消息中间件和 Web 框架进行验证

---

## 当前状态

组织目前处于**初始化阶段**。截至当前，尚未发布 Go module、稳定版本或可供 `go get` 使用的公共构件仓库；请勿依赖尚未公开的包路径或版本号。

计划逐步覆盖以下方向：

| 方向 | 目标能力 |
|------|----------|
| 领域模型 | Entity、ValueObject、Aggregate、Specification |
| 领域事件 | DomainEvent、EventEnvelope、事件分发与回放 |
| CQRS | Command、Query、Handler、Projection |
| 持久化 | Repository、Unit of Work、SnapshotStore |
| 运行时适配 | HTTP / gRPC、数据库、消息系统与可观测性适配 |
| 示例 | 可运行的 DDD + CQRS + Event Sourcing 参考项目 |

---

## 架构方向

```mermaid
flowchart TB
    API["Interfaces<br/>HTTP · gRPC · CLI"] --> APP["Application<br/>Command · Query · Use Case"]
    APP --> DOMAIN["Domain<br/>Entity · Aggregate · Domain Event"]
    APP --> PORTS["Ports<br/>Repository · Event Store · Bus"]
    PORTS --> ADAPTERS["Adapters<br/>Database · Messaging · Observability"]
    DOMAIN -. "保持框架无关" .-> PORTS
```

---

## 开始关注

当前没有可复制的 `go get` 命令。你可以先查看组织公开仓库与后续公告：

```bash
gh repo list ddd-4-go --visibility public
```

- 组织主页：[github.com/ddd-4-go](https://github.com/ddd-4-go)
- Discussions：[github.com/orgs/ddd-4-go/discussions](https://github.com/orgs/ddd-4-go/discussions)

---

## 相关生态

| 组织 | 说明 |
|------|------|
| 🏛️ [ddd-4-java](https://github.com/ddd-4-java) | Java 版本，面向 JVM 生态的 DDD 工程化构件 |
| 🏛️ [ddd-4-rust](https://github.com/ddd-4-rust) | Rust 版本，强调强类型、所有权与异步能力 |
| 🧰 [easy-4-java](https://github.com/easy-4-java) | Java 业务工具与扩展生态 |
| 🧰 [easy-4-rust](https://github.com/easy-4-rust) | Rust 业务工具与扩展生态 |
| 🧠 [partme-ai](https://github.com/partme-ai) | PartMe AI 智能体与开发者生态 |

---

## 参与共建

欢迎围绕 Go 的 DDD API 设计、包边界、并发模型与持久化抽象发起讨论。正式代码仓库开放后，请遵循目标仓库的贡献指南、测试要求和兼容性策略。

> 重要设计决策建议先在 [Discussions](https://github.com/orgs/ddd-4-go/discussions) 发起 RFC。

---

## 联系我们

- Email: [partmeai@gmail.com](mailto:partmeai@gmail.com)
- GitHub: [github.com/ddd-4-go](https://github.com/ddd-4-go)

---

<div align="center">

**让 Go 的简洁成为领域建模的优势**

Made with ❤️ by PartMe AI Team

</div>
