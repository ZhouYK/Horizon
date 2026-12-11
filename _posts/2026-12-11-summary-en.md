---
layout: default
title: "Horizon Summary: 2026-12-11 (EN)"
date: 2026-12-11 23:03:12 +0000
lang: en
report: default
---

> From 193 items, 4 important content pieces were selected

---

1. [OpenAI Releases GPT-6.3 Astra With Native Audio/Video and Persistent Mode](#item-1) ⭐️ 9.0/10
2. [Nvidia to Retain Ownership of Some Overseas AI Chips to Curb Smuggling](#item-2) ⭐️ 7.0/10
3. [Home Assistant Ships Emergency 2026.12.2 Update, Cuts Cloud Access for Older Versions](#item-3) ⭐️ 6.0/10
4. [Xianyu Cracks Down on Overseas LLM Access, API Key and Token Resale](#item-4) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI Releases GPT-6.3 Astra With Native Audio/Video and Persistent Mode](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI released its new flagship model GPT-6.3 Astra, available immediately to ChatGPT and Codex users on Plus, Pro, Business, Edu and Enterprise plans as well as through the API, with pricing unchanged at $8 per million input tokens and $40 per million output tokens. The model adds native audio and video understanding for the first time, a &quot;Persistent mode&quot; that lets it work independently on a single request for hours or even more than a day, roughly 3x higher usage limits for Plus, Pro and Business tiers, and a 25% faster API. Native audio/video input and multi-hour autonomous execution push OpenAI&\#x27;s flagship from a chat model toward a long-running agent platform, and doing so at unchanged API prices raises pressure on rivals such as Google Gemini, which has so far been the frontier model with native video input. If confirmed, developers building agentic coding and research workflows would get substantially longer task horizons without higher token costs. Under a 24-hour time limit, Astra reportedly raised its score on a hard mathematics-research benchmark from 67.3% to 78.5% and on KernelGen, which measures writing high-performance AI hardware kernels, from 60.8% to 76.5%. The report originates from a brief Telegram channel post and has not been independently verified, so benchmark methodology and the exact capabilities of Persistent mode remain unclear.

telegram · zaihuapd · Dec 11, 19:04

**Background**: Multimodal models process several data types in one set of weights; many current systems handle images well but still treat video as sampled frames plus a speech transcript, so jointly reasoning over scenes, dialogue and ambient sound is a meaningful step. KernelGen-style benchmarks test whether a model can write low-level GPU kernels that are not only correct but fast, a task where hardware-specific tuning has traditionally required expert engineers. Persistent mode fits a wider industry push toward long-horizon agents that keep working on multi-step tasks until a job is done, rather than answering one prompt at a time.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/gpt-6-3-astra-is-tipped-to-land-today-with-a-new-persistent-mode-that-keeps-codex-agents-working-until-the-job-is-done-as-openai-turns-to-china-for-its-consumer-device/">GPT-6.3 Astra Is Tipped To Land Today With A New &#x27; Persistent &#x27; Mode ...</a></li>
<li><a href="https://llm-stats.com/benchmarks/kernelgen-1p">KernelGen 1P Leaderboard | LLM Stats</a></li>
<li><a href="https://modelanalysis.si/best-multimodal-models/">Best Multimodal AI Models : Vision, Audio , Video ... | ModelAnalysis.si</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#persistent agents`, `#API pricing`

---

<a id="item-2"></a>
## [Nvidia to Retain Ownership of Some Overseas AI Chips to Curb Smuggling](https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/) ⭐️ 7.0/10

On December 10, Nvidia CEO Jensen Huang told a closed-door U.S. House hearing that the company plans to retain ownership of AI chips delivered to some overseas cloud providers and to inspect them regularly to prevent diversion to China. Under the proposed model, certain regional cloud service providers would shift from outright purchases to equipment leasing, with resale restricted without Nvidia&\#x27;s permission. The proposal signals that export-control compliance is starting to reshape how AI hardware is sold globally, turning ownership and physical auditing into tools for preventing chip smuggling. It could affect overseas cloud providers that rent Nvidia GPUs, while U.S. tech giants buying directly are reportedly unaffected for now. Nvidia has not disclosed how many customers would fall under the leasing arrangement or what share of its overseas business it represents. The measure is also facing political pushback: Representative Jim Himes, the top Democrat on the House Intelligence Committee, called it too late and too weak, and U.S. and Singapore authorities are investigating whether former Nvidia customer Megaspeed diverted advanced chips to China.

telegram · zaihuapd · Dec 11, 01:56

**Background**: The United States restricts exports of advanced AI accelerators such as Nvidia&\#x27;s data-center GPUs to China, out of concern that they could support military and surveillance applications. Because chips can be resold or routed through third countries, enforcement relies on tracking where hardware physically ends up. Nvidia has repeatedly faced congressional scrutiny over whether its products reach restricted buyers, and Huang&\#x27;s appearance came alongside a classified intelligence briefing for lawmakers.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/nvidia-megaspeed-justice-department-chips-china-67fe564c3127ff479cc61f6b170ee8e5">US says a Chinese CEO working with Megaspeed diverted Nvidia ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in ...</a></li>
<li><a href="https://www.gate.com/news/detail/nvidia-shifts-to-lease-only-model-for-ai-chips-to-block-china-exports-26213633">NVIDIA Shifts to Lease-Only Model for AI Chips to Block China ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#semiconductors`, `#US-China tech`

---

<a id="item-3"></a>
## [Home Assistant Ships Emergency 2026.12.2 Update, Cuts Cloud Access for Older Versions](https://ourl.co/155675) ⭐️ 6.0/10

Home Assistant released an emergency security update, version 2026.12.2, that patches a vulnerability in the orjson dependency by swapping it for a temporary fork maintained by a security firm. Users must upgrade both Core and Supervisor to 2026.12.2, and anyone still on 2026.12.1 or earlier will have their Home Assistant Link cloud remote access forcibly disabled. Because the flaw lives in a third-party dependency rather than Home Assistant&\#x27;s own code, every installation pinned to the affected orjson version inherits the risk, making prompt upgrades critical for a platform that frequently exposes home networks to the internet. Tying continued cloud remote access to the patched release is a deliberate forcing function that pushes a large self-hosted user base to update quickly, even those who normally delay upgrades. The fix is a stopgap: the vulnerable library is replaced by a temporary fork rather than an upstream release, so users should expect to migrate back to the official orjson once a patched version lands. Affected users can temporarily re-enable remote access from their Nabu Casa account page, but the recommended path is to upgrade Core and Supervisor from the local network first and then turn remote access back on.

telegram · zaihuapd · Dec 11, 11:27

**Background**: Home Assistant is an open-source smart home platform that runs on hardware in the user&\#x27;s own home, with a Core application plus a Supervisor component that manages add-ons and updates. It relies on orjson, a fast third-party Python JSON library used for high-performance serialization, so a flaw in that library propagates into Home Assistant itself. Nabu Casa is the company behind Home Assistant and sells the cloud subscription now branded Home Assistant Link \(formerly Home Assistant Cloud\), which provides remote access without opening router ports or exposing the home network directly to the internet.

<details><summary>References</summary>
<ul>
<li><a href="https://pypi.org/project/orjson/">Fast, correct Python JSON library supporting dataclasses, datetimes...</a></li>
<li><a href="https://www.home-assistant.io/docs/configuration/remote/">Remote access to Home Assistant - Home Assistant</a></li>
<li><a href="https://www.nabucasa.com/">Nabu Casa | Official Home Assistant products</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security update`, `#smart home`, `#open source`, `#orjson`

---

<a id="item-4"></a>
## [Xianyu Cracks Down on Overseas LLM Access, API Key and Token Resale](https://www.jiemian.com/article/15439315.html) ⭐️ 6.0/10

On December 11, Xianyu \(Alibaba&\#x27;s second-hand marketplace\) published a governance notice defining the scope of AI-related goods and services it will target, including overseas large-model products and services, domestic and foreign LLM API keys and relay/proxy services, LLM token listings, model jailbreak or cracking tools, services that strip AI-generated-content labels, and AI deepfake or abuse tooling. Sellers are required to self-check and delete non-compliant listings immediately, and the platform says it will remove offending items and may restrict posting privileges or freeze accounts depending on severity. This shows China&\#x27;s AI content-labeling and cross-border model compliance rules now reaching C2C marketplaces, not just big cloud providers, which puts the gray market for cheap overseas API access and &quot;label-free&quot; AI content at real risk. Individual resellers, small developers who buy discounted keys or tokens on Xianyu, and sellers of jailbreak or deepfake tooling are the most directly affected. The notice explicitly names API relay/proxy services that bundle OpenAI, Anthropic or Google endpoints behind a unified interface, a business that has grown quickly because of pricing, rate-limit and access friction with official APIs. Penalties are tiered — listing removal first, then posting restrictions, then account freezing — but the announcement gives no grace period, appeals process or technical detection method.

telegram · zaihuapd · Dec 11, 13:48

**Background**: Xianyu is Alibaba&\#x27;s consumer-to-consumer marketplace, where users have long traded API keys, shared accounts and proxy access to foreign AI models that are not officially offered in mainland China. API relay stations act as middlemen that convert and forward requests to overseas providers, which raises legal questions about cross-border data flows and unlicensed AI services. This notice also lines up with China&\#x27;s AI-Generated Content Labeling Measures, issued by CAC and other regulators, which require both explicit and implicit labels on AI-generated text, images, audio and video — making services that remove such labels a compliance target.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7014286.htm">关于印发《人工智能生成合成内容标识办法》的通知_国务院部门文件_中...</a></li>
<li><a href="https://www.llinkslaw.com/Public/Uploads/uploadfile3/files/20260711c/63_1780040979.pdf">API 中转属于刑事犯罪? 境外AI还能用吗</a></li>
<li><a href="https://juejin.cn/post/7694909965792444431">大模型 API 中转站：原理、避坑与自建，一篇讲清官方 API 用不上、太...</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#platform policy`, `#China tech`, `#API resale`, `#deepfakes`

---