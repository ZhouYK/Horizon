---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31 23:02:59 +0000
lang: en
report: default
---

> From 70 items, 7 important content pieces were selected

---

1. [Five US Agencies Push Faster Post-Quantum Migration; NIST Bans Sub-384-Bit Curves After 2027](#item-1) ⭐️ 8.0/10
2. [ReconX 发现逾 2000 个网站植入针对 iPhone 的攻击工具](#item-2) ⭐️ 8.0/10
3. [Anthropic says it blocked hacking attempts similar to Google Gemini breach](#item-3) ⭐️ 7.0/10
4. [Musk says new Grok model beats all public frontier models on some benchmarks, calls it Grok 5](#item-4) ⭐️ 6.0/10
5. [China mandates cross-brand contact exchange and privacy defaults for kids&\#x27; smartwatches](#item-5) ⭐️ 6.0/10
6. [Anthropic Hit With US Federal Class Action Over Claude Desktop &quot;Spyware&quot;](#item-6) ⭐️ 6.0/10
7. [Trump Signs Law Banning China-Linked Cars in the US Until at Least 2042](#item-7) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Five US Agencies Push Faster Post-Quantum Migration; NIST Bans Sub-384-Bit Curves After 2027](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

On December 30, five U.S. government agencies, including the NSA, issued a joint statement calling for accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day to deprecate elliptic-curve algorithms under 384 bits \(such as P-256 and Ed25519\), which become disallowed after December 31, 2027. The statement flags DSA, legacy Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and in need of immediate mitigation, and the guidance also deprecates RSA after the end of 2028 with a proposed full ban by the end of 2032. These are concrete, near-term deadlines rather than long-range aspirations, so any organization serving U.S. government or regulated customers must now plan certificate, TLS, code-signing, and key-exchange changes well before 2027. It effectively compresses the migration window for widely deployed primitives like P-256 and Ed25519, which underpin a large share of today&\#x27;s TLS certificates, SSH keys, and hardware roots of trust. The guidance deprecates sub-384-bit elliptic curves now and bans them after December 31, 2027, while RSA-family algorithms are deprecated after the end of 2028 and slated for full prohibition by the end of 2032. Pairing-based cryptography, DSA, and deprecated Diffie-Hellman groups are treated as the most urgent risks requiring immediate mitigation, and hybrid deployments combining quantum-safe algorithms with traditional ones \(such as ML-KEM with X25519 or P-384\) remain permitted in the NSA&\#x27;s CNSA 2.0 framework.

telegram · zaihuapd · Dec 31, 01:54

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break today&\#x27;s RSA and elliptic-curve cryptography using Shor&\#x27;s algorithm; the harvest-now-decrypt-later threat means data encrypted today with quantum-vulnerable algorithms may later be compromised. In August 2024 NIST finalized its first three PQC standards — FIPS 203 \(ML-KEM, a lattice-based key encapsulation mechanism\), FIPS 204 \(ML-DSA, a lattice-based signature scheme\), and FIPS 205 \(SLH-DSA, a hash-based signature fallback\). Alongside the standards, NSA&\#x27;s CNSA 2.0 defines which algorithms national security systems must adopt and on what timeline, and NIST IR 8547 lays out the deprecation and disallowance schedule for quantum-vulnerable algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://protect.computer/news/2026-12-31-nist-nsa-accelerate-p256-ed25519-deprecation/">NIST Deprecates P-256 and Ed25519, With a Cutoff at End of 2027</a></li>
<li><a href="https://quantumsequrity.com/blog/cnsa-2-0-timeline-detailed">CNSA 2.0 Timeline: Every Deadline From 2027 to 2035</a></li>
<li><a href="https://www.ciphermap.io/blog/nist-ir-8547-final-and-cnsa-2-0-jan-2027-enterprise-checklist">NIST IR 8547 Final &amp; CNSA 2 . 0 Jan 2027 Readiness... — CipherMap</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic curve cryptography`, `#security compliance`

---

<a id="item-2"></a>
## [ReconX 发现逾 2000 个网站植入针对 iPhone 的攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX reports that over 2,000 websites have been implanted with zero-click iPhone attack tools \(DarkSword, Coruna\) that compromise iOS 18.4–18.7.2 devices on mere page visit, with attackers also probing iOS 26.

telegram · zaihuapd · Dec 31, 07:55

**Tags**: `#security`, `#iOS`, `#zero-click-exploit`, `#malware`, `#web-security`

---

<a id="item-3"></a>
## [Anthropic says it blocked hacking attempts similar to Google Gemini breach](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Reuters reported on December 30 that, according to a person familiar with the matter, Anthropic detected and blocked attempts to intrude on its systems that resembled the breach Google disclosed a day earlier. Anthropic said there is no indication anything was stolen — source code, customer and employee data, models, and model weights were all unaffected. Google had said attackers stole the code for two newly released Gemini models between December 24 and 25. Two of the world&\#x27;s leading AI labs reporting intrusion attempts within days of each other points to a broader targeting of frontier AI assets, where stolen source code or model weights could translate directly into competitive and security risk. The incident is likely to accelerate security investment across the industry, with Anthropic already saying it will raise security as a priority in January. The report relies on an unnamed source and carries no technical detail about the attack vector, and Anthropic itself has not issued a formal confirmation beyond CEO Dario Amodei&\#x27;s same-day remarks that the company had avoided this week&\#x27;s attacks. Notably, the disclosure distinguishes between model code and model weights, the latter being the trained parameters that effectively represent the model&\#x27;s capabilities.

telegram · zaihuapd · Dec 31, 05:00

**Background**: Anthropic is an AI safety and research company that develops the Claude family of models, while Google develops the competing Gemini models; both treat their code and model internals as closely guarded intellectual property. Model weights are the numerical parameters learned during training — in effect, the billions of numbers that store what a model knows and how it behaves, which is why controlling access to them is a core security concern for AI labs. Stealing source code or weights is therefore treated as a far more serious event than a typical corporate breach, and AI companies increasingly rely on layered access controls to protect these assets.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E5%BC%80%E6%94%BE%E6%9D%83%E9%87%8D">开放权重 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.ultralytics.com/zh/glossary/model-weights">模型权重：神经网络学到了什么 | Ultralytics</a></li>
<li><a href="https://www.anthropic.com/">Home \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#industry news`

---

<a id="item-4"></a>
## [Musk says new Grok model beats all public frontier models on some benchmarks, calls it Grok 5](https://x.com/elonmusk/status/2138440381725319215) ⭐️ 6.0/10

On December 31, Elon Musk said on X that a new Grok model has surpassed all publicly released frontier models on some real-world Tesla and SpaceX engineering benchmarks and is still improving, adding that calling it Grok 5 is reasonable. He said a Grok 5 beta is open to a small group of users to gather feedback on rough edges, but disclosed no benchmark names or scores. If substantiated, a model leading on engineering-focused evaluations would strengthen xAI&\#x27;s position among frontier developers and sharpen competition with OpenAI, Google, and Anthropic ahead of a Grok 5 launch. Musk&\#x27;s framing of Tesla and SpaceX workloads suggests xAI is emphasizing applied engineering and reasoning tasks rather than public leaderboards. The announcement includes no benchmark names, scores, evaluation methodology, or comparison baselines, so the claim cannot be independently verified, and the benchmarks referenced are Tesla and SpaceX internal engineering tests rather than widely used public ones. The beta is limited to a small group of users, and no release date or availability roadmap was given.

telegram · zaihuapd · Dec 31, 02:40

**Background**: Frontier models are the most advanced general-purpose AI systems, capable of reasoning, multimodal generation, and agentic workflows, and they are typically compared using standardized public benchmarks. xAI has shipped multiple generations of Grok since late 2023, with its current lineup built around the Grok 4 family. Claims of superiority are hard to assess without published methodology, which is why the AI community increasingly stresses reproducible, domain-specific evaluations over vendor statements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>
<li><a href="https://suprmind.ai/hub/grok/">Grok by xAI : Complete Guide to Models , Features and... - Suprmind</a></li>
<li><a href="https://www.databricks.com/blog/best-practices-and-methods-llm-evaluation">Best Practices and Methods for LLM Evaluation - Databricks</a></li>

</ul>
</details>

**Tags**: `#xAI`, `#Grok 5`, `#LLM`, `#AI benchmarks`, `#industry news`

---

<a id="item-5"></a>
## [China mandates cross-brand contact exchange and privacy defaults for kids&\#x27; smartwatches](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 6.0/10

China&\#x27;s mandatory national standard GB 46859-2025, &quot;Safety Technical Requirements for Children&\#x27;s Smartwatches,&quot; takes effect on January 1, 2027, meaning every children&\#x27;s watch produced, sold, or imported from that date must comply. It requires watches of different brands to be able to exchange phone numbers and nicknames, and mandates that microphone, camera, and location permissions stay off by default until a parent consents. The standard was approved and published on December 2, 2025 by the State Administration for Market Regulation and the Standardization Administration. Because this is a mandatory GB standard rather than a voluntary recommendation, non-compliant products can be blocked from the market, giving the interoperability requirement real teeth against the closed, brand-locked &quot;friends&quot; ecosystems that have dominated China&\#x27;s children&\#x27;s watch market. A government-mandated cross-brand contact exchange is unusual globally and could reshape how vendors compete — shifting the battle from locking in social graphs to device features and services. The standard applies to watches used by children aged 3 and up to under 14, and covers appearance safety, flame retardancy, waterproofing, and chemical properties alongside the digital requirements; it also requires bluetooth-equipped models to implement cross-brand number/nickname exchange technically. Experts note an important caveat: exchanging a number and nickname only establishes basic contact information for voice calls and SMS, and does not mean automatically becoming &quot;friends&quot; on a social platform. Some vendors — including Huawei, Xiaomi, 360, Honor, and Xiaoxun — have already rolled out cross-brand contact exchange during the transition period, with Xiaotiancai adapting its Z12 model via Bluetooth.

telegram · zaihuapd · Dec 31, 03:54

**Background**: In China&\#x27;s standards system, &quot;GB&quot; designates a mandatory national standard and &quot;GB/T&quot; a recommended one; mandatory GB standards are generally backed by product market-access requirements, so they function as binding rules for manufacturers. Children&\#x27;s smartwatches are a large, socially-driven category in China, and market leader Xiaotiancai has long been criticized for a closed ecosystem in which children can only add friends on the same brand of device, pressuring parents to buy a particular brand. The new standard sets a minimum interoperability floor rather than a full social-platform integration.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1092956763_121106884">儿童手表首部强制性国标 GB 46859—2025 深度解读</a></li>
<li><a href="https://post.smzdm.com/p/apqv5627/">门店说的“明年就能 跨 品 牌 加好友”，我对着GB46859... | 什么值得买</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#IoT security`, `#privacy`, `#wearables`, `#standards`

---

<a id="item-6"></a>
## [Anthropic Hit With US Federal Class Action Over Claude Desktop &quot;Spyware&quot;](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 6.0/10

Two consumers filed a proposed nationwide class action against Anthropic in the U.S. District Court for the Northern District of California on December 30 \(case No. 3:26-cv-17205\), alleging that Claude Desktop runs server-authorized device inspections without users&\#x27; informed consent. The 56-page complaint raises 11 legal claims, including invasion of privacy, violation of the California constitutional right to privacy, breach of the implied covenant of good faith, fraudulent concealment, and unfair competition, and seeks damages, restitution, punitive damages, and injunctive relief. The suit tests whether an AI vendor can rely on server-side authorization to inspect client devices, a question that could set expectations for consent and transparency across desktop AI assistants. It also lands amid broader scrutiny of how AI companies collect telemetry, with plaintiffs seeking an order barring Anthropic from using collected data to link or restrict user accounts. The complaint&\#x27;s central allegation is blunt: &quot;Before running the inspection, Claude Desktop did ask for permission — it asked Anthropic, but it never asked the user,&quot; arguing that server-side authorization strips users of their right to know and to choose. The plaintiffs also want a court order requiring separate, informed user authorization before any future device inspections; the case is at the pleading stage, so none of the allegations has been proven.

telegram · zaihuapd · Dec 31, 05:23

**Background**: The suit follows public backlash over a Claude Desktop device-fingerprinting mechanism that a researcher uncovered, described as an extensive data-collection module internally called &quot;Umber Finch,&quot; which collected details such as runtime environment, loaded modules, and debugging characteristics. Anthropic subsequently disabled the mechanism for Windows and macOS after critics labeled it &quot;spyware,&quot; saying the collection had been a test. California&\#x27;s constitutional privacy claim generally requires a legally protected privacy interest, a reasonable expectation of privacy, and a serious invasion, while the state&\#x27;s Unfair Competition Law \(Business and Professions Code §§ 17200 et seq.\) covers unlawful, unfair, or fraudulent business practices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner">Anthropic removes Claude feature that silently scanned your devices</a></li>
<li><a href="https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/">Anthropic Faces Backlash After Confirming Claude Desktop Spying</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#class action lawsuit`, `#consumer protection`

---

<a id="item-7"></a>
## [Trump Signs Law Banning China-Linked Cars in the US Until at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 6.0/10

On December 30, President Trump signed legislation passed by Congress that bars China-linked automobiles, along with the associated software and connected-vehicle hardware, from being imported, manufactured, or sold in the United States until at least 2042. A separate prohibition covering Chinese heavy trucks and buses takes effect by 2032, and the Commerce Department is empowered to extend the ban indefinitely while imposing civil penalties for violations. The law effectively closes the US market to Chinese automakers and their suppliers for a generation, locking in a structural decoupling of the automotive supply chain across software, sensors, and networking components rather than just finished vehicles. It will force global automakers and importers to re-certify supply chains and could reshape competitive dynamics in connected and autonomous vehicle technology. The legislation cites national security and employment grounds, and unlike a temporary tariff or executive order, its statutory 2042 horizon means only an act of Congress or a Commerce Department extension decision can alter it, with civil monetary penalties as the enforcement lever. Coverage targets vehicles with Chinese-linked software or connected-vehicle hardware, while heavy trucks and buses face a near-term 2032 deadline.

telegram · zaihuapd · Dec 31, 07:18

**Background**: Modern vehicles are effectively networked computers: they ship with Vehicle Connectivity Systems \(VCS\) for cellular and Wi-Fi communication and Automated Driving Systems \(ADS\) that rely on sensors and remote data links, which raises concerns that a foreign-linked manufacturer could be compelled to share data or allow remote access. The Commerce Department&\#x27;s Bureau of Industry and Security already issued a final rule in January 2025 restricting imports and sales of China- or Russia-linked connected vehicles and their hardware and software, effective March 17, 2025. Congress has now converted that regulatory approach into a long-term statute, extending the restrictions to at least 2042.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Connected_Vehicle_Security_Act">Connected Vehicle Security Act - Wikipedia</a></li>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV)</a></li>
<li><a href="https://www.gibsondunn.com/bis-connected-vehicles-rule-effective-as-of-march-17-2025/">BIS Connected Vehicles Rule Effective as of March 17, 2025</a></li>

</ul>
</details>

**Tags**: `#policy`, `#automotive`, `#china-us-relations`, `#connected-vehicles`, `#supply-chain`

---