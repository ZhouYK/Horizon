---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16 23:03:42 +0000
lang: en
report: default
---

> From 192 items, 8 important content pieces were selected

---

1. [Four US states sue OpenAI, Anthropic, Meta and Chinese AI firms over safety](#item-1) ⭐️ 8.0/10
2. [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE Flaw \(CVSS 9.8\)](#item-2) ⭐️ 8.0/10
3. [Anthropic runs ~43,000 concurrent internal Claude agents, about 8x its headcount](#item-3) ⭐️ 7.0/10
4. [Google Launches Gemini Decision 2 and Music Model Lyria 4](#item-4) ⭐️ 7.0/10
5. [Google Brings Background Computer Use to Free Gemini Mac Users](#item-5) ⭐️ 6.0/10
6. [ByteDance&\#x27;s Doubao Work hits 12M weekday DAU; combined Feishu enterprise ARR tops RMB 6.5B](#item-6) ⭐️ 6.0/10
7. [Xiaomi RF Team Returns to IEDM 2026 with Low-Voltage GaN 6G Power Amplifier](#item-7) ⭐️ 6.0/10
8. [Apple and Micron Sign $8.5B Deal for US-Made Modem Memory](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Four US states sue OpenAI, Anthropic, Meta and Chinese AI firms over safety](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico and New Hampshire filed suit Wednesday in the federal district court in Rhode Island against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI \(月之暗面\) and Zhipu AI \(智谱\). The states are seeking court-mandated independent safety oversight, a finding that companies are liable for harms caused by their models, whistleblower protections, and a preliminary injunction barring the US companies from training or releasing frontier models until they can prove their systems are safe enough. This is the first coordinated multi-state legal action aimed at both American and Chinese frontier AI labs at once, and it attacks the core of AI development — the training and release of frontier models — rather than only downstream harms. If a court grants even part of the requested injunction, it could set a precedent for state-level AI regulation in the absence of comprehensive federal rules and reshape how labs pace releases and document safety testing. The four attorneys general argue that AI companies should not be their own safety inspectors and that competitive pressure is no excuse for endangering the public. Securing a preliminary injunction in federal court is a high bar: under Rule 65 of the Federal Rules of Civil Procedure the movant must post a security bond, and courts apply the four-factor balancing test set out in Winter v. Natural Resources Defense Council \(2008\), including likelihood of success on the merits and irreparable harm.

telegram · zaihuapd · Dec 16, 15:33

**Background**: So-called frontier models are the most capable systems a lab has built, such as OpenAI&\#x27;s GPT series, Anthropic&\#x27;s Claude, Google&\#x27;s Gemini or China&\#x27;s DeepSeek, Kimi \(Moonshot AI\) and GLM \(Zhipu AI\); because they are the most powerful, they are the focus of safety scrutiny. In the United States, attorneys general are the chief law-enforcement officers of their states and can sue companies for consumer protection, public nuisance or similar state-law claims, which is why state AGs have become a major channel for tech regulation when federal legislation stalls. A preliminary injunction is a temporary court order that freezes a defendant&\#x27;s conduct while a lawsuit proceeds, and it can remain in place for months or years before trial.

<details><summary>References</summary>
<ul>
<li><a href="https://www.law.cornell.edu/rules/frcp/rule_65">Rule 65. Injunctions and Restraining Orders | Federal Rules ...</a></li>
<li><a href="https://www.moonshot.ai/">Welcome to Moonshot AI . Our mission is to seek the optimal...</a></li>
<li><a href="https://chaintechdaily.com/2026/07/28/openai-anthropic-push-30-day-review-for-frontier-ai-models/">OpenAI, Anthropic push 30-day review for frontier AI models</a></li>

</ul>
</details>

**Tags**: `#AI Regulation`, `#AI Safety`, `#Litigation`, `#Policy`, `#Frontier Models`

---

<a id="item-2"></a>
## [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE Flaw \(CVSS 9.8\)](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, nicknamed Oracle24Shell, a roughly 24-year-old flaw in the Oracle XML DB component that lets an unauthenticated attacker execute system commands over the network. The bug affects Oracle Database 19.3–19.32, 21.3–21.24 and 23.4.0–23.26.3 \(including the Free edition\) and is rated CVSS 9.8. Because the flaw needs no credentials and is reachable through both the standard web interfaces and the default 1521 database listener, any internet- or intranet-exposed Oracle instance is a potential target, which matters enormously for the large enterprises and ERP systems that still run Oracle Database. Circulating technical analysis and third-party exploit code lower the bar for attackers, making prompt patching or network restriction urgent. The root cause is an integer underflow during parsing of HTTP authentication headers that leads to an out-of-bounds write, and Crucially the attack does not leave the usual failed-login audit trail. Oracle 19c and 23ai should be upgraded to 19.33 and 23.26.4 or later respectively, while 21c requires the December patch; discontinued releases such as 9.2 and 10.2 share the same underlying defect but will get no official fix.

telegram · zaihuapd · Dec 16, 16:25

**Background**: Oracle XML DB is a built-in Oracle Database component that stores and processes XML documents and also handles web requests, meaning part of its code parses incoming HTTP traffic before a user is authenticated. The Oracle Net Listener on port 1521 is the default process that accepts client connection requests on a database server, so an exploitable flaw that can be reached through it exposes databases even where web-facing components are locked down. Pre-authentication remote code execution is the most severe class of database vulnerability because it turns a single network packet into full command execution on the database host.

<details><summary>References</summary>
<ul>
<li><a href="https://www.securitylab.ru/news/585652.php">24 года без пароля. В Oracle Database нашли уязвимость, которая...</a></li>
<li><a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html">Configuring and Administering Oracle Net Listener Oracle 1521 端口完整指南：监听器、连接测试、安全配置、生产验证与... Oracle数据库 TNS配置解读(tnsnames.ora &amp; listener.ora ) Configuring and Administering Oracle Net Listener oracle监听器（listener）配置心得 - CSDN博客 1521, 1522-1529 - Oracle TNS Listener 渗透测试 - HackTricks ORACLE telnet 1521 不通及ORA-12514: TNS: 监听程序当前无法识别连接...</a></li>
<li><a href="https://infinisynapse.cn/zh/blog/port-1521">Oracle 1521 端口完整指南：监听器、连接测试、安全配置、生产验证与...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#oracle-database`, `#CVE`, `#remote-code-execution`

---

<a id="item-3"></a>
## [Anthropic runs ~43,000 concurrent internal Claude agents, about 8x its headcount](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

In a report published December 15, Anthropic said that as of October 2026 roughly 43,000 Claude agents were running concurrently on its most-used internal agent platform, against a workforce of about 5,300 employees. About three-quarters of those agents operate in teams of at least 10, and the share of complex, open-ended work the agents handle successfully rose from 5% in March to 41% in October. These are unusually concrete, production-scale numbers for agentic systems, and they are likely to become a reference point in debates about AI-driven software automation and AI R&amp;D automation. They also offer a preview of enterprise adoption patterns in which agents, not people, make up the bulk of the workers executing tasks. Anthropic reports that its agents can complete &quot;an entire March&\#x27;s worth of work in an afternoon,&quot; and in a simulated AI R&amp;D test a 20-agent team matched the model-training speedup achieved by a 5-agent team in roughly half the time. The figures are self-reported, however, and the short summary provides no methodology, task definitions, or baselines for what counts as success.

telegram · zaihuapd · Dec 16, 03:55

**Background**: Multi-agent systems are setups in which several AI agents share context and split a task between them, coordinated by an orchestration layer that keeps them aligned and prevents divergent behavior. Frontier labs have increasingly used coding agents internally to speed up model development, with OpenAI publishing similar internal measurements of its own, while benchmarks such as OSWorld and AutoResearchBench exist to score agents on complex computer-use and research tasks. Anthropic&\#x27;s figures are notable because they come from internal production usage rather than benchmark runs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages">AI agents at Anthropic now outnumber employees... | Tom&#x27;s Hardware</a></li>
<li><a href="https://www.rand.org/pubs/commentary/2024/10/how-ai-can-automate-ai-research-and-development.html">How AI Can Automate AI Research and Development | RAND</a></li>
<li><a href="https://openai.com/index/research-acceleration-jagged-frontier/">Research acceleration: The jagged frontier - OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#multi-agent systems`, `#Anthropic`, `#AI R&amp;D automation`, `#enterprise AI adoption`

---

<a id="item-4"></a>
## [Google Launches Gemini Decision 2 and Music Model Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

Google released Gemini Decision 2, a multimodal, long-context decision model whose score on Artificial Analysis&\#x27; decision index rose from 66 to 79, while end-to-end API latency dropped to 120–170 ms. On the same day, Google introduced Lyria 4, a music generation model that plans structure along a timeline and allows local edits instead of regenerating an entire track. The two releases show Google pushing specialized, high-throughput models rather than only general-purpose chat models: a decisions API aimed at mass classification and evaluation workloads, and a music model designed for studio-style iterative editing. For developers, the shared-input billing and the free output tokens make large-scale batch evaluation substantially cheaper, while Lyria 4&\#x27;s segment-level control addresses a major practical complaint about earlier AI music tools. A single request can evaluate hundreds of questions against the same shared input, which is billed only once at $0.10 per million input tokens, with output tokens free; Google says over 30 billion decisions have been processed since the Decisions API launched last month, and the model is now available on Google AI Studio. Lyria 4 generates songs of 45 seconds to 5 minutes at 48 kHz sample rate, can expand a 15-second hummed melody into a full track, and supports conversational instructions to rewrite a lyric segment, swap a single instrument, or re-arrange accompaniment while keeping the original vocal.

telegram · zaihuapd · Dec 16, 05:08

**Background**: Gemini Decisions is a Google API that returns calibrated probabilities instead of generating text, which makes it suited to classification, scoring, and batch evaluation tasks where output tokens would be wasted. Artificial Analysis is an independent benchmark platform whose indices compare models on quality, price, speed, and latency. Lyria is Google DeepMind&\#x27;s family of music generation models; earlier versions generated a whole clip in one shot, so any small change meant regenerating the entire piece.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/lyria/">Lyria 4 — Google DeepMind</a></li>
<li><a href="https://news.qq.com/rain/a/20261216A0962W00">Google发布新一代音乐模型Lyria 4：支持分轨编辑与5分钟48kHz输出</a></li>
<li><a href="https://apimaster.ai/zh/blog/gemini-decision-1-api">Gemini Decision 1 API：价格、1000 个问题与 Python... | APIMaster.AI</a></li>

</ul>
</details>

**Tags**: `#Google`, `#AI Models`, `#Multimodal`, `#Music Generation`, `#API Pricing`

---

<a id="item-5"></a>
## [Google Brings Background Computer Use to Free Gemini Mac Users](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 6.0/10

Google rolled out four free updates to the Gemini app on Mac and Windows, most notably opening Computer Use on macOS to free-tier accounts so the agent can fill in web forms, compare shipping quotes, or edit photos in the background while the screen and mouse stay in the user&\#x27;s hands. The same update lets Gemini connect directly to Apple Mail, Notes, Reminders, Calendar, and Messages, convert notes, CSVs, or folders into documents, presentations, and web apps, and adds an Alt+G mini-chat plus shared-window support on Windows. Computer Use has until now been a paid or developer-facing capability, so giving it away on Mac signals that desktop agents are being commoditized into baseline assistant features rather than premium add-ons. It also sharpens Google&\#x27;s competition with Anthropic&\#x27;s Claude and other OS-integrated agents, though the English-only Computer Use rollout limited to the US, India, Japan, and Korea caps how many users feel the change immediately. Computer Use runs in an isolated background window with a live preview, letting the agent handle clicking, typing, menus, and multi-step tasks without seizing the user&\#x27;s screen. Caveats include the regional and English-only restrictions on Computer Use, restricted folder access in some regions, and the fact that this is an availability and packaging update rather than a new model or technical breakthrough.

telegram · zaihuapd · Dec 16, 05:43

**Background**: Google shipped Computer Use in the Gemini app for Mac in November 2026, describing it as a way to finish multi-step tasks across local files, desktop apps, and the web — Gemini handles the clicking, typing, menus, and forms while you keep using your Mac. The underlying Gemini 2.5 Computer Use model, released through the Gemini API, is designed for agents that interact with user interfaces and is benchmarked on web and mobile control. Alongside that, Gemini for Mac has been adding direct connectors to Apple&\#x27;s apps such as Mail and Notes, and the Gemini app for Windows offers a keyboard shortcut for quick access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free">Gemini ’s computer use is now free on Mac | The Verge</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/">Automate Mac tasks with Gemini computer use - The Keyword</a></li>
<li><a href="https://9to5google.com/2026/12/15/gemini-mac-messages-mail/">Gemini for Mac gets Messages, Mail , and other app integrations</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#AI agents`, `#computer use`, `#desktop automation`, `#product announcement`

---

<a id="item-6"></a>
## [ByteDance&\#x27;s Doubao Work hits 12M weekday DAU; combined Feishu enterprise ARR tops RMB 6.5B](https://36kr.com/newsflashes/4114327120054018) ⭐️ 6.0/10

Speaking at the 2026 Volcano Engine FORCE conference, ByteDance CEO Liang Rubo said Doubao Work reached more than 12 million daily active users on weekdays just four months after launch, and that enterprise customer ARR for Doubao Work plus Feishu has surpassed RMB 6.5 billion. The figures give a rare public look at monetization in China&\#x27;s consumer and enterprise AI market, showing ByteDance converting a mass-market assistant into paid workplace software at scale. It also signals that ByteDance is consolidating its AI office tools behind a single brand to compete with rivals in the enterprise productivity space. The ARR figure combines Doubao Work and Feishu enterprise customers rather than breaking out either product, and the DAU metric counts weekdays only, which reflects a workplace usage pattern rather than general consumer engagement. The announcement came at a Volcano Engine FORCE conference that focuses on AI Agent technology and multimodal offerings such as Seedance video generation.

telegram · zaihuapd · Dec 16, 10:47

**Background**: Doubao is ByteDance&\#x27;s flagship AI assistant, and Doubao Work is its enterprise AI office product. ByteDance has spent 2026 consolidating its AI office lineup: in late July the Feishu product team merged with the Doubao product team and the Feishu aily assistant was renamed &quot;Doubao Work Companion,&quot; while in August the TRAE coding tool and Coze \(扣子\) teams were folded into the Doubao organization. Volcano Engine is ByteDance&\#x27;s cloud unit, and its FORCE conference is where the company typically announces major AI product and platform updates.

<details><summary>References</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260825/herald/959868d794e53db709962399c070a072.html">TRAE、扣子并入 豆 包 ，“ 豆 包 工 作 ”本周见 - 21财经</a></li>
<li><a href="https://www.volcengine.com/live/event/force-2612">2026冬季火山引擎FORCE原动力大会 - volcengine.com</a></li>
<li><a href="https://www.sohu.com/a/1114959507_121721205">火山引擎2026 FORCE 原动力大会12月16至18日在上海启幕</a></li>

</ul>
</details>

**Tags**: `#AI`, `#ByteDance`, `#Doubao`, `#enterprise software`, `#China tech industry`

---

<a id="item-7"></a>
## [Xiaomi RF Team Returns to IEDM 2026 with Low-Voltage GaN 6G Power Amplifier](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 6.0/10

Xiaomi&\#x27;s handset RF team, working with Suzhou Dynax \(苏州能讯高能半导体\) and HKUST, had a paper accepted at the 72nd International Electron Devices Meeting \(IEDM 2026\), disclosed on December 16 — the second consecutive year the team has appeared at the conference. The paper reports a wideband low-voltage GaN RF power amplifier chip covering the U6G candidate band of 6.425–7.125 GHz, delivering 57% power-added efficiency \(PAE\) and 39 dBm saturated output power under 10V supply in continuous-wave testing. GaN has long been prized for high-power RF amplification but its typical high operating voltages fit poorly with handset battery rails, so a 10V, 39 dBm device in the U6G band is a concrete step toward putting GaN in phone front-ends rather than only base stations. If it holds up in real modules, it gives 6G handset designs a path to the higher output power and efficiency that the 6.425–7.125 GHz band demands. The results were measured in continuous-wave mode at 10V, a supply level chosen specifically to address the pain point that conventional GaN devices need voltages too high to be practical in a handset. The 57% PAE at 39 dBm is a device-level demonstration rather than a validated commercial module, and the work targets forward-looking 5G-A and 6G exploration rather than shipping products.

telegram · zaihuapd · Dec 16, 13:37

**Background**: Gallium nitride \(GaN\) is a wide-bandgap semiconductor that can handle far higher power densities and frequencies than silicon or gallium arsenide, which is why it dominates RF power amplifiers in cellular base stations — but it traditionally operates at tens of volts, well above the ~3–5V rails of a smartphone. The U6G band at 6.425–7.125 GHz is one of the leading candidate spectrum blocks for 6G, with regulators already sketching plans to reserve 6.425–7.125 GHz for licensed mobile networks while leaving 5.925–6.425 GHz for unlicensed Wi-Fi. IEDM is one of the semiconductor industry&\#x27;s premier device-technology conferences, so acceptance there means the results have passed peer review. Power-added efficiency \(PAE\) and saturated output power \(in dBm\) are the standard figures of merit for such amplifiers.

<details><summary>References</summary>
<ul>
<li><a href="https://compoundsemiconductor.net/article/126084/Extending_low_voltage_GaN_PAs_for_6GHz_handsets">Extending low voltage GaN PAs for 6GHz handsets</a></li>
<li><a href="https://globalvalidity.com/brazil-anatel-proposes-6-ghz-spectrum-split-for-wi%E2%80%91fi-and-6g/">Brazil Anatel Proposes 6 GHz Spectrum Split for Wi‑Fi and 6 G</a></li>
<li><a href="https://www.embedded.com/an-alternative-gan-on-si-rf-transistor-technology-for-6g-power-amplifiers/">An Alternative GaN-on-Si RF Transistor Technology for 6G ...</a></li>

</ul>
</details>

**Tags**: `#6G`, `#GaN power amplifier`, `#RF front-end`, `#IEDM`, `#Xiaomi`

---

<a id="item-8"></a>
## [Apple and Micron Sign $8.5B Deal for US-Made Modem Memory](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 6.0/10

Apple and Micron announced an approximately $8.5 billion agreement under which Micron will supply LPDDR5X memory for Apple&\#x27;s in-house 5G cellular modems, manufactured at Micron&\#x27;s Manassas, Virginia fab starting in 2028 and running into the next decade. Micron will additionally invest at least $1 billion to expand the facility, pushing its total Virginia investment above $3.5 billion and supporting more than 3,100 jobs. The deal marks the first production of LPDDR5X in the United States and gives Apple a domestically sourced memory supply for its own modems, a component it has been bringing in-house to reduce reliance on Qualcomm. It also gives Micron a marquee, multi-year anchor customer for its US advanced DRAM capacity amid a push for onshore semiconductor manufacturing. The modem memory will be built on Micron&\#x27;s 1α \(1-alpha\) process node, which Micron says makes it the most advanced low-power DRAM ever manufactured domestically. Micron shares reportedly rose about 6% in premarket trading following the announcement, though the deal is a long-term commitment with volume production not beginning until 2028.

telegram · zaihuapd · Dec 16, 15:15

**Background**: LPDDR5X is a low-power double-data-rate DRAM standard designed for smartphones and other battery-constrained devices, offering higher bandwidth and lower power draw than earlier LPDDR generations. The 1α node is Micron&\#x27;s advanced DRAM process technology, which the company was first in the world to ship in volume back in 2021. Apple has been developing its own 5G cellular modems — its first, the C1 chip, debuted in the iPhone 16e — to replace Qualcomm silicon in its devices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made... - Apple</a></li>
<li><a href="https://www.zerohedge.com/technology/step-forward-micron-seals-85b-apple-memory-chip-deal-accelerate-americas-semiconductor">&quot;A Step Forward&quot;: Micron Seals $8.5B Apple Memory... | ZeroHedge</a></li>
<li><a href="https://goldsea.com/article_details/how-sanjay-mehrotra-put-micron-in-a-league-with-samsung-and-sk-hynix">How Sanjay Mehrotra Put Micron ... | GOLDSEA | Asian American Daily</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#apple`, `#micron`, `#supply-chain`, `#LPDDR5X`

---