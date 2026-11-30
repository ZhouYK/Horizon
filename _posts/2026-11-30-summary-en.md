---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30 23:03:50 +0000
lang: en
report: default
---

> From 177 items, 7 important content pieces were selected

---

1. [ASML and TSMC Push to Double EUV Photomask Size](#item-1) ⭐️ 8.0/10
2. [DeepSeek Model Tops 100 Trillion Weekly Tokens on OpenRouter, Chinese Models 9x U.S.](#item-2) ⭐️ 8.0/10
3. [Amazon plans to sell its in-house AI chips to outside companies, Bezos eyes a fourth business pillar](#item-3) ⭐️ 7.0/10
4. [ThreatBook Permanently Pulls Open-Source AI Pentesting Platform CyberStrikeAI](#item-4) ⭐️ 7.0/10
5. [Anthropic Imposes 14-Day &\#x27;Speed Limit&\#x27; on Recursive Self-Improvement, Delays Next Pretraining](#item-5) ⭐️ 7.0/10
6. [China Imposes Export Controls on Some Legged Robots](#item-6) ⭐️ 6.0/10
7. [Apple Signs News Deals So Siri AI Can Cite Reporting on Current Events](#item-7) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [ASML and TSMC Push to Double EUV Photomask Size](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

ASML and TSMC are moving to expand the photomasks used in EUV lithography from a 6-inch square to a 6-inch by 12-inch format, which by simple area arithmetic could double the throughput of the exposure step. The two companies aim to set up a pilot line for the larger masks by 2031 and to commercialize the corresponding exposure equipment by 2033, targeting processes beyond 2nm. This would be the first change to the photomask size standard in more than 30 years, and it touches the single most expensive and capacity-constrained step in leading-edge chipmaking. If it works, it could lower cost per wafer for the post-2nm generation and ease the exposure bottleneck that limits very large dies such as AI accelerators and data-center chips. The doubling figure is described as a simple size-based estimate, not a measured result, and the timeline stretches to 2031 for a pilot line and 2033 for practical tools. Enlarging the mask is not a drop-in change: it would require reworking mask blanks, mask writers, mask handling and pellicles, plus the EUV scanner&\#x27;s illumination and projection optics, so the actual gain will depend on how much of the reticle field can be exposed in one shot.

telegram · zaihuapd · Nov 30, 06:42

**Background**: EUV lithography uses 13.5nm extreme ultraviolet light and reflective mirrors rather than lenses to print circuit patterns onto wafers, and it is the standard technique for today&\#x27;s most advanced logic chips. The pattern itself lives on a photomask \(also called a reticle\), which the scanner illuminates so that its image is projected, reduced, onto the wafer. The industry has kept the same roughly 6-inch square \(152mm\) reticle for decades, which caps the area that can be exposed in a single shot at about 26mm by 33mm; chips larger than that must be stitched together from multiple exposures, costing throughput and yield.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://laoyaoba.com/n/1102468">英特尔高数值孔径 EUV 晶圆处理量突破百万片 先进制程量产能力再获验证</a></li>

</ul>
</details>

**Tags**: `#EUV lithography`, `#semiconductors`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-2"></a>
## [DeepSeek Model Tops 100 Trillion Weekly Tokens on OpenRouter, Chinese Models 9x U.S.](https://www.yicai.com/news/103459685.html) ⭐️ 8.0/10

OpenRouter data for the week of November 23–29 shows DeepSeek&\#x27;s V4.1-Flash-1017 reached 100 trillion weekly tokens, up 54% week over week and accounting for nearly 40% of platform usage. Chinese models totaled 165.94 trillion tokens versus 18.27 trillion for U.S. models, roughly 9x, marking the 31st consecutive week that Chinese models led on the platform. The milestone shows DeepSeek&\#x27;s cost-efficient model becoming a dominant choice for developers routing requests through OpenRouter, and it highlights the strong traction of Chinese open models in the global developer ecosystem. Because the figures are platform-specific, they signal competitive momentum rather than global market share. OpenRouter cautions that the numbers only cover traffic through its own platform and do not equal global market share; in the weekly top 10, seven Chinese models together accounted for 165.94 trillion tokens while three U.S. models totaled 18.27 trillion. The concentration is notable: a single DeepSeek model generated about 40% of platform usage.

telegram · zaihuapd · Nov 30, 09:31

**Background**: OpenRouter is an API aggregator that gives developers one endpoint and one API key to access hundreds of models from different providers, with pay-per-token pricing and easy model switching. A token is the basic unit of text that a large language model processes, so weekly token volume is a rough measure of how much a model is being used. DeepSeek-V4.1-Flash-1017 is described as a minor update to DeepSeek-V4.1-Flash, with improvements in reasoning, coding, agentic tasks, and visual benchmarks while reducing task execution time and output length.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017">deepseek -ai/ DeepSeek - V4.1 - Flash - 1017 · Hugging Face</a></li>
<li><a href="https://mentionsapi.com/vs-openrouter">MentionsAPI vs OpenRouter : Build It Yourself or Call One Endpoint</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#LLM usage`, `#OpenRouter`, `#China AI`, `#AI industry`

---

<a id="item-3"></a>
## [Amazon plans to sell its in-house AI chips to outside companies, Bezos eyes a fourth business pillar](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

Amazon CEO Andy Jassy said on a recent earnings call that the company will sell its self-developed AI chips to other enterprises, turning what has so far been an AWS-only rental model into a standalone business that Jassy estimates could represent roughly $50 billion in annual revenue. Founder Jeff Bezos reportedly believes the chip business could become Amazon&\#x27;s fourth major pillar after Prime membership, the online marketplace, and AWS. Selling custom silicon externally would put Amazon in direct competition with Nvidia, AMD and Google&\#x27;s TPU efforts in the merchant AI accelerator market, potentially giving cloud customers a cheaper, non-Nvidia alternative for training and inference. If it scales, it could shift some of the enormous AI hardware spend away from GPU vendors and strengthen AWS&\#x27;s position across the AI stack. Amazon has so far only rented out its chips through AWS data centers, and executives say the business is growing more than 100% year over year, which at that pace could double to roughly $100 billion by the end of 2027. The company&\#x27;s in-house line-up centers on the Trainium training chips and Inferentia inference chips designed by its Annapurna Labs team, and Amazon claims Trainium-based instances already deliver 30-40% better price-performance than comparable GPU instances.

telegram · zaihuapd · Nov 30, 05:55

**Background**: AWS has designed its own silicon since acquiring Annapurna Labs in 2015, starting with Graviton CPUs and later adding Inferentia for inference and Trainium for training large AI models. These chips are built for AWS&\#x27;s own cloud services so that customers can run AI workloads more cheaply than on Nvidia GPUs, which remain the industry standard and are often in short supply. Trainium 3, announced at re:Invent 2025 on TSMC&\#x27;s 3nm process, is the latest generation, and Amazon has said future versions will support Nvidia&\#x27;s NVLink Fusion for mixed GPU-Trainium clusters.

<details><summary>References</summary>
<ul>
<li><a href="https://introl.com/zh/blog/aws-trainium-inferentia-silicon-ecosystem-guide-2025">Amazon Trainium 和 Inferentia：AWS... | Introl Blog</a></li>
<li><a href="https://aws.amazon.com/cn/ai/machine-learning/trainium/">AI 加速器 — AWS Trainium — AWS | Amazon Web Services, Inc.</a></li>
<li><a href="https://finance.sina.com.cn/tech/2025-12-04/doc-infzrvky9130979.shtml">亚马逊云科技推出 自 研 AI 芯 片 Amazon Trainium _新浪财经_新浪网</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Amazon`, `#AWS`, `#semiconductor industry`, `#Nvidia competition`

---

<a id="item-4"></a>
## [ThreatBook Permanently Pulls Open-Source AI Pentesting Platform CyberStrikeAI](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html) ⭐️ 7.0/10

ThreatBook, the Chinese cybersecurity firm, announced it has immediately discontinued CyberStrikeAI — the open-source AI penetration-testing platform it acquired in late September — and permanently removed the project and its related repositories from GitHub and other open-source communities. The company said the tool was being abused by threat actors to automate attacks, and it warned users to be wary of forks appearing elsewhere and not to trust their security or reliability. The case is an unusually concrete test of whether offensive open-source security tooling can ever be truly recalled: the project had roughly 1,300 forks and 7,400 stars before takedown, so copies remain freely available regardless of the vendor&\#x27;s decision. It also highlights a broader tension in the ecosystem, where dual-use agentic attack frameworks spread faster than defenders can track them, and where acquisition-driven abandonment can remove tooling that researchers and red teams relied on. Before removal the repository had accumulated more than 1,300 forks and 7,400 GitHub stars, and independent forks are still accessible today. Infrawatch&\#x27;s data shows CyberStrikeAI accounted for 19.7% of the AI attack framework detections it tracks — second only to ARTEX at 51.4% — while the Shadowserver Foundation counted 3,805 exposed AI attack framework instances worldwide as of November 29, down from 4,262 on November 23.

telegram · zaihuapd · Nov 30, 13:44

**Background**: CyberStrikeAI belongs to a category known as agentic offensive frameworks \(AOFs\), alongside projects such as ARTEX, Cairn, PentAGI, HexStrike, Strix and Hermes Agent; these tools hand parts of an intrusion to AI reasoning models so that attacks can run end to end, and low-cost models have made them accessible even to poorly resourced criminals. Because such projects are published openly, anyone can fork the code, meaning a takedown removes the canonical repository but not the capability itself. Infrawatch is a threat-intelligence provider that tracks internet-facing attack infrastructure, and the Shadowserver Foundation is a nonprofit founded in 2004 that collects and analyzes data on malicious internet activity and shares it with CSIRTs, network owners and law enforcement.

<details><summary>References</summary>
<ul>
<li><a href="https://ai-threat.watch/aof/artex/">ARTEX : agentic offensive framework | AI Threat Watch</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadowserver_Foundation">Shadowserver Foundation</a></li>
<li><a href="https://infrawatch.com/company/about">About: Infrawatch</a></li>

</ul>
</details>

**Tags**: `#security`, `#AI-pentesting`, `#open-source`, `#acquisitions`, `#threat-intelligence`

---

<a id="item-5"></a>
## [Anthropic Imposes 14-Day &\#x27;Speed Limit&\#x27; on Recursive Self-Improvement, Delays Next Pretraining](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

In a Monday blog post, Anthropic CEO Dario Amodei said the company will not use any newly trained frontier-advancing model for research on its successor during the model&\#x27;s first 14 days, a deliberate cap on AI-driven recursive self-improvement. He also said pretraining of the next-generation model has been pushed from November to January — a delay of at least six weeks — to harden safety safeguards, and that Anthropic has delayed full internal deployment of one frontier model and recently paused public releases of new frontier models. This is one of the first publicly declared, self-imposed pacing commitments on recursive self-improvement from a leading frontier lab, which could set a precedent that other labs are pressured to match or explicitly reject. Because frontier release schedules shape competitive dynamics and downstream API availability, the decision affects enterprises and developers building on Anthropic models as well as the broader AI governance debate. Amodei stressed that the delay was not triggered by any safety incident but is a proactive raising of the company&\#x27;s safety bar, and that pretraining could be postponed again if progress by January is still unsatisfactory. The 14-day cooldown specifically targets using a new frontier model for research aimed at developing its successor, rather than all internal uses of the model.

telegram · zaihuapd · Nov 30, 15:15

**Background**: Recursive self-improvement \(RSI\) describes a hypothetical loop in which an AI system iteratively designs a more capable successor, potentially accelerating progress toward very capable systems. Anthropic has said it is already delegating a growing share of its AI development work — including coding and research tasks — to AI systems themselves, which is what makes pacing mechanisms like a cooldown window meaningful. Pretraining is the large-scale, compute-intensive phase in which a model learns general patterns from massive datasets before any fine-tuning or alignment work, so delaying it shifts the entire downstream release timeline.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement</a></li>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">When AI builds itself \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#frontier models`, `#AI governance`, `#recursive self-improvement`

---

<a id="item-6"></a>
## [China Imposes Export Controls on Some Legged Robots](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 6.0/10

On Monday, November 30, China&\#x27;s Ministry of Commerce announced that it will impose export controls on certain advanced legged robots as well as related components and software, requiring exporters to obtain licenses before selling such products overseas. The announcement cites national security concerns and covers items usable for military purposes such as reconnaissance and explosive ordnance disposal, as well as technologies with civilian-military dual-use characteristics. China has become one of the world&\#x27;s largest suppliers of quadruped and legged robots, so a licensing regime could directly affect overseas buyers in research, inspection, logistics and defense-adjacent markets, and could reshape supply chains for robotics hardware and control software. It also signals that legged robotics is now being treated as a strategic, defense-relevant technology category alongside drones and other dual-use systems. The brief announcement does not specify technical thresholds such as payload, speed, or autonomy level that trigger the license requirement, nor an effective date or a detailed control list, leaving exporters to await implementing guidance. The stated rationale centers on military end-uses like reconnaissance and explosive ordnance disposal plus dual-use potential, echoing the structure of China&\#x27;s existing dual-use export control framework.

telegram · zaihuapd · Nov 30, 15:45

**Background**: Legged robots — especially quadruped machines such as those used for inspection, delivery and research — combine actuation, locomotion control and increasingly onboard perception software, which is what makes the software and components, not just the hardware, worth controlling. China&\#x27;s Export Control Law, in force since December 2020, provides the legal basis for restricting dual-use items, and the Ministry of Commerce maintains lists of controlled goods that require export licenses. Explosive ordnance disposal and reconnaissance are among the earliest and most established military applications of small ground robots, which is why those use cases are explicitly named.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EOD">EOD - Wikipedia</a></li>
<li><a href="https://www.goarmysof.army.mil/EOD/">Explosive Ordnance Disposal - United States Army</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#robotics`, `#policy`, `#dual-use-technology`, `#china`

---

<a id="item-7"></a>
## [Apple Signs News Deals So Siri AI Can Cite Reporting on Current Events](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 6.0/10

On November 30, Apple announced commercial agreements with news organizations including the Associated Press, BBC, CNN and The Guardian, allowing Siri AI to draw on their archived reporting and breaking news when answering current-events questions and to attach links to the original articles. The partner list also includes Australia&\#x27;s ABC, South Korea&\#x27;s Chosun Ilbo and Canada&\#x27;s The Globe and Mail. Licensed, attributable news content gives Siri a vetted source of real-time information, which can reduce the inaccurate answers that have dogged AI assistants on current events while giving publishers compensation and referral traffic. It also places Apple within a wider industry pattern of AI companies striking paid content deals with news media rather than scraping their reporting without permission. Apple said it plans to add more partner outlets, including regional news organizations, as Siri AI becomes available to more users, but the announcement disclosed no financial terms and did not specify which markets or languages would get the feature first.

telegram · zaihuapd · Nov 30, 16:15

**Background**: Siri is Apple&\#x27;s voice assistant, and Apple has been rebuilding it around large language models so it can handle open-ended conversational questions instead of only simple commands. Answering questions about ongoing events is a known weak spot for such assistants, since their training data goes stale and they may invent details. At the same time, news publishers have pushed back against AI systems summarizing their journalism without permission, leading several AI companies to sign licensing agreements that trade payment for lawful access and citation.

**Tags**: `#Apple`, `#Siri`, `#AI`, `#news partnerships`, `#media licensing`

---