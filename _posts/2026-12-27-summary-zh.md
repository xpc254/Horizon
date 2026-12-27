---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 37 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [黑客借 AI 入侵 50 余家支付机构结算账户](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-2) ⭐️ 8.0/10
3. [Epoch AI：笔记本级开放模型约 11 个月后追平前沿](#item-tech-news-3) ⭐️ 7.0/10
4. [dav1d 1.6.0 发布：改进多线程调度效率](#item-tech-news-4) ⭐️ 7.0/10
5. [生物学为何挑战“算力至上”](#item-tech-news-5) ⭐️ 7.0/10
6. [Proxmox VE 容器控制台漏洞可提权至宿主机 root](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [管理者为何仍应雇佣人类工程师](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [黑客借 AI 入侵 50 余家支付机构结算账户](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

据财新 12 月 26 日报道，多位支付行业人士称，50 多家第三方支付机构银企直连业务端口的结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。攻击路径指向企业侧系统：黑客利用漏洞进入企业 ERP、OA 系统，修改系统代码后向银行下发划款指令。财新称，这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统潮中，首个中国内地案例。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连通常将企业的 ERP、OA 等内部系统与银行结算接口对接，使企业可直接向银行下发付款指令；这也意味着企业侧系统一旦失守，攻击者可能借既有支付通道发起划款。

**「影响」** 对使用银企直连的企业和接入服务方而言，关键风险在于内部业务系统与银行指令通道之间的信任边界：财新报道中一家受损企业的接口服务由上海某第三方支付机构的代理商（第四方机构）提供，说明风险可能沿第三方支付机构—代理商链条传导，相关企业需核查自身 ERP/OA 与接口服务方的权限及代码完整性。

**标签**: `#cybersecurity`, `#AI-assisted attacks`, `#payment systems`, `#enterprise security`, `#financial fraud`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并较原计划提前启动量产，首先投产八层 32 GB 版本。该版本由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较 HBM4 提升逾 20%。SK 海力士 6 月已开始为 12 层 48 GB 版本送样；彭博称，此举正值其与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）通过垂直堆叠多颗 DRAM 裸片，为 AI 加速器提供高带宽和大容量；HBM4E 是 SK 海力士在 HBM4 之后推出的下一代演进型号。

**「影响」** 对于 AI 加速器客户来说，率先量产的八层 32 GB 版本可提供一个单堆栈容量 32 GB 的选项，并采用 Advanced MR-MUF 封装和 12 纳米基底芯片。不过，12 层 48 GB 版本目前仅确认已在 6 月送样，量产时间尚未披露，因此高容量版本的供应节奏仍需观察。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor packaging`, `#Samsung competition`

---

<a id="item-tech-news-3"></a>
### [Epoch AI：笔记本级开放模型约 11 个月后追平前沿](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 7.0/10

对希望本地运行模型的开发者，Epoch AI 的一项数据分析称，可在笔记本上运行的开放权重模型约 11 个月后达到当时前沿模型的能力水平。该结论按 Epoch Capabilities Index（ECI）衡量，是一项依赖单一、受争议聚合基准的分析，Hacker News 的讨论因此质疑它是否掩盖了上下文处理、工具调用及硬件/量化限制等真实差距。

hackernews · ksec · 12月26日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**「背景」** Epoch AI 用 ECI 把 50 多项 AI 测试合并成一个分数，再据此比较不同模型的能力；其数据页称，参数量低于 400 亿的开放权重模型平均比前沿模型晚 11.2 个月达到同等 ECI 分数。Tom's Hardware 的报道补充说，这一比较对应约 48GB MacBook Pro 可运行的模型，并且分项差异并不一致：编程和科学任务落后约 5 到 7 个月，事实类任务落后两年以上。

**「影响」** 对准备用本地开放权重模型替代云端前沿模型的团队，11 个月的滞后只能当作能力到达的时间参考，不能直接当作替换时间表；实际部署前仍需按上下文长度、函数调用稳定性和内存上限做任务级验证，因为 ECI 综合分不会体现这些差异。

**「社区讨论」** Hacker News 评论集中质疑 ECI 综合分的代表性：有评论者指出，图表把 GPT-5 与 Qwen 3.8 27B 视为大致相当，但后者的上下文窗口更小、更易发生上下文崩塌、函数调用更不稳定且会陷入循环，认为用该聚合基准支撑标题不妥。也有评论从硬件和实际使用出发，称 30B 级模型常见是因为要适配现有 GPU 和 MacBook 的内存，并报告在 128GB M3 Max MacBook Pro 上用 omlx 运行 Mistral 5 Nano 体验良好，但 M5 之前的 Mac 主要受提示处理速度限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop - sized open models match frontier 11 months later | Epoch AI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts">Frontier AI capabilities reach 48GB laptops in 11 .2 months on...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#local inference`, `#model capability gap`, `#AI hardware`

---

<a id="item-tech-news-4"></a>
### [dav1d 1.6.0 发布：改进多线程调度效率](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

开源 AV1 解码器 dav1d 发布 1.6.0 版，这是“Concorde”系列的首个版本，面向集成该库的多媒体软件。围绕该版本的讨论聚焦多线程与调度效率：评论者指出，1.5.5 中每领取一个任务都会唤醒另一个线程，而后者取得锁、检查队列后通常无事可做，只能再次睡眠。该评论将这一模式与 PostgreSQL 19 之前对 LISTEN/NOTIFY 的同类优化相比较，说明此次改动针对的是无效唤醒与上下文切换。现有材料未给出具体的性能提升数字。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区维护的开源 AV1 解码器，定位为体积小、速度快、可移植且注重解码正确性的实现。1.6.0 是 Concorde 系列的第一个版本，继续对现有 AV1 解码器进行增量改进。

**「影响」** dav1d 是 VLC、Firefox 和 Chrome 等项目使用的 AV1 解码器，因此调度路径的变化会随这些项目的升级进入播放链路。集成方升级时应针对多线程解码做回归测试，因为实际收益取决于线程数与负载，现有讨论也没有给出可量化的加速比。

**「社区讨论」** 评论者 JoelJacobson 将这一问题与 PostgreSQL 在 19 之前对 LISTEN/NOTIFY 的优化相类比：大量工作花在唤醒其他线程上，而被唤醒者往往只是移动队列指针后又回去睡眠。另有评论者认为 FFmpeg 的 AV1 解码采用 dav1d 说明了这类底层优化的价值，并有人询问项目是否计划扩展到 AV2。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://xmas.codspeed.io/projects/dav2d/rules">videolan /dav2d rules · xMas Performance Challenge by CodSpeed</a></li>

</ul>
</details>

**标签**: `#AV1`, `#video decoding`, `#open source`, `#performance optimization`, `#multithreading`

---

<a id="item-tech-news-5"></a>
### [生物学为何挑战“算力至上”](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

一篇 Substack 评论文章以生物学为例，质疑“搜索、学习和算力长期必然胜过手工领域知识”的“苦涩的教训”式判断。文章没有提出新的实验或模型结果，而是从生物数据杂乱、缺少稳定抽象和系统高度复杂等角度展开论证。对关注 AI for Science 的研究者而言，这篇评论引发讨论，是因为合成生物学和时间生物学从业者在评论中补充了一线经验，同时也有人提出神经符号系统与归纳偏置可能解释部分进展。

hackernews · JohnHammersley · 12月26日 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**「背景」** 所谓“苦涩的教训”，常被概括为：依靠算力的通用方法（搜索与学习）从长期看会胜过手工设计的领域知识；这篇文章把生物学作为检验该命题的案例。评论中提到的另一条相关脉络，是认知神经科学家 Michael J. Tarr 关于自然系统归纳偏置的论文，其摘要认为自然智能通过遗传编码的归纳偏置塑造神经架构，并引导依赖经验的学习。

**「社区讨论」** 评论者从一线研究角度支持文章的怀疑：一位有五年合成生物学经验的人称生物学不存在软件式“API 边界”，DNA 是物理分子、RNA 有时也充当酶，蛋白质功能受多重因素影响；一位时间生物学家则指出，多数研究默认单时间点采样或采样时间分散，导致昼夜节律中的相位信息被抹平。另一种思路也被提出：有评论认为，近期不少实用进展来自带确定性工具和校验流程的神经符号系统或代理框架，而非单纯扩大模型与算力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Michael_J._Tarr">Michael J . Tarr - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2612.36167">[2612.36167] Inductive Biases in Natural Systems</a></li>

</ul>
</details>

**标签**: `#AI`, `#biology`, `#scientific computing`, `#bitter lesson`, `#data quality`

---

<a id="item-tech-news-6"></a>
### [Proxmox VE 容器控制台漏洞可提权至宿主机 root](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE 存在一处权限提升漏洞：已在宿主机上登录、且拥有容器控制台读取权限的用户，可借助 SPICE 终端转义以 root 身份在宿主机上执行命令。该问题需要特定的委派权限，并非从容器内部突破隔离的“容器逃逸”，因此多数部署的实际暴露面有限。受影响的部署应核查谁拥有容器控制台权限并尽快修补。

hackernews · acossta · 12月26日 17:35 · [社区讨论](https://news.ycombinator.com/item?id=51063954)

**「背景」** Proxmox VE 的容器控制台可通过 SPICE 呈现，宿主机侧的 spiceterm 进程以 root 运行，这正是权限边界的关键。CVE-2026-157312 影响 3.4.3 之前的 spiceterm，CNA 给出的 CVSS 评分为 9.9。

**「影响与处置」** 运行受影响版本的节点应将 spiceterm 升级到 3.4.3 或更高版本，并复核被委派的容器控制台权限；修复于 2026 年 12 月 22 日随公告 PSA-2026-00144-1 发布。相关修复还包含 vncterm 1.9.3，而 LibVNCServer 当时只在主分支完成修复、尚无带版本号的修复发布。

**「社区讨论」** 有评论者指出，这不是容器逃逸：攻击者必须已经能登录 Proxmox 宿主机并拥有容器的 VNC/SPICE 控制台读取权限，因此在其接触过的多数部署中属于“非事件”，但对确实委派了该权限的环境仍是严重问题。另有评论者主张用 microVM 取代 LXC/LXD 容器以缩小攻击面，认为容器隔离已不具优势；反对意见则指出 LXC 多用于 homelab 或实验测试，尚未普遍见于生产环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE - 2026 - 157312 : Console Flaw Lets... - StepSecurity</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/">CVE - 2026 - 157312 | Proxmox VE &lt;= 9.3: hypervisor... | John Jean</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#proxmox`, `#virtualization`, `#privilege-escalation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [管理者为何仍应雇佣人类工程师](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 4.0/10

rss · Sean Goedecke · 12月27日 00:00

**「背景」** 面对 LLM 编码代理，技术管理者开始考虑能否用“软件工厂”替代昂贵的软件工程师。身为工程师且自认有偏见的作者认为，目前还不到时候。

**「方案」** 作者的核心观察是，LLM 会放大使用者的专业能力：同一强模型在资深工程师手里远胜于非技术用户。模型难以可靠提出新想法，常把明显主意和坏主意混在一起并坚持错误方向；它们还会做出人类不会做的怪事，目前靠工程师定期纠偏，若撤掉人类，这些问题会随时间累积放大。至于 LLM 能否长期维护软件、或未来能否连数据迁移一起重写系统，作者认为仍是未知数；而人类团队已证明能维护盈利产品数十年。作者也承认论证多凭日常工作体验，并以演示的局限说明其不可作准：演示没有持久数据、没有客户与冲突需求、不必合规，也无需长期维护。即便最积极采用 AI 的实验室在提前数月使用模型和部署大规模代理集群的同时，仍在积极招聘人类工程师；作者据此认为，当前属于人机“半人马”协作时代。

**「启示」** 作者据此主张，人类与 LLM 的配对目前远胜于任何一方单独工作，管理者应按这一模式招聘，而不是用代理替代工程师；若真要押注“氛围编程”产品，也应等待第一个真正成功的案例。

**标签**: `#AI coding agents`, `#software engineering management`, `#LLM limitations`, `#production software`, `#engineering expertise`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；其中电子设备制造商利润同比增长 103.1%，统计局称这得益于人工智能相关设备的持续需求。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 不过 11 月当月工业企业利润同比仅增长 4.9%，较 10 月的 20.1%涨幅明显放缓。

**「影响」** 由于利润增长高度集中于 AI 相关电子设备，收益更多流向相关硬件供应链企业，而非整个工业部门。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/27/china-s-industrial-profit-growth-slows-to-3-month-low-in-november">China ’s industrial profit growth slows to 3-month low in November</a></li>
<li><a href="https://macradigest.com/china-industrial-profits-ai-boom-winners/">China Industrial Profits Rebound as AI Boom Picks... | Macra Digest</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#macroeconomic data`, `#electronics manufacturing`, `#AI hardware demand`

---
{% endraw %}
