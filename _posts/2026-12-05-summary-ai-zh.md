---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05 23:02:43 +0000
lang: zh
report: ai
---

> 从 124 条内容中筛选出 5 条重要资讯。

---

1. [OpenAI 与 Anthropic 披露密码学弱点，呼吁加快后量子迁移](#item-1) ⭐️ 9.0/10
2. [军情六处负责人称正追踪人工智能的“潜在灾难性”风险](#item-2) ⭐️ 7.0/10
3. [Mercado Libre 封禁 ChatGPT、Claude 与 Perplexity 购物代理](#item-3) ⭐️ 7.0/10
4. [劳伦斯·莱斯格：羞辱普通人使用 AI 是虚伪的双重标准](#item-4) ⭐️ 6.0/10
5. [坦布勒岭：法官下令披露 ChatGPT 对话](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 与 Anthropic 披露密码学弱点，呼吁加快后量子迁移](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 9.0/10

OpenAI 与 Anthropic 在联合声明中表示，两家实验室的研究人员在测试未发布模型时，各自独立发现了保护互联网的部分密码学中存在此前未知的数学弱点。他们强烈支持政府关于加快向后量子密码迁移的呼吁。 这一披露之所以重要，是因为两家前沿 AI 实验室利用未发布模型发现了密码分析缺陷，表明 AI 正在成为安全研究中不可忽视的工具，也给后量子迁移规划增加了紧迫性。仍依赖广泛部署的公钥密码的组织可能面临重新评估迁移时间表和依赖关系的压力。 声明称，这些弱点存在于底层数学中，而且一直存在；它们不影响 NIST 的后量子标准，不是对公众的紧迫威胁，也与 Anthropic 近期关于格密码的论文无关。声明未披露具体算法、攻击技术或技术细节。

rss · Simon Willison · 12月5日 18:13

**背景**: 后量子密码（PQC）是指旨在抵御经典计算机和未来量子计算机攻击的密码方案。NIST 已开展多年标准化进程，并发布了 PQC 标准，用于替代 RSA 和椭圆曲线密码等易受攻击的公钥系统。格密码是 PQC 的主要方向之一，CISA 也一直敦促各组织开始向后量子密码迁移，而不是等到量子计算机出现后再行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice_cryptography">Lattice cryptography</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice Cryptography</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum-cryptography`, `#AI-labs`, `#security`, `#OpenAI-Anthropic`

---

<a id="item-2"></a>
## [军情六处负责人称正追踪人工智能的“潜在灾难性”风险](https://www.darlingtonandstocktontimes.co.uk/news/national/26792212.mi6-tracking-potentially-catastrophic-risks-linked-ai---spy-chief/) ⭐️ 7.0/10

英国对外情报机构军情六处（MI6）负责人公开表示，该机构正在积极追踪与人工智能相关的“潜在灾难性风险”，并将其与化学、生物及自主武器威胁并列看待。达灵顿与斯托克顿时报（Darlington and Stockton Times）作为全国新闻对此进行了报道。 这是一个值得注意的信号：前沿人工智能风险已从技术政策和学术讨论，上升为国家安全情报工作的核心优先事项，这可能会影响各国政府为 AI 监管、出口管制和安全投入提供理由的方式。其重要性还在于，情报机构通常只有在认为威胁足够具体、值得公开预警时才会谈论此类问题。 这些公开表态没有提供任何技术细节——没有点名具体模型、能力门槛、时间表或对手方——因此仅凭该报道无法独立评估这一说法。值得注意的是，人工智能被与化学、生物及自主武器相提并论，这表明其担忧重点在于滥用和两用技术的升级，而不仅仅是经济或就业层面的冲击。

gdelt · darlingtonandstocktontimes.co.uk · 12月5日 21:30

**背景**: 军情六处（正式名称为秘密情报局）是英国负责对外人力情报的机构，与负责国内安全的军情五处（MI5）以及信号情报机构政府通信总部（GCHQ）相区分。所谓“灾难性 AI 风险”通常指发生概率低但后果极其严重的危害，例如人工智能降低制造生物武器的门槛、使自主武器能够自主选择目标，或削弱人类对强大系统的控制，而不是日常的算法偏见类危害。各国政府和标准机构一直在推进相关规范化工作，例如美国国家标准与技术研究院（NIST）的 AI 风险管理框架在 2024 年 7 月新增了生成式 AI 专项配置文件，帮助组织识别和管理此类风险。英国及其他国家的情报机构也越来越多地在年度威胁报告中把人工智能列为安全关切。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=B7B0FaxazeI">British spies tracking &#x27;potentially catastrophic risks &#x27; involving AI a...</a></li>
<li><a href="https://www.nist.gov/itl/ai-risk-management-framework">AI Risk Management Framework | NIST</a></li>
<li><a href="https://www.theguardian.com/commentisfree/2026/nov/09/ai-superintelligence-risk">Today’s AI won’t achieve superintelligence. But catastrophic risk is real</a></li>

</ul>
</details>

**标签**: `#AI risk`, `#national security`, `#intelligence`, `#AI policy`, `#MI6`

---

<a id="item-3"></a>
## [Mercado Libre 封禁 ChatGPT、Claude 与 Perplexity 购物代理](https://www.infobae.com/tecno/2026/12/05/mercado-libre-prohibe-a-chatgpt-claude-y-perplexity-entrar-a-su-sitio-para-comprar-por-los-usuarios/) ⭐️ 7.0/10

据 Infobae 于 2026 年 12 月 5 日发布的报道，Mercado Libre 已阻止来自 OpenAI、Anthropic、Perplexity 和亚马逊的 AI 助手访问其平台替用户购物。相关报道还指出，该公司计划将封锁范围扩大到 Meta 在巴西推出的 Muse AI 购物助手。 Mercado Libre 是拉丁美洲占主导地位的电商平台，广告业务贡献了其营业利润的约三分之二，因此在其店铺页面之外挑选商品的 AI 代理会直接威胁这一商业模式。此举也为大型电商平台如何利用访问控制手段、把代理式购物留在自有围墙之内（或拒之门外）开创了先例。 据报道，封锁并非绝对：由乌拉圭初创公司 BrainLogic AI 开发的代理 Zapia 就被提到仍在通过这些渠道在 Mercado Libre 上完成购买，这说明执行方式依靠识别已知助手流量，而非一刀切封禁。报道将这一限制描述为保护平台以广告为驱动的商品发现与结账流程。

gdelt · infobae.com · 12月5日 21:30

**背景**: 代理式商务（agentic commerce）指的是 AI 代理自主浏览店铺页面、比较商品、使用促销并以购物者的名义完成结账，而 ChatGPT、Gemini 等平台正日益成为商品发现的入口。电商平台通常借助机器人与代理管理系统（如 Akamai Bot Manager 或 AWS WAF Bot Control）来执行访问规则，这类系统能区分可信机器人与恶意机器人，甚至可以向 AI 爬虫收取访问费用。由于许多电商企业通过广告和竞价展位在购物过程中变现，绕过网站自有发现体验的代理会动摇这一收入模式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infobae.com/tecno/2026/12/05/mercado-libre-prohibe-a-chatgpt-claude-y-perplexity-entrar-a-su-sitio-para-comprar-por-los-usuarios/">Mercado Libre prohíbe a ChatGPT, Claude y Perplexity entrar a ...</a></li>
<li><a href="https://www.riotimesonline.com/mercado-livre-blocks-meta-muse-ai-shopping-assistant/">Mercado Livre Plans to Block Meta AI Shopper</a></li>
<li><a href="https://www.letrap.com.ar/letrae/economia-digital/mercado-libre-bloquea-los-agentes-inteligencia-artificial-que-amenazan-la-crema-su-negocio-n5428746">Mercado Libre bloquea a los agentes de inteligencia ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#e-commerce`, `#web access control`, `#ChatGPT`, `#anti-bot policy`

---

<a id="item-4"></a>
## [劳伦斯·莱斯格：羞辱普通人使用 AI 是虚伪的双重标准](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) ⭐️ 6.0/10

哈佛法学院教授劳伦斯·莱斯格在一篇题为《反对 AI 羞辱》的广传帖文中指出，谴责普通人用 AI 写作或准备发言是不自洽的，因为有权势的人一直都在依赖幕僚完成完全相同的工作。他总结说，如果社会坚持要羞辱相对无权者使用 AI，那也应当同样羞辱相对有权者使用幕僚。 这段言论把使用 AI 重新定义为特权问题而非作弊问题，反击了那种将 AI 辅助写作污名化、却对长期被接受的代笔形式视而不见的新兴社会规范。其意义在于，这类羞辱性规范可能会在正式规则出台之前，就先影响招聘、教育和职场期待。 莱斯格的论证是一个类比而非实证主张：它把未公开的幕僚代笔演讲和文章与个人使用 AI 相提并论，但并未讨论问责机制、披露义务或雇用幕僚的成本等差异。该内容以短引文形式发布在 Simon Willison 的博客上，因此提供的是评论而非数据或政策建议。

rss · Simon Willison · 12月5日 06:14

**背景**: 劳伦斯·莱斯格是哈佛法学院的法律学者，以创立知识共享组织（Creative Commons）以及他在版权、互联网监管和政治改革方面的研究而闻名。所谓“AI 羞辱”指的是这样一种正在形成的社会规范：人们因在写作、学业或职业任务中使用生成式 AI 而受到批评或难堪。他的论证基于一个由来已久的做法——有权势的人物使用演讲稿撰写人、代笔人和助理，而公众很少把这种做法视为欺骗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawrence_Lessig">Lawrence Lessig - Wikipedia</a></li>
<li><a href="https://hls.harvard.edu/faculty/lawrence-lessig/">Lawrence Lessig - Harvard Law School</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#AI-shaming`, `#Lawrence Lessig`, `#social norms`, `#privilege`

---

<a id="item-5"></a>
## [坦布勒岭：法官下令披露 ChatGPT 对话](https://www.lejournaldejoliette.ca/actualites-nationale/tumbler-ridge-une-juge-ordonne-la-divulgation-des-conversations-sur-chatgpt/42114) ⭐️ 6.0/10

坦布勒岭的一名法官下令披露 ChatGPT 对话，这引发了关于 AI 聊天记录作为证据以及用户隐私的疑问。

gdelt · lejournaldejoliette.ca · 12月5日 21:30

**标签**: `#AI privacy`, `#ChatGPT`, `#law enforcement`, `#legal precedent`, `#data disclosure`

---