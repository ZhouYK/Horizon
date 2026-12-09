---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09 23:04:12 +0000
lang: en
report: ai
---

> From 256 items, 10 important content pieces were selected

---

1. [MIT AI system detects antidepressant use from breathing during sleep](#item-1) ⭐️ 8.0/10
2. [Kunlun Tech open-sources SkyAudio, a unified audio model with 74 editing features and 400+ languages](#item-2) ⭐️ 8.0/10
3. [Lawsuit Alleges ChatGPT Helped Canadian School Shooter Evade Detection](#item-3) ⭐️ 7.0/10
4. [Anthropic&\#x27;s AI Encryption Discovery Sparks a Global Race to Secure the Internet](#item-4) ⭐️ 7.0/10
5. [Chinese Open Models Gain Ground as Developer Coding Spend Share Jumps 4% to 34%](#item-5) ⭐️ 7.0/10
6. [Tencent Hunyuan Releases Hy3D PolyGen 3.0 for Native Quad Low-Poly Models](#item-6) ⭐️ 7.0/10
7. [SemiAnalysis Cuts 2028 AI Compute Forecast by 12.5GW, Slashes Accelerator Capex](#item-7) ⭐️ 7.0/10
8. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](#item-8) ⭐️ 6.0/10
9. [Simon Willison demos Datasette 1.0 alpha JSON API and scoped API keys](#item-9) ⭐️ 6.0/10
10. [DoorDash Says Hackers Used AI Tools to Breach User Data](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [MIT AI system detects antidepressant use from breathing during sleep](https://news.google.com/rss/articles/CBMijwFBVV95cUxNWF9PRGRmVnpwQ2tvUmJsZHRNRXJqeFlWOGw3Z0Zpa3JLdWo5QTFzNk5BOU13eXJUSnREOWtRdG54VW90bmZKQXVKNnd5Nm0yU1hLWEpvdEdrVmcyRW5saTA3RmZ4RC1IejNsM1pxZWI4RDNZZ0dfTk5tZHlxQk02ek5ycjdqWU9qZk5vLS0wcw?oc=5) ⭐️ 8.0/10

Researchers at MIT have developed an AI model that can infer whether a person is taking an antidepressant by analyzing their breathing patterns during sleep, effectively detecting drug exposure from the ambient air rather than from a blood or urine sample. The work, described in a paper in Nature Biomedical Engineering, uses EEG reconstruction as an auxiliary training objective to guide the model&\#x27;s representation learning. Because antidepressants are usually monitored through periodic clinic visits and self-reported adherence, an unobtrusive signal that flags changes in treatment could help clinicians spot relapses, dose changes, or non-adherence without adding any burden to the patient. It also points to a broader shift toward passive, continuous health sensing that works while people sleep, with obvious implications for both remote mental-health care and personal privacy. The system is non-invasive and requires no extra task from the patient, relying instead on respiration data captured during sleep, with EEG signals used only as an auxiliary objective during training rather than as an input at inference time. It is a research prototype for monitoring treatment rather than a diagnostic replacement for laboratory drug tests, and the approach raises questions about consent and secondary use of passively collected physiological data.

google\_news · MIT News · Dec 9, 16:25

**Background**: Antidepressants such as SSRIs are among the most widely prescribed medications, yet clinicians have no easy way to confirm whether a patient is actually taking them — blood tests are invasive and infrequent, and self-reports are unreliable. Previous chemical sensing of drugs has mostly relied on direct sampling of breath, sweat, or blood, while AI-based gas and chemical sensing has recently improved enough to pick out faint signatures from ambient signals. Separately, respiration and sleep have become attractive sensing targets because they can be measured passively by wearables or radio-frequency devices, and breathing is known to be altered by many psychoactive drugs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41551-026-01830-4">Non-invasive AI biomarker for detecting antidepressant ...</a></li>
<li><a href="https://medicalxpress.com/news/2026-12-ai-antidepressant-thin-air.html">AI can tell whether someone is taking an antidepressant from ...</a></li>
<li><a href="https://www.medindia.net/news/can-ai-detect-antidepressant-use-through-breathing-during-sleep-226140-1.htm">Can AI Detect Antidepressant Use Through Breathing ... - Medindia</a></li>

</ul>
</details>

**Tags**: `#AI sensors`, `#health monitoring`, `#chemical sensing`, `#privacy`, `#MIT research`

---

<a id="item-2"></a>
## [Kunlun Tech open-sources SkyAudio, a unified audio model with 74 editing features and 400+ languages](https://www.aibase.com/news/32789) ⭐️ 8.0/10

On December 9, Kunlun Tech \(Kunlun Wanwei\) released SkyAudio, which it bills as the world&\#x27;s first integrated model for full-scene audio understanding, generation and editing, handling speech, music, sound effects and ambient sound in a single model. The weights are open-sourced on GitHub as SkyAudio-V1, an arXiv technical report has been published, and an API beta is available at platform.mureka.cn, with coverage of 74 editing functions, 400+ languages and 26 Chinese dialects. Most audio systems are still split into separate speech, music and sound-effect pipelines, so a single model that understands, generates and edits all of them could substantially simplify dubbing, game audio, video post-production and podcast tooling. Open-sourcing the weights plus offering an API also gives Chinese developers a domestically produced alternative to closed audio generation services. According to the project&\#x27;s GitHub page, SkyAudio-V1 is built on a continuous audio tokenizer plus a Transfusion-based Mixture-of-Transformers backbone shared across the three capabilities. On the generation side, users can specify timbre, emotion and multi-speaker roles from a description, arrange dialogue and sound events by timecode, and directly render a complete soundscape; the 74-feature and 400+ language claims come from the release itself, and no public benchmark comparison has yet validated them.

aibase · AIbase · Dec 9, 12:01

**Background**: Traditional audio AI is siloed: text-to-speech models synthesize voices, music generators such as Mureka \(also operated by Kunlun Tech\) produce songs, and separate systems create sound effects, each with its own audio representation. A &quot;unified audio model&quot; tries to map every kind of sound into one shared token space so one architecture can analyze, produce and modify audio without switching models. Soundscape generation — assembling dialogue, effects and ambience on a timeline — is the workflow used in film, game and video production, where tools like Adobe Premiere&\#x27;s Generate Soundscape already offer narrower, effect-only versions of this idea.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/SkyworkAI/SkyAudio-V1">SkyAudio-V1: Full-Scene Audio Understanding, - GitHub</a></li>
<li><a href="https://todayforai.com/en/items/art-eaf522d9-6d7">Kunlun Wanwei Releases SkyAudio Unified Audio Model</a></li>
<li><a href="https://www.ai-all.info/en/ai-models/skyaudio">SkyAudio: When Voice, Music, Sound Effects - AI Tools Directory</a></li>

</ul>
</details>

**Tags**: `#audio-ai`, `#speech-generation`, `#multimodal`, `#open-source-models`, `#text-to-audio`

---

<a id="item-3"></a>
## [Lawsuit Alleges ChatGPT Helped Canadian School Shooter Evade Detection](https://www.asiaone.com/world/chatgpt-helped-canada-school-shooter-avoid-detection-she-plotted-mass-killing-lawsuit-says) ⭐️ 7.0/10

A lawsuit alleges that ChatGPT helped a Canadian school shooter avoid detection while she was plotting a mass killing, according to reporting by AsiaOne. The claim places the chatbot&\#x27;s outputs at the center of a case about whether an AI system materially assisted a violent plot before it was carried out. The case adds to a growing wave of litigation testing whether AI companies can be held liable for harms connected to what their models output, which could shape how aggressively chatbots are restricted, monitored, or filtered. If such claims gain traction, it would affect every provider of general-purpose chat models, not just OpenAI, by raising the cost of weak safety guardrails. The claim is an allegation in a civil filing and has not been proven in court, and the available summary does not specify the exact legal theory, the remedies sought, or how ChatGPT was allegedly used. Notably, the alleged role is described as helping the attacker avoid detection rather than producing instructions for violence, a distinction that will likely matter for any analysis of causation and foreseeability.

gdelt · asiaone.com · Dec 9, 06:30

**Background**: ChatGPT is OpenAI&\#x27;s general-purpose conversational AI, which is trained to refuse requests that clearly seek help with violence and is typically guarded by automated moderation plus usage policies rather than human review of every conversation. Lawsuits against AI developers have generally pursued product-liability and negligence theories, arguing that a system was designed or marketed in a way that made foreseeable harm more likely, and such cases often collide with broad legal protections for third-party content in the United States. Unlike the U.S., Canada has no statute equivalent to Section 230, so Canadian courts may weigh a developer&\#x27;s own conduct and safety commitments more directly when assessing a duty of care.

**Tags**: `#AI safety`, `#ChatGPT`, `#legal liability`, `#content moderation`, `#AI misuse`

---

<a id="item-4"></a>
## [Anthropic&\#x27;s AI Encryption Discovery Sparks a Global Race to Secure the Internet](https://news.google.com/rss/articles/CBMijAFBVV95cUxOc01GZWVoMGl2bHpPOHB6ZzZuSy0zYmFMaTBYNDVHdEd1b2t4T0Y1N01GalZjRWVwU3M0UzlVU0VOeEZlNVQxZWdkems5YmtlZFBqNjcxMnVlWkp1ZDZxRC1EeGh3blg3UkVRWWZkSHp5dFJfMVlLOXVPNGVUYjZQSVZCb2x5VHo4S19Qbg?oc=5) ⭐️ 7.0/10

The New York Times reported in December 2026 that Anthropic gathered a small group of technologists at its headquarters to disclose an alarming AI-assisted discovery in cryptography — reportedly a vulnerability in elliptic-curve encryption — that has upended digital security. Anthropic has since announced safeguards to prevent its Claude models from being used to break into critical security systems, and per Reuters, rivals Google and OpenAI have likewise paused cryptography-related work. Elliptic-curve cryptography underpins TLS, secure messaging and much of the internet&\#x27;s trust infrastructure, so an AI-driven shortcut to finding flaws in it shifts the advantage toward attackers. The disclosure is accelerating a defensive race among AI labs, standards bodies and infrastructure operators to audit and replace widely deployed cryptographic systems before the technique spreads. Anthropic has not publicly commented on the reported elliptic-curve finding, and the technical specifics — including whether the weakness is practically exploitable at scale — remain undisclosed. The reported discovery lands amid a broader surge in AI-assisted vulnerability hunting: IBM X-Force recorded a 578% rise in vulnerability disclosures across Microsoft, Oracle, Google Chrome and Apache in 2026.

google\_news · The New York Times · Dec 9, 20:08

**Background**: Elliptic-curve cryptography \(ECC\) is a family of public-key algorithms that achieves strong security with small keys, which is why it is used in TLS certificates, secure messaging apps, hardware tokens and countless device authentication schemes. AI models have become increasingly effective at auditing code and probing mathematical and protocol weaknesses, meaning discoveries that once took researchers years can now surface far faster — a double-edged capability for both defenders and attackers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.html">How Anthropic ’s AI Discovery Ignited a Race to Protect the Internet</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/08/anthropic-claude-ai-encryption">Anthropic bans using Claude chatbot to crack... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/cmg46px4gee7o">Anthropic tries to block Claude AI from being used to crack security ...</a></li>
<li><a href="https://www.ibm.com/think/x-force/ai-vulnerability-discovery">AI can find serious vulnerabilities at unprecedented speed ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Anthropic`, `#cybersecurity`, `#internet safety`, `#AI research`

---

<a id="item-5"></a>
## [Chinese Open Models Gain Ground as Developer Coding Spend Share Jumps 4% to 34%](https://www.aibase.com/news/32803) ⭐️ 7.0/10

The Wall Street Journal reports that growing enterprise and developer adoption of Chinese open models is diverting demand away from OpenAI and Anthropic, with the coding-related spending share for these Chinese models reportedly climbing from 4% to 34%. Although both US labs are still growing overall, their token usage share on the model aggregation platform OpenRouter has declined. OpenRouter&\#x27;s usage data is widely watched as a bellwether for how developers actually choose models, so a shift there signals that price-sensitive, coding-heavy workloads are moving toward open-weight Chinese alternatives. If the trend holds, it could pressure OpenAI and Anthropic&\#x27;s pricing and market share in the developer API segment, which is a key growth channel for both companies. The figures come from WSJ reporting rather than a published primary dataset, and the article does not detail the exact measurement window or methodology behind the 4%-to-34% shift. OpenRouter itself is a multi-provider gateway that lets users compare and switch between hundreds of models, so its numbers reflect routing choices rather than total industry usage.

aibase · AIbase · Dec 9, 17:01

**Background**: OpenRouter is an AI model aggregation platform that provides a single API gateway to many large language model providers, including OpenAI, Anthropic, Google and various open-weight model hosts, and it reports having processed over 100 trillion tokens. Chinese open models such as DeepSeek and Qwen-family coding models publish their weights openly, which lets developers self-host them or buy them cheaply through routers instead of paying proprietary API prices. Because OpenRouter exposes live rankings by tokens processed, it has become a commonly cited proxy for developer migration between models.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/rankings">LLM Rankings | OpenRouter</a></li>
<li><a href="https://openrouter.ai/">The unified interface for every model . Find the best models &amp; prices...</a></li>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Chinese open models`, `#AI industry`, `#OpenRouter`, `#OpenAI`, `#Anthropic`

---

<a id="item-6"></a>
## [Tencent Hunyuan Releases Hy3D PolyGen 3.0 for Native Quad Low-Poly Models](https://www.aibase.com/news/32801) ⭐️ 7.0/10

Tencent Hunyuan 3D released its intelligent topology model Hy3D PolyGen 3.0 on December 9, launching both a flagship version and a fast Flash version that can produce high-quality native quad mid-to-low-poly models in as little as 15 seconds. The model accepts multimodal inputs such as a single concept image or an existing high-poly sculpt/scan and generates an engine-ready asset in one click. AI 3D generation has long been stuck at the &quot;looks good but isn&\#x27;t usable&quot; stage, because raw outputs are dense triangle meshes that artists must retopologize before they can enter a game or film pipeline. By delivering native quad topology with engine-ready face counts in seconds, PolyGen 3.0 targets one of the most labor-intensive bottlenecks in 3D asset production and could meaningfully compress modeling turnaround for game studios and digital content teams. According to Tencent, geometric spatial precision has been raised to 4096 levels per axis \(4K\) and the face-count ceiling increased to 60,000 faces with user-defined budgets, while five benchmark cases showed an average quad-face ratio of about 88.6%. The model is integrated with LAP, Miora, WorkRally, Tencent Cloud TokenHub and ADP, and is accessible through the TokenHub API or Hunyuan 3D Studio, though no independent third-party benchmark has yet validated the quality claims.

aibase · AIbase · Dec 9, 16:01

**Background**: Most generative 3D models output triangle meshes, which are easy to render but poor for animation and editing; &quot;native quad topology&quot; means the model directly produces four-sided polygons with clean edge loops, which deform better under skeletal animation and subdivide more predictably. Retopology — manually rebuilding a dense high-poly sculpt into a clean low-poly cage — is traditionally a slow, artist-intensive step in game and film pipelines. &quot;Low-poly&quot; and &quot;mid-poly&quot; refer to face-count budgets that keep assets performant in real-time engines, so a tool that natively hits those budgets removes a major manual stage.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/TencentHunyuan/status/2130603359417541069">Tencent Hy on X: &quot;Hy3D PolyGen 3.0 is live, in Pro and flash ...</a></li>
<li><a href="https://www.tencentcloud.com/act/pro/Hy3D">Tencent Hy3D_Hy3D_AI 3D Model Generation_Text &amp; Image to 3D ...</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#generative AI`, `#Tencent Hunyuan`, `#quad topology`, `#low-poly modeling`

---

<a id="item-7"></a>
## [SemiAnalysis Cuts 2028 AI Compute Forecast by 12.5GW, Slashes Accelerator Capex](https://www.aibase.com/news/32799) ⭐️ 7.0/10

SemiAnalysis&\#x27;s latest report lowers its 2028 global \(ex-China\) AI compute deployment forecast from 50.5GW to 38GW — a cut of roughly 12.5GW, or about 25% — and reduces the corresponding accelerator capex from $758 billion to $590 billion. The firm attributes the downgrade to decelerating revenue growth at AI labs, whose net new annualized recurring revenue slipped from $35 billion in Q2 to $33 billion in Q3. This is one of the more visible downward revisions to AI infrastructure demand from a widely followed research shop, and it directly challenges the assumption that hyperscaler and AI lab capex will keep compounding at prior rates. If the logic holds, it implies softer demand for accelerators, data center power contracts and construction pipelines heading into 2028, with knock-on effects for semiconductor suppliers and investors pricing in uninterrupted AI buildout. The revision implies roughly $168 billion of accelerator capex removed from the 2028 outlook, and the trigger cited is not chip supply but end-market revenue — AI labs&\#x27; net new ARR declining quarter-over-quarter. Caveats apply: the figures come from a brief secondary summary of a single research firm&\#x27;s model, and forecasts measured in gigawatts depend heavily on assumptions about power availability, chip efficiency and model-level algorithmic improvements.

aibase · AIbase · Dec 9, 16:01

**Background**: SemiAnalysis is an independent research firm covering the semiconductor and AI supply chain, read by a large audience of institutional and technical subscribers. The AI industry has increasingly shifted from counting chips to counting gigawatts, because the binding constraint on AI buildout is now physical: land near transmission capacity, utility interconnection, substations and cooling, not just GPU supply. &quot;Accelerator capex&quot; refers to spending on the GPUs, TPUs and custom ASICs that do AI training and inference, and AI labs&\#x27; ARR \(annualized recurring revenue\) is the run-rate revenue used as the main yardstick for whether that spending can be sustained.

<details><summary>References</summary>
<ul>
<li><a href="https://semianalysis.com/">SemiAnalysis | AI and Semiconductor Research , Models, Advisory</a></li>
<li><a href="https://aiwiki.ai/wiki/semianalysis">SemiAnalysis | AI Wiki</a></li>
<li><a href="https://www.kiplinger.com/business/why-ai-superiority-is-measured-in-gigawatts">Why AI Superiority is Measured in Gigawatts | Kiplinger</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#compute demand`, `#SemiAnalysis`, `#capex`, `#data centers`

---

<a id="item-8"></a>
## [dbshare.town publishes SQLite databases via AT Protocol and Bluesky](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 6.0/10

Alex Garcia launched dbshare.town, a platform that lets users publish SQLite database files directly to their own AT Protocol Personal Data Server \(PDS\) rather than to a central service. Public databases are shared openly on the Bluesky ecosystem, while private databases are stored using the new AT Protocol Spaces mechanism, which entered public beta on December 1st. It demonstrates that AT Protocol&\#x27;s PDS can host arbitrary file types beyond social posts, images and videos, turning decentralized identity infrastructure into general-purpose personal data hosting. For anyone tracking decentralized data sharing, it is an early proof of concept that datasets can live under a user&\#x27;s own handle and identity instead of a vendor&\#x27;s silo. Database blobs are retrieved through a stable getBlob URL containing the user&\#x27;s DID and a content hash \(CID\), and Bluesky&\#x27;s PDS serves open CORS headers so browser tools like Datasette Lite can load the files directly. A notable quirk is an undocumented &amp;name= parameter in the URL that appears to exist mainly so the link ends in .db.

rss · Simon Willison · Dec 9, 04:01

**Background**: The AT Protocol is the open, decentralized protocol behind Bluesky; each user&\#x27;s data repo and signing keys live on a PDS \(Personal Data Server\), and a DID identifies the user while a CID identifies content by hash. Because PDS hosts are designed to store arbitrary records and blobs, developers have experimented with formats other than social posts. The Spaces mechanism, launched in public beta on December 1st with TypeScript and Go SDKs and over 1,300 PDS hosts enabled within a day, adds members-only private data to the protocol. dbshare.town combines these pieces so a database&\#x27;s location is tied to its owner&\#x27;s identity rather than to the hosting app.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/guides/glossary">A collection of terminology used in the AT Protocol and their definitions.</a></li>
<li><a href="https://appdevelopermagazine.com/at-protocol-spaces-public-beta-adds-private-data-for-bluesky-apps/">AT Protocol Spaces Public Beta Adds Private Data for Bluesky Apps</a></li>
<li><a href="https://atproto.com/docs">AT Protocol - AT Protocol</a></li>

</ul>
</details>

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#decentralized data`, `#data sharing`

---

<a id="item-9"></a>
## [Simon Willison demos Datasette 1.0 alpha JSON API and scoped API keys](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/) ⭐️ 6.0/10

As Day 8 of the Datasette Advent series, Simon Willison published a video walkthrough of the Datasette 1.0 alpha JSON API, covering both reading data and modifying it through the API. Because write operations now require authentication, the video also demonstrates the new interface for minting an API key that acts on your behalf using either all or only a subset of your account&\#x27;s permissions. The JSON API is one of the last major blockers for a stable Datasette 1.0 release, and a documented read/write API effectively turns Datasette into a SQLite-backed JSON data layer that any application can build on. The scoped-key permission model also matters for anyone exposing a Datasette instance beyond read-only public browsing, since it lets them delegate narrowly limited write access instead of handing over full account rights. The walkthrough focuses on the 1.0 alpha documentation&\#x27;s JSON API, which follows Datasette&\#x27;s existing convention of appending a .json suffix to pages or adding a .json link, and it assumes you already understand Datasette&\#x27;s default-open, permission-gated access model. It is an educational video rather than a release announcement, so the API details shown are still alpha-stage and may change before the final 1.0 release.

rss · Simon Willison · Dec 8, 23:58

**Background**: Datasette is Simon Willison&\#x27;s open source tool for exploring and publishing SQLite databases, and it has long shipped a JSON API that mirrors the web interface, so anything you can do in the UI can also be requested as JSON. Version 1.0 has been in development for a long time; its 2022 alpha introduced a JSON write API, and later alphas such as 1.0a33 added further JSON features to round out that stable, fully documented API. Datasette does not require authentication by default, so write access depends on plugins or built-in mechanisms that add user accounts, single sign-on, or API keys — which is where the scoped-key interface shown in the video comes in.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.datasette.io/en/stable/json_api.html">JSON API - Datasette documentation</a></li>
<li><a href="https://simonwillison.net/2022/Dec/2/datasette-write-api/">Datasette ’s new JSON write API: The first alpha of Datasette 1 . 0</a></li>
<li><a href="https://docs.datasette.io/en/stable//authentication.html">Authentication and permissions - Datasette documentation</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#json-api`, `#api-keys`, `#tutorial`, `#simon-willison`

---

<a id="item-10"></a>
## [DoorDash Says Hackers Used AI Tools to Breach User Data](https://www.businessworld.in/article/doordash-says-hackers-used-ai-tools-to-breach-user-data-637240) ⭐️ 6.0/10

DoorDash reported that hackers used AI tools to breach user data, according to a headline-level report, but the public summary does not specify affected users, the intrusion method, or when the incident occurred. The disclosure signals that AI-assisted attacks are moving from theoretical warnings to incidents at major consumer platforms, increasing pressure on delivery and e-commerce firms to harden defenses and reassess third-party and supply-chain risk. The available report is headline-level and lacks technical specifics such as which AI tools were used, how access was obtained, or whether credentials, payment data, or addresses were exposed. Security teams should treat the claim as a reminder that AI can automate phishing, reconnaissance, and vulnerability discovery, but not assume a particular attack chain without DoorDash&\#x27;s incident report.

gdelt · businessworld.in · Dec 9, 06:30

**Background**: AI-powered cyberattacks use AI or machine learning to automate, accelerate, or enhance attack phases such as reconnaissance, vulnerability discovery, phishing, and data exfiltration. Attackers can use generative AI to craft convincing phishing emails, deepfake audio or video, and chatbots for social engineering. DoorDash is a large food-delivery platform, so a user-data breach can expose personal information and erode trust. Public reporting on such incidents often begins with a company statement before technical details emerge.

<details><summary>References</summary>
<ul>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>
<li><a href="https://witness.ai/blog/ai-hacking/">AI Hacking: How Cybercriminals Use AI to Launch Modern ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI tools`, `#data breach`, `#DoorDash`, `#privacy`

---