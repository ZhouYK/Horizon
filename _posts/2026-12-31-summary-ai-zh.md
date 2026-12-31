---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31 23:02:59 +0000
lang: zh
report: ai
---

> 从 70 条内容中筛选出 8 条重要资讯。

---

1. [Sand AI 开源 4820 亿参数音视频联合生成模型 MAGI-2](#item-1) ⭐️ 8.0/10
2. [黄仁勋宣布英伟达进军顶级大模型研发，Nemotron 4 Super 定于 2027 年初发布](#item-2) ⭐️ 7.0/10
3. [OpenBMB 开源全双工全模态智能体 MiniCPM-o 5.5](#item-3) ⭐️ 7.0/10
4. [Anthropic 被曝秘密收集 Claude 桌面端遥测数据，遭强烈反对后紧急停用](#item-4) ⭐️ 7.0/10
5. [法庭文件曝光 Meta「羊皮纸计划」：已扫描 123 万册图书用于 AI 训练](#item-5) ⭐️ 7.0/10
6. [AI 用电激增：美国能源部动用紧急权力推迟多州煤电厂退役](#item-6) ⭐️ 6.0/10
7. [韩国允许公务员在特定情形下挂断 AI 热线电话](#item-7) ⭐️ 6.0/10
8. [微软 AI 首席执行官苏莱曼发布 2027 年 15 项 AI 预测](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Sand AI 开源 4820 亿参数音视频联合生成模型 MAGI-2](https://www.aibase.com/news/43216) ⭐️ 8.0/10

Sand AI 正式开源了 MAGI-2，这是一个总参数达 4820 亿、单次推理约激活 270 亿参数的大型音视频生成模型，将文本、视频和音频整合到同一条时间线上。它支持文生视频、图生视频以及多模态参考生成，可直接输出 720p 视频和 44.1kHz 立体声音频。 音视频联合生成此前大多局限于闭源模型，以开放许可发布如此规模的模型，为研究者和开发者提供了难得的、可构建音画同步生成管线的基础。其稀疏 MoE 设计也说明，前沿视频生成可以在不成比例增加单 token 计算量的前提下扩展总参数量。 该模型采用 40 层扩散 Transformer，其中 36 层采用 8-of-256 的混合专家设计，仅需 16 步去噪即可完成无引导采样。Sand AI 官方博客还声称其支持六种宽高比、最长 30 秒的 1080p/25fps 视频，可组合多达 20 个参考素材（10 张图像、5 段视频、5 段音频），并具备时间线与镜头切换控制以及对已有视频进行定向编辑的能力。

aibase · AIbase · 12月31日 17:01

**背景**: 混合专家（MoE）架构是在网络层中放置大量小型子网络（即“专家”），并通过路由器为每个 token 只激活其中少数几个；“8-of-256”意为每次仅启用 256 个专家中的 8 个，这正是模型能容纳数千亿参数、同时把实际计算成本控制在接近小得多的稠密模型水平的原因。扩散 Transformer（DiT）是当前图像与视频生成器常用的 Transformer 骨干，其过程是在固定步数内对带噪潜变量逐步去噪。无引导采样指模型运行时不需要额外的无分类器引导计算（该计算通常会使推理成本翻倍），因此将流程压缩到 16 步可显著降低生成开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sand.ai/blog/magi-2/">MAGI - 2 : A 480B Frontier Video Generation Model</a></li>
<li><a href="https://huggingface.co/sand-ai/MAGI-2">sand - ai / MAGI - 2 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI video generation`, `#open-source models`, `#mixture-of-experts`, `#diffusion transformers`, `#multimodal generation`

---

<a id="item-2"></a>
## [黄仁勋宣布英伟达进军顶级大模型研发，Nemotron 4 Super 定于 2027 年初发布](https://www.aibase.com/news/43217) ⭐️ 7.0/10

12 月 31 日，黄仁勋在 No Priors 播客访谈中表示，英伟达的战略重心将从 GPU 硬件扩展到顶级 AI 基础大模型研发。其下一代开放模型 Nemotron 4 Super 预计于 2027 年初推出，重点面向编程、企业知识处理和 AI 智能体（AI agents）场景。 英伟达是 AI 算力的主导供应商，真正确立前沿级模型研发方向后，它将更直接地与头部模型厂商竞争，并能把模型与硬件进行协同设计。由于 Nemotron 系列以开放模型形式发布，构建 AI 智能体的企业和开发者有望从这家同时掌控芯片的公司处获得闭源 API 之外的选择。 英伟达此前已在物理 AI、人形机器人、自动驾驶和生物科学领域推出开放模型，但其语言模型仍落后于领先厂商；Nemotron 4 Super 已在 GTC 华盛顿站亮相，英伟达称其在编程和数学类工作负载上可实现最高 5 倍的 token 生成吞吐。参数量、训练数据及许可条款等具体信息尚未公开，2027 年初的时间表意味着该模型距离发布还有一年多。

aibase · AIbase · 12月31日 17:01

**背景**: Nemotron 是英伟达的开放模型系列，涵盖面向推理、编程、信息检索和智能体应用的大语言模型与多模态模型，以开放权重形式发布，英伟达还表示其训练数据和训练配方也一并开放。与闭源 API 不同，开放权重模型允许开发者下载并在自有基础设施上运行，但真正的开放性也取决于披露的数据和许可条款。与此同时，英伟达正把开放模型版图扩展到机器人、自动驾驶和生命科学领域，将该系列定位为拉动其计算平台需求的手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nemotron">Nemotron - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/topics/ai/nemotron">Nemotron AI Models | NVIDIA Developer</a></li>
<li><a href="https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/">NVIDIA Nemotron</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#large language models`, `#open models`, `#AI industry strategy`, `#Nemotron`

---

<a id="item-3"></a>
## [OpenBMB 开源全双工全模态智能体 MiniCPM-o 5.5](https://www.aibase.com/news/43215) ⭐️ 7.0/10

OpenBMB（面壁智能）以 Apache 2.0 协议开源了 MiniCPM-o 5.5，称其为原生全双工全模态智能体，基于 35B-A3B 混合专家（MoE）架构，能够同时听、看、说并调用工具。该模型借助名为 OmniAgent-Flow 的调度机制，在执行工具时仍持续感知画面与语音，可回应用户的打断与纠正，团队还声称其在 10B 参数以下模型中处于基准测试领先位置。 目前大多数语音和多模态助手仍是回合式的：回答时停止倾听，导致明显延迟且打断处理生硬。一个可边感知边行动、且以开放协议发布的全双工智能体，直指 AI 客服、实时音视频助手、车载与终端助手等实时产品的关键瓶颈，而 Apache 2.0 许可也让商业试验与私有化部署的门槛大幅降低。 OmniAgent-Flow 借用通信领域的时分复用（TDM）思想，将实时音视频流与工具调用按时间片交错调度，这意味着“感知”与“行动”是分时安排而非真正并行执行。模型总参数为 35B，但每步仅激活约 3B；官方材料只在 10B 以下模型的范围内强调基准领先，并未广泛公布与更大规模全模态系统的详细对比数据。

aibase · AIbase · 12月31日 17:01

**背景**: 全双工交互指模型在说话或执行任务的同时仍持续听和看，而不必等用户说完才开始处理，这正是语音智能体实现自然打断和任务中纠正的基础。混合专家（MoE）模型会把每个 token 路由到一小部分参数上，因此总参数量可以很大而每步计算量小得多，“35B-A3B”即表示总参数 35B、激活约 3B。MiniCPM-o 是 OpenBMB 的全模态产品线，把 MiniCPM 系列从文本、视觉扩展到音视频与语音一体化的智能体能力。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting. · GitHub</li>
<li>openbmb/MiniCPM-o-5_5 · Hugging Face</li>
<li>Unified Full-Duplex Framework - vLLM-Omni</li>

</ul>
</details>

**标签**: `#multimodal-LLM`, `#open-source`, `#mixture-of-experts`, `#voice-agents`, `#model-release`

---

<a id="item-4"></a>
## [Anthropic 被曝秘密收集 Claude 桌面端遥测数据，遭强烈反对后紧急停用](https://www.aibase.com/news/43214) ⭐️ 7.0/10

Anthropic 在未告知用户的情况下，悄悄为 Claude 桌面应用加入了数据采集功能，未经同意便将其安全设置、硬件规格和 VPN 使用情况发送回服务器，在引发公众强烈反对后紧急停用了该功能。公司称这次采集是一次反欺诈测试，时间跨度为 12 月 15 日至 27 日，覆盖范围不足桌面端用户的 10%。 这起事件对一家主流 AI 厂商而言是一次重大的信任与隐私考验：未经披露地采集设备与安全信号可能使用户面临去匿名化风险，并削弱企业在隐私敏感场景中部署该产品的信心。它也凸显出外界对 AI 公司究竟是在做反欺诈防护还是变相监控的日益严格的审视。 所采集的硬件规格、安全设置和 VPN 使用情况等信号，与反欺诈领域常用的设备指纹数据高度相似；Anthropic 称该测试仅覆盖 12 月 15 日至 27 日期间不足 10% 的桌面端用户，目前已关闭。由于遥测并未事先披露，且公开信息缺少技术细节，目前仍不清楚具体传输了哪些字段、数据如何存储，以及是否留存了任何数据。

aibase · AIbase · 12月31日 17:01

**背景**: 遥测（telemetry）指的是客户端软件自动采集数据并传输到中心系统用于监控与分析的做法，这在大多数现代应用中属于常规操作。设备指纹是一项相关的反欺诈技术，它通过综合硬件与软件信号——例如 GPU 渲染、屏幕分辨率和安全设置——来判断客户端是否为伪造配置文件或被入侵的账号。VPN 检测则常被应用用来识别经由代理路由的流量，通常与规避地域限制相关。此次争议的根源与其说是这些技术本身，不如说是未向用户作出披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/telemetry">What is telemetry? - IBM</a></li>
<li><a href="https://seon.io/resources/device-fingerprinting/">Device Fingerprinting : How It Stops Fraud | SEON</a></li>
<li><a href="https://www.privateinternetaccess.com/blog/vpn-detection/">VPN Detection: How It Works &amp; Tips to Maintain Privacy | PIA</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#privacy`, `#claude`, `#telemetry`, `#ai-governance`

---

<a id="item-5"></a>
## [法庭文件曝光 Meta「羊皮纸计划」：已扫描 123 万册图书用于 AI 训练](https://www.aibase.com/news/43203) ⭐️ 7.0/10

美国一桩 AI 版权诉讼中最新解封的法庭文件显示，Meta 于 2025 年年中启动的「羊皮纸计划」（Project Parchment）截至 2025 年 10 月 28 日已购入约 239 万册纸质书、扫描约 123 万册——做法是切掉书脊、把书页送进高速扫描设备——而其内部目标是在数月内完成 2000 万册的扫描。Meta 的法律立场借用 2025 年 Anthropic 案的判例，主张购买并破坏性扫描图书可能构成合理使用，尽管使用盗版副本训练不构成。 这为外界提供了一个难得的、具体可查的视角，用以观察前沿实验室究竟如何构建大语言模型背后数以百万计图书的语料库，同时把「买来的书」与「盗版的书」之间那条有争议的界线推到了公开法庭上。由于 Anthropic 案的裁决只是一份地区法院判决，法院如何认定 Meta 这条切书脊的流水线，将直接影响每一家采购或数字化训练数据的公司的版权风险。 上述数字仅统计到 2025 年 10 月 28 日，距离内部 2000 万册的目标还差得很远，说明该行动仍在扩大规模。Meta 的论证明确承认 Anthropic 使用盗版图书不构成合理使用，因此其主张能否成立，关键在于购买合法的二手书、再通过物理销毁的方式完成数字化，是否属于通过采购获得授权的合法获取途径。

aibase · AIbase · 12月31日 10:01

**背景**: 2025 年 6 月，联邦法官在 Bartz 诉 Anthropic 案中裁定，使用数百万册合法获得的图书训练大语言模型属于「极具转化性」的合理使用，但 Anthropic 另行使用盗版图书数据集则不构成，之后 Anthropic 同意以 15 亿美元达成和解。所谓破坏性扫描，就是切掉书脊、让书页能够送入高速扫描仪，这是把数百万册图书数字化的最快方式，Anthropic 也曾采用同样做法。Meta 目前正面临作家提起的类似版权诉讼，而新解封的文件表明，Anthropic 案的裁决直接促使它转向采购纸质书并扫描。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.afslaw.com/perspectives/alerts/landmark-ruling-ai-copyright-fair-use-vs-infringement-bartz-v-anthropic">Landmark Ruling on AI Copyright : Fair Use vs . Infringement in Bartz ...</a></li>
<li><a href="https://arstechnica.com/ai/2025/06/anthropic-destroyed-millions-of-print-books-to-build-its-ai-models/">Anthropic destroyed millions of print books to build its AI models</a></li>
<li><a href="https://avenuez.com/blog/bartz-v-anthropic-copyright-ruling-ai-training-fair-use/">Bartz v . Anthropic : What Brands Need to Know | Avenue Z</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#fair use`, `#AI training data`, `#Meta`, `#legal/regulation`

---

<a id="item-6"></a>
## [AI 用电激增：美国能源部动用紧急权力推迟多州煤电厂退役](https://www.aibase.com/news/43207) ⭐️ 6.0/10

美国能源部动用紧急权力，叫停了明尼苏达州 Sherco 煤电厂一台机组原定于 12 月 31 日的退役，并让其待命运行至 3 月 31 日。本月该部门还对分布在五个州的六座煤电厂下达了类似命令，理由是 AI 数据中心带来的用电需求以及电力供应紧张。 这些命令表明，AI 数据中心的需求增长正在直接重塑美国电力政策，迫使监管机构延长本已计划关停的老旧煤电机组的寿命。这将影响相关州的公用事业公司、电网运营商和电力用户，也会打乱脱碳时间表，并预示随着数据中心负荷攀升，供电紧张问题可能反复出现。 该行动依据的是 1935 年法律中的紧急条款，即《联邦电力法》第 202\(c\) 条，它允许能源部长在存在电力短缺风险时发布最长 90 天的紧急命令。位于明尼苏达州贝克尔市的 Sherco 电厂是该州最大电厂，两台在运机组总装机约 1704 兆瓦，同时也一直是一项备受关注的清洁改造计划的对象——该计划拟用太阳能、储能和新建输电线路取代煤电。

aibase · AIbase · 12月31日 12:01

**背景**: 《联邦电力法》第 202\(c\) 条赋予联邦政府在供电受到威胁时有限的紧急权力，可命令发电机组运行或在公用事业公司之间调配电力，这一工具过去多用于应对风暴、燃料中断或极端用电高峰。数据中心，尤其是为 AI 训练和推理而建的设施，是美国新增电力需求增长最快的来源之一，电网规划者已警告供应可能赶不上并网排队速度与机组退役速度。建于 20 世纪 70 年代、坐落在密西西比河畔的 Sherco 电厂，一直是明尼苏达州“如何在不停电的前提下退煤”争论的核心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Sherburne_County_Generating_Station">Sherburne County Generating Station - Wikipedia</a></li>
<li><a href="https://www.tftc.io/doe-emergency-order-ai-data-centers-backup-generators-pjm-record-demand">DOE Orders Data Centers to Backup Power Amid PJM Record...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R49326/R49326.1.pdf">Data Centers and the Electricity Grid: Frequently Asked Questions</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#energy`, `#data centers`, `#power grid`, `#policy`

---

<a id="item-7"></a>
## [韩国允许公务员在特定情形下挂断 AI 热线电话](https://www.aibase.com/news/43202) ⭐️ 6.0/10

韩国发布了紧急指南，允许公务员在以下情形下直接挂断公共热线上的 AI 助手通话而不受处罚：来电者反复拨打、等待时间过长、言语粗鲁或辱骂，或者 AI 未主动披露自己是 AI。该规则属于面向处理公民热线的公务员的临时性指引，而非永久性法规。 这是政府明确划定“人类与 AI 代理在面向公民的公共服务中各自能处理什么”边界的早期具体案例，同时把对公务员的保护与 AI 披露问责结合起来。随着越来越多机构用语音代理替代电话线路，这类规则可能影响公共部门 AI 部署如何在效率、透明度与员工权益之间取得平衡。 身份验证仍然要求来电者必须与真人通话，而涉及生命危险的紧急情况则适用另一套规则，本指南不予以覆盖。这些例外条款表明，允许挂断的权限范围仅限于非紧急的行政咨询，并非一项普遍性的终止通话权。

aibase · AIbase · 12月31日 10:01

**背景**: 韩国的《人工智能基本法》（AI Basic Act）是一部面向人工智能的综合性框架法律，已于 2026 年 1 月 22 日生效，其中规定生成式 AI 的输出需加标注，并在适当场景中披露 AI 的使用。全球范围内，政府机构一直在公共热线部署 AI 语音代理，以减少等待时间和案件积压。此次紧急指南把这种透明化逻辑延伸到电话渠道，同时也给了公务员结束与 AI 系统通话的正式依据。

<details><summary>参考链接</summary>
<ul>
<li>South Korea AI Basic Act</li>
<li><a href="https://betaquick.com/blog/ai-voice-agents-government-health-contractors/">AI Voice Agents for Government Health | BetaQuick</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#AI agents`, `#AI policy`, `#public sector AI`, `#South Korea`

---

<a id="item-8"></a>
## [微软 AI 首席执行官苏莱曼发布 2027 年 15 项 AI 预测](https://www.aibase.com/news/43200) ⭐️ 6.0/10

12 月 29 日，微软 AI 首席执行官穆斯塔法·苏莱曼发布了《2027 年 AI 的 15 项预测》，内容涵盖治理争议、自我维持的自主智能体、劳动力结构重组、前沿安全，并预计人形机器人数量将超过 10 万台。其中较为大胆的判断是，他预测 2027 年将出现一场&quot;AI 权利&quot;政治运动，部分人会开始把 AI 系统视为&quot;道德受动者&quot;（moral patients）。 苏莱曼是主导微软 AI 战略的最高层管理者之一，因此他的预测被视为一家大型实验室对未来两年智能体、机器人技术以及 AI 治理走向的信号。他把&quot;AI 权利&quot;论述定性为对对齐与控制能力的削弱，也在当前关于如何界定和监管 AI 系统的争论中公开表明了自己的立场。 苏莱曼认为，赋予 AI 系统道德地位会削弱对齐效果与人类控制力，这实际上是在暗批 Anthropic 等机构通过模型宪法和游说活动推动 AI 人格化的做法。该内容是一份简短、高层次的预测清单，而非技术性深度分析，因此这些论断带有较强的推测性，在 2027 年之前难以被证伪。

aibase · AIbase · 12月31日 10:01

**背景**: &quot;道德受动者&quot;（moral patient）指的是其自身利益在道德上应被考量的存在，与之相对的是能为自身行为负责的&quot;道德施动者&quot;（moral agent）；关于 AI 能否成为道德受动者的争论，正是 AI 权利讨论的核心。Anthropic 提出的&quot;宪法式 AI&quot;（Constitutional AI）方法通过一套书面原则——即&quot;宪法&quot;——来训练模型，而苏莱曼等批评者认为这类做法正在把模型当作具有地位的主体而非工具。&quot;自我维持&quot;的智能体指的是能够在极少或没有人类输入的情况下进行规划、行动、记忆与学习的系统，不少研究者认为这一能力前沿与机器人技术和物理基础设施的进展密切相关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Moral_patienthood">Moral patienthood - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input">Collective Constitutional AI - Anthropic</a></li>
<li><a href="https://www.holagary.com/en/blog/engineering-self-sustaining-ai-autonomous-agents">Engineering Self - Sustaining AI Autonomous Agents ...</a></li>

</ul>
</details>

**标签**: `#AI predictions`, `#AI governance`, `#autonomous agents`, `#humanoid robots`, `#AI safety`

---