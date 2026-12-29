---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29 23:03:22 +0000
lang: en
report: default
---

> From 154 items, 9 important content pieces were selected

---

1. [Google testing environment breached, code for two Gemini models stolen](#item-1) ⭐️ 8.0/10
2. [SpaceX Files FCC Application for 605-Satellite Lunarlink Moon Constellation](#item-2) ⭐️ 8.0/10
3. [Ant Group spin-off RobbyAnt raises $840M Series A for embodied AI](#item-3) ⭐️ 7.0/10
4. [OpenAI Reportedly to Sell Custom Broadcom AI Chips Next Year](#item-4) ⭐️ 7.0/10
5. [WeChat Windows client&\#x27;s wcprobe.dll alleged to run 113 device checks](#item-5) ⭐️ 7.0/10
6. [Telegram open-sources TinyASR, INT4 Zipformer ASR covering 75 languages](#item-6) ⭐️ 7.0/10
7. [Moore Threads Unveils KUAE 3.0 100,000-Card Cluster for 10T+ Parameter Training](#item-7) ⭐️ 6.0/10
8. [Microsoft CEO Nadella Questions Whether AI Actually Improves Ordinary Lives](#item-8) ⭐️ 6.0/10
9. [Gemini tests on-device offline chat with downloadable Gemma 4 model](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Google testing environment breached, code for two Gemini models stolen](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that on December 24 and 25, 2026, an attacker breached a standalone cloud testing environment hosting Gemini models and obtained copies of code from versions of two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google&\#x27;s security teams blocked the attacker&\#x27;s access, said there is no indication of model tampering or insider involvement, and stated that customer, user, and training data were not accessed and that unreleased next-generation models were untouched. The incident shows that even isolated, non-production environments at leading AI labs are now targets, and it is a concrete example of the model-theft and distillation attempts Google says are rising against AI companies. It puts renewed scrutiny on how labs segment test infrastructure, manage employee credentials, and protect model intellectual property that represents billions in R&amp;D. Google explicitly described the stolen material as code copies rather than model weights, so the trained parameters themselves were reportedly not exfiltrated. The entry point was a vulnerability involving an employee credential, and Google says it is cooperating with law enforcement while characterizing such theft and distillation attempts as a growing trend.

telegram · zaihuapd · Dec 29, 14:30

**Background**: Large AI labs typically run separate cloud environments for testing models before release, isolated from production systems and customer data so that experiments cannot leak or be tampered with. Gemini is Google&\#x27;s flagship model family, and names like Hydrogen and Carbon follow the element-based naming convention Google has used for Gemini 4 test models. Model theft and distillation attacks generally aim to clone a proprietary model&\#x27;s capabilities — either by extracting behaviour through public APIs or, as here, by stealing artifacts directly — a concern that has grown since 2025 amid disputes over labs allegedly distilling rivals&\#x27; outputs.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://penchan.co/en/market/ai/google/gemini-4-element-naming/">Why Does Gemini Use Element Names ? The Product and... | Penchan</a></li>
<li><a href="https://en.wikipedia.org/wiki/Distillation_attack">Distillation attack - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#security`, `#Google`, `#Gemini`, `#AI-model-theft`, `#incident-response`

---

<a id="item-2"></a>
## [SpaceX Files FCC Application for 605-Satellite Lunarlink Moon Constellation](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 8.0/10

SpaceX has filed an application with the US Federal Communications Commission to deploy a lunar communications system called Lunarlink, consisting of 605 satellites in total — 288 in lunar orbit to cover the Moon&\#x27;s surface and 317 in cislunar space to relay communications for spacecraft such as Starship. The lunar-orbiting portion would use up to 10 orbital shells between 300 and 1,800 km altitude, plus a dedicated sub-300 km layer for high-resolution lunar surface imaging. If approved and built, Lunarlink would extend Starlink&\#x27;s architecture beyond Earth orbit, potentially becoming the default communications and navigation backbone for NASA&\#x27;s Artemis lunar surface activities, crewed landers, rovers and Starship missions. It signals that commercial megaconstellation operators are preparing to treat the Moon as a service market rather than purely a government exploration destination. Each satellite is roughly 2,500 kg with a five-year design life and would be launched and deployed by Starship; the constellation relies mainly on optical inter-satellite links to backhaul traffic into the Starlink network, with phased-array optical terminals supporting rover teleoperation, lunar surface navigation and crewed spacecraft data transmission. The filing is only a regulatory application — it has not been approved, and no hardware has been deployed or demonstrated for lunar service yet.

telegram · zaihuapd · Dec 29, 16:39

**Background**: Starlink is SpaceX&\#x27;s low-Earth-orbit broadband constellation of thousands of satellites; Lunarlink applies the same layered-shell, laser-linked design philosophy to the Earth–Moon system. Existing lunar relay capability is sparse — China&\#x27;s Queqiao-2 relay satellite, for example, provides roughly 18 hours per day of coverage for far-side missions — so landing, roving and crewed operations currently depend on limited, purpose-built relay assets. Optical inter-satellite links use laser terminals between satellites to move data at high rates without ground stations, while phased-array antennas steer beams electronically to track and serve multiple users such as rovers and spacecraft.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wsj.com/tech/spacex-applies-to-launch-moon-connectivity-service-lunarlink-5beec902">SpaceX Seeks FCC Approval to Launch Lunarlink - WSJ</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0FPED00">曝SpaceX拟部署605颗卫星建“月链”，通过激光通信接入星链</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#FCC 申请`, `#太空基础设施`

---

<a id="item-3"></a>
## [Ant Group spin-off RobbyAnt raises $840M Series A for embodied AI](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, the embodied AI company incubated by Ant Group \(formally Ant Lingbo Technology\), announced on December 29 that it closed a RMB 6 billion \(about $840 million\) Series A round backed by more than 20 strategic and financial investors, without disclosing a valuation. The company said the proceeds will mainly fund further development of its embodied-native foundation models and accelerate commercial deployment of general-purpose robot intelligence. An $840 million Series A is unusually large for a company less than a year old and shows how heavily Chinese capital is concentrating on embodied intelligence and robotics foundation models. It signals that Ant Group is pushing well beyond fintech into physical AI, and gives RobbyAnt resources to compete in the race to supply the &quot;general-purpose brain&quot; layer for robots rather than just hardware. RobbyAnt was founded in December 2024 out of an internal Ant Group innovation project, and the round&\#x27;s valuation remains undisclosed. The company claims progress in physical-native modalities, efficient action models and device-edge-cloud infrastructure, and says it has open-sourced multiple models — including LingBot-VLA, an embodied foundation model trained on roughly 20,000 hours of real-world manipulation data covering 9 mainstream dual-arm robot configurations.

telegram · zaihuapd · Dec 29, 05:18

**Background**: Embodied AI refers to AI systems that perceive and act in the physical world through a body such as a robotic arm or humanoid, rather than only processing text and images. Many current systems are built on vision-language-action \(VLA\) models, which take camera observations and natural-language instructions and map them directly to motor actions. &quot;Embodied-native&quot; foundation models go a step further by training on physical interaction data from the start, aiming to serve as a general-purpose brain that can transfer across different robot hardware. Ant Group is the Chinese fintech giant behind Alipay, which spun out of Alibaba; RobbyAnt is its dedicated embodied AI company.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/">Ant Group-founded AI firm Robbyant raises $840 million in ...</a></li>
<li><a href="https://technology.robbyant.com/lingbot-vla/">LingBot‑VLA Foundation Model - Robbyant</a></li>
<li><a href="https://www.robbyant.com/about-robby">About Us - Robbyant</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#funding`, `#foundation models`, `#China tech`

---

<a id="item-4"></a>
## [OpenAI Reportedly to Sell Custom Broadcom AI Chips Next Year](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

According to a December 28 Financial Times report citing unnamed sources, OpenAI plans to grow revenue next year by developing custom models, expanding advertising, and selling its own AI chips to third parties, targeting cybersecurity, quantitative trading, and life sciences markets. The company reportedly expects advertising revenue to cover the usage costs of its global free users by 2027. If it materializes, selling custom silicon would turn OpenAI from a chip buyer into a supplier, reshaping its economics against Nvidia and signaling that custom ASICs for inference are becoming a sellable product rather than an internal cost play. The advertising plan also marks a strategic pivot toward monetizing its roughly 1.2 billion personal users, most of whom currently use ChatGPT for free. The report says OpenAI has roughly half its revenue from more than 1.2 billion individual users and half from enterprise subscriptions, with most individuals still on the free tier. It has been co-developing custom AI chips with Broadcom for over a year, and a successful effort could open a chip sales business; the account is a brief secondhand relay based on unnamed sources, with no chip specifications, pricing, or timeline disclosed.

telegram · zaihuapd · Dec 29, 06:48

**Background**: OpenAI and Broadcom announced a strategic collaboration in October 2025 to co-develop custom AI accelerators and Ethernet networking for scale-up and scale-out, initially for OpenAI&\#x27;s own data centers — part of a custom ASIC push that also includes Google&\#x27;s TPUs and Microsoft&\#x27;s Maia line. Such chips are purpose-built for inference rather than training, because frontier training algorithms change too quickly for fixed-function silicon, and developing an advanced-node chip can cost hundreds of millions to a billion dollars. On the monetization side, OpenAI has been building an advertising business as one pillar of a diversified model alongside subscriptions, enterprise offerings, and usage-based APIs, with free-tier monetization forecast to grow sharply over the next few years.

<details><summary>References</summary>
<ul>
<li><a href="https://codeoxi.com/blog/custom-ai-chips-breaking-nvidia-grip-2026">Custom AI Chips vs Nvidia : The 2026 Silicon Shift — CodeOxi</a></li>
<li><a href="https://searchengineland.com/chatgpt-with-ads-coming-454590">ChatGPT with ads : &#x27; Free -user monetization &#x27; coming in 2026?</a></li>
<li><a href="https://openai.com/index/expanding-access-to-ai-with-chatgpt-ads/">A milestone in expanding access to AI | OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI chips`, `#Broadcom`, `#business model`, `#industry news`

---

<a id="item-5"></a>
## [WeChat Windows client&\#x27;s wcprobe.dll alleged to run 113 device checks](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

A user on X disclosed that wcprobe.dll, a device-probing module embedded in the WeChat Windows client, allegedly generates collection records across 113 distinct check dimensions. The claimed coverage spans local processes and some command-line arguments, Wi-Fi and neighbor-table data, cross-process TCP connections, hardware serial numbers and peripherals, keyboard/mouse input patterns and idle time, plus detection of remote desktop and remote-control software, UI automation, virtual machines, debuggers, and memory integrity. WeChat&\#x27;s Windows client is used by a very large number of users, and these claimed checks go well beyond routine crash reporting or basic device fingerprinting into territory that resembles anti-cheat and risk-control tooling. If accurate, the disclosure raises concrete questions about notice and consent, data minimization, and compliance with privacy laws such as China&\#x27;s PIPL, and it gives reverse engineers and privacy advocates a specific artifact to audit. The claim says the checks fire across many everyday actions — login, adding friends, posting to Moments, opening red packets, sending messages, taking screenshots, and collapsing chats — as well as on idle and scheduled full-scan cycles. It is a single unverified X post relayed via a Telegram channel, with no published binary analysis, sample hashes, or official response from Tencent, so both the 113-item count and the sensitivity of the collected fields remain unconfirmed.

telegram · zaihuapd · Dec 29, 09:06

**Background**: Device fingerprinting is a common industry practice in which an app gathers hardware and network attributes to build a stable identifier for fraud detection and risk control, and it is usually governed by privacy disclosures and consent requirements. Virtual machine, sandbox, and debugger detection is a standard defensive technique documented by MITRE ATT&amp;CK \(T1497\) and widely used in anti-cheat drivers to spot analysis environments. Memory integrity, or hypervisor-protected code integrity, is a Windows security feature designed to block tampered kernel code — which makes reading such a status meaningful, since it indicates whether the host is running a hardened configuration. wcprobe.dll traces have circulated in Chinese reverse-engineering write-ups for years, so the name is familiar to researchers even though its current behavior has not been publicly documented.

<details><summary>References</summary>
<ul>
<li><a href="https://attack.mitre.org/techniques/T1497/001/">Virtualization/Sandbox Evasion: System Checks, Sub-technique ...</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity">Enable memory integrity | Microsoft Learn</a></li>
<li><a href="https://stytch.com/docs/fraud-risk/device-fingerprinting/privacy-and-compliance">Privacy &amp; compliance - Stytch Docs</a></li>

</ul>
</details>

**Discussion**: No substantive community discussion was included with the item; it was relayed via a Telegram channel as a single X post without supporting analysis or rebuttal.

**Tags**: `#privacy`, `#security`, `#WeChat`, `#reverse-engineering`, `#telemetry`

---

<a id="item-6"></a>
## [Telegram open-sources TinyASR, INT4 Zipformer ASR covering 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published tinyasr on GitHub and Hugging Face, an INT4-quantized Zipformer speech recognition library whose per-variant models are roughly 30–38 MiB and together cover 75 languages and script variants. Founder Pavel Durov stated that TinyASR ranks first in Hugging Face&\#x27;s overall model rankings and is the best on-device speech-to-text model across those 75 languages. A production-grade multilingual ASR stack that fits in a few dozen megabytes and runs fully offline on phones, desktops and in browsers removes the need for cloud transcription for many apps, cutting latency, cost and privacy exposure. Coming from Telegram with permissive free use, it gives developers a serious alternative to larger cloud-based or Whisper-class models for edge speech features. According to the Hugging Face model card, the gzipped models take about 100 MiB in RAM, and deployment targets include mobile, desktop and WebAssembly in the browser. The headline claims — including the Hugging Face No. 1 ranking — are self-reported by the founder with no linked benchmarks or evaluation methodology, and third-party coverage describing it as beating Whisper on most non-English benchmarks remains unverified.

telegram · zaihuapd · Dec 29, 16:11

**Background**: Zipformer is a speech recognition encoder introduced in an ICLR 2024 paper as a faster, more memory-efficient evolution of the Conformer architecture, making it a common choice for edge ASR deployments. INT4 quantization stores model weights as 4-bit integers instead of 32-bit floats, shrinking download size and memory use at the cost of some accuracy. WebAssembly lets such models execute inside a web browser without server-side inference.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://alphasignal.ai/model/telegram-s-tinyasr-beats-apple-and-google-at-on-device-speech-in-75-languages">TinyASR : Free On-Device Speech Recognition for 75 Languages</a></li>
<li><a href="https://arxiv.org/abs/2310.11230">[2310.11230] Zipformer: A faster and better encoder for ... Zipformer: A faster and better encoder for automatic speech ... Structure Reorganization of Zipformer for Automatic Speech ... Zipformer, explained · Quran Lab Zipformer - Qualcomm AI Hub Paper page - Zipformer: A faster and better encoder for ... Zipformer Architecture | k2-fsa/icefall | DeepWiki</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source-models`, `#on-device-ml`, `#quantization`, `#multilingual-nlp`

---

<a id="item-7"></a>
## [Moore Threads Unveils KUAE 3.0 100,000-Card Cluster for 10T+ Parameter Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 6.0/10

At the MUSA Developer Conference 2026 on December 29, Moore Threads announced KUAE 3.0, a 100,000-card supercomputing cluster that it says supports AI training at over 10 trillion parameters. The company claims 240 EFLOPS of AI compute, 25PB of system memory and 350PB of storage, plus an AI training suite including the KUAE Insight diagnostics tool and the SimuMax performance simulation tool. If it can be delivered and independently benchmarked, a 100,000-accelerator domestic cluster would be among the largest single AI training systems announced in China and would strengthen the case for国产 GPUs as a substitute for Nvidia hardware under export restrictions. It also signals that Chinese vendors are moving from single-chip competition toward system-level scale-up architecture, where liquid cooling, interconnect and cluster software determine usable throughput. The cluster is described as a single 100,000-card liquid-cooled supernode with system power of 185MW and a claimed operating stability above 95%, but Moore Threads published no benchmark results, interconnect bandwidth, or per-card performance figures to substantiate the EFLOPS and parameter-scale claims. The accompanying software stack, KUAE Insight and SimuMax, is aimed at training fault diagnosis and automatic search for optimal parallelism strategies, including simulation of FP8 mixed-precision training and operator fusion.

telegram · zaihuapd · Dec 29, 04:22

**Background**: Moore Threads is a Chinese GPU vendor whose MUSA \(Moore Threads Unified System Architecture\) programming interface is designed to be highly CUDA-compatible, so developers can migrate existing deep learning code with relatively little rewriting. KUAE \(夸娥\) is the company&\#x27;s large-scale intelligent computing cluster product line, and its previous generations were presented mainly as systems for running large models such as DeepSeek. A supernode \(超节点\) is an AI infrastructure design that ties many accelerators together over high-bandwidth, low-latency links with unified memory addressing and typically liquid cooling and centralized power, so that a large group of GPUs behaves closer to one computing unit than to separate servers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mthreads.com/">摩 尔 线 程 官方网站 | 全栈AI 为美好世界加速 | 摩 尔 线 程 | Moore Threads</a></li>
<li><a href="https://baike.baidu.com/item/%E6%99%BA%E7%AE%97%E8%B6%85%E8%8A%82%E7%82%B9/70163146">智算超节点_百度百科</a></li>
<li><a href="https://www.163.com/dy/article/K5DOPP090511DSSR.html">国产GPU跑满血DeepSeek，已经可以100 tokens/s了！</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#China AI`

---

<a id="item-8"></a>
## [Microsoft CEO Nadella Questions Whether AI Actually Improves Ordinary Lives](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 6.0/10

In a reflective essay titled &quot;A Golden Age for the Living,&quot; Microsoft CEO Satya Nadella wrote that he sometimes catches himself wondering whether any of the current AI wave will actually leave people better off, admitting his own assessment shifts from day to day. He argued the industry has not yet proven that the technology benefits most people today, even as ever-larger models keep delivering seemingly superhuman capabilities. The admission comes from the CEO of the company that has arguably placed the largest commercial bet on AI, making it a rare counterweight to prevailing industry hype and a signal that leaders may increasingly be judged on tangible near-term outcomes for ordinary users. Nadella also called for practical impact today and for keeping humans in control of AI agents, which could influence how Microsoft frames its roadmap and product messaging. Nadella drew on historian Ada Palmer&\#x27;s work on the Renaissance, noting that an era which produced Michelangelo&\#x27;s David and Leonardo&\#x27;s Mona Lisa also brought hardship—Petrarch described &quot;varied and confusing storms&quot;—and therefore argued AI should not merely build things future generations will marvel at, but improve life for people living now. He framed the post as an open uncertainty rather than a rejection of AI, and stressed human control over agents as a practical requirement.

telegram · zaihuapd · Dec 29, 13:24

**Background**: The essay references the AI industry&\#x27;s dominant strategy of scaling—training ever-larger models with more parameters, data and compute—because scaling laws describe how model performance predictably improves as those factors grow, which is why bigger models feel like a leap in capability. The Renaissance analogy is a caution that spectacular cultural or technological achievements do not automatically translate into broad wellbeing for the people living through them. Nadella&\#x27;s public essay series has over the past year focused increasingly on AI&\#x27;s risks and on who benefits from the technology.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/satya-nadellas-unease-about-ai-microsoft-ceo-openly-wonders-if-people-will-be-better-off/">Satya Nadella’s unease about AI: Microsoft CEO openly wonders ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/microsoft-ceo-satya-nadella-questions-035251804.html?fr=sycsrp_catchall">Microsoft CEO Satya Nadella Questions Whether AI Is Actually ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Neural_scaling_law">Neural scaling law - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Industry Commentary`, `#Microsoft`, `#AI Societal Impact`, `#Tech Leadership`

---

<a id="item-9"></a>
## [Gemini tests on-device offline chat with downloadable Gemma 4 model](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 6.0/10

An APK teardown of the Android Google app reveals a test interface that lists Gemma 4 as a downloadable model for Gemini offline chat, with a download package of roughly 2.6 GB. The UI reportedly lets users switch between cloud and on-device models within the same conversation, and includes background downloading, checksum verification, and retry-on-failure logic. If shipped, offline on-device inference would let Gemini answer without a network connection and keep prompts on the phone, which matters for privacy, latency, and reliability in poor connectivity. It also marks a shift of Google&\#x27;s flagship assistant toward a hybrid cloud-plus-local architecture similar to what competitors and open-source local model stacks are already pursuing. Gemini&\#x27;s interface is only visible in decompiled code from an unreleased build, so the offline reply quality cannot be tested and Google has given no launch date or device requirements. The ~2.6 GB package size suggests a quantized small-model variant rather than the larger Gemma 4 checkpoints, since a download of that size must fit within typical phone storage and memory budgets.

telegram · zaihuapd · Dec 29, 15:26

**Background**: Gemma 4 is Google&\#x27;s latest open-weight model family, released in four sizes — E2B, E4B, 26B and 31B — where the two small E2B/E4B variants are designed to run directly on devices such as smartphones and Raspberry Pi boards, while the 26B version uses a mixture-of-experts design for fast inference. An APK teardown means decompiling an Android app package to uncover strings, layouts and logic for features that are not yet enabled for users. On-device LLMs are typically shrunk via quantization so a multi-billion-parameter model fits into a few gigabytes of phone storage and RAM.

<details><summary>References</summary>
<ul>
<li><a href="https://36kr.com/p/3796423353949192">谷 歌 Gemma 4 深度评测：最强 端 侧 模 型 并不完美，但很适合手机-36氪</a></li>
<li><a href="https://m.163.com/dy/article/KS3BBSR4051100B9.html">谷 歌 Gemma ...</a></li>
<li><a href="https://juejin.cn/post/7627002812342665270">谷 歌 开源 Gemma 4 ：31B 打爆 600B， 端 侧 AI...</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Gemma`, `#on-device AI`, `#Android APK teardown`, `#offline inference`

---