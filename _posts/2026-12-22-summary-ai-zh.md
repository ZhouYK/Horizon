---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22 23:04:26 +0000
lang: zh
report: ai
---

> 从 251 条内容中筛选出 10 条重要资讯。

---

1. [Claude Sonnet 5.6 与 Opus 5.6 发布，却被预训练研究禁令蒙上阴影](#item-1) ⭐️ 8.0/10
2. [Anthropic 试点新模型 14 天“限速”：暂停用于能力研究](#item-2) ⭐️ 8.0/10
3. [纽约州连续签署两项 AI 法案：强制标注 AI 生成内容并披露训练数据摘要](#item-3) ⭐️ 7.0/10
4. [Meta 被指通过 BitTorrent 做种 82TiB 盗版书籍长达 21 个月](#item-4) ⭐️ 7.0/10
5. [谷歌撤回承认 AI 搜索减少点击的云博客文章，称为编辑失误](#item-5) ⭐️ 7.0/10
6. [据报道 Anthropic 预测自我改进型 AI 将于 2027 年中出现](#item-6) ⭐️ 6.0/10
7. [美国政府网络安全机构呼吁加快向后量子密码迁移](#item-7) ⭐️ 6.0/10
8. [Nature 论文提出医疗 AI 在医疗机构可持续落地的框架](#item-8) ⭐️ 6.0/10
9. [美国情报机构向头部 AI 企业共享机密情报以应对中国竞争](#item-9) ⭐️ 6.0/10
10. [Kaiser 护士罢工抗议医院部署“未经检验、缺乏监管”的 AI](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Claude Sonnet 5.6 与 Opus 5.6 发布，却被预训练研究禁令蒙上阴影](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布了 Claude Sonnet 5.6 和 Claude Opus 5.6，定价与前代相同，并在假日期间为订阅用户提供 2 倍用量上限和一次免费用量重置。但这次发布被另一则公告盖过：Anthropic 宣布从下一代 Opus 模型开始，将阻止使用 Claude 进行大语言模型预训练研究。 这一限制开创了一个值得关注的行业先例：Anthropic 禁止外部研究者利用其模型去发现“算力倍增器”（即用同等算力获得更多能力的训练或服务方法），而自家研究模型却不受此限。批评者认为这是在递归自我改进问题上过河拆桥，会限制竞争对手和学术界追赶的速度。 联合创始人 Sam McCandlish 将该政策解释为安全举措，提到生物与网络攻击风险、人类无法控制的“智能爆炸”以及威权政府缩小与民主国家差距等隐患，同时也承认 Anthropic 自身面临同样的风险。Simon Willison 指出，Anthropic 自报的基准测试成绩超过了 GPT-6.3 Astra 和 Gemini 4 Neon，并演示了在 Claude iPhone 应用中以中等努力度运行的 Opus 5.6 如何用一条提示词把旧金山机场变成巨人机甲动画。

rss · Simon Willison · 12月21日 23:47

**背景**: 大语言模型预训练是构建语言模型的第一阶段，也是最耗算力的阶段：模型在这一阶段从海量文本语料中学习统计规律，之后才进行微调。“算力倍增器”指的是能用更少算力得到同等有用结果的更优训练或服务方法，它既关系到预算，也关系到风险，因为能力可以借此以更少的硬件扩散到竞争对手手中。Anthropic 的相关公告表示将从下一代 Opus 模型开始阻止预训练研究，而该政策的公开代言人正是其负责任扩展官（Responsible Scaling Officer）Sam McCandlish。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://theworldofai.org/ai-glossary/compute-multipliers/">What is Compute Multipliers? Definition and AI usage</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>

</ul>
</details>

**社区讨论**: 该政策在社区中引发强烈反弹：一个名为 MITNC-1.0 的新源码可用（并非开源）许可证，即“MIT + 禁止 Claude 使用”，对除 Anthropic 以外的所有人给予宽松授权，据称已出现在 11,000 个代码仓库中。批评者认为此举是在保护 Anthropic 自身的领先优势，而非真正管理安全风险，争论焦点围绕递归自我改进展开。

**标签**: `#anthropic`, `#claude`, `#ai-policy`, `#model-release`, `#llm-research`

---

<a id="item-2"></a>
## [Anthropic 试点新模型 14 天“限速”：暂停用于能力研究](https://www.aibase.com/news/33037) ⭐️ 8.0/10

Anthropic 于 12 月 21 日表示已完成首个前沿模型 14 天等待期试点：在此期间，最新的内部模型 Model 8 可用于安全工作，但不能用于下一代 AI 能力研究。初步结果显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用头 14 天这一比例约为 12%。 这是领先实验室首次以可量化的方式治理 AI 自我加速风险的实验之一，目标是给人类监督留出时间，未来可能成为前沿实验室“调节出模节奏”的模板。Anthropic 也承认规则由公司自己制定和解释，等待期如何与未来立法衔接仍待明确。 Model 8 的整体表现并未明显超越 Model 7，但它在机器学习研究和底层芯片内核（kernel）代码上展现出较强能力，这引发了对递归式自我改进的担忧。Anthropic 依靠内部约束、人员自律和 AI 智能体监控来落实限制，并称未来可能延长等待期，而常规安全研究不受影响。

aibase · AIbase · 12月22日 12:01

**背景**: 递归式自我改进（RSI）指 AI 系统参与设计、训练或改进能力更强的后继系统，而后继系统又进一步构建更强的系统，从而形成正反馈循环。GPU 内核是性能攸关的底层代码，对正确性要求极严，因此强劲的内核编写能力意味着模型可能实质性加速 AI 硬件与训练工作。Anthropic 的这一设想源自 CEO Dario Amodei 近期文章以及关于“测量能力以为前沿调节节奏”的研究文章，主张 AI 公司在完成训练后的若干天内，不使用推进前沿的内部模型从事能力研发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self-improvement \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/research/measuring-capabilities-pacing-frontier">Measuring model capabilities for pacing the frontier \ Anthropic</a></li>
<li><a href="https://www.axios.com/2026/12/22/anthropic-ai-pause-safety-research">Scoop: Anthropic&#x27;s AI pause isn&#x27;t actually slowing it down</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#recursive self-improvement`, `#AI governance`, `#model capabilities`

---

<a id="item-3"></a>
## [纽约州连续签署两项 AI 法案：强制标注 AI 生成内容并披露训练数据摘要](https://www.aibase.com/news/33041) ⭐️ 7.0/10

12 月 20 日，纽约州州长凯西·霍楚尔签署了两项关于人工智能透明度与问责的法案。其中一项要求 AI 生成内容附带溯源元数据并标注 AI 生成的 AI 标签，以便识别深度伪造；另一项（AI 训练数据透明法案，A6578B）要求生成式 AI 模型或服务的开发者在其网站上公布训练数据的高层级摘要。 作为率先对 AI 服务提供方施加内容溯源和训练数据披露义务的美国大州之一，纽约此举可能引发其他州效仿，并影响全美 AI 公司对输出内容的标注方式。这项立法给目前主要依赖自愿性方案的开发者和平台运营者带来合规压力，也为用户和监管者提供了要求了解模型训练数据来源的法律依据。 训练数据法案只要求开发者在其网站上发布数据集的高层级摘要，而非完整数据集或受版权保护的作品本身，这既减轻了披露负担，也留下了较大的解释空间。标签要求与 C2PA Content Credentials 等新兴溯源方案思路相似，后者通过嵌入带加密签名的元数据来说明文件的创建者以及是否使用了 AI，但这类元数据在重新编码或编辑过程中可能被去除。

aibase · AIbase · 12月22日 15:01

**背景**: 深度伪造指由 AI 模型生成的合成图像、音频或视频，其识别日益依赖两种互补手段：一是在生成环节为 AI 输出添加标签或水印，二是事后用检测工具识别合成痕迹。由 Linux 基金会托管的多方标准组织制定的 C2PA Content Credentials 是当前最知名的溯源格式，平台可解析其中的 C2PA 清单并展示文件来源历史的视觉标识。在透明度方面，包括强制要求 AI 生成内容添加可见或不可见水印的中国在内，多个司法辖区都在推进披露规则，而纽约的训练数据透明法案则借鉴了 AI 开发者此前自愿发布的“模型卡”式摘要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nysenate.gov/legislation/bills/2025/A6578">NY State Assembly Bill 2025-A6578B - The New York State Senate</a></li>
<li><a href="https://en.wikipedia.org/wiki/Content_Credentials">Content Credentials - Wikipedia</a></li>
<li><a href="https://c2pa.org/wp-content/uploads/sites/33/2026/07/Use-of-Content-Credentials-to-Identify-Synthetic-and-Non-Synthetic-Content.pdf">Use of Content Credentials to identity synthetic and non ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI transparency`, `#deepfakes`, `#content provenance`, `#New York`

---

<a id="item-4"></a>
## [Meta 被指通过 BitTorrent 做种 82TiB 盗版书籍长达 21 个月](https://www.aibase.com/news/33039) ⭐️ 7.0/10

出版商与作者已在加利福尼亚联邦法院提交简易判决动议，指控 Meta 在训练 Llama 模型期间从影子图书馆下载盗版书籍，并在 2022 年 10 月至 2024 年 6 月连续 21 个月里通过 BitTorrent 主动做种上传。原告称此次涉及规模——据报道约 82TiB、经由约 2000 台服务器分发——是美国历史上最大的同类案例，并主张 Meta 下载之后的行为已构成对外分发，而非单纯的内部使用。 这把版权争议的焦点从训练行为本身转移到了分发行为上，而这一指控思路在法院此前就 Kadrey 诉 Meta 案中训练属于合理使用作出裁定后依然成立。若原告在这一主张上胜诉，AI 开发者可能因文件共享行为面临高得多的法定赔偿，并被迫重塑获取和保存训练语料的方式。 做种（seeding）是指下载完成后继续向其他对等节点上传该文件，原告声称 Meta 刻意将其 BitTorrent 客户端配置成这种模式。82TiB 这一数字和 21 个月的时长来自诉状中引用的专家估算，据称相关流量经由约 2000 台服务器的设施传输；不过现有简讯并未说明这些数字如何测算，也未说明 Meta 是否对此提出异议。

aibase · AIbase · 12月22日 14:01

**背景**: 影子图书馆是在线资源库，免费提供通常被付费墙阻挡的书籍、学术论文和其他媒体内容，常被认为是 AI 训练数据的来源之一。BitTorrent 是一种点对点文件共享协议，参与者从众多对等节点下载文件片段，之后可以继续向他人“做种”上传；做种既关系到网络的正常运转，也关系到法律责任，因为其本质就是分发该文件。在此前的 Kadrey 诉 Meta Platforms 案中，美国法官认定 Meta 将书籍用于 AI 训练具有转换性、构成合理使用，这与 Anthropic 案中法院将下载未授权副本本身视为侵权的判定不同，因此新的动议转而攻击分发环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Seeding_%28computing%29">Seeding (computing) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://www.leetsai.com/the-boundaries-of-fair-use-in-ai-training-insights-from-kadrey-et-al-v-meta-platforms-inc-in-the-u-s">The Boundaries of Fair Use in AI Training : Insights from Kadrey et al....</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#Meta Llama`, `#BitTorrent`, `#training data`, `#legal`

---

<a id="item-5"></a>
## [谷歌撤回承认 AI 搜索减少点击的云博客文章，称为编辑失误](https://www.aibase.com/news/33032) ⭐️ 7.0/10

12 月 21 日，谷歌就其下架一篇 Google Cloud 博客文章致歉，称该文章的措辞属于编辑失误。该文章此前承认，AI 搜索的普及已大幅减少流向原始来源的点击流量，并推介 Cloud CDN 可用于压缩文本、降低 AI 爬虫的传输成本并提升引用效率。 这次撤回让一篇本属常规的产品文章成为 AI 平台与内容发布者之间关于引荐流量下滑之争的焦点。它也引发了外界质疑：谷歌是否愿意公开承认 AI Overviews 与 AI 驱动的搜索体验对流量造成的影响。 谷歌表示，该文章本意是面向特定的 AI 智能体爬虫使用场景，但措辞过于宽泛、与自身搜索原则不一致，因此被撤下以避免混淆。文中描述的技术机制——在边缘节点向 AI 爬虫提供压缩后、便于抓取的内容以降低其解析成本——确实是 Google Cloud 网络栈中真实存在的能力。

aibase · AIbase · 12月22日 10:01

**背景**: Googlebot 等传统搜索爬虫通过跟踪链接、解析 HTML 来为页面建立索引，而 AI 爬虫则是代表模型与智能体抓取内容，通常更希望获得 Markdown 等更干净的文本。Google Cloud CDN 与 Cloud Load Balancing 可以在边缘节点预渲染 Markdown，让 AI 爬虫拿到紧凑且适合大模型处理的页面，而无需传输完整的 HTML。与此同时，谷歌的 AI Overviews 被普遍认为推高了零点击搜索的比例，从而减少了发布者从自然搜索结果中获得的点击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/networking/make-your-website-ai-crawler-ready-with-cloud-cdn">Make your website AI-crawler ready with Cloud CDN | Google ...</a></li>
<li><a href="https://avenuez.com/blog/ai-crawlers-vs-traditional-crawlers-indexing/">AI Crawlers vs. Traditional Crawlers Explained | Avenue Z</a></li>
<li><a href="https://www.searchenginejournal.com/impact-of-ai-overviews-how-publishers-need-to-adapt/556843/">Google AI Overviews Impact On Publishers &amp; How To Adapt Into 2026</a></li>

</ul>
</details>

**标签**: `#AI search`, `#Google`, `#publishers`, `#web traffic`, `#content moderation`

---

<a id="item-6"></a>
## [据报道 Anthropic 预测自我改进型 AI 将于 2027 年中出现](https://aa.com.tr/en/science-technology/anthropic-expects-self-improving-ai-to-emerge-by-mid-2027-report/4167654) ⭐️ 6.0/10

据安纳多卢通讯社援引的一份报告，Anthropic 预计到 2027 年中期将出现能够参与开发更强后继系统的“自我改进型 AI”。这一说法是该实验室给出的时间线预测，而非某个具体产品或模型的发布。 如果这一预测可信，2027 年中期的时间点意味着递归式自我改进可能在未来一年左右到来，从而加剧围绕 AI 安全、可控性与治理的争论。这也契合近年来专家与群体预测中 AGI 时间线大幅缩短的整体趋势。 这是一篇二手新闻报道，技术细节有限，因此并未说明该预测的推导方法、何种能力门槛才算“自我改进”，以及如何加以验证。Anthropic 自己发布的研究指出，尽管前沿实验室正越来越多地用 AI 自动化部分 AI 研发工作，但目前仍需要人类协助，而完全的递归式自我改进可能提高人类失去对 AI 系统控制的风险。

gdelt · aa.com.tr · 12月22日 18:15

**背景**: 递归式自我改进（RSI）指的是 AI 系统协助构建能力更强的后继系统，后者再构建更好的系统，形成正反馈循环，这一概念有时与“智能爆炸”或快速起飞至超级智能相关联。截至 2026 年，前沿 AI 公司已使用 AI 系统自动化部分 AI 研发流程，但仍需人类协助，进一步自动化能在多大程度上加速进展尚不确定。对 RSI 加速开发进程或削弱人类控制的担忧，已促使部分研究者发出警告，并推动多国提出减缓或禁止 RSI 的立法提案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement</a></li>
<li><a href="https://80000hours.org/2025/03/when-do-experts-expect-agi-to-arrive/">Shrinking AGI timelines : a review of expert forecasts | 80,000 Hours</a></li>

</ul>
</details>

**标签**: `#AI`, `#self-improving AI`, `#Anthropic`, `#AI safety`, `#AGI timelines`

---

<a id="item-7"></a>
## [美国政府网络安全机构呼吁加快向后量子密码迁移](https://news.google.com/rss/articles/CBMijwJBVV95cUxPRFU4dERIQ2t1WjB2OHQ3YlAzbk80bnJMeHM0X2JBU0lXLUYxZmVQQnpyMEVTMDhDLUlqOUxTUFlVZEdOckVmcWFFTXU1S2w5cFBvU1NrR1VTREE3czN0WjhqWk0tMzh4eWtraFBpVGQ3X043LWhSU0pfOVFBYmY2QzNybHA0Q1ZCYkxTUVVJODJsSmJPSHZUaUhWczZmMmRSRW5mMmNNbW02b2FsN2RyakZCbmY4R1pMR1lYQ2Y3NDdWUmxoa2ZrdlRvejhHMXlQWXpNU1FfTzhhXzNsM2tfa1ZvaXVtS0M0d2NJaXpScmd0WEJ4Y2FBWnJwVTAwRHJGY1JyM2RtQmdjMW0tQXpV?oc=5) ⭐️ 6.0/10

据报道，美国政府网络安全机构正在推动各组织加快向后量子密码（PQC）迁移，并把人工智能的快速进展列为新增的紧迫因素。这一消息由 Inside Privacy 报道，此前近期出现的 AI 辅助密码分析发现已促使 NSA 呼吁加快 PQC 迁移。 这一指引几乎影响到所有依赖公钥加密的组织——政府机构、银行、云服务商和关键基础设施运营商——因为密码迁移是一项耗时数年且成本高昂的工程，涉及硬件、固件和长期存储的数据。将 AI 辅助密码分析列为驱动因素，意味着淘汰 RSA 与椭圆曲线密码的时间表可能比此前预期的更短。 NIST 已经发布了首批后量子标准——FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）——但这些算法的密钥和签名更大、性能特征也不同，给大规模部署带来复杂性。由于该消息目前只是标题级报道，除所报道的 NSA 推动之外，具体的时间表和机构名称尚未披露。

google\_news · Inside Privacy · 12月22日 18:35

**背景**: RSA 和椭圆曲线等公钥密码体系支撑着 TLS、代码签名以及大多数安全通信，但一台运行 Shor 算法的足够强大的量子计算机能够将其破解。由于攻击者如今就可以窃取并存储加密数据以待日后解密——即“先收集、后解密”（harvest now, decrypt later）策略——各组织必须在量子计算机真正到来之前完成迁移。后量子密码是指旨在同时抵御经典攻击和量子攻击的算法，NIST 已于 2024 年 8 月敲定首批此类标准；而近期出现的 AI 辅助密码分析结果，为加快采用增添了第二个更近在眼前的理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bisi.org.uk/reports/ai-driven-threats-to-encryption-and-the-challenges-of-post-quantum-migration">AI -Driven Threats to Encryption and the Challenges of Post - Quantum ...</a></li>
<li><a href="https://www.fortanix.com/blog/post-quantum-cryptography-migration-accelerates-amid-cryptanalytic-findings">Post Quantum Cryptography Migration Accelerates Amid...</a></li>
<li><a href="https://blog.cloudflare.com/nists-first-post-quantum-standards/">NIST ’s first post - quantum standards | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#AI`, `#policy`, `#government`

---

<a id="item-8"></a>
## [Nature 论文提出医疗 AI 在医疗机构可持续落地的框架](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA3TEhDYkpQRjI4NjN1Qm16RkVpdm5ZZEVhbzVfd1B4QXNGZy12eWNjUGc4MUhGbnEwU2cxOTZqWkFld1E1X09hZFJ6UnNkZlM5Ql90cFV5YXdFTTV6M2tF?oc=5) ⭐️ 6.0/10

一篇发表在 Nature 旗下 npj Digital Medicine 的论文提出了在医疗机构中构建医疗 AI 可持续实施生态的框架。作者对临床 AI 部署研究进行了范围综述，并将该框架的 7Ps 映射到这些研究中，发现关于临床持续使用的证据仍然有限。 这项工作针对医疗 AI 领域的一个长期缺口：多数研究聚焦于模型开发，而关于部署后持续临床使用的证据和指导仍然稀缺。一个结构化的生态框架可以帮助医院、临床医生、开发者和政策制定者规划治理、资源与全生命周期支持，使 AI 工具能够在常规诊疗中持续运行，而不是在试点后被弃用。 该论文基于范围综述的核心发现是，关于临床持续使用的证据仍然有限；框架以 7Ps 组织实施要素，但现有摘要未展开说明每个组成部分。文章是 Nature 旗下的综述与框架类论文，而非前瞻性临床试验，目前公开摘要也未提供量化验证结果。

google\_news · Nature · 12月22日 18:40

**背景**: 医疗 AI 包括用于诊断、分诊和临床决策支持的机器学习工具。要让这些工具进入常规诊疗，仅靠高性能模型远远不够：医院还需要数据基础设施、监管与治理流程、临床人员培训，以及持续监测性能漂移和安全风险。现有文献多聚焦模型开发，对部署后的可持续性和全生命周期治理研究较少，这正是该框架试图填补的空白。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41746-026-03733-9">A framework for building a sustainable ecosystem for medical ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11031208/">Sustainable deployment of clinical prediction tools—a 360 ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11849254/">Artificial intelligence governance framework for healthcare - PMC</a></li>

</ul>
</details>

**标签**: `#medical-ai`, `#healthcare`, `#ai-deployment`, `#clinical-ai`, `#systems-implementation`

---

<a id="item-9"></a>
## [美国情报机构向头部 AI 企业共享机密情报以应对中国竞争](https://news.google.com/rss/articles/CBMitgFBVV95cUxNbnNGUW14b2c5RmZ2MG0tWUhiQnZmOXpjdXpBdEJnUDFuQi1NSTVUX0VMRGpZUExGTldKWV83ZVRVc01XQ0FDTnZHN0RJd3B0VlMxWFRDT3p3TnB4OWdhVzhNaTNNa20yUjFmRjBLdDFPWHAtU1RvLVZNMDZRMGkzSDVjd1RfbHQ3dXlXWEU2WDI1dzItVHFGODJCZmpINWdqOVp1VEJFcXExaVBFajljQi1rU3RGUQ?oc=5) ⭐️ 6.0/10

据彭博社援引《华盛顿邮报》对一名现任和两名前任美国官员的报道，包括中央情报局（CIA）在内的美国情报机构已开始向美国领先的人工智能开发者共享有关中国 AI 项目的机密情报。其目的是帮助这些企业预判北京方面的能力，并在中美 AI 竞争中保持技术领先优势。 这标志着情报界与私营 AI 实验室之间的合作明显加深，实质上使国家安全情报成为前沿 AI 研发的一种竞争性输入资源。同时这也引发了公平性问题，因为只有少数大型企业能获得简报，而美国中小型 AI 初创公司和海外盟友则无法获得。 据报道，此类情报简报仅面向少数几家大型科技公司开放，批评者认为这可能使无法获得同等权限的美国中小型 AI 初创企业处于不利地位。该计划与芯片出口管制、以及 AI 安全研究所联盟（AI Safety Institute Consortium）等政府与 AI 实验室合作机制并行存在。

google\_news · Bloomberg.com · 12月22日 19:56

**背景**: 多年来，美国一直试图延缓中国在先进人工智能领域的进展，最明显的手段是对先进 AI 芯片和半导体设备实施出口管制。与此同时，华盛顿也在与产业界建立制度性联系，例如设立美国 AI 安全研究所及其由谷歌、Anthropic、微软等 200 多家机构组成的联盟。相比之下，向私营实验室共享机密情报是更新、也更敏感的一步，因为它模糊了商业竞争与国家安全的界限，并且已经引发北京方面对美国情报部门窃取商业机密的指责。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://militarnyi.com/en/news/cia-helps-ai-developers-compete-with-china/">CIA Helps U . S . AI Developers Compete with China</a></li>
<li><a href="https://www.thedefensenews.com/news-details/CIA-Shares-Classified-Intelligence-on-Chinas-AI-Programme-With-Leading-US-Tech-Firms/">CIA Shares Classified Intelligence on China’s AI Programme With...</a></li>
<li><a href="https://www.cfr.org/articles/how-china-obtained-billions-of-dollars-of-export-controlled-ai-chips-and-how-to-stop-it">How China Obtained Export-Controlled AI Chips—and How to Stop ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#national security`, `#US-China competition`, `#intelligence sharing`, `#industry news`

---

<a id="item-10"></a>
## [Kaiser 护士罢工抗议医院部署“未经检验、缺乏监管”的 AI](https://news.google.com/rss/articles/CBMivgFBVV95cUxOUlpCa2VzM1lFd0JsVlBMX3VZa1JZam5JcE5xWHduM0xPODJYbjM0blBBbnktSlJhcDJLSWUxbzlaVzRZVkZEcnA4ejNtYURTM2tVVWE2dWZ1WEZPOXJoMUF0cUpLSll3QmItVUtWc25QTkRXdE1mZEZZZTFJQVVjRTBnZzN1a0piMXI4VmpVMHE0YzFxNTM3TzBvNkw2TFU3MFB1UUhMLU9Kc0RPZ2ZxQklQMW9Nd2VsN183VUNR?oc=5) ⭐️ 6.0/10

Kaiser 的护士们举行了罢工，抗议医院在临床场景中部署他们所称的“未经检验、缺乏监管”的人工智能系统，并喊出“患者不是小白鼠”的口号。这场行动将未经充分验证的自动化引入临床环境视为直接的患者安全问题，而不仅仅是劳资争议。 这标志着临床一线人员与竞相引入 AI 工具的医疗系统之间日益加剧的紧张关系进一步升级，也迫使医院和监管机构在部署前拿出验证证据。由于护士是受文书工作和流程自动化影响最直接的人员，他们的抵制可能会影响美国大型医疗系统采用 AI 的节奏。 目前可获得的内容仅为标题和链接，没有正文，因此参与护士人数、受影响的 Kaiser 院区、罢工持续时长以及具体针对哪些 AI 系统等细节均无法从来源核实。将相关系统称为“未经检验、缺乏监管”，指向的是一个治理空白：许多用于医院文书和行政流程的 AI 工具并未经过美国 FDA 的医疗器械审评路径。

google\_news · www.the-independent.com · 12月22日 16:01

**背景**: 美国医院正快速引入两大类 AI 工具：一是临床决策支持和影像分析软件，这类工具可能被认定为“医疗器械软件”（SaMD）并接受 FDA 审评；二是环境 AI 记录助手和流程助手，它们利用语音识别、自然语言处理和生成式 AI 自动生成临床文书。后者中的许多工具最初在低复杂度的门诊环境中试点，如今正被推广到证据基础更薄弱的住院场景。研究人员多次指出，需要有严格的临床评估和本地验证，并警告当模型被应用于其未曾验证过的人群或场景时，会出现算法偏见等风险。Kaiser Permanente 是美国最大的综合性非营利医疗系统之一，因此其劳资关系被视为工会如何回应临床 AI 部署的风向标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fda.gov/medical-devices/digital-health-center-excellence/software-medical-device-samd">Software as a Medical Device ( SaMD ) | FDA</a></li>
<li><a href="https://www.pew.org/en/research-and-analysis/issue-briefs/2021/08/how-fda-regulates-artificial-intelligence-in-medical-products">How FDA Regulates Artificial Intelligence in Medical Products</a></li>
<li><a href="https://link.springer.com/article/10.1186/s12916-019-1426-2">Key challenges for delivering clinical impact with artificial intelligence</a></li>

</ul>
</details>

**标签**: `#healthcare AI`, `#AI regulation`, `#clinical safety`, `#labor action`, `#AI governance`

---