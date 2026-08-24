# Long-Term Web Security Roadmap

这是一份能力地图，不是课程表。不同主线可以并行；是否继续深入由证据门槛决定，而不是学习天数、视频时长或题目数量。

## 能力证据等级

| 等级 | 含义 | 最低证据 |
|---|---|---|
| L1 理解 | 能脱离原文解释原理、前提和边界 | 一篇机制笔记和失败条件 |
| L2 复现 | 能在授权环境复现 | 最小环境、请求/脚本和证据 |
| L3 独立 | 面对同类陌生目标能独立分析 | 不依赖题解的案例、根因和修复 |
| L4 迁移/研究 | 能发现变体、设计检测或评价方法 | 新变体、工具/规则、对照实验或负结果 |

核心主题至少达到 L3；形成公开研究或独立项目的主题需要进入 L4。

## 主线 A：Web 与浏览器基础模型

### 必须形成的知识

- DNS、TCP、TLS、HTTP/1.1、HTTP/2/3 的请求路径。
- URL 解析、编码、规范化、重定向和相对路径。
- Cookie、Session、缓存、代理、CDN 和负载均衡。
- Origin、Site、SOP、CORS、CSP、SameSite、iframe 与 `postMessage`。
- 浏览器 DOM、HTML Parser、存储、Service Worker 和 Admin Bot。

### L3 证据

- 画出一次浏览器请求经过 DNS、TLS、代理、应用和存储的完整链路。
- 构建双代理实验，展示两个组件对同一请求的不同解释。
- 自建浏览器实验说明 XSS、CSRF、CORS、CSP 各自保护和不保护什么。

## 主线 B：服务端漏洞与安全编码

保留 SQL 注入、命令注入、路径穿越、文件上传、SSRF、SSTI、XXE 和反序列化，但不以同质 payload 数量衡量进度。

每类漏洞都应完成：

1. Source → Transform → Sink 数据流。
2. 至少一个真实框架实现。
3. 一个错误修复及其绕过。
4. 正确修复、攻击回归和正常业务测试。
5. 适用范围、失败条件与检测信号。

## 主线 C：身份、授权与业务逻辑

这是从 CTF Web 走向真实应用安全和 Agent 权限研究的核心主线。

- Authentication、Authorization、Accounting。
- Session、CSRF、JWT 生命周期与密钥管理。
- OAuth 2.0 Authorization Code + PKCE、OIDC、state、nonce、issuer、audience。
- BOLA/IDOR、BFLA、属性级越权、Mass Assignment、多租户隔离。
- 状态机、步骤跳过、重复使用、配额、竞态和 TOCTOU。
- Webhook 签名、重放和第三方 API 不可信返回值。

### 实践项目

`tenant-task-api`：包含普通用户、租户管理员和平台管理员，故意植入并修复对象级、功能级、属性级和状态机漏洞。成熟后可独立成仓库。

## 主线 D：API 与现代架构

- OpenAPI/Swagger 资产建模和自动化测试。
- REST 对象、字段和功能授权。
- GraphQL Resolver 权限、字段暴露、批量与复杂度。
- WebSocket 握手、Origin、消息级鉴权和重放。
- 反向代理、HTTP Desync/Request Smuggling。
- Cache Poisoning、Cache Deception、Host Header 与路由型 SSRF。
- 微服务身份传播、内部 API、服务端代查和跨服务信任。

### 实践项目

`protocol-differential-lab`：组合代理和后端，保存不同解析器的观察结果、利用条件、补丁与回归测试。

## 主线 E：源码审计与程序分析

### 语言角色

- Python：能够编写服务、测试、PoC 和自动化工具。
- JavaScript/TypeScript：能够分析 Node、浏览器和现代全栈框架。
- Go：能够阅读 `net/http`、Gin 和云原生工具。
- Java/Spring：能够追踪企业 API 的 Controller → Service → Repository 数据流。
- PHP：保留现有优势，转向框架、组件链和修复验证。

### 方法

- 路由、数据绑定、身份产生、权限检查和外部调用图。
- Source、Sink、Sanitizer、数据流、控制流和 fail-open。
- Semgrep pattern/taint 规则、正反例和回归测试。
- 依赖版本、补丁差异、CVE 根因和变体分析。

### L4 证据

- 为真实项目提交一个可验证问题、修复或高质量安全测试。
- 编写一条有正反例数据集的 Semgrep/CodeQL 规则。
- 比较人工审计与工具结果，报告误报和遗漏。

## 主线 F：现代浏览器与 Agent Web 安全

- DOM XSS、DOM Clobbering、Prototype Pollution。
- XS-Leak、CSS Injection、跨窗口通信和导航控制。
- 浏览器扩展、自动化浏览器和 Admin Bot。
- Web Agent 的环境注入、页面内容不可信、危险动作确认和跨站身份边界。

### 实践项目

`browser-agent-security-lab`：在隔离站点与浏览器 Agent 之间构造间接注入、跨站动作和防护对照；独立实现与本仓库分开维护。

## 主线 G：研究与公开输出

每个成熟主题应产生以下一种或多种输出：

- 原理文章和攻击面地图。
- 可运行最小 Lab。
- 源码审计报告、补丁和测试。
- 自动化验证脚本或静态分析规则。
- 对照实验、负结果和局限分析。
- CTF 官方题源码的独立复盘与变体。

## 里程碑门槛

### M1：从传统 CTF 到完整漏洞闭环

至少五类漏洞具备原理、复现、错误修复、正确修复和回归测试。

### M2：现代身份与 API 安全

完成多租户 API、权限矩阵、OAuth/OIDC 最小实验和业务状态机测试。

### M3：协议、浏览器和多组件差异

完成代理解析、缓存或浏览器安全中的至少两个可重复实验。

### M4：独立源码审计

对陌生中型项目完成入口图、数据流、一个深度功能审计及工具规则验证。

### M5：研究能力

能够提出窄研究问题，建立基线、指标和实验矩阵，并公开可复现结果与局限。

## 维护规则

- 不按日期建立 `Day 1/Day 2` 文件。
- 不把链接、工具输出或 AI 生成内容直接视为学习成果。
- 失败实验和不成立的假设也要记录。
- 外部资料更新时修改引用，不复制整套上游知识库。
- 每个季度或完成一个大型主题后，重新评估能力证据和下一项研究问题。
