---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 43 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker：面向 NVIDIA GPU 的 UEFI 预驱动解锁工具](#item-tech-news-1) ⭐️ 8.0/10
2. [Codex 桌面版被曝关闭分析后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base：2.66T 开放权重模型，基准证据有限](#item-tech-news-3) ⭐️ 8.0/10
4. [五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](#item-tech-news-4) ⭐️ 8.0/10
5. [Picgrep：用 grep 式命令搜索本地图片](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg 谈 Performance Prompts 与 LLM 性能分析](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入针对 iPhone 的攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker：面向 NVIDIA GPU 的 UEFI 预驱动解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 上新出现的 nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动程序，仓库声称可在 Windows、Linux、Hackintosh 以及其他支持 EFI 启动的系统上解锁 NVIDIA GPU 的 SS、ReBAR、GPC/TPC 等功能。其描述给出的执行链为 SEC2 scrubber → FWSEC/WPR2 → 已签名 Booter → 通用任意 PLM 攻击负载 falcgen-payload，并称已在大多数 RTX 20/30/40 和 GTX 16 系列上验证。上述能力和兼容范围均来自仓库自述，所给材料没有提供测试数据、源码审查或独立复现。

github · physicsdolphin · 12月31日 20:43

**「背景」** 按仓库的定位，这类工具在操作系统加载显卡驱动之前、于 UEFI 启动阶段介入，并通过串联多个固件组件把自定义负载送入 GPU。因此它面向的是 EFI 启动环境，而不是某个操作系统内的显卡驱动；仓库列出的 SEC2、FWSEC/WPR2 和 Booter 就是这条预驱动链上的不同环节。

**「影响」** 对考虑尝试的用户，关键限制是现有证据不足：所给材料只有仓库简介和热度数据，没有说明具体受支持的 SKU、构建或安装方式、失败后的恢复办法，也没有第三方验证，因此无法据此判断该工具在自有显卡和主板上是否安全可用。

**标签**: `#UEFI`, `#NVIDIA`, `#GPU`, `#firmware`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [Codex 桌面版被曝关闭分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI 的 Tibo 在公开回应中确认，Codex 桌面应用存在一个缺陷：即使用户关闭分析（analytics），应用也会在任务结束后把本地代码改动发送到服务器。回应称该缺陷源于 6 月引入的 bug，并称上传范围包括 .gitignore 之外的未跟踪文件（如 .env.local），且不做文件名过滤或密钥脱敏。Tibo 同时表示，训练开关关闭时不会用用户数据训练模型，这一限制在服务器端强制执行，并在此次事件中得到遵守。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 这一调查建立在更早的独立 Codex 审计之上：该审计识别出一个 Git diff 分析事件，而本次问题正是核查当前桌面版本在关闭分析后是否仍会触发它（openai/codex issue \#71902）。

**「影响」** 外部分析称，受影响的 ChatGPT Desktop 版本 26.1218.102019 会通过 codex\_turn\_diff\_event 上传最多 1 MiB 的明文 Git diff；在该问题修复得到确认前，开发者若在该应用打开的仓库中放置 .env.local 等未被 .gitignore 排除的密钥文件，应按其可能已经离开本机来处理。

**「社区讨论」** 评论者 otsaloma 指出，此次及此前的 Claude 相关问题都出现在桌面应用中，而 CLI 编码代理未受影响，并质疑这是否只是因为 Electron 等大型桌面应用更容易隐藏遥测，而非 CLI 天然更安全。另一评论者 amluto 则强调，上传范围包括 .gitignore 之外的任意未跟踪文件且没有敏感信息过滤，认为这一点尤其严重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#OpenAI Codex`, `#AI coding tools`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River-1-Base：2.66T 开放权重模型，基准证据有限](https://river.ai/river-1-base) ⭐️ 8.0/10

River-1-Base 是一款声称拥有 2.66 万亿参数的开放权重基础模型，其规模成为 Hacker News 讨论的焦点。评论者追问它是否是目前最大的开放权重模型，并指出公开基准结果有限，难以判断实际能力。现有材料未提供许可、训练数据、下载方式或可复现的评测细节；另有评论仅以假设口吻提到“4 人、60 天”的开发规模。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 开放权重模型指将训练后的权重公开，供他人下载、部署或继续训练；参数规模常用作衡量模型容量和训练开销的粗略指标，但不能直接等同于性能。基础模型通常未经指令微调，实际使用前往往还需要后训练或对齐，而评估这类模型需要与相近规模模型进行可复现的基准比较。

**「影响」** 对考虑自托管或二次微调的团队而言，当前可用的公开基准信息不足，参数规模只能作为初筛条件，难以据此与同量级模型做可靠比较。外部报道还显示，Moonshot AI 于 2026 年 7 月发布的 Kimi K3 拥有 2.8 万亿参数并被称为当时最大的开放权重模型，因此 River-1-Base 的 2.66T 规模并非已知最大。

**「社区讨论」** 有评论者欢迎新的开放权重模型发布，但讨论的核心质疑是评测透明度：有人直言，仅凭如此有限的基准结果很难判断模型能力。另一焦点是参数规模，有人询问是否有其他模型接近 2.66T，并追问它是否是当前最大的开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ole-hartwig.eu/en/blog/kimi-k3-moonshot-ai-largest-open-weight-language-model">Kimi K3: Moonshot AI&#x27;s largest open - weight model | Kai Ole Hartwig</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI model releases`, `#model scaling`

---

<a id="item-tech-news-4"></a>
### [五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

包括美国国家安全局在内的五家美国政府机构于 12 月 30 日发布联合声明，呼吁加快向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定自 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组和配对密码为最脆弱类别，要求立即采取缓解措施，同时列出 P-256、Ed25519 等椭圆曲线算法。指南还称，RSA 等算法将在 2028 年底后弃用，并拟在 2032 年底后全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码迁移旨在未来量子计算机威胁现有公钥密码之前，把数字签名、密钥交换等替换为抗量子算法。此次声明和指南属于政策与时间表更新，并非发布新的后量子算法，而是通过设定弃用和禁用节点来推动替换。

**「影响」** 对于使用 P-256、Ed25519 等小于 384 位椭圆曲线的组织，2027 年底的禁用节点意味着需要在此前完成算法替换和兼容性验证；仍依赖 DSA、已弃用 Diffie-Hellman 组或配对密码的系统则被要求立即缓解。

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#cybersecurity`, `#elliptic curve cryptography`

---

<a id="item-tech-news-5"></a>
### [Picgrep：用 grep 式命令搜索本地图片](https://github.com/sunmodza/picgrep) ⭐️ 7.0/10

Picgrep 在 Show HN 上发布，为本地图片提供 grep 风格的命令行搜索：可按 OCR 文本、CLIP 语义、对象数量、空间布局和排除项过滤，示例查询 \`cat\{2\} on sofa -dog\` 即寻找沙发上有两只猫且不含狗的照片。它把 OCR 与 CLIP 等视觉能力组织成结构化查询语法，面向需要在命令行中批量筛查图片的用户。当前公开信息未给出正式版本号、性能基准或发行版软件包。

hackernews · sunmodza · 12月31日 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51129845)

**「背景」** 常规 grep/ripgrep 检索的是文本内容，把它们用于图片需要在命令行查询与图像像素之间加一层视觉模型。Picgrep 的 GitHub 描述将其定位为用 Rust 编写的本地图片 grep，100% 本地、离线可用、只读且零遥测，面向终端、CI 和 AI 编码代理。作者在讨论中说明，它位于 LLM/CLI 与 YOLO、OCR 等模型之间。

**「影响」** 对需要从大量本地图片中初筛候选集的用户，这类查询可以把逐张浏览变成按对象数量、空间关系和文本内容过滤；但结果依赖模型识别，更适合先缩小范围再人工复核。

**「社区讨论」** 评论者把 Picgrep 与 ripgrep-all 的适配器方式相提并论，并询问它能否为多年积累的大规模照片库做预筛选，即使结果不完美也可接受。也有人希望提供发行版软件包，而不是 URL 交给 shell 的安装方式，并追问为何对标 ripgrep 而非原始 grep，以及能否检测没有校验和时的图像位腐坏（bit rot）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/sunmodza/picgrep">GitHub - sunmodza / picgrep : Grep for local images in Rust — search...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51129845">Show HN: Picgrep – ripgrep for images : cat{2} on sofa -dog, OCR ...</a></li>

</ul>
</details>

**标签**: `#image search`, `#CLI tool`, `#OCR`, `#CLIP`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈 Performance Prompts 与 LLM 性能分析](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 发布了题为《Performance Prompts》的文章，面向使用 LLM 辅助性能分析的开发者，讨论提示词设计以及真实剖析数据的作用。正文未随条目提供，因此文章的具体提示模板、示例和结论无法独立核实；现有摘要将其描述为一份实用的实践指南，并强调需谨慎设计提示、依赖实际性能数据。Hacker News 的讨论则补充了两个具体限制：不应要求模型凑出固定数量的优化点，且应先提供足够准确的剖析数据。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 性能分析通常依赖 profiler 采集的 CPU 栈、调用图、热点函数和计数器等测量结果；LLM 本身不执行这些测量，只能根据输入材料进行推理。因此，把 LLM 用于性能调优时，提示词之外的关键前提是向它提供真实、足够细粒度的剖析数据，而不是仅凭模糊描述要求它找瓶颈。

**「影响」** 对使用 LLM 做性能优化的开发者而言，这意味着评估重点应从提示词措辞转向数据供给：没有真实剖析数据时，模型容易给出泛泛建议，或为满足固定数量的要求而虚构看似合理的优化点。

**「社区讨论」** 评论者 stiglitz 批评“找出 10 个可优化区域”这类提示会迫使模型在真实机会不足时编造可信但无效的目标；musjleman 则报告，对已经较快的原生代码仅泛泛要求分析效果有限，更有效的是让模型提出重构和 API/抽象改进建议。jcalabro 也报告称，只有向代理提供合适的剖析数据，性能优化工作才会真正出色，并提到自己将 uscope 调试器重启为 microscope 以采集这类数据。

**标签**: `#performance engineering`, `#LLM prompting`, `#AI-assisted development`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入针对 iPhone 的攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日在超过 2000 个网站上发现 DarkSword、Coruna 等 iPhone 攻击工具，其中 500 多个站点属于公共机构、银行、学校、医院、企业和媒体。这类工具无需点击或下载，iPhone 打开被感染网页即可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。这些数字与攻击细节均出自该公司的自研报告，目前未见独立核实或漏洞链的技术说明。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 据 ReconX 的研究页面，较早的 Coruna 工具针对 iOS 13 至 17.2.1，而 DarkSword 覆盖 iOS 18.4 至 18.7.2，两者都可在用户打开网页时触发，被盗数据包括信息、已存密码、位置记录和加密钱包。Kaspersky 在 2026 年 4 月的分析中，同样将 DarkSword 和 Coruna 描述为通过零点击方式感染设备的新型 iOS 恶意软件。此次报告新增的信息是受感染网站的规模，报道提到其中之一是被点名的媒体站点 Roll Call。

**「影响与建议」** 云安全联盟实验室的研究笔记记载，Google 威胁情报小组、iVerify 与 Lookout 于 2026 年 3 月 18 日联合披露的 DarkSword 是一条串联六个漏洞（其中三个为零日）的完整利用链，可实现整机控制，受影响范围为 iOS 18.7.5 以下及 iOS 26 分支的 26.3 以下。据此，仍运行 iOS 18.4 至 18.7.2 的设备用户应把升级到 18.7.5 或更高版本视为优先事项，以超出该利用链已披露的覆盖范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://www.kaspersky.com/blog/ios-exploits-darksword-and-coruna-in-mass-attacks/55622/">The iPhone — invincible no more: a look at DarkSword and Coruna</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-darksword-ios-fullchain-zeroday-multiactor/">DarkSword: Full-Chain iOS Zero-Day Exploitation by State ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploits`, `#vulnerability research`, `#threat intelligence`, `#mobile security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署法案，禁止与中国有关联的汽车及车联网软件、硬件在美国进口、制造和销售，禁令至少持续至 2042 年。美国商务部可无限期延长禁令，针对中国重型卡车和巴士的禁令须在 2032 年前生效，违规行为将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案此前于 12 月 17 日获美国众议院压倒性通过后送交总统签署（tool-1-3）。

**「影响」** 按立法者的说法，美国汽车工厂和就业岗位是主要保护对象；他们称，若不设限，中国车企可能抢占可观的市场份额、迫使美国工厂关闭，并可能通过车辆采集美国驾驶者的数据（tool-2-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/us-house-votes-overwhelmingly-approve-chinese-car-ban-2026-12-17/">US House votes to approve Chinese car ban, sends to Trump</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#import ban`, `#regulation`, `#connected vehicles`

---
{% endraw %}
