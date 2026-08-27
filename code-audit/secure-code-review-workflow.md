---
tags: [Security, CodeAudit, SAST, SecureDevelopment]
---

# 源码审计与安全开发闭环

## 审计不是搜索危险函数

源码审计的稳定框架是：

```text
Source（外部输入） -> Transform（解析、校验、拼接） -> Sink（敏感操作）
                         + Guard（身份、授权、约束）
```

入口包括 HTTP、消息队列、文件、环境变量、数据库旧数据和云事件；敏感操作包括 SQL、命令、模板、文件、网络请求、反序列化、鉴权决策和凭据使用。

## 阅读顺序

1. 运行应用并识别框架、路由、认证中间件和配置入口；
2. 画出匿名用户、普通用户、管理员、内部服务和云角色之间的信任边界；
3. 从高价值 sink 反向追踪数据，同时从外部 source 正向追踪；
4. 检查 guard 是否在所有分支、入口和对象上成立；
5. 编写最小测试证明，而不是只提交静态猜测。

## 必查区域

- 路由和中间件顺序、默认开放端点；
- ORM/raw query、模板、子进程、文件系统、URL 请求；
- JWT/OAuth 回调、密码重置、会话轮换；
- 对象所有权、租户边界、管理员功能；
- 上传后的解析器、异步 worker、定时任务；
- debug、错误处理、日志脱敏、密钥加载；
- 依赖版本、构建脚本、CI 工作流和部署清单。

## 数据流工具的定位

CodeQL、Semgrep 等工具适合扩大覆盖面，但输出只是候选路径。仍需确认输入是否由攻击者控制、净化是否发生在正确语义层、sink 是否可达，以及权限和部署配置是否满足。针对项目编写查询通常比只运行默认规则更有价值。

## 从发现到闭环

每个发现至少包括：

1. 根因和受影响的信任边界；
2. 可重复的最小测试；
3. 可观察证据，例如状态、日志或响应；
4. 根因级修复；
5. 修复后的负向测试与回归测试；
6. 同类代码搜索。

测试应尽量进入项目的测试套件，而不是只保留 payload 文本。安全修复应缩小权限或消除危险解释，不能依赖黑名单。

## 可项目化方向

- 跨代理和框架的解析差异数据集；
- 面向业务状态机的 API 测试生成；
- IAM 与应用授权统一图分析；
- CI/CD 工作流权限和数据流检测；
- Agent 工具调用的 taint tracking 与策略验证。

## 验证标准

成熟的审计能力表现为：能在陌生项目中建立威胁模型、定位根因、编写测试并验证修复；进一步可形成查询规则、基准集、工具或可复现实验。

## References

- [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)
- [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/)
- [CodeQL data-flow analysis](https://codeql.github.com/docs/writing-codeql-queries/about-data-flow-analysis/)
- [GitHub CodeQL queries](https://docs.github.com/en/code-security/reference/code-scanning/codeql/codeql-queries)
