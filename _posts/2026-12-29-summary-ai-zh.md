---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29 23:03:22 +0000
lang: zh
report: ai
---

> 从 154 条内容中筛选出 6 条重要资讯。

---

1. [顶级 AI 公司负责人将于 2 月出席国会听证，安全担忧加剧](#item-1) ⭐️ 7.0/10
2. [Google DeepMind 为 Gemini 模型增设密码分析安全护栏](#item-2) ⭐️ 7.0/10
3. [美国男子依照 ChatGPT 推荐路线登山，坠落 9 米悬崖](#item-3) ⭐️ 6.0/10
4. [研究者为 LLM 驱动的数据智能体提出可靠性操作边界](#item-4) ⭐️ 6.0/10
5. [科学家用电子游戏结合 fMRI 绘制人类大脑导航网络全景图](#item-5) ⭐️ 6.0/10
6. [OpenAI 为 Codex Cloud 增加 iOS 应用实时预览](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [顶级 AI 公司负责人将于 2 月出席国会听证，安全担忧加剧](https://www.winchesterstar.com/associated_press/washington/leaders-of-top-ai-companies-are-set-to-testify-before-congress-in-february-as-security/article_5d0ec33a-227b-59ae-b3e7-7ee497fd038e.html) ⭐️ 7.0/10

多家大型 AI 公司的负责人计划于 2 月出席国会听证会，此次听证的背景是对 AI 安全与监管需求的担忧不断上升。报道确认了作证的时间安排在 2 月，但未披露具体出席的高管姓名、所属委员会或确切的听证日期。 让领先 AI 实验室的掌门人公开作证，意味着 AI 监管已从技术层面的讨论进入主流立法审查阶段，这可能会影响未来的透明度、安全测试和责任认定要求。这一进程中的决定不仅会影响出席作证的公司，也会波及在其模型之上构建应用的广大开发者与企业生态。 目前公开的信息缺少技术细节：听证会与安全担忧相关，但议程、证人名单以及可能讨论的立法提案均未具体说明。因此，作证的实际范围仍不明确，例如是否会涉及前沿模型风险、国家安全用途或透明度义务等问题。

gdelt · winchesterstar.com · 12月29日 22:15

**背景**: 国会听证会是美国立法者在起草或推进法案前收集产业界与专家证词的常规方式；随着 AI 能力提升与应用普及，科技公司高管已多次被要求出席。近年来，美国立法者已就 AI 安全、安保与透明度等问题举行了一系列听证会，但美国至今仍缺乏全面规范 AI 的联邦立法，监管权分散在多个机构与各州之间。因此，AI 公司负责人高调亮相，是观察立法讨论走向的重要风向标。

**标签**: `#AI policy`, `#AI safety`, `#regulation`, `#Congress`, `#tech industry`

---

<a id="item-2"></a>
## [Google DeepMind 为 Gemini 模型增设密码分析安全护栏](https://www.aibase.com/news/43167) ⭐️ 7.0/10

Google DeepMind 宣布为 Gemini 启用专门的密码分析安全护栏，首批部署在 Carbon 和 Neon 模型上，同时更新其禁止使用政策，禁止利用这些模型削弱主流加密系统。新护栏针对三类高风险用途：直接破解常用加密方案、削弱现代密码学所依赖的数学困难性假设，以及与计算复杂度相关的滥用行为。 此举使 Google 成为继 Anthropic 和 OpenAI 之后最新一家将密码分析视为受限两用能力的前沿实验室，表明主要 AI 厂商正趋于在 AI 辅助加密攻击成熟之前主动设限。这将直接影响安全研究人员、密码学者和企业能向前沿模型提出哪些请求，并可能波及后量子迁移与防御性安全工作。 Google DeepMind 承认，针对密码分析这类两用操作所设置的 AI 护栏偶尔会产生不必要的拒绝，并表示正在持续优化以减少误判。公司还强调该部署仍会支持防御性安全和后量子密码迁移，此次政策调整是在与多方讨论以及美国政府相关进展的背景下作出的。

aibase · AIbase · 12月29日 17:01

**背景**: 密码分析是研究如何破解或削弱加密体系的学科，而现代安全很大程度上依赖“困难性假设”——即被认为在计算上不可行的数学问题，例如大数分解。AI 的快速进展以及量子计算的前景，让人们担心这些假设可能比预期更快被攻破，这正是各实验室为 AI 辅助的密码分析设置护栏的原因。后量子密码指的是为抵御此类攻击而设计的新算法，向其后迁移是整个行业正在进行的一项庞大工程。这些护栏本质上是作用于模型行为的双用途过滤器，因此必须区分正当研究与恶意请求，而误判正是这一机制的已知问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini - deepmind.google</a></li>
<li><a href="https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/">Google says it’s adding guardrails to prevent Gemini from ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html">Google Bans Use of Gemini to Crack Encryption Following OpenAI and...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#cryptography`, `#Gemini`, `#Google DeepMind`, `#security policy`

---

<a id="item-3"></a>
## [美国男子依照 ChatGPT 推荐路线登山，坠落 9 米悬崖](https://www.etnews.com/20261229000358) ⭐️ 6.0/10

据 ETNews 报道，美国一名男子在按照 ChatGPT 推荐的登山路线行进时，从约 9 米高的悬崖坠落。该事件被视为依赖 AI 生成导航建议而导致现实伤害的一个具体案例。 这一事件把关于大语言模型幻觉与可靠性的抽象讨论变成了切实的安全事故，说明当 AI 输出看似合理却未经核实的信息被用于涉及人身安全的决策时可能造成危险。它也会促使 AI 服务商和用户把聊天机器人视为不具备权威性的信息来源，尤其在导航、医疗、法律等高风险领域。 报道描述的是一起孤立的个案，未对所使用的提示词、模型版本，或该路线是否与官方登山地图核对过做任何技术分析。值得注意的是，除非明确调用检索功能，ChatGPT 本身并不接入权威的步道或地形数据，因此其路线建议属于生成的文本，而非经过核实的导航信息。

gdelt · etnews.com · 12月29日 22:15

**背景**: 大语言模型通过根据训练数据中的模式预测可能的文本来生成回答，这使其容易产生“幻觉”——即听起来合理且自信、但事实上错误或凭空捏造的内容。与专用地图应用不同，通用聊天机器人并非为核验实时地理信息、步道封闭情况或地形风险而设计。OpenAI 自身的研究也承认，幻觉源于这类模型的训练与评估方式，该公司也已在医疗、法律等高风险建议领域不断划定边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/why-language-models-hallucinate/">Why language models hallucinate | OpenAI</a></li>
<li><a href="https://roi.com.au/know-how/chatgpt-ai-tools/what-are-the-risks-of-relying-on-chatgpt-too-much">What are the risks of relying on ChatGPT too much? | roi.com.au</a></li>
<li><a href="https://opentools.ai/news/openai-draws-the-line-no-more-tailored-medical-or-legal-advice-from-chatgpt">OpenAI Draws the Line: No More Tailored Medical or Legal Advice ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#hallucination`, `#LLM reliability`, `#navigation`, `#tech news`

---

<a id="item-4"></a>
## [研究者为 LLM 驱动的数据智能体提出可靠性操作边界](https://www.eurekalert.org/news-releases/1157403) ⭐️ 6.0/10

根据一项以「超越炒作」为主题的 EurekAlert 公告，研究者提出了一个具体的操作边界，用来界定 LLM 驱动的数据智能体在哪些条件下可以被可靠地部署。该工作希望用明确的适用条件取代笼统乐观的宣称，说明这类智能体何时能正常工作、何时会失败。 目前，部署智能体式分析系统的从业者缺少公认的判断标准来确认 LLM 数据智能体何时足以在生产环境使用，因此一个明确的边界有助于设定现实预期并界定部署范围。对于在自主智能体与传统流水线之间做选择的数据工程与分析团队而言，这一界定很有意义。 该条目属于新闻稿式公告，没有附带论文链接、方法细节或量化基准，因此仅凭公告无法独立评估所提出的边界究竟有多可靠。读者更应把它看作一个研究方向提示，而非已经被验证的结论。

gdelt · eurekalert.org · 12月29日 22:15

**背景**: LLM 驱动的智能体通常由智能体核心、记忆模块、工具与规划模块组成，使模型能够推理多步任务并操作外部系统，而不仅仅是回答问题。数据智能体把这一模式用于数据工程与分析流程，它会根据用户意图和数据上下文动态选择数据源、操作和工具，而不是沿固定的静态流水线执行。由于智能体一旦接触真实数据和生产系统，错误就可能在多个步骤之间传播，因此企业部署中真正的制约因素往往是可靠性，而非模型本身的能力上限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/introduction-to-llm-agents/">Introduction to LLM Agents | NVIDIA Technical Blog</a></li>
<li><a href="https://www.snowflake.com/en/fundamentals/what-are-ai-agents-understanding-their-role-and-impact/?trk=article-ssr-frontend-pulse_little-text-block">What Are AI Agents ? Types, Use Cases and Benefits</a></li>
<li><a href="https://arxiv.org/html/2509.23988">LLM / Agent -as- Data -Analyst: A Survey</a></li>

</ul>
</details>

**标签**: `#llm-agents`, `#data-agents`, `#reliability`, `#evaluation`, `#ai-research`

---

<a id="item-5"></a>
## [科学家用电子游戏结合 fMRI 绘制人类大脑导航网络全景图](https://www.eurekalert.org/news-releases/1157409) ⭐️ 6.0/10

神经科学家让志愿者躺在功能性磁共振成像（fMRI）扫描仪中，在电子游戏里穿行虚拟城市街道，同时记录其大脑活动，从而系统地标定出参与空间导航的全部脑区。相比以往主要聚焦海马体和内嗅皮层的研究，这项工作给出了人类导航网络更完整的图景。 该研究表明空间导航依赖的是广泛分布的脑区网络，而非少数被深入研究的“导航细胞”，这可能改变研究者对定向能力及其失效机制的理解方式。它还提供了一种可被其他实验室复用的、基于游戏的自然化实验范式，长期来看或有助于研究衰老和神经退行性疾病中的空间定向障碍。 该研究采用沉浸式、游戏化的虚拟环境，而非传统啮齿类和人类导航研究中高度简化的迷宫，其脑区图谱来自 fMRI 的血流信号——这是一种间接且分辨率相对粗糙的神经活动测量方式。目前可获得的报道属于新闻稿性质，因此样本量、所识别脑区的确切清单以及论文发表期刊等具体信息尚未详细披露。

gdelt · eurekalert.org · 12月29日 22:15

**背景**: 数十年研究已表明，大脑会构建一张内在的空间地图：海马体中的位置细胞在动物处于特定地点时放电，内嗅皮层中的网格细胞则以六边形格点方式覆盖环境，John O&\#x27;Keefe 以及 May-Britt Moser 和 Edvard Moser 因这一系列发现获得 2014 年诺贝尔生理学或医学奖。这些细胞与头部朝向细胞、速度细胞协同工作，共同追踪你所处的位置和移动方式。功能性磁共振成像（fMRI）通过检测血氧变化以无创方式测量大脑活动，被广泛用于绘制任务进行时哪些脑区被激活——不过它测量的是血流而非神经元本身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medicalxpress.com/news/2026-12-video-game-neuroscientists-brain-area.html">Using a video game , neuroscientists map every brain area we use to...</a></li>
<li><a href="https://www.biorxiv.org/content/10.64898/2026.05.07.723541v1">Spatial navigation through evolution: a single-cell atlas of ...</a></li>

</ul>
</details>

**标签**: `#neuroscience`, `#brain-mapping`, `#spatial-navigation`, `#research`, `#cognitive-science`

---

<a id="item-6"></a>
## [OpenAI 为 Codex Cloud 增加 iOS 应用实时预览](https://www.aibase.com/news/43153) ⭐️ 6.0/10

OpenAI 的 Codex Cloud 现已支持 iPhone 和 iPad 应用实时预览，聊天界面旁提供交互式窗格，用户可以通过自然语言生成、预览、测试和编辑 iOS 应用，无需使用 Xcode。 这显著降低了 iOS 开发的门槛：用户可以用自然语言描述应用需求，并在 Codex Cloud 中立即查看和交互结果，使非 iOS 开发者也能更方便地进行原型设计和迭代测试。 交互式预览窗格在桌面端和移动端均显示于聊天旁边，支持在同一工作流中生成代码、与应用交互并进行编辑；但该公告未提供基准测试、技术实现细节或可用性与定价信息。

aibase · AIbase · 12月29日 11:01

**背景**: Codex Cloud 是 OpenAI 的编码环境，可在 OpenAI 托管的计算机上运行任务，并允许用户从桌面端、网页端或移动端开始或继续工作。传统 iOS 开发通常依赖 Xcode 和 Apple 的 macOS 工具链，因此基于浏览器的预览和交互测试减少了对本地 IDE 的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>
<li><a href="https://openai.com/codex/">Codex | AI Coding Partner from OpenAI</a></li>
<li><a href="https://tryaiskill.com/skills/openai/ios-simulator-browser">iOS Simulator Browser - General agent skill - TryAISkill</a></li>

</ul>
</details>

**标签**: `#OpenAI Codex`, `#iOS development`, `#AI coding assistants`, `#developer tools`, `#natural language programming`

---