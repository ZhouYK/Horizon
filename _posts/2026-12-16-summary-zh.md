---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16 23:03:42 +0000
lang: zh
report: default
---

> 从 192 条内容中筛选出 8 条重要资讯。

---

1. [美国四州起诉 OpenAI、Anthropic、Meta 及多家中国 AI 公司](#item-1) ⭐️ 8.0/10
2. [Oracle 修复潜伏 24 年的预认证 RCE 漏洞 Oracle24Shell](#item-2) ⭐️ 8.0/10
3. [Anthropic 内部同时运行约 4.3 万个智能体，约为员工数的 8 倍](#item-3) ⭐️ 7.0/10
4. [谷歌发布决策模型 Gemini Decision 2 与音乐模型 Lyria 4](#item-4) ⭐️ 7.0/10
5. [Google 向免费 Gemini Mac 用户开放后台 Computer Use](#item-5) ⭐️ 6.0/10
6. [梁汝波：豆包工作日活破 1200 万，豆包工作与飞书企业客户 ARR 超 65 亿元](#item-6) ⭐️ 6.0/10
7. [小米射频团队再登 IEDM 2026，低压氮化镓功放瞄准 6G U6G 频段](#item-7) ⭐️ 6.0/10
8. [苹果与美光签署 85 亿美元协议，在美国生产调制解调器内存](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [美国四州起诉 OpenAI、Anthropic、Meta 及多家中国 AI 公司](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院提起诉讼，被告包括 Anthropic、OpenAI、Meta、SpaceX、谷歌母公司 Alphabet，以及中国的阿里巴巴、DeepSeek、月之暗面和智谱。四州请求法院强制实施独立安全监管、认定企业须为模型造成的损害承担责任、保护举报人，并申请初步禁令，要求美国公司在证明其系统足够安全之前不得训练或发布前沿模型。 这是一起罕见的多州联合法律行动，它把前沿 AI 开发视为公共安全风险，而非单纯的联邦监管或企业自愿合规问题，并在同一案件中同时把美国和中国实验室列为被告。即使法院只部分批准所请求的禁令，也可能为“由法院监督 AI 开发”树立先例，从而重塑整个行业的模型发布时间表。 值得注意的细节是，所申请的初步禁令主要针对美国被告，中国公司虽被列为被告，但并未对其提出相应的训练或发布禁令；此外，SpaceX 被列入被告名单也颇为特殊，因为它并不以模型开发者著称。在缺乏全面联邦 AI 立法的情况下，各州正以州级执法作为替代路径，并强调 AI 公司不应充当自己的安全检查员，竞争压力也不能成为危害公共安全的理由。

telegram · zaihuapd · 12月16日 15:33

**背景**: 前沿模型（frontier model）指某一时期能力最强的通用 AI 系统，例如 OpenAI、Anthropic、谷歌等实验室的顶尖大语言模型，以及 DeepSeek、月之暗面（Kimi 的开发方）、智谱等中国厂商的模型；这类模型通常需要海量数据和算力才能训练出来。与面向特定任务的窄模型不同，它们能完成多种复杂任务，这正是监管者担忧其能力不可预测并可能造成灾难性伤害的原因。美国各州总检察长是本州消费者保护和公共利益的主要执法者，即便联邦机构未采取行动，他们也可以直接起诉私营企业；所谓独立监管，指的是由开发者之外的第三方来开展安全评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek - Wikipedia</a></li>
<li><a href="https://www.frontiermodelforum.org/">Frontier Model Forum</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-a-frontier-model">What is a Frontier Model? - Stanford HAI</a></li>

</ul>
</details>

**标签**: `#AI Regulation`, `#AI Safety`, `#Litigation`, `#Policy`, `#Frontier Models`

---

<a id="item-2"></a>
## [Oracle 修复潜伏 24 年的预认证 RCE 漏洞 Oracle24Shell](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 CVE-2026-127507（代号 Oracle24Shell），这是一个潜伏约 24 年、位于 Oracle XML DB 组件中的预认证远程代码执行漏洞，CVSS 评分高达 9.8。未认证攻击者在解析 HTTP Authorization 认证头时可触发整数下溢并导致越界写，且既可通过 XML DB 的 Web 接口触发，也可通过默认监听 1521 端口的数据库监听器触发。 由于该漏洞无需任何有效凭据即可触发，且可通过默认数据库监听器而非仅仅 Web 端口访问，几乎任何暴露在互联网上或网络隔离不严的 Oracle 数据库部署都面临风险，而且利用行为不会留下常规的登录失败审计记录。目前技术分析与第三方利用代码已经流出，运行 19c、21c 或 23ai 的企业留给自己的修补窗口很短，应立即升级。 受影响的版本包括 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Oracle Database Free 版）；19c 与 23ai 需分别升级到 19.33 和 23.26.4，21c 则需安装 12 月补丁。在 23.26.3 上，触发点是 aws Authorization 解析器（qmhParseAuth）中的 16 位长度下溢，可产生单字节 NUL 越界写；目前尚未出现确认的在野利用。9.2、10.2 等已停止支持的老版本存在同源底层缺陷却无法获得常规补丁，缓解措施包括将 1521 端口限制为可信客户端访问，以及阻断 XML DB 的 HTTP 访问路径，因为 Web 应用防火墙可能根本看不到直接发往数据库监听器的流量。

telegram · zaihuapd · 12月16日 16:25

**背景**: Oracle XML DB（XDB）是 Oracle 数据库的内置组件，允许数据库通过 HTTP 和 FTP 提供并存储 XML 数据，因此有缺陷的代码正好位于解析传入 HTTP 认证头的处理路径上。整数下溢是指长度值递减到零以下并回绕成一个极大的无符号数，此处由此产生的不匹配会在内存中造成越界写，进而有可能被转化为代码执行。预认证 RCE 被视为危害最高的一类数据库漏洞，因为攻击者完全不需要用户名和密码，口令策略、登录审计等防护手段都会被绕过。该漏洞由 Xint 研究团队发现，他们将其命名为 Oracle24Shell，意指其隐藏了 24 年、并且一天 24 小时都可被利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24Shell: A 24-Year-Old Pre - Authentication RCE in Oracle ...</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/CVE-2026-127507: CVE-2026-127507 Oracle 24Shell...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#oracle-database`, `#CVE`, `#remote-code-execution`

---

<a id="item-3"></a>
## [Anthropic 内部同时运行约 4.3 万个智能体，约为员工数的 8 倍](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic 于 12 月 15 日发布报告称，截至 2026 年 10 月，其最常用的内部智能体平台上约有 4.3 万个 Claude 智能体同时运行，而公司员工约 5300 人，其中约四分之三的智能体以至少 10 个为一组协同工作。报告还称，内部智能体成功处理的复杂开放性工作比例从 3 月的 5% 跃升至 10 月的 41%，在一项模拟 AI 研发的测试中，20 个智能体组成的团队用约一半时间就达到了 5 个智能体团队对模型训练步骤的加速效果。 这是前沿实验室少见的、量化的真实智能体系统使用数据，很可能在关于 AI 驱动软件工程与 AI 研发自动化的讨论中被广泛引用。智能体数量与员工数 8:1 的比例，以及开放性任务成功率的跃升，说明多智能体编排在至少一家头部 AI 公司内部已经从演示阶段走向生产级工作负载。 这些数字来自 Anthropic 对自身内部平台的报告，而非第三方审计，且流传版本未说明统计方法、算力开销，以及 5%→41% 的成功率是如何度量的。所引用的 AI 研发测试是对模型训练流程的模拟，因此这些倍数与加速比反映的是 Anthropic 内部工具链的现状，而非普遍的能力结论。

telegram · zaihuapd · 12月16日 03:55

**背景**: 多智能体系统是一种架构：由一个主控或编排智能体拆解目标，并把子任务分派给并行运行的专用子智能体，Anthropic 此前已在其多智能体研究系统中记录过这一模式。这类设计让一个任务可以分散到大量并发的 LLM 调用上，用更高的 token 与算力开销换取更短的端到端耗时和对开放性问题的更好覆盖。AI 研发自动化则指把这些智能体用于研究与工程闭环本身——实验设计、编码、训练运行与评估——这已成为前沿实验室用来衡量模型能力的一类场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/multi-agent-research-system">How we built our multi-agent research system \ Anthropic</a></li>
<li><a href="https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them">Multi-agent systems: When to use them | Claude by Anthropic</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#multi-agent systems`, `#Anthropic`, `#AI R&amp;D automation`, `#enterprise AI adoption`

---

<a id="item-4"></a>
## [谷歌发布决策模型 Gemini Decision 2 与音乐模型 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

谷歌发布 Gemini Decision 2，这是一款原生多模态、长上下文的决策模型，可对文本、图片、音频、视频和 PDF 打分，其在 Artificial Analysis 决策指数上的得分由 66 分提升至 79 分，API 端到端延迟降至 120–170 毫秒。同日，Google DeepMind 推出音乐生成模型 Lyria 4，该模型会先沿时间轴规划速度、配器与歌词，再生成 45 秒至 5 分钟、采样率 48 kHz 的歌曲。 这两款模型面向的都是专业化的生产级工作负载，而非通用聊天：Decision 2 瞄准的是需要毫秒级响应和可预测 Token 成本的高吞吐分类、抽取与评估流水线，Lyria 4 则把 AI 音乐从“一次性生成”推向可迭代编辑的创作流程。决策 API 在谷歌内部和外部已经承载了极其庞大的调用量，而 Decision 2 上线 Google AI Studio 也降低了开发者试用这类流水线的门槛。 Gemini Decision 2 维持每百万输入 Token 0.10 美元的价格，且输出免费；单次请求可针对同一份共享材料评估数百个问题，而这份输入只计费一次。Lyria 4 支持对话式编辑——改写一段歌词、替换单件乐器，或在保留原唱的前提下重编伴奏——还能把 15 秒的哼唱扩展成一首完整的歌；该新闻条目的摘要来源为 Telegram 频道，没有可评估的社区评论。

telegram · zaihuapd · 12月16日 05:08

**背景**: 决策模型与聊天模型不同：它不逐 Token 地写出答案，而是针对一个问题返回分数或概率，这也是谷歌能够免收输出费用并把延迟控制在数百毫秒量级的原因。Artificial Analysis 决策指数由独立评测机构 Artificial Analysis 维护，是一项综合基准，从文档决策与抽取、工具调用、知识检索、幻觉抑制和不变性等方面评估模型。Lyria 是 Google DeepMind 的音乐生成模型家族，早期版本已引入 SynthID 水印以追踪 AI 生成音频，并设有防止模仿特定艺人的版权保护机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>
<li><a href="https://artificialanalysis.ai/zh/evaluations/artificial-analysis-decision-index">Artificial Analysis Decision Index v2.1</a></li>
<li><a href="https://arstechnica.com/google/2026/12/google-announces-lyria-4-music-ai-with-more-creative-control/">Google announces Lyria 4 music AI with more &quot;creative... - Ars Technica</a></li>

</ul>
</details>

**标签**: `#Google`, `#AI Models`, `#Multimodal`, `#Music Generation`, `#API Pricing`

---

<a id="item-5"></a>
## [Google 向免费 Gemini Mac 用户开放后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 6.0/10

Google 为 Mac 和 Windows 版 Gemini 桌面应用推出四项免费更新，其中最受关注的是将智能体式的 Computer Use 能力向 Mac 免费账户开放，可在后台代替用户填写网页表单、比较运费报价或编辑照片，同时用户仍可正常使用屏幕和鼠标。同批更新还让 Gemini 接入 Apple Mail、Notes、Calendar（以及 Messages 和 Reminders），并可将笔记、CSV 文件或文件夹转换为文档、演示文稿和网页应用；Windows 端则新增 Alt+G 迷你聊天和共享窗口功能。 将智能体式桌面自动化下放到免费套餐，说明 Computer Use 这类能力的商品化正在加速，从付费或仅面向开发者的工具变成消费级软件的默认功能。这既抬高了其他桌面助手的竞争门槛，也可能改变普通用户处理填表、数据录入等多步骤杂务的方式。 英文版 Computer Use 仅限美国、印度、日本和韩国，文件夹访问在部分区域也受到限制，因此实际可用范围仍不均衡。Mac 版本在后台窗口中运行而不夺取光标控制权，这是为了让智能体执行任务时用户依然能正常操作电脑而做的设计取舍。

telegram · zaihuapd · 12月16日 05:43

**背景**: Computer Use 是一种智能体能力：AI 模型先查看屏幕内容，再自行操控鼠标和键盘，跨原生应用、本地文件和网页完成多步骤任务。Anthropic 通过 Claude 的 computer use 工具和 API 让这一概念广为人知，Google 随后把同样的思路带到了 macOS 版 Gemini 桌面应用中。与 Apple 应用的集成则通过连接器实现，使 Gemini 能在 Mail、Calendar、Notes 和 Reminders 之间检索信息，并把找到的内容整理成草稿、计划和提醒。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aitodaybrief.com/en/news/tools-and-releases/google-brings-background-computer-use-automation-to-gemini-mac-app">Google Brings Background Computer Use Automation to Gemini ...</a></li>
<li><a href="https://9to5google.com/2026/12/15/gemini-mac-messages-mail/">Gemini for Mac gets Messages, Mail, and other app integrations</a></li>
<li><a href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">Computer use tool - Claude Platform Docs</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#AI agents`, `#computer use`, `#desktop automation`, `#product announcement`

---

<a id="item-6"></a>
## [梁汝波：豆包工作日活破 1200 万，豆包工作与飞书企业客户 ARR 超 65 亿元](https://36kr.com/newsflashes/4114327120054018) ⭐️ 6.0/10

在 2026 火山引擎 FORCE 原动力大会上，字节跳动 CEO 梁汝波披露，豆包工作上线四个月后工作日 DAU（日活跃用户）已超过 1200 万。同时，豆包工作与飞书合计的企业客户 ARR（年度经常性收入）已超过 65 亿元人民币。 这组数据为中国 AI 助手从消费级用量转化为付费企业合同的速度提供了一个少见的公开参照，也让字节跳动在与阿里、腾讯以及一批 AI 办公创业公司的竞争中占据有利位置。合计超过 65 亿元的 ARR 意味着，AI 办公软件已成为字节跳动广告之外最具说服力的企业级收入来源之一。 1200 万指的是豆包工作在工作日的日活跃用户数，且距该产品上线仅四个月；65 亿元 ARR 是豆包工作与飞书合并计算的结果，并未分别披露两者的具体贡献。官方也未说明付费席位数量、流失率，以及该 ARR 中有多少来自飞书原有协同办公套件、多少来自新的 AI 产品。

telegram · zaihuapd · 12月16日 10:47

**背景**: 豆包是字节跳动的旗舰 AI 助手，豆包工作则是其 AI 办公产品；字节跳动此前已将 TRAE、扣子（Coze）团队并入豆包体系，让 TRAE Work 和扣子承接豆包在工作场景中的能力。飞书是字节跳动的企业协同办公平台（海外版为 Lark），本身已积累了大量付费企业客户。ARR 即年度经常性收入，是 SaaS 行业通用的衡量指标，把当前有效订阅合同的经常性收入折算为一年，反映的是一种收入运行速率而非已实际入账的现金。此次数据发布于字节跳动旗下云计算业务火山引擎主办的 FORCE 原动力大会。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1114959507_121721205">火山引擎2026 FORCE 原动力大会12月16至18日在上海启幕</a></li>
<li><a href="https://m.mp.oeeee.com/a/BAAFRD0000202608241650612.html">整合TRAE与扣子， 豆 包 成 字 节 跳 动 AI 办 公 业务主干 | 南都N视频</a></li>
<li><a href="https://stripe.com/zh-us/resources/more/what-is-annual-recurring-revenue-a-guide-for-saas-businesses">什么是年度经常性收入 (ARR)？| Stripe</a></li>

</ul>
</details>

**标签**: `#AI`, `#ByteDance`, `#Doubao`, `#enterprise software`, `#China tech industry`

---

<a id="item-7"></a>
## [小米射频团队再登 IEDM 2026，低压氮化镓功放瞄准 6G U6G 频段](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 6.0/10

小米手机部射频团队联合苏州能讯高能半导体、香港科技大学共同完成的论文入选第 72 届国际电子器件大会（IEDM 2026），这是该团队继去年首次亮相后连续第二年获得这一器件领域顶会认可。论文率先报道了一款覆盖 U6G 候选频段（6.425–7.125 GHz）的高效率宽带低压氮化镓（GaN）射频功放芯片，在 10V 供电与连续波测试下实现 57% 功率附加效率与 39 dBm 饱和输出功率。 氮化镓器件功率密度和效率很高，但传统上工作电压偏高，难以直接适配手机内部的供电条件，因此一款能在 U6G 频段以 10V 供电工作的 GaN 功放，对未来的 6G 手机射频前端具有重要意义。6.425–7.125 GHz 被全球多数运营商和设备商视为未来 6G 频谱的重点候选区间，这类器件级成果说明上游射频器件研发正围绕该频段提前布局。 论文公布的关键指标——57% 功率附加效率与 39 dBm 饱和输出功率——均在 10V 供电、连续波测试条件下测得，覆盖 6.425–7.125 GHz 的 U6G 频段，宽带、低压、高效率三者的兼顾是其主要技术亮点。这仍属于器件级、实验室测试性质的研究成果而非量产产品，能否集成进实际手机射频前端模组以及真实场景下的散热与线性度表现仍有待验证。

telegram · zaihuapd · 12月16日 13:37

**背景**: IEDM（国际电子器件大会）是半导体器件领域最具影响力的顶级会议之一，这类器件级论文聚焦的是单个晶体管或电路本身，而不是成熟的消费级产品。PAE（功率附加效率）是衡量射频功放的核心指标，反映放大器消耗的直流电能中有多少被转化为额外输出的射频功率，PAE 越高意味着发热与电量浪费越少。氮化镓作为宽禁带半导体具有高击穿场强和高功率密度，适合高频大功率射频应用，但它通常工作在高电压下，与手机的电池和电源管理架构并不匹配，因此“低压氮化镓”一直是面向手机的重要研究方向。39 dBm 约合 8 瓦射频输出功率，对手机频段的前端器件而言已是相当可观的功率水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.elecfans.com/article/1305221.html">所有网络供应商表示 6 . 425 – 7 . 125 GHz 频 段 是 重中之重-电子发烧友网</a></li>
<li><a href="https://en.wikipedia.org/wiki/Power-added_efficiency">Power-added efficiency - Wikipedia</a></li>
<li><a href="https://blog.csdn.net/xiaoxiaodedu/article/details/80221218">射 频 通信半导体硅基 氮 化 镓 ( GaN -on-Si)技术解析_ gan on si-CSDN博客</a></li>

</ul>
</details>

**标签**: `#6G`, `#GaN power amplifier`, `#RF front-end`, `#IEDM`, `#Xiaomi`

---

<a id="item-8"></a>
## [苹果与美光签署 85 亿美元协议，在美国生产调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 6.0/10

苹果与美光宣布达成一项 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果未来的自研 5G 调制解调器生产 LPDDR5X 内存，生产预计将延续至 2030 年之后。美光还将额外投入至少 10 亿美元扩建该工厂，使其在弗吉尼亚州的总投资超过 35 亿美元，并支持超过 3100 个就业岗位。 这将是美国首次本土生产 LPDDR5X，而将其与苹果自研调制解调器芯片配套，意味着这一长期依赖亚洲 DRAM 厂商的零部件正在建立本土供应链。对美光而言，这锁定了一个大规模长期锚定客户；对苹果而言，则让内存供应与其多年来摆脱高通调制解调器的战略保持一致。 这些内存将基于美光的 1-alpha（1α）工艺制造，即其第四代 10nm 级节点，这使其成为美国本土制造过的最先进的低功耗 DRAM。由于量产要到 2028 年才开始并延续到 2030 年之后，该协议面向的是未来几代调制解调器，而非当前的 C1/C1X 芯片。

telegram · zaihuapd · 12月16日 15:15

**背景**: LPDDR5X 是面向旗舰智能手机和轻薄笔记本的低功耗 DDR5 衍生标准，相比 LPDDR5 具有更高的传输速率和更好的能效，这对于受电池限制的蜂窝调制解调器尤为关键。苹果于 2025 年 2 月在 iPhone 16e 上首次推出自研 5G 调制解调器 C1，此后又推出了升级版 C1X，逐步降低对高通的依赖。美光的 1α 节点是其首个实现量产的 10nm 级 DRAM 世代，官方称其密度比 1z 提升约 40%，移动 DRAM 功耗改善约 15%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron and Apple Expand Partnership with American-made Memory</a></li>
<li><a href="https://www.micron.com/products/memory/1alpha-dram-technology">Micron 1α ( 1 - alpha ) DRAM technology | Micron Technology Inc.</a></li>
<li><a href="https://www.apple.com/newsroom/2025/02/apple-debuts-iphone-16e-a-powerful-new-member-of-the-iphone-16-family/">Apple debuts iPhone 16e: A powerful new member of the iPhone 16...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#apple`, `#micron`, `#supply-chain`, `#LPDDR5X`

---