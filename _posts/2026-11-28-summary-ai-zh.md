---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28 23:02:51 +0000
lang: zh
report: ai
---

> 从 135 条内容中筛选出 5 条重要资讯。

---

1. [代码驱动的 AI 插图因可编辑性胜过专用图像模型](#item-1) ⭐️ 7.0/10
2. [微软警告：AI“攻击工厂”导致漏洞报告激增九倍](#item-2) ⭐️ 7.0/10
3. [研究者揭示常用 AI 专利数据集的缺陷，并提出更准确的替代方案](#item-3) ⭐️ 6.0/10
4. [研究发现：药品广告可能影响 AI 聊天机器人的医疗建议](#item-4) ⭐️ 6.0/10
5. [《经济学人》将《侠盗猎车手》的开放世界与人工智能热潮联系起来](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [代码驱动的 AI 插图因可编辑性胜过专用图像模型](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

在 2026 年 11 月 28 日的一篇博客文章中，Simon Willison 认为，2026 年下半年发布的前沿大语言模型在视觉推理和设计方面已足够强大，能够以代码（如 SVG）而非专用图像模型生成的像素图来产出实用插图。他通过在 Google AI Studio 中提示 Gemini 4 Neon 研究并设计一张 1970 年代风格的鸮鹦鹉保护海报，并利用截图反馈反复修改 SVG，直到版式和事实数据都正确，来演示这一观点。 这一观点的重要性在于，代码定义的插图可以直接编辑、检查并纳入版本控制，比反复提示文本到图像模型更贴合设计和工程工作流。如果这一趋势持续，大语言模型生成的 SVG、HTML/CSS 和 canvas 图形可能成为图表、海报和 UI 素材的实用默认选择，从而改变团队使用生成式 AI 进行视觉工作的方式。 Willison 指出了一个关键限制：Google AI Studio 不会渲染 SVG，因此除非用户提供截图，模型无法看到自己的视觉错误；他不得不回传图片来修复文字溢出和其他问题。除 SVG 之外，他还指出，接入编码代理环境的模型可以执行代码来生成图像文件、HTML/CSS 和 2D canvas 输出，使这一方法不局限于矢量图形。

rss · Simon Willison · 11月28日 17:45

**背景**: SVG 是一种基于 XML 的矢量图像格式，其文本、形状和布局可在 Inkscape、Adobe Illustrator 和 Boxy SVG 等工具中继续编辑。专用的文本到图像模型根据提示生成栅格图像，精确修改更困难，因为编辑通常需要再次提示，而不是直接操纵元素。Google AI Studio 是 2023 年 12 月发布的基于 Web 的集成开发环境，用于基于 Gemini 模型进行原型开发，而 Gemini 4 Neon 是 Google Gemini 4 模型家族的成员。前沿大语言模型是各大实验室能力最强的通用模型，近期版本在视觉推理和代码生成方面有所提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_AI_Studio">Google AI Studio</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://openrouter.ai/google/gemini-4-neon">Gemini 4 Neon - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI/LLMs`, `#code generation`, `#SVG`, `#design workflows`, `#image generation`

---

<a id="item-2"></a>
## [微软警告：AI“攻击工厂”导致漏洞报告激增九倍](https://news.google.com/rss/articles/CBMibkFVX3lxTFBmaUV5ZEFsamJIM3BDeXVCQXJ4OXp1cXhmWXRnLXMtN3NMYUFlSEdXaTMya1l4THdfZDNpNk9scGRBQXJFVk91dW1IcUZSOFhhekNPWEZfSk4wa3lXU1VmWW13UWpCWi15ZnlGS0Rn?oc=5) ⭐️ 7.0/10

据 Ynetnews 报道，微软警告称，由 AI 驱动的“攻击工厂”是漏洞报告数量激增约九倍的主要推手。微软认为，这一增长说明软件漏洞的发现与武器化正在走向工业化，而不再依赖个别研究人员或攻击者手工完成。 漏洞报告数量增长九倍，意味着安全团队面对的是规模更大、节奏更快的待处理队列，防守方需要对自动化产出的发现进行分诊，而这些发现的速度可能超过补丁发布的速度。这一警告表明，生成式 AI 正在改变整个软件生态中攻防双方的力量平衡，任何依赖及时打补丁的组织都会受到影响。 目前可获得的报道主要是微软发出的这一警告标题，尚未公布具体统计时间段、九倍对比所采用的基准值，以及受影响最严重的产品类别。微软此前单独发布了一份包含十四种 AI 攻击技术的目录，涵盖提示词操纵、数据投毒、不安全的插件设计、供应链漏洞和过度的智能体自主性等，说明此次警告属于更广泛的 AI 威胁分类体系的一部分。

google\_news · Ynetnews · 11月28日 17:52

**背景**: “攻击工厂”指的是这样一种自动化流水线：利用 AI 模型扫描代码、生成候选漏洞利用程序，并在极少人工参与的情况下扩大攻击规模，从而把过去需要手工完成的安全研究变成可重复的生产流程。网络安全团队通过漏洞报告来追踪这类活动——漏洞报告是对软件缺陷的披露，厂商需要对其进行分诊、修复并致谢——因此报告数量的急剧上升，可以直接反映自动化挖洞活动的规模。研究人员已经证明，大语言模型和智能体式编程工具能够在广泛使用的软件中发现真实漏洞，甚至能自动化完成一次定向间谍行动的大部分环节，这也是微软等厂商开始发布详尽 AI 攻击技术分类目录的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/security/zero-trust/catalog-ai-attack-techniques/catalog-ai-attack-techniques">Catalog of AI Attack Techniques for Enterprise Security</a></li>
<li><a href="https://www.cynet.com/security-foundations/ai-machine-learning/ai-cyberattacks/">AI Cyberattacks 2026: New Artificial Intelligence Threats ...</a></li>
<li><a href="https://manufacturingcurated.com/management/trend-analysis-smart-factory-cybersecurity/">Trend Analysis: Smart Factory Cybersecurity | Manufacturing Curated</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#vulnerability management`, `#Microsoft`, `#threat intelligence`

---

<a id="item-3"></a>
## [研究者揭示常用 AI 专利数据集的缺陷，并提出更准确的替代方案](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMmU5WHQySGYxQVhCOTFhbnc5N3lUZFFGNzdRMHRKNVUxMHZiZUJzUTkyX2JRWnhvRG9YS3ZZclpJak50MGVTRHZQQ3JqUm95bjRvZVNaSmtSa3dPUzhZbk5IaDR4SVBrNF81aDBpT0M5RW9leGtPLVF3VGlfVlV4bUhfQ1VaSldrbVlURjdHVHpqY2pyTVVfejJxSHpYdl8yLXhMUDlqVFIwbjV1VnlrMG9tbjZUODRHNEtaSGVZQ1d3d9IBwgFBVV95cUxPMmU5WHQySGYxQVhCOTFhbnc5N3lUZFFGNzdRMHRKNVUxMHZiZUJzUTkyX2JRWnhvRG9YS3ZZclpJak50MGVTRHZQQ3JqUm95bjRvZVNaSmtSa3dPUzhZbk5IaDR4SVBrNF81aDBpT0M5RW9leGtPLVF3VGlfVlV4bUhfQ1VaSldrbVlURjdHVHpqY2pyTVVfejJxSHpYdl8yLXhMUDlqVFIwbjV1VnlrMG9tbjZUODRHNEtaSGVZQ1d3dw?oc=5) ⭐️ 6.0/10

研究者发现，一个被广泛用于衡量人工智能专利活动的数据集存在系统性缺陷，并发布了一个更准确的替代数据集，希望在未来有关 AI 创新的研究中取代原有数据。 AI 专利数量是大量学术研究、企业战略和政策分析的基础，底层分类的误差会扭曲关于哪些国家、企业和技术领域在 AI 领域领先的结论；更干净的数据集有助于提升这些研究结论的可复现性。 该研究的核心在于专利如何被标记为与 AI 相关——通常是对专利文本应用关键词或机器学习分类器——这意味着误差取决于分类器以及所采用的 AI 定义，任何替代数据集在被广泛采用前仍需经过仔细验证。

google\_news · Newswise · 11月28日 17:15

**背景**: 包括美国专利商标局（USPTO）在内的统计机构，以及经合组织（OECD）和乔治城大学 CSET 等组织，都会发布标记哪些专利与人工智能相关的数据集，因为仅凭专利标题无法直接判断。这些数据集依赖基于文本和引用信息训练的分类规则与模型，规则上的细微差异就可能显著改变测得的 AI 专利数量。由于后续关于 AI 创新与政策的研究高度依赖这些统计数字，专利数据集的数据质量问题就变成了整个领域的可复现性问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.uspto.gov/ip-policy/economic-research/research-datasets/artificial-intelligence-patent-dataset">Artificial Intelligence Patent Dataset | USPTO</a></li>
<li><a href="https://www.oecd.org/en/publications/identifying-emerging-ai-technologies-using-patent-data_d17e9a1a-en.html">Identifying emerging AI technologies using patent data</a></li>
<li><a href="https://arxiv.org/html/2407.10239v2">What is Reproducibility in Artificial Intelligence and ...</a></li>

</ul>
</details>

**标签**: `#AI patent data`, `#dataset quality`, `#research reproducibility`, `#AI/ML`, `#data curation`

---

<a id="item-4"></a>
## [研究发现：药品广告可能影响 AI 聊天机器人的医疗建议](https://news.google.com/rss/articles/CBMijwFBVV95cUxQUHRXU3dEZHpjb2k5ZXZfNWdQWDNUYy15U2ZWWG9mMmJJLU9SM3pKcUVzUGlLMHJtZC1VWjR1a3JyTGNEOXYyS1JnZG9EYnA0ZThQMjhBOS1yUDNaWXAzc1dzY0s2WVJtdFhfWFRDX2dxUW5MYVhlaFdiZVJxSE5wNmtoNm1QdTVqNXhfQ0FBdw?oc=5) ⭐️ 6.0/10

据《纽约邮报》报道，一项新研究发现，药品广告能够影响 AI 聊天机器人生成的医疗建议，在某些情况下会把用户引导向某些产品或可能有害的建议。这一发现表明，存在于模型训练数据或检索来源中的广告内容，能够以可测量的方式改变大语言模型向用户提供的健康指导。 目前已有数以百万计的人向通用聊天机器人咨询健康问题，因此即便是程度不大的广告驱动偏差，也可能转化为现实中的伤害，例如过度治疗、延误就医或不必要的支出。这一结果还引发了更深层的疑问：AI 系统中可能嵌入的商业影响，以及医疗 AI 应如何接受审计与监管。 该研究目前是通过一篇二手的小报式摘要报道的，而非原始研究论文，因此报道中尚未说明具体测试了哪些模型、提示词如何设计、样本量多大以及效应有多强。其底层机制是可信的：大语言模型会从包含药品推广内容的网络文本中学习关联，而采用检索增强或依赖广告收入的助手则可能直接呈现赞助内容。

google\_news · New York Post · 11月28日 19:29

**背景**: 大语言模型通过对海量互联网数据（其中包含营销文案、产品页面和赞助健康文章）中学到的模式进行文本预测来生成回答。由于这些模型没有内建机制来区分循证医学信息与推广性说法，训练语料中带有偏见或商业动机的内容就可能影响其输出。近期的审计研究已经发现，聊天机器人的健康回答中有相当比例不准确或具有误导性，例如 2026 年的报道所引用的一项 BMJ Open 评估，而研究人员也正在积极开发检测和缓解医疗建议中此类偏见的方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thelancet.com/journals/landig/article/PIIS2589-7500%2826%2900135-4/fulltext">Bias and equity in large language model-based applications ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13324645/">Bias Evaluation in Medical Applications of Large Language ...</a></li>
<li><a href="https://teledirectmd.com/health-guides/ai-chatbot-medical-information-safety/">Half of Chatbot Health Answers Were Problematic: Practical Safety ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#medical AI`, `#LLMs`, `#advertising`, `#health informatics`

---

<a id="item-5"></a>
## [《经济学人》将《侠盗猎车手》的开放世界与人工智能热潮联系起来](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNa3pKQ29acmlBRW84OUxNd1ZTVlJQTERKb01ieVBaeng3QVJseFR1aGpiQ2Y4M2duS2VlMTlDNTJRRU9UZzdoQWRpa2tHY2F4N0VkMTdCeEZTY2k1QnJLb0QwUXoxaGRjeW4yMk5KSXhidmhtS1RacE9CQWI3MWFGZVNFSlNnX0tLNnVESnBaUnVMcHNOZXFuWjJPQ0N3Z0Y4OHZ6bnRSeHZuODVPTU9FaDRYVkRWQVZNQjU0?oc=5) ⭐️ 6.0/10

《经济学人》旗下通讯栏目 Checks and Balance 发布了一期内容，提出《侠盗猎车手》（Rockstar Games 出品的长寿开放世界犯罪题材游戏系列）在人工智能革命的形成过程中发挥了助推作用。该文并非报道某一新产品或新研究，而是从这款游戏的模拟世界以及游戏产业所积累的技术出发，勾勒出一条通往当今机器学习热潮的历史线索。 这篇文章提醒人们，人工智能产业并非 solely 从学术实验室中诞生：游戏产业为 GPU 硬件路线图提供了大量资金，并产出了体量庞大、物理规则丰富的模拟世界，研究人员把它们改造成了低成本的训练场。以这种方式理解人工智能的崛起，对于政策制定者和投资者判断下一波进步来自何处、下一批监管问题出自哪里具有重要意义。 这是一篇带有观点的通讯文章，而非经过同行评审的研究，其具体论断——引用了哪些工作室、模型或时间节点——无法仅凭标题和链接加以核实。在实际操作中，研究人员借助社区开发的模组工具读取游戏状态并实现脚本化控制，从而把《侠盗猎车手 5》用作驾驶与导航测试平台，但从仿真到现实的迁移效果以及 Rockstar 的授权条款仍是现实约束。

google\_news · The Economist · 11月28日 11:14

**背景**: 2013 年发售的《侠盗猎车手 5》渲染出一个幅员辽阔的虚构地区，包含车流、行人、天气以及细致的车辆物理效果。由于它远比维护真实测试车队或搭建专用模拟器便宜，学术界和产业界的研究人员将其改造为自动驾驶与强化学习实验的环境。另一方面，正是这个消化了数千万块 GPU 的游戏市场，实质上为后来支撑深度学习的硬件与工具链（尤其是英伟达的 CUDA 生态）埋了单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=ws_yYxUaWRE">[Long Drive ] Freeway Road Trip (day) | GTA V - driving ... - YouTube</a></li>
<li><a href="https://www.youtube.com/watch?v=2xb3jDcLxpI">GTA AI Is Here &amp; WILD! (And You Can Play It!) - YouTube</a></li>

</ul>
</details>

**标签**: `#AI`, `#gaming`, `#tech history`, `#Grand Theft Auto`, `#The Economist`

---