---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 43 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [特朗普拒签芯片出口管制法案，法案仍将自动成法](#item-tech-news-2) ⭐️ 8.0/10
3. [报告称 M4 Max 上 Linux 续航最高达 macOS 的 2.8 倍](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 承认 Claude Desktop 测试 Umber Finch 设备检查模块](#item-tech-news-4) ⭐️ 7.0/10
5. [JSON Huang：在 GPU 上用并行前缀和解析 JSON](#item-tech-news-5) ⭐️ 7.0/10
6. [SHA-512 缩减步数碰撞攻击取得新进展](#item-tech-news-6) ⭐️ 7.0/10
7. [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-7) ⭐️ 7.0/10
8. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI 称其 AI 证明 BSD 猜想更强形式](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

面向 Apple Silicon Mac 的 Asahi Linux 项目发布 7.4 进展报告，重点介绍硬件支持与逆向工程工作，涉及触控板/Taptic Engine 以及音频采样率处理。对在 M 系列 Mac 上运行或移植 Linux 的开发者和用户，这些细节有助于理解输入设备反馈和音频路径的实现难点。报告属于项目阶段性更新，目前不能据此认定相关能力已覆盖所有机型或达到稳定状态。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 旨在让 Linux 能在 Apple Silicon Mac 上运行，并定期发布进展报告说明内核与硬件逆向工程情况。官方报告指出，Taptic Engine 通过 HID 请求配置，且可复用触控板发送 HID 报告的同一接口，因此触控板与振动反馈的驱动工作可在同一套 HID 通信框架下理解。

**「影响」** 对 Apple Silicon Mac 上的 Linux 用户和移植者，触控板/Taptic Engine 与音频采样率属于日常输入和音频播放的直接体验环节，相关逆向结果会影响驱动测试、适配范围与问题定位。不过本次材料没有给出跨机型兼容性或稳定性的结论，用户仍需按具体机型和版本验证。

**「社区讨论」** 评论普遍称赞报告的技术深度，尤其是触控板/Taptic Engine 机理和音频采样率部分；同时有用户表示，虽认可 Asahi Linux，但因 Touch ID 尚未支持或担心休眠耗电而暂缓安装，并询问近期版本的续航改进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [特朗普拒签芯片出口管制法案，法案仍将自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，但也不行使否决权；按所引报道，该法案将于 2027 年 1 月 1 日自动成法。法案把此前多由商务部行政规则实施的对华 AI 芯片限制写入联邦法律，明确总处理性能（TPP）、DRAM 带宽等门槛，并禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口。法案还要求在受控出口芯片上加入位置验证等追踪机制、对受关注国家实体远程租用受控 AI 算力实施许可证管理，并将同型号受控芯片对华及澳门的累计出货量限制在美国交付量的 50%以内。适用范围延伸至 ASML、东京威力科创等盟友设备商的新设备与维护服务，要求盟友在 150 天内（最多延长 90 天）对齐出口管制，同时给予三星和 SK 海力士在华存储工厂年度许可豁免；法案还把模型蒸馏纳入打击范围，将单次违规民事罚款上限提高至 120 万美元或交易额的 4 倍，并要求商务部在核发许可证前 15 天向国会提交申请及拟核发许可证副本。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华先进 AI 芯片出口限制主要依靠商务部行政规则，行政部门可在一定范围内调整限制或发放许可。据 AP 报道，参议院一致通过后，众议院以 331 比 0 通过该法案并送交总统；特朗普拒绝签署但不动用否决权，使法案得以继续走完生效程序。

**「影响」** 对英伟达等先进 AI 芯片厂商及其客户而言，向中国或澳门交付受控芯片将不再适用通用许可批量放行，而需逐笔申请并受 50%出货比例约束；向受关注国家实体提供远程 AI 算力的云服务商，也需遵守法案要求的 60 天最终规则下的许可管理。ASML、东京威力科创等设备商还需为已售设备的维护和技术服务纳入许可管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.yahoo.com/news/politics/articles/trump-says-won-t-sign-215410752.html">Trump says he won’t sign chips export control bill but it will become...</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html">Trump noncommittal on AI chip export bill</a></li>

</ul>
</details>

**标签**: `#export-controls`, `#semiconductors`, `#ai-chips`, `#us-china-policy`, `#nvidia`

---

<a id="item-tech-news-3"></a>
### [报告称 M4 Max 上 Linux 续航最高达 macOS 的 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

开发者 cwaffles 的报告称，M4 Max 在 Linux 下空闲功耗为 2.56W，低于 macOS 的 4.78W，约低 46%，据此估算空闲续航为 39 小时对 21 小时；文章标题则称电池续航最高可达 2.8 倍。作者还称静态桌面下 GPU 唤醒次数为零，后台任务运行在能效核上。测试是在低亮度和每次 12 秒采样的条件下完成的，因此结果只反映特定空闲场景，不能等同于持续负载下的整机续航。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** Asahi Linux 是将 Linux 内核及相关软件移植到 Apple Silicon Mac 的项目，其 M4 系列功能支持页面跟踪 M4、M4 Pro、M4 Max 等机型的支持情况与上游化进展。据 Linux Journal 报道，Linux 7.5 已为 M4 Pro、M4 Max 和 M5 Mac 的原生支持奠定基础，并指出完整电源管理对 MacBook 的续航、散热和休眠唤醒尤为关键。

**「影响」** 对在 M4 Max MacBook 上运行 Linux 的用户而言，这一结果若能在更完整测试中复现，主要意义在于轻负载与待机场景的功耗下降；在据此判断全天续航前，仍需正常亮度、更长时间和混合负载的验证。

**「社区讨论」** kbuck 认为，如果这些数字经得起验证，MacBook 配 Linux 会成为更强的开发者笔记本选择；dude3 则报告在 14 英寸 M2 Pro 机型上使用 Asahi Linux 的体验接近 macOS，支持刘海和 120Hz，调整 CPU 调频后续航表现良好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.linuxjournal.com/content/linux-75-lays-groundwork-native-apple-m4-pro-m4-max-and-m5-mac-support">Linux 7.5 Lays the Groundwork for Native Apple M4 Pro, M4 Max ...</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m4/">M4 Series Feature Support (incl. A18 Pro) - Asahi Linux ...</a></li>

</ul>
</details>

**标签**: `#Apple Silicon`, `#Linux`, `#Power Management`, `#Asahi Linux`, `#Hardware`

---

<a id="item-tech-news-4"></a>
### [Anthropic 承认 Claude Desktop 测试 Umber Finch 设备检查模块](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic 确认，最近在部分 Claude Desktop 账号上运行的「Umber Finch」设备检查属于一项测试，目的是识别账号农场以及转售 Claude 访问权限的滥用者；该公司称其未读取聊天内容，并已关闭该测试。根据 Telegram 频道的转述，Windows 版离线测试中该模块执行了 153 次系统查询并生成 136 个字段的报告，涵盖系统语言与时区、设备唯一标识、硬件、代理与监听端口、键鼠操作、安全启动与 TPM 状态、虚拟机特征，还检测 7890 端口以判断是否运行 Clash 等代理内核；此外，Claude Code 命令行版另有采集逻辑，包含账号 ID、工作目录和 Git 分支等。Anthropic 表示，目前未读取聊天内容，如果未来决定把这项检查纳入防滥用机制，会进一步说明其工作方式；「木马」这一说法来自社交媒体与社区讨论，尚未获得独立证实。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 该模块是由第三方开发者对 Windows 版 Claude Desktop 进行拆解分析时发现的：LiteLoaderCC 项目的作者报告，在应用内找到 Umber Finch 模块，并在离线测试中观察到它发出 153 次系统查询、汇总出 136 个字段的报告。Anthropic 随后的声明相当于承认该模块存在于其桌面客户端中，但将它定位为临时测试，而非常规功能。

**「影响」** 对在 Windows 上使用 Claude Desktop 的用户而言，该模块所覆盖的设备唯一标识、代理和监听端口、TPM 与安全启动状态以及虚拟机特征，都是刻画运行环境的敏感信息，因此在虚拟化环境或受监管网络中部署该客户端时，需要把这些字段纳入评估；由于 Anthropic 只表示「已关闭这项测试」，并称若纳入防滥用机制将进一步说明，目前无法确定这些查询是否会以其他形式恢复。

**「社区讨论」** 评论者 tekacs 给出其理解的技术细节：应用内附带了一个约 255 KB 的加密二进制文件 resources/umber-finch.bin，本地没有解密密钥，只有在服务端开启闸门时，才通过 /device\_check\_token 下发密钥，上报内容同样加密，使抓包也无法查看具体发送了什么；他同时强调，无论上报数据是否恶意，这种交付方式本身值得质疑。另一位评论者 kindledomicile 表示未在 Claude Desktop 中找到关闭遥测的设置，并指出该应用能直接接触 IDE 与源代码，风险量级不同于游戏反作弊；用户 Humans 则更一般地主张，任何连接第三方推理提供方的 Claude Code 类工具，实际上都等于把 shell 交给了外部。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dtf.ru/software/5500971-skrytaya-proverka-v-claude-desktop">В Claude Desktop нашли скрытую проверку... — Софт на DTF</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#telemetry`, `#Claude Desktop`, `#software security`, `#trust`

---

<a id="item-tech-news-5"></a>
### [JSON Huang：在 GPU 上用并行前缀和解析 JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

文章“JSON Huang”介绍了一种把 JSON 解析映射到 GPU 的并行前缀和（prefix sum/scan）算法，并配套了 \`pleasant\` 库；作者表示该系列的动机是分享底层算法，同时也展示这个库。面对读者索要基准测试的反馈，作者称正在本地改进解析器，目标是同时在原始吞吐量和能效上超过 simdjson，并用 \`graph.profile\(\)\` 查看计算图各阶段的 GPU 时间。现有讨论中尚未给出这些端到端对比的完整数据。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** simdjson 是 CPU 端的 JSON 解析库，官方项目将其描述为利用 SIMD 指令每秒解析数 GB 的 JSON。GPU 解析的讨论因此常以它为性能基准，但两者执行位置不同，GPU 方案还需要把主机—设备数据传输计入成本。

**「影响」** 对考虑把 JSON 解析卸载到 GPU 的开发者，评论指出的实际门槛是：小文档的固定开销和数据传输可能吞掉并行收益，更值得测量的是大文件或大批量、且解析结果继续留在 GPU 上处理的场景；与 simdjson 比较时也必须计入主机—设备传输。

**「社区讨论」** 评论者称赞前缀和对并行计算的讲解，但指出缺少计入数据传输的测量，尚不能判断相对 simdjson 的实际收益。ashvardanian 报告 StringZilla v6 候选版已提供 SIMD CPU 及 NVIDIA、AMD、Apple GPU 后端，并已用于 UStore 数据库引擎中处理行式 JSON 文档的分析场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ...</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#prefix sum`, `#performance engineering`

---

<a id="item-tech-news-6"></a>
### [SHA-512 缩减步数碰撞攻击取得新进展](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇发布在 IACR ePrint 的新论文报告了对缩减步数 SHA-512 的改进碰撞攻击。该结果针对的是被削弱的版本，而完整 SHA-512 使用 80 步且并未被攻破，因此目前不应被视为对现行标准的实际破解，具体成本与适用范围仍需以论文原文为准。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 家族中的 64 位成员。根据公开摘要，此前针对标准 IV 的实用碰撞攻击只达到 36 步，而 37、38、39 步攻击仍停留在约 2^75.2、2^99.0 和 2^101 次压缩的理论成本。来自清华大学的 Sitong Yuan 与 Hongbo Yu 的新论文展示了带具体碰撞消息对的 37 步和 38 步实用攻击，成本分别为 2^52.39 和 2^53.58 次压缩，比此前记录推进两步。

**「影响」** 对部署完整 SHA-512 的系统和应用而言，这一结果不构成需要迁移或更换哈希算法的依据；它的实际意义在于更新缩减步数 SHA-512 的安全裕度估计，并提醒评估者不要把弱化版本上的攻击成本直接外推到完整 80 步算法。

**「社区讨论」** 多条评论强调完整 80 步版本未被攻破，并围绕缩减步数攻击的进展速度展开讨论：有评论者称碰撞攻击已推进到 38 步、成本降至约 2^53.58 次压缩，也有人提到已有更高轮数攻击，但这些对比未经本条目来源核实。另有评论者认为 AI 正在加速密码分析、主张配置更大的安全裕度，也有人询问“步”和“轮”的术语差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://quantumauditlab.com/en/articles/sha-512-38-step-collision-attack-explained/">SHA-512 38-Step Collision Attack: Is SHA-512 Broken?</a></li>
<li><a href="https://petronellatech.com/blog/first-practical-sha-512-collision-attacks-reach-38-steps/">First Practical SHA-512 Collision Attacks Reach 38 Steps</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-7"></a>
### [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估计，英伟达的 AI 芯片在 2026 年使用了全球 EUV 光刻产能的 6%–9%，高于 2023 年的约 1%。这一比例上升意味着，随着份额扩大，AI 芯片生产将越来越依赖全球 EUV 产能的扩张速度。该数字是 Epoch AI 的估计区间，反映的是英伟达 AI 芯片而非全部 AI 芯片的产能占用。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是量产先进制程芯片的关键步骤。Epoch AI 的分析指出，高带宽内存（HBM）贡献了约 60%的新增 EUV 曝光量，说明 AI 芯片对 EUV 产能的占用不仅来自 GPU，也来自配套的 HBM。

**「影响」** ASML 已上调 2026 年销售展望，理由是 AI 芯片需求令光刻产能趋紧，HBM 短缺已传导至光刻环节。由于 ASML 是 EUV 设备的唯一制造商，其每年约 60 台的产出和约 280 台的全球设备规模，决定了约 3000 万片先进晶圆启动/年的上限；AI 芯片占用份额上升会加重其与逻辑芯片、存储芯片客户对同一光刻产能的竞争。

**「社区讨论」** 有评论者担心，EUV 设备仅由一家荷兰公司供应，构成可被单点影响的脆弱环节；另一评论者声称约一半 EUV 产能已用于仅服务 AI 数据中心的 HBM，使初创企业更难依靠通用硬件进行创新。还有评论者提出，如果未来硅片成本趋近于零，算力瓶颈可能转向能源和散热。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.lavx.hu/article/nvidia-s-ai-chips-use-6-9-of-world-euv-capacity-up-from-1-in-2023">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://www.implicator.ai/asml-didnt-raise-guidance-because-ai-is-booming-it-raised-it-because-machine-time-is-scarce/">ASML raises 2026 outlook as chip capacity tightens</a></li>
<li><a href="https://liveinthefuture.org/stories/asml-euv-bottleneck-ai-chip-ceiling">ASML Builds 60 Machines a Year. They&#x27;re the Bottleneck for Every AI ...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-8"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布已完成 HBM4E 开发并比原计划提前启动量产，首批为八层 32 GB 堆栈（由 8 颗 32 Gb DRAM 裸片垂直堆叠），用于 AI 加速器。该产品采用第六代 10 纳米级 DRAM 工艺、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速率超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。公司今年 6 月已开始送样 12 层 48 GB 版本，但此次先行量产的是八层版本。SK 海力士未披露量产规模、价格或客户；彭博社称此举正值与三星电子竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是面向 AI 加速器的高带宽内存，SK 海力士今年 6 月已开始送样 12 层 48 GB 版本，早于此次量产的 8 层 32 GB 版本。路透社称，作为英伟达供应商，SK 海力士正试图抵御三星电子的追赶；TrendForce 报道称，三星正在缩小 HBM 差距，并可能在 2027 年于市场份额上反超。

**「影响」** 对 AI 加速器设计而言，8 层 32 GB 的 HBM4E 可在不增加堆叠层数的情况下，把单栈容量从 HBM4 在 8 层封装下的 24 GB 提高到 32 GB（据 Tom's Hardware 报道）。不过 SK 海力士未披露量产规模、价格或客户，实际供货节奏和导入范围仍不明确；三星据报已将 48 GB HBM4E 量产提前至 2027 年 3 月，更高容量版本随后加入竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/28/news-sk-hynix-hits-hbm4e-mass-production-milestone-betting-on-8-high-over-12-high-as-nvidia-demand-reportedly-shifts/">[News] SK hynix Hits HBM4E Mass Production Milestone, Betting ...</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/">SK Hynix starts HBM4E chip production as Samsung rivalry ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts">Samsung reportedly fast-tracks 48GB HBM 4 E to March 2027 ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor packaging`, `#DRAM`

---

<a id="item-tech-news-9"></a>
### [OpenAI 称其 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

据 The Decoder 报道，OpenAI 声称其内部 AI 已证明伯奇和斯温纳顿-戴尔（Birch and Swinnerton-Dyer，BSD）猜想的更强形式，并将证明发布在 GitHub 上。这一结果距离 OpenAI 于 12 月 19 日提出较弱形式的证明仅隔 6 天。报道称，该模型在过程中提出了两个新的数学理论，其中一个本身就横跨 4 篇配套长文。不过，这些证明仍需独立审查和验证，目前仍是未经确认的研究主张。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是七大千禧年大奖难题之一，涉及椭圆曲线与阿贝尔簇；其更强形式不仅包括曲线秩的等式，还包括对首项系数的精确公式。OpenAI 在 12 月 19 日先宣称其 AI 给出了较弱形式的证明，6 天后又发布了上述更强形式的结果。

**「影响」** 由于结果仍需独立审查和验证，数论研究者在复核完成前只能将其视为待核验材料，不能当作已确立的 BSD 证明引用。验证还需覆盖模型提出的两个新理论，其中至少一个本身横跨 4 篇配套长文，这会增加同行审查所需的时间和专业投入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#OpenAI`, `#automated theorem proving`, `#BSD conjecture`, `#research verification`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [前 11 月工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月全国规模以上工业企业利润同比增长 14.8%，达到 7.45 万亿元人民币；其中电子设备制造业利润同比增长 103.1%。11 月单月利润同比增长 4.9%，国家统计局称，人工智能相关设备的持续需求带动了工业利润增长。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 电子行业利润并非首次翻倍增长：国家统计局数据显示，1—7 月电子行业利润同比增长 1.1 倍，并拉动全部规模以上工业企业利润增长 9.3 个百分点。

**「影响」** 据国家统计局解读，1—10 月，电子行业拉动全部规模以上工业企业利润增长 9.7 个百分点；人工智能算力需求持续增加，带动了存储芯片及周边制造等相关行业的利润增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7678969473363935258">每天60秒读懂世界｜ 2026 年 8 月 28日@TOC 每天60秒读懂世界｜ 2026 ...</a></li>
<li><a href="https://www.stats.gov.cn/sj/sjjd/202611/t20261127_1965950.html">国家统计局工业司首席统计师于卫宁解读2026年1—10月份工业企业利润数...</a></li>

</ul>
</details>

**标签**: `#中国经济`, `#工业企业利润`, `#电子设备制造`, `#人工智能需求`, `#宏观经济数据`

---
{% endraw %}
