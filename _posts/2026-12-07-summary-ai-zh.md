---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07 23:02:28 +0000
lang: zh
report: ai
---

> 从 85 条内容中筛选出 6 条重要资讯。

---

1. [DeepMind 开源 Formal Papers，用 Lean 4 形式化验证逾 2.4 万篇论文](#item-1) ⭐️ 9.0/10
2. [Cohere 发布 Apache 2.0 许可的 Transcribe 2 语音模型，并配套实时转写 Web 应用](#item-2) ⭐️ 7.0/10
3. [彭博行业研究将 AI 新云厂商 2027-2030 年资本开支预测大幅下调约 40%至 7548 亿美元](#item-3) ⭐️ 7.0/10
4. [Character.AI 破产拍卖用户数据遭 42 州总检察长反对](#item-4) ⭐️ 7.0/10
5. [Simon Willison 推荐一份 LLM 界面「坏味道」清单](#item-5) ⭐️ 6.0/10
6. [eBay 全球范围内封禁儿童对话式 AI 玩具](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [DeepMind 开源 Formal Papers，用 Lean 4 形式化验证逾 2.4 万篇论文](https://www.aibase.com/news/32736) ⭐️ 9.0/10

谷歌 DeepMind 在 GitHub 上开源了 Formal Papers 项目，这是一个用 Lean 4 对约 2.4 万篇数学与计算机科学论文（时间跨度 1500 至 2026 年）进行形式化的开放集合，分布在基于共享 PaperLib 库的 43 个仓库中。这些由 AI 生成、经 Lean 4 内核检查的形式化代码中，有 1109 篇论文被标注为定理表述与原论文存在偏差。 这是迄今为止规模最大的数学文献机器检查尝试之一，把形式化验证从手工精雕细琢的小众实践，变成了由 AI 驱动的批量化流水线。如果这些被标注的偏差经得起复核，可能会推动期刊和作者采用机器可检验的定理表述，并为研究者提供一种快速审查数十年已发表成果的手段。 被标注的论文被标为“关键结论可能被证伪”，但 DeepMind 预计多数情况下根源在于形式化过程出错或定理表述偏离原论文，而非数学本身有误。仓库按年份组织（包括单独的 formal-papers-2026 仓库），项目网站还提供原文与 Lean 表述的对照以及公理透明度信息，便于逐条核查。

aibase · AIbase · 12月7日 15:01

**背景**: Lean 4 是一门开源编程语言兼交互式定理证明器，其中的证明本质上是一段由内核做类型检查的程序，因此被验证的定理是经过机器检查的，而非由人类同行评审确认。把一篇论文形式化，就是用 Lean 重新表述其定义与定理并给出完整证明，这项工作过去往往需要专家为每条定理花费数周时间，而近来 DeepSeek-Prover-V2、Lean-Prover 等基于大模型的证明智能体显著加快了这一进程。DeepMind 的这一集合建立在 PaperLib 之上，这是一个共享的可复用定义、结构与定理库，使各篇形式化之间保持一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://google-deepmind.github.io/formal-papers/">Formal Papers — Lean 4 Formalizations of Research Mathematics</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI for Math`, `#Formal Verification`, `#Lean 4`, `#Google DeepMind`, `#Open Source`

---

<a id="item-2"></a>
## [Cohere 发布 Apache 2.0 许可的 Transcribe 2 语音模型，并配套实时转写 Web 应用](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere 发布了 Transcribe 2 系列语音转文字模型，包含完整版和一个更小的“Nano”版本，两者均采用 Apache 2.0 许可，完整版体积为 4.32GB，Nano 版仅 933MB。Simon Willison 借助 Claude Opus 5.5（通过 Claude Code Remote Control，基本在手机上操作、并通过 Tailscale 预览）构建了开源 Web 应用 simonw/cohere-transcribe-ui，在模型之上增加了实时转写模式。 一个许可证宽松、可下载且在 Hugging Face OpenASR 榜单上表现良好的语音转文字模型，为开发者提供了可自托管的方案，以替代闭源 ASR API，而且体积小到能在笔记本电脑上运行。配套应用还展示了一种把仅支持批处理的模型改造成流式体验的具体做法，而这正是大多数实时转写产品真正需要的。 这两个模型本身并不原生支持流式推理：Claude Opus 5.5 想出的办法是让应用检测音频中的短暂停顿，把从片段起点到该停顿处的内容整体转写，并随着片段增长不断重新处理，上限为 20 秒。由于后续音频会修正先前的判断，界面有时需要替换已经显示出来的词（文中举例“ocean”后来变成“oceonography”）。

rss · Simon Willison · 12月7日 21:46

**背景**: 语音转文字（自动语音识别，ASR）模型把音频转换为文字；像这次这样的开放权重发布可以被下载到本地运行，而不必调用付费的云端 API。Apache 2.0 是一种宽松的开源许可证，允许商业使用和修改，限制很少。Hugging Face OpenASR 榜单是一个被广泛引用的基准，用大量公开数据集和多种语言给 ASR 模型打分，因此常被用来比较新发布的模型。Claude Code Remote Control 允许从手机或浏览器远程驱动运行在本机的 Claude Code 会话，因此代码编写和模型下载仍然发生在开发者自己的硬件上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>
<li><a href="https://huggingface.co/spaces/hf-audio/open_asr_leaderboard">Open ASR Leaderboard - a Hugging Face Space by hf-audio</a></li>
<li><a href="https://code.claude.com/docs/en/remote-control">Continue local sessions from any device with Remote Control</a></li>

</ul>
</details>

**标签**: `#speech-to-text`, `#cohere`, `#open-source-models`, `#ai-tooling`, `#llm-assisted-development`

---

<a id="item-3"></a>
## [彭博行业研究将 AI 新云厂商 2027-2030 年资本开支预测大幅下调约 40%至 7548 亿美元](https://www.aibase.com/news/32746) ⭐️ 7.0/10

据报道，彭博行业研究（Bloomberg Intelligence）将 AI 新云厂商（即为微软、Meta 和 Anthropic 供应算力的 AI 专用云服务商）2027 至 2030 年的资本开支预测下调约 40%，从 1.27 万亿美元降至 7548 亿美元。超大规模云厂商的预测同样被下调，其中微软的预测被削减 11%，原因是数据中心在融资、审批和建设环节的延迟拖累了扩张进度。 这是对 AI 基础设施扩张叙事较为具体的一次下修，暗示制约未来算力供给的瓶颈可能不是芯片需求，而是资金、审批和施工力量。若该修正成立，意味着到 2030 年上线的 AI 算力将明显减少，可能影响模型训练规模、云服务定价以及 GPU 和数据中心供应商的收入预期。 此次下修仅覆盖 2027 至 2030 年，2025 至 2026 年的近期开支计划似乎基本未受影响，而且这些数字属于分析师预测而非公司官方指引。该消息只是一则简短的聚合摘要，并未公开方法论、分厂商明细或彭博行业研究原始报告，因此 40%和 11%这两个数字难以核实。

aibase · AIbase · 12月7日 18:01

**背景**: 新云（neocloud）是一类新兴的“AI 优先”云服务商，以高密度 GPU 集群为核心，向 AI 实验室和模型开发者出租高性能算力，而非提供通用云服务，如今已成为微软、Meta、Anthropic 等公司的重要算力供应方。超大规模云厂商（hyperscaler）则指 AWS、微软 Azure、谷歌云这类在分布式数据中心中以超大规模运行计算资源的巨头。无论建设哪一类产能，都需要经历多年的土地获取、电力合同签署、地方审批和施工建设，因此资本开支预测对其中任何一环的延迟都极为敏感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.equinix.com/blog/2025/10/14/what-is-a-neocloud/">What Is a Neocloud ? - Interconnections - The Equinix Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hyperscale_computing">Hyperscale computing - Wikipedia</a></li>
<li><a href="https://builtin.com/articles/ai-neocloud-demand">What Is a Neocloud ? How AI Compute Is Changing Cloud... | Built In</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#capex forecasts`, `#cloud computing`, `#AI economics`

---

<a id="item-4"></a>
## [Character.AI 破产拍卖用户数据遭 42 州总检察长反对](https://www.aibase.com/news/32729) ⭐️ 7.0/10

Character.AI 的破产程序正推动拍卖其平台数据，涉及 2160 万个美国账户（其中包括 210 万名未成年人）以及敏感的心理健康和自残相关聊天记录，拟以 3200 万美元出售给 Smirks and Pangs，引发 42 位两党州总检察长介入反对。 此案是首例此类考验：亲密 AI 聊天记录和用户数据能否被当作可出售的破产资产；这可能为隐私承诺和未成年人安全义务在企业破产后如何存续树立先例。 此次拍卖涉及 2160 万个美国账户、210 万名未成年人以及敏感的心理健康和自残相关对话；州总检察长认为该出售违反了 Character.AI 此前作出的“不出售”承诺，并正在破产程序中介入以阻止交易。

aibase · AIbase · 12月7日 11:01

**背景**: Character.AI 是一个可定制聊天机器人平台，用户可创建并与 AI 角色对话，其背后公司为 Character Technologies Inc.。在典型的破产程序中，公司资产——包括数据库和其他数字财产——可被出售以偿还债权人，但消费者隐私政策通常承诺不会出售个人数据。此争议正是要检验：当一家 AI 公司倒闭时，这些承诺应如何适用，以及州总检察长如何依据消费者保护权介入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/25/state-ags-fight-character-ais-plan-to-auction-off-users-private-chats/">Character.AI’s plan to auction off users’ private chats ...</a></li>
<li><a href="https://news.bloomberglaw.com/litigation/character-ais-bankruptcy-chat-data-sale-is-privacy-nightmare">Character.AI’s Bankruptcy Chat Data Sale Is Privacy ‘Nightmare’</a></li>
<li><a href="https://restofworld.org/2026/character-ai-bankruptcy-auction-user-data-privacy/">Character.AI ’s planned bankruptcy sale threatens global user ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Character.AI`, `#data auction`, `#state attorneys general`, `#minors safety`

---

<a id="item-5"></a>
## [Simon Willison 推荐一份 LLM 界面「坏味道」清单](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) ⭐️ 6.0/10

Simon Willison 在博客中推荐了 Taylor Finley 编写的一份 GitHub Gist《LLM UI Smells &amp; How to Avoid Them》，其中系统整理了 Claude 等模型生成界面时反复出现的「识别特征」。清单包括等宽字体的全大写「眉标题」、把实现细节泄漏到用户可见文案（如「所有文件均在浏览器本地处理」）、顶部带彩色弧形边框并层层嵌套的「指甲盖」式卡片，以及表演式的营销腔文案。 随着越来越多开发者借助 LLM 搭建和美化界面，这些共同特征会让 AI 辅助产出的产品看起来千篇一律，还可能把实现细节暴露给终端用户。一份可命名、可逐条核对的清单，让设计师和工程师在上线前能对生成式界面做一次审查，其作用类似用「LLM 陈词滥调清单」来清理模型生成的文字。 这份 Gist 被明确设计成可直接粘贴给智能体、对代码库做一次审查的形式，Willison 称他在自己的一个项目上试用时，确实发现了一处他尚未清理掉的问题。清单把成因归结为模型在「现代软件外观」上的趋同——渐变边框、发光模糊、脉动徽标等装饰被无理由地堆砌，而非出于任何真实的设计考量。

rss · Simon Willison · 12月7日 05:33

**背景**: 「坏味道」（smell）一词借自软件工程，代码坏味道指的是表面上能察觉、暗示更深层问题但本身不算 bug 的模式。LLM 在文字生成上有众所周知的口头禅，这份 Gist 把同样的思路延伸到视觉设计：「眉标题」是放在主标题上方的小号标签，卡片则是把相关内容分组的有边框容器。其核心论点是，某些装饰手法在被大量模型生成的应用中反复出现后，就成了「这页不是人设计的」的可靠信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells · GitHub</a></li>
<li><a href="https://dev.ponkotsu.dev/entry/llm-generated-ui-eight-smells-how-to-fix-en">Eight Smells of LLM-Generated UI and How to Fix Them — Purple ...</a></li>
<li><a href="https://simonwillison.net/2026/Dec/7/llm-ui-smells/">LLM UI Smells &amp; How to Avoid Them - simonwillison.net</a></li>

</ul>
</details>

**标签**: `#LLM`, `#UI design`, `#AI-assisted development`, `#design patterns`, `#prompt engineering`

---

<a id="item-6"></a>
## [eBay 全球范围内封禁儿童对话式 AI 玩具](https://www.aibase.com/news/32739) ⭐️ 6.0/10

12 月 4 日，eBay 宣布在全球范围内禁止上架和销售可连接陪伴型 AI 聊天机器人的儿童玩具，并要求卖家下架相关对话式 AI 商品。这一政策是在亚马逊此前于美国和加拿大下架 AI 玩具之后出台的。 eBay 成为第二家下架面向未成年人的对话式 AI 玩具的大型电商平台，这表明儿童安全与合规压力正从监管机构蔓延至零售渠道。依赖这些渠道的玩具厂商、AI 陪伴创业公司和第三方卖家可能面临销售通路骤然收窄，其他平台也可能承受跟进的压力。 该禁令针对的是可连接对话式 AI 聊天机器人的玩具，而传统的互动玩具及其他非对话式电子玩具仍被允许在该平台销售。不过 eBay 的简短公告并未公开说明其具体理由、何为“对话式”玩具的详细界定范围，也未说明将如何对违规商品进行执法。

aibase · AIbase · 12月7日 15:01

**背景**: 近年出现的一批新玩具把大语言模型助手嵌入毛绒动物或音箱类设备中，让孩子可以与 AI 角色进行开放式对话。儿童安全研究者和监管机构对数据隐私、内容缺乏审核以及情感依赖等问题提出担忧，促使多个州提出立法动议，例如加州 SB 867 拟对含有“陪伴型聊天机器人”的玩具实施多年期暂停销售。电商平台已开始在正式法规出台前自行行动：亚马逊近期先是对 AI 玩具引入事前审批要求，随后在美国和加拿大门店下架了部分产品。

<details><summary>参考链接</summary>
<ul>
<li>Four states want to ban AI chatbot toys: what the regulation wave means for the playroom</li>

</ul>
</details>

**标签**: `#AI policy`, `#child safety`, `#AI companions`, `#platform regulation`, `#e-commerce`

---