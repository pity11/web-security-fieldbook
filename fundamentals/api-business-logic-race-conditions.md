---
tags: [Security, Web, API, BusinessLogic, RaceCondition]
---

# 现代 API、业务逻辑与竞争条件

## 核心模型

传统注入问题常把危险点放在单个参数里；现代系统的问题更多来自对象、角色、状态和时间的组合。API 安全的核心不是背接口，而是恢复服务端的授权模型和业务状态机。

## API 资产模型

面对 REST、GraphQL、WebSocket 或移动端 API，先建立四张表：

1. **主体表**：游客、普通用户、管理员、服务账号、第三方应用；
2. **对象表**：用户、订单、文件、租户、密钥、任务；
3. **动作表**：读、写、删除、审批、导出、绑定、分享；
4. **状态表**：创建、待支付、已支付、已退款、已关闭等。

随后用“主体 × 对象 × 动作 × 状态”构造授权矩阵。BOLA/IDOR 是对象级越权，BFLA 是功能级越权；二者都不能靠隐藏按钮修复，必须在服务端每次访问时校验。

## 测试面

- 资源标识替换：路径、查询、JSON、GraphQL variables 和嵌套对象；
- 批量赋值：客户端是否能写入 `role`、`owner_id`、`status`、`is_admin`；
- 过度数据暴露：序列化后再由前端隐藏字段不等于安全；
- 资源消耗：分页上限、GraphQL 深度/别名、导出、文件处理和异步任务；
- 影子与旧版本 API：旧域名、`/v1`、移动端接口和调试 schema；
- 服务端请求：URL 预览、Webhook、导入、回调和云元数据访问；
- 第三方 API：信任链、签名验证、重放、回调绑定和失败补偿。

## 业务状态机

把接口画成状态转换，而不是孤立请求：

```text
当前状态 + 主体 + 输入 + 前置条件 -> 新状态 + 副作用
```

重点寻找：

- 跳步：未支付直接发货、未验证直接改密；
- 重放：优惠券、邀请、退款或验证码重复使用；
- 参数跨步骤失配：第一步校验 A，最后一步消费 B；
- 负数、零、溢出、精度和币种转换；
- 客户端可控的价格、角色、租户或所有者；
- 异常路径中的部分成功和补偿失败。

## 竞争条件

竞争条件不是简单地多发请求，而是多个操作在同一不变量提交前都通过检查。典型 TOCTOU 模式为：

```text
check(balance >= amount) -> use(balance -= amount)
```

测试时记录并发窗口、请求同步方法、成功次数、最终数据库状态和被破坏的不变量。修复通常需要数据库唯一约束、事务隔离、原子更新、幂等键或状态版本号；只在应用层增加一次查询通常不够。

## GraphQL 与 WebSocket

GraphQL 需要检查 schema/introspection、resolver 级授权、别名批量、深度和成本控制。只有一个 `/graphql` 端点不代表只有一个功能。

WebSocket 需要检查握手后的持续授权、消息级对象授权、会话失效、Origin 和跨租户订阅。

## 能力证据

- 能从流量恢复端点、对象和角色；
- 能写出授权矩阵与状态图；
- 能给出最小违反不变量的复现；
- 能设计服务端回归测试，而不只保存请求 payload。

## References

- [OWASP API Security Top 10 2023](https://owasp.org/www-project-api-security/)
- [PortSwigger: API testing](https://portswigger.net/web-security/api-testing)
- [PortSwigger: Race conditions](https://portswigger.net/web-security/race-conditions)
- [VAmPI](https://github.com/erev0s/VAmPI)
