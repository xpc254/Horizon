---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 48 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Starlink 终端破解演讲披露当日修复与加固](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：空前修复量与经典密码学初步应对](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy 官方注册表被曝遭入侵并离线](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-4) ⭐️ 8.0/10
5. [DeepSeek 工程师长文引发热议：译文准确性与开放模型](#item-tech-news-5) ⭐️ 7.0/10
6. [Linux man-pages 项目因资金短缺停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop 被曝内置 Umber Finch 加密检查模块](#item-tech-news-7) ⭐️ 7.0/10
8. [FastAPI 通过 FastMCP 支持 MCP 工具](#item-tech-news-8) ⭐️ 7.0/10
9. [特朗普拒签芯片出口管制法案，仍将自动成法](#item-tech-news-9) ⭐️ 7.0/10
10. [中国通报 Windows AI 开发环境挖矿窃密木马](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 MoE 部署与诊断](#item-tech-blog-1) ⭐️ 7.0/10
2. [从厂商分支到原生插件：vLLM Ascend 架构演进](#item-tech-blog-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Starlink 终端破解演讲披露当日修复与加固](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

40C3 的一场演讲公开了对 Starlink 用户终端（Dish）的破解研究。社区评论称，SpaceX 在收到报告当天修复了 TFTP 守护进程，支付 10 万美元赏金，并将两名学生请到雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈。上述修复、赏金和加固细节来自评论者对演讲的转述，现有材料未提供独立确认。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（常称 Dish）是用户接入卫星星座的入口，SpaceX 使用带硬件支持客户端凭证的 mTLS 防止未授权设备接入。一份演讲简报指出，利用该终端需要直接访问其网络，可通过以太网或把随附路由器切入旁路模式实现。

**「社区讨论」** 部分评论者赞赏响应速度，指出报告当天即修复 TFTP 守护进程、支付 10 万美元并将两名学生带到雷德蒙德加固软件栈，认为多数 IoT 和路由器厂商远做不到。另有评论者质疑为何先向 SpaceX 报告而没有告知乌克兰方面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40 C 3</a></li>
<li><a href="https://gerfalk.com/briefs/hacking-the-starlink-user-terminal/">Hacking the Starlink User Terminal · Gerfalk</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#embedded security`, `#vulnerability disclosure`, `#exploit mitigation`, `#hardware hacking`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：空前修复量与经典密码学初步应对](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。讨论中引用的发布说明称，该版本包含“空前数量”的缺陷修复，其中部分具有安全影响；在 OpenSSH 10.6 到 10.7 之间的 2.5 个月内，提交的变更数量超过了整个 2025 年。发布说明还称，这是 OpenSSH 项目对经典密码学不确定性的初步回应，尤其针对有限域密码学和 256 位素数域椭圆曲线密码学，并非已完成迁移。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是完整实现 SSH 协议 2.0 的软件，包含 sftp 客户端和服务器支持，因此其密钥、签名和默认参数的变化会影响大量远程登录与文件传输部署（tool-1-1）。第三方报道称，10.7 将 ECDSA P-384 设为默认密钥类型，并加入后量子签名选项（tool-1-3）；这些是外部概述，具体兼容性仍应以官方发布说明和实际测试为准。

**「影响」** 由于 10.7 被定位为对经典密码学不确定性的初步回应，仍依赖 256 位素数域有限域或椭圆曲线算法的部署不能将其视为完成迁移；在后续版本和更明确指引出现前，需要继续评估现有密钥与算法配置的风险。

**「社区讨论」** 评论者欢迎在该层移除压缩，认为这符合关注点分离并减少密码学隐患；也有人询问转向 ECDSA 后 nonce 重用及虚拟机随机源（如 virtio-rng）的运维指引。另有评论者提醒，此类更新可能要数月才能扩散到各发行版且通信两端都须升级，并分享了 Ubuntu 24.04 的 post-quantum 预览 PPA（其中 openssh-pq 包当前为 10.6p2）以及对 Noise 协议的兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#security updates`, `#elliptic-curve cryptography`, `#software release`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy 官方注册表被曝遭入侵并离线](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 注册表被报道遭到入侵，分析摘要提示使用该仓库获取 collection 和 role 的工程团队核验已下载内容的完整性。事件被列为软件供应链安全事件，但原始材料未提供攻击手法、受影响范围或发布方确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible collection 的公共注册表。根据 Lava Security 的披露及后续报道，攻击者于 2026 年 12 月 7 日利用零日漏洞攻入其生产基础设施，Lava 于 12 月 26 日发现，Galaxy 随后离线；风险在于恶意更新可能通过受信任 collection 分发。

**「影响」** 对于依赖 Galaxy 安装或更新 collection 的团队，注册表在维护通知后近 35 小时仍返回 HTTP 503，论坛工作人员称恢复尚无时间表，并给出了不依赖 hub 的安装方式。团队需核验已从 Galaxy、镜像或缓存取得的 collection 与 role；报道同时称 StepSecurity 对官方容器镜像的检查未发现异常网络活动或持久化尝试。

**「社区讨论」** 有评论者表示，其先前给出的、用于查看系统上已安装 collection 和 role 的版本、路径、来源与日期的检查说明已无法访问，遂将相同内容转帖到 Ansible 论坛。另一名评论者则认为，包管理仓库当前处于最高风险之列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li><a href="https://www.codewithkarani.com/blog/ansible-galaxy-breach-offline-check-collections-since-7-december">Ansible Galaxy breach: registry offline, check collections ...</a></li>
<li><a href="https://insight.tmcnet.com/insight/security-incident-keeps-ansible-galaxy-offline-delays-releases-698822">Security Incident Keeps Ansible Galaxy Offline, Delays ...</a></li>
<li><a href="https://runtimewire.com/article/ansible-galaxy-returns-http-503-nearly-35-hours-after-maintenance-notice">Ansible Galaxy returns HTTP 503 nearly 35 hours after ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具的 1.2.0 至 1.2.31 版本受到一个 CVSS 9.8 的严重漏洞影响：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告已给出 nginx/PHP-FPM 配置缓解措施，但尚无修复版本，概念验证代码已公开；目前没有确认的攻击活动，也尚未分配 CVE，问题以 GHSA-qpc4-4j9q-wc9g 跟踪。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞只在特定部署方式下成立：只有 nginx 未先检查目标文件是否存在就把请求交给 PHP-FPM 时，才会暴露攻击面。GitHub 于 2026 年 12 月 27 日发布了跟踪编号为 GHSA-qpc4-4j9q-wc9g 的公告。相关报道指出，设置 cgi.fix\_pathinfo=0 可在实验室中阻断攻击路径，但该设置作用于整个 PHP-FPM 池，启用前需测试同池的其他应用。

**「影响」** 由于 PoC 已公开而补丁尚未发布，暴露在受影响配置下的 Cacti 实例可能在管理员未察觉时被植入永久管理员账户；运营方应优先审查现有管理员账户和 SNMP 字符串，并收紧对 Cacti 的访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-5"></a>
### [DeepSeek 工程师长文引发热议：译文准确性与开放模型](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一位 DeepSeek 工程师撰写的反思性长文在 Hacker News 上引发讨论，来源将其描述为对 AI 行业与实验室文化的第一手观察，而非技术发布或产品公告。由于原文为中文，讨论既涉及文章观点，也涉及英译是否准确传达了作者的语气。所提供的材料中没有原文全文，也没有可核实的性能数据或产品变更细节。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 据 Fred Gao 的页面介绍，文章作者是 DeepSeek 工程师刘胜与（Liu Shengyu），他在文中谈到中美 AI 竞赛、人类未来，以及一个如今已显得像“失去的黄金时代”的夏天（tool-1-1）。该文原发于作者的个人微信账号，数日内阅读量突破十万并登上知乎热榜，随后被译成英文和日文，这也解释了 Hacker News 上为何会出现关于译文的讨论（tool-1-2）。据网易智能报道，他曾为 V4.1 写完一段底层程序，随后估算 AI 还需半年到一年就能把同类编程工作做得比自己更好（tool-1-3）。

**「社区讨论」** 评论者 dwohnitmok 指出，英译弱化了原文语气：原句“我很开心，有种人类黄金时代的错觉”明确把黄金时代称作错觉，而英译读起来更乐观。另有读者 Xunjin 认为，开放模型能否在本地胜任普通工作者的简单任务，关系到“人力资源”，并认为到那时候大公司在这一领域的优势才会消退；jacquesm 则对文中“未来越来越难以看清”的判断表示共鸣，称自己过去能规划三到五年，现在连三个月都看不清。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://breezedong.substack.com/p/the-engineer-who-is-automating-his">DeepSeek Engineer&#x27;s Viral Essay on AI, Grief and Work</a></li>
<li><a href="https://www.163.com/tech/article/L6VA80F400097U7T.html">DeepSeek工程师长文刷屏，戳中程序员心事：亲手把AI变强，再向自己的...</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI industry`, `#open-source AI`, `#AI lab culture`, `#translation`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因资金不足已停止维护，这一长期存在且被广泛使用的文档资源目前处于无人维护状态。对需要查阅 Linux 系统接口和命令说明的开发者来说，现有文档将不再随相关内容更新。是否有新的资金或维护者接续，现有信息尚未说明。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 据相关报道，维护者 Alejandro Colomar 已宣布临时且无限期停止 Linux man-pages 与 shadow 项目的工作，原因是他无法再从经济上维持这些工作。报道提到，项目赞助方从五家降至三家，总资金低于可持续水平；Colomar 还提到通货膨胀，以及 Linux 基金会和 Sovereign Tech Agency 缺乏支持。

**「影响」** 该项目记录 Linux 内核和 GNU C 库提供的用户空间 API，因此依赖手册页查阅系统调用和 C 库接口的开发者，日后需要把现有页面视为可能落后于内核与 glibc 变化的资料，并在升级或排查兼容性问题时交叉核对其他来源。

**「社区讨论」** 评论区中，wqtz 认为技术文档写作是受 AI 冲击最严重的岗位之一，并称身边不少从业者被裁；NordSteve 则报告用 Claude 为大量变更生成文档时，结果混杂有用信息、错误和过度解释，仍需比许多被记录功能更多的人工指导。SEJeff 回顾 Michael Kerrisk 从 2004 年到 2021 年维护该项目，并称如今后继者也停止维护是巨大损失；protortyp 则强调清晰手册页对学习和工作的实际价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://technewsreel.com/software-and-development/linux-man-pages-maintenance-suspended-indefinitely-over-funding-shortfall">Linux man-pages maintenance suspended indefinitely over ...</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#documentation`, `#open-source`, `#maintainer-funding`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop 被曝内置 Umber Finch 加密检查模块](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic 表示已关闭 Claude Desktop 中名为 “Umber Finch” 的设备检查测试；此前社区离线分析称，Windows 版该模块执行了 153 次系统查询并生成含 136 个字段的报告。据社区描述，报告覆盖硬件标识、系统语言与时区、代理与监听端口、键鼠操作、Secure Boot/TPM 状态、虚拟机特征，并检测 7890 端口是否运行 Clash 等代理内核；Claude Code 命令行版还被指另有涉及账号 ID、工作目录和 Git 分支的采集逻辑。评论者 tekacs 称该模块是约 255 KB 的加密二进制，本地无密钥，服务端门控后才通过 \`/device\_check\_token\` 下发密钥，并将加密报告回传 Anthropic，使静态检查和流量检查都难以验证其行为。Anthropic 称这项测试针对部分 Claude Desktop 账号，用于识别账号农场和转售访问权，未读取聊天内容且已关闭；技术细节仍来自社区报告，尚无独立分析或完整官方披露。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 设备指纹式检查通常收集硬件、网络和系统配置信号，以识别多账号、账号共享或访问权转售等滥用。外媒报道将此次披露归因于 LiteLoaderCC 的离线测试，而非 Anthropic 主动公开；Anthropic 随后的回应才确认与反滥用测试有关。

**「影响」** 对于在受管终端或高敏感环境中使用 Claude Desktop 的组织，直接后果是客户端需要按可能采集硬件与网络环境指纹的软件来审查：安全团队应核对部署版本、监控相关出站请求，并在无法独立审计时限制或隔离该客户端。Claude Code 还被指采集账号 ID、工作目录和 Git 分支等元数据，开发者应限制其在敏感仓库中的运行范围。

**「社区讨论」** 评论者的主要质疑集中在发布方式：tekacs 认为加密二进制加服务端门控让用户无法检查实际行为，AlexErrant 将其视为对厂商“好人”叙事的信任问题，Humans 则强调任何连接第三方推理服务、具备 shell 能力的编码代理都有较大攻击面。这些均为社区观点，不能替代对模块内容和网络行为的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28">Anthropic caught secretly checking 130 PC details on Claude ...</a></li>
<li><a href="https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/">Anthropic Confirms Claude Desktop Spying Was A Test</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#AI tooling`, `#Anthropic`, `#software supply chain`

---

<a id="item-tech-news-8"></a>
### [FastAPI 通过 FastMCP 支持 MCP 工具](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 现已通过 FastMCP 支持 MCP，官方教程说明如何让 Python API 向 MCP 客户端暴露工具，面向希望在现有 FastAPI 项目中接入 AI 代理的开发者。按社区评论，这项能力是把 FastMCP 依赖打包进 FastAPI；已经同时使用 FastAPI 和 FastMCP 的项目无需改动，除非希望由 FastAPI 管理依赖版本。评论引用的文档还警告，FastAPI 依赖（包括全局依赖）不会自动应用于 MCP 工具，默认任何能访问 MCP 服务器的人都能调用这些工具，开发者需在 MCP 层单独做鉴权。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（Model Context Protocol）用于让 AI 代理连接外部工具和数据源。此前社区项目 fastapi\_mcp 已提供把 FastAPI 应用暴露为 MCP 工具、并复用现有 FastAPI 依赖做鉴权的方案，此次 FastAPI 的官方支持则直接基于 FastMCP。

**「影响」** 如果团队沿用路由上的 FastAPI Depends 认证来保护新暴露的工具，MCP 客户端仍可能直接调用这些工具；评论指出，仅用 Depends\(\) 声明的参数还可能被 FastMCP 暴露为客户端可填参数，因此上线前应显式保护 MCP 工具并审查参数映射。

**「社区讨论」** 有评论者报告，这项集成只是把 FastMCP 作为依赖打包进 FastAPI，已经使用 FastAPI 和 FastMCP 的项目无需迁移，除非希望由 FastAPI 管理版本；也有人质疑它与普通 REST 端点加 API 文档有何区别。另有评论认为 MCP 的信任边界不足，建议用用户认证换取短期、窄权限令牌，而不是让代理长期持有令牌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi-mcp.tadata.com/advanced/auth">Authentication &amp; Authorization - FastAPI MCP</a></li>
<li><a href="https://github.com/tadata-org/fastapi_mcp">GitHub - tadata-org/fastapi_mcp: Expose your FastAPI ...</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#Model Context Protocol`, `#Python`, `#AI agents`, `#API security`

---

<a id="item-tech-news-9"></a>
### [特朗普拒签芯片出口管制法案，仍将自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”“损害美中关系”且对美国国家安全“极其有害”，但他也不会行使否决权，因此该法案将于 2027 年 1 月 1 日自动生效。法案把对华先进 AI 芯片限制从商务部行政规则写入联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并将总处理性能（TPP）、DRAM 带宽等门槛法定化，未来放松须由国会修法。其覆盖范围还延伸至全链条：要求受控芯片具备位置验证，对受关注国家实体通过境外云算力远程访问美制受控 AI 芯片实施许可管理，限制同型号受控芯片对华及澳门累计出货量不得超过在美国境内交付量的 50%，并把 ASML 光刻机、东京威力科创设备的维护服务纳入管制。法案同时纳入打击 AI 模型蒸馏的条款，将单次民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍，并要求商务部在批准较低性能芯片出口许可前提前 15 天向国会提交申请及拟发许可证副本。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依赖商务部行政规则，行政部门在许可发放和松紧调整上拥有较大裁量空间。据 Al Jazeera 和 CBS 报道，这项法案在国会两院以足以推翻总统否决的多数通过，参议院于 12 月 20 日以一致同意程序快速放行。

**「影响」** 据法案分析和律所解读，该法案（S.6088）整合五项提案，适用范围超出美国企业，全球出口商都需应对新的许可与合规要求。相关新增要求包括逐笔申请许可、受控芯片位置验证以及境外云算力访问许可；三星和 SK 海力士在华存储芯片工厂虽获豁免，仍须每年申请特定设备许可，欧盟委员会和荷兰政府则对域外管辖条款表示反对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/28/trump-refuses-to-sign-us-congresss-effort-to-restrict-chip-sales-to-china">Trump refuses to sign US Congress’s effort to restrict chip sales to...</a></li>
<li><a href="https://www.cbsnews.com/news/trump-chip-export-bill-will-not-sign-allow-to-move-forward/">Trump says he won&#x27;t sign chip export control bill, but... - CBS News</a></li>
<li><a href="https://ai.intlaws.com/en/compliance/us/export-controls-modernization-act-2026-s6088/">Export Controls Modernization Act of 2026 (S.6088, Enrolled ...</a></li>
<li><a href="https://www.gtlaw.com/en/insights/2026/12/us-congress-passes-sweeping-export-controls-modernization-act-of-2026-targeting-ai-chips-and-compute-but-impacting-all-exporters">US Congress Passes Sweeping Export Controls Modernization Act ...</a></li>

</ul>
</details>

**标签**: `#export controls`, `#semiconductors`, `#AI chips`, `#Nvidia`, `#US-China tech policy`

---

<a id="item-tech-news-10"></a>
### [中国通报 Windows AI 开发环境挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马，可伪装成系统服务长期驻留，并通过延时休眠和反调试规避检测。该木马能够运行 7 款挖矿程序、挖掘 30 余个币种，同时窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据。通报将风险指向使用上述工具的用户，但未给出样本哈希、入侵指标或查杀步骤。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 中国国家计算机病毒应急处理中心（CVERC）是中国负责计算机病毒疫情和网络攻击事件应急处置的专门机构，设有病毒防治产品检验中心和电子数据司法鉴定中心。

**「影响」** 公开通报没有附带入侵指标、样本哈希或查杀步骤，因此使用 Claude Code、Cursor 等工具的 Windows 开发者无法据此自查是否感染，也难以直接定位需要清理的伪装系统服务。在获得进一步技术细节前，受影响用户应按本机保存的 AI 编程助手、聊天软件和浏览器凭据可能已泄露来处置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E4%B8%AD%E5%9B%BD%E5%9B%BD%E5%AE%B6%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%97%85%E6%AF%92%E5%BA%94%E6%80%A5%E5%A4%84%E7%90%86%E4%B8%AD%E5%BF%83">中 国 国 家 计 算 机 病 毒 应 急 处 理 中 心 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware`, `#AI development tools`, `#credential theft`, `#cryptojacking`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 MoE 部署与诊断](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 为 Sand.ai 可联合生成视频与立体声的 482B 参数 MoE 扩散 Transformer MAGI-2 提供 Day-0 支持；其 36 个 MoE 层每层包含 16 个路由头、每头 256 个专家，海量路由专家权重使多卡分片、显存占用与通信隐藏成为核心约束。

**「方案」** 作者按路由头切分专家，配合 8 路 Ulysses 让每个工作进程拥有两个完整路由头及其 512 个专家；在专家选择前做 all-to-all、归约后再回传，使每令牌每路由头每方向只需传递一个 512 维向量，载荷不随每头激活 8 个专家而膨胀。精度方面，将 FlashInfer 路由专家从 BF16 换成 NVFP4，八卡 B300 的峰值显存由 173.42 GiB 降至 89.41 GiB，但单次运行时间仅从 113.36 秒变为 111.58 秒，作者明确不把 1.78 秒视为可复现加速；RGB 平均绝对误差也从 BF16 的 1.44 升至 7.23。卸载诊断表明，即使可匹配的权重拷贝都早于消费层完成，短片段仍有 178.26 ms 拷贝落在计算之外，说明与集合通信重叠不等于与计算重叠；H100 上更快的注意力把服务器时间从 62.16 秒降至 39.81 秒，却使 6.25% 的预取未赶上等待。B300 端到端优化在八卡和四卡上分别带来 8.0% 与 19.8% 的提升，但解码布局和权重放置随卡数改变，两个结果不能相互归因。

**「启示」** 对超大 MoE 扩散模型，按路由粒度规划分片与通信、并用预取时序区分重叠对象，比追逐单点加速更具迁移价值；同时作者的单次计时、输出漂移和混杂对比提醒，Day-0 性能结论仍需谨慎解读。

**标签**: `#MoE inference`, `#diffusion transformers`, `#GPU memory and offload`, `#quantization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [从厂商分支到原生插件：vLLM Ascend 架构演进](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 7.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** 早期 Ascend NPU 接入 vLLM 依赖滞后的厂商分支，或在核心代码中散落设备判断。作者称，vllm-ascend 先以树外 Python 插件验证了 Platform、Worker、AttentionBackend 等组件的动态加载路径，随后将 V1 引擎成熟、更深插件钩子和上游兼容列为下一阶段挑战。

**「方案」** 为此，vLLM Ascend 沿启动、执行、KV 缓存与图回放分层接入。它通过 platform\_plugins 延迟发现 NPUPlatform，并用 general\_plugins 在各 EngineCore 和 worker 子进程注册组件；NPUPlatform 负责量化后端、KV dtype、Worker、Model Runner V2、通信及注意力与 MoE 后端选择。当后端选择不够时，作者称应在信息仍完整的最窄边界拦截：@CustomOp.register\_oot 在构造时替换算子并重排 FRACTAL\_NZ 权重，集中管理 30 多个核心模块；PluggableLayer 替换 MLA、MoE 等复合块，把未拆分张量送入融合 NPU 内核；Triton Dispatcher 按对象身份重绑定 gumbel\_sample 等内核，避免依赖导入位置。KV 缓存则借 dtype handler、异构 KVCacheSpec 和 AscendKVCacheConfigBuilder 表达分块与放置，ACLGraph 在运行时切分捕获静态段并原位更新注意力参数。对 Day-0 模型，团队以 ModelRegistry 树外注册配合受控临时补丁过渡，并用上游 PR 静态接口分析和双基线 CI 保持兼容。

**「启示」** 作者的核心结论是：硬件后端应把优化放在算子、复合层和缓存规划等最窄且信息完整的扩展边界，并随上游钩子成熟逐步退掉临时补丁，从而兼顾 Day-0 交付与长期维护。Model Runner V2 中数据就绪与同步时机的契约仍有待与上游共同设计。

**标签**: `#vLLM`, `#hardware plugins`, `#Ascend NPU`, `#KV cache`, `#plugin architecture`

---
{% endraw %}
