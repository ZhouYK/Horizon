---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09 23:04:12 +0000
lang: en
report: default
---

> From 256 items, 10 important content pieces were selected

---

1. [EU Designates AWS and Azure as DMA Gatekeepers, Gives Six Months to Comply](#item-1) ⭐️ 8.0/10
2. [Kroah-Hartman: Linux kernel security fixes up 500% in 2026](#item-2) ⭐️ 8.0/10
3. [Perplexity&\#x27;s agent expands to NVIDIA local devices, logging 2M+ internal sessions](#item-3) ⭐️ 7.0/10
4. [Popular Android fake-location app Fake Location 1.5.2 alleged to hide remote shell execution](#item-4) ⭐️ 7.0/10
5. [Smartphone NAND contract prices post first drop in nearly two years, cracks appear in AI memory supercycle](#item-5) ⭐️ 7.0/10
6. [ByteDance Restructures as CEO Liang Rubo Takes Direct Charge of Seed Model LLM Team](#item-6) ⭐️ 6.0/10
7. [OpenRouter report: weekly tokens hit 250 trillion, agents reach 79% share](#item-7) ⭐️ 6.0/10
8. [China&\#x27;s MIIT drafts rule: EV batteries must not explode or catch fire within 60 minutes of a crash](#item-8) ⭐️ 6.0/10
9. [Anthropic Reportedly Contacted San Francisco Police Nine Times This Year Over Threats to Staff](#item-9) ⭐️ 6.0/10
10. [OpenWrt cuts security support to only the latest release](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [EU Designates AWS and Azure as DMA Gatekeepers, Gives Six Months to Comply](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

On December 8, the European Commission formally designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act, giving both companies six months to comply with obligations on interoperability, bundling, and data portability. The decision follows a preliminary finding in June that the two cloud platforms should be covered by the law, and both companies say they will contest it. Cloud infrastructure is the layer where AI services, enterprise data, and most digital businesses now run, so forcing portability and unbundling on the two largest providers could reshape pricing, contract terms, and multi-cloud architecture across Europe. It also extends the DMA from consumer-facing platforms into enterprise infrastructure, a precedent that could influence regulators elsewhere. The obligations reportedly cover interoperability, bundling, and data-portability requirements, with a hard six-month compliance deadline; Amazon called the designation factually and legally wrong and said it will appeal to the EU courts, while Microsoft argued regulators overlooked the growing strength of Google Cloud and Gemini. The Commission justified the move by describing the two as Europe&\#x27;s largest cloud providers, with high enterprise dependence and limited ability to switch suppliers.

telegram · zaihuapd · Dec 9, 02:53

**Background**: The Digital Markets Act is an EU law that applies to &quot;gatekeepers&quot; — large platforms providing so-called core platform services such as search engines, app stores, operating systems, and messaging services — and imposes a list of do&\#x27;s and don&\#x27;ts on them. The Commission first designated six gatekeepers \(Alphabet, Amazon, Apple, ByteDance, Meta, and Microsoft\) in September 2023, covering 22 core platform services. Cloud computing had not been among the designated services until now, so adding AWS and Azure marks a new front in the DMA&\#x27;s scope. &quot;Interoperability&quot; means different cloud providers can interact and exchange data, while &quot;portability&quot; means customers can move data and applications from one cloud to another without having to re-enter everything.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/gatekeepers-portal_en">DMA designated Gatekeepers - Digital Markets Act (DMA)</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/index_en">Digital Markets Act</a></li>
<li><a href="https://www.weka.io/learn/glossary/cloud-storage/cloud-portability-and-interoperability/">What Is Portability and Interoperability in Cloud Computing - WEKA</a></li>

</ul>
</details>

**Tags**: `#EU regulation`, `#Digital Markets Act`, `#cloud computing`, `#antitrust`, `#AWS/Azure`

---

<a id="item-2"></a>
## [Kroah-Hartman: Linux kernel security fixes up 500% in 2026](http://social.kernel.org/) ⭐️ 8.0/10

Greg Kroah-Hartman, the maintainer of the Linux stable kernel tree, posted on social.kernel.org on December 8 that the kernel accepted roughly 40% more changes in 2026 than in 2025, alongside 200% more bug fixes and 500% more security fixes. The figures come from slides for his December 9 keynote at the Japan Open Source Summit, titled &quot;Linux in the Land of LLMs.&quot; A five-fold jump in security fixes in a single year signals that bug-finding — increasingly powered by LLM-assisted tooling — is now producing fixes faster than the volunteer maintainer pool can comfortably absorb. Since these patches eventually flow into stable and long-term-support releases used by distributions, cloud providers and embedded vendors, any strain on maintainers directly affects how quickly and safely the world&\#x27;s most widely deployed kernel gets patched. Kroah-Hartman framed the numbers as a maintainer-burden problem, noting that the maintainers are under heavy pressure from the influx. The figures count changes that were already accepted, meaning the review pipeline is absorbing far more work rather than simply receiving more submissions, and no public breakdown was given of which subsystems were hit hardest or how many of the fixes originated from LLM-generated reports.

telegram · zaihuapd · Dec 9, 10:35

**Background**: The Linux kernel is developed by a large, mostly volunteer network of subsystem maintainers who review patches before they reach Linus Torvalds&\#x27; mainline tree; Kroah-Hartman additionally maintains the &quot;stable&quot; branches that backport important fixes, especially security fixes, to older kernel releases still used in production. Kernel developers have recently begun using LLMs to find latent bugs and bottlenecks, and Linus Torvalds has rejected calls to ban AI-generated code from the project outright, so AI-assisted bug discovery is now an accepted part of the workflow. The keynote title reflects that shift: more findings, more patches, and the same limited number of human reviewers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Linux_kernel">Linux kernel - Wikipedia</a></li>
<li><a href="https://nexa.news/linus-torvalds-rejects-ai-ban-in-linux-kernel-development">Linus Torvalds Rejects AI Ban in Linux Kernel</a></li>
<li><a href="https://mangodeveloper.com/articles/ai-found-linux-kernel-bottlenecks-but-wrote-hideous-code-to-fix-them">AI Found Linux Kernel Bottlenecks But Wrote Hideous Code To Fix...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security`, `#open source maintenance`, `#LLM`, `#Greg Kroah-Hartman`

---

<a id="item-3"></a>
## [Perplexity&\#x27;s agent expands to NVIDIA local devices, logging 2M+ internal sessions](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

On December 8, NVIDIA announced that Perplexity is extending its agent from the cloud to local devices, with Portable Computer now able to run on DGX Spark, RTX Spark PCs and RTX GPUs, using NVIDIA&\#x27;s open Nemotron models to handle multi-model orchestration and on-device agent workloads. NVIDIA also reported that its internal pilot has already run more than 2 million sessions, averaging 15 agent actions per session, and that an internal launch event drove thousands of sign-ups within four days. This marks a notable shift of agentic AI from cloud-only services toward local, GPU-accelerated execution, which matters for privacy-sensitive work where data must stay on the device. With over 2 million internal sessions, NVIDIA is also offering rare, concrete adoption data for on-device agents, potentially pushing other PC and GPU makers to position local hardware as an agent runtime rather than just an inference box. Portable Computer is the local edition of the Perplexity Computer agent, able to plan and execute multi-step tasks with NVIDIA GPUs doing the acceleration, and work completed locally reportedly does not consume Perplexity Computer quota. The setup requires supported Windows or Linux PCs and is aimed at Pro and Max subscribers, while the 2 million session figure comes from NVIDIA&\#x27;s own internal pilot rather than a broad external user base.

telegram · zaihuapd · Dec 9, 03:41

**Background**: Perplexity Computer is an agent product that can break a goal into steps and act on it, traditionally by calling cloud models. Portable Computer is its local-first counterpart: the agent runs on the user&\#x27;s own machine, keeping sensitive files and data on-device while still able to reach cloud reasoning when needed. NVIDIA&\#x27;s DGX Spark is a compact personal AI computer built on the GB10 superchip and DGX OS, capable of running models with up to 200 billion parameters locally, while Nemotron is NVIDIA&\#x27;s family of open models designed for reasoning, tool use and agentic workflows, including small Mixture-of-Experts variants tuned for limited local VRAM.

<details><summary>References</summary>
<ul>
<li><a href="https://www.perplexity.ai/hub/products/portable-computer">Portable Computer: Local-First AI - perplexity.ai</a></li>
<li><a href="https://blogs.nvidia.cn/blog/local-ai-perplexity-windows-pcs/">NVIDIA RTX 加速的 Perplexity Portable Computer 现已登陆 Windows</a></li>
<li><a href="https://zicode.com/blog/nvidia-dgx-spark-desktop-ai-supercomputer/">DGX Spark ，把 AI 超 算 塞到桌面上</a></li>

</ul>
</details>

**Tags**: `#Perplexity`, `#NVIDIA`, `#本地AI智能体`, `#Nemotron`, `#端侧AI`

---

<a id="item-4"></a>
## [Popular Android fake-location app Fake Location 1.5.2 alleged to hide remote shell execution](https://github.com/tyldx/fakelocation-rce-disclosure) ⭐️ 7.0/10

An independent reverse engineer claims that version 1.5.2 of the Android spoofing app Fake Location — in both its Google Play build and the build distributed from its official website — contains hidden code that silently executes shell commands in the background whenever a specific instruction is returned by the server. The analysis also alleges the app downloads additional code from a remote server and loads it at runtime without any digital signature verification; the researcher says only the client-side mechanism has been confirmed, with no evidence yet of malicious commands actually being delivered. Fake Location is built around a Root mode that many users enable with permanent root grants, so a hidden command-execution channel plus unsigned remote code loading amounts to a potential remote takeover path for those devices — effectively a supply-chain-style backdoor inside a utility people install deliberately. Because such apps are widely recommended in the Android customization and location-spoofing community, the finding is actionable for anyone who has granted the app elevated privileges. The disclosure is framed as an unverified claim \(&quot;据传&quot;\) based on third-party static analysis, and no actual command-and-control traffic or malicious payload has been observed in the wild, so severity in practice remains unproven. The specific risky patterns cited — loading DEX/native code fetched at runtime and executing shell commands with the app&\#x27;s privileges — are exactly the behaviors Android&\#x27;s own security guidance and OWASP&\#x27;s MASWE-0049 warn about, since unsigned dynamic code can be swapped out by whoever controls the download endpoint.

telegram · zaihuapd · Dec 9, 09:03

**Background**: Android apps normally ship as signed APK packages, and the platform rejects packages that are unsigned; dynamic code loading \(DEX/JAR via class loaders, native libraries via dlopen, or downloaded scripts\) bypasses that check unless the app verifies a signature or hash before loading the fetched code. A &quot;rooted&quot; Android device grants superuser rights, meaning any process allowed to run as root can execute arbitrary system commands, read other apps&\#x27; data, and persist across reboots. Location-spoofing apps often request root because mock-location APIs are easy for other apps to detect, and system-level location injection is harder to spot. Combining root with an unauthenticated remote command channel is what turns an ordinary privacy-risking utility into a potential remote access trojan.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.android.com/privacy-and-security/risks/dynamic-code-loading">Dynamic Code Loading | Security | Android Developers</a></li>
<li><a href="https://mas.owasp.org/MASWE/MASVS-CODE/MASWE-0049/">MASWE-0049: Unsafe Dynamic Code Loading - OWASP Mobile ...</a></li>
<li><a href="https://source.android.com/docs/security/features/apksigning">App signing | Security | Android Open Source Project</a></li>

</ul>
</details>

**Discussion**: Community reaction so far is thin, consisting mainly of a single cautionary remark urging users to stay vigilant even after rooting, rather than substantive technical analysis or independent verification of the claim.

**Tags**: `#security`, `#android`, `#backdoor`, `#malware`, `#supply-chain`

---

<a id="item-5"></a>
## [Smartphone NAND contract prices post first drop in nearly two years, cracks appear in AI memory supercycle](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 7.0/10

Bloomberg reported that contract prices for general-purpose NAND flash used in smartphones fell in November — the first decline in nearly two years — while server memory prices also flattened out. The report links this cooling to roughly $960 billion in combined market value wiped off Samsung, SK Hynix and Micron since October. The AI-driven memory &quot;supercycle&quot; has been the main argument that the memory industry could escape its decades-long boom-and-bust cycle, and that thesis underpinned trillions of dollars of gains in Asian stock markets and heavy hardware investment. If prices are peaking, the earnings expectations baked into those valuations — and the capex plans of hyperscalers and device makers — may need to be revised downward. The decline so far is limited to commodity NAND used in handsets rather than the high-bandwidth memory \(HBM\) that anchors AI accelerators, and Bernstein analysts expect memory prices to peak within a year, with NAND beginning to fall within about six months. Spot-market data had already turned weak, with 512Gb TLC NAND wafer spot prices dropping sharply on soft demand and inventory destocking before contract prices followed.

telegram · zaihuapd · Dec 9, 13:37

**Background**: Memory chips split into two main families: DRAM \(fast, volatile working memory used in servers, PCs and accelerators\) and NAND flash \(slower, non-volatile storage used in smartphones, SSDs and data-center drives\). Both are notoriously cyclical commodity markets where supply and demand get out of sync every few years, producing violent price swings. Since 2025, AI data-center buildouts have absorbed a huge share of global memory output — by some estimates around 70% of memory devices in 2026 — pushing prices up for an unusually long stretch, which is what the industry dubbed a &quot;supercycle.&quot; Contract prices, negotiated periodically between chipmakers and large buyers and tracked by firms such as TrendForce, are the benchmark that determines actual revenue, so their direction is watched far more closely than daily spot trades.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/02/insights-memory-spot-price-update-512gb-tlc-wafer-spot-prices-fall-8-18-on-weak-nand-demand-outlook-for-the-coming-quarter/">[Insights] Memory Spot Price Update: 512Gb TLC Wafer Fall 8.18% on...</a></li>
<li><a href="https://wccftech.com/nand-flash-spot-prices-plummet-by-over-20-in-a-single-week-as-sellers-rush-to-dump-inventory-offering-renewed-hope-for-cheaper-ssds-in-2027/">NAND Flash Spot Prices Plummet By Over 20% In A Single Week As...</a></li>
<li><a href="https://www.csis.org/analysis/beyond-memory-cycle-ai-hbm-and-new-semiconductor-shortage">Beyond the Memory Cycle: AI, HBM, and the New Semiconductor ...</a></li>

</ul>
</details>

**Tags**: `#memory chips`, `#AI hardware`, `#semiconductor market`, `#NAND flash`, `#Bloomberg`

---

<a id="item-6"></a>
## [ByteDance Restructures as CEO Liang Rubo Takes Direct Charge of Seed Model LLM Team](https://www.ithome.com/1/038/841.htm) ⭐️ 6.0/10

On December 8, ByteDance announced a new round of organizational restructuring in which CEO Liang Rubo will concurrently lead the Seed Model large-model department, with Tan Dai, head of the creativity service platform, now reporting to him. At the same time, the product strategy, R&amp;D and algorithm teams behind Douyin, TikTok and Toutiao were consolidated under Zhi Ying, Liang Yuming and Liu Zuotao respectively. Having the CEO personally run the large-model division signals that AI models are now a top-level strategic priority at ByteDance rather than a sub-project, and it could speed up how Seed models are deployed across Douyin, TikTok, Doubao, Jimeng and MaaS offerings. The move also tightens the coupling of product and technology functions, which matters for a company whose core apps reach hundreds of millions of users. ByteDance framed the change as re-emphasizing its product and technology functions, saying the information platforms as well as businesses like Doubao, Jimeng and MaaS all depend on &quot;larger-scale, more efficient computation in exchange for stronger intelligence.&quot; The announcement gave no specifics on model versions, timelines or headcount.

telegram · zaihuapd · Dec 9, 02:23

**Background**: Seed is ByteDance&\#x27;s AI research team, established in 2023 to pursue general intelligence and to build the model family behind products such as the Seedance video generator and Seed Audio. Doubao is ByteDance&\#x27;s consumer AI assistant and chatbot, while MaaS \(Model as a Service\) refers to packaging AI models and capabilities as services so that developers and enterprises can use them with a lower barrier to entry. Running all of these requires massive compute across text, video and audio modalities.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://www.jiuyangongshe.com/a/ffhe8uscr7">MaaS 模 型 即 服 务 ：AI领域独特商业 模 式，降低 AI 使用门槛</a></li>
<li><a href="https://post.smzdm.com/p/aeo7qemz/">豆 包 # 豆 包 # 豆 包 app # 豆 包 AI _其他智能设备_什么值得买</a></li>

</ul>
</details>

**Tags**: `#ByteDance`, `#large language models`, `#organizational restructuring`, `#AI strategy`, `#Seed Model`

---

<a id="item-7"></a>
## [OpenRouter report: weekly tokens hit 250 trillion, agents reach 79% share](https://openrouter.ai/state-of-ai/2026) ⭐️ 6.0/10

OpenRouter&\#x27;s annual State of AI report says the platform processed 250 trillion tokens in the last full week of November 2026, a roughly 46x increase over the 5.4 trillion tokens handled in the week of December 1, 2025. The report attributes the surge mainly to agents: tokens sent by agent API keys rose from 19% to 79% of traffic, while the token share of open-weight models climbed from 31% to 78%. The numbers suggest that real-world LLM spending is shifting from single-turn chat toward multi-step agent workloads and toward open-weight models, which changes where inference demand and revenue land across model providers. For developers and infrastructure vendors, it implies that cost per task, routing, and rate limits for high-volume agent loops matter more than raw per-token pricing. The figures are self-reported platform statistics from a single aggregator, and the report summary gives no methodology, no breakdown by model or provider, and no definition of how agent traffic is identified. Token counts also tend to inflate growth because agent loops resend context repeatedly, so 250 trillion tokens does not translate directly into a comparable number of user requests.

telegram · zaihuapd · Dec 9, 04:11

**Background**: OpenRouter is an LLM API router that exposes many models from many providers behind a single unified interface, choosing a model and provider for each request based on live availability, latency and price, so its traffic data covers a wide slice of third-party model usage. A token is the basic unit of text that a language model processes — roughly a word fragment — and it is both the input/output unit and the billing unit for API usage. &quot;Open-weight&quot; models are ones whose trained parameters are published for download under a license, which is not the same as fully open source, since training code, data and full licensing freedom are not necessarily included.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>
<li><a href="https://www.qianwenai.com/discover/is-open-weight-open-source">开放权重与开源模型区别：定义原理、许可边界与应用选择 - 千问AI平台</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/9472784222">大语言模型中的 Token 计算与费用控制 - 知乎</a></li>

</ul>
</details>

**Tags**: `#OpenRouter`, `#AI agents`, `#token usage`, `#open-weight models`, `#AI industry trends`

---

<a id="item-8"></a>
## [China&\#x27;s MIIT drafts rule: EV batteries must not explode or catch fire within 60 minutes of a crash](https://weibo.com/1642634100/Rv8LZ9qQC) ⭐️ 6.0/10

On December 8, China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) released a draft mandatory national standard, &quot;Post-Crash Safety Requirements for Electric Vehicles,&quot; that would require traction batteries not to explode or catch fire within 60 minutes after a collision, doubling the current 30-minute window. The draft also extends the electrolyte-leakage assessment period from 30 to 60 minutes and adds a new high-voltage arc-protection requirement, with a proposed effective date of January 1, 2028. The change turns thermal-runaway containment into a longer, harder design target for every EV sold in China, the world&\#x27;s largest EV market, forcing battery-pack, enclosure and high-voltage architecture choices to be revisited. Because it is a mandatory \(GB\) standard rather than a recommended one, non-compliant models cannot be type-approved for sale after the transition period, which will ripple through domestic automakers and their battery suppliers. The draft specifies that a high-voltage system should not simultaneously exhibit arcing during the crash and obvious ablation or melt marks afterwards, and it requires post-crash voltage monitoring to continue for at least 120 seconds. New vehicle types would have to comply from the effective date, while already-approved models get roughly a one-year buffer, and the standard builds on the existing GB/T 31498-2021 framework.

telegram · zaihuapd · Dec 9, 06:35

**Background**: Unlike combustion-engine cars, where crash safety mainly concerns mechanical injury from deformation and inertia, electric vehicles also carry a large traction battery and high-voltage electrical system, so post-crash safety must additionally address electric shock, electrolyte leakage, fire and explosion. The core physical risk is thermal runaway: once a cell&\#x27;s heat generation outpaces heat dissipation — triggered by internal short circuits, overcharging, manufacturing defects or mechanical damage — temperatures can exceed 800°C and the reaction can propagate to neighbouring cells. Extending the no-fire window from 30 to 60 minutes gives occupants and rescuers far more time to escape or respond, and arc protection targets the ionized-gas discharges that high-voltage systems can produce when crash damage breaches insulation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.miit.gov.cn/cms_files/filemanager/1226211233/attach/202612/a459287e11b340b88754d5ccbf7407f5.pdf">强制性国家标准《 电动汽车碰撞后安全要求》</a></li>
<li><a href="https://zijing.com.cn/web/article/1579952458479099904/web/content_1579952458479099904.html">工信部拟修订电动汽车碰撞后安全要求，新增高压电弧防护考核</a></li>
<li><a href="https://finance.sina.com.cn/tech/roll/2026-12-09/doc-inkcnsew5706016.shtml">工信部拟修订电动汽车碰撞安全国标：碰撞后60分钟内电池不得起火、爆...</a></li>

</ul>
</details>

**Tags**: `#electric vehicles`, `#battery safety`, `#regulation`, `#thermal runaway`, `#automotive engineering`

---

<a id="item-9"></a>
## [Anthropic Reportedly Contacted San Francisco Police Nine Times This Year Over Threats to Staff](https://www.solidot.org/story?sid=86118) ⭐️ 6.0/10

Anthropic has reportedly contacted San Francisco police at least nine times during this year to report threats against its executives and employees, and five of those threats originated in conversations with Claude or with customer support. In each case Anthropic provided user identity information to law enforcement, according to the report. The disclosure shows that conversations with a mainstream AI assistant are now a regular source of law-enforcement referrals, raising hard questions about how much privacy users can expect when they type threats into a chatbot. It also signals that AI labs are adopting enterprise-style security and threat-reporting procedures, which could set precedents for how the wider industry handles dangerous user content. On July 29 a user said they would blow up Anthropic&\#x27;s San Francisco headquarters with C4 explosives; the company reported it the next day and closed the office that day even though internal analysts did not consider it a credible threat. In a separate August incident, another user said they were targeting CEO Dario Amodei and later claimed it was a joke.

telegram · zaihuapd · Dec 9, 08:20

**Background**: Anthropic is the AI company behind the Claude chatbot, and like other large technology firms it maintains a security team that can refer violent or credible threats to local police. Chatbot providers typically state that users can control what they share with the model, but conversations flagged for severe safety concerns may still be reviewed and, in extreme cases, passed to authorities along with account details. The reporting comes amid separate scrutiny of Claude&\#x27;s &quot;share to anyone&quot; links, some of which were found to be publicly indexed by search engines, heightening concern about how much of a user&\#x27;s chat history can become visible outside the product.

<details><summary>References</summary>
<ul>
<li><a href="https://ip.net.coffee/claude/news/20261209b.html">Anthropic 今年九次为员工安全 报 警，五起 威 胁 写在 Claude 对话里</a></li>
<li><a href="https://www.zhiding.cn/ai/2026/0805/3195409.shtml">Claude 私 人 对 话 遭搜索引擎公开索引， 用 户 隐 私 堪忧-人工智能-至顶网</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#privacy`, `#Anthropic`, `#Claude`, `#law enforcement`

---

<a id="item-10"></a>
## [OpenWrt cuts security support to only the latest release](https://www.theregister.com/security/2026/12/09/openwrt-shrinks-security-support-window-citing-its-small-and-part-time-team/5315472) ⭐️ 6.0/10

OpenWrt has changed its security support policy so that each major release is patched only until the next major version ships, replacing the previous guarantee of at least one year of support that could not end sooner than six months after the following release. Today only OpenWrt 25.12 still receives patches, with the next major release slated for February 2027. Users who flash OpenWrt onto routers and embedded gateways can no longer count on a long overlap window, so devices that stay on an older branch will stop receiving security fixes earlier and admins must plan upgrades on each release cycle. Because these devices sit directly on the network edge, an unpatched firmware branch becomes an exposed attack surface rather than just an outdated system. Maintainer Hauke Mehrtens explained that releases are handled by a small group of volunteers in their spare time, so shortening the window concentrates effort on the current branch. The practical consequence is that migration time between major versions shrinks from a guaranteed year-plus to roughly the interval between releases, which for 25.12 means support ending around February 2027.

telegram · zaihuapd · Dec 9, 09:50

**Background**: OpenWrt is an open-source Linux-based operating system for embedded devices, best known as replacement firmware for consumer routers; it ships a writable filesystem with a package manager rather than a fixed vendor image. Its releases use a year.month naming scheme \(such as 25.12\), and historically each stable series kept receiving security backports for a period after its successor appeared. Because OpenWrt is maintained largely by volunteers rather than a company, the length of that backport window is directly tied to how much unpaid time contributors can spare.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/">[ OpenWrt Wiki] Welcome to the OpenWrt Project</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenWrt">OpenWrt - Wikipedia</a></li>
<li><a href="https://openwrt.org/about/history">[ OpenWrt Wiki] OpenWrt version history</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#安全支持`, `#开源维护`, `#嵌入式系统`, `#网络`

---