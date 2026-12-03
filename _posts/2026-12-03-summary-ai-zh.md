---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03 23:03:21 +0000
lang: zh
report: ai
---

> 从 187 条内容中筛选出 10 条重要资讯。

---

1. [腾讯混元 Hy4 系列单日 Token 用量突破 100 万亿，Hy4flash 输入价格每百万 Token 仅 0.5 元，两款模型均开源](#item-1) ⭐️ 8.0/10
2. [AWS 据报与 Anthropic、OpenAI 合作，推动前沿大模型首次落地企业自有数据中心](#item-2) ⭐️ 7.0/10
3. [Meta 据报拟斥资数百亿美元租用谷歌 TPU](#item-3) ⭐️ 7.0/10
4. [Datasette Charts 插件可根据数据形态自动推荐图表](#item-4) ⭐️ 6.0/10
5. [伯尼·桑德斯称人工智能为“国家紧急状态”，呼吁国会暂停先进 AI 研发](#item-5) ⭐️ 6.0/10
6. [NASA 发布开源 AI 模型，面向航天与癌症研究](#item-6) ⭐️ 6.0/10
7. [中国 AI 模型助发现后量子加密缺陷，全球安全担忧加剧](#item-7) ⭐️ 6.0/10
8. [英国央行发布 2026 年人工智能联盟报告](#item-8) ⭐️ 6.0/10
9. [FERC 首次就能源交易商与大型负荷使用人工智能发布合规指引](#item-9) ⭐️ 6.0/10
10. [报告称俄罗斯宣传已渗入 AI 生成答案](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [腾讯混元 Hy4 系列单日 Token 用量突破 100 万亿，Hy4flash 输入价格每百万 Token 仅 0.5 元，两款模型均开源](https://www.aibase.com/news/32676) ⭐️ 8.0/10

腾讯宣布其混元 Hy4 系列单日 Token 使用量突破 100 万亿，并将 Hy4flash 的输入价格定为每百万 Token 0.5 元。同时，腾讯表示该系列中的两款模型均已开源。 单日 100 万亿 Token 的用量叠加每百万输入 Token 仅 0.5 元的定价，说明中国大模型厂商正在规模和成本两条战线上激烈竞争，这将迫使竞争对手下调 API 价格。开源这两款模型也为开发者提供了可自行部署的替代方案，适用于角色扮演、智能体、长文本处理等高吞吐场景。 据报道，Hy4flash 是一个总参数约 2200 亿的混合专家（MoE）模型，激活参数约 120 亿，这使其推理成本相对其总规模而言较为低廉。第三方追踪站点此前指出，腾讯将 Hy4flash 表述为开放权重发布，但发布时权重文件尚未公开，因此能否自行部署取决于权重是否真正放出。

aibase · AIbase · 12月3日 11:01

**背景**: Token 是大模型读取和生成文本的基本单位，API 通常按 Token 计费，并区分输入（提示词）和输出（补全）两种价格，因此较低的输入价格会直接降低长提示词和检索密集型应用的成本。腾讯混元（Hy）是腾讯研发的大语言模型系列，Hy4 的发布被定位为该系列首次跻身最强开源模型之列。像 Hy4flash 这样的混合专家架构在每个 Token 上只激活部分参数，以较大的总参数量换取更低的推理成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hunyuan.tencent.com/research/hy4">Hy4 正式发布 - hunyuan.tencent.com</a></li>
<li><a href="https://benchlm.ai/models/hy4-flash">Hy 4 flash Benchmarks &amp; Pricing (November 2026) | BenchLM.ai</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tencent_Hy">Tencent Hy - Wikipedia</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source`, `#Tencent Hunyuan`, `#AI pricing`, `#model release`

---

<a id="item-2"></a>
## [AWS 据报与 Anthropic、OpenAI 合作，推动前沿大模型首次落地企业自有数据中心](https://www.aibase.com/news/32691) ⭐️ 7.0/10

据报道，AWS 正与 Anthropic 和 OpenAI 合作，首次允许企业在自有数据中心内运行前沿大模型。该消息目前仅有标题级信息，未披露具体模型版本、可用时间、定价或硬件要求。 银行、医院、政府机构等受监管组织此前因无法将敏感数据送往公有云，实际上被挡在前沿模型之外，而本地部署通道有望打开一个规模可观的新企业市场。这也标志着云竞争格局的明显转变：AWS 不再只通过自家云提供模型，而是把自己定位为把竞争对手的模型交付到客户自有硬件上的渠道。 该说法目前仅来自报道，AWS、Anthropic 和 OpenAI 均未确认，也不清楚交付形式究竟是托管一体机、权重授权，还是类似私有 VPC 的方案。由于前沿模型通常需要大规模 GPU 集群，本地运行很可能意味着客户需承担可观的硬件投入和新的运维负担。

aibase · AIbase · 12月3日 16:01

**背景**: 前沿大模型是能力最强的通用人工智能系统，例如 Anthropic 的 Claude 和 OpenAI 的 GPT 系列，迄今几乎只以云 API 形式提供，包括通过 AWS 自家的 Bedrock 模型市场。许多企业尤其是金融、医疗和公共部门，受数据驻留与数据主权法规约束，把数据送往第三方云既困难又可能违规，因此本地化或自托管 AI 一直是长期被呼吁的能力。以往这类部署实际上只能选择开放权重模型，若封闭的前沿模型能进入客户数据中心，将填补一个关键空白。

**标签**: `#AWS`, `#Anthropic`, `#OpenAI`, `#enterprise AI`, `#on-premise deployment`

---

<a id="item-3"></a>
## [Meta 据报拟斥资数百亿美元租用谷歌 TPU](https://www.aibase.com/news/32688) ⭐️ 7.0/10

据报道，Meta 计划投入数百亿美元租用谷歌的张量处理单元（TPU），并将从名为“Crux AI”的主体开始，以扩大其 AI 算力规模。目前该消息仅停留在标题层面：合同金额、时间表、所涉 TPU 代际，以及 Meta 或谷歌的官方确认均未披露。 若消息属实，这将是 Meta 的一次重要转向——该公司一直是英伟达 GPU 最大的采购方之一，此举也意味着 TPU 正成为前沿规模 AI 工作负载的真正外供替代方案。它还将使谷歌云成为其直接竞争对手的关键基础设施供应商，并可能把数十亿美元的加速器需求从 GPU 生态中分流出去。 该说法尚未得到证实，其中提到的“Crux AI”在公开资料中也查无实据，因此交易对手方的身份和交易结构仍不明朗。由于 TPU 并不作为独立硬件出售，只能通过谷歌云以预留实例或承诺使用折扣的方式获得，如此规模的投入最可能以长期云容量协议的形式落地。

aibase · AIbase · 12月3日 15:01

**背景**: TPU 是谷歌自研的加速芯片，专为加速搜索、相册、翻译等服务背后的神经网络矩阵运算而设计。与英伟达等厂商对外销售、在业界广泛使用的 GPU 不同，TPU 只能以云服务的形式获得：客户需在谷歌云上预留，可采用未来日历模式预留，或通过承诺使用折扣方式购买。正是这种“只租不卖”的模式，使得一笔大规模的 TPU 投入会体现为云服务支出协议，而非芯片采购。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/an-in-depth-look-at-googles-first-tensor-processing-unit-tpu">An in-depth look at Google ’s first Tensor Processing Unit ( TPU )</a></li>
<li><a href="https://cloud.google.com/tpu">Tensor Processing Units (TPUs) | Google Cloud</a></li>
<li><a href="https://docs.cloud.google.com/tpu/docs/about-tpu-reservations">About Cloud TPU reservations | Google Cloud Documentation</a></li>

</ul>
</details>

**标签**: `#Meta`, `#Google TPU`, `#AI infrastructure`, `#cloud computing`, `#semiconductors`

---

<a id="item-4"></a>
## [Datasette Charts 插件可根据数据形态自动推荐图表](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent 系列第二天发布了 Datasette Charts，这是一款新插件，能够根据 Datasette 表或查询结果的数据形态自动推荐合适的图表类型。他还发布了一段视频演示，用 iNaturalist 上的褐鹈鹕目击记录依次展示地图、折线图、柱状图、日历热力图和箱形图。 它省去了用户自行挑选图表类型并进行配置的步骤，让任何浏览基于 SQLite 的 Datasette 实例的人都能直接从数据表跳到有意义的可视化结果。这符合 Datasette 一贯的小型可组合插件模式，使非专业用户也能轻松进行轻量级可视化分析。 根据此前的发布说明，该插件可作用于 Datasette 中的任意数据表或任意 SQL 查询，并使用内置的 D3、Observable Plot 和 topojson-client 定义了多种图表类型。它最早以 0.1a0 的 alpha 版本于 2026 年 11 月 23 日发布，因此仍属早期阶段的软件，其自动推荐的图表可能需要人工调整。

rss · Simon Willison · 12月2日 23:59

**背景**: Datasette 是 Simon Willison 开发的开源工具，它能把一个 SQLite 数据库直接发布成可交互的网站，并附带 JSON API，因此无需编写应用程序就能浏览和分享数据。它的功能通过插件进行扩展，而“Datasette Advent”系列是十二月期间像降临节日历一样每天发布或公布一项内容的系列活动。Datasette Charts 正是这样一个插件，在核心的浏览与查询界面之上增加了可视化能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>
<li><a href="https://simonwillison.net/2026/Nov/23/datasette-charts/">Release: datasette - charts 0.1a0 | Simon Willison’s Weblog</a></li>

</ul>
</details>

**标签**: `#datasette`, `#data-visualization`, `#plugins`, `#open-source-tools`, `#simon-willison`

---

<a id="item-5"></a>
## [伯尼·桑德斯称人工智能为“国家紧急状态”，呼吁国会暂停先进 AI 研发](https://news.google.com/rss/articles/CBMi3AFBVV95cUxQbmphc2NOQkl6d3pYZG5qc0JDV3Z2ZHluTWJfbjJOR1QyM1B3Mm56VV9ranJZTmtyaFktejBpaml3Wlk4QnJ5eEFaQXk1Ri1PanBVU2h3Yjc1TmctRWRNSUQwbnpHNkVCQ1d1b2N3QUE1dWpRaGMyck1kTTUwci1wV29lMWp6enhKWk5KUzZCRGtwMDZRbTUxUkRYamlVUElsdllKMGl3TEQxYThyRnBxblNjREw4UTg4eUtKbUtVc19hWmIwSFFxQzI2Um1LT3B2aTFRSnBoazRiQUh5?oc=5) ⭐️ 6.0/10

12 月 2 日，美国参议员伯尼·桑德斯（独立派，佛蒙特州）在参议院发表讲话，宣布人工智能构成“国家紧急状态”，并敦促国会通过立法，暂停先进人工智能的研发并禁止超级智能。相关言论通过一则附带演讲链接的 Facebook 帖子传播，将该议题界定为需要立即立法行动、而非依赖行业自愿克制的问题。 这次讲话把 AI 安全议题推入美国立法政治的主流视野，在国会仍在争论究竟应当监管 AI 还是优先抢占州级 AI 立法权之际，为“放缓前沿研发”的呼声增添了来自进步派的重要声音。若“暂停并禁止”的框架获得更多支持，可能重塑围绕联邦 AI 立法、算力治理以及美国实验室与中国竞争态势的讨论。 该条目只是一则简短的社交媒体链接，而非演讲全文，因此没有给出具体的法案编号、暂停期限或执行机制；桑德斯是来自佛蒙特州的独立派参议员，并未在相关管辖委员会中担任领导职务，这限制了他推动此类法案的能力。该提议的核心表述——“暂停”先进 AI 与“禁止”超级智能——在现有材料中均未定义，从而在算力门槛、模型能力测试标准以及禁令如何核查等方面留下疑问。

google\_news · Facebook · 12月3日 17:46

**背景**: 超级智能通常指一种假想中的 AI 系统，其在几乎所有认知领域都远超人类，这一概念因哲学家和 AI 安全研究者的讨论而广为人知，被视为长期风险之一。呼吁“暂停”前沿 AI 至少可以追溯到 2023 年那封由数千名研究者和高管签署的公开信，信中要求各实验室暂停训练比 GPT-4 更强大的系统六个月。美国至今仍没有一部全面的联邦 AI 成文法，而近期国会的辩论重点更多集中在是否阻止各州自行制定的 AI 规则，而非安全暂停令。

**标签**: `#AI policy`, `#AI regulation`, `#AI safety`, `#superintelligence`, `#US politics`

---

<a id="item-6"></a>
## [NASA 发布开源 AI 模型，面向航天与癌症研究](https://news.google.com/rss/articles/CBMilwFBVV95cUxPM0t6SjFRdHA5Y3FZaEx1VXpLVF9QZ05kQ2xFb0RweDVZaDlSWXdHdzlnbWdOakJ6NkJxMnhrQTg4RGFoemlBTHdMeng3LTR0MG9kZ0E3N2xGTjdpZi1kSmpOMGxxMkF0SXJwNlVfVUNNZ29qQWFDTlZMRHFkalpmekM0cTBxU0hsOFl5Zl9fS05DZlFCNFFj?oc=5) ⭐️ 6.0/10

据 ExecutiveGov 报道，NASA 公开推出了一款开源人工智能模型，计划同时用于航天飞行任务与癌症研究。该发布将这一模型定位为面向公众开放、可复用的 AI 资源，而非仅供内部使用的工具。 由大型联邦机构发布开源模型，可以降低外部研究人员和开发者基于政府资助的 AI 成果开展工作的门槛，有望同时推动航天系统工程与生物医学研究的进展。这也契合了公共机构公开模型与数据集、以促进透明度和外部合作的更广泛趋势。 目前可获得的内容仅停留在标题层面的公告，因此该模型的架构、参数规模、训练数据、许可条款和基准测试表现等具体信息均未在来源材料中披露。因此，尚不清楚该模型是如何适配航天与癌症研究这两个差异巨大的领域的。

google\_news · ExecutiveGov · 12月3日 21:34

**背景**: NASA 长期以来通过其软件目录以开源许可证发布软件，美国联邦机构也越来越倾向于公开模型、代码和数据集，以鼓励外部研究者复用。如今 AI 已广泛应用于图像分析、自主决策和任务规划等航天运营环节，而生物医学研究者则将机器学习模型用于肿瘤检测、药物发现等问题。一款横跨这两个领域的模型，意味着其侧重通用型架构，以便针对差异极大的科学任务进行微调。

**标签**: `#NASA`, `#open-source AI`, `#spaceflight`, `#cancer research`, `#healthcare AI`

---

<a id="item-7"></a>
## [中国 AI 模型助发现后量子加密缺陷，全球安全担忧加剧](https://news.google.com/rss/articles/CBMiwwFBVV95cUxORjc0MmRaTGdnTW1LTDVHWWxvQUdxcml5Q1lUV25RV19PMnF4aHdxZ1dpbXFpQTNvMGYxOHhBeFAyYjlfU3d0ZnZIY1poR0JDSmE3dFV3b1BMY1g4ZzdET1VGMGVURzE2XzdMN21ENDJJbkhQV3I1b2NhcWk4SnY3V053RW1HRURVNDhuTElRVUk0b0Z1Wms3Tzh5Q3RqZXdnN244T1I0OVRoeHBJUjN2MFhNVGFzRFFnLTFZOFdSYlFQLXc?oc=5) ⭐️ 6.0/10

路透社报道称，中国的人工智能模型帮助研究人员在用于抵御未来计算攻击、保护数字信息的技术中发现了数十个安全缺陷。该报道将这些发现置于全球对 AI 驱动网络安全以及中国在该领域能力不断增强的担忧背景之下。 受影响的技术与后量子密码学相关，各国政府和企业正开始将其标准化并部署，以保护数据免受未来量子计算机的威胁。如果 AI 能够加速发现这些方案中的缺陷，既可能加快安全审查，也可能削弱人们对仍处于迁移过程中的系统的信心。 这里可获取的路透社条目仅为标题和链接，并未提及所涉中国模型、研究人员或具体受影响算法的名称，因此无法仅凭现有材料独立核实其技术严重性。关于 AI 辅助密码分析的评论强调，可信的结论应辅以针对缩减轮次目标的可用演示或机器可验证的证明，而不能仅凭标题式结果。

google\_news · Reuters · 12月3日 17:02

**背景**: 后量子密码学是指为抵御未来量子计算机攻击而设计的算法，因为量子计算机预计会威胁 RSA 和 ECC 等广泛使用的公钥方案。标准机构和行业组织一直在遴选和部署后量子算法，使其实现方式受到严格的安全审视。AI 和大语言模型正越来越多地用于安全研究，以扫描代码并发现密码逻辑缺陷；例如，CryptoScope 就是一个由大语言模型驱动的自动化密码漏洞检测框架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/legal/litigation/chinese-ai-models-help-find-encryption-flaws-global-security-fears-mount-2026-12-03/">Chinese AI models help find encryption flaws as global ...</a></li>
<li><a href="https://postquantum.com/security-pqc/ai-cryptanalysis-hawk-aes/">AI Broke a NIST Candidate. Not Your Encryption</a></li>
<li><a href="https://arxiv.org/html/2508.11599">CryptoScope: Utilizing Large Language Models for Automated ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#encryption`, `#cryptanalysis`, `#China`

---

<a id="item-8"></a>
## [英国央行发布 2026 年人工智能联盟报告](https://news.google.com/rss/articles/CBMilAFBVV95cUxPOWFJM013TnR0YnZ6SVNWTWtRR0lSX1JIYmRRMUFUQ2I4Unp1aHZnQnoydGNMekQwemhJQXVBQVE5c3RHN1ZTa3M2eXc0cEQ0Z0VraWtQWUg5ZmpnQTQ2XzFiUC1kNE1fZjJOd3c2QVlLLVFXQVE0VTdLTFJZaFNmZ016QnMybzV4VUhPNU0tVjduQUxy?oc=5) ⭐️ 6.0/10

根据英国央行发布的链接，英国央行已发布《2026 年人工智能联盟报告》，但现有条目未提供报告的具体发现或细节。 由于英国央行是英国的中央银行，其人工智能联盟工作可能会影响金融监管机构和银行如何应对 AI 治理、模型风险和运营韧性。 该条目仅包含报告标题和英国央行页面链接，并未披露报告的适用范围、建议、参与机构或 2026 年之外的具体发布日期。

google\_news · Bank of England · 12月3日 10:49

**背景**: 英国央行是英国的中央银行，负责货币和金融稳定。随着银行业加快采用人工智能，监管机构正更加关注治理、透明度、算法偏见和网络风险。行业评论指出，银行业的 AI 治理往往落后于采用速度，因此央行的指导和各联盟报告对金融机构具有相关性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bankofengland.co.uk/">Home | Bank of England – the UK&#x27;s central bank</a></li>
<li><a href="https://www.linkedin.com/posts/gdbcfe_gdbwrites-bankingrisk-financialcrime-activity-7467739065803706368-97al">AI Governance Lags Behind Adoption in Banking | LinkedIn</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#financial regulation`, `#central banking`, `#AI governance`, `#Bank of England`

---

<a id="item-9"></a>
## [FERC 首次就能源交易商与大型负荷使用人工智能发布合规指引](https://news.google.com/rss/articles/CBMikwJBVV95cUxObDhndDNzN2ZCZmFOV1ZGRDU1YlV4X1J2OE5IRVJqNnozLXpWQS1VdnZzMjg4OGxmN2VtczBJSTdvVlFMbjBneUE5VEh1MTV3NVdMMVdvVVZvTElEOFZ6a3JPVDhDSmZoX21tVEt2dkxQcDNPN0NRTFRpLXFUaW1uSmVnNXAzeGpGVlBhdk9ycHN4U1l1RFc2Y1FlMWNETUZWWjNHcEdsWGdzeE82Z0pQNUdmQndtNERPamZ4YUxBaVYzMklsM3pjRTliUDdGcDhVUmxpeWNvcHBCcE80ZTd3Y3RWMnJaLUoxZjJOcXJiSW93VXRSQko0VmQ0alFnX2FSTFNYbDlEbFRWdWdJeExjTml5WQ?oc=5) ⭐️ 6.0/10

FERC 执法办公室发布了其首份合规指引，针对市场参与者如何在能源交易中使用人工智能，以及数据中心等大型负荷应如何参与电力市场，该指引作为 2016 年《有效能源交易合规实践工作人员白皮书》的新增附录发布。 这标志着人工智能与能源市场交汇处的一座监管里程碑，表明联邦执法部门今后将审查算法和 AI 驱动的交易行为，以及吉瓦级算力负荷进入市场的方式，而不再将其视为未被规范的灰色地带。 该指引以合规建议而非具有约束力的规则制定形式呈现，并与执法部门涵盖调查、分析与监控司问询及正在进行的诉讼的 2026 财年报告相配套；相关企业应预期监管方将加强对交易算法的数据分析式监控，并对大型负荷参与市场及成本分摊提出更明确的预期。

google\_news · Legal 500 · 12月3日 22:38

**背景**: FERC（美国联邦能源监管委员会）负责监管美国的批发电力和天然气市场，其执法办公室负责调查市场操纵与合规失范行为。在批发电力市场中，“大型负荷”通常指单一客户的需求足够大，需要进行独立的并网研究或适用专门电价——例如 ERCOT 将该术语用于需求达 75 兆瓦及以上的客户，而这越来越多地指向 AI 数据中心和超级计算园区。随着这类算力负荷增长、交易商采用机器学习模型，监管机构面对的是缺乏先例的问题，因而促成了这份首份正式指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bakerbotts.com/thought-leadership/publications/2026/november/for-the-first-time-ferc-provides-compliance-guidance-on-the-use-of-artificial-intelligence">For the First Time, FERC Provides Compliance Guidance on the ...</a></li>
<li><a href="https://energyinfrastructurepulse.sidley.com/2026/11/23/ferc-enforcement-publishes-an-update-to-guidance-on-effective-energy-trading-compliance-practices/">FERC Enforcement Publishes an Update to Guidance on Effective ...</a></li>
<li><a href="https://iamtpolicy.org/learn/glossary/large-load/">Large load – Institute for American Manufacturing &amp; Technology</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#energy markets`, `#compliance`, `#policy`, `#AI governance`

---

<a id="item-10"></a>
## [报告称俄罗斯宣传已渗入 AI 生成答案](https://news.google.com/rss/articles/CBMi5AFBVV95cUxQajRrU0l1VENqTnhXd3N5WEtSenNSSXU2SWdDOUdwbzh2RjhVcVFlUUFuTkRCOGJsaW8xa3gxQkYycHA2ZEtiWk42NU5reUt6SmJ6cG5NX2wzT3ZHZzVtdVVLZVNDTGs0d0QwTnd2cmMxSVFhZlFHcndybjFzeXI4SURqb01zTUg3ZU15Tm5LdDA3UmoxLUJXUy1xNno1UnNuLXF6WUhxRkNoM1QwVjV4LXlYbk84TkljMU9YQl9MZDlETGJXN3M0aDhlbFBiR2JlRkZjNnd5OEpQbk9YYmttTTB6dHQ?oc=5) ⭐️ 6.0/10

Defence24.com 的一篇报道认为，俄罗斯无需接管或直接控制人工智能，因为其宣传叙事已经出现在 AI 生成的答案中。文章将此视为信息完整性问题，而非假设中的模型接管。 如果 AI 助手以看似中立的答案重复国家宣传，用户可能在大范围内吸收被操纵的叙事而不自知，从而削弱对 AI 系统和网络信息的信任。这会影响模型开发者、平台运营者、研究人员以及任何依赖大语言模型输出获取新闻或分析的人。 现有摘录属于新闻报道式分析，没有点名具体模型、量化此类答案出现的频率，也没有描述具体的投毒手法。因此它更像是对一种可能污染路径的警示，而非可复现的技术发现。

google\_news · Defence24.com · 12月3日 17:00

**背景**: 大语言模型从海量文本语料中学习统计模式，因此训练数据或网络来源中的偏见、虚假或宣传性材料可能影响其输出。安全研究者将蓄意操纵训练数据称为“数据投毒”；已有研究表明，即使是医疗领域的大语言模型也可能被高质量虚假内容引导，系统性综述也记录了对投毒攻击日益增长的担忧。另有关于政治偏见的研究建立了评估框架，用于检验模型是否偏向特定意识形态立场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41591-024-03445-1">Medical large language models are vulnerable to data ... - Nature</a></li>
<li><a href="https://arxiv.org/pdf/2506.06518">A Systematic Review of Poisoning Attacks Against Large ...</a></li>
<li><a href="https://www.rivista.ai/wp-content/uploads/2025/03/Propaganda-Tech-Report.pdf">Propaganda: A Framework for Political Bias Analysis and ...</a></li>

</ul>
</details>

**标签**: `#AI misinformation`, `#LLM security`, `#information warfare`, `#propaganda`, `#AI ethics`

---