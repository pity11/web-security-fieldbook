---
tags: [Security, Web, Browser, SOP, CSP, CORS, XSS]
---

# 浏览器安全模型

## 核心模型

浏览器安全的基本单位不是“网站”，而是 origin：

```text
origin = scheme + host + port
```

同源策略限制一个 origin 的脚本读取另一个 origin 的数据，但表单、图片和导航等跨站发送能力仍然存在。CORS 是服务器选择性放宽浏览器读取限制，不是服务器端访问控制。

## Site 与 Origin

- Origin 用于 DOM、Fetch/XHR 等同源判断。
- Site 通常以 scheme 与 registrable domain 定义，与 SameSite Cookie 和 CSRF 相关。
- `a.example.com` 与 `b.example.com` 是不同 origin，但可能是 same-site。
- `postMessage`、iframe 和 window reference 跨 origin 传递信息时必须显式校验来源。

## XSS 的真实影响

XSS 使攻击者脚本在受信 origin 中执行。影响不只是读取 Cookie：即使 Cookie 具有 HttpOnly，脚本仍可代表用户调用接口、读取 DOM 和响应、修改页面或触发业务动作。

反射、存储和 DOM-based 描述的是入口位置；真正的修复取决于输出上下文。HTML 文本、属性、URL、JavaScript 和 CSS 需要不同的编码规则。

安全优先级：

1. 使用默认自动转义的模板；
2. 避免危险 DOM sink；
3. 必须允许 HTML 时使用成熟 sanitizer；
4. 用 CSP 和 Trusted Types 提供纵深防御；
5. 用 HttpOnly、Secure 和 SameSite Cookie 缩小影响。

## CSP 与 Trusted Types

CSP 通过限制脚本、样式、frame、连接和对象来源减少注入影响。优先采用 nonce/hash 与 `strict-dynamic`，避免宽泛 host allowlist 和 `unsafe-inline`。

Trusted Types 限制 DOM XSS sink 接受任意字符串，但需要应用使用对应策略并覆盖真实 sink。两者都不能替代正确的输出编码和业务授权。

## CORS

重点检查：

- `Access-Control-Allow-Origin` 是否安全匹配；
- 携带凭据时是否允许不可信 origin；
- `null` origin、子域名接管和错误的正则后缀匹配；
- preflight 与实际请求的认证和授权是否一致；
- API 是否错误地把 CORS 当成阻止非浏览器客户端的边界。

浏览器不允许脚本读取响应，不代表请求没有到达服务器，因此 CORS 不能替代 CSRF 防护。

## CSRF 与 SameSite

CSRF 利用浏览器自动携带 Cookie 等凭据。防护组合包括 SameSite Cookie、不可预测且绑定会话的 CSRF Token、Origin/Referer 检查和高风险操作再认证。

GET 不应改变状态；只把接口改成 POST 也不够，因为表单、简单请求和方法覆盖仍需纳入分析。

## XS-Leaks 与跨源隔离

即使读不到跨源正文，攻击者仍可能通过加载成功与否、错误事件、frame 数量、缓存、时间和资源尺寸推断状态。COOP、COEP、CORP、CSP `frame-ancestors`、缓存控制和响应一致性可以减少这些侧信道。

## Service Worker、postMessage 与 Admin Bot

- Service Worker 可以拦截其 scope 内的请求，注册入口和缓存更新具有持久影响。
- `postMessage` 接收方必须检查 `event.origin`；发送方应避免不受约束的 `*` 目标。
- Admin Bot 是携带高价值状态的自动浏览器；URL、Cookie、网络出口、页面停留时间和截图能力都属于威胁模型。

## 验证问题

1. same-origin 与 same-site 有什么区别？
2. 为什么 HttpOnly 不能消除 XSS 的影响？
3. 为什么 CORS 不能阻止 curl 调用 API？
4. CSP host allowlist 为什么可能被 JSONP、上传域或子域名接管绕过？
5. Admin Bot 访问攻击者 URL 时，应限制哪些能力？

## References

- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [XS-Leaks Wiki](https://xsleaks.dev/)
