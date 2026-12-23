---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23 23:03:43 +0000
lang: zh
report: ai
---

> 从 176 条内容中筛选出 10 条重要资讯。

---

1. [Boris Cherny 称 Claude 已编写 Anthropic 近 100%的合并代码](#item-1) ⭐️ 8.0/10
2. [World Labs 发布生成式 3D 世界模型 Martel](#item-2) ⭐️ 8.0/10
3. [谷歌以 Apache 2.0 协议开源 GNM 参数化人体模型生态](#item-3) ⭐️ 8.0/10
4. [钌铂合金电极使高阻态忆阻器实现稳定开关](#item-4) ⭐️ 7.0/10
5. [印度反垄断机构调查 Meta 在 WhatsApp 封禁第三方 AI 代理一事](#item-5) ⭐️ 7.0/10
6. [AI 筛选的帕金森干细胞疗法获批进入人体临床试验](#item-6) ⭐️ 7.0/10
7. [特朗普设立“超级智能部队”人工智能工作组](#item-7) ⭐️ 6.0/10
8. [《自然》探讨智能体 AI 时代将流程工厂工程代码化](#item-8) ⭐️ 6.0/10
9. [中国警告将对美国 AI 出口管制采取反制措施](#item-9) ⭐️ 6.0/10
10. [《ACM 通讯》：人机“半人马”协作并未消亡，而是在分层](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Boris Cherny 称 Claude 已编写 Anthropic 近 100%的合并代码](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Claude Code 创建者 Boris Cherny 表示，该工具 2025 年 2 月发布时 Claude 仅编写了 Anthropic 合并代码中的个位数低百分比，十五个月后这一比例超过 80%，而如今已接近 100%，他本人已有一年多没有手写过一行代码。他还称 Claude Code 团队已放弃六个月的路线图规划——其完成周期从 4-6 个月缩短到 2-3 个月再到一个月——转而专注于改进迭代流程和决定下一步要构建什么。 如果一家领先 AI 实验室自己的代码库如今几乎完全由 AI 编写，这将动摇“智能体编程仅限于自动补全式辅助”的假设，并对全行业的代码审查、责任归属和工程师人员规模提出严峻问题。多个月路线图坍缩为持续迭代，也表明软件团队的规划周期可能需要大幅缩短。 该说法只是一段简短的引用摘录，并未提供关于审查流程、错误率或合并前人工监督程度的数据支持，且出自该产品创造者本人而非独立测量。Cherny 给出的数字呈现陡峭曲线——2025 年 2 月为个位数低百分比、十五个月后超过 80%、如今接近 100%——发表于其文章《我们正在进入软件奇点》。

rss · Simon Willison · 12月23日 10:29

**背景**: Claude Code 是 Anthropic 推出的智能体编程工具，于 2025 年 2 月发布，可在终端和 IDE 中运行，能读取代码库、编辑文件并代表开发者执行命令。作为其创建者，Cherny 描述的是他所谓的“软件奇点”——即 AI 系统编写几乎全部生产代码的临界点，把过去需要数月的构建周期压缩到数周甚至数天。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/product/claude-code">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://github.com/anthropics/claude-code">anthropics/ claude - code : Claude Code is an agentic coding tool that...</a></li>
<li><a href="https://silverservers.com/articles/dawn-of-the-software-singularity/">Dawn of the Software Singularity - SilverServers</a></li>

</ul>
</details>

**标签**: `#AI coding`, `#Claude Code`, `#Anthropic`, `#AI agents`, `#software engineering`

---

<a id="item-2"></a>
## [World Labs 发布生成式 3D 世界模型 Martel](https://www.aibase.com/news/33063) ⭐️ 8.0/10

李飞飞团队的 World Labs 发布了生成式 3D 世界模型 Martel，用户只需输入一张普通照片，约一分钟即可生成一个 10 米×10 米、可编辑的 3D 场景，全程无需编写代码或逐行建模。该系统采用体素（voxel）表示，并训练了三组扩散 Transformer，总参数量约 140 亿，还支持物体级编辑，例如拖走一座石塔后自动补全留下的坑洞。 这把正火热的空间智能与 3D 世界模型竞赛，从静态的多视角重建推进到直接生成可持久保存、可编辑的世界，这一能力对游戏开发、VR/AR 内容管线、机器人仿真和影视预可视化都颇具意义。在两大模型同日发布的背景下，这一来自明星实验室的成果表明，3D 世界生成正成为与语言、视频模型并列的前沿方向。 核心架构选择是采用显式体素表示，而非 Atlas 所用的多视角拼接，并配合三组总计约 140 亿参数的扩散 Transformer。根据 World Labs 自己的介绍，Martel 构建于 Atlas 之上，将视角生成与显式 3D 生成融合在一起，输出支持多边形网格与高斯溅射（Gaussian Splatting），可在浏览器内编辑，且已有七个成品场景上线；但这些关于质量与速度的说法尚缺少公开基准测试或一手技术文档的支撑。

aibase · AIbase · 12月23日 15:01

**背景**: World Labs 是斯坦福大学教授李飞飞创办的初创公司，主攻“空间智能”，即让 AI 理解并生成三维物理世界，而不只是文本和二维图像。扩散 Transformer（DiT）是当下图像与视频生成模型的主流架构：它用普通 Transformer 取代了早期扩散模型中的卷积 U-Net，并已被扩展到 3D 形状生成，直接对体素化点云执行去噪。体素（voxel）可以理解为三维版本的像素，采用它可让场景拥有固定、可编辑的底层结构，这与拼接生成视角的多视角方法不同。Atlas 是 World Labs 更早推出的世界模型产品，Martel 的持久化世界生成能力正是在其基础上构建的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=kAufkn7WNmw">Martel : A Persistent 3 D World Generator - YouTube</a></li>
<li><a href="https://shazoo.ru/2026/12/23/196025/world-labs-pokazala-ii-martel-kotoryi-prevrashhaet-odnu-kartinku-v-redaktiruemyi-3d-mir">World Labs показала ИИ Martel , который превращает... - Shazoo</a></li>
<li><a href="https://arxiv.org/abs/2307.01831">[2307.01831] DiT-3D: Exploring Plain Diffusion Transformers ...</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#world models`, `#diffusion transformers`, `#spatial intelligence`, `#World Labs`

---

<a id="item-3"></a>
## [谷歌以 Apache 2.0 协议开源 GNM 参数化人体模型生态](https://www.aibase.com/news/33061) ⭐️ 8.0/10

谷歌已在 GitHub 上以宽松的 Apache 2.0 协议开源 GNM，当前开源内容包含高保真头部统计三维模型 GNM Head，以及可从单张图像重建三维头部的单目推理与拟合套件 GNM Prediction。该仓库已迅速获得约 8300 颗星和 751 次复刻，相关报道还提到 GNM Shape 模型以及一项标注为 2026 年 7 月发布的人头预测技术。 该领域此前的主流方案 SMPL/SMPL-X 系列带有严格的商业授权限制，因此一个采用 Apache 2.0 协议的参数化人体模型为游戏工作室、影视制作管线、XR 交互团队以及构建数字人的生成式 AI 开发者消除了重大的法律与成本障碍。仓库星标与复刻数的快速增长，说明社区对这一授权变化的认可不亚于对技术本身的认可。 GNM Head 被描述为建立在解剖学基础上的统计头部模型，可对身份、表情与关节运动进行解耦的精细控制；GNM Prediction 则针对不同年龄、族裔、面部几何、光照条件和表情表演做了泛化设计。Hugging Face 上提供了多框架后端支持以及 gnm-v3 模型权重，不过该报道本身未给出任何架构细节、基准测试或评测数据，并引用了带有未来日期的技术发布，读者应对此保持谨慎。

aibase · AIbase · 12月23日 12:01

**背景**: 参数化人体模型是一种统计化的三维表示方法，它用低维的形状参数和姿态参数描述人体或人脸，只需少量数值即可生成大范围逼真的人体几何；其中 SMPL 是最知名的代表，它使用线性混合蒙皮算法把形状参数与姿态参数结合起来。这类模型是游戏、影视、AR/VR 与运动分析中三维人体重建、虚拟形象制作和动画的基础，但 SMPL 及其后续版本的商业授权条款对许多产品团队构成了限制。GNM 是谷歌推出的开放授权替代方案，提供成体系的参数化模型，以及把模型拟合到图像所需的感知（perception）技术栈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/GNM">GitHub - google/GNM: An open ecosystem of parametric human ...</a></li>
<li><a href="https://google.github.io/GNM/prediction/">GNM Head Prediction | GNM Ecosystem - google.github.io</a></li>
<li><a href="https://huggingface.co/google/gnm-v3">google / gnm -v3 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source`, `#digital-human`, `#3D-reconstruction`, `#generative-AI`, `#licensing`

---

<a id="item-4"></a>
## [钌铂合金电极使高阻态忆阻器实现稳定开关](https://news.google.com/rss/articles/CBMiX0FVX3lxTE40Wk5mejNuWklJWVFVMmE4cWJzQmNTMkVTZGR3UlhXRFFYSGR4VnAxWkxoUVllR2dpZ1FhQ19JdlhGQWd5WDE5MktVblU3c2hWWWc1YTlZTHItTXNjVTY0?oc=5) ⭐️ 7.0/10

发表在《Nature Materials》上的一项研究表明，将钌电极与铂合金化后，忆阻器能够在高阻态下稳定地完成开关操作，而这一阻态此前一直难以稳定维持。该工作建立在早期发现之上——此前研究确认钌是驱动这类器件开关的可移动物质，而引入铂正是为了稳定这一过程。 可靠的高阻态是将忆阻器用于存内计算和神经形态硬件的先决条件，因为这类器件必须保持多个可区分的电阻水平，以执行模拟乘累加运算。在高阻区实现稳定开关，有望让这类低能耗人工智能加速器从实验室走向实用，从而降低数据在独立存储单元与计算单元之间来回搬运所带来的能耗。 关键的设计选择是采用钌铂合金电极而非纯钌电极，它在保留钌驱动开关机制的同时，使高阻区间的开关过程更加稳定。由于目前公开的只是《Nature Materials》论文摘要，诸如耐久循环次数、数据保持时间、器件间离散性以及确切的电阻窗口等量化指标，在现有报道中并未给出。

google\_news · Nature · 12月23日 10:37

**背景**: 忆阻器是一种两端器件，其电阻可以被编程设定并在断电后保持，因此既被视为非易失性存储器的候选方案，也被视为类脑计算的候选方案。阻变通常发生在薄绝缘层中导电细丝的形成与断裂过程中，这一过程常由可移动的金属离子或氧空位介导，而电极材料会强烈影响其可控程度。存内计算架构试图把权重以电阻值的形式存储起来，直接在存储阵列中完成矩阵乘法，这比在独立存储芯片与计算芯片之间搬运数据要节能得多。高阻态之所以受青睐，是因为它电流更小、能实现更精细且更低功耗的模拟调节，但长期以来一直存在不稳定或难以重复实现的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41563-026-02842-w">Alloyed electrodes stabilize high-resistance memristors for ...</a></li>
<li><a href="https://vidshive.com/article/alloyed-electrodes-stabilize-high-resistance-memristors-for-low-energy-artificial-intelligence-hardware-nature">Alloyed electrodes stabilize high-resistance memristors for ...</a></li>
<li><a href="https://www.nature.com/articles/s41565-020-0702-9">Memristors with alloyed electrodes - Nature Nanotechnology</a></li>

</ul>
</details>

**标签**: `#memristors`, `#neuromorphic computing`, `#AI hardware`, `#low-energy computing`, `#materials science`

---

<a id="item-5"></a>
## [印度反垄断机构调查 Meta 在 WhatsApp 封禁第三方 AI 代理一事](https://www.aibase.com/news/33073) ⭐️ 7.0/10

据路透社报道，印度竞争委员会（CCI）正在审查 Meta 是否通过封禁第三方 AI 代理在 WhatsApp 上提供服务而滥用其市场支配地位。投诉方 Together We Fight Society 已提交保密文件，请求监管机构在调查期间下达临时命令，暂停该封禁措施。 此案使印度成为首个正式审查“即时通讯平台能否在封杀竞争对手 AI 助手的同时推出自家产品”这一问题的重大司法辖区，而 WhatsApp 在印度拥有约 5 亿用户，这一“守门人”问题可能重塑 AI 代理触达消费者的方式。若裁定对 Meta 不利，将为全球范围内针对 AI 分发渠道的平台中立规则树立先例。 时间线是投诉的核心：Meta 于 12 月 14 日在多个市场切断了第三方 AI 助手，而其自有代理 Muse 两天后的 12 月 16 日就在印度上线，面向 18 岁及以上用户提供 iOS 和 WhatsApp 版本（Android 版本随后推出）。此外，Meta 已更新 WhatsApp Business 平台条款，自 2026 年 1 月 15 日起禁止通用型 AI 聊天机器人，但仍允许用途更窄的业务类代理。

aibase · AIbase · 12月23日 18:01

**背景**: 印度竞争委员会是该国的反垄断监管机构，此前曾以类似的“滥用市场支配地位”理由对大型科技公司作出不利裁决，其中包括认定谷歌滥用 Android 背后的财力损害竞争对手。WhatsApp 是 Meta 的核心即时通讯产品，而印度是其用户规模最大的市场。AI 代理——即能够代替用户完成购物、预订行程或发送邮件等任务的助手——正越来越多地通过即时通讯应用而非独立应用进行分发，这使得平台准入成为竞争焦点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/">Meta brings Muse to India after forcing Instinct off WhatsApp</a></li>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-16/meta-launches-muse-ai-agent-in-india-days-after-booting-rival-agents-off-whatsapp">Meta Launches Muse AI Agent in India, Days After Booting ...</a></li>
<li><a href="https://respond.io/blog/whatsapp-general-purpose-chatbots-ban">Not All Chatbots Are Banned: WhatsApp’s 2026 AI Policy Explained</a></li>

</ul>
</details>

**标签**: `#antitrust`, `#Meta`, `#WhatsApp`, `#AI agents`, `#India regulation`

---

<a id="item-6"></a>
## [AI 筛选的帕金森干细胞疗法获批进入人体临床试验](https://www.aibase.com/news/33064) ⭐️ 7.0/10

据 AIbase 报道，一款由人工智能设计的帕金森病干细胞疗法已获准开展人体临床试验，其此前经过 AI 驱动的筛选流程，据称评估了约 400 亿个候选变体。该报道未提供原始信息来源、研发机构名称、监管机构或试验分期等细节。 如果得到证实，这将是 AI 从分子发现走向“活细胞产品”设计的一个值得关注的案例——这一领域的候选空间涉及分化方案、基因编辑和细胞表面特征，远比小分子复杂。由于干细胞来源的多巴胺神经元替代疗法数十年来一直受困于疗效不稳定，AI 若能改善候选方案的选择，可能会显著影响再生医学管线的构建方式。 该说法目前仅依据一篇聚合类报道，没有关联论文、未点名任何机构，也没有说明这 400 亿个“变体”究竟指什么——是分化条件、基因改造，还是筛选文库的组合。关键技术信息同样缺失，包括细胞来源（胚胎干细胞还是诱导多能干细胞）、产品是自体还是异体，以及生产是否符合临床级细胞疗法所需的现行良好生产规范（GMP）标准。

aibase · AIbase · 12月23日 15:01

**背景**: 帕金森病的特征是脑内产生多巴胺的神经元进行性丢失；细胞替代疗法的探索已超过 30 年，早期试验移植的是人类胎儿腹侧中脑组织，临床结果参差不齐。近年来的研究转向使用多能干细胞（包括诱导多能干细胞，即 iPSC）定向分化为多巴胺神经元前体，而这类细胞在用于患者前必须经过严格受控、符合 GMP 规范的生产流程。另一方面，AI 工具在生物信息学中越来越多地用于预测基因变异的功能效应，以及以比实验试错更快、更便宜的方式搜索庞大的设计空间——报道中“筛选 400 亿个变体”的说法所暗示的正是这类能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bio-sarkhan.netlify.app/">AI in Bioinformatics: From DNA to Drug Discovery</a></li>
<li><a href="https://www.academia.edu/74278510/Designing_stem_cell_based_dopamine_cell_replacement_trials_for_Parkinson_s_disease">(PDF) Designing stem - cell -based dopamine cell replacement trials...</a></li>
<li><a href="https://link.springer.com/article/10.1007/s12015-024-10783-7">Current Landscape of iPSC Haplobanks | Stem Cell Reviews and...</a></li>

</ul>
</details>

**标签**: `#AI drug discovery`, `#stem cell therapy`, `#Parkinson&\#x27;s disease`, `#clinical trials`, `#biotech`

---

<a id="item-7"></a>
## [特朗普设立“超级智能部队”人工智能工作组](https://news.google.com/rss/articles/CBMitAFBVV95cUxPM3dJODJ0VnUzb3h1TEFnMjNya292VzlNODgyUzZHYkR1eVJ1VE9QdHRmM1A5VGhNcjR4ZUw5bnBCQzdOaXRfd0FEbEYwNVJmU2NlbjRFVnVLZGJQYkpVRUYxSENsT0lKQVhtMUZ1TkVhaWI5MXRSSmFSQTM5dFo4NDdYaFVtb0V2X3QtcmxwaXhTaUtRT2pXUVRaZUI0a0xObnhmdlB5Q0hNTVViMDEzWWJBSEfSAboBQVVfeXFMTWNUMjlJXzBRWF9MbENnMkFVWVV2dS1ld2Y4ZV9hXzRCTFNaM0Zhdk5uZWt3ekMxMDZpTTdMazl6WEF6LW1IYzhDLTU5MkJWX29GRHVqS0xYVlhjTmFrVE9JYmx1OFBrUlBnVW1TS3UtMk1GLU9mY1c1NnlnZHRNLUhNUVdobzNBckRLVTF0ZHlBdk9LVmJXWUY4Y1BaUWpTb3B1OGNQdlRJb2ZhMGlyaXc0YkVGSlduaDN3?oc=5) ⭐️ 6.0/10

美国总统唐纳德·特朗普宣布设立名为“超级智能部队”（Super Intelligence Force）的新联邦人工智能工作组，该工作组将直接向他本人及白宫幕僚长苏茜·怀尔斯汇报。国家情报总监杰伊·克莱顿预计将领导这个由四人组成的小组，该小组需在 120 天内提交一份关于人工智能风险、机遇与联邦监管的报告。 此举将联邦人工智能政策协调权集中到白宫而非各机构手中，并实际上让情报部门负责人担任人工智能“沙皇”角色。由于该小组必须在 120 天内就安全威胁与联邦监管提交报告，其建议可能影响华盛顿如何监管人工智能，以及它对美国本土人工智能企业的期待。 尽管名称如此，该工作组与真正意义上的超级智能研究并无直接关系，其定位是政策协调机构而非技术项目。该小组规模很小，仅有四名成员，其 120 天的任务期限聚焦于人工智能风险与联邦监管，预计由国家情报总监杰伊·克莱顿牵头。

google\_news · ABC News - Breaking News, Latest News and Videos · 12月23日 16:48

**背景**: 美国联邦政府历来通过行政命令、机构指引以及日益增多的州级法律来监管人工智能，每一届政府各有侧重。华盛顿长期存在的一个争论是：是否应当建立统一的联邦人工智能政策框架，以避免各州规则碎片化拖慢创新。在正式立法出台之前，设立工作组和“沙皇”式角色是总统对新兴技术施加控制权的常见手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vktr.com/ai-news/trump-forms-super-intelligence-force-to-steer-federal-ai-policy/">Trump &#x27;s New AI Task Force Will Report Directly to the Oval Office</a></li>
<li><a href="https://goliathsi.com/news/trump-appoints-spy-chief-jay-clayton-to-lead-white-house-ai-task/">Trump appoints spy chief Jay Clayton to lead White House AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Regulation_of_artificial_intelligence_in_the_United_States">Regulation of artificial intelligence in the United States</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#government`, `#AI governance`, `#United States`, `#news`

---

<a id="item-8"></a>
## [《自然》探讨智能体 AI 时代将流程工厂工程代码化](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1UY1VMdElORS1aMW8tU1JFYTBXV2M4MU1qZWFKUENPMHkyMTNxd0VERU84cGcyMEIyRzRnZkZrNlk0blVIZFpNNXZTQWZFSmFBSFJCdlNPcXlSX0hJOVJB?oc=5) ⭐️ 6.0/10

《自然》发表题为《智能体人工智能时代将流程工厂作为代码工程化》的文章，提出把化工及工业装置等流程工厂表示为代码化的产物，使自主 AI 智能体能够读取、推理并修改它们。文章将这一“流程工厂即代码”的范式视为在智能体 AI 兴起背景下，把类似软件的工程工作流引入工业装置设计与运行的一种方式。 如果装置设计、控制逻辑与操作规程能够用代码表达，工业工程就可以采用 DevOps 赋予软件行业的版本管理、评审与自动化实践，并有可能让 AI 智能体生成、测试并迭代装置配置。这将影响化工与流程工程师、EPC 承包商以及工业自动化厂商，也反映出把智能体 AI 应用于高风险物理基础设施而非仅限于软件任务的更广泛趋势。 该条目目前仅为《自然》的一条标题链接，尚无可用的实质摘要、技术细节或具体案例，因此其表示格式、工具链与验证方法无法从来源中核实。在概念上，它借鉴了基础设施即代码（Wikipedia 与 Microsoft 指出该方式通常分为声明式（做什么）与命令式（怎么做）两类），以及流程工程中的数字孪生工作，ScienceDirect 与 arXiv 上的综述将其描述为与物理装置保持双向连接的虚拟副本。

google\_news · Nature · 12月23日 11:22

**背景**: 智能体 AI（agentic AI）指的是超越单次问答的 AI 系统：根据 IBM 与 Wikipedia 的界定，这类智能体具备自主性、目标导向行为、工具使用能力，并能在多步任务中修改环境。基础设施即代码是一种软件实践，用受版本控制的文件来定义服务器与环境，而非手工配置，从而实现可重复、可审计的部署。数字孪生是与物理产品或流程保持双向数据交换的动态虚拟表示，正越来越多地被研究用于流程工业场景。《自然》这篇文章把这些理念结合起来，提出将流程工厂描述为代码可以让其可被机器读取，从而便于 AI 智能体处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/agentic-ai">What is agentic AI? - IBM</a></li>
<li><a href="https://en.wikipedia.org/wiki/Infrastructure_as_code">Infrastructure as code - Wikipedia</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0098135424003351">Digital twins in process engineering: An overview on ...</a></li>

</ul>
</details>

**标签**: `#agentic AI`, `#process engineering`, `#infrastructure-as-code`, `#industrial automation`, `#research`

---

<a id="item-9"></a>
## [中国警告将对美国 AI 出口管制采取反制措施](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ25ORy1reVFuSFdOTnQzczJvV0pWd3ZTX1dpQkphWS1kdnF6VWpxVkRneFQwV0dkTmtpWXB3MHItZWkzQVVkSmtCakhQZXRnYkV1OHpHVl9tVEx2d2ZxNDBtX3ZOdlhmUXhtZERCWGVNekc5YzR5ZkpyVUpkcmZZZ0dnQVhFMk42OWdpZ083eVdwVHplYTJfMHRaRDZtQWdHaGZEMDJaMTM?oc=5) ⭐️ 6.0/10

据 PBS 报道，中国公开警告称，如果美国推进针对人工智能技术的新一轮出口管制，中方将采取反制措施。这一表态使围绕先进 AI 芯片及相关设备准入的科技贸易对峙进一步升级。 这一交锋表明，AI 硬件政策已成为中美关系的核心战线，可能对全球半导体供应链以及云服务商和企业获取先进 AI 芯片的成本与可得性产生连锁影响。依赖跨境 AI 基础设施流动的企业——从芯片制造商到模型开发者——在合规与市场准入方面面临日益加剧的不确定性。 该报道仅基于一条标题，因此所威胁反制措施的具体范围、时间表和措辞细节并未披露。相关搜索结果显示，北京方面正在考虑更广泛的稀土出口限制（包括可能的全面禁令）作为报复手段；而美国国会一项新法案将收紧对美方对手的先进芯片销售，并要求在这些芯片上安装位置追踪装置。

google\_news · PBS · 12月23日 14:00

**背景**: 多年来，美国一直通过出口管制限制中国获取最先进的半导体，并在 2025 年 1 月推出《人工智能扩散框架》，扩大了先进 AI 芯片的管制范围，并新增了对 AI 模型权重的限制。这些措施以国家安全为由，但也招致批评，认为其扼杀了美国的创新、给企业带来了繁重的监管负担。作为回应，北京也出台了自己的出口限制，尤其是 2025 年 4 月和 10 月两轮稀土元素管制，而稀土是芯片制造、国防和清洁能源技术的关键投入要素。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/china-weighs-broader-rare-earth-export-curbs-showdown-over-us-chip-bill-sources-2026-12-23/">EXCLUSIVE: China weighs broader rare earth export curbs in ...</a></li>
<li><a href="https://www.npr.org/2026/12/21/nx-s1-6087207/congress-nvidia-china-export-control-bill">Congress just made it harder to sell Nvidia chips to China ...</a></li>
<li><a href="https://www.rand.org/pubs/perspectives/PEA3776-1.html">Understanding the Artificial Intelligence Diffusion Framework Federal Register :: Framework for Artificial Intelligence ... Understanding the Artificial Intelligence Diffusion Framework The new AI diffusion export control rule will undermine US AI ... The US AI Diffusion Rule: What is it, why did the United ... U.S. Export Controls and AI: A Practitioner&#x27;s Guide www.bis.gov</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#export controls`, `#geopolitics`, `#semiconductors`, `#US-China relations`

---

<a id="item-10"></a>
## [《ACM 通讯》：人机“半人马”协作并未消亡，而是在分层](https://news.google.com/rss/articles/CBMifEFVX3lxTE1LZFpBRzhlNXQ3cEhvb1lwSkRuU20wdGlyTW9saDQ2dUt0YnFiYVZKdkpGSGpyWTFFSjVQRDBoemtOVm1RUE16ZGh6bWZnXzNlZWFyNTJLeGZkbk9YVFhSRFBGbE1OUVd1V3FqSkJ6Y3l6dDBrdGtTRmN0cjE?oc=5) ⭐️ 6.0/10

《ACM 通讯》（Communications of the ACM）刊文指出，所谓“半人马”式协作，即人类与 AI 伙伴分工完成同一任务，而既非纯人工也非全自动，并未随着模型能力提升而消失，而是正在分裂为不同的层级与形态。文章把讨论焦点从“半人马是否会消亡”转向“不同类型的半人马式实践正如何分化”。 这一论点对组织如何设计工作流程、岗位设置和培训体系具有现实意义：如果半人马式协作是在分层而非消失，那么不同层级的知识工作将需要截然不同的人机交接技能，而“人类加 AI 总能胜过任何一方单干”这一流行说法也必须逐层重新检验。这也让关于未来工作的讨论不再停留于“自动化还是增强”这种简单的二元对立。 该文属于评论性文章而非实证研究，可获取的摘要并未列出具体的分层名称，也未提供量化证据，因此这套分类框架更适合被当作待实践检验的概念工具。它建立在已有研究的基础上，这些研究已区分出“半人马”（清晰分工）、“赛博格”（人与 AI 步骤紧密交替）和“自我自动化者”（将任务几乎完全交给 AI）等模式。

google\_news · Communications of the ACM - · 12月23日 15:34

**背景**: “半人马”一词源自 Garry Kasparov 于 1998 年推出的“高级国际象棋”（Advanced Chess，也称半人马国际象棋），即一名人类棋手与一个国际象棋引擎搭档；在自由式锦标赛中，这类组合常常优于单独作战的引擎，因为机器负责战术计算，人类则提供战略与判断。后来针对生成式 AI 的研究沿用了这一比喻来描述员工使用大语言模型的实际方式，区分出与 AI 分工的“半人马”和将自身工作与 AI 输出逐步交织的“赛博格”。更晚近的讨论，例如 Andrej Karpathy 对 AI 时代角色的分层框架，将话题推向“分层化”：AI 的采用正在制造不同等级的能力与价值，而非一次均质的转变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://john.onolan.org/centaurs-of-vibe-coding/">Centaurs of vibe coding | John O&#x27;Nolan</a></li>
<li><a href="https://mitsloan.mit.edu/ideas-made-to-matter/3-ways-to-use-ai-are-you-a-cyborg-a-centaur-or-a-self-automator">3 ways to use AI: Are you a cyborg, a centaur, or a self ...</a></li>
<li><a href="https://www.hbs.edu/ris/Publication+Files/26-036_e7d0e59a-904c-49f1-b610-56eb2bdfe6f9.pdf">Working Paper 26-036 Cyborgs, Centaurs and Self- Automators ...</a></li>

</ul>
</details>

**标签**: `#human-AI collaboration`, `#centaur AI`, `#future of work`, `#AI strategy`, `#CACM`

---