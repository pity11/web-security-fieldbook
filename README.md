# Web Security Fieldbook

这是一个 Web 安全知识与研究仓库，重点记录数据流、解析差异、信任边界和漏洞组合，而不是收集 payload。

主题路线见 [`ROADMAP.md`](ROADMAP.md)。

## 内容结构

- [`fundamentals/`](fundamentals/)：HTTP、浏览器、认证与授权的底层模型。
- [`code-audit/`](code-audit/)：Python、PHP、JavaScript/TypeScript、Go、Java 的审计记录。
- [`case-studies/`](case-studies/)：经过脱敏的 CTF、靶场和本地复现。
- [`labs/`](labs/)：自建最小漏洞与修复实验。
- [`references/`](references/)：经过筛选的外部资料，不复制外部内容。
- [`templates/`](templates/)：统一实验和题解模板。

## 专题入口

- [`TOPICS.md`](TOPICS.md)：仓库已有专题与案例索引。
- [`fundamentals/`](fundamentals/)：已经提炼为机制的 Web/API 知识。
- [`case-studies/ctf/`](case-studies/ctf/)：近期 CTF Web 题解。
- [`case-studies/labs/`](case-studies/labs/)：完整靶场攻击链与失败分析。
- [`research/`](research/)：可继续转化为研究问题的交叉主题。

## 关注主线

1. HTTP、URL、代理、缓存和多组件解析差异。
2. 身份认证、对象授权、业务状态机和竞争条件。
3. 浏览器同源模型、CSP、CORS、XSS、XS-Leak 和 Admin Bot。
4. API、GraphQL、WebSocket 与现代框架边界。
5. 文件、模板、序列化、SSRF、命令执行及其组合链。
6. 从入口到 sink 的源码数据流，以及修复后的回归测试。

## 收录标准

每个案例至少回答：可控输入是什么、跨过哪些组件和信任边界、根因是什么、最小复现与失败条件是什么、如何观察、如何修复并验证。

仅用于 CTF、本地靶场或获得明确授权的环境。

## 仓库边界

- 本仓库保存知识模型、实验、源码审计、案例复盘和研究问题。
- 一个案例只有在能够复现、解释、修复和回归时，才算形成能力证据。
- 成熟到拥有独立代码、实验矩阵和发布节奏的项目，再建立单独仓库；本仓库只保留索引和研究总结。
