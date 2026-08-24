# Reference Repositories

筛选口径：近三年仍有更新或属于最近三年的官方赛题；优先高 Star、原始项目和可复现源码。Star 为 2026-08-24 附近的近似值，只用于判断社区采用度。

## 主参考

| 仓库 | 规模 | 用法 |
|---|---:|---|
| [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | 约 80k stars | 遇到具体漏洞后查变体和绕过；不作为顺序教材。 |
| [OWASP/wstg](https://github.com/OWASP/wstg) | 约 9.4k stars | 建立完整测试面和验证方法，作为方法论索引。 |
| [HackTricks-wiki/hacktricks](https://github.com/HackTricks-wiki/hacktricks) | 高活跃知识库 | 查协议、框架、枚举和利用背景；回到原始资料验证。 |
| [google/google-ctf](https://github.com/google/google-ctf) | 约 5k stars | 阅读 2023–2025 Web 题源码和官方解法。 |

## 近三年题源

| 仓库 | 适合观察的内容 |
|---|---|
| [DownUnderCTF/Challenges_2025_Public](https://github.com/DownUnderCTF/Challenges_2025_Public) | 文件上传、请求处理、框架补丁绕过、业务与 AI Web 题。 |
| [project-sekai-ctf/sekaictf-2025](https://github.com/project-sekai-ctf/sekaictf-2025) | Flask、Vite、Java、Notebook、Admin Bot 和浏览器题。 |
| [dicegang/dicectf-quals-challenges](https://github.com/dicegang/dicectf-quals-challenges) | 现代 JavaScript、浏览器、DOM 和 XS-Leak 风格题目。 |

## 使用方式

1. 先读 challenge 源码和部署文件，自己画路由、数据流和服务图。
2. 独立写最小利用脚本，最后才对照官方 solution。
3. 只提交自己的分析、实验证据、修复和回归测试。
4. PayloadsAllTheThings/HackTricks 用来查漏，不复制成第二份百科。
