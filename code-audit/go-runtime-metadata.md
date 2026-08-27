---
tags: [Security, Reverse, Golang, ELF, CodeAudit]
---

# Go 二进制逆向与运行时元数据

> 用于授权靶场、恶意样本分析和自有程序审计。目标是从可复现证据恢复协议、认证和危险调用链，不把单个字符串或工具识别结果直接视为漏洞。

## 为什么 stripped Go 程序仍可分析

Go 静态链接程序通常体积较大。即使 ELF 符号表被 strip，仍可能保留：

- Go build info、版本、模块路径和 Build ID；
- `.gopclntab` 中的函数名称、入口偏移和源码文件信息；
- runtime、标准库函数名和类型元数据；
- 连续的字符串常量和协议错误文本。

因此，`file` 显示 stripped 只表示传统符号表缺失，不代表 Go 函数边界和调用语义完全消失。

## 第一轮识别

```bash
file <BINARY>
sha256sum <BINARY>
go version -m <BINARY>
strings -a -t x <BINARY> | less
objdump -h <BINARY>
```

先确认 ELF 架构、动态或静态链接、Go 版本、是否 PIE、程序模块名，以及是否存在 `.gopclntab`。记录样本来源和哈希，分析副本，不在高权限目标上直接运行未知程序。

如果程序通过授权目标的任意文件读取取得，应记录读取端点、目标进程路径、`/proc/self/cmdline` 或启动参数证据，以及下载文件哈希。不要把测试前获得的源码、OVA 或磁盘镜像伪装成黑盒发现。

## 工具组合

### GoReSym 恢复函数

```bash
go install github.com/mandiant/GoReSym@latest

GoReSym <BINARY> |
jq -r '.UserFunctions[] | [.Start,.End,.FullName] | @tsv'
```

优先关注 `main.*`、协议处理器、认证、配置、文件和命令执行相关函数。GoReSym 提供导航线索，不能替代反编译和运行时验证。

### IDA 或 Ghidra 查看控制流

围绕以下对象建立交叉引用：

```text
main.main
连接处理或路由分发函数
认证函数
错误字符串
os/exec.Command
os/exec.(*Cmd).CombinedOutput
os.OpenFile / os.WriteFile
net.Listen / net/http
```

从监听端口和路由字符串定位入口，再定位命令分发；从认证成功或失败文本反向定位比较逻辑；最后沿调用图确认不可信输入是否真正到达系统调用、shell、文件写入或代码加载 sink。

### objdump 做汇编级确认

反编译器可能错误推断 Go ABI、slice、string 或 interface。认证比较、命令参数构造和实际 call 目标应回到汇编确认：

```bash
objdump -d \
  --start-address=<START> \
  --stop-address=<END> \
  <BINARY>
```

在 Go 内部 ABI 下，字符串通常表现为数据指针加长度，slice 还包含容量。长度比较后紧跟多段立即数比较，常表示编译器内联短常量，而不是调用 `memcmp`。

## 小端立即数还原字符串

x86-64 使用小端序。汇编立即数：

```text
0x4847464544434241
```

按内存字节解释为：

```text
41 42 43 44 45 46 47 48 -> ABCDEFGH
```

恢复硬编码值时同时记录总长度检查、各片段偏移和分支方向。可打印字符串只有被证明位于认证成功路径时才构成证据。

## `.gopclntab` 与地址校验

Go 新版本可能早于工具支持。GoReSym 有时能列出正确函数顺序和名称，却给出落在数据段中的错误地址。函数入口必须位于可执行 `.text` 或 LOAD segment。

地址异常时：

1. 核对工具是否支持目标 Go 版本；
2. 从 `.gopclntab` header 识别 `textStart`、`funcnametab` 和 functab 偏移；
3. 将 functab 中的 `entryOff` 与真实 text base 组合；
4. 用函数名称表和 `_func.nameOff` 建立入口地址到名称的映射；
5. 使用 objdump call target、字符串交叉引用和函数边界验证结果。

Go 版本会改变 pclntab 布局，不能把某个版本的硬编码偏移当成通用解析器。手工解析时要验证 magic、pointer size、函数数量、section 边界和每个偏移。

## 自定义协议和隐藏命令的证据链

面对类似 Redis、HTTP 或数据库的自定义服务，按以下顺序判断：

```text
网络最小探针
  -> 命令分发函数识别 verb
  -> 认证函数改变连接状态
  -> 参数拼接或解析
  -> 危险标准库调用
  -> 输出重新封装为协议响应
```

只有同时证明网络输入可达 handler、认证状态控制条件、参数构造方式、危险调用目标和响应回传，才能将结论表述为远程命令执行。`strings` 中单独出现 `SYSTEM`、`/bin/sh` 或 `exec` 都不够。

## 动静结合的最小验证

静态分析得到协议后，先执行低影响操作：

```text
PING / VERSION / HELP
AUTH <recovered-value>
隐藏命令 id
```

记录原始请求、响应、目标时间和当前身份。若程序声称是某产品，但标准命令集、错误格式和运行进程均不匹配，应按自定义协议程序处理，不能根据伪造 Banner 套用 CVE。

## 常见误区

- 把 stripped 理解为无法恢复函数；
- 只依赖 strings，不追踪交叉引用和调用链；
- 工具输出地址落在数据段仍直接反编译；
- 根据端口和 Banner 宣布产品版本漏洞；
- 在本机直接执行从目标下载的未知 ELF；
- 找到认证常量后跳过协议状态机和权限身份验证；
- 把 OVA 或源码信息伪装成黑盒网络发现。

## Related Notes

- [Web 与 API 常见漏洞原理](../fundamentals/web-api-vulnerability-principles.md)
- [CloudSecAtlas：基础服务、中间件与数据库安全边界](https://github.com/pity11/CloudSecAtlas/blob/main/services/middleware-database-boundaries.md)
