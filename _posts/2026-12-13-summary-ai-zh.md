---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13 23:02:37 +0000
lang: zh
report: ai
---

> 从 140 条内容中筛选出 6 条重要资讯。

---

1. [Datasette 推出全新 AT Protocol 认证插件，支持“使用 Bluesky 登录”](#item-1) ⭐️ 7.0/10
2. [GPT-6.3 Astra 在 2D 动画与 3D 建模上表现亮眼](#item-2) ⭐️ 6.0/10
3. [一级方程式 2028 年起允许 CFD 使用 GPU 与机器学习](#item-3) ⭐️ 6.0/10
4. [已删除的 GitHub 报告称百度用隐秘的 6144 卡英伟达 B300 集群训练模型](#item-4) ⭐️ 6.0/10
5. [高盛或将少招 10%初级银行家，AI 智能体接手入门级工作](#item-5) ⭐️ 6.0/10
6. [英国 CMA 对 Meta 在 WhatsApp 上限制 AI 功能展开反垄断调查](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Datasette 推出全新 AT Protocol 认证插件，支持“使用 Bluesky 登录”](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison 发布了 datasette-auth-atproto 0.1，这个新插件允许任意 Datasette 实例接受 Bluesky 账号或其他兼容 AT Protocol 的身份登录。他在 Datasette Advent 系列视频的第 12 天介绍了该插件，并顺带讲解了 Datasette 的认证与权限机制。 与 GitHub 或 Google 的 OAuth 集成不同，这个插件无需在第三方服务商处注册应用，安装后即可直接使用，消除了保护 Datasette 实例时常见的配置门槛。由于 AT Protocol 身份可移植且以域名为基础，该插件也展示了一条面向数据发布工具的轻量级、去中心化自助登录路径。 登录流程以一个类似 URL 的句柄作为起点——Willison 自己的 AT Protocol 句柄就是 simonwillison.net——体验与 OpenAI 的登录方式相似，该句柄会通过 AT Protocol 的身份层进行解析。插件目前为 0.1 版本，因此其接口和行为仍属早期阶段；视频在演示之外还结合了 Datasette 官方认证与权限文档进行讲解。

rss · Simon Willison · 12月12日 23:54

**背景**: Datasette 是 Simon Willison 开发的开源数据探索与发布工具，通常通过网页界面和只读 SQL 查询来公开 SQLite 数据库。它默认完全不要求认证，任何人都能浏览数据；访问控制需要通过插件添加，datasette-auth-github 以及如今的 datasette-auth-atproto 正是这样工作的。AT Protocol 是 Bluesky 背后的开放联邦协议，提供去中心化身份与数据托管能力，其 OAuth 相关规范仍在开发和标准化过程中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://atproto.com/">AT Protocol</a></li>

</ul>
</details>

**标签**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#oauth`

---

<a id="item-2"></a>
## [GPT-6.3 Astra 在 2D 动画与 3D 建模上表现亮眼](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 6.0/10

在正式开放约 48 小时后，Simon Willison 发布了上手实验，显示 OpenAI 的 GPT-6.3 Astra 能通过结合图像生成与代码，根据单个提示词生成 2D 动画视频。他和其他测试者还指出，该模型在更广泛的 2D 与 3D 动画及建模能力上也表现突出。 这些结果表明，前沿模型正成为动画和 3D 工作的通用生产工具，而不再局限于文本或静态图像，尤其是在 OpenAI 已停用专用视频模型 Sora 之后。这可能重塑创作者、动画师和 3D 艺术家的工作流程，并加剧与专业生成式视频平台的竞争。 Astra 似乎使用 image\_gen 工具（底层很可能是 ChatGPT Images 2.6）生成参考图像，然后编写代码进行动画和合成，而不是依赖原生视频模型。Willison 还指出，ChatGPT 的记忆功能在未经请求的情况下悄悄将个人上下文（包括他那个“骑自行车的鹈鹕”基准测试）注入会话，并强调这些只是趣味性的第一印象，而非严格评估。

rss · Simon Willison · 12月13日 22:16

**背景**: GPT-6.3 Astra 是 OpenAI 新发布的推理模型，定位用于复杂编程、视觉设计和研究；OpenAI 今年早些时候停用了专用的 Sora 视频生成器。“AI slop”指低质量、批量生产的 AI 生成内容，通常显得过度精致、千篇一律或荒诞。Simon Willison 是一位知名开发者和评论者，以对新 AI 模型进行上手测试以及推广“骑自行车的鹈鹕”图像生成基准而闻名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop - Wikipedia</a></li>
<li>Introducing GPT‑6.3 Astra | OpenAI</li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#generative-video`, `#3D-modeling`, `#model-capabilities`

---

<a id="item-3"></a>
## [一级方程式 2028 年起允许 CFD 使用 GPU 与机器学习](https://news.google.com/rss/articles/CBMisAJBVV95cUxPc1NVSTBXdTRMMVRyTjNPQllNSWpuLU5nSUhzaWdTYUpCcEVFa0RkUUhNaG5ZREVBRlh5dXppZUFNXzhwSkJlbExXY3lKTWlld0EyX0dfZ0FYZmptc3VVN0cteW1LcXFpb1JwbjZwQmJLUlEwWmxvUUJBd3YxTTV4bGV2QnNvcE9NRVVSdHpnSTFyejFpN25GbFBhQWhITEZvUF9BSGFaeHlnZkU1cHB6Qm50SG5rMGxfWjFlRzhPMk04Rk90WGc0NG9yYk9BdmxRb2dYRXd3aE9NdkhsRXlORnowbGhlM0Q2dnRNRkd4TExJdHpQdWVyRF9sTy0yem9ZNGZ3TTdSdWRNVnFqaUxwcDB1NmptTlRvVGpaX2xtdnFiRUZPWlV0dVlCV0VhOFcx?oc=5) ⭐️ 6.0/10

一级方程式（F1）2028 年技术规则将终结空气动力学计算流体力学（CFD）只能用 CPU 的时代，允许车队在仿真中使用 GPU 和机器学习。新规同时对 CFD 工作负载设定 125 千瓦的 TDP 功耗上限，使 CPU 与 GPU 的优化与负载分配成为车队之间新的工程竞争领域。 CFD 是 F1 少数受到规则严格限制的研发手段之一，因此改变计算硬件的规则会直接重塑车队空气动力学研发预算的分配方式，以及设计迭代的速度。这也说明 GPU 加速与机器学习辅助的仿真已经足够主流，以至于监管机构需要围绕它制定规则，其经验同样适用于汽车工业和 HPC 领域。 该上限以 125 千瓦的热设计功耗（TDP）预算来表达，而不是传统的 CPU 核时（core-hour）或每秒浮点运算次数配额，这意味着车队现在需要关注每次仿真的能效，而不仅仅是纯粹的算力总量。由于在许多 CFD 计算核心上，GPU 每瓦吞吐量远高于 CPU，因此工作重心变为在固定功耗范围内平衡求解器的可移植性、内存带宽以及机器学习代理模型。

google\_news · Tom&\#x27;s Hardware · 12月13日 19:22

**背景**: 计算流体力学通过模拟气流如何流经赛车车身，得出决定圈速的空气动力学下压力与阻力数据。过去 F1 监管机构通过统计 CPU 核时或浮点运算能力来限制 CFD，防止资金雄厚的车队无限制地购买算力，因此车队普遍搭建大型 CPU 集群。热设计功耗（TDP）指处理器在持续负载下预期散发的最大热量，在这里被用作衡量车队可用于仿真的总算力的代理指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.formula1-dictionary.net/f1-cfd-computational-fluid-dynamics/">CFD in Formula 1: Computational Fluid Dynamics</a></li>
<li><a href="https://scispace.com/papers/heterogeneous-computing-of-cfd-applications-on-cpu-gpu-23d9oss635">Heterogeneous Computing of CFD Applications on CPU - GPU ...</a></li>

</ul>
</details>

**标签**: `#Formula 1`, `#CFD`, `#GPU computing`, `#HPC`, `#machine learning`

---

<a id="item-4"></a>
## [已删除的 GitHub 报告称百度用隐秘的 6144 卡英伟达 B300 集群训练模型](https://news.google.com/rss/articles/CBMiygJBVV95cUxQS2xZMTZucVlpS0ZTTmEyYUFiUk5ka3dNbTNVX2VIQWVqY2lUZ2NVVnZ0WVdsbmZ1X3l4dWJxcEhzZjRSNjZiaWh4WDNUNkVWQWVtUU1oMU9jamVobENkTDgwa01xeWFnekNiVzVwTXJlSmg2b09oeGV0YzdWNzJycjUwZkNvbmh3VlJBa0M2U1Uyb1dlcUZOM2tncmZud3hxR0FSYS1BZFFWUzZPTVZGeEE5bERLRDNPaXdMY1BBNTRmaFljLTVaSmNGNGtBLWtMb2lSeWNOYTZqRDU4bXl1UzVkWHBOaklyV1BVbDR2MkRteW83X0MxUFdNYnBFUGpvRnJJMkNwZUV5R1lWTmxfdmg4RDZ5MHVSUm9VTnowTThqTlg5SE02NlBaMFZXUEYxYjRmRmFYS2t1VWFoNmFxLVFoTV9uRjYwVkE?oc=5) ⭐️ 6.0/10

Tom&\#x27;s Hardware 报道称，已删除的 GitHub 问题报告中出现了百度一个由 6144 块英伟达 B300 GPU 组成的 AI 集群，代号为“B30Z”，其规模约为 DeepSeek 训练 V3 模型所用 GPU 数量的三倍。据报道这些帖子在被发现后不久即被删除，该媒体据此认为相关硬件被有意隐藏。 如果属实，这意味着单一家中国公司已经组装出远超美国出口管制预期允许范围的 Blackwell Ultra 级别算力，从而削弱该政策的实际效果。这也表明中国实验室可能仍能在芯片限制下维持前沿规模的训练，进而加剧外界对英伟达供应链合规性的审视。 证据是间接的：它依据的是提到“B30Z”命名的缺陷报告和错误日志，而非采购记录或官方确认，百度和英伟达均未置评。B300（Blackwell Ultra）每块 GPU 提供 288 GB HBM3e 显存，FP4 吞吐量约为 B200 的两倍，因此 6144 块 GPU 的部署意味着巨大的资本与电力投入。

google\_news · Tom&\#x27;s Hardware · 12月13日 12:05

**背景**: 美国出口管制禁止中国企业购买英伟达最先进的数据中心加速卡，包括 Hopper 架构的 H100/H200 以及 Blackwell 架构的 B200/B300，迫使买家转向降规格或较旧的芯片。B300 是英伟达 Blackwell Ultra 数据中心 GPU，是 DGX B300 和 HGX B300 集群等系统的算力核心。DeepSeek 的 V3 是一个 671B 参数的混合专家模型，外界普遍报道其训练所用的是规模相对有限的英伟达 H800 集群，因此常被视为高效训练的标杆。在日志和固件中重命名或掩盖 GPU 标识，是隐藏受限制硬件的已知手法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/data-center/dgx-b300/">An AI Factory for AI Reasoning NVIDIA DGX B 300</a></li>
<li><a href="https://gpucenter.io/compare/b200-vs-b300/">B200 vs B 300 : Specs, Price &amp; Which to Rent | GPUCenter</a></li>
<li><a href="https://www.deepseek.com/en/news/deepseek-v3/">Introducing DeepSeek-V3</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI hardware`, `#export controls`, `#Baidu`, `#LLM training`

---

<a id="item-5"></a>
## [高盛或将少招 10%初级银行家，AI 智能体接手入门级工作](https://news.google.com/rss/articles/CBMi1AFBVV95cUxNX0ZfR2h6YXliQkFsUXpTcE9ncURIUFZwdmdWZUFaeXdzQ2pzTHZWU3RlRENrUVFDd0FQU3p1SGRTQnFLTXQxSmc5dWdfMW81YTFleF90a1h4Z1BmTTNtNVBZMy1TTUUxRjlDVktsMDZXVXJQdE9uWmQ1cF85NGJqX2FzTldkbXNPUW5JdGNIeUdyZklFVlpjOU4xT3llbFNGOU92QnE1NnppVzhOVGdiMjhUWWJERnE5OFFxZDRvZmdldGZOaGx2VHA4MldyUUNGYVlzag?oc=5) ⭐️ 6.0/10

据报道，高盛计划将初级银行家的招聘规模削减约 10%，公司总裁将 AI 智能体称为“我们的机器人”，认为它们将承接目前由入门级员工完成的工作。这一表态把智能体式 AI 定位为初级分析师岗位的直接替代者，而不仅仅是提升效率的辅助工具。 初级银行分析师项目一直是通往高薪金融职业的最大通道之一，因此削减这类岗位意味着生成式与智能体式 AI 正从试验阶段进入大型机构的人员编制决策。如果其他银行效仿，可能会重塑整整一代白领专业人士进入该行业的路径。 报道内容较为简略，10%这一数字被描述为“据报道的计划”，而非已确认的目标，目前尚不清楚涉及的时间范围，也不确定它反映的是自然流失、缩减毕业生招聘，还是两者兼有。高盛的表述暗示，AI 智能体将处理数据收集、文件准备和建模支持等多步骤、可重复的任务，而这些正是第一年分析师的核心工作。

google\_news · 24/7 Wall St. · 12月13日 15:48

**背景**: AI 智能体是基于大语言模型构建的软件系统，能够在有限人工监督下，跨企业工具规划并执行多步骤任务，能力远超只能单轮对话的聊天机器人。传统上，初级投资银行分析师要花费大量时间制作推介材料、提取数据和排版，这类重复且耗时的任务格外适合自动化。高盛是按营收计最大的投资银行之一，其毕业生分析师项目也是业内知名的入行通道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fortune.com/2026/05/21/kenneth-arrow-learning-by-doing-entry-level-work-automation/">AI is eliminating entry - level jobs — and a 1962 Nobel... | Fortune</a></li>
<li><a href="https://en.wikipedia.org/wiki/Goldman_Sachs">Goldman Sachs - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#labor market impact`, `#finance industry`, `#automation`, `#enterprise AI`

---

<a id="item-6"></a>
## [英国 CMA 对 Meta 在 WhatsApp 上限制 AI 功能展开反垄断调查](https://news.google.com/rss/articles/CBMimAFBVV95cUxPcHFJOTgzWWZCV1c1b3NCOWI0aHdqQlJWOEd1WTdEOXNpdVozdm9KZURjZTdkdk9jSzg0bnRmYTNwYS1RekdNbmlfY1FEZFRZSDRiaFVjeXJvMGRVdVNfQ2tlTFRhbzhjWTR0eWd6X1BvbVhONTMxRGVqWmFNTGZoVDZXSGFZWUQ4T1U2X09HZmQwMjJ6ZWVKTg?oc=5) ⭐️ 6.0/10

英国竞争与市场管理局（CMA）依据《1998 年竞争法》正式立案调查，审查 Meta 是否通过封堵竞争对手的 AI 服务商使用 WhatsApp 而滥用市场支配地位。调查聚焦于 Meta 在 2025 年 10 月修改的政策——当生成式 AI 聊天机器人或大语言模型助手作为主要服务提供时，禁止第三方“AI 提供商”使用 WhatsApp Business API。 此次调查使英国加入欧盟委员会和意大利 AGCM 等监管机构的行列，这些机构正把即时通讯应用视为 AI 助手市场不可或缺的基础设施。若反垄断执法取得成果，Meta 将不得不向 OpenAI 等竞争对手的聊天机器人开放 WhatsApp 商业通道，这将重塑 AI 助手触达数十亿用户的方式，并为“平台对 AI 的守门行为”树立先例。 CMA 的案件核心是 2025 年 10 月中旬更新的 WhatsApp Business Solution 条款，其中以宽泛措辞禁止 AI 提供商使用 Business API。调查目前仍处于正式的事实调查阶段，尚未作出任何违规裁定；另外，欧盟委员会已于 2025 年 12 月启动自己的调查，并已下达临时措施，要求 Meta 恢复竞争对手 AI 聊天机器人的免费接入。

google\_news · PYMNTS.com · 12月13日 14:35

**背景**: WhatsApp Business API 允许企业以程序化方式向 WhatsApp 用户发送消息，AI 聊天机器人厂商此前借助它在平台上部署助手。2025 年 10 月，Meta 收紧相关条款以排除第三方 AI 提供商，实际上把基于 WhatsApp 的 AI 助理能力留给自家 Meta AI，监管机构认为此举可能排挤快速增长的 AI 助手市场的竞争。英国竞争与市场管理局负责执行禁止滥用市场支配地位的《1998 年竞争法》，此前也曾对数字与云服务市场开展过类似调查。

<details><summary>参考链接</summary>
<ul>
<li>UK CMA launches antitrust probe into Meta blocking rival AI agents on WhatsApp | MLQ.ai</li>
<li><a href="https://alineaaiinsights.com/meta-whatsapp-antitrust-rules-what-this-means-for-ai-chatbots/">Meta WhatsApp Antitrust Rules: What This Means for AI Chatbots</a></li>

</ul>
</details>

**标签**: `#Meta`, `#WhatsApp`, `#antitrust`, `#AI regulation`, `#UK CMA`

---