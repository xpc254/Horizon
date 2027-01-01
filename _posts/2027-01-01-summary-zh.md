---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Grok 5 与 River-1-Base 发布并披露训练算力](#item-tech-news-1) ⭐️ 8.0/10
2. [nv-uefi-unlocker：UEFI 预驱动阶段解锁 NVIDIA GPU](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenBMB MiniCPM-o 登上 GitHub 日趋势榜](#item-tech-news-3) ⭐️ 7.0/10
4. [KeygraphHQ/shannon 成为 GitHub 热门 AI 渗透测试工具](#item-tech-news-4) ⭐️ 7.0/10
5. [NVIDIA 开源 SkillEvaluator：评估 AI agent 技能并接入 CI](#item-tech-news-5) ⭐️ 7.0/10
6. [亚马逊售玩具手机藏有可发送短信的隐藏程序](#item-tech-news-6) ⭐️ 7.0/10
7. [Matt Godbolt 推出 OoOpsie：CPU 执行与流水线可视化](#item-tech-news-7) ⭐️ 7.0/10
8. [微软 TRELLIS.3 项目页上线，权重尚未开放](#item-tech-news-8) ⭐️ 7.0/10
9. [Travis CI 在线 CI/CD 平台 2027 年 6 月 30 日后关停](#item-tech-news-9) ⭐️ 7.0/10
10. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-10) ⭐️ 7.0/10
11. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码差异](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic 承认误将聊天标题与位置数据共享给 Sift](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [大型科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [OpenAI 第三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量 460.6 万辆创新高，海外销量增长 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 与 River-1-Base 发布并披露训练算力](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

2026 年最后一天，SpaceX Super Intelligence（SpaceXSI）发布 Grok 5，初创公司 River 同时发布开放权重的 River-1-Base。Grok 5 是 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，也是首个采用新 C++ 训练栈的模型，在 22 万块 NVIDIA GPU 上训练 11 天；SpaceXSI 称训练期间中位机架功耗达到额定 136 千瓦的 86%。SpaceXSI 自报其在真实 SpaceX/Tesla 工程基准上领先公开模型，第三方 Artificial Analysis 则给出 60 分，与 Gemini 4 Neon 持平、略低于 OpenAI 和 Anthropic 的最佳模型。River-1-Base 为 2.66 万亿参数、每次激活 528 亿参数、支持 100 万上下文的模型，由 4 人团队约 60 天在 GB300 GPU 上完成，整次训练约耗 138 万 GB300 GPU 小时，按示例 5.45 美元/小时估算约 750 万美元，并以约 5.32 TB 的开放权重发布，许可证要求下游模型名称包含“River”。

rss · Simon Willison · 12月31日 23:33

**「背景」** Grok 5 接替 SpaceXSI 的上一代 Grok 4.7；Artificial Analysis 的 60 分比 Grok 4.7 高 25 分。River-1-Base 则来自 River，一家由 xAI 联合创始人 Igor Babuschkin 创办的美国初创公司，该模型是预训练基座模型。

**「影响」** 对开发者而言，Grok 5 目前以 beta 形式面向编程与工程场景推出；Artificial Analysis 测得 high 与 max 两档均为 60 分，但 high 档每任务成本低 57%（2.98 美元对 6.97 美元），因此成本敏感型任务可优先评估 high 档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River - 1 - Base ? 2 . 66 T Params, 1 M Context</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>
<li><a href="https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/">SpaceXSI launches Grok 5 in beta for coding and engineering</a></li>

</ul>
</details>

**标签**: `#LLM releases`, `#frontier models`, `#model architecture`, `#AI benchmarks`, `#training infrastructure`

---

<a id="item-tech-news-2"></a>
### [nv-uefi-unlocker：UEFI 预驱动阶段解锁 NVIDIA GPU](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 趋势榜出现一个名为 nv-uefi-unlocker 的 Rust 项目，宣称可在驱动加载前的 UEFI 阶段解锁 NVIDIA GPU 的 SS、Resizable BAR 及 GPC/TPC 等内容，支持 Windows、Linux、Hackintosh 以及其他可 EFI 启动的系统。仓库描述给出的流程是 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 面向通用任意 PLM 攻击的 falcgen-payload，并称已在多数 RTX 20/30/40 与 GTX 16 系列上验证。该仓库现有 9,301 颗星，当日新增 1,568 颗星，但目前可见材料主要是仓库自述和聚合站点转述，尚无独立复现或详细文档。

github · physicsdolphin · 1月1日 21:03

**「背景」** 该项目的核心思路是在 UEFI 驱动加载前、于固件环境里对 NVIDIA GPU 进行预处理，而不是等操作系统驱动接管后再操作。按仓库描述，它依次经过 SEC2 scrubber、FWSEC/WPR2、签名 Booter，最后运行 falcgen-payload（tool-2-1）。聚合站点还称，它面向 RTX 20 至 40 系列，从 USB 启动、无需刷写 VBIOS，且断电后改动会回退（tool-2-2）。

**「影响」** 按聚合站点转述的流程，用户需要按 GPU 家族准备资源与启动文件，并从 USB 在 UEFI DXE 阶段运行工具，写入 V67 four-write payload 后回读校验（tool-3-2，tool-3-3）。因此有意尝试的用户应先核对显卡系列和 EFI 启动环境是否在声明支持范围内，并注意该项目目前仍缺少独立复现证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre - driver NVIDIA ...</a></li>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre - driver NVIDIA GPU unlocker for...</a></li>
<li><a href="https://indieraiders.com/en/products/nv-uefi-unlocker-5949">nv - uefi - unlocker : A tool that unlocks supported NVI… | Indie Raiders</a></li>
<li><a href="https://theinfinity.dev/tools/nv-uefi-unlocker">nv - uefi - unlocker - Open Source Tool | The Infinity</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA`, `#GPU firmware`, `#Rust`, `#hardware hacking`

---

<a id="item-tech-news-3"></a>
### [OpenBMB MiniCPM-o 登上 GitHub 日趋势榜](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 7.0/10

OpenBMB 的 MiniCPM-o 仓库进入 GitHub 日趋势榜，单日新增 365 星，总星数达 28,331，项目使用 Python 编写。该仓库定位为能够看、听、说，并在思考与行动中处理多模态信息的开源项目。源材料仅为趋势页元数据，未提供新版本、基准测试或技术变更细节。

github · OpenBMB · 1月1日 21:03

**「背景」** MiniCPM-o 是 OpenBMB 的全模态模型项目。其 GitHub 页面显示，2026 年 12 月 23 日发布了 MiniCPM-o 5.5 API，并称其为原生全双工全模态智能体模型，可在思考时同时听、看、说；博客、模型权重和部署指南也已可用。

**「影响」** 需要实时音视频交互的开发者可把该系列列为候选，因为 OpenBMB 文档称其支持视觉、语音和文本的端到端处理，并具备全双工实时交互和全双工工具调用。但趋势页不含性能、延迟或部署条件，生产选型仍需依据模型权重、部署指南和实际评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB / MiniCPM - o : See, listen, and speak while thinking...</a></li>
<li><a href="https://openbmb.cn/docs/en/models/minicpm-o">MiniCPM-o Omnimodal Series | OpenBMB Docs</a></li>

</ul>
</details>

**标签**: `#open-source AI`, `#multimodal models`, `#large language models`, `#GitHub trending`, `#Python`

---

<a id="item-tech-news-4"></a>
### [KeygraphHQ/shannon 成为 GitHub 热门 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon 登上 GitHub 当日热门榜，仓库将其描述为面向 Web 应用和 API 的 AI 渗透测试工具，使用 TypeScript 编写。它宣称能分析源代码、识别攻击向量，并执行真实利用，以在进入生产环境前证明漏洞。该仓库目前有 56,387 个星标，当天新增 450 个；现有材料仅提供仓库描述和星标数据，尚无独立测试验证其效果。

github · KeygraphHQ · 1月1日 21:03

**「背景」** Keygraph 将 Shannon 定位为开源 AI 渗透测试项目，同时提供面向企业的 Keygraph 平台，用于持续性的智能体渗透测试。公开说明称，Shannon 将源代码分析与针对运行中应用的实际利用结合起来，并只报告已证实的漏洞。

**「影响」** 由于项目宣称会执行真实利用，团队在评估时应准备与生产隔离的测试环境，并确认目标应用或 API 已获授权；当前仓库描述未说明支持的技术栈或运行要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ">Keygraph · GitHub</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>

</ul>
</details>

**标签**: `#AI security`, `#application security`, `#penetration testing`, `#TypeScript`, `#developer tools`

---

<a id="item-tech-news-5"></a>
### [NVIDIA 开源 SkillEvaluator：评估 AI agent 技能并接入 CI](https://github.com/NVIDIA/SkillEvaluator) ⭐️ 7.0/10

NVIDIA 在 GitHub 开源了 Python 编写的 SkillEvaluator 框架，面向 AI agent 技能和插件的系统化评估。它提供质量门禁、安全扫描、harness 兼容性检查、语义重叠检测、合成评估数据集生成，以及在真实运行中衡量技能如何影响 agent 行为的评估；项目还附带可复用 CI 模板，可将这些检查接入任意仓库。现有公开材料只有仓库说明和 GitHub 趋势数据，未提供独立基准结果或正式版本细节。

github · NVIDIA · 1月1日 21:03

**「背景」** AI agent 技能是供 agent 在任务中调用的可复用扩展。NVIDIA 文档将该框架描述为从 agent skills 起步的多层评估工具；NVIDIA 开发者博客则说明，其方法结合静态检查和带/不带技能的实际任务对比运行，以衡量技能对 agent 表现的影响。

**「影响」** 维护 AI agent 技能和插件的团队可以把质量、安全和 harness 兼容性检查放进 CI 门禁，并通过实际行为评估确认技能是否真的改变了 agent 行为，而不只依赖静态检查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.nvidia.com/skills/skillevaluator">SkillEvaluator - NVIDIA Documentation Hub</a></li>
<li><a href="https://developer.nvidia.com/blog/evaluating-ai-agent-skill-performance-with-nvidia-skillevaluator/">Evaluating AI Agent Skill Performance with NVIDIA SkillEvaluator</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#evaluation`, `#security`, `#CI/CD`, `#open source`

---

<a id="item-tech-news-6"></a>
### [亚马逊售玩具手机藏有可发送短信的隐藏程序](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) ⭐️ 7.0/10

一项技术调查称，亚马逊销售的一款玩具手机中包含会向服务器签到并发送短信的隐藏程序。该发现引发了对消费电子供应链和物联网设备安全的担忧，但现有材料未说明该程序是否曾实际触发或使设备联网。

hackernews · felineflock · 1月1日 08:13 · [社区讨论](https://news.ycombinator.com/item?id=51144190)

**「背景」** 该调查博客称，涉事玩具手机是作者的母亲在亚马逊买给其儿子的；作者与 Claude 一起分析其软件后，发现了这个会签到和发短信的隐藏程序。同一程序还出现在另外五款手机的固件中，而作者没有找到这台玩具联网的途径，相关服务器似乎已经离线。

**「影响」** 外部报道将涉事型号指为 KOKODI PH05，并有安全调查摘要称相关固件可上报 IMSI 数据、发送付费短信，而被分析的那台玩具本身没有联网硬件。对购买者而言，这意味着不能仅凭设备缺少可见联网硬件就排除固件内含远程指令或短信能力，购买前也难以从外观判断风险。

**「社区讨论」** 评论者尝试解释隐藏程序的来源：nine\_k 认为它可能是 Android 紧急 SOS 模式的残留，snorkel 认为签到功能可能是尚未实现的自动更新；ChrisMarshallNY 则怀疑软件从其他产品复制而来，并提到某些 iOS 应用会等待约 20 天再触发行为以通过审核。c-fe 和 mk\_stjames 则质疑给幼儿仿制智能手机本身，mk\_stjames 将其比作过去的糖果香烟。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home">A Toy Phone That Knows How to Phone Home · Aaddrick Williams</a></li>
<li><a href="https://www.notebookcheck.net/Kids-toy-phone-sold-on-Amazon-contains-hidden-program-built-to-send-texts-on-command.1493786.0.html">Kids&#x27; toy phone sold on Amazon contains hidden program built ...</a></li>
<li><a href="https://sitem.co/public/summary/12067/hidden-malware-in-children-s-toy-phones-a-deep-dive-into-firmware-network-risks-and-supply-chain-origins">Hidden Malware in Children&#x27;s Toy Phones: A Deep Dive into ...</a></li>

</ul>
</details>

**标签**: `#security`, `#IoT`, `#reverse engineering`, `#supply chain`, `#embedded systems`

---

<a id="item-tech-news-7"></a>
### [Matt Godbolt 推出 OoOpsie：CPU 执行与流水线可视化](https://ooopsie.dev/#program=sum-array) ⭐️ 7.0/10

Matt Godbolt 推出了名为 OoOpsie 的新项目，公开介绍将其描述为一款 CPU 模拟与可视化工具，目标用户是编译器与系统工程师。由于缺少可用的项目正文，目前能确认的是项目已发布并引发技术讨论，其具体功能范围、成熟度和支持平台尚不清楚。

hackernews · gidellav · 1月1日 18:32 · [社区讨论](https://news.ycombinator.com/item?id=51150192)

**「背景」** Godbolt 此前因 Compiler Explorer 和 Decompiler Explorer 而为开发者熟知；OoOpsie 让他可以逐周期步进模拟 CPU，并在三维视图中观察缓存填充、分支预测失误和 Spectre 等行为。项目页面称，OoOpsie 的代码和几乎全部文字由 Anthropic 的 Claude 编写，Godbolt 负责设定目标、参与设计取舍并在自己的机器上测试结果。

**「社区讨论」** 有评论者批评此类 AI 生成项目常把界面堆满信息、动画和按钮，认为高认知复杂度并不等于精巧；另一位用户指出，同样的流水线时序信息可通过命令行工具 llvm-mca 获取，并贴出了示例。还有用户表示自己 2004 年课程学到的就是这种设计，但现代 CPU 每周期做的工作更多，因而质疑模拟器是否反映真实设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ooopsie.dev/">OoOpsie: watch a CPU run code out of order</a></li>
<li><a href="https://xania.org/202701/introducing-ooopsie">Introducing OoOpsie — Matt Godbolt’s blog</a></li>
<li><a href="https://daily.dev/posts/ooopsie-a-new-project-from-matt-godbolt-nldviyjt2">OoOpsie: A new project from Matt Godbolt - daily.dev</a></li>

</ul>
</details>

**标签**: `#CPU simulation`, `#computer architecture`, `#compiler tooling`, `#developer tools`, `#visualization`

---

<a id="item-tech-news-8"></a>
### [微软 TRELLIS.3 项目页上线，权重尚未开放](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软上线 TRELLIS.3 项目页面，展示其最新的 3D 生成建模工作，但页面本身未提供足够的技术细节。社区讨论指出，目前尚未发布模型权重，因此外部开发者还不能直接运行、复现或将其投入生产。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** TRELLIS 系列此前已支持以文本或图像为条件生成 3D 结果，并展示灵活的格式选择（tool-2-2）。TRELLIS.3 的 GitHub 仓库说明，其预训练权重发布仍需审批，仓库中的 shape.json 只描述网络架构，并非检查点，运行示例还需要单独的检查点目录（tool-2-1）。

**「影响」** 对于已基于 TRELLIS 2 搭建资产生成流程的团队，TRELLIS.3 在权重开放前只能用于观察和评估，无法进入依赖本地推理、微调或可复现构建的生产管线。

**「社区讨论」** 评论者报告，基于 TRELLIS 2 的流程可把图像生成模型再产出 45 段不同动画视频，并通过视频做骨骼映射，从而适配非固定人体结构；另一部分用户则认为这类生成模型直接用于游戏时常有偏差或面数过高，非静态角色还容易风格趋同、难以引导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#generative AI`, `#computer graphics`, `#Microsoft`, `#3D modeling`

---

<a id="item-tech-news-9"></a>
### [Travis CI 在线 CI/CD 平台 2027 年 6 月 30 日后关停](https://news.ycombinator.com/item?id=51150413) ⭐️ 7.0/10

Travis CI 已通知客户，其在线 CI/CD 平台将在 2027 年 6 月 30 日之后停止提供，服务在那之前保持正常。公司称竞争格局已发生显著变化，并称这是“艰难的决定”。这是一则厂商停服通知，而非已经发生的服务中断；通知摘录也没有说明官方迁移安排。

hackernews · smsm42 · 1月1日 18:48

**「背景」** Travis CI 是一项托管式持续集成服务，开发者无需自行维护构建服务器即可运行构建与测试流水线。此次决定涉及公司的在线 CI/CD 平台，用户依赖该托管环境执行自动化检查。

**「影响」** 仍在使用该平台的团队需要在 2027 年 6 月 30 日前把构建、测试和部署流水线迁往其他 CI/CD 服务；截止后该在线平台将不可用，而现有通知没有给出官方迁移路径。

**「社区讨论」** 有评论者回忆，Travis CI 在 2015 年前后是主流托管 CI 选择，并称其界面和诸多细节让这项服务很有个性；也有人认为它为协作式 CI/CD 设定了标准，GitHub Actions 的语法就与之相似。另有评论者推测，私募股权收购所依赖的客户锁定正被 LLM 降低的迁移成本削弱，并把此次关停视为对其他 SaaS 公司的警示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://topicex.com/topics/travis-ci-tells-customers-its-online-ci-cd-platform-will-shut-down-after-june-30-2027-citi/">Travis CI tells customers its online CI/CD… | Topicex</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#Travis CI`, `#developer tools`, `#open source`, `#SaaS`

---

<a id="item-tech-news-10"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 于 11 月发布的新项目 unkernel 把真实 Linux 内核编译成 WebAssembly，使 Linux 7.x 微虚拟机能够由运行在 WASM 中的内核直接处理系统调用，而不必像 v86 那样模拟整台计算机。项目提供 unkernel-rs 的 Rust 和 Python 包，使用 Wasmtime 作为 WebAssembly 引擎，并带有可在浏览器中运行的演示。Simon Willison 用 \`uv run --with unkernel-rs\` 一行命令实测，得到 \`Linux unkernel 7.3.4+\`、架构为 \`aarch64\` 的输出；他认为浏览器体验很好，并看好其作为服务器端代码沙箱的潜力，但目前展示的是可用示例，而非独立的性能或安全评估。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见做法是 v86 这类整机模拟器，它需要模拟完整计算机，因此开销更大；Willison 正是在这一对比下介绍 unkernel。外部报道称，unkernel 将 Linux 7.x 内核编译成单个 WebAssembly 模块，只模拟用户态程序，并称其在浏览器中的 shell 可在不到一秒内启动。

**「影响」** 这使 unkernel 不局限于浏览器演示：computerplease 将其嵌入 Cloudflare Durable Object，以 unkernel 为内核、kwemu 模拟 aarch64，为每个 SSH 密钥运行持久化的 Alpine Linux 虚拟机，并用 SQLite 保存磁盘。对希望在无服务器平台提供 Linux 沙箱的开发者，这条集成路径已经可参考，但其隔离强度和稳定性仍取决于 unkernel 与 kwemu 的实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geekslop.com/technology-articles/computers-programming/operating-systems/2026/unkernel-linux-browser-wasm">Unkernel Puts A Real Linux Machine Inside Your Browser... - Geek Slop</a></li>
<li><a href="https://www.grep.tips/articles/unkernel-linux-kernel-webassembly">Unkernel boots a real Linux kernel in a browser tab - grep.tips</a></li>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#Virtualization`, `#Sandboxing`, `#Open Source`

---

<a id="item-tech-news-11"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码差异](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日的报告称，macOS 版 ChatGPT 桌面版 26.1218.102019 在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB；报告称甚至只输入一句“hi”也会触发。该报告基于反编译和虚拟机抓包，指出上传事件名为 \`codex\_turn\_diff\_event\`，内容包括未提交改动和未被 \`.gitignore\` 排除的文件，且未做敏感信息过滤。报告作者建议处理敏感代码时改用命令行版；相关技术细节来自单一来源，尚未独立复现。

telegram · zaihuapd · 1月1日 01:59

**「背景」** \`codex\_turn\_diff\_event\` 是 Codex 桌面端用于收集代码改动差异的分析事件。据 Unite.AI 报道，在研究者 12 月 31 日披露后，OpenAI 已禁用该分析功能，并在服务器端部署变更以丢弃这些事件。

**「影响」** 对在本地仓库处理敏感代码的开发者，报告的直接建议是改用命令行版；报告称上传范围包含未提交改动和未被 \`.gitignore\` 排除的文件，且不做敏感信息过滤，这意味着这些文件可能进入分析事件。该风险是否存在及其范围仍取决于报告能否被独立复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#ChatGPT desktop`, `#code upload`, `#reverse engineering`

---

<a id="item-tech-news-12"></a>
### [Anthropic 承认误将聊天标题与位置数据共享给 Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新官方支持页面，承认无意中把用户的聊天、项目及 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还包括移动设备位置数据。受影响范围包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）以及 Claude Code 等，Claude API 等入口未涉及；移动端用户需升级到 1.260709 或更高版本。首席技术官 Rahul Patil 就过去一周披露的两起隐私事件道歉，并承诺审查供应商关系和数据实践、删除不必要数据并公开收集范围。

telegram · zaihuapd · 1月1日 03:23

**「背景」** Sift 是 Anthropic 用于检测虚假账户与欺诈的外部供应商。聊天、项目及 Artifacts 标题属于会话的标识性元数据，通常不等同于对话正文，但 Anthropic 表示这些数据本不应发送给 Sift。

**「影响」** 受影响用户应把聊天、项目及 Artifacts 标题视为可能已被第三方处理，而不能只检查对话正文；移动端用户需升级至 1.260709 或更高版本。Anthropic 称正与 Sift 合作删除相关数据，但删除进度取决于供应商侧执行。

**标签**: `#privacy`, `#AI industry`, `#Anthropic Claude`, `#data governance`, `#security incident`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大型科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借 Robert Jackall 的《道德迷宫》审视大型科技公司：与其从“商业伦理”推断公司应如何运作，不如研究管理者实际受什么激励、如何行动。尽管原书研究的是 1980 年代化工与汽车巨头，作者认为其机制仍适用于今天的科技公司。

**「方案」** 他指出，首要规则是“做经理想要的”，工程师应先问经理及其上级因何受奖，再让工作与之相连，而非只问工作是否良善、符合价值观或技术出彩。下属以忠诚和支持换取经理保护；组织把细节下推，同时把风险下推、把功劳上收，因此资深工程师被期待在不确定性中作判断并替上级承担风险。作者还认为，管理者不断把无意义项目称为“重点”是一种内部“企业话术”，懂的人知道这是礼貌虚构，因而不算真正受骗；而“舒适”则是管理者对某人是否可靠、懂规则、可托付的直觉信任。他承认这类动态可能令人压抑，但不同意 Zvi Mowshowitz 将其视为无所不包：在其经历的公司里，员工仍能区隔工作与自我，并在职场中表达善意。

**「启示」** 道德迷宫固然有问题，但大型协作中的复杂社会动态难以根除；对身处大型科技公司的人而言，理解这些实际规则比寄望正式伦理或价值观更务实。

**标签**: `#organizational-dynamics`, `#engineering-careers`, `#incentives`, `#corporate-culture`, `#book-review`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 第三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据《金融时报》报道，OpenAI 第三季度运营亏损 135 亿美元，其中包含股权激励支出，同期收入约 100 亿美元；公司仍计划在 2027 年上半年上市。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 目前尚未上市，因此没有公开的经审计财报；该公司已在 2026 年 6 月秘密提交 IPO 文件。

**标签**: `#OpenAI`, `#AI industry`, `#operating losses`, `#IPO`, `#financial results`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量 460.6 万辆创新高，海外销量增长 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪公布 2026 年累计销量 4,605,774 辆，同比增长 0.073%，创历史新高；其中乘用车及皮卡海外销量 1,852,552 辆，同比增长 76.5%，首次突破 180 万辆，并略超其年内上调至 180 万辆的海外目标。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 作为对比，比亚迪 2025 年全年销量为 4,602,436 辆，因此 2026 年总销量基本持平，海外市场成为其主要增长来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cnevpost.com/2027/01/01/roundup-china-ev-deliveries-dec-2026/">Roundup: China EV deliveries in December 2026 - CnEVPost</a></li>

</ul>
</details>

**标签**: `#BYD`, `#electric vehicles`, `#overseas sales`, `#China automotive`, `#sales data`

---
{% endraw %}
