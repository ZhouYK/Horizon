---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12 23:03:06 +0000
lang: en
report: default
---

> From 185 items, 9 important content pieces were selected

---

1. [Researcher Discloses Unpatched Hotd0g iOS Sandbox Escape Affecting iOS 15.0–27.3 RC](#item-1) ⭐️ 8.0/10
2. [Researcher Claims MediaTek mt\_wifi Flaw Bypasses WPA2/WPA3 Authentication](#item-2) ⭐️ 8.0/10
3. [Cryptography Researchers Urge Anthropic and OpenAI to Open Frontier Models for Vulnerability Research](#item-3) ⭐️ 7.0/10
4. [Huawei expects 2026 revenue to top 1 trillion RMB as Ascend shipments pass 1 million](#item-4) ⭐️ 7.0/10
5. [Japan&\#x27;s SECOM CA issued 1.01 million certificates with predictable serial numbers](#item-5) ⭐️ 7.0/10
6. [OpenFreeMap Says GitHub Sponsors Bug Inverted Fees, Swallowing ~$5,400 in Donations](#item-6) ⭐️ 6.0/10
7. [OpenAI Commercial Revenue Said to Be 42% Short of Q4 Target](#item-7) ⭐️ 6.0/10
8. [OpenAI Reportedly Eyes Early 2027 IPO](#item-8) ⭐️ 6.0/10
9. [Kimi and Huawei Ascend complete supernode training and inference adaptation for K3.1 Pro](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Researcher Discloses Unpatched Hotd0g iOS Sandbox Escape Affecting iOS 15.0–27.3 RC](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researcher lostfnm publicly disclosed a sandbox escape dubbed Hotd0g on GitHub on December 11, saying it affects iOS 15.0 through the iOS 27.3 release candidate and lets an app read and write some data belonging to other apps. According to the researcher, the vulnerability was reported to Apple on July 24, 2026, and was still unpatched at the time of public disclosure. The iOS sandbox is the primary boundary protecting one app&\#x27;s data from another, so a publicly documented, unpatched escape weakens a core privacy guarantee across virtually every supported iOS version. Public disclosure without a fix gives attackers and jailbreak developers a ready starting point, and it also raises questions about Apple&\#x27;s vulnerability-handling timeline. Per the write-up, the escape works by chaining flaws in Shortcuts and PhotosFileProvider, and it does not reach Keychain items, TCC-protected resources, or live Health data, which limits its practical severity. No CVE identifier or patch version has been associated with the flaw so far.

telegram · zaihuapd · Dec 12, 01:13

**Background**: Every iOS app runs inside an App Sandbox: its own isolated container with limited file-system access, so it normally cannot read another app&\#x27;s documents, databases, or caches. A &\#x27;sandbox escape&\#x27; is an exploit that breaks this container boundary, letting a process reach data or services it should not — a capability that is also the first step in most jailbreak chains. Because sandbox escapes can turn an ordinary malicious app into one that siphons data from other apps, Apple treats them as high-severity issues and typically fixes them in point releases.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/76c4080b-4219-4734-8e62-d919f56d92e1">lostfnm/hotd0g: iOS sandbox escape - TLDR</a></li>
<li><a href="https://x.com/lost_fnm/status/2131527534902960561">lost on X: &quot;Introducing hotd0g, yet another iOS zero-day ...</a></li>
<li><a href="https://blog.csdn.net/qq_33060405/article/details/152167009">iOS沙箱机制：安全与隐私的终极防护-CSDN博客</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#Apple`, `#mobile security`

---

<a id="item-2"></a>
## [Researcher Claims MediaTek mt\_wifi Flaw Bypasses WPA2/WPA3 Authentication](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that a vulnerability in MediaTek&\#x27;s closed-source mt\_wifi Wi-Fi driver lets an attacker join a WPA2 or WPA3 network without knowing the password, tested on a GL.iNet GL-MT6000 \(Flint 2\) router. He further claims the flaw allows recovery of WPA3 session/master keys and can trigger a router reboot before authentication, and that every firmware version he checked — reportedly the 7.6.x vendor builds — remained unpatched, with proof-of-concept material published. Because mt\_wifi is a widely licensed closed-source driver, the flaw potentially affects routers from multiple vendors including ASUS, TP-Link, Xiaomi and GL.iNet, turning a supposed Wi-Fi password into a weak defense for anyone within radio range. A pre-authentication bypass plus key recovery in WPA3 — the protocol marketed as the hardened successor to WPA2 — would undermine a core trust assumption for home, small-office and embedded networks. The report is an uncoordinated disclosure consisting largely of researcher claims plus exploit code, with no CVE identifier or vendor advisory confirmed so far, and the testing was limited to a single GL.iNet Flint 2 device rather than a broad survey of MediaTek chipsets. The most severe impact described is passwordless association to the network, while the WPA3 key recovery and pre-auth reboot claims imply the bug sits deep in the driver&\#x27;s handshake handling rather than in a configuration mistake.

telegram · zaihuapd · Dec 12, 15:44

**Background**: WPA2 and WPA3 are the Wi-Fi Alliance security standards that encrypt traffic between a device and an access point; WPA3 replaced WPA2&\#x27;s pre-shared-key handshake with SAE \(Simultaneous Authentication of Equals\) specifically to resist offline password guessing and key-recovery attacks. On many consumer routers the Wi-Fi functionality is not implemented in mainline Linux but in a vendor-supplied closed-source driver — here MediaTek&\#x27;s mt\_wifi — which is rarely audited by outsiders and is updated only when the chipmaker ships new firmware. The GL.iNet GL-MT6000, sold as the Flint 2, is a Wi-Fi 6 router that ships with OpenWrt, but its Wi-Fi stack still depends on that proprietary MediaTek driver.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-ASUS-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi-Fi password may not protect some MediaTek ... - Notebookcheck</a></li>
<li><a href="https://forum.gl-inet.com/t/new-mediatek-closed-source-wi-fi-driver-vulnerability-found/73857">[ New Mediatek closed-source Wi-Fi driver vulnerability found ]</a></li>
<li><a href="https://runtimewire.com/article/researcher-finds-mediatek-fix-absent-from-all-7-6-x-vendor-firmware-he-checked">Researcher reports MediaTek Wi-Fi authentication bypass on GL ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#Wi-Fi`, `#MediaTek`, `#WPA3`, `#vulnerability`

---

<a id="item-3"></a>
## [Cryptography Researchers Urge Anthropic and OpenAI to Open Frontier Models for Vulnerability Research](https://cryptography-letter.ai/) ⭐️ 7.0/10

On December 11, more than 100 cryptography researchers, including Martin Hellman and Bruce Schneier, published an open letter asking Anthropic and OpenAI to give the cryptography community access to frontier models under narrow anti-misuse safeguards for defensive cryptanalysis. The letter followed Anthropic&\#x27;s move to prevent Claude users from devising ways to break commonly used cryptography or solve related complex math problems. If defenders are locked out while attackers can use other models, the policy may asymmetrically advantage malicious actors and slow the discovery of weaknesses in widely deployed cryptographic standards. The dispute also highlights a broader governance question for AI labs: how to prevent abuse without denying legitimate security researchers access to the most capable models. The letter asks for access under narrow safeguards against misuse rather than unrestricted release, framing defensive cryptanalysis as a public-interest use of frontier models. Anthropic reportedly restricted Claude from helping users break commonly used cryptography or solve complex math that underpins much of cybersecurity, while both companies have said AI has exposed weaknesses in some common cryptographic methods.

telegram · zaihuapd · Dec 12, 05:23

**Background**: Frontier models are the most capable AI systems from labs such as Anthropic and OpenAI, and they are increasingly used for complex technical work, including mathematical reasoning and code analysis. Cryptanalysis is the study of cryptographic algorithms for weaknesses, and defensive vulnerability research aims to find and fix flaws before attackers exploit them. The open letter argues that restricting such research at major AI labs may not stop determined attackers, who can turn to other models or tools, but it can slow legitimate defenders.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/">Scientists call out Anthropic , OpenAI , saying preventing AI from code...</a></li>
<li><a href="https://updater.news/cryptographers-urge-openai-anthropic-to-lift-ai-limits/">Cryptographers urge OpenAI , Anthropic to lift AI limits - Updater News</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cryptography`, `#vulnerability research`, `#open models`, `#AI policy`

---

<a id="item-4"></a>
## [Huawei expects 2026 revenue to top 1 trillion RMB as Ascend shipments pass 1 million](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun told the company&\#x27;s 2026 Global Core Supply Partner Conference that Huawei&\#x27;s 2026 revenue is expected to exceed 1 trillion RMB for the first time, with overall performance beating expectations. He also said Ascend chip shipments had already passed one million units this year — above the company&\#x27;s early-2026 forecast — and projected roughly tenfold Ascend growth over the next five years. The disclosure gives a rare public data point on the actual scale of Huawei&\#x27;s AI accelerator business, which has become the leading domestic substitute for Nvidia GPUs inside China as US export controls restrict access to advanced American chips. If Ascend shipments really scale tenfold in five years, Huawei would become a far more serious competitor in the global AI hardware market and a key supplier underpinning China&\#x27;s large-model training capacity. Xu said Ascend chips will move to an almost annual cadence with computing power doubling each generation, though Huawei did not break down the revenue figure or the mix of chips behind the million-unit shipment number. Independent tests of the current Ascend 950PR put it at roughly 1.56 PFLOPS on FP4 — ahead of Nvidia&\#x27;s H20 on raw low-precision compute but well behind on memory bandwidth, which remains a supply and performance constraint.

telegram · zaihuapd · Dec 12, 06:17

**Background**: Huawei&\#x27;s chip design unit HiSilicon has been cut off from TSMC and other advanced foundries since the company was placed on the US Entity List in 2019, so Ascend processors are now produced on domestic manufacturing lines. The Ascend family covers both AI training and inference, and Huawei pairs the chips with its in-house CANN software stack and Atlas SuperPoD systems that link thousands of chips together to compensate for per-chip shortfalls. Revenue of 1 trillion RMB \(roughly $140 billion\) would put Huawei roughly on par with the largest global technology companies by sales.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1376100.shtml">Huawei eyes tenfold Ascend AI growth in five years as ...</a></li>
<li><a href="https://tech-insider.org/huawei-ascend-950pr-ai-chip-nvidia-china-2026/">Huawei Ascend 950PR: 1.56 PFLOPS, 2.8x H20 Explained</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/09/22/huawei-pulls-ascend-960-ai-chip-forward-to-q1-2027-to-take-on-nvidia/">Huawei Pulls Ascend 960 AI Chip Forward To Q1 2027 ... - Forbes</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#Ascend`, `#AI chips`, `#semiconductors`, `#industry news`

---

<a id="item-5"></a>
## [Japan&\#x27;s SECOM CA issued 1.01 million certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla disclosed in Bugzilla report 2096366 that SECOM Trust Systems, a Japanese certificate authority, generated subscriber certificate serial numbers in one of its issuance environments using Java&\#x27;s SHA1PRNG explicitly seeded with a time-dependent value derived from the CA system&\#x27;s startup time, making the serial numbers reproducible. SECOM replaced the generator and removed the time-dependent seed on November 5, 2026; 1.01 million certificates were affected, and as of November 30, 2026, 143,179 of them were still valid. Predictable serial numbers break a core assumption of PKI — that every certificate issued by a CA is uniquely and unpredictably identifiable — which can enable serial-number collisions and complicate revocation and blocklisting decisions for relying parties. The case also highlights how Mozilla, as a root-store operator, polices CA behavior through mandatory incident reporting and public Bugzilla tracking, and it echoes a similar finding against SSL.com, suggesting a recurring class of RNG-seeding bugs in CA infrastructure. The flaw was found by a third-party researcher and reported by Mozilla on October 30, 2026; only certificates issued from the affected environment before the November 5 fix are impacted, and roughly 143,000 of them remained unexpired at the end of November. The underlying issue is the same pattern seen in the SSL.com case \(Bugzilla 2096692\), where serial numbers of nine CA certificates signed between 2016 and 2017 could be reproduced from time-seeded Java SHA1PRNG streams.

telegram · zaihuapd · Dec 12, 13:39

**Background**: A certificate authority \(CA\) is a trusted entity that signs digital certificates binding a public key to a domain or identity; browsers and operating systems only accept certificates chained to roots in their trust stores. Every certificate carries a serial number that must be unique within the CA and, per the CA/Browser Forum Baseline Requirements, generated with a cryptographically secure random number generator with sufficient entropy — the serial number is what revocation lists \(CRLs\) and OCSP responses use to identify a specific certificate. Java&\#x27;s SHA1PRNG is a deterministic pseudo-random generator: if it is seeded with a predictable value such as a startup timestamp, anyone who knows the seed can regenerate the same output stream. Mozilla oversees CAs in its root program through the CCADB and public Bugzilla incidents, and repeated or serious misissuance can ultimately lead to removal from the trust store.

<details><summary>References</summary>
<ul>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096366">2096366 - SECOM: Predictable subscriber certificate serial ...</a></li>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096692">2096692 - SSL.com: Certificate serial numbers generated from ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator">Cryptographically secure pseudorandom number generator</a></li>

</ul>
</details>

**Tags**: `#PKI`, `#certificate security`, `#RNG`, `#Mozilla`, `#CA incident`

---

<a id="item-6"></a>
## [OpenFreeMap Says GitHub Sponsors Bug Inverted Fees, Swallowing ~$5,400 in Donations](https://hyperknot.com/blog/github-sponsors-fee-bug/) ⭐️ 6.0/10

On December 10, OpenFreeMap reported that since its first one-time sponsorship in September 2024, GitHub Sponsors has booked roughly $5,400 of sponsorship money as platform fees, including more than $4,200 in individual donations that were charged a 100% fee instead of the intended 0%. In one illustrative case, a $1,000 organizational sponsorship paid out only $60 to the maintainer — exactly the 6% fee that should have been deducted, suggesting the donation and fee amounts were swapped. GitHub Sponsors is one of the most widely used channels for sustaining open source work, so a bug that silently converts donations into fees strikes directly at maintainer trust in the platform. For small projects like OpenFreeMap, which depend on a handful of contributions, losing thousands of dollars to an accounting inversion can be an existential funding gap rather than a rounding error. The published receipt shows a $1,000.00 &quot;Sponsorship Fees&quot; line against a $60.00 &quot;Sponsorship Amount&quot; for a $1,060.00 total charge, meaning the sponsor was billed in full while the maintainer received only the fee-sized slice. OpenFreeMap says it has filed a support ticket and is advising supporters to switch to monthly sponsorships until the issue is resolved, since the bug appears tied to one-time payments.

telegram · zaihuapd · Dec 12, 02:04

**Background**: OpenFreeMap is a free, open-source map tile service built on OpenStreetMap data that lets developers display custom maps on websites and apps without API keys, cookies, or registration, and it can be self-hosted or used via a public instance. GitHub Sponsors is GitHub&\#x27;s built-in funding tool through which users and companies send recurring or one-time payments to maintainers; the platform has long advertised that individual sponsorships carry no platform fee, while organizational sponsorships may be subject to a percentage cut. A fee-inversion bug therefore means the two numbers in that calculation — the donation and the fee — are applied the wrong way round.

<details><summary>References</summary>
<ul>
<li><a href="https://hyperknot.com/blog/github-sponsors-fee-bug/">GitHub Sponsors took a $1,000 fee on a $1,000 donation</a></li>
<li><a href="https://news.ycombinator.com/item?id=50837118">GitHub Sponsors took a $1k fee on a $1k donation | Hacker News</a></li>
<li><a href="https://openfreemap.org/">OpenFreeMap: Free Open-Source Map Tiles for Websites and Apps</a></li>

</ul>
</details>

**Discussion**: The issue gained traction on Hacker News, where a GitHub staff member replied that the company had identified a bug affecting a small number of one-time GitHub Sponsors payments that can cause maintainers to receive less than intended, and that it is working on a fix and assessing how many past payments were affected.

**Tags**: `#open-source`, `#github-sponsors`, `#funding`, `#platform-bug`, `#oss-sustainability`

---

<a id="item-7"></a>
## [OpenAI Commercial Revenue Said to Be 42% Short of Q4 Target](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 6.0/10

According to The Wall Street Journal, as of November 2026 nearly every part of OpenAI&\#x27;s business — from consumer subscriptions to enterprise sales — is tracking behind internal fourth-quarter revenue expectations, with commercial product revenue still 42% below the company&\#x27;s own quarterly target. OpenAI executives reportedly acknowledged that GPT-6.2 Astra drew a weaker-than-expected market response, and the company is hoping a new model launch will pull revenue growth back up. The shortfall lands at an awkward moment: OpenAI is absorbing enormous infrastructure spending and facing tougher competition from Anthropic while reportedly preparing for a possible public listing, so a missed quarter directly complicates that story for investors. It also undercuts the assumption that each flagship model release reliably converts into new revenue, a signal that matters for every AI lab and for enterprises budgeting around OpenAI&\#x27;s roadmap. The 42% figure refers to internal targets rather than audited results, and separate reporting \(Sina Finance, citing people familiar with the matter\) described overall fourth-quarter revenue as roughly 20% below internal goals, suggesting the 42% gap is specific to the commercial-product segment. Note also that OpenAI has not formally announced GPT-6.2 Astra — some API aggregator sites still list it as an unconfirmed, rumored model — so details like pricing, context window and availability should be treated cautiously.

telegram · zaihuapd · Dec 12, 02:23

**Background**: OpenAI&\#x27;s revenue comes from several streams: consumer ChatGPT subscriptions, API usage billed per token, and enterprise/team licensing — the &quot;commercial products&quot; referred to here. The company has been spending heavily on data centers and compute, with Chinese financial media reporting an expected 2026 cash burn of around $45 billion, well above earlier plans, which makes revenue growth critical to its finances and to any IPO. Model naming like &quot;GPT-6.2 Astra&quot; sits in a fast-moving release cadence where new flagships are the main lever for re-accelerating paid usage and upgrades.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.sina.com.cn/stock/usstock/c/2026-12-04/doc-inkaxtcn9863034.shtml">OpenAI年末力促增收，营收仍低于内部目标_新浪财经_新浪网</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-12-02/doc-inkatmfi2656222.shtml">OpenAI，明年营收有望增两倍_新浪财经_新浪网</a></li>
<li><a href="https://anyrouter.dev/model/openai/gpt-6.2-astra">GPT - 6 . 2 Astra · OpenAI · pricing &amp; API · AnyRouter</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI business`, `#revenue`, `#GPT-6.2`, `#tech industry`

---

<a id="item-8"></a>
## [OpenAI Reportedly Eyes Early 2027 IPO](https://www.businessinsider.com/openai-to-aim-for-a-first-half-of-2027-2026-12) ⭐️ 6.0/10

OpenAI has reportedly told IPO-industry participants that it is working toward a listing in the first half of 2027, with people familiar with recent management discussions saying the company&\#x27;s private goal is to be ready for an early-year debut. The report follows public comments from CFO Sarah Friar and President Greg Brockman that an OpenAI IPO at some point in 2027 is fairly likely. An OpenAI IPO would be one of the largest and most closely watched tech listings in years, and its timing shapes how the company funds compute buildouts and how investors value the broader AI sector. A 2027 target also gives rivals and partners a clearer signal about OpenAI&\#x27;s transition from a capped-profit startup into a public company with quarterly disclosure obligations. The report is speculative and based on unnamed sources, and the company has not confirmed any filing timeline. The listed valuation would reportedly need to exceed the $1.25 trillion mark set during its recent funding round, a high bar that makes the schedule sensitive to market conditions.

telegram · zaihuapd · Dec 12, 02:49

**Background**: An IPO, or initial public offering, is the process by which a private company sells shares to the public and lists on a stock exchange, which brings large capital inflows but also disclosure and reporting duties. OpenAI began as a nonprofit research lab, later created a capped-profit arm to raise outside investment, and has since restructured amid massive spending on data centers and chips, all of which makes a public listing a major governance milestone.

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#business news`, `#2027`

---

<a id="item-9"></a>
## [Kimi and Huawei Ascend complete supernode training and inference adaptation for K3.1 Pro](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 6.0/10

According to Science and Technology Innovation Board Daily \(科创板日报\) reporting from the 2026 Ascend Open Source Software Conference on December 12, Moonshot AI&\#x27;s Kimi and Huawei Ascend have completed training and inference adaptation plus joint optimization of the K3.1 Pro large model on Ascend supernodes \(SuperPoD\). The two sides finished first-day inference adaptation and validated LoRA fine-tuning on a 128-card Ascend Atlas 950 SuperPOD. This is a significant ecosystem milestone for China&\#x27;s domestic AI infrastructure: one of the country&\#x27;s most prominent open-weight frontier models now runs both inference and training workloads on Huawei&\#x27;s Ascend supernode stack rather than relying on Nvidia GPUs. If the adaptation holds up at scale, it strengthens the case that Chinese model developers can train and serve large models on a fully domestic compute stack. The disclosed details are thin — the announcement gives no benchmark numbers, throughput or scaling-efficiency figures, and the validated training workload is only LoRA fine-tuning on a 128-card Atlas 950 SuperPOD, far below the thousands-of-cards scale the supernode architecture is designed for. Full-parameter pre-training results and inference performance comparisons against GPU baselines were not mentioned.

telegram · zaihuapd · Dec 12, 09:07

**Background**: Kimi K3.1 Pro is Moonshot AI&\#x27;s flagship agent-oriented multimodal model, with roughly 2.8 trillion total parameters and about 104 billion activated per token and a context window of around 1 million tokens; the company released open weights on Hugging Face after its October launch. An Ascend supernode \(SuperPoD\) is not a single chip but a system that links many servers via high-speed interconnect with unified memory addressing — Huawei&\#x27;s Atlas 950 SuperPoD is designed for trillion-parameter training and high-concurrency inference, supporting up to 8192 Ascend NPUs, and a 1024-card unit debuted at WAIC 2026. Software support comes from Huawei&\#x27;s CANN stack, which handles CPU-NPU pooled scheduling and is optimized for MoE architectures like the one K3.1 Pro uses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.huawei.com/cn/news/2026/7/atlas-950-superpod">昇腾950超节点真机亮相2026世界人工智能 ... - Huawei</a></li>
<li><a href="https://blog.csdn.net/c36_7/article/details/163081581">华为Atlas 950超节点架构揭秘_atlas 950 superpod 详细文档-CSDN博客</a></li>
<li><a href="https://www.nodeseek.com/post-1032144-1">月 之 暗 面 开源 Kimi K 3 . 1 Pro 权重</a></li>

</ul>
</details>

**Tags**: `#Kimi`, `#Huawei Ascend`, `#LLM infrastructure`, `#training/inference`, `#LoRA`

---