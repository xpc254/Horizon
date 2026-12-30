---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 53 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎推出 Windows alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [USB-C 解析：线缆、转接器与合规陷阱](#item-tech-news-2) ⭐️ 8.0/10
3. [终端模拟器指纹识别：转义序列与响应延迟](#item-tech-news-3) ⭐️ 8.0/10
4. [glibc 26 年漏洞：改语言设置可提权至 root](#item-tech-news-4) ⭐️ 8.0/10
5. [阿里发布 Qwen-Audio-4 系列，TTS 称两项榜单第一](#item-tech-news-5) ⭐️ 8.0/10
6. [RAGFlow 登上 GitHub 日趋势榜，日增 626 星](#item-tech-news-6) ⭐️ 7.0/10
7. [nv-uefi-unlocker：在 UEFI 阶段解锁 NVIDIA 显卡的 Rust 工具](#item-tech-news-7) ⭐️ 7.0/10
8. [Jonathan Huang 发布《How LLMs Work》可视化指南](#item-tech-news-8) ⭐️ 7.0/10
9. [用代码击败神经网络](#item-tech-news-9) ⭐️ 7.0/10
10. [小米发布 Xiaomi-Robotics-2 具身模型，宣称工厂连续作业 20 小时](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计将进一步加息，部分认为本次可加息 0.5 个百分点](#item-finance-news-1) ⭐️ 9.0/10
2. [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期](#item-finance-news-2) ⭐️ 7.0/10
3. [市场监管总局发布外卖平台补贴行为规范十条](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎推出 Windows alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 浏览器引擎现已提供 Windows 版本，目前以 alpha 形式发布，面向希望测试这一独立引擎的 Windows 用户和开发者。该项目引擎从零编写，而非基于现有浏览器内核。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个独立浏览器项目，其引擎并非 Chromium、Gecko 或 WebKit 的分支，而是从零编写，并由非营利组织支持。项目官方 GitHub 页面提醒，当前 alpha 版本仍会有部分网站无法正常工作，且可能发生崩溃。

**「影响」** 对开发者和嵌入场景而言，Windows 支持让这个采用 BSD 2-Clause 许可证的引擎可在更多桌面平台上作为实验性渲染后端；鉴于其 alpha 状态，集成方需要预留兼容性测试和崩溃处理。

**「社区讨论」** 有评论者在 macOS 上测试后报告，复杂 canvas 绘制场景比 Chrome 略慢，负载较重的 WebAssembly 乐器延迟约多 50–100 毫秒；另一名评论者则认为 Ladybird 运行时小、API 和许可证适合嵌入，并预期出现基于它的 Electron 或 Tauri 类方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ladybird: Truly independent web ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browsers`, `#Ladybird`, `#open-source`, `#browser-engines`, `#Windows`

---

<a id="item-tech-news-2"></a>
### [USB-C 解析：线缆、转接器与合规陷阱](https://chuck.is/usb-c/) ⭐️ 8.0/10

一篇发布在 chuck.is、并在 Hacker News 上引发讨论的技术长文，系统梳理了 USB-C 的物理与电气复杂性，包括线缆布线、转接器限制以及常见的合规陷阱。文章的内容表明，USB-C 能否正常工作不仅取决于接口形状，还取决于线缆、转接器和设备内部是否符合规范。对于希望统一使用 USB-C 的用户，这意味着需要同时核查充电器、线缆和具体设备的兼容性，而不能只看接口是否为 USB-C。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 通过 USB Power Delivery 协商供电能力，并承载 USB 数据传输；其可正反插的结构也要求插头两侧的通道被正确处理。由于线缆、转接器和设备端都需要参与识别与协商，任一环节不符合规范都可能导致降速、无法充电或功能缺失，这正是该文讨论布线和合规问题的前提。

**「影响」** 在实际使用中，符合 PD 规范的充电器可能无法给部分廉价 USB-C 设备充电，因为后者只按非规范充电器设计；评论者给出的临时办法是携带一根短 USB-A 转 USB-C 线，从充电器的 USB-A 口供电。另一个具体限制是，被动式 USB-C 母座转接器通常只把一组 USB 3 高速通道接到插座的一侧，插到另一方向时可能无法获得 USB 3 速率。

**「社区讨论」** 有评论者认为，统一线缆和充电器后，USB-C 能显著减少随身携带的电源配件；也有人指出，廉价 USB-C 设备常常只能搭配同类非规范充电器，并建议用 USB-A 转 USB-C 线作为临时方案。另有评论者报告，在使用 Anker 240W 多口 USB-C/A+AC 桌面充电器时也经历过与作者所述类似的供电重新协商，并有人询问是否存在可查询合规性的注册表，同时质疑监管机构对不合规产品缺乏执法。

**标签**: `#USB-C`, `#hardware standards`, `#cables and adapters`, `#device compliance`, `#consumer electronics`

---

<a id="item-tech-news-3"></a>
### [终端模拟器指纹识别：转义序列与响应延迟](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

在 CCC 的一场演讲中，讲者展示了终端模拟器在收到数 KB 精心构造的转义序列时，如何通过对查询的应答内容以及响应时序形成可识别的指纹。演讲以 TERM=xterm-256color 为案例，说明这个常见的终端类型标识并不能让终端保持匿名。演示还包含客户端泄露场景，但现有材料没有给出具体采集字段、识别准确率或代码是否发布。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常需要解析 ANSI 转义序列，并自动回答光标位置报告（CPR）等查询，以便全屏程序正确布局和交互。不同实现对查询的回答、Unicode 字符宽度测量和往返延迟可能存在差异，远程程序因而可以把这些协议行为当作识别信号。

**「影响」** 对通过 SSH 等远程会话运行不受信任程序的用户，这意味着仅设置 TERM=xterm-256color 不足以隐藏客户端终端实现：远程脚本可用数 KB 转义序列探测应答特征和延迟。若匿名性重要，需要限制终端自动应答，或采用不提供这些应答的极简客户端。

**「社区讨论」** 有评论者补充说，终端独特的 Unicode 宽度测量和光标位置报告（CPR）响应延迟也能用于识别终端实现，并把 TERM=xterm-256color 类比为浏览器 User-Agent 中的“Mozilla/5.0”。另一位评论者称自己不用常规终端模拟器，而是把 /bin/sh 通过标准流接到纯文本窗口并使用 9term 与 Acme 来避免这类指纹；也有人询问演示中的指纹代码是否会公开。

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security-privacy`, `#escape-sequences`, `#ccc`

---

<a id="item-tech-news-4"></a>
### [glibc 26 年漏洞：改语言设置可提权至 root](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

据 sysxplore 转述，Linux 核心库 glibc 存在一个潜伏 26 年的漏洞，普通本地用户只需更改语言设置，就能在无需密码的情况下利用 UTF-7 相关的报错信息处理获得 root 权限。Wakefield 的 AI 智能体在测试德语报错信息时发现该问题，并称已在 Ubuntu、Debian、Fedora 等发行版上取得 root，编写利用程序花费“几分钱”。报道称漏洞已于 12 月 8 日修复，未更新者应立即更新。该转述未给出 CVE 编号、受影响版本或补丁验证细节。

telegram · zaihuapd · 12月30日 05:37

**「背景」** Neowin 报道称，该漏洞编号为 CVE-2026-136270，可追溯至 2000 年 11 月发布的 glibc 2.2 所加入的 UTF-7 字符编码支持。Wakefield 的研究页面将根因描述为 glibc 自身的格式化字符串漏洞，并称其代理是在测试 UTF-7 下无效选项的报错方式时取得 root 的。glibc 是多数 Linux 发行版的基础 C 库，区域设置和错误信息处理均依赖它。

**「影响与处置」** Wakefield 称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该提权，且其项目页面称多数系统仍未修复，管理员应检查并安装各发行版提供的 glibc 更新。一份第三方只读检测脚本指出，公告将 glibc 2.2 及以后版本列为受影响，但 Wakefield 的技术在 CentOS 7 等旧系统上并不奏效，检测到缺陷也不等于可利用该路径提权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26 - year - old glibc bug gives you root without a password</a></li>
<li><a href="https://www.neowin.net/news/a-26-year-old-linux-flaw-lets-attackers-gain-root-access-without-a-password/">A 26 - year - old Linux flaw lets attackers gain root access... - Neowin</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc - cve -2026-136270: Read-only check for the glibc ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#glibc`, `#security vulnerability`, `#privilege escalation`, `#AI-assisted discovery`

---

<a id="item-tech-news-5"></a>
### [阿里发布 Qwen-Audio-4 系列，TTS 称两项榜单第一](https://www.ithome.com/1/049/656.htm) ⭐️ 8.0/10

阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，覆盖实时交互（Live）、语音合成（TTS）和语音识别（ASR），三款模型均已通过千问 AI 平台提供 API。公司称 TTS 在 Artificial Analysis 的语音合成和声音复刻两项榜单排名全球第一，支持 138 种语言和 24 种方言，发布信息同时列出中文错误率为 2.16%。阿里还称，部分后训练在自研平头哥真武 810 芯片上完成，Live 的 API 价格低至每分钟 0.18 元。上述排名、错误率和芯片训练细节均为发布方口径，现有信息未给出测试方法或开源权重。

telegram · zaihuapd · 12月30日 07:04

**「背景」** 第三方语音合成盲测对比页面曾列出 Qwen-Audio-3.0-TTS-Plus 的 Elo 为 1,124、排名第五，并使用同一组克隆音色进行比较。此次 Qwen-Audio-4 的发布信息则宣称其 TTS 已在 Artificial Analysis 的相关榜单升至第一。

**「影响」** 对开发者和企业用户而言，三款模型已通过千问 AI 平台提供 API，Live 价格低至每分钟 0.18 元，可在现有千问平台上接入实时交互、语音合成和语音识别能力。但由于榜单排名、中文错误率及芯片后训练细节均来自阿里发布口径，且未披露测试方法，选型前仍需用自有语料复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.orcarouter.ai/blog/eleven-v4-vs-qwen-audio-3-1">Eleven v 4 vs Qwen Audio 3. 1 : The Cheapest Voice Won</a></li>

</ul>
</details>

**标签**: `#speech models`, `#text-to-speech`, `#Alibaba Qwen`, `#AI benchmarks`, `#AI chips`

---

<a id="item-tech-news-6"></a>
### [RAGFlow 登上 GitHub 日趋势榜，日增 626 星](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10

infiniflow/ragflow 出现在 GitHub 每日趋势榜中，项目描述称其为“agent-native database”，即从检索增强生成（RAG）引擎发展而来的上下文基础设施。该仓库使用 Go 语言，当前显示约 97,148 个星标，单日新增 626 个。该条目仅为趋势榜收录，未披露新版本、功能变更或独立评测结果。

github · infiniflow · 12月30日 20:27

**「背景」** 据项目页面，RAGFlow 是一个开源 RAG 引擎，将检索增强生成与 Agent 能力结合，为 LLM 构建上下文层（tool-2-1）。项目方还称，RAGFlow 1.0 是首个开源的 agent-native database，使用 Go 编写，提供可配置的摄取流水线和带状态的检索框架，并保持与 0.27.x 的 API 兼容（tool-2-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow / ragflow : RAGFlow is an agent - native database ...</a></li>
<li><a href="https://ragflow.io/basics/what-is-agent-native-database">What Is an Agent Native Database? - RAGFlow</a></li>

</ul>
</details>

**标签**: `#RAG`, `#open source`, `#AI infrastructure`, `#Go`, `#GitHub trending`

---

<a id="item-tech-news-7"></a>
### [nv-uefi-unlocker：在 UEFI 阶段解锁 NVIDIA 显卡的 Rust 工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源项目 physicsdolphin/nv-uefi-unlocker 用 Rust 实现了一个在操作系统和驱动加载之前的 UEFI 阶段修改 NVIDIA 显卡状态的工具，作者将流程描述为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → 通用任意 PLM 攻击的 falcgen-payload，涉及 SS、ReBAR、GPC/TPC 等项目。该工具面向 Windows、Linux、Hackintosh 以及所有支持 EFI 启动的系统，作者称已在多数 RTX 20、30、40 系列和 GTX 16 系列上验证通过。仓库以 5,674 星、当日新增 1,217 星的成绩进入 GitHub 日趋势榜，但公开信息目前只有一段简短描述，没有实现细节或独立验证，因此解锁能力与兼容范围仍属作者声明。

github · physicsdolphin · 12月30日 20:27

**「背景」** 这类工具的思路是在固件层绕过 NVIDIA GeForce 显卡对张量计算等性能的限制：它在操作系统和驱动加载之前修改特定的 UEFI 寄存器，而不是改动驱动本身（DeepWiki 的条目描述）。据第三方收录页面介绍，该项目从 USB 启动，无需刷写 VBIOS，并且断电后改动会恢复。

**「影响」** 由于改动发生在驱动加载之前，使用者必须让目标机器以 EFI 方式启动该工具，适用范围取决于主板固件的启动路径而非操作系统；同时，作者只说明在多数 RTX 20/30/40 与 GTX 16 系列上验证通过，其他型号和其他 EFI 设备需要使用者自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepwiki.com/physicsdolphin/nv-uefi-unlocker">physicsdolphin / nv - uefi - unlocker | DeepWiki</a></li>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU unlocker for Windows...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#firmware security`, `#NVIDIA GPUs`, `#Rust`, `#hardware modification`

---

<a id="item-tech-news-8"></a>
### [Jonathan Huang 发布《How LLMs Work》可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang 发布了一份面向软件工程师的图文指南，以可视化方式解释大型语言模型（LLM）的核心内部机制，帮助读者建立对 Transformer 类系统的直觉。该内容定位为技术科普，而非新模型发布或研究成果。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 这篇指南从更简单的 bigram 语言模型入手：它用一张表给出当前词之后各词出现的概率。随后指南逐步引入 token、嵌入与 Transformer 层，并用小矩阵演示注意力、query/key、旋转位置编码、因果掩码和 softmax。

**「社区讨论」** 有读者称赞其可视化与编排精美，但多位读者抱怨浅灰色文字配白色背景以及正文变暗效果伤眼，建议允许关闭变暗或按鼠标位置恢复段落亮度。另有读者质疑文中“在提示末尾重复指令可提高准确率”的说法在推理模型时代是否仍成立，认为推理 token 可起到类似作用，并希望后续补充工具调用与推理机制的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jonathanlhuang.com/llms/">How LLMs work · Jonathan Huang</a></li>
<li><a href="https://topicex.com/topics/jonathan-huang-s-visual-guide-walks-through-how-llms-work-from-tokens-and-embeddings-to-at/">Jonathan Huang&#x27;s visual guide walks through how… | Topicex</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#transformer architecture`, `#technical explainer`, `#AI education`

---

<a id="item-tech-news-9"></a>
### [用代码击败神经网络](https://trinkle23897.github.io/beating-neural-nets/) ⭐️ 7.0/10

一篇题为《Beating Neural Nets with Code》的随笔主张，在某些人工智能任务中，显式代码和逻辑可以替代甚至优于神经网络。文章的重点是论证这条路线值得认真对待，而不是宣布一个已获独立复现的通用替代方案。随后的 Hacker News 讨论集中在神经网络是否本质上只是复杂的条件逻辑、非神经方法能否扩展到高层抽象，以及文中示例是否真的摆脱了统计学习。

hackernews · piyh · 12月30日 06:35 · [社区讨论](https://news.ycombinator.com/item?id=51115249)

**「背景」** 该随笔由 Jiayi Weng 撰写，发布于 2026 年 12 月，讨论的是符号方法、程序合成与神经网络之间的架构取舍。据一则摘要报道，作者报告其使用的编程智能体生成了一个不使用神经网络或梯度下降的 ImageNet-1K 分类器，在官方验证集上取得 66.0% 的 top-1 准确率，高于 AlexNet 的 56.5%。这些数字来自对该文的二手摘要，所给材料并未说明独立复现情况。

**「社区讨论」** 评论者 charm137 认为神经网络本质上只是嵌套 if-then-else 的复杂排列，其流行很大程度上源于 GPU 这条硬件路径，而 synapsomorphy 则认为神经网络在高层抽象中提供无约束函数的能力仍有价值。YifaTian 将文章与 Stephen Wolfram 2024 年对 MLP 做离散化的研究类比，vouwfietsman 则质疑文中的“波斯猫分类器”代码看起来仍像统计学习，怀疑示例未必体现了所宣称的启发式思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agientry.com/en/articles/beating-neural-nets-with-code">Beating Neural Nets with Code | Agientry</a></li>
<li><a href="https://tldr.tech/story/8b1c5086-b2af-47df-a0cd-acdabb38538a">Beating Neural Nets with Code - TLDR</a></li>

</ul>
</details>

**标签**: `#neural networks`, `#symbolic AI`, `#program synthesis`, `#AI architecture`, `#Hacker News discussion`

---

<a id="item-tech-news-10"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，宣称工厂连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，宣称是国内首个“真实场景开箱即用”的具身模型；在 48 项开放任务评测中平均任务进度为 78.1%、成功率为 54.2%，并在小米汽车工厂拆料箱工位驱动两台机器人连续自主作业 20 小时、折叠 3,294 个料箱。小米还称，用五分之一微调数据即可达到上一代使用全量数据的表现。模型开源与 API 服务目前均属计划，尚未披露架构、独立评测或复现细节。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米此前已推出 Xiaomi-Robotics-1；据小米机器人官网，其预训练使用约 10 万小时无本体（UMI）轨迹，覆盖家庭、商业、工业和户外等 1700 多个场景。上一代的 Xiaomi-Robotics-1-5B 已在 Hugging Face 提供，其运行时客户端接收三路相机图像、自然语言指令和当前机器人状态，并返回预测的动作序列。

**「影响」** 工业用户在评估部署时，目前只能把 20 小时连续作业视为厂商自述的单一工位案例，且缺少架构、独立评测与复现细节，尚不足以判断其能否迁移到其他产线。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-1-5B">XiaomiRobotics/ Xiaomi - Robotics -1-5B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#具身智能`, `#机器人`, `#小米`, `#基础模型`, `#工业部署`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计将进一步加息，部分认为本次可加息 0.5 个百分点](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储周三公布的 12 月 8-9 日会议纪要显示，几乎所有官员认为在其基准情景下进一步加息可能是合适的；部分官员认为本次会议加息 0.5 个百分点有一定道理，但最终一致同意加息 0.25 个百分点，将联邦基金利率目标区间上调至 4%-4.25%。该次会议的利率预测（点阵图）显示 2027 年至少再加息两次，官员们还将中性利率预估上调至 3.4%，比 9 月预测高 0.2 个百分点。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 中性利率指既不刺激也不抑制经济增长的利率水平；多数官员认为通胀已连续近六年高于 2%目标且回落进展停滞，并将这一局面归因于数据中心建设相关投入需求、能源价格高企和关税传导。

**标签**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#government bonds`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研账款支付方式与实际付款周期，督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，并按照“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，明确规定大型企业从中小企业采购货物、工程、服务，应当自交付之日起 60 日内支付款项。

**「影响」** 据媒体报道，此前一汽、东风、广汽、赛力斯等 17 家重点车企已公开承诺供应商支付账期不超过 60 天，此次常态化核查与公开发布意味着整车和电池企业的回款节奏将接受定期评议，直接影响为其供货的中小供应商现金流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://www.gov.cn/zhengce/202503/content_7015644.htm">修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子...</a></li>
<li><a href="https://news.cnjiwang.com/gn/202507/3961224.html">news.cnjiwang.com/gn/202507/3961224.html</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#SME suppliers`, `#MIIT/SAMR enforcement`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖平台补贴行为规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家和骑手承担补贴成本。规范还要求平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则，并不得以长期、大额补贴排除或限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”的做法损害商家、骑手和消费者利益，并加剧非理性竞争。

**标签**: `#China regulation`, `#food delivery platforms`, `#platform economy`, `#fair competition`, `#rider and merchant rights`

---
{% endraw %}
