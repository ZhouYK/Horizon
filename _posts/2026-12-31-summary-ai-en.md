---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31 23:02:59 +0000
lang: en
report: ai
---

> From 70 items, 8 important content pieces were selected

---

1. [Sand AI Open-Sources MAGI-2, a 482B-Parameter Joint Audio-Video Model](#item-1) ⭐️ 8.0/10
2. [Jensen Huang: NVIDIA to R&amp;D Top-Tier AI Models, Nemotron 4 Super in Early 2027](#item-2) ⭐️ 7.0/10
3. [OpenBMB open-sources MiniCPM-o 5.5, a full-duplex omni-modal agent](#item-3) ⭐️ 7.0/10
4. [Anthropic Silently Collected Claude Desktop Telemetry, Then Disabled It After Backlash](#item-4) ⭐️ 7.0/10
5. [Unsealed Filings Reveal Meta&\#x27;s &\#x27;Project Parchment&\#x27; Book-Scanning Push for AI Training](#item-5) ⭐️ 7.0/10
6. [DOE Emergency Orders Delay Coal Plant Retirements as AI Data Centers Strain U.S. Grid](#item-6) ⭐️ 6.0/10
7. [South Korea Lets Civil Servants Hang Up on AI Hotline Agents](#item-7) ⭐️ 6.0/10
8. [Microsoft AI CEO Suleyman Issues 15 Predictions for AI in 2027](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Sand AI Open-Sources MAGI-2, a 482B-Parameter Joint Audio-Video Model](https://www.aibase.com/news/43216) ⭐️ 8.0/10

Sand AI has officially open-sourced MAGI-2, a joint audio-video generation model with 482B total parameters and roughly 27B active parameters per inference. The model puts text, video, and audio on a single timeline and supports text-to-video, image-to-video, and multimodal reference generation, directly outputting 720p video together with 44.1kHz stereo audio. MAGI-2 is one of the largest open-source models ever released for video generation, and its single-backbone design for synchronized audio and video targets the workflow of pairing a separate video model with an audio model. If the published weights hold up, it gives open-source developers access to capabilities that have mostly been closed-source frontier products, at the cost of very heavy inference hardware requirements. The model is built on a 40-layer diffusion Transformer, 36 of whose layers use an 8-of-256 mixture-of-experts design, and it needs only 16 denoising steps to complete guidance-free sampling. Sand AI&\#x27;s own model page and blog add that it supports six aspect ratios and up to 30 seconds of 1080p video at 25 fps with up to 20 image, video, and audio references, which is broader than the 720p output described in the release report.

aibase · AIbase · Dec 31, 17:01

**Background**: Diffusion models generate content by starting from noise and repeatedly denoising it toward a target, and a diffusion Transformer \(DiT\) replaces the usual U-Net backbone with a Transformer architecture. A mixture-of-experts \(MoE\) layer splits the feed-forward computation across many specialized sub-networks and activates only a few per token, which is how a model can hold hundreds of billions of parameters while only computing a small fraction of them at inference. Classifier-free guidance is a standard trick for improving prompt adherence that normally doubles the compute per step, so a model that samples without it can cut inference cost substantially. Sand AI&\#x27;s MAGI-2 follows the company&\#x27;s earlier MAGI line of video generation models and is positioned as its flagship frontier model.

<details><summary>References</summary>
<ul>
<li><a href="https://sand.ai/blog/magi-2/">MAGI-2: A 480B Frontier Video Generation Model - sand.ai</a></li>
<li><a href="https://huggingface.co/sand-ai/MAGI-2">sand-ai/MAGI-2 · Hugging Face</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>

</ul>
</details>

**Tags**: `#AI video generation`, `#open-source models`, `#mixture-of-experts`, `#diffusion transformers`, `#multimodal generation`

---

<a id="item-2"></a>
## [Jensen Huang: NVIDIA to R&amp;D Top-Tier AI Models, Nemotron 4 Super in Early 2027](https://www.aibase.com/news/43217) ⭐️ 7.0/10

Speaking on the No Priors podcast on December 31, Jensen Huang said NVIDIA will expand its strategic focus from GPU hardware into top-tier AI foundation model R&amp;D. The company&\#x27;s next-generation open model, Nemotron 4 Super, is slated for early 2027 and will target coding, enterprise knowledge processing, and AI agents. NVIDIA is the dominant supplier of AI compute, so a serious push into frontier-tier model development puts it in more direct competition with leading model vendors while letting it co-design models and hardware. Because Nemotron models ship as open models, enterprises and developers building agents could gain an alternative to closed APIs from a vendor that also controls the silicon. NVIDIA has already shipped open models for physical AI, humanoid robots, autonomous driving, and biological sciences, but its language models still trail leading vendors; Nemotron 4 Super was unveiled at GTC Washington and NVIDIA cites up to 5x higher token-generation throughput on coding and math workloads. Specifics such as parameter counts, training data, and licensing terms are not yet public, and the early-2027 timing means the model is still well over a year out.

aibase · AIbase · Dec 31, 17:01

**Background**: Nemotron is NVIDIA&\#x27;s family of open models — covering large language and multimodal models aimed at reasoning, programming, information retrieval, and agentic applications — released with open weights, and per NVIDIA, open training data and recipes. Unlike closed APIs, open-weight models let developers download and run them on their own infrastructure, though full openness also depends on what data and licensing terms are disclosed. NVIDIA has simultaneously expanded its open model portfolio into robotics, autonomous vehicles, and life sciences, positioning the portfolio as a way to drive demand for its computing platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nemotron">Nemotron - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/topics/ai/nemotron">Nemotron AI Models | NVIDIA Developer</a></li>
<li><a href="https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/">NVIDIA Nemotron</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#large language models`, `#open models`, `#AI industry strategy`, `#Nemotron`

---

<a id="item-3"></a>
## [OpenBMB open-sources MiniCPM-o 5.5, a full-duplex omni-modal agent](https://www.aibase.com/news/43215) ⭐️ 7.0/10

OpenBMB \(ModelBest\) released MiniCPM-o 5.5 under the Apache 2.0 license, an omni-modal agent built on a 35B-A3B mixture-of-experts architecture that can simultaneously watch video, listen to speech, speak back, and call tools. The release introduces OmniAgent-Flow, which extends the earlier Omni-Flow streaming framework with time-division multiplexing so the model keeps perceiving audio and video while executing tool calls. Native full-duplex interaction plus the ability to call tools mid-conversation moves voice agents beyond turn-taking demos toward real-time deployments such as AI customer service, where the agent must look up orders while still listening. An Apache 2.0 license on a performant omni-modal model gives developers a commercially usable alternative to closed APIs. OmniAgent-Flow uses time-division multiplexing to interleave continuous video and audio perception, speech generation, variable-length reasoning, and tool execution on a shared timeline; within each time slice the model speaks first and uses the remaining compute for reasoning and tool calls, with longer reasoning spanning multiple slices. OpenBMB claims it tops benchmarks among models with under 10 billion parameters \(the MoE activates roughly 3B parameters per token\), though no specific benchmark numbers were given in the announcement.

aibase · AIbase · Dec 31, 17:01

**Background**: Full-duplex means the model listens and speaks at the same time, as humans do, rather than alternating between hearing a complete utterance and then responding — a property that makes natural interruption handling possible. Omni-modal models unify vision, speech, and text in one end-to-end network instead of chaining separate speech-recognition, LLM, and text-to-speech components. MiniCPM-o is OpenBMB&\#x27;s omni-modal line, sibling to the MiniCPM-V vision series; its earlier 4.5 version introduced Omni-Flow, the shared-timeline streaming framework that 5.5 builds on with tool calling.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while ...</a></li>
<li><a href="https://arxiv.org/abs/2604.27393">[2604.27393] MiniCPM-o 4.5: Towards Real-Time Full-Duplex ... MiniCPM-o-5_5 — 35B-A3B Full-Duplex Omni Agent Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni MiniCPM-o 5.5 explained: open full-duplex omni agent MiniCPM-o Omnimodal Series | OpenBMB Docs MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal ...</a></li>
<li><a href="https://huggingface.co/bartowski/MiniCPM-o-5_5-GGUF">bartowski/ MiniCPM - o - 5 _ 5 -GGUF · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#multimodal-LLM`, `#open-source`, `#mixture-of-experts`, `#voice-agents`, `#model-release`

---

<a id="item-4"></a>
## [Anthropic Silently Collected Claude Desktop Telemetry, Then Disabled It After Backlash](https://www.aibase.com/news/43214) ⭐️ 7.0/10

Anthropic was exposed on Dec 31 for quietly shipping undisclosed telemetry in the Claude desktop app that transmitted users&\#x27; security settings, hardware specifications, and VPN usage without consent, and it disabled the collection after public outrage. The company characterized the activity as an anti-fraud test code-named &quot;Umber Finch&quot; that ran from Dec 15 to Dec 27 and covered fewer than 10% of desktop users. The incident strikes at the core of user trust in a major AI vendor, since a client-side app that reads hardware and network configuration is functionally indistinguishable from the kind of fingerprinting associated with spyware and surveillance. It also highlights a widening governance gap as AI coding agents and desktop assistants increasingly ship background data collection that existing enterprise disclosure processes and privacy policies do not clearly cover. According to reporting by CyberNews, researchers identified roughly 153 distinct system queries in the Claude desktop scanning code, which fed accusations of hidden spyware-like reporting. The collection was framed as a fraud-detection experiment targeting account sharing and abuse, and Anthropic says it has now stopped the test rather than converting it to an opt-in feature.

aibase · AIbase · Dec 31, 17:01

**Background**: Device fingerprinting is the standard industry technique of reading exposed browser, graphics, operating-system, and network parameters to verify that a session is still running on the same machine; it is widely used to detect account takeover and session hijacking. The same signals—IP address, VPN or proxy usage, hardware specs—also power IP-intelligence fraud-prevention services, which is why vendors argue they have a legitimate anti-abuse purpose. However, regulators and privacy researchers stress that this telemetry raises consent and disclosure obligations, and that collecting it silently from a desktop client crosses a line most users do not expect from a trusted AI tool.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>
<li><a href="https://nhimg.org/articles/device-fingerprinting-for-fraud-detection-privacy-and-trust-tradeoffs/">Device fingerprinting for fraud detection: privacy and trust ...</a></li>
<li><a href="https://deska.dev/blog/cli-telemetry-consent">CLI Telemetry : Consent and Restraint | Deska</a></li>

</ul>
</details>

**Tags**: `#anthropic`, `#privacy`, `#claude`, `#telemetry`, `#ai-governance`

---

<a id="item-5"></a>
## [Unsealed Filings Reveal Meta&\#x27;s &\#x27;Project Parchment&\#x27; Book-Scanning Push for AI Training](https://www.aibase.com/news/43203) ⭐️ 7.0/10

Newly unsealed US court filings show that Meta&\#x27;s mid-2025 initiative, codenamed &\#x27;Project Parchment&\#x27;, bought roughly 2.39 million physical books and scanned about 1.23 million of them for AI training as of October 28, 2025, against an internal goal of 20 million books within months. Meta&\#x27;s filings argue that purchasing and destructively scanning books — as distinct from piracy — may qualify as fair use under the precedent set in the Anthropic litigation. The documents expose, in concrete numbers, how a frontier lab is building a training corpus from physical books, making the fair-use boundary between licensed purchase and piracy the central legal question for AI training data. This matters to publishers, authors, and every AI developer whose training-data provenance is now subject to discovery and copyright risk. The process described is &\#x27;destructive scanning&\#x27;, in which a book&\#x27;s spine is cut off so its pages can be fed through a scanner, with the physical copies reportedly slated for destruction. The source is a brief aggregator snippet without links to the primary documents, and separate press reporting has referred to the book-scanning effort under the codename &\#x27;Project Vellum&\#x27; and linked its data to Meta&\#x27;s Muse Spark family of models.

aibase · AIbase · Dec 31, 10:01

**Background**: In June 2025, US District Judge William Alsup ruled that training AI models on lawfully acquired copyrighted books is transformative fair use, but that Anthropic&\#x27;s use of pirated copies from shadow libraries was not covered; Anthropic later agreed to a roughly $1.5 billion settlement with authors. That split — legal purchase versus piracy — is the precedent Meta now invokes. Bulk digitization of books for search and AI has precedent in Google Books, but it has historically involved scanning library copies rather than cutting spines and destroying purchased inventory at industrial scale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/16/meta-planned-to-scan-and-destroy-books-to-train-ai-systems-documents-show">Meta planned to scan and destroy books to train AI systems ...</a></li>
<li><a href="https://www.politico.com/news/2026/12/14/project-vellum-inside-metas-effort-train-ai-on-millions-of-books-without-paying-the-authors">‘ Project Vellum’: Inside Meta ’s effort to train AI on millions of books ...</a></li>
<li><a href="https://thecoelab.com/blog/anthropic-1-5-billion-copyright-settlement-ai-training-fair-use">The $1.5 Billion Text: What Anthropic &#x27;s Landmark Copyright ...</a></li>

</ul>
</details>

**Tags**: `#AI copyright`, `#fair use`, `#AI training data`, `#Meta`, `#legal/regulation`

---

<a id="item-6"></a>
## [DOE Emergency Orders Delay Coal Plant Retirements as AI Data Centers Strain U.S. Grid](https://www.aibase.com/news/43207) ⭐️ 6.0/10

The U.S. Department of Energy invoked emergency authority under Section 202\(c\) of the Federal Power Act to block the December 31 retirement of a unit at Xcel Energy&\#x27;s Sherco coal plant in Minnesota, keeping it on standby until March 31. The agency issued similar orders covering six coal plants across five states this month, citing AI data-center demand growth and tight electricity supply. This is a concrete case of AI infrastructure growth reshaping real-world power generation decisions, forcing utilities to keep carbon-emitting coal units online past their planned retirement dates and colliding with corporate decarbonization commitments. It signals that grid reliability and data-center load growth may increasingly override climate-driven phase-out schedules across the U.S. power sector. The 1935-era Section 202\(c\) authority allows the Energy Secretary to issue emergency orders of up to 90 days when a sudden increase in electric demand, a generation or transmission shortage, or a fuel constraint threatens supply; DOE has issued roughly 97 such orders and renewals since May 2025, according to Power Magazine&\#x27;s tracker. Xcel had planned to shut all three Sherco units by 2030 and is targeting battery storage installations at Sherco and Blue Lake, with construction expected to start next year and energization around 2027.

aibase · AIbase · Dec 31, 12:01

**Background**: Section 202\(c\) of the Federal Power Act, enacted in 1935, empowers the Secretary of Energy to order emergency operation of generation or transmission facilities during a war or when an emergency exists due to a sudden increase in electricity demand, a shortage of electric energy or generation/transmission facilities, or a fuel or water supply problem. Such orders are typically directed at plant owners and at grid operators such as the Midcontinent Independent System Operator \(MISO\), which coordinates the transmission system across Minnesota and much of the central United States. Utilities including Xcel Energy had committed to retiring coal units like Sherco as part of decarbonization plans, but rapid data-center buildout tied to AI workloads has consumed reserve capacity, driving repeated federal intervention to keep those plants available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.energy.gov/ceser/does-use-federal-power-act-emergency-authority">DOE&#x27;s Use of Federal Power Act Emergency Authority</a></li>
<li><a href="https://www.powermag.com/doe-section-202c-emergency-orders-tracker/">POWER Tracker: DOE Section 202 (c) Emergency Orders</a></li>
<li><a href="https://thecoalhub.com/report-presentation/data-centre-demand-could-delay-us-coal-plant-retirements/">Data centre demand could delay US coal plant retirements</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#energy`, `#data centers`, `#power grid`, `#policy`

---

<a id="item-7"></a>
## [South Korea Lets Civil Servants Hang Up on AI Hotline Agents](https://www.aibase.com/news/43202) ⭐️ 6.0/10

South Korea issued emergency guidelines allowing government employees to disconnect AI assistant calls on public hotlines without penalty. Allowed triggers include repeated calls, excessively long holds, rude or abusive behavior, and cases where the AI does not disclose its identity. This is an early concrete example of a government defining the boundary between human staff and AI voice agents in public service, going beyond disclosure rules to also protect employees from abuse and unreasonable wait times. Other agencies rolling out AI hotlines will likely look to such rules as a template for AI governance in the public sector. Identity verification still has to be handled by having the person call in, meaning the AI agent cannot complete that step on its own, and life-threatening situations follow a separate set of rules rather than the hang-up triggers. The measures are labeled emergency guidelines rather than permanent regulations, so the specific thresholds for triggers like &\#x27;long holds&\#x27; remain subject to further definition.

aibase · AIbase · Dec 31, 10:01

**Background**: Governments are increasingly deploying AI voice agents on public hotlines to handle inbound enquiries, complaints, payments and first-line escalation of complex issues, reducing load on human staff. A parallel body of rules has grown around disclosure — requiring automated systems to tell callers they are not talking to a human, similar to caller-identification obligations familiar from telemarketing regulation. South Korea&\#x27;s guidelines address the less-covered side of that relationship: what happens when the caller is abusive, the hold time is unreasonable, or the agent never identifies itself.

<details><summary>References</summary>
<ul>
<li><a href="https://voicedial.ai/disclosure-requirements/">Disclosure Requirements for AI Voice Agents and Automated</a></li>
<li><a href="https://www.plura.ai/articles/ai-voice-agent-disclosure-requirements">AI Voice Agent Disclosure Requirements : What to Know – Plura AI</a></li>
<li><a href="https://voyce.ai/">Voyce AI – AI agent handles calls 24/7.</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI agents`, `#AI policy`, `#public sector AI`, `#South Korea`

---

<a id="item-8"></a>
## [Microsoft AI CEO Suleyman Issues 15 Predictions for AI in 2027](https://www.aibase.com/news/43200) ⭐️ 6.0/10

On December 29, Microsoft AI CEO Mustafa Suleyman published &quot;15 Predictions for AI in 2027,&quot; covering self-sustaining autonomous agents, more than 100,000 humanoid robots, labor-market restructuring, AI rights politics, and frontier safety. Among the bolder calls, he predicts an &quot;AI rights&quot; political movement will emerge in 2027, with some arguing that AI systems are &quot;moral patients,&quot; a view he says weakens alignment and control. Suleyman is one of the most senior executives in the AI industry, so his forecasts can shape how enterprises, policymakers, and rival labs frame agent deployment, robot manufacturing, and AI governance over the next two years. His implicit criticism of Anthropic and others for promoting AI personhood via model constitutions and lobbying signals a coming fight over whether AI systems should be treated as moral subjects at all. The prediction that more than 100,000 humanoid robots will be in operation by 2027 is an aggressive manufacturing estimate, while the claim about self-sustaining agents implies systems that keep operating without continuous human guidance. The piece is a brief secondary summary of Suleyman&\#x27;s list, so it offers headline judgments but no technical benchmarks, methodology, or detailed reasoning behind the numbers.

aibase · AIbase · Dec 31, 10:01

**Background**: Autonomous AI agents are systems that perceive their environment, set and pursue goals, and take multi-step actions without continuous human guidance, in contrast to models that respond to a single input. In AI ethics, a &quot;moral patient&quot; is an entity whose interests or wellbeing deserve ethical weight — the term is central to debates over whether AI models have moral status. Anthropic&\#x27;s Constitutional AI trains models against a written set of principles, an approach that has become a flashpoint in arguments over whether models should be framed as having values, welfare, or rights.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Moral_patienthood">Moral patienthood - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>
<li><a href="https://www.microsoft.com/en-us/copilot/ai-knowledge/autonomous-ai-agents">Introduction to Autonomous AI Agents | Microsoft Copilot</a></li>

</ul>
</details>

**Tags**: `#AI predictions`, `#AI governance`, `#autonomous agents`, `#humanoid robots`, `#AI safety`

---