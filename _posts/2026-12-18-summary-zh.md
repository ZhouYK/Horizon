---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18 23:03:30 +0000
lang: zh
report: default
---

> 从 188 条内容中筛选出 10 条重要资讯。

---

1. [英伟达提议保留美国以外数据中心服务器所有权并分成](#item-1) ⭐️ 8.0/10
2. [Google 发布 Gemini Helium，面向高吞吐量与多步骤智能体任务](#item-2) ⭐️ 8.0/10
3. [Anthropic 开源 Rust 风格依赖类型语言 Rattle](#item-3) ⭐️ 8.0/10
4. [英伟达要求云合作伙伴核查下游客户并上报疑似出口违规](#item-4) ⭐️ 7.0/10
5. [Anthropic 为几乎所有 Mac 应用带来免费 AI 听写功能](#item-5) ⭐️ 6.0/10
6. [华为目标 2027 年出货超 200 万颗 AI 芯片，HBM 短缺成隐忧](#item-6) ⭐️ 6.0/10
7. [清华博士后公开主要由 AI 生成的论文，声称找到椭圆曲线离散对数经典算法](#item-7) ⭐️ 6.0/10
8. [月之暗面内部模型 kimi-k3.2-flash 曝光，据称已部署供早期测试者试用](#item-8) ⭐️ 6.0/10
9. [OpenAI 发布 GPT-Live-1.2，ChatGPT 语音支持全双工实时视频](#item-9) ⭐️ 6.0/10
10. [DeepSeek 开放 Security 模型 API 申请，设千万实缴资本与保证金门槛](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [英伟达提议保留美国以外数据中心服务器所有权并分成](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 8.0/10

据彭博社报道，英伟达已开始向云服务商推销一种新商业模式：由英伟达保留部署在美国以外地区的数据中心服务器所有权，并与运营商分享收入。据称该条款要求云服务商就其即将推出的 Vera Rubin 200 芯片作出多年期承诺，分成比例则取决于云服务商向客户收取的按小时 GPU 租用价格。 这标志着 AI 算力融资方式的结构性转变：英伟达不再一次性卖断硬件，而是把资产留在自己资产负债表上并抽取一部分租赁收入，这可能加快缺乏资本的中小型区域云服务商（neocloud）的产能建设。同时，英伟达由此获得对其基础设施部署地点和算力访问者的持续控制权，在美国不断收紧先进 AI 芯片出口管制的背景下，这一点尤其值得关注。 分成条款以云服务商向客户收取的价格为计算基础，通常按 GPU 每小时租用费率计价，而非一次性硬件售价。该安排专门适用于位于美国境外的服务器，并以多年期使用承诺为前提；这与 2026 年 12 月初的一则报道相呼应，当时英伟达计划保留向区域云服务商供应的整套 AI 系统的所有权。

telegram · zaihuapd · 12月18日 05:00

**背景**: Vera Rubin 是英伟达继 Blackwell 之后的下一代数据中心平台，将 Rubin GPU（通常被称为 R100）与 Vera CPU 搭配，采用台积电 3nm 工艺和 HBM4 内存，并以 NVL72 机柜级配置提供；英伟达称其相比 Blackwell 可用四分之一的 GPU 完成训练，推理成本降至每百万 token 的十分之一。这里的客户主要是 neocloud 和区域性的 GPU 即服务（GPUaaS）运营商，它们按小时出租加速算力而非出售硬件，自行提供服务器、网络、散热和电力配套。供应商融资与收入分成模式在该市场日益普遍，英伟达此前已通过其资本合作伙伴计划为 AI 云厂商提供收入分成与信用支持模式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers">Nvidia Proposes New Revenue-Sharing Terms to Cloud Providers</a></li>
<li><a href="https://www.techtarget.com/news/nvidia-to-retain-ownership-of-ai-systems-sold-to-regional-cloud-providers/877117/">Nvidia to retain ownership of AI systems sold to regional ...</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/">Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72</a></li>
<li><a href="https://www.neocloud.ai/gpu-as-a-service">GPU-as-a-Service (GPUaaS) Explained | Neocloud.ai</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Cloud Computing`, `#AI Hardware`, `#Business Model Innovation`, `#Data Centers`

---

<a id="item-2"></a>
## [Google 发布 Gemini Helium，面向高吞吐量与多步骤智能体任务](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google 发布新模型 Gemini Helium，主打高吞吐量工作负载、并行子智能体以及复杂多步骤任务。Google 称，在默认思考设置下 Helium 可达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%，内部实时编程测试中中等思考模式的成本预计降低 20% 至 30%。 在模型负责规划、调用工具并分派并行子智能体的智能体式多步骤工作流中，输出 token 是主要的成本来源，因此在同等智能水平下削减 token 用量会直接降低长时运行智能体的成本。此次发布也表明 Google 的竞争重点转向性价比与推理效率，而非单纯的基准分数，并且首发即覆盖 API、开发者工具以及消费级与企业级订阅。 Helium 定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，支持 100 万 token 的上下文窗口，并自即日起在 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini、Gemini 应用以及 Google AI Pro 与 Ultra 订阅中开放。上述效率与成本数据来自 Google 内部编程测试，随发布并未提供技术论文、公开基准或第三方评测。

telegram · zaihuapd · 12月18日 15:49

**背景**: Gemini 是 Google 的旗舰大语言模型系列；作为对比对象的 Hydrogen 此前以快速、低成本的定位发布，面向可靠的智能体式工作流与日常任务。Helium 的首发平台之一 Google Antigravity 是 Google 的智能体式开发平台，其中的 AI 智能体可以以不同自主程度编写、运行和测试代码，并在 IDE、终端优先的命令行工具与 SDK 之间并行编排多个智能体。在这类平台常用的“编排者—子智能体”模式中，主导模型负责任务拆解并分派并行子智能体，因此输出 token 的体量——而不只是模型智能水平——成为成本与延迟的主要瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity - Wikipedia</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding &amp; Work</a></li>
<li><a href="https://learn.microsoft.com/en-us/agents/architecture/multi-agent-orchestrator-sub-agent">Orchestrator and subagent multi-agent patterns | Microsoft Learn</a></li>

</ul>
</details>

**标签**: `#LLM`, `#Google Gemini`, `#model release`, `#AI agents`, `#inference cost`

---

<a id="item-3"></a>
## [Anthropic 开源 Rust 风格依赖类型语言 Rattle](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic 以 Apache 2.0 许可证在 GitHub 上发布了研究预览版仓库 anthropics/rattle，其中打包了 Rust 风格的依赖类型编程语言、名为 AnTT 的证明助手，以及一个运行 Linux 的 x86 处理器形式化模型。该项目主打从源码一直验证到目标处理器上可执行字节的端到端验证，并声称目标是调试构建比 Rust 快 10 倍、增量模式下从修改到生成二进制不到 100 毫秒。 如果这些性能和验证目标能够兑现，Rattle 将对编译器工程和形式化验证两个领域都构成重要贡献——因为现有的经过验证的编译器通常又慢又笨重。README 将动机表述为：在 LLM 编写大部分代码的时代让形式化验证变得实用，并且该语言被定位为足以胜任操作系统内核、驱动、语言运行时和分布式系统等底层系统编程场景。 该仓库明确是研究预览版，官方不维护、也不接受外部贡献；关于速度的说法属于项目自称的目标，而非经独立基准测试验证的结果。此外，其验证能力依赖于针对 Linux 的 x86 形式化模型，因此覆盖范围与这一特定架构和操作系统环境绑定，而非架构中立。

telegram · zaihuapd · 12月18日 16:29

**背景**: 依赖类型语言允许类型本身由值来参数化（例如以某个大小为索引的有界整数类型），从而能够在类型系统中直接表达并机器检查数组越界、协议不变量之类的性质。而对编译器本身进行形式化验证是长期的研究主题——CompCert 是最著名的、被证明正确性的编译器后端——因为一个有缺陷的编译器可能悄悄破坏源码层面已经成立的保证。Rattle 把这两条线索结合起来：用依赖类型来规定并证明性质，同时把验证一直推进到可执行的机器码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026">Anthropic Rattle: Verified Rust-Like Language Explained ...</a></li>
<li><a href="https://xerj.org/science/rattle-language">Rattle language 2026: Anthropic&#x27;s verified Rust-like language</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#dependent-types`, `#formal-verification`, `#compilers`, `#anthropic`

---

<a id="item-4"></a>
## [英伟达要求云合作伙伴核查下游客户并上报疑似出口违规](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

据 CNBC 看到的文件，英伟达现在要求租用其芯片的云服务商在直接客户之外核查下游算力使用方，并上报已知或疑似违反出口管制的行为。这些要求是在美国 11 月 19 日生效的限制中国企业远程访问先进 AI 芯片的规则之后向服务商提出的。 这一举措把合规责任沿 AI 算力供应链向下传导，意味着新兴云厂商及其客户——而不仅仅是芯片厂商——如今都要承担证明英伟达硬件最终由谁使用的责任。这表明华盛顿的远程访问限制将通过对私营企业的合同义务来执行，而不只是依靠 BIS 的许可证审批。 服务商被要求保存核查记录以备索取，且相关义务不仅限于直接客户，还延伸至租用算力的下游使用方。这一举措紧随黄仁勋 12 月 3 日在参议院的作证，他当时表示芯片厂商几乎不可能知道芯片经过数层流转后由谁使用。

telegram · zaihuapd · 12月18日 14:24

**背景**: 2026 年 11 月 19 日，美国商务部工业与安全局（BIS）发布一项临时最终规则，将出口管制延伸至“远程访问”，针对的是全球任何数据中心中向总部位于中国及其他特定国家的企业提供大量算力的先进 AI 芯片。该规则标志着管制思路从控制实物出货转向控制谁能远程使用美国设计的处理器，同时也正式撤销了此前的“AI 扩散规则”。分析人士指出，这些规则给半导体与云计算企业带来了沉重的尽职调查与合规负担，可能需要投入大量新增合规资源。英伟达此前也单独宣布扩大其国家安全与出口管制合规项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html">Nvidia asks AI cloud firms to vet downstream customers - CNBC</a></li>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Addressing Remote Access to Advanced ... - Federal Register</a></li>
<li><a href="https://www.hsfkramer.com/insights/2026-11/new-us-export-controls-target-overseas-cloud-computing">New US export controls target overseas cloud computing</a></li>

</ul>
</details>

**标签**: `#export-controls`, `#nvidia`, `#AI-chips`, `#AI-infrastructure`, `#policy-regulation`

---

<a id="item-5"></a>
## [Anthropic 为几乎所有 Mac 应用带来免费 AI 听写功能](https://www.cultofmac.com/news/claude-brings-free-ai-powered-dictation-almost-every-mac-app) ⭐️ 6.0/10

Anthropic 正在 macOS 上以系统级方式推送 Claude 的 AI 听写功能 Quick Write：用户按住右侧 Command 键即可在几乎任何应用中说话输入，还能让 Claude 润色内容或代拟邮件回复。该测试版面向包括免费版在内的所有个人套餐用户开放，听写语言支持从 23 种扩展到 60 种。同时，Claude 手机应用上线了实时翻译测试版，支持 50 种语言，面向 Pro、Max 和 Ultra 订阅用户。 这让 Claude 从“一个需要打开的应用”变成操作系统层面的输入层，使 AI 转写与改写直接与 macOS 自带的“听写”、Wispr Flow、Superwhisper 等专用听写工具竞争。免费版即可使用并支持 60 种语言，显著降低了普通用户（而不只是付费订阅者）使用 AI 辅助写作的门槛。 该功能仅在按住快捷键时触发，不会截屏，读取未选中的文本前会先请求授权，并且需要 macOS 的麦克风与辅助功能权限才能检测热键并插入文字。Anthropic 表示不存储音频，但会保存语音请求与整理后的文本，该功能在终端和密码输入框中不可用。该条目是一则简短的聚合新闻，没有附带的社区讨论可供评估。

telegram · zaihuapd · 12月18日 08:19

**背景**: Claude 是 Anthropic 的 AI 助手应用系列，覆盖网页、桌面和移动端，分为免费版和付费版（Pro、Max、Ultra）。macOS 上的系统级听写工具依赖“辅助功能”权限，该权限允许应用监听热键并代替用户向其他应用输入文字，这也是第三方听写应用所使用的一贯机制。Anthropic 一直在扩展 Claude 的语音能力，此次发布同时加入了更智能的语音模式和更广的语言覆盖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.jkn.co.kr/editions/english/post/1175138">Anthropic Unveils &#x27; Quick Write &#x27;: Voice -Controlled Computer Task...</a></li>
<li><a href="https://www.gizbot.com/artificial-intelligence/claude-gets-new-features-you-can-now-write-emails-and-more-without-typing-a-word-130477.html">Claude Gets New Features : You Can Now Write ... - Gizbot News</a></li>
<li><a href="https://shiftdelete.net/en/claude-live-translation-quick-write-dictation">Claude Adds Live Translation and Quick Write ... - ShiftDelete.Net</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI Dictation`, `#macOS`, `#Product Release`

---

<a id="item-6"></a>
## [华为目标 2027 年出货超 200 万颗 AI 芯片，HBM 短缺成隐忧](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 6.0/10

路透社 12 月 18 日援引三名知情人士报道，华为已向供应商发出规划指引，目标在 2027 年出货超过 200 万颗 AI 芯片，约为今年出货量的两倍。知情人士同时表示，高带宽内存（HBM）短缺可能使这一目标难以实现。 如果目标达成，华为的 AI 加速卡出货量将大致翻倍，进一步巩固其作为中国数据中心市场国产替代主力（对标 NVIDIA）的地位。而华为承认瓶颈可能出在内存而非计算芯片本身，这对全球 AI 硬件供应链是一个重要信号——HBM 的供给正直接决定各家厂商的扩张速度。 200 万颗这一数字是发给供应商的规划指引，而非确定的交付预测；据报道，华为已要求部分客户自备 HBM，并警告部分产品可能改用较旧的 HBM2、HBM2E 甚至 LPDDR5 内存。华为轮值董事长徐直军此前曾表示，昇腾芯片 2026 年出货量已超过 100 万颗。

telegram · zaihuapd · 12月18日 10:37

**背景**: 昇腾（Ascend）是华为面向数据中心的 AI 处理器系列，在中国市场被定位为 NVIDIA GPU 的国产替代方案，大致遵循“一年一代、算力翻倍”的迭代节奏（910、950、960、970）。HBM 是直接堆叠封装在加速卡上的 DRAM，通过极宽接口提供每秒数太字节的带宽，这是 AI 芯片能够支撑训练和大规模推理的关键；而 LPDDR5 是手机、笔记本使用的低功耗内存，价格更低、更容易获得，但带宽只有 HBM 的一小部分。由于 HBM 产能集中在少数存储厂商手中，且受到出口管制影响，它已成为整个 AI 算力栈中最紧缺的部件之一。因此，要求客户自备 HBM 或接受 HBM2/HBM2E/LPDDR5，本质上是为了让计算芯片能继续出货，但代价是单颗芯片的实际性能下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eet-china.com/mp/a486527.html">华为昇腾系列AI芯片详细参数对比（2025-2028）-电子工程专辑</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1936024978664433326">芯科普 | HBM与LPDDR3、LPDDR4、LPDDR5的区别 - 知乎</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-04-09/doc-inhtwaii5996062.shtml">华为昇腾系列AI芯片详细参数对比（2025-2028）|华为_新浪财经_新浪网</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#AI-chips`, `#HBM`, `#semiconductor-supply-chain`, `#China-tech`

---

<a id="item-7"></a>
## [清华博士后公开主要由 AI 生成的论文，声称找到椭圆曲线离散对数经典算法](https://www.kaiyizhang.com/articles/discrete-logarithms.html) ⭐️ 6.0/10

清华大学博士后张凯羿公开了一份 37 页的预印本，声称借助 GPT-6.3 Astra 找到了求解椭圆曲线离散对数问题的经典（非量子）算法。作者明确标注该论文主要由 AI 生成，发布时尚无任何部分经过人类核查与理解，并说明配套的 Lean 4 形式化证明仅覆盖算法存在性，而不覆盖计算量估算。 如果属实，椭圆曲线离散对数问题的经典算法将是密码分析领域的重大突破，会影响到 TLS、数字签名和加密货币中广泛使用的椭圆曲线密码体系；但作者自己估算在 256 位椭圆曲线上需约 2^151 次运算，反而劣于现有经典方法的约 2^128 次，因此并没有攻破任何实际部署的密码系统。它真正的价值在于作为一个案例，展示未经核验的 AI 生成研究声明如何被发布和评估，以及这类发表带来的科研诚信问题。 论文在 Lean 4 证明助手中的形式化只证明了算法的存在性，并未对运算量分析进行形式化，因此即使形式化证明通过检查，也不能验证其复杂度声称。已有开发者对该形式化证明做了初步检查，但完整结论仍待独立验证；而且在 256 位曲线上约 2^151 次运算相比已知最好的经典方法要多出约 2^23 倍的工作量。

telegram · zaihuapd · 12月18日 11:28

**背景**: 椭圆曲线离散对数问题指的是：给定椭圆曲线群上的基点 G 和点 P = kG，求出秘密标量 k。人们相信对于选取合适的曲线，该问题是计算上困难的，因此它支撑着椭圆曲线 Diffie–Hellman 密钥交换和椭圆曲线签名等广泛使用的方案；在经典计算机上，已知最好的攻击是通用式的指数级算法，对 256 位曲线约需 2^128 次运算，而 Shor 量子算法可在多项式时间内解决该问题。Lean 4 是一种证明助手兼函数式编程语言，数学陈述与证明可以被机器检查，因此形式化常被用来核验某个论证——但它只验证真正被形式化的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant ) - Wikipedia</a></li>
<li><a href="https://livebook.manning.com/learn/concepts/elliptic-curve-discrete-logarithm-problem--math-concept/real-world-cryptography">Elliptic - curve discrete logarithm problem in Real-World...</a></li>
<li><a href="https://arxiv.org/abs/2307.03065">[2307.03065] Quantum Complexity for Discrete Logarithms and ... Quantum Complexity for Discrete Logarithms and Related ... Quantum Complexity for Discrete Logarithms and Related Problems Quantum Complexity for Discrete Logarithms and Related Problems New Quantum-Classical Algorithm or the Discrete Logarithm ... Simulation of Shor Algorithm for Discrete Logarithm Problems ...</a></li>

</ul>
</details>

**社区讨论**: 社区反应简短且多持怀疑态度，有群友提到这位研究者的 GPT 账号因此被 OpenAI 封禁。有开发者分享了对形式化证明的初步检查结果，但没有出现实质性的技术讨论，也没有得到确认的结论。

**标签**: `#AI-generated research`, `#cryptography`, `#elliptic curve discrete log`, `#Lean 4 formalization`, `#research integrity`

---

<a id="item-8"></a>
## [月之暗面内部模型 kimi-k3.2-flash 曝光，据称已部署供早期测试者试用](https://x.com/lyraxana/status/2133894221237191048) ⭐️ 6.0/10

X 用户 lyra 称，月之暗面内部存在一款名为 kimi-k3.2-flash 的模型，目前已部署并由早期测试者进行测试，并称这是该公司首个 Flash 级模型。其分享的截图显示该模型上下文窗口为 1,048,576（约 100 万）token，同时支持视觉、视频和推理能力。 如果消息属实，这将是月之暗面首次推出主打性价比的 Flash 级模型，把约 100 万 token 的多模态能力从旗舰级下放到更便宜、更快的档位，直接对标 Google 的 Gemini Flash 系列。这也意味着这家中国实验室正把长上下文与视频理解能力推向用于高吞吐、日常任务的模型。 该消息完全来自单个 X 用户发布的截图，月之暗面官方并未确认，也未就此发表任何说明。命名的“k3.2”暗示它属于 Kimi K3 世代，定位低于月之暗面官网当前主推的旗舰模型 Kimi K3.1 Pro。

telegram · zaihuapd · 12月18日 15:25

**背景**: 月之暗面是 Kimi 系列大语言模型背后的中国实验室，通常会连同权重、模型卡和技术报告一起发布模型。上下文窗口是指模型一次能够处理的 token 数量（英文中约 4 个字符为 1 个 token），100 万 token 的窗口意味着可以一次性输入整本书或很长的视频转写内容。“Flash”这一命名由 Google 的 Gemini Flash 系列普及，指定位低于旗舰 Pro 级、更便宜且延迟更低的模型档位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.moonshot.ai/">Welcome to Moonshot AI . Our mission is to seek the optimal...</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/3-flash">Gemini 3 Flash | Gemini platform | Google Cloud Documentation</a></li>

</ul>
</details>

**标签**: `#AI models`, `#Moonshot AI`, `#LLM`, `#multimodal`, `#rumor/leak`

---

<a id="item-9"></a>
## [OpenAI 发布 GPT-Live-1.2，ChatGPT 语音支持全双工实时视频](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 6.0/10

OpenAI 发布语音模型 GPT-Live-1.2，使 ChatGPT 在语音对话中能够同时听、说、看，持续处理语音以及来自手机摄像头或共享屏幕的实时视频帧，视频与屏幕共享功能在 iOS 和 Android 上提供。Plus、Pro、Business 和 Enterprise 用户默认使用 GPT-Live-1.2，Free 和 Go 用户默认使用轻量版本 GPT-Live-1.2 Quip；开发者可通过 API 使用该模型及视频功能，ChatGPT 还新增 15 种语音，语音总数达到 41 种。 全双工视频能力让 ChatGPT 的语音模式从“只会说话的对话伙伴”迈向能够实时观察用户所见所操作的常驻式助手，这对构建语音智能体的开发者以及需要免手操作视觉任务的用户都有直接意义。同时 API 的开放也让这一原生支持视频的语音到语音模型，与传统的“语音识别＋大模型＋语音合成”级联方案以及开源全双工模型形成正面竞争。 Free 和 Go 档使用的 Quip 版本仅支持音频、不支持视频，OpenAI 称其在智能水平、音频感知和指令遵循方面优于 GPT-Live-1.1。此前的 GPT-Live-1.1 已能同时听和说，但无法处理视频画面。

telegram · zaihuapd · 12月18日 16:03

**背景**: 全双工语音模型指的是能够一边听一边说的模型，而不是等用户说完才作出回应——就像两个人自然交谈那样。早期的语音助手通常采用级联流水线，依次运行语音识别、语言模型和语音合成，这会带来延迟，也会丢失副语言信息。GPT-Live-1.2 将 OpenAI 的语音到语音架构从纯音频扩展到持续实时视频，使模型能够并行处理语音与视频帧，这也是该发布被拿来与第三方全双工模型及基准测试进行比较的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT - Live - 1 . 2 with full-duplex video | OpenAI</a></li>
<li><a href="https://trashbox.ru/link/2026-12-18-chatgpt-vidit-slyshit-govorit-odnovremenno">ChatGPT теперь видит, слышит и говорит одновременно — OpenAI...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal AI`, `#realtime voice/video`, `#product release`, `#API`

---

<a id="item-10"></a>
## [DeepSeek 开放 Security 模型 API 申请，设千万实缴资本与保证金门槛](https://telegram.me/zaihuapd/45870) ⭐️ 6.0/10

DeepSeek 已开放 deepseek-flash-security 模型的 API 申请，要求申请企业实缴注册资本原则上不低于 1000 万元人民币，审核通过后再缴纳 10 万元保证金。该模型调用价格与 deepseek-flash 相同，单账号总并发上限为 5000，且思维链内容已加密。 这是一个值得关注的行业与合规信号：中国 AI 实验室并非开放注册，而是用较高的实缴资本与保证金门槛来限制一款面向安全场景的模型访问，实际上把可用者筛成了规模较大、可追责的企业。若其他实验室跟进，敏感模型层级的获取方式可能演变为一种由资金与身份审核而非单纯技术能力决定的“事实许可制”。 申请方需要说明如何落实实名制要求；一旦出现账号外借、转售等违规行为，DeepSeek 有权扣除保证金或撤销许可。该模型的思维链是加密返回的，调用方无法直接读取原始推理过程。

telegram · zaihuapd · 12月18日 17:24

**背景**: DeepSeek 是一家通过 API 提供模型服务的中国 AI 实验室，deepseek-flash 属于其轻量、快速的一档；在 DeepSeek 的 API 中，推理模型的思考内容通常通过 reasoning\_content 字段与正式回答分开返回。目前多家主流厂商都以加密形式返回思维链，用以保护自有推理数据并避免暴露有害的中间步骤，但已有公开研究表明，这类加密的推理块有时可以通过跨模型“回放”被还原出内容。此外，在中国，面向公众的敏感 AI 服务本身就需要落实实名制与内容合规义务，这也解释了为何一款面向安全场景的模型会附带身份核验与禁止转售的条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/">思考模式 | DeepSeek API Docs</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-llm-reasoning-trace-decryption-jailbreak-2/">The Chain - of - Thought Encryption Illusion – Lab Space</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI Safety`, `#API Access`, `#AI Regulation`, `#China Tech`

---