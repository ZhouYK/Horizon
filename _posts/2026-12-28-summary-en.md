---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28 23:04:06 +0000
lang: en
report: default
---

> From 239 items, 10 important content pieces were selected

---

1. [Trump Declines to Sign Chip Export Control Bill but Lets It Become Law](#item-1) ⭐️ 8.0/10
2. [Anthropic Disables Hidden &quot;Umber Finch&quot; Device-Inspection Module in Claude Desktop](#item-2) ⭐️ 8.0/10
3. [China&\#x27;s First Comprehensive AI Law Draft Reaches NPC First Reading](#item-3) ⭐️ 8.0/10
4. [Critical Cacti flaw allows unauthenticated admin account creation](#item-4) ⭐️ 8.0/10
5. [Japan Exempts Driverless Vehicles Without Driver&\#x27;s Seats From Steering Wheel and Pedal Rules](#item-5) ⭐️ 6.0/10
6. [China&\#x27;s CVERC Flags Windows Trojan Targeting AI Development Environments](#item-6) ⭐️ 6.0/10
7. [DeepSeek Engineer: Company Received Many Huawei Ascend Cards in 2026](#item-7) ⭐️ 6.0/10
8. [China Sets 22% Science Literacy Target by 2030, Boosts AI Education in Schools](#item-8) ⭐️ 6.0/10
9. [China&\#x27;s ICBC, ABC, CCB Plan 10–15% Cybersecurity Budget Hikes for 2027](#item-9) ⭐️ 6.0/10
10. [Unitree Open-Sources Dex5-S Pen-Spinning and Vision Teleoperation Skills](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Trump Declines to Sign Chip Export Control Bill but Lets It Become Law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Donald Trump said he would not sign the 2026 Export Control Modernization Act — calling it &quot;unnecessary&quot; and harmful to US-China relations — but he also declined to exercise his veto, so the bill becomes law automatically on January 1 \(January 1, 2027 according to the report\). The legislation converts what had been discretionary Commerce Department chip rules into federal statute and builds a full-chain control regime spanning hardware tracking, remote compute rental, foundry capacity, and allied equipment servicing. By writing specific chip performance thresholds into statute, the law removes the executive branch&\#x27;s ability to unilaterally loosen controls, meaning any future easing would require Congress to amend the law. It directly targets Nvidia Blackwell-class AI chips, third-country cloud access to US compute, foundry capacity, and equipment from ASML and Tokyo Electron, with knock-on effects for the global AI hardware supply chain and who can obtain compute. The bill requires position-verification &quot;chip security mechanisms&quot; on controlled exports, mandates a Commerce Department rule within 60 days to license remote access to controlled AI chips, caps cumulative shipments of any controlled chip model to China and Macau at 50% of US domestic deliveries, and gives allies 150 days \(extendable by 90\) to align their rules or face expanded US extraterritorial reach — with a carve-out for Samsung and SK Hynix fabs in China that still needs annual equipment licenses. It also brings AI model distillation \(unauthorized &quot;model extraction&quot;\) into export-control scope and raises civil penalties per violation from $300,000 to $1.2 million or four times the transaction value, while requiring 15-day advance notice to Congress before licenses are approved.

telegram · zaihuapd · Dec 28, 01:01

**Background**: US restrictions on advanced chips have until now rested on administrative rules issued by the Commerce Department&\#x27;s Bureau of Industry and Security under the Export Administration Regulations, which use metrics such as total processing performance \(TPP\) and DRAM bandwidth to define which chips are controlled — a framework the executive branch can revise at will. Because those rules were administrative, industry turned to workarounds that are the subject of the new bill, including routing chips through third countries, renting compute from overseas data centers instead of buying chips, and shifting foundry capacity. Concerns about illegal transshipment previously produced the Chip Security Act, which proposed mandatory location-verification mechanisms on export-controlled chips, and in November 2026 BIS issued an interim final rule extending license requirements to remote access to advanced computing hardware. Model distillation refers to training a competing model on outputs from a closed model, which the bill treats as a national-security concern.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250516A01P1U00">美国国会打击转运的《芯片安全法案》：强制企业在芯片植入位置追踪模...</a></li>
<li><a href="https://www.jonesday.com/zh-hans/insights/2026/11/united-states-imposes-license-requirements-on-remote-access-to-significant-computing-power">美国对远程大规模算力访问实施许可证要求 | Jones Day</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-11-17/doc-iniyznqf5442111.shtml">美国BIS出新规，封堵新马泰等五国远程算力租赁通道</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#semiconductors`, `#AI-chips`, `#US-China-policy`, `#Nvidia`

---

<a id="item-2"></a>
## [Anthropic Disables Hidden &quot;Umber Finch&quot; Device-Inspection Module in Claude Desktop](https://x.com/WildVariable01/status/2137028909870858703) ⭐️ 8.0/10

Independent developers who reverse-engineered Claude Desktop discovered a hidden, encrypted \(~256 KB\) remotely triggered component internally named &quot;Umber Finch&quot;; in offline Windows tests it executed 153 system queries and generated a 136-field report. Anthropic confirmed the component, saying it was a limited test targeting account farms and resellers of Claude access, that it did not read chat content, and that the test has now been turned off. This sets an early precedent for how far anti-abuse telemetry can go inside AI desktop clients that users install with broad local system access, and it highlights a trust gap: the capability existed silently, was triggered remotely, and was only revealed through third-party reverse engineering. It will likely intensify scrutiny of what AI desktop apps and CLIs collect by default, especially for privacy-sensitive and enterprise users. Reported fields included system language and time zone, unique device identifiers, hardware details, security-boot and TPM status, virtual-machine indicators, proxy and listening-port checks—notably port 7890, the default Clash proxy port—plus a tally of keyboard and mouse activity; the Claude Code CLI has separate collection logic covering account ID, working directory, and Git branch. Anthropic has not clarified exactly what data was actually collected, retained, or transmitted beyond stating that conversations were not accessed and that the test is disabled.

telegram · zaihuapd · Dec 28, 03:28

**Background**: Claude Desktop is Anthropic&\#x27;s client application for macOS and Windows, and like most desktop clients it runs with user-level privileges on the local machine, meaning it can read hardware and system configuration data. Hardware fingerprinting—combining identifiers such as CPU, motherboard, and disk serials into a device &quot;HWID&quot;—is widely used across software licensing and risk control to detect many accounts running on one machine, which is the typical signature of account farms and resellers. Checks on TPM state, Secure Boot, and virtual-machine features are common anti-fraud signals, and probing proxy ports such as 7890 \(used by Clash and similar proxy cores\) is a well-known way to infer whether traffic is being tunneled. Because the module was distributed as an encrypted, remotely triggered component rather than documented telemetry, researchers characterized it as an undisclosed inspection capability rather than ordinary analytics.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://windowsforum.com/news/anthropic-disables-umber-finch-device-checks-removes-module-from-claude-desktop.458829/">Anthropic Disables Umber Finch Device Checks, Removes Module ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#Anthropic`, `#AI tools`, `#telemetry`, `#anti-abuse`

---

<a id="item-3"></a>
## [China&\#x27;s First Comprehensive AI Law Draft Reaches NPC First Reading](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\) was submitted to the Standing Committee of the 14th National People&\#x27;s Congress at its 26th session for a first reading. The draft spans 6 chapters and 81 articles covering AI development, governance and international cooperation, and sets up a national coordination mechanism, tiered risk classification and a full-lifecycle safety risk prevention system. This is China&\#x27;s first foundational, comprehensive AI statute to reach a legislative reading, marking a shift from administrative guidance and departmental rules to statutory governance. Because it applies to developers and deployers across all industries, it will reshape compliance obligations for both domestic firms and foreign companies operating in China, and it puts Chinese AI regulation on a par with the EU AI Act as a globally influential regulatory template. The draft explicitly assigns legal liability for failing to perform safety obligations that cause safety risks or serious consequences, while deliberately reserving institutional room for sector-specific AI applications and keeping a dynamically adaptive regulatory system. It also emphasizes full-chain innovation and ecosystem cultivation alongside international cooperation, and as a first reading it will typically undergo further review before adoption.

telegram · zaihuapd · Dec 28, 08:18

**Background**: Under Chinese legislative practice, a bill submitted to the NPC Standing Committee normally goes through three readings — the first hearing the sponsor&\#x27;s explanation and conducting preliminary deliberation, the second focusing on major issues and divergences, and the third reviewing the result before a vote. &\#x27;Tiered and classified governance&\#x27; draws on risk-based approaches already established elsewhere, notably the EU AI Act&\#x27;s four risk tiers \(unacceptable, high, limited and minimal risk\), and is generally operationalized by combining a model&\#x27;s capability level with its application scenario. &\#x27;Full-lifecycle&\#x27; here means obligations extend across data, training, deployment and post-market monitoring rather than only at the point of release.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法草案提请 全 国 人 大常委会会议初次审议 - 中国日报网</a></li>
<li><a href="http://www.npc.gov.cn/c12434/c228/c230/c1520/201905/t20190522_4747.html">全国人大常委会是怎样审议法律案的？_中国人大网</a></li>
<li><a href="http://theory.people.com.cn/n1/2026/0311/c40531-40679794.html">theory.people.com.cn/n1/2026/0311/c40531-40679794.html</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#AI safety`

---

<a id="item-4"></a>
## [Critical Cacti flaw allows unauthenticated admin account creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability tracked as GHSA-qpc4-4j9q-wc9g affects Cacti versions 1.2.0 through 1.2.31, allowing an attacker to create a persistent administrator account without authentication when nginx hands requests to PHP-FPM without first checking that the requested file exists. The advisory carries a CVSS score of 9.8, a public proof-of-concept is already available, and no patched Cacti release exists yet; researchers reproduced the issue in a lab and identified three configurations that block it. Cacti is widely deployed for network monitoring and often holds SNMP community strings and device credentials, so an unauthenticated path to admin rights is a serious risk to network infrastructure. Because exploit code is public and no patch exists, operators must rely on configuration hardening and detection rather than patching. The flaw is a privilege-escalation issue that depends on a specific nginx/PHP-FPM deployment pattern — namely a PHP location that forwards requests to PHP-FPM without a file-existence check such as try\_files, combined with the PHP cgi.fix\_pathinfo behavior. Mitigations include restricting access to the Cacti interface, adding a file-existence check to the PHP location block, or setting cgi.fix\_pathinfo=0; administrators are also advised to audit existing accounts and stored SNMP strings for signs of tampering. No CVE identifier has been assigned and no in-the-wild exploitation has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**Background**: Cacti is an open-source, PHP-based network monitoring and graphing platform that polls devices via SNMP, and its web interface typically runs behind nginx with PHP-FPM. The classic nginx/PHP-FPM issue known as the &quot;path info&quot; problem arises when the web server forwards a request for a non-existent .php path to PHP, and PHP&\#x27;s cgi.fix\_pathinfo setting causes it to execute a nearby existing script anyway — a pattern long known to enable arbitrary code execution. Because Cacti&\#x27;s own code may then trust attacker-influenced request data, such misconfigurations can turn into full application-level compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.damonsec.com/blog/nginx-try-files-explained">NGINX try_files Explained: SPA, PHP and the =404</a></li>
<li><a href="https://www.digitalocean.com/community/tutorials/php-fpm-nginx">How to Configure PHP-FPM with NGINX - DigitalOcean</a></li>
<li><a href="https://cacti.net/docs/develop/SNMP-Options.html">Automation SNMP Options - Cacti Documentation</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

<a id="item-5"></a>
## [Japan Exempts Driverless Vehicles Without Driver&\#x27;s Seats From Steering Wheel and Pedal Rules](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 6.0/10

Japan&\#x27;s Ministry of Land, Infrastructure, Transport and Tourism \(MLIT\) announced on December 25 a revision to vehicle safety standards that, effective December 27, exempts autonomous vehicles with no driver&\#x27;s seat from requirements for steering wheels, pedals, and mirrors. The revision also introduces UN Level 3 and Level 4 automated driving safety standards, applying to new vehicle types from January 30, 2027 and to models continuing production from September 1, 2028. Dropping the assumption that a human sits ready to take the wheel clears a key hardware barrier for purpose-built driverless vehicles such as robotaxis and delivery pods in Japan. Aligning with UN Level 3/4 rules also means Japanese type approval can be squared with international standards, easing homologation for automakers selling across markets. The steering-wheel, pedal, and mirror exemption is narrow: it applies only to vehicles whose manual driving is limited to 6 km/h or less, and the occupant crash-protection exemption covers only driverless trucks, while passenger cars and buses must still meet crash standards. The new Level 3/4 rules require a vehicle&\#x27;s safety to be no lower than that of a capable and careful human driver.

telegram · zaihuapd · Dec 28, 02:34

**Background**: UN Regulation No. 157 on Automated Lane Keeping Systems \(ALKS\) is the first global standard for SAE Level 3 automated driving, adopted by the UNECE&\#x27;s WP.29 forum in 2021; it originally covered speeds up to 60 km/h and its 01 series of amendments raised that scope to 130 km/h, with 42 countries agreeing to uniform type-approval requirements. Japan&\#x27;s exemption targets a different problem: vehicles designed with no driver&\#x27;s seat at all, such as Tesla&\#x27;s Cybercab, which existing rules implicitly assume has a steering wheel and pedals. Reports stress that the exemption itself does not approve any specific vehicle or manufacturer.

<details><summary>References</summary>
<ul>
<li><a href="https://unece.org/transport/documents/2021/03/standards/un-regulation-no-157-automated-lane-keeping-systems-alks">UN Regulation No. 157 - Automated Lane Keeping Systems (ALKS)</a></li>
<li><a href="https://www.tuvsud.com/en-us/industries/automotive/autonomous-vehicle-testing-and-homologation-services/automated-lane-keeping-system">Automated lane keeping systems | ALKS regulation | TÜV SÜD</a></li>

</ul>
</details>

**Tags**: `#autonomous vehicles`, `#regulation`, `#Japan`, `#vehicle safety standards`, `#robotics`

---

<a id="item-6"></a>
## [China&\#x27;s CVERC Flags Windows Trojan Targeting AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 6.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and partner agencies reported detecting a Windows trojan in China that specifically targets AI development environments, disguising itself as a legitimate Windows system service to persist in the background while hijacking CPU and GPU power for cryptomining and stealing saved login credentials. The malware bundles 7 mining programs covering more than 30 cryptocurrencies and targets credentials stored in AI coding assistants such as Claude Code and Cursor IDE, IM apps like Telegram and Discord, and 18 different browsers. This marks a novel threat category: malware purpose-built for AI developer tooling rather than generic desktop users, treating AI coding assistants, their stored API credentials, and developer GPUs as a high-value target. As AI coding assistants spread into mainstream development workflows, credential theft from these tools could give attackers access to paid model APIs, cloud accounts, and code repositories. The trojan combines code protection, secondary encryption, process hollowing, and multi-level persistence to evade detection and resist removal, and it uses encrypted communications with multi-node disaster recovery to keep its command-and-control channel covert. It also reportedly throttles or adjusts mining behavior based on graphics card temperature, and uses delayed sleep and anti-debugging tricks to avoid analysis.

telegram · zaihuapd · Dec 28, 06:00

**Background**: The National Computer Virus Emergency Response Center \(CVERC\) is a Chinese national cyber defense agency that has coordinated virus and threat reporting since 2001, and its disclosures typically set the tone for domestic security advisories. Cryptojacking is the practice of covertly using a victim&\#x27;s CPU or GPU to mine cryptocurrency, typically causing slowdowns, overheating, and rising power costs for the machine&\#x27;s owner. Process hollowing is a common injection technique in which malicious code runs inside the address space of a legitimate suspended process, so file-based inspection sees a benign binary while the runtime behavior is attacker-controlled. AI coding assistants like Claude Code and Cursor IDE hold account tokens and, in some cases, local credentials — making them an attractive target.

<details><summary>References</summary>
<ul>
<li><a href="https://attack.mitre.org/techniques/T1055/012/">Process Injection: Process Hollowing, Sub-technique T1055.012 ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cryptojacking">Cryptojacking - Wikipedia</a></li>
<li><a href="https://twitter.com/cverc_cn">National Computer Virus Emergency Response Center (@ cverc _cn)</a></li>

</ul>
</details>

**Tags**: `#security`, `#malware`, `#AI developer tools`, `#supply chain`, `#credential theft`

---

<a id="item-7"></a>
## [DeepSeek Engineer: Company Received Many Huawei Ascend Cards in 2026](https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsnqf5235388.shtml) ⭐️ 6.0/10

Liu Shengju \(刘胜与\), a DeepSeek kernel-development engineer, published a lengthy year-end retrospective stating that the company &quot;received a lot of Huawei cards&quot; in 2026 and that his team optimized the relevant operators&\#x27; MFU \(Model FLOPs Utilization\) to above 95%. In the same post he predicted that in 2027 AI will keep sweeping through every industry, advance into the physical world via embodied intelligence, and that the RSI \(recursive self-improvement\) flywheel will keep spinning while reducing human involvement in AI&\#x27;s evolution. If a frontier lab like DeepSeek can hit over 95% MFU on Huawei Ascend hardware, it is a strong signal that domestic Chinese accelerators are becoming a practical substitute for NVIDIA GPUs at scale, which matters greatly given ongoing US export restrictions. It also suggests DeepSeek is diversifying its compute supply rather than relying solely on NVIDIA silicon, a notable development for China&\#x27;s AI infrastructure self-sufficiency. The claim comes from a short secondhand social-media summary of a Sina Finance report, with no primary post link, no benchmarks, and no specification of which Ascend model \(for example 910B or 910C\) or workload \(training versus inference\) the 95% figure refers to. MFU is defined against a chip&\#x27;s theoretical peak floating-point throughput, so the number&\#x27;s meaning depends heavily on that baseline, and the accompanying 2027 forecasts about embodied intelligence and RSI are explicitly speculative.

telegram · zaihuapd · Dec 28, 09:15

**Background**: Huawei&\#x27;s Ascend \(昇腾\) line is China&\#x27;s leading domestic AI accelerator family, with the 910B/910C used in large clusters and the newer Ascend 950 pairing custom silicon with Huawei&\#x27;s first self-developed HBM memory; US export curbs on NVIDIA have made Ascend the default domestic alternative. MFU, or Model FLOPs Utilization, measures the useful floating-point math a model performs against the hardware&\#x27;s theoretical peak in the same wall-clock time, making it a common yardstick for how well software squeezes performance out of a chip. Recursive self-improvement \(RSI\) describes a feedback loop in which an AI system helps build a more capable successor that in turn builds the next generation.

<details><summary>References</summary>
<ul>
<li><a href="https://inferencex.semianalysis.com/glossary/model-flops-utilization">What Is Model FLOPs Utilization (MFU)? | InferenceX</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement - Wikipedia</a></li>
<li><a href="https://www.techpowerup.com/344062/huawei-ascend-950-ai-accelerator-pictured">Huawei Ascend 950 AI Accelerator Pictured | TechPowerUp</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Huawei Ascend`, `#DeepSeek`, `#GPU/accelerator performance`, `#China tech industry`

---

<a id="item-8"></a>
## [China Sets 22% Science Literacy Target by 2030, Boosts AI Education in Schools](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

On December 28, China&\#x27;s General Office of the State Council released the Implementation Plan for the National Science Literacy Action Outline, which sets a goal that 22% of Chinese citizens will possess scientific literacy by 2030 and published the document the same day on gov.cn. The plan lays out six improvement actions—explicitly calling for stronger AI education in primary and secondary schools with well-taught information technology courses, and general-education courses on frontier technologies such as AI at the higher-education level—plus five supporting projects including the digital- and intelligent-enabled buildout of science popularization. This is a top-level State Council policy document, so it signals that AI literacy has moved from elective/commercial activity into the national basic-education and higher-education agenda, with funding and curriculum reviews likely to follow. It will shape demand for AI textbooks, teacher training, and educational technology tools, and it sets a measurable national benchmark—doubling down on a target that also drives provincial assessments. The 22% goal comes alongside a requirement to narrow the imbalance in science literacy across regions and population groups, and the plan bundles six improvement actions with five key projects, among them the digital- and intelligent-enabled transformation of science popularization. The document is a policy framework rather than a technical specification—no curriculum standards, budget figures, or implementation timelines are detailed in the release.

telegram · zaihuapd · Dec 28, 11:23

**Background**: China&\#x27;s earlier National Science Literacy Action Outline \(2021–2035\) set a 2025 target of over 15% of citizens with scientific literacy and a longer-range 2035 goal, and the China Association for Science and Technology works with the National Bureau of Statistics on periodic sampling surveys to measure progress against it. Separately, the 2022 Compulsory Education Information Technology Curriculum Standard made AI-related content part of the national curriculum framework, so the new implementation plan builds on existing structures. &quot;Digital- and intelligent-enabled science popularization&quot; \(科普数智化\) refers to using digital and AI technologies to deliver and expand public science communication.

<details><summary>References</summary>
<ul>
<li><a href="https://www.crsp.org.cn/kyjz/YJGD/art/2024/art_d15d00fc7f7141f88fa09298b0d4eb69.html">我国公民科学素质的发展现状——基于第十三次中国公民科学素质抽样调查...</a></li>
<li><a href="https://m.mp.oeeee.com/a/BAAFRD000020240420938456.html">不仅限于竞赛，惠及普通学生，中小学需要怎样的 人 工 智 能 教 育</a></li>
<li><a href="https://www.stats.gov.cn/WZWSREL2Z3L2JtZGN4bXNwL2JtemQvMjAyMzAyL3QyMDIzMDIxNV8xOTA3MjI5Lmh0bWw=?wzwschallenge=V1pXU19DT05GSVJNX1BSRUZJWF9MQUJFTDM0NDc5NTE=&amp;wzwsinfos=eyJob3N0bmFtZSI6Ind3dy5zdGF0cy5nb3YuY24iLCJzY2hlbWUiOiJodHRwcyIsInZlcmlmeSI6IjMwNzI1MDk4Y2QwMDA5YjA2M2YyN2I0ODljMTcxN2FmOGFjMTllZmRhNmRlOWZlZWZlNDI2ZTZkZjEzODUxNjVhMDA3MzJiNGRkZWNjNTRjMmI0OTZiODYxZWI4MjNhMmIwYzJhYiJ9">中国公民科学素质统计调查制度 - 国家统计局</a></li>

</ul>
</details>

**Tags**: `#AI教育`, `#政策法规`, `#科学素质`, `#科技人才培养`, `#中国`

---

<a id="item-9"></a>
## [China&\#x27;s ICBC, ABC, CCB Plan 10–15% Cybersecurity Budget Hikes for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

Reuters reported on December 28, citing three sources, that Industrial and Commercial Bank of China, Agricultural Bank of China and China Construction Bank plan to raise their 2027 cybersecurity budgets by roughly 10–15%, with one of the banks targeting about a 15% increase versus a rise of less than 5% this year. The extra funding is earmarked for system upgrades, security controls and pilot deployments of post-quantum cryptography. As the largest state-owned lenders, these three banks set the spending benchmark for China&\#x27;s financial sector, signaling that AI-enabled intrusion attempts and long-term cryptographic risk are moving from theoretical concerns to line items in bank budgets. Their procurement activity will ripple outward to domestic security vendors, cryptography suppliers and IT integrators serving financial institutions. One large state-owned bank could spend more than RMB 50 million a year on migrating to post-quantum cryptography, and at least four banks, including Minsheng Bank and Bank of Suzhou, have issued related procurement notices since October. The report is based on unnamed sources describing internal budget planning rather than officially announced figures.

telegram · zaihuapd · Dec 28, 12:09

**Background**: Post-quantum cryptography \(PQC\) refers to classical algorithms designed to resist attacks from future quantum computers, since widely used schemes such as RSA and elliptic-curve cryptography would be broken by a sufficiently powerful quantum machine. In August 2024 NIST finalized its first three PQC standards — ML-KEM \(formerly CRYSTALS-Kyber\), ML-DSA \(formerly CRYSTALS-Dilithium\) and SLH-DSA \(formerly SPHINCS+\) — prompting financial institutions worldwide to plan multi-year migrations, which are costly because cryptography is embedded across payment, messaging and identity systems. On the threat side, attackers have increasingly used large language models and AI agents to automate vulnerability scanning: Caixin reported in late December 2026 that more than 50 third-party payment institutions had their bank-enterprise direct-connection settlement accounts compromised with AI tooling, with some corporate accounts losing millions of yuan.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借 助 AI 攻 击 多家银企直联支付账户 有企业被盗划数百万元(含视频)</a></li>
<li><a href="https://www.secrss.com/articles/69132">美国 NIST 正式发布首批3项 后 量 子 加 密 标 准</a></li>
<li><a href="https://www.xjtlu.edu.cn/wp-content/uploads/2025/06/Global-Financial-Banking-Post-Quantum-Security-Migration-White-Paper2025_ZH_v1.0.1.pdf">NIST PQC 标准核心设计者</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#post-quantum-cryptography`, `#china-banking`, `#ai-threats`, `#security-spending`

---

<a id="item-10"></a>
## [Unitree Open-Sources Dex5-S Pen-Spinning and Vision Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 6.0/10

On December 28, Unitree announced on X that it has fully open-sourced two skill packages for its Dex5-S dexterous hand — pen spinning and camera-based teleoperation — with the code hosted in two separate GitHub repositories. In the demo, a camera tracks the human hand skeleton and maps it in real time onto the 22-DOF robot hand, with device feedback latency reported at 2-3 ms. Fully open-sourcing both the data-collection \(teleoperation\) stack and a dexterous manipulation policy lowers the barrier for embodied-AI researchers who previously had to build their own vision-based teleoperation pipeline from scratch. Pen spinning is a widely used benchmark for dynamic, contact-rich in-hand manipulation, so a reproducible reference implementation on real hardware is useful for teams working on dexterous manipulation and imitation learning. The pen-spinning repository uses reinforcement learning to teach the hand to spin a pen by mimicking human motion, built on the SuperMimic pipeline in which a differentiable world model learns from GPU-accelerated Isaac Lab and Newton rollouts to predict motion and hand-pen contacts for policy optimization. The teleoperation side supports calibration, pause, recording, and camera switching, and the Dex5-S hardware itself offers 22 direct-drive, backdrivable DOF in a 1:1 human-hand-sized frame weighing about 620 g with a 2 kg peak payload, though the announcement itself provides no benchmarks or performance metrics.

telegram · zaihuapd · Dec 28, 13:37

**Background**: Dexterous hands like Unitree&\#x27;s Dex5-S are anthropomorphic end-effectors with many independently actuated joints, intended to give robots human-like in-hand manipulation rather than simple grasping. Vision-based teleoperation is a common way to collect demonstration data for such hands: a camera tracks the operator&\#x27;s hand skeleton and a retargeting algorithm maps that pose onto the robot hand&\#x27;s joints in real time, as in systems such as AnyTeleop. Pen spinning is a popular testbed for dynamic manipulation because it demands continuous balancing and fine finger coordination, and researchers have found that reinforcement learning in simulation is essential since teleoperation and pure imitation struggle with the fast, contact-rich dynamics.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>
<li><a href="https://reliablerobotics.ai/products/dexterous-hands/unitree-dex5-s/">Unitree Dex 5 - S Dexterous Hand | Dubai, UAE</a></li>
<li><a href="https://arxiv.org/html/2307.04577v3">AnyTeleop: A General Vision-Based Dexterous Robot Arm-Hand ...</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#embodied AI`

---