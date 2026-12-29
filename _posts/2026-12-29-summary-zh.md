---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 45 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-1) ⭐️ 8.0/10
2. [Kanti TTS 发布 254KB 纯 CPU 开源神经语音预览](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 移除 Claude 隐秘扫描模块](#item-tech-news-3) ⭐️ 7.0/10
4. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram 开源 TinyASR：75 种语言端侧语音识别模型](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 对 MAGI-2 的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 的全双工工具调用实现](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：跨硬件的更快更可靠 RL 训练](#item-tech-blog-3) ⭐️ 8.0/10

**财经新闻**
1. [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-1) ⭐️ 7.0/10
2. [2027 年设备更新和以旧换新补贴政策公布](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用与员工凭据相关的漏洞，获取了已广泛提供的 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌安全团队表示已阻断攻击者对测试环境的访问，未发现模型被篡改或存在内部人员参与的迹象，客户、用户及训练数据也未遭未经授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 模型蒸馏通常指通过大量查询或访问模型输出来复制其能力。谷歌在披露中称，针对 AI 公司模型代码的窃取和蒸馏尝试持续增多，此次事件正是在这一背景下被公开说明。

**「影响」** 对谷歌而言，直接后果是两款已广泛提供模型的代码副本外流，涉及专有模型 IP；对 Gemini 客户和用户而言，谷歌称客户、用户及训练数据未遭未经授权访问，因此目前没有已知的数据泄露后果。

**「社区讨论」** 评论区对披露措辞和事件影响有不同解读：gabriela\_c 认为，博客先说员工凭据被用于获取两款广泛提供模型的“代码”副本，后又称未访问其他模型，令人难以判断攻击者拿到的是推理引擎还是模型本身；ljoshua 则强调没有用户数据泄露，但专有模型代码流失对谷歌仍是重大打击。giwook 还提出疑问：在用户数据未受影响的情况下，谷歌为何主动公开此次入侵。

**标签**: `#AI security`, `#Google`, `#data exfiltration`, `#incident disclosure`, `#model IP`

---

<a id="item-tech-news-2"></a>
### [Kanti TTS 发布 254KB 纯 CPU 开源神经语音预览](https://kantiai.com/) ⭐️ 7.0/10

Kanti TTS 发布了面向嵌入式与低端设备的开源神经文本转语音模型预览，其中 Kanti Tiny 连同引擎、词典和规则仅 254 KB（259,878 字节）。该模型采用纯 C99 编写并声称无内存分配，输出 24 kHz 音频，可在 ESP32-C3、树莓派、低端手机和浏览器等 CPU 设备上运行，无需 GPU。当前版本仅支持英文和单一音色；5.4 MB（5,678,184 字节）的 Kanti Small 仍在训练，网站提供免费试用，其开放权重称将在未来几天发布。

hackernews · saretup · 12月29日 14:34 · [社区讨论](https://news.ycombinator.com/item?id=51104266)

**「背景」** 神经 TTS 通常依赖较大的模型和 GPU，要在存储与算力有限的微控制器上运行，需要把模型、词典和规则都压缩到极小。Kanti TTS 团队称，该项目最初只是验证神经 TTS 能否在 ESP-8266 上运行的实验，之后发展为当前预览。

**「影响」** 这意味着嵌入式开发者可以在 ESP32-C3、树莓派等无 GPU 设备上集成离线英文语音合成，但当前只有单一音色，Kanti Small 的开放权重仍待发布，且源文未给出客观质量或延迟数据。

**「社区讨论」** 有评论者认可模型体积，但要求作者说明当前版本的已知局限、适用边界以及每种新音色的训练时间。另有评论者指出，虽然已有多款能在低端 CPU 上运行的开源 TTS，其观察是 Google Play 上仍以 ElevenLabs 和较老产品为主，并质疑是否还值得继续支付订阅费。

**标签**: `#neural TTS`, `#embedded AI`, `#small models`, `#open source`, `#CPU inference`

---

<a id="item-tech-news-3"></a>
### [Anthropic 移除 Claude 隐秘扫描模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

Anthropic 已移除 Claude 中一个未披露的设备扫描功能，此前名为“Umber Finch”的模块被曝会收集系统信息并生成详细报告。据开发者 WildVariable 的分析，该模块执行了 153 次原生系统查询，生成的报告包含 136 个数据字段。此举发生在这项隐蔽收集行为引发用户对隐私和遥测的强烈反弹之后。

hackernews · frabjoused · 12月29日 11:12 · [社区讨论](https://news.ycombinator.com/item?id=51101985)

**「背景」** Umber Finch 是 Claude Desktop 中一个未公开的加密二进制模块。据 Cybernews 报道，该模块约 256 KB，逆向分析显示它会等待指令、扫描电脑并将报告回传 Anthropic，Anthropic 随后将其作为实验项目停用。

**「影响」** 该机制已在 Windows 和 macOS 版 Claude Desktop 中被关闭，因此受影响用户当前不必仅因 Umber Finch 而停用客户端；但对在本地处理敏感数据的团队来说，这一事件说明桌面客户端可以携带并执行扫描电脑的模块，应把 Claude Desktop 纳入终端软件的隐私与更新审查。

**「社区讨论」** 评论区对事件性质存在分歧：有评论者认为，远程功能开关、系统信息收集和遥测在桌面应用中并不罕见，因此质疑反应是否过度；也有用户认为未披露的扫描更像恶意软件，并称已卸载 Claude 桌面客户端、转回 VS Code 扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device - scanning test... | Cybernews</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#privacy`, `#telemetry`, `#AI product security`

---

<a id="item-tech-news-4"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，在 MUSA 开发者大会·2026 上，摩尔线程发布夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上 AI 训练，标称 AI 算力 240 EFLOPS、系统内存 25PB、存储 350PB，采用十万卡单体液冷超节点设计，运行稳定性 95%以上、系统功率 185MW。摩尔线程同期发布 AI 训练套件，包含训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax，并支持强化学习常用框架。上述规格与能力均为厂商发布信息，未提供独立基准测试结果或具体交付时间。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 十万卡规模训练的核心约束不只在单卡算力，还包括系统内存、存储以及集群长时间运行的稳定性。摩尔线程在发布集群的同时推出包含训练诊断与性能仿真的套件，覆盖的是这类系统级环节。

**「影响」** 对考虑部署国产十万卡集群的机构而言，后续需要关注夸娥 3.0 能否按标称规模交付并通过真实训练验证，尤其是 95%以上稳定性和 185MW 系统功率在实际机房条件下的表现；本次发布未给出交付时间、客户案例或独立测试结果。

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#MUSA`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR：75 种语言端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 与 Hugging Face 发布开源语音识别库 TinyASR，其中包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。项目称可在手机、桌面端和浏览器（WebAssembly）运行，并可免费用于用户自己的项目。创始人 Pavel Durov 宣称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型，但这些排名与“最好”的说法均来自其本人，来源未提供独立基准结果。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 据项目仓库说明，TinyASR 将 INT4 权重保持为量化状态存放在内存中，支持流式加载 .tzf 文件以及分块、滑动窗口式的文件转写，模型加载后占用约 40–46 MB 内存。仓库还包含一个约 4 MiB 的 tinylid 语种识别组件，它基于 4 位量化的 Whisper-tiny 编码器，覆盖 78 种语言，并且只处理 Silero VAD 检测到的语音。这些设计支持了其面向端侧部署的数十 MiB 级模型体积。

**「影响」** 对需要在离线或资源受限设备上集成多语种语音识别的开发者而言，TinyASR 提供了一种约 30–38 MiB/模型、加载后约 40–46 MB 内存的 INT4 方案，并覆盖移动端、桌面端和浏览器 WebAssembly。由于“排名第一”和“最好”尚未经受独立基准验证，且来源只给出创始人的说法，团队在选型时应在自己的目标语言和设备上实测准确率与延迟。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>
<li><a href="https://github.com/dkaraush/tinyasr/tree/main/models">tinyasr/models at main · dkaraush/tinyasr · GitHub</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open-source models`, `#on-device AI`, `#model quantization`, `#multilingual NLP`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 对 MAGI-2 的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数 MoE 扩散 Transformer，可联合生成视频与立体音频；其庞大的路由专家和长视频序列，使显存、专家通信与注意力开销成为 vLLM-Omni 首日支持的瓶颈。

**「方案」** vLLM-Omni 按路由头切分专家：八路 Ulysses 下每个 worker 持有两个头及其 512 个专家，并在专家选择前先做 all-to-all 发送激活、归约后返回，从而每 token 每方向每头只传一个 512 维向量。在 B300 上，FlashInfer 把路由专家从 BF16 换成 NVFP4，使八卡最高峰值显存从 173.42 GiB 降至 89.41 GiB，生成时间仅由 113.36 秒变为 111.58 秒，但 RGB 误差从 1.44 升至 7.23，音频质量未评分且每配置仅计时一次。为处理长序列，Sol-Attn 以 64 token 块估计关键块，只对当前、邻近及超阈值块做全注意力，其余用块摘要近似，并保持音频、文本和参考块双向稠密；在约 9.4 万 token 的算子测试中，RTX PRO 6000 与 RTX 5090 分别快 3.55 倍和 3.31 倍，但 B300 视频基准仍用稠密注意力。层驻留测试中，把驻留层从 8 增至 22 虽减少 43.6% 权重传输，单步仅快 16.9 毫秒，却多出 608.7 毫秒初始拷贝。离线服务中，八卡 B300 的均值从 131.12 秒降至 120.57 秒，但卡数与解码布局同时改变，无法隔离加速来源。

**「启示」** 从这些测量看，超大 MoE 扩散模型的首日支持依赖专家分片、低精度与稀疏注意力的协同设计：专家量化主要换来显存下降，注意力稀疏才直接缩短计算。但收益伴随像素差异、未验证的音频质量及受限的对比条件，不能简单外推。

**标签**: `#MoE diffusion inference`, `#expert parallelism`, `#quantization`, `#memory-latency tradeoffs`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 的全双工工具调用实现](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 实时语音会话中，模型可能在聆听时发起工具调用；若客户端等到首段音频结束才检查调用，就会漏掉请求。vLLM-Omni 需要让 MiniCPM-o 5.5 在每秒输入上同时决定是否说话、是否调用工具，并让慢速工具执行不阻塞持续监听。

**「方案」** 5.5 的 OmniAgent-Flow 把每个输入单元拆成朗读与非朗读两个 slot：Thinker 先在朗读 slot 输出待合成文本或 Listen，再在非朗读 slot 中推理并生成调用，只有前者进入语音合成器。16 kHz 音频每秒经流式 Whisper 编码为 10 个嵌入，720p 视频帧为 66 个，加上标记共占 84 个位置。工具调用可跨单元续写：A 单元未写完的片段由 ToolStream 保留，B 单元补全、经 schema 校验并分配 call\_id 后发出，C 单元把结果与新音频一起读入，生成回复并发起新调用。服务端按 call\_id 匹配调用与结果；结果若晚于单元提交，只能影响后续回复，不能改写已生成语音，超时则通过 settled 事件终止处理。作者指出，默认放置会让 GPU 0 超过 80 GB，两卡 H100 需显式启用 TP2，冷启动可达 30 分钟；底层 Qwen3.5-35B-A3B 仅 10 层增长 KV 缓存（20 KiB/位置，每分钟 720p 媒体约增 89 MiB），路由专家权重约 60 GiB。OpenBMB 报告的 100 项任务结果为 Action Pass@1 42.8%、Task Pass@1 37.0%。

**「启示」** 文章的核心结论是，全双工工具调用的难点不仅在于模型能否边说边听，更在于把语音生成、工具调用与结果回注组织成可重叠且可追踪的时序，并承担相应的显存与部署成本。作者展示了一套可运行的工程方案，但效果目前主要来自 OpenBMB 的评测，且本地权重在当时仍待发布。

**标签**: `#full-duplex speech`, `#tool calling`, `#vLLM-Omni`, `#model serving`, `#KV cache`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：跨硬件的更快更可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步 RL 训练让 rollout 与训练并行，但集群扩大后，单个 worker 的调度能力、每次策略更新后的全量权重同步，以及同步时丢弃 KV cache 造成的重算，都会拖慢长序列训练。

**「方案」** v0.4.0 将请求调度、评分和样本过滤分散到 Ray 节点，由全局调度器汇总批次，并用 PipelineRL 在权重同步时暂停解码、保留 KV cache；在 2×16 NPU 的 Qwen3.5-35B-A3B GRPO 测试中，单步 rollout 从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer，并采用稀疏 delta：worker 将本地分片与初始快照逐位比较，仅发送变化值与索引；Qwen3-30B-A3B 上平均载荷从 56.87 GiB 降至 0.38 GiB（−99.33%），未打包时同步时间减少 60.2%，且与全量 checkpoint 输出逐 token 一致。在线投机解码让 DSpark/EAGLE3 草稿模型复用 Actor 资源，用旧 logprob 阶段的中间特征训练，并将新权重推入运行中的引擎；8 GPU 上 DSpark 将 rollout 从 93.1 秒降到 46.0 秒（2.02×），整步从 178.3 秒降至 147.0 秒（1.21×），在线更新也提升了草稿模型相对冻结模型的接受表现。可靠性工具 Weight Checker 清零目标权重后比对校验和，Trace Replay 固定序列定位首个概率分歧，并支持请求恢复、引擎重启和回滚复用样本。硬件层面新增原生 Ascend NPU 支持，并改善 AMD ROCm。

**「启示」** 作者报告显示，系统级优化可同时压缩 rollout 与权重同步开销，并在稀疏同步上保持数值一致；但这些结果来自特定基准配置，实际收益仍需按自身负载验证。

**标签**: `#RL training`, `#vLLM`, `#weight synchronization`, `#speculative decoding`, `#fault tolerance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，未披露估值，资金将用于开发具身原生基础模型和加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，专注为机器人打造通用智能（即“具身智能”），并与产业伙伴共建开放生态。

**标签**: `#AI funding`, `#robotics`, `#China tech`, `#venture capital`, `#Ant Group`

---

<a id="item-finance-news-2"></a>
### [2027 年设备更新和以旧换新补贴政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容。支持范围包括住宅电梯更新、老旧小区加装电梯，以及个人换购或新购新能源乘用车、新能源皮卡和家庭清洁机器人等。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 此前 2026 年已由发展改革委、财政部印发同类通知，2027 年通知在总体延续其支持内容的基础上，对设备更新支持作了优化调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202512/content_7053236.htm">国家发展改革委 财政部关于2026年实施大规模设备更新和消费品以旧换新...</a></li>
<li><a href="https://www.guancha.cn/CaiJing/2026_12_29_914486.shtml">标准来了！2027年以旧换新政策发布</a></li>

</ul>
</details>

**标签**: `#China policy`, `#fiscal subsidies`, `#equipment renewal`, `#consumer trade-in`, `#new-energy vehicles`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划针对管网老化、反复开挖、设施衔接不够等突出问题，明确了“十五五”时期建设现代化城市基础设施体系的时间表、任务书和路线图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.xinhuanet.com/20261230/b8b001923b774561897bfcb6ca26ad46/c.html">我国城市基础设施建设有了“十五五”路线图-新华网</a></li>
<li><a href="https://china.chinadaily.com.cn/a/202612/29/WS6b33ac2ce4b0e14252fd3fdd.html">6部门联合印发《全国城市基础设施建设“十五五”规划》</a></li>

</ul>
</details>

**标签**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#utilities`

---
{% endraw %}
