---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24 23:02:37 +0000
lang: zh
report: ai
---

> 从 71 条内容中筛选出 10 条重要资讯。

---

1. [Figure 推出“The Loop”：400 台 Figure03 实现 5 分钟闭环真实世界强化学习](#item-1) ⭐️ 8.0/10
2. [OpenAI“Animating Worlds”展示用 GPT-Ada 生成可修改的代码驱动 3D 动画](#item-2) ⭐️ 7.0/10
3. [微软以 Aion 1.0 Instruct 取代 Phi Silica，重塑 Windows 11 端侧 AI](#item-3) ⭐️ 7.0/10
4. [Cloudflare REACT 求助量激增 3000%，AI 驱动攻击加速](#item-4) ⭐️ 7.0/10
5. [dbshare.town 通过 AT Protocol 发布共享 SQLite 数据库](#item-5) ⭐️ 6.0/10
6. [Datasette Edit：基于 WebAssembly 与 Pyodide 的纯浏览器 SQLite 编辑工具](#item-6) ⭐️ 6.0/10
7. [Claude Code 为 Pro、Max、Ultra 推出跨项目消息功能（Beta）](#item-7) ⭐️ 6.0/10
8. [报道称 OpenAI 2027 年算力账单将超 900 亿美元，IPO 压力上升](#item-8) ⭐️ 6.0/10
9. [奥尔特曼称 AI 已在重要方面超越人类，呼吁设立联邦 AI 监管机构](#item-9) ⭐️ 6.0/10
10. [MetaReal 禁止员工未经批准进行非 AI 工作](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Figure 推出“The Loop”：400 台 Figure03 实现 5 分钟闭环真实世界强化学习](https://www.aibase.com/news/33098) ⭐️ 8.0/10

Figure 在同一栋大楼内部署了 400 台 Figure03 人形机器人，让它们在统一配置的洗碗工位周围完全自主作业，并将该设施命名为 The Loop。大约每 5 分钟，系统就完成一次完整循环：上传试错数据、进行大模型微调，再通过 OTA 将更新后的策略下发给整个机器人集群。 对于人形机器人而言，从零开始在真实世界中做强化学习或在线自适应一直十分罕见，业界通常先在仿真中训练，因此 400 台机器人、5 分钟一轮的迭代闭环是迈向集群级具身学习的重要一步。如果这一迭代速度能够持续，将大幅缩短把操作技能从“勉强可用”打磨到“稳定可靠”所需的时间，其影响会波及物流、制造和家庭机器人等多个领域。 Figure CEO Brett Adcock 将这一闭环描述为让机器人通过物理交互积累经验的方式，而公司自己给出的算例也说明规模化为何关键：要从统计上区分 60% 与 56% 的成功率，每组大约需要 2,400 次尝试，若两组各配置 200 台机器人，则每台机器人只需约 12 次尝试。值得注意的是，该部署目前限定在单一建筑内的标准化洗碗任务上，报道对模型规模、安全把关以及 OTA 更新的回滚机制等技术细节披露有限。

aibase · AIbase · 12月24日 17:01

**背景**: Figure AI 是一家总部位于美国加州的机器人公司，其第三代产品 Figure03 人形机器人面向折叠衣物、洗碗、浇花等日常场景设计，并用于运行其自研的 Helix AI 模型。在强化学习中，策略需要通过反复试错来改进，但用实体机器人做真实世界强化学习成本高、速度慢，因此当前人形机器人的运动控制与操作能力大多先在仿真中训练再迁移到硬件上。OTA 策略更新——像手机接收软件升级那样远程向整个机器人集群下发新的模型权重——正是让这种快速“硬件在环”训练循环成为可能的关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.figure.ai/">Figure is the first-of-its-kind AI robotics company bringing a general...</a></li>
<li><a href="https://humanoid.press/database/database-figure-03-humanoid-robot/">Figure 03 Humanoid Robot by Figure AI</a></li>
<li><a href="https://arxiv.org/pdf/2508.12252">Robot Trains Robot : Automatic Real - World Policy Adaptation and...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#reinforcement learning`, `#embodied AI`, `#humanoid robots`, `#real-world RL`

---

<a id="item-2"></a>
## [OpenAI“Animating Worlds”展示用 GPT-Ada 生成可修改的代码驱动 3D 动画](https://www.aibase.com/news/33094) ⭐️ 7.0/10

OpenAI 发布名为“Animating Worlds”的展示项目，艺术家借助 GPT-Ada（通过 OpenAI Voyager 计划推出的首个模型）将自然语言提示转化为代码驱动的 3D 动画与物理仿真。演示场景包括 900 万网格的洋流、露珠脱离表面以及公羊角上的红围巾，模型会自动调用 3D 工具完成构建。 由于 GPT-Ada 输出的是代码和参数而非像素，生成的场景在事后可以被拆解和修改，这正好弥补了端到端视频生成的短板——成品被锁死在单段渲染画面中，跨镜头一致性也容易漂移。这也让代码驱动生成成为视频扩散模型在专业动画工作流中的工程化补充路径。 该展示强调通过暴露的参数与工具调用实现可编辑性，而非输出单一渲染视频；但报道篇幅简短且偏宣传性质，没有给出基准测试、技术论文、定价或 GPT-Ada 与 Voyager 计划的普遍可用性信息。读者还需注意，OpenAI 的“Voyager”计划与广为人知的 MineDojo“Voyager”Minecraft 智能体同名但并非同一事物。

aibase · AIbase · 12月24日 15:01

**背景**: OpenAI Voyager 是 OpenAI 发布模型的一项计划，GPT-Ada 是通过该计划开放的首个模型，已在 OpenAI 内部以及物理学家的长期研究问题中得到应用。在生成式 3D 与视频领域，端到端模型直接输出像素序列；而代码驱动路线则让语言模型编写可执行的场景代码与参数，再由 3D 引擎渲染，从而以部分画面质感换取可控性、可复现性与可编辑性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://openai.com/index/gpt-ada-physics/">GPT-Ada helps physicists make progress on decades-old ...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#3D animation`, `#code generation`, `#physics simulation`, `#OpenAI`

---

<a id="item-3"></a>
## [微软以 Aion 1.0 Instruct 取代 Phi Silica，重塑 Windows 11 端侧 AI](https://www.aibase.com/news/33092) ⭐️ 7.0/10

从 2027 年 1 月起，微软将在 Windows 11 AI+ PC 上以 Aion 1.0 Instruct 取代 Phi Silica 作为本地 AI 基础模型，参数量从 3.8B 降至 2.3B（减少 39.47%），上下文窗口则从 3,500 个 token 扩展至 32,000 个（增幅 814.29%）。新模型不再局限于 NPU，独立 GPU 也可协同工作，并且降低了 40+ TOPS 的 NPU 门槛，使更多存量电脑能够使用，同时将以静默后台更新的方式分阶段推送。 更小的模型参数配上近九倍大的上下文窗口，让端侧 AI 在长文档摘要和多轮助手任务上真正可用，无需往返云端；而放宽的硬件要求则把可用设备范围从当前 Copilot+ PC 扩展到更多存量 Windows 设备。对微软而言，这也降低了内存与算力占用，对续航以及把 AI 功能以系统内置形式而非独立应用方式交付都很关键。 微软将 Aion 1.0 Instruct 定位为面向端侧文本与操作系统场景优化的小型语言模型基础模型，它兼容现有的 Windows AI API，因此开发者现在就可以提前试用。上下文扩展至 32K token 的同时还加入了独立 GPU 支持，但公告中并未说明取代 40 TOPS Copilot+ 基准的新门槛具体是多少。

aibase · AIbase · 12月24日 15:01

**背景**: Phi Silica 是微软引入 Windows 11 的小型语言模型，用于在 Copilot+ PC（最初从骁龙 X 系列设备开始）上驱动摘要、文本改写等本地 AI 功能。Copilot+ PC 是要求配备算力超过 40 TOPS（每秒万亿次运算）NPU 的一类 Windows 11 硬件，而目前高通、英特尔和 AMD 的大多数 AI 处理器也只是刚刚越过这一门槛。Aion 1.0 Instruct 由微软于 2026 年 11 月发布并上传至 Hugging Face，是自 2027 年 1 月起成为 Windows 生态内置 SLM 的继任模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://devblogs.microsoft.com/foundry-on-windows/aion-instruct-local-ai-windows-gpu/">Microsoft Aion Instruct: Local AI on Windows Expands to GPU</a></li>
<li><a href="https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B">microsoft/Aion-1.0-Instruct-2.3B · Hugging Face</a></li>
<li><a href="https://www.infoworld.com/article/4251596/microsofts-aion-1-0-instruct-a-better-on-device-language-model-for-windows.html">Microsoft’s Aion 1.0 Instruct: A better on-device language ...</a></li>

</ul>
</details>

**标签**: `#on-device AI`, `#small language models`, `#Microsoft`, `#Windows 11`, `#model efficiency`, `#NPU`

---

<a id="item-4"></a>
## [Cloudflare REACT 求助量激增 3000%，AI 驱动攻击加速](https://www.aibase.com/news/33079) ⭐️ 7.0/10

12 月 22 日，Cloudflare 表示其 REACT 事件响应团队在 12 月收到的求助请求激增了 3000%，多个组织正借助 AI 智能体攻击框架加快入侵速度，甚至有国家背景黑客被怀疑入侵了政府机构。攻击者的目标也在转向监控薄弱的测试、预发布和 QA 环境，这些环境往往存有源代码或真实凭据。 这一激增表明 AI 智能体正在大幅降低入侵成本并提升攻击节奏，使非生产环境成为防守方的高价值薄弱环节。那些把预发布和测试系统视为低风险的安全团队、DevSecOps 团队和 AI/ML 团队，需要重新评估这些环境中的凭据管理与监控。 3000% 这一数字特指自 12 月 1 日以来 Cloudflare REACT 团队接到的事件响应求助电话，出自 Cloudflare 的一篇博客文章，公开报道仍停留在较宏观层面，除疑似国家背景活动外未点名具体受害者。测试与预发布环境之所以危险，是因为它们经常复用生产部署凭据，并存有源代码、签名材料与云凭据，却缺乏生产级别的监控。

aibase · AIbase · 12月24日 10:01

**背景**: REACT（Cloudforce One REACT）是 Cloudflare 旗下的精英事件响应团队，旨在弥合边界防御与实战化入侵响应之间的缺口。在攻击侧，诸如 HexStrike AI MCP Agents 这类 AI 智能体渗透测试框架把 150 多种安全工具与十余个自主智能体打包在一起，使自动化利用和横向移动的成本大幅降低。非生产环境——开发、QA、预发布和测试环境——通常包含源代码、签名材料、云凭据以及访问内部服务的权限，这正是它们日益成为攻击目标的原因。

<details><summary>参考链接</summary>
<ul>
<li>Introducing REACT: Why We Built an Elite Incident Response Team | Cloudflare Blog</li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#cyberattacks`, `#Cloudflare`, `#test environments`

---

<a id="item-5"></a>
## [dbshare.town 通过 AT Protocol 发布共享 SQLite 数据库](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia 开发的 SQLite 数据库共享服务 dbshare.town 通过支撑 Bluesky 的 AT Protocol 发布数据库文件，并在 2026 年 Datasette Advent 视频系列的第 24 天中进行了演示。视频展示了该服务的工作方式，以及如何直接在 Datasette Lite 中打开这些共享数据库。 由于文件存放在用户自己的 AT Protocol 个人数据服务器（PDS）上，dbshare.town 的运营者本身无需托管任何共享数据库，从而把一个去中心化社交协议变成了免费的文件托管与分发层。它还展示了一条无需自建专门托管设施即可发布数据集、并通过 Datasette Lite 在浏览器中查询的实用路径。 数据库作为公开数据存储在用户自己的 PDS 上，而不是 dbshare.town 的服务器上，因此持久化与带宽成本转移到了用户所选的 PDS。Datasette Lite 集成意味着 SQLite 文件是在浏览器中通过 WebAssembly 加载和查询的，而非在服务器端运行。

rss · Simon Willison · 12月24日 22:58

**背景**: AT Protocol 是 Bluesky 背后的去中心化协议，其中每个用户的身份和带签名的数据仓库都托管在个人数据服务器（PDS）上，用户可以选择或自行搭建 PDS。Datasette 是 Simon Willison 开发的通过网页界面浏览 SQLite 数据库的工具，而 Datasette Lite 则利用 Pyodide 和 WebAssembly 在浏览器中直接运行完整的 Python 应用，因此无需服务器即可查询数据库。通过把 SQLite 文件作为数据发布到用户的 PDS 上，dbshare.town 将两者结合：任何人都能分享数据库，其他人则可在客户端浏览。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://safeguard.sh/resources/blog/at-protocol-explained-self-hosting-a-bluesky-personal-data-server-pds">AT Protocol Explained : Self-Hosting a Bluesky PDS | Safeguard Blog</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://datasette.io/videos/day-4-datasette-lite">Datasette in WebAssembly using Datasette Lite - video transcript</a></li>

</ul>
</details>

**标签**: `#sqlite`, `#datasette`, `#at-protocol`, `#datasette-lite`, `#decentralized-storage`

---

<a id="item-6"></a>
## [Datasette Edit：基于 WebAssembly 与 Pyodide 的纯浏览器 SQLite 编辑工具](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent 系列第 23 天的内容中发布了 Datasette Edit（edit.datasette.io），它可以在浏览器内完成 SQLite 数据库文件的创建、修改与清洗。该工具由 Datasette Lite 演化而来，并可选择通过连接用户现有 OpenRouter 账户的 Datasette Agent 后端来提供 AI 驱动的探索与清洗操作。 它为用户提供了一种私密、免安装的方式来清洗和重塑 SQLite 文件，因为文件操作完全在本地浏览器中进行，而非发送到远程服务器。可选的 AI 辅助路径还展示了如何将 Datasette Agent 这类智能体后端接入用户自带密钥的 OpenRouter 账户，以完成数据清洗任务。 Datasette Edit 沿用了 Datasette Lite 的思路，即通过编译为 WebAssembly 的 Pyodide 版 Python 在浏览器中运行完整的 Datasette Python Web 应用，但将其目标从只读探索改造成了围绕编辑工具展开。AI 功能默认关闭，需要搭配 Datasette Agent 后端以及用户已有的 OpenRouter 账户，因此除非用户主动启用，否则不会有数据被发送给模型。

rss · Simon Willison · 12月23日 23:55

**背景**: Datasette Lite 是一个利用 Pyodide（编译为 WebAssembly 的 Python 构建）在浏览器中直接运行完整服务端 Datasette Python Web 应用的项目，用户无需安装任何东西即可探索 SQLite 数据库。Datasette Agent 是配套项目，为 Datasette 提供由大语言模型驱动的智能体；OpenRouter 则是一个统一 API，通过单一账户即可访问来自众多厂商的数百个 AI 模型。Datasette 本身是一个用于探索和发布数据的开源工具，常与 SQLite 文件配合使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://github.com/datasette/datasette-agent">GitHub - datasette/datasette-agent: An LLM-powered agent for ...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#sqlite`, `#webassembly`, `#pyodide`, `#ai-agents`

---

<a id="item-7"></a>
## [Claude Code 为 Pro、Max、Ultra 推出跨项目消息功能（Beta）](https://www.aibase.com/news/33093) ⭐️ 6.0/10

Claude Code 在 12 月 22 日的更新日志中宣布，Projects 现已支持跨项目消息功能（Beta 版），使不同项目中的 Claude 实例可以直接交换信息，而不再需要用户手动复制和转述上下文。该功能同时覆盖 Claude 和 Claude Code，面向 Pro、Max 与 Ultra 订阅用户开放。 项目之间的上下文隔离，一直是开发者在多个仓库、微服务或客户代码库之间切换时最繁琐的痛点之一。让不同项目中的 Claude 实例直接通信，使 Projects 从单纯的作用域隔离机制升级为轻量级的协作层；在 Anthropic 与竞争对手围绕上下文管理而非原始模型能力展开竞争之际，这一点尤为重要。 该功能被明确标注为 Beta 版本，且仅向付费订阅层级开放；更新日志只提到支持信息查询“等”能力，并未详细说明完整功能范围。Anthropic 尚未公布消息如何路由与划定范围、存在哪些使用限制、以及任何基准测试等技术细节；此前每个项目都保持完全独立的上下文。

aibase · AIbase · 12月24日 15:01

**背景**: Claude Code 是 Anthropic 推出的智能体编码工具，可通过终端、IDE 和网页界面使用；Projects 则是它用于将相关工作归入彼此隔离的上下文中的功能。由于 Claude Code 主要依靠 CLAUDE.md 文件、子智能体（subagents）和技能（skills）等智能体脚手架来管理大型代码库，而非依赖上下文窗口的原始容量，因此把一个项目中的知识转移到另一个项目过去通常意味着手动切换和重新提问。更早之前，Claude Code 已推出跨会话消息功能，允许彼此独立的会话互相发现，并通过 ListAgents、SendMessage 等工具交换纯文本消息，实现状态查询、任务交接以及跨 worktree 的协作——此次 Projects 的新功能把这一思路从会话层面扩展到了项目层面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicatchup.com/news/claude-code-cross-session-messaging">Claude Code Cross -Session Messaging : How It Works | AI Catchup</a></li>
<li><a href="https://claudefa.st/blog/guide/mechanics/cross-session-messaging">Claude Code Cross -Session Messaging : How It Works</a></li>
<li><a href="https://www.thepromptera.com/blog/en/2026-07-01-claude-code-large-codebase-context-management/">Claude Code in Large Codebases: Context Without... | ThePromptEra</a></li>

</ul>
</details>

**标签**: `#claude-code`, `#ai-coding-tools`, `#anthropic`, `#context-management`, `#product-release`

---

<a id="item-8"></a>
## [报道称 OpenAI 2027 年算力账单将超 900 亿美元，IPO 压力上升](https://www.aibase.com/news/33089) ⭐️ 6.0/10

一份新报告称，OpenAI 在 2027 年的算力支出将超过 900 亿美元，约占其当年预计营收的 86%，并在 2028 年进一步升至 1200 亿至 1600 亿美元。同一份报告还称，融资市场降温正迫使该公司加快 IPO 进程，尽管截至 11 月其约 500 亿美元的年化营收增长几乎停滞。 这些数字直观地说明了前沿 AI 研发已变得多么资本密集：如果算力成本真的吞掉约 86%的营收，毛利率将受到严重挤压，而在这种规模下，公开股票市场可能成为唯一可行的融资渠道。这一态势不仅影响 OpenAI，也影响整个 AI 基础设施供应链上的芯片厂商、数据中心开发商和电力供应商，以及如今必须为一场 AI IPO 定价的投资者。 这些数字仅出自一份来源单薄、未披露原始数据或测算方法的报告，且“据报道”的表述意味着 900 亿美元、1200 亿至 1600 亿美元，以及 350 亿（2026 年）和 1050 亿（2027 年）的营收预测均未得到证实。86%这一比例尤其取决于 OpenAI 能否真的实现 1050 亿美元的营收目标；此外有消息称，该公司账上约持有 1300 亿美元现金。

aibase · AIbase · 12月24日 12:01

**背景**: OpenAI 的算力账单既包括训练新一代前沿模型的成本，也包括为数亿用户提供推理服务的成本，而推理成本会随使用量上升，训练成本则不会。年化营收（即 run rate）是把最近一段时间营收简单外推到全年的估算值，因此即便业务本身增长不均衡，这一数字也可能显得几乎持平。所谓“融资市场降温”，指向的是科技公司用于为数据中心建设融资的表外特殊目的实体（SPV）结构——据报道截至 2025 年末已有逾 1200 亿美元此类支出被移出资产负债表——而在信贷环境收紧时，这类安排会变得更难落地。

<details><summary>参考链接</summary>
<ul>
<li>Financing the AI infrastructure boom: on- and off-balance sheet borrowing</li>
<li>Tech groups shift US$120 billion in debt off balance sheets | Financial Post</li>
<li><a href="https://corporatefinanceinstitute.com/resources/accounting/revenue-run-rate/">Revenue Run Rate - Definition , Calculation, Examples</a></li>

</ul>
</details>

**标签**: `#openai`, `#ai-compute`, `#ai-economics`, `#ipo`, `#industry-news`

---

<a id="item-9"></a>
## [奥尔特曼称 AI 已在重要方面超越人类，呼吁设立联邦 AI 监管机构](https://www.aibase.com/news/33086) ⭐️ 6.0/10

12 月 23 日，OpenAI 首席执行官山姆·奥尔特曼在 X 上发布长贴，称当前 AI 模型已在一些重要方面超越人类，这种质变需要联邦政府介入。他呼吁设立专门的联邦 AI 监管机构，为全行业制定统一的安全标准，并就监管框架提出了具体建议。 全球最受关注的人工智能实验室掌门人公开支持对前沿 AI 实施联邦层面监管，这可能影响华盛顿的政策辩论，并为设立新 AI 监管机构的立法努力提供推动力。他关于现有模型已在关键领域超越人类的说法，也是一次明显的表态升级，可能影响其他实验室、立法者和公众对风险的认知框架。 根据对该提案的报道，奥尔特曼的原则设想为最强大的 AI 系统设定共同的能力上限，并要求开发者在突破这些门槛前提交安全论证；他还表示无论是否受到监管，OpenAI 都会把安全放在首位。不过本条消息只是对一则社交媒体帖子的简短二次报道，缺乏技术细节和配套分析。

aibase · AIbase · 12月24日 11:01

**背景**: 超级智能通常指在几乎所有相关领域中大幅超越人类认知表现的任何智能体，这一定义由哲学家尼克·博斯特罗姆在 2014 年同名著作中普及。对此类系统风险的担忧，已在美国引发关于现有机构能否有效监管前沿 AI、是否需要设立全新联邦机构的争论。OpenAI 高管一直在华盛顿游说这一主张——该提案大约在 12 月 15 日就已提出——希望建立一个既能保护公众免受 AI 伤害、又能确保人们从技术中受益的机构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/">Sam Altman proposes a new federal agency, says AI safety ...</a></li>
<li><a href="https://www.unite.ai/sam-altman-proposes-federal-ai-agency-with-capability-limits/">Sam Altman Proposes Federal AI Agency With Capability Limits</a></li>
<li><a href="https://en.wikipedia.org/wiki/Superintelligence">Superintelligence - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI policy`, `#OpenAI`, `#Sam Altman`, `#superintelligence`

---

<a id="item-10"></a>
## [MetaReal 禁止员工未经批准进行非 AI 工作](https://www.aibase.com/news/33085) ⭐️ 6.0/10

12 月 22 日，日本 AI 翻译软件厂商 MetaReal 宣布对母公司及子公司 Rosetta 全体员工实施“工作禁令”，原则上禁止不使用 AI 开展工作。员工今后只负责“设定问题”“判断”和“人际沟通”，其余工作交由 AI 完成；若确实需要人工操作，必须提前申请并说明理由，未经批准的人工操作将在绩效评价中被扣分。 这是目前企业界最激进的 AI 强制推行措施之一，它颠倒了常见的“人在环中”模式，把人工劳动变成了需要说明理由的例外。由于该政策出自一家小型翻译厂商，更多是一个信号而非全行业转向，但它为正在权衡 AI 优先工作流推进力度的企业提供了一个具体样本。 该政策同时适用于 MetaReal 及其子公司 Rosetta，执行方式是挂钩绩效评价而非一刀切禁止，并为确实必要的人工工作保留了申请通道。MetaReal 是一家规模相对较小的日本翻译软件公司，因此该公告技术细节有限，也没有独立信息验证其执行严格程度。

aibase · AIbase · 12月24日 11:01

**背景**: MetaReal 是一家日本 AI 自动翻译软件厂商，其 Rosetta 品牌面向企业和工业翻译需求。在企业 AI 讨论中，“人在环中”通常指由人类审核或批准 AI 输出；MetaReal 的规则将其反转，要求员工在手工完成工作前先申请批准。这类 AI 优先的强制规定正被视为检验企业会在多大程度上围绕 AI 代理重构岗位的试验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.toolify.ai/tool/rozetta-jp">AI Automatic Translation Rosetta : AI automatic translation company ...</a></li>
<li><a href="https://www.standin.co/blog/human-in-the-loop-ai-workplace">Human -in-the-Loop AI at Work | StandIn</a></li>

</ul>
</details>

**标签**: `#AI adoption`, `#enterprise AI`, `#workplace policy`, `#AI translation`, `#Japan`

---