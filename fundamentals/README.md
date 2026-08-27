# Fundamentals

按问题积累：HTTP 与 URL、代理和缓存、浏览器安全模型、认证、授权、业务逻辑、API 与实时协议。

## 已整理笔记

| 主题 | 笔记 | 内容 |
|---|---|---|
| HTTP 路由与枚举 | [Host、hosts 与 ffuf](http-host-and-ffuf.md) | 响应基线、虚拟主机、SNI 和目录扫描差异 |
| 服务端与 API 漏洞 | [Web 与 API 常见漏洞原理](web-api-vulnerability-principles.md) | 输入、消费者、信任边界与漏洞组合 |
| 身份系统 | [身份认证、JWT 与 OAuth 安全](identity-jwt-oauth-security.md) | Token 验证、OAuth/OIDC 绑定和会话安全 |
| 解释器边界 | [不安全反序列化与解释器边界](unsafe-deserialization-boundaries.md) | pickle、PHAR、JNDI、XML/XSLT、原型污染和参数注入 |
| 浏览器边界 | [浏览器安全模型](browser-security-model.md) | Origin/Site、XSS、CSP、CORS、CSRF、XS-Leaks 与 Admin Bot |
| API 状态与授权 | [现代 API、业务逻辑与竞争条件](api-business-logic-race-conditions.md) | 授权矩阵、状态机、GraphQL、WebSocket 与并发不变量 |
| 多组件解析 | [解析器、序列化与协议差异](parser-protocol-differentials.md) | HTTP 边界、路径规范化、重复参数、缓存键与格式转换 |

新增内容应继续合并到主题笔记，避免为同一漏洞重复创建速记文件。
