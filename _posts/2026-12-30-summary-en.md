---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30 23:03:38 +0000
lang: en
report: default
---

> From 177 items, 12 important content pieces were selected

---

1. [26-Year-Old glibc Flaw Lets Any Local User Become root via Locale Settings](#item-1) ⭐️ 8.0/10
2. [Alibaba Launches Qwen-Audio-4 Speech Models, TTS Tops Two Global Leaderboards](#item-2) ⭐️ 7.0/10
3. [Oracle to Borrow $15.7B From Broadcom for OpenAI Jalapeño Chips, Lease to OpenAI](#item-3) ⭐️ 7.0/10
4. [Qwen Releases Qwen-Image-3.5 for Generation and Multi-Turn Editing](#item-4) ⭐️ 7.0/10
5. [Xiaomi unveils Xiaomi-Robotics-2 embodied model with 20-hour autonomous shifts](#item-5) ⭐️ 7.0/10
6. [China Sets First Mandatory National Standard for L2 Driver Assistance, Effective 2027](#item-6) ⭐️ 7.0/10
7. [Greece Bans Social Media for Under-15s, First in the EU](#item-7) ⭐️ 7.0/10
8. [SpaceX Engineers Allegedly Used Anthropic Models to Train Grok, Access Cut Off](#item-8) ⭐️ 7.0/10
9. [Reddit user: Claude desktop 20.3155.2 still ships two fingerprinting services](#item-9) ⭐️ 6.0/10
10. [Taobao Flash Sale and Meituan each fined 2M RMB over group-buy violations](#item-10) ⭐️ 6.0/10
11. [Seedance revenue dips as ByteDance readies agent-based Seedance 3.0 for Spring Festival](#item-11) ⭐️ 6.0/10
12. [Google App Code Hints Gemini Live Could Soon Control Android Apps in Real Time](#item-12) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [26-Year-Old glibc Flaw Lets Any Local User Become root via Locale Settings](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

Security researchers at Wakefield \(credited as Yigit Colakoglu, Toon Kling, Ozgun Kultekin and Taha Biyikli\) disclosed a 26-year-old local privilege-escalation flaw in glibc, tracked as CVE-2026-136270, which lets an unprivileged user obtain root without a password simply by manipulating locale settings. The bug was found by AI agents probing how glibc reports an invalid option under the UTF-7 character set, and it was fixed on December 8, though most systems are still vulnerable. glibc is the core C library behind virtually every mainstream Linux distribution, and the researchers reproduced the exploit on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch, so a huge share of servers, desktops and cloud instances running default installations are exposed to local privilege escalation. The disclosure also stands out because the bug was uncovered by autonomous AI agents for what the researchers describe as a few cents of compute, suggesting AI-driven fuzzing could surface other long-dormant flaws in critical infrastructure code. The flaw lies in the UTF-7 conversion path: an error message string was found to extend past the end of its translation into attacker-controlled bytes, and because getopt passed that translated string as the format string to fprintf, the excess bytes could be used to write to memory with root privileges. The root cause dates back to September 2000, when Bruno Haible added UTF-7 support to glibc as a workaround for mail systems that could only handle 7-bit ASCII, and no proof-of-concept exploit has been published yet.

telegram · zaihuapd · Dec 30, 05:37

**Background**: glibc \(the GNU C Library\) supplies the standard C routines used by nearly all Linux programs, including command-line argument parsing in getopt, memory allocation and message formatting. Locale settings are governed by environment variables such as LANG and LC\_ALL, which let an ordinary user choose the language and character set used when a program prints its output, so a bug triggered while rendering a translated error message can be reached by unprivileged users. Local privilege escalation is particularly dangerous on multi-user and shared-hosting systems, where a compromised low-privilege process can become full root.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>

</ul>
</details>

**Tags**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#ai-agents`

---

<a id="item-2"></a>
## [Alibaba Launches Qwen-Audio-4 Speech Models, TTS Tops Two Global Leaderboards](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 speech model family on December 30, covering real-time interaction \(Live\), text-to-speech \(TTS\), and speech recognition \(ASR\). The TTS model claimed the top spot globally on Artificial Analysis for both speech synthesis and voice cloning. Sweeping both Artificial Analysis TTS leaderboards gives Alibaba a credible claim to state-of-the-art speech generation, intensifying competition with labs like OpenAI and ElevenLabs in an area where Chinese language quality and dialect coverage have historically been weak points. The ¥0.18-per-minute entry price also signals a push to commoditize real-time voice agents for developers. The TTS model supports 138 languages and 24 dialects, with a reported Chinese character error rate of 2.16%. All three models are already available via API on the Qwen AI platform, and Alibaba says part of the post-training for the trio ran on its in-house Pingtouge Zhenwu 810 chip, which can process 4.65 million tokens and 60 hours of audio per card per hour.

telegram · zaihuapd · Dec 30, 07:04

**Background**: Qwen \(通义千问\) is Alibaba&\#x27;s flagship model family, spanning large language, vision, audio and code models. Artificial Analysis is an independent benchmarking site that ranks models and API providers on quality, price and latency, and its speech sections are closely watched as a vendor-neutral reference. Voice cloning refers to synthesizing new speech in a target person&\#x27;s timbre from a short audio sample. Zhenwu \(真武\) is Alibaba&\#x27;s in-house AI chip line from its T-Head \(平头哥\) semiconductor unit; the Zhenwu 810 E, its first-generation training-and-inference chip, ships with 96GB of HBM2e, 700GB/s inter-chip interconnect, PCIe 5.0 and roughly 400W power draw.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/049/656.htm">用自研 真 武 810 练出世界最强音：阿里 Qwen-Audio-4-TTS...</a></li>
<li><a href="https://c.m.163.com/news/a/KKHCFUTT053173G0.html?from=subscribe">阿里自研AI 芯 片 “ 真 武 ”曝光，性能追 平 英伟达H20</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#speech-models`, `#TTS`, `#ASR`, `#Alibaba`, `#Qwen`, `#model-release`

---

<a id="item-3"></a>
## [Oracle to Borrow $15.7B From Broadcom for OpenAI Jalapeño Chips, Lease to OpenAI](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

According to The Information, citing two people familiar with the matter, Oracle has arranged to borrow up to $15.7 billion from Broadcom to purchase OpenAI&\#x27;s Jalapeño custom chips, which it would then lease to OpenAI. Both companies disclosed matching terms in regulatory filings but did not name the counterparty or the chip involved. The deal would turn a chip vendor into a lender and a cloud customer into a landlord, a striking example of the vendor and circular financing structures now propping up enormous AI infrastructure spending. If confirmed, it shows how cash-poor but compute-hungry AI labs are relying on balance-sheet engineering from suppliers to keep capacity growing. The financing totals up to $15.7 billion, with Oracle reported to be able to lease the acquired chips back to OpenAI, and the figures come from unnamed informants with no disclosed interest rate, term, or collateral. Neither Oracle nor Broadcom has named each other or the chip in its filings, so the precise structure remains unconfirmed.

telegram · zaihuapd · Dec 30, 07:31

**Background**: Jalapeño is OpenAI&\#x27;s first custom-designed inference chip, unveiled with Broadcom on June 24, 2026 as an &\#x27;Intelligence Processor&\#x27; built from scratch for large language model inference, with early tests showing better performance per watt. Broadcom has become the dominant enabler of custom AI ASICs, holding an estimated 70% share of the design services market. Such arrangements fit into a broader 2020s pattern of circular AI infrastructure financing, in which suppliers also fund or lend to the customers buying their products, raising concerns about hidden contagion risk across the AI boom.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/jalapeno-first-results/">Jalapeño ’s first results show industry-leading speed and... | OpenAI</a></li>
<li><a href="https://rits.shanghai.nyu.edu/ai/openai-and-broadcom-unveil-jalapeno-a-custom-llm-inference-chip/">OpenAI and Broadcom Unveil Jalapeño , a Custom LLM Inference Chip</a></li>
<li><a href="https://builtin.com/articles/ai-circular-financing">How Circular Financing Is Fueling the AI Boom | Built In</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#OpenAI`, `#Oracle`, `#Broadcom`, `#custom chips`, `#vendor financing`

---

<a id="item-4"></a>
## [Qwen Releases Qwen-Image-3.5 for Generation and Multi-Turn Editing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

On December 30, Alibaba&\#x27;s Qwen team released Qwen-Image-3.5, an image model supporting text-to-image, image-to-image, and multi-turn editing. The team claims the model maintains pixel-level consistency across more than 100 edit rounds, accepts up to 10 reference images, natively outputs RGBA images with transparency, and renders text in dozens of languages, priced at $0.008 per input image and $0.012/$0.024 per 1K/2K output image. Long edit chains that previously degraded after three to five rounds are a major pain point for design, e-commerce, and content-production workflows, so a model that holds consistency over 100+ rounds could make iterative AI editing commercially viable. Adding native RGBA output and multi-reference conditioning in one release also matters because it lets images be used directly in UI assets and product compositing without post-processing cut-outs. Qwen&\#x27;s documentation says both inference speed and consistency retention improved notably over the previous generation, but the consistency mode must be actively enabled and requires resubmitting each prior output as the reference for the next round. Because those resubmitted images are billed as input images, long edit chains accumulate both input and output costs, with 1K and 2K input images priced the same at $0.008.

telegram · zaihuapd · Dec 30, 09:56

**Background**: Qwen-Image is Alibaba&\#x27;s in-house image generation model line, and earlier versions such as Qwen-Image-2.1 already introduced end-to-end native RGBA generation using a 64-channel RGBA autoencoder with a dedicated alpha prediction branch and a layered KL-divergence loss, supporting semi-transparent effects like glass reflection and soft shadows. Multi-reference conditioning is an active research area: most current image generation frameworks rely on single-source inputs such as one text prompt or one reference image, and studies such as MultiRef show that even strong systems struggle to combine multiple visual references. Long-horizon iterative editing has similarly been limited by drift, where each round of re-generation slowly erodes detail, text legibility, and subject identity.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.qianwenai.com/docs/models/qwen-image-3-5">qwen-image-3.5 - 千问AI平台</a></li>
<li><a href="https://www.unite.ai/zh-cn/alibabas-qwen-image-3-5-targets-consistency-beyond-100-edits/">Alibaba 的 Qwen-Image-3.5 旨在实现 100 多轮编辑后仍保持一致 – Uni...</a></li>
<li><a href="https://blog.csdn.net/gitblog_00980/article/details/168421876">深度拆解：Qwen-Image-2.1 的 RGBA 原生透明图，是怎么端到端练出来的...</a></li>

</ul>
</details>

**Tags**: `#image-generation`, `#Qwen`, `#multimodal-models`, `#image-editing`, `#model-release`

---

<a id="item-5"></a>
## [Xiaomi unveils Xiaomi-Robotics-2 embodied model with 20-hour autonomous shifts](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi released Xiaomi-Robotics-2, which it describes as China&\#x27;s first &\#x27;out-of-the-box&\#x27; embodied model for real-world scenarios, reporting 78.1% average task progress and 54.2% success across 48 open-task evaluations. In a bin-teardown workstation at its EV factory, the model drove two robots for 20 continuous hours of autonomous work, folding 3,294 bins, and Xiaomi says it plans to open-source the model and offer an API. It pairs reported industrial-scale validation with a stated plan to open-source the weights and expose an API, a combination that could lower the barrier for other robotics teams to build on a general-purpose manipulation policy. With a major consumer-tech company entering the embodied-AI race, competition in VLA-style foundation models extends beyond startups and research labs into manufacturing-heavy players. Xiaomi claims the model completes 200+ open tasks in unseen environments from natural-language instructions using a single set of weights, covering deformable objects, hinge opening and closing, and tool use, while the 48-task evaluation spans object shifting, alignment, pose adjustment and articulated mechanisms. It also says fine-tuning with one-fifth of the data matches the previous generation&\#x27;s results with full data, but all figures are self-reported with no independent verification and no open-source date or license has been given.

telegram · zaihuapd · Dec 30, 11:40

**Background**: Vision-language-action \(VLA\) models are a class of multimodal foundation models that unify visual perception, language instructions and low-level robot actions so that one policy can be adapted to many manipulation tasks instead of training a new controller for each one. Out-of-the-box generalization — working in unseen environments without demonstrations or retraining — is widely seen as the key unsolved hurdle for these systems, and benchmarks increasingly test tasks like rope or cloth manipulation alongside conventional pick-and-place. Xiaomi&\#x27;s claim of 20 hours of continuous factory operation targets a separate pain point: long-horizon reliability of learned policies in production settings.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vision%E2%80%93language%E2%80%93action_model">Vision–language–action model - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2406.09246">OpenVLA: An Open-Source Vision-Language-Action Model Module 4 - Vision-Language-Action Models | Physical AI ... OpenVLA: An Open-Source Vision-Language-Action Model - GitHub Vision-Language-Action Models for Robotics: A Review Towards ... How Visual-Language-Action (VLA) Models Work</a></li>
<li><a href="https://robot-fm-safety.github.io/">Trustworthy Embodied Foundation Models : Safety by Design versus...</a></li>

</ul>
</details>

**Tags**: `#embodied-ai`, `#robotics`, `#foundation-models`, `#xiaomi`, `#open-source`, `#VLA`

---

<a id="item-6"></a>
## [China Sets First Mandatory National Standard for L2 Driver Assistance, Effective 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

On December 30, China&\#x27;s State Administration for Market Regulation \(SAMR\) announced that the mandatory national standard GB 47955—2026, &quot;Intelligent and Connected Vehicle — Safety Requirements of Combined Driver Assistance System,&quot; will take effect on January 1, 2027. It is the country&\#x27;s first mandatory standard for L2-level combined driving assistance and divides functions into three categories: basic single-lane, basic multi-lane, and navigate/lead driving assistance \(NOA\). Every automaker selling L2-capable vehicles in the world&\#x27;s largest auto market will have to certify its systems against this standard rather than relying on voluntary recommended standards, raising the cost and compliance bar for ADAS features. Because L2 functions are already on roughly 70% of new passenger cars sold in China, the rule translates directly into design changes for driver monitoring, human-machine interfaces, and legal responsibility allocation across the industry. Beyond the three-tier classification, the standard sets explicit requirements for driver state monitoring \(DMS\) and human-machine interaction, clarifies the boundary of responsibility between driver and system, adds domestic road test scenarios such as construction-zone recognition and response and roundabout passage, and mandates data recording. Reported details of the driver-monitoring provisions include real-time detection of whether the driver&\#x27;s hands are on the wheel at speeds above 10 km/h, closing off the common trick of lightly touching the steering wheel to defeat the system.

telegram · zaihuapd · Dec 30, 13:38

**Background**: L2 combined driving assistance covers systems that can handle steering and speed control together but still require the driver to supervise at all times — including lane-centering \(LCC\), auto lane change \(ALC\), and navigate-on-autopilot \(NOA\), a feature generally seen as sitting between L2 and L3. In China such functions were previously governed largely by voluntary recommended standards \(GB/T series\), leaving scope for marketing overreach and inconsistent safety performance. Official data put L2 penetration in passenger cars at about 70.5% and NOA at about 34.2% in 2026, and the Ministry of Industry and Information Technology published a plain-language explainer of the standard in July 2026 to prepare the industry.

<details><summary>References</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/showGb?type=online&amp;hcno=A606486C4B8AFC2BE009FE3705E31B2E&amp;request_locale=zh">国家标准|GB 47955-2026</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_6719fb0ceedc4c73bbd606ab18d0cf57.html">一图读懂强制性国家标准GB 47955—2026《智能网联汽车 组合驾驶辅助系...</a></li>
<li><a href="https://www.163.com/dy/article/KALG9QLP05383ZUN.html">163.com/dy/article/KALG9QLP05383ZUN.html</a></li>

</ul>
</details>

**Tags**: `#autonomous-driving`, `#regulation`, `#ADAS`, `#China`, `#automotive-safety`

---

<a id="item-7"></a>
## [Greece Bans Social Media for Under-15s, First in the EU](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

Starting January 1, Greece becomes the first EU member state to ban children under 15 from social media, covering Facebook, Instagram, TikTok and LinkedIn, with YouTube and Snapchat subject only to restrictions on their social features. The law, passed in October, draws the line by birth year — those born in 2012 may keep using the platforms, while those born in 2013 must wait until January 1, 2028 — and Meta and TikTok have pledged to deactivate underage accounts, with non-compliant platforms facing fines of up to 6% of global annual revenue. This is the first national under-15 social media ban inside the EU, creating a regulatory precedent that will shape age-verification engineering and compliance design across the bloc as other member states and Brussels weigh similar measures. Platforms operating in Greece now face concrete obligations — age-gating by birth year, account deactivation and revenue-linked penalties — that go beyond the baselines of the Digital Services Act. Compliance hinges on birth-year age-gating rather than document uploads, meaning platforms must rely on less certain signals such as self-declared dates or behavioural and device-based estimation, which leaves room for evasion. The 6% of global annual revenue penalty mirrors the maximum fine structure used elsewhere in EU platform regulation, and partial exemptions for YouTube and Snapchat suggest the law targets interactive social features rather than passive video consumption.

telegram · zaihuapd · Dec 30, 15:23

**Background**: Age verification is a long-standing tension in online child-safety regulation: laws such as the US COPPA, the UK Online Safety Act and the EU&\#x27;s Digital Services Act all pressure platforms to keep minors away from certain services, but doing so without collecting identity documents is technically hard and privacy-sensitive. The EU&\#x27;s Digital Services Act guidelines under Article 28 push platforms toward knowing whether a user is a minor, and a proposed EU Kids Act would set a bloc-wide minimum age of 15 for social media accounts. Greece joins a small but growing group of countries moving ahead nationally, following Australia&\#x27;s under-16 ban and a planned UK measure, with similar laws raising unresolved questions about enforcement and biometric verification.

<details><summary>References</summary>
<ul>
<li><a href="https://theailab.org/insights/eu-kids-act-explained">EU KIDS Act Explained: Ages , Rules and Article 28(3)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Online_age_verification_laws_by_country">Online age verification laws by country - Wikipedia</a></li>
<li><a href="https://idura.eu/blog/digital-services-act">Digital Services Act : What Is It and What Does It Do?</a></li>

</ul>
</details>

**Tags**: `#social-media-regulation`, `#age-verification`, `#eu-policy`, `#platform-compliance`, `#child-safety`

---

<a id="item-8"></a>
## [SpaceX Engineers Allegedly Used Anthropic Models to Train Grok, Access Cut Off](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to people familiar with the matter, SpaceX engineers secretly used Anthropic&\#x27;s AI models to help train the Grok chatbot, prompting Anthropic executives to raise an objection with SpaceX. SpaceX then immediately cut off employee access to Anthropic&\#x27;s models and halted a Grok training program involving several hundred employees, with Tesla engineers&\#x27; access also severed at the same time. The episode sets an early precedent for how AI vendors enforce terms of use against large enterprise customers who use a competitor&\#x27;s model outputs to train their own systems. It also sharpens the rivalry between Musk&\#x27;s xAI and Anthropic at a moment when model distillation and API misuse are becoming central legal and policy battlegrounds in the AI industry. Access was restored for Tesla engineers within days and for some SpaceX engineers as well, but those involved in Grok training were permanently blocked. The report, published by The New York Times under the headline &quot;How Elon Musk Copied Anthropic&\#x27;s A.I. and Got Caught,&quot; is based on unnamed sources and provides no technical specifics on the scale or method of the alleged model use.

telegram · zaihuapd · Dec 30, 15:59

**Background**: Anthropic&\#x27;s commercial terms prohibit customers from using Claude outputs to train competing AI models, and in December 2026 the company tightened those rules, saying its next-generation Opus models would refuse to assist external users with large-language-model pretraining work. Using one model&\#x27;s outputs to train another is known as distillation — a widely used but legally contested technique that has already fueled disputes such as OpenAI&\#x27;s accusations against DeepSeek. Grok is the chatbot developed by xAI, Elon Musk&\#x27;s AI company; SpaceX and Tesla are separate Musk-run companies whose engineers were drawing on Anthropic&\#x27;s models.

<details><summary>References</summary>
<ul>
<li><a href="https://m.guancha.cn/ChanJing/2026_12_25_914025.shtml">反Claude条款！中国AI开源产品定向封杀Anthropic-观察者网</a></li>
<li><a href="https://news.qq.com/rain/a/20261222A0EERR00">名家视点｜模型蒸馏的法律争议及应对_腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#AI industry news`, `#Anthropic`, `#xAI/Grok`, `#AI policy &amp; terms of use`, `#SpaceX/Tesla`

---

<a id="item-9"></a>
## [Reddit user: Claude desktop 20.3155.2 still ships two fingerprinting services](http://s-cdn.anthropic.com/) ⭐️ 6.0/10

A Reddit user reports that after updating the Claude desktop client to build 20.3155.2, two Anthropic device-fingerprinting services — Sift and Glistening Summit — are still present, while the previously disclosed Umber Finch module appears to have been removed. The user says the build still downloads a script named s-122.js and that the login page requests a 1×1 GIF from s-cdn.anthropic.com carrying 79 parameters, covering screen size, memory, CPU thread count and timezone, along with checks for automation, private browsing and ad blockers. Claude&\#x27;s desktop app is used for both personal chats and enterprise work, so covert device fingerprinting raises trust and compliance questions — particularly for users in regulated industries who must account for telemetry leaving their machines. It also puts pressure on Anthropic to disclose what its client collects, given the company&\#x27;s public positioning around AI safety and transparency. The claim comes from a single Reddit post relayed by an aggregator, with no independent verification, packet captures or Anthropic response included in the report. According to the description, Glistening Summit appears to be a switched-off or dormant module while Sift remains active, and the 1×1 GIF is a classic &quot;web bug&quot; technique for transmitting event data without any visible UI.

telegram · zaihuapd · Dec 30, 05:06

**Background**: Device fingerprinting is a common anti-fraud technique: a client script reads stable hardware and browser characteristics — screen resolution, RAM, CPU cores, timezone — and probes for automation flags, private-browsing modes or ad blockers to build a signature that identifies a machine and flags suspicious activity. Services like Sift are commercial fraud-prevention platforms that Anthropic appears to use for abuse and bot detection; the 1×1 GIF endpoint is simply the transport, since an image request can carry that data in its query string. The disclosure follows an earlier report that Anthropic removed a hidden module called Umber Finch from Claude Desktop and disabled comparable data collection on its iOS and Android apps.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html">Anthropic Removes Hidden Claude Desktop Fingerprinting Module ...</a></li>
<li><a href="https://news.sulat.com/2026/12/30/claude-desktop-sift/">Claude Desktop’s other two device checks: Sift explained</a></li>
<li><a href="https://www.vanoirbeek.com/en/blog/claude-glistening-summit-sift-explained">Glistening Summit in Claude Desktop: what is it?</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#device-fingerprinting`, `#anthropic`, `#claude-desktop`, `#telemetry`

---

<a id="item-10"></a>
## [Taobao Flash Sale and Meituan each fined 2M RMB over group-buy violations](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 6.0/10

Shanghai&\#x27;s market regulator fined Taobao Flash Sale \(Alibaba\) 2 million RMB for acquiring merchants&\#x27; core operating permissions within its &quot;爆品团&quot; \(hot-item group-buy\) channel — creating and deleting products and altering settlement prices and product names — without consulting the merchants involved. Beijing&\#x27;s regulator separately fined Meituan 2 million RMB for failing to investigate repeated merchant complaints that they were forcibly enrolled in &quot;拼好饭&quot; \(group-buy delivery\), with unauthorized activations of the service persisting. The parallel penalties signal that Chinese regulators are now treating merchant autonomy over pricing and listings as an enforcement priority for the instant-commerce and group-buy delivery businesses that Alibaba and Meituan are pushing hard into. For platforms betting on low-price channels to drive order volume, the rulings draw a line between discount-driven growth and interference with how merchants run their own storefronts. Both fines were 2 million RMB and stem from conduct rather than a single incident: Meituan&\#x27;s case turned on its failure to verify and rectify complaints, and the Shanghai case on permissions taken over without consultation rather than on price levels themselves. Notably, the Taobao Flash Sale complaint was reportedly raised by a rival Meituan manager on behalf of a merchant, according to Chinese media coverage of an earlier typical case.

telegram · zaihuapd · Dec 30, 09:01

**Background**: &quot;拼好饭&quot; is Meituan&\#x27;s group-buy delivery service launched in 2020, in which diners join pooled orders from a small fixed menu so merchants cook in bulk and couriers deliver in batches, keeping prices low; by 2025 it had more than 270 million users and peak daily orders above 35 million. &quot;爆品团&quot; is the low-price takeout section added to Taobao Flash Sale, Alibaba&\#x27;s instant-commerce brand, after Ele.me&\#x27;s group-buy \(&quot;拼团&quot;\) business was upgraded into it. Chinese platform-economy rules require platforms to respect merchants&\#x27; independent pricing and to act on merchant complaints, which is the basis for both penalties.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E6%8B%BC%E5%A5%BD%E9%A5%AD">拼好饭 - 维基百科，自由的百科全书</a></li>
<li><a href="https://finance.sina.com.cn/tech/roll/2025-07-27/doc-infhxqvn0649614.shtml">淘 宝 闪 购 表示不会做“0元 购 ”这类事 京东拟以22...</a></li>
<li><a href="https://www.163.com/dy/article/KVNCS9DL05562SCF.html">163.com/dy/article/KVNCS9DL05562SCF.html</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#China tech`, `#platform governance`, `#e-commerce`, `#antitrust`

---

<a id="item-11"></a>
## [Seedance revenue dips as ByteDance readies agent-based Seedance 3.0 for Spring Festival](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 6.0/10

LatePost reported that ByteDance&\#x27;s annualized recurring revenue \(ARR\) for its Seedance video-generation model once approached $4.5B in the second half of the year but has since declined, and that the company plans to release Seedance 3.0 around the 2027 Spring Festival with a larger parameter scale and stronger Agent capabilities. The new model was originally designed to merge generation and editing, letting users create clips from short instructions and then modify specific parts through conversation. The reported numbers make Seedance one of the highest-grossing AI video models globally, so a decline would be a significant signal for the economics of AI video generation and for how fast Chinese AI vendors can convert model capability into recurring cloud revenue. The roadmap also shows ByteDance pushing toward agentic, conversational editing, an interface bet that could reshape how creators work with generated video. Domestic animation and short-drama \(&quot;manju&quot;\) companies reducing production is cited as a drag on revenue, although overseas income now accounts for more than half of the total. A Volcano Engine \(火山引擎\) official said the revenue figures are inaccurate, and the reporting relies on unnamed sources without published breakdowns.

telegram · zaihuapd · Dec 30, 09:39

**Background**: Seedance is ByteDance&\#x27;s in-house family of video-generation models, first released in June 2025; Seedance 2.0, launched in February 2026, uses a unified multimodal audio-video joint generation architecture that accepts text, image, audio and video as inputs and supports reference-based editing. ByteDance sells commercial access to these models through its cloud arm Volcano Engine, which is why annualized recurring revenue — a common metric that annualizes the latest monthly revenue run-rate — surfaces in coverage of its AI business. Video generation has been a leading contributor to ARR among Chinese AI vendors, though recent industry tallies suggest that growth in this category is flattening.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/Seedance_2.0">Seedance - 维基百科，自由的百科全书</a></li>
<li><a href="https://seed.bytedance.com/zh/seedance2_0">Seedance 2.0 - seed.bytedance.com</a></li>
<li><a href="https://news.qq.com/rain/a/20261209A06NMF00">AI 收 入 增速掉档，中美差距又拉大了_腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#AI video generation`, `#ByteDance`, `#Seedance`, `#AI business/revenue`, `#industry news`

---

<a id="item-12"></a>
## [Google App Code Hints Gemini Live Could Soon Control Android Apps in Real Time](https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/) ⭐️ 6.0/10

A teardown of Google app version 17.88 by Android Authority uncovered code references to foreground screen control and a new cursor button next to the Gemini Live shortcut, whose long-press tooltip reads &quot;Start Real Time Computer Use.&quot; Tapping the button currently does nothing, and the accompanying strings suggest a foreground session might only be permitted to launch a limited set of apps. If it ships, this would turn Gemini Live from a voice assistant that answers questions into an agent that actually operates the app on your screen, putting Google in direct competition with the &quot;computer use&quot; capabilities already demonstrated by Anthropic&\#x27;s Claude and various open-source agents. It is a strong signal that Google intends Android to be a first-class platform for voice-driven AI agents. The findings come purely from in-development code and non-functional UI, so there is no working demo and the feature may never ship; Gemini Live remains limited to conversation without screen control. Notably, the strings suggest foreground sessions — where Gemini can see and act on the active app — may be restricted to a whitelist of supported apps rather than working system-wide.

telegram · zaihuapd · Dec 30, 12:10

**Background**: Gemini Live is Google&\#x27;s conversational voice mode in the Gemini app, letting users talk to the AI naturally, interrupt it, or change topics mid-sentence. &quot;Computer use&quot; is the industry term for AI agents that perceive a screen and click, type, and navigate real software interfaces the way a person would; Anthropic&\#x27;s Claude first demonstrated the concept in late 2024, and by 2026 several open-source computer-use agents exist. Android Authority routinely performs APK teardowns, decompiling Google Play app packages to spot unreleased features in code before they are officially announced.

<details><summary>References</summary>
<ul>
<li><a href="https://gemini.google/overview/gemini-live/">Gemini Live – Ask AI a question in any mode you choose</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/">Gemini Live becomes a proactive personal agent - The Keyword</a></li>
<li><a href="https://www.diosapp.com.cn/ai-tutorial/computer-use/">怎么让 AI 操控电脑？Computer Use 完全指南 | AGI狂热分子的每日AI ...</a></li>

</ul>
</details>

**Tags**: `#Gemini Live`, `#Android`, `#AI agents`, `#Google`, `#APK teardown`

---