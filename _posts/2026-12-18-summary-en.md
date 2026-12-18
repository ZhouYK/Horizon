---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18 23:03:30 +0000
lang: en
report: default
---

> From 188 items, 10 important content pieces were selected

---

1. [Nvidia Proposes Retaining Ownership of Non-US Data Center Servers for Revenue Sharing](#item-1) ⭐️ 8.0/10
2. [Google Releases Gemini Helium for High-Throughput, Multi-Step Agent Workloads](#item-2) ⭐️ 8.0/10
3. [Anthropic open-sources Rattle, a Rust-style dependently typed language](#item-3) ⭐️ 8.0/10
4. [Nvidia Tells Cloud Providers to Vet Downstream Customers and Report Export-Control Violations](#item-4) ⭐️ 7.0/10
5. [Claude launches free system-wide AI dictation on Mac, plus live translation](#item-5) ⭐️ 6.0/10
6. [Huawei targets over 2 million AI chips in 2027 as HBM shortage looms](#item-6) ⭐️ 6.0/10
7. [Tsinghua postdoc publishes 37-page AI-generated preprint claiming classical elliptic-curve discrete log algorithm](#item-7) ⭐️ 6.0/10
8. [Leak: Moonshot AI&\#x27;s internal &\#x27;kimi-k3.2-flash&\#x27; model spotted in testing](#item-8) ⭐️ 6.0/10
9. [OpenAI Releases GPT-Live-1.2 With Full-Duplex Video in ChatGPT Voice](#item-9) ⭐️ 6.0/10
10. [DeepSeek Opens deepseek-flash-security API Access With 10M RMB Capital Requirement](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Nvidia Proposes Retaining Ownership of Non-US Data Center Servers for Revenue Sharing](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 8.0/10

Bloomberg reports that Nvidia has begun pitching cloud providers on a new business model in which Nvidia retains ownership of data center servers located outside the United States and shares in the revenue those providers earn, contingent on multi-year commitments to its newest Vera Rubin 200 chips. According to people familiar with the matter, the revenue split would depend on the price cloud providers charge their customers, typically calculated per GPU-hour of rental. This would be a structural shift in how AI compute capacity is financed and deployed: instead of selling hardware outright, Nvidia would keep the assets on its own balance sheet and take a recurring cut of cloud rental revenue, deepening its control over the AI cloud value chain. It also addresses US export-control and chip-smuggling concerns, since hardware owned by Nvidia and kept offshore is harder to divert, and it affects cloud providers&\#x27; capital spending and margins across the ecosystem. Per Tom&\#x27;s Hardware, the proposed terms reportedly center on roughly $5 per GPU-hour for renting AI servers instead of selling them, with cloud providers keeping about $3 per hour and sharing profit above an $8-per-hour threshold, while Nvidia retains hardware ownership. The arrangement is tied specifically to multi-year commitments for Vera Rubin 200 systems, and the revenue-sharing ratio is pegged to the per-GPU-hour prices providers charge end customers, meaning terms vary by provider and region.

telegram · zaihuapd · Dec 18, 05:00

**Background**: Vera Rubin is Nvidia&\#x27;s next-generation data center platform, named after the astronomer Vera Rubin, consisting of a Rubin GPU paired with a Vera CPU; according to Nvidia and Wikipedia it is built on TSMC&\#x27;s 3nm process with HBM4 memory, and is designed to be deployed rack-scale as the Vera Rubin NVL72 using NVLink 6 switching. Nvidia claims the Rubin GPU delivers up to 10x more agentic AI throughput per unit of energy than the previous Blackwell generation, using 336 billion transistors. Against that backdrop, US export controls on advanced AI chips have made selling hardware into certain overseas markets fraught with smuggling and compliance risk, which helps explain why Nvidia is experimenting with retaining ownership of servers outside the US.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers">Nvidia Proposes New Revenue - Sharing Terms to Cloud Providers</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership">Nvidia will charge $5 per GPU-hour to rent AI servers to its customers...</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/">Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Cloud Computing`, `#AI Hardware`, `#Business Model Innovation`, `#Data Centers`

---

<a id="item-2"></a>
## [Google Releases Gemini Helium for High-Throughput, Multi-Step Agent Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google launched Gemini Helium, a new Gemini model aimed at high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google says that under default thinking settings Helium matches the top intelligence level of Gemini Hydrogen while cutting output tokens by more than 40%, and that internal real-time coding tests show a 20–30% cost reduction in medium thinking mode. Token efficiency and per-unit price are becoming the deciding factors for agentic workloads, where a single task can fan out into many parallel sub-agent calls and burn through a large output budget. If Helium really delivers Hydrogen-level quality at lower token volume, it could lower the running cost of multi-agent coding and enterprise automation pipelines built on the Gemini API, AI Studio, Antigravity, and the Gemini app. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, and supports a 1M-token context window. It is available starting today in the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and for Google AI Pro and Ultra subscribers.

telegram · zaihuapd · Dec 18, 15:49

**Background**: Helium&\#x27;s benchmark of comparison, Gemini 4 Hydrogen, is Google DeepMind&\#x27;s model built for speed and efficiency in everyday coding and agentic workflows, featuring a unified 1M-token context window and adapted from the larger Gemini 4 Carbon. Google Antigravity, one of Helium&\#x27;s launch surfaces, is Google&\#x27;s agentic development platform that orchestrates many parallel, specialized AI agents to complete complex software engineering tasks. In such orchestrator-and-sub-agent architectures, a single user request is split across multiple agents, so reduced output tokens and lower per-token pricing translate directly into savings.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-hydrogen/">Gemini 4 Hydrogen - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-4-hydrogen">Gemini 4 Hydrogen - Gemini API | Google AI Studio</a></li>
<li><a href="https://antigravity.google/">Google Antigravity</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Google Gemini`, `#model release`, `#AI agents`, `#inference cost`

---

<a id="item-3"></a>
## [Anthropic open-sources Rattle, a Rust-style dependently typed language](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has published Rattle on GitHub under the Apache 2.0 license, describing it as an experimental, dependently typed language with Rust-style syntax. The project claims end-to-end verification reaching all the way down to executable bytes for the target processor, plus goals of debug builds up to 10x faster than Rust and an incremental edit-to-binary cycle under 100 milliseconds. If those targets hold up, Rattle would be a significant contribution to both compiler engineering and formal verification, since machine-checked guarantees would extend past the source code to the final binary — an attractive property for safety-critical and security-sensitive software. It also signals that a major AI lab is investing in programming-language and verification research, not just model training. The repository is explicitly a research preview that is not maintained and does not accept contributions, so there is no support commitment or roadmap. The 10x debug-build and sub-100ms incremental figures are stated as project goals rather than published, independently reproduced benchmarks.

telegram · zaihuapd · Dec 18, 16:29

**Background**: Dependent types are types whose definitions depend on values, which lets a language express propositions such as &\#x27;this array has length n&\#x27; and have them checked at compile time, as in systems like Lean. Rust-style systems languages offer strong but non-dependent type systems, so properties like memory safety are enforced by compiler rules rather than by proofs written by the programmer. End-to-end verification in Rattle&\#x27;s sense means carrying that proof obligation through the compiler all the way to machine-executable bytes, instead of trusting the compiler toolchain to preserve correctness.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>
<li><a href="https://lean-lang.org/functional_programming_in_lean/Programming-with-Dependent-Types/">Programming with Dependent Types - lean-lang.org</a></li>

</ul>
</details>

**Tags**: `#programming-languages`, `#dependent-types`, `#formal-verification`, `#compilers`, `#anthropic`

---

<a id="item-4"></a>
## [Nvidia Tells Cloud Providers to Vet Downstream Customers and Report Export-Control Violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is now requiring the AI cloud providers \(&quot;neoclouds&quot;\) that rent out its chips to vet customers beyond their direct clients and to report known or suspected export-control violations, according to documents seen by CNBC. The requirements were shared after a US rule took effect on November 19 that restricts Chinese firms&\#x27; remote access to advanced AI chips. The move pushes accountability for chip export compliance down the AI compute supply chain, turning cloud providers into de facto enforcement intermediaries rather than mere landlords of GPU capacity. Since a large share of Chinese access to restricted hardware now flows through third-country rental arrangements, this could meaningfully reshape how AI compute is sold and accessed globally. Nvidia CEO Jensen Huang testified before the Senate on December 3 that it is nearly impossible for chipmakers to know who is using their chips several layers downstream, highlighting the practical limits of the new vetting obligation. Providers are asked to keep records of these checks and make them available on request, though the reporting duties rest on suspicion rather than certainty.

telegram · zaihuapd · Dec 18, 14:24

**Background**: Existing US export controls banned direct sales of Nvidia&\#x27;s most advanced chips to China, but did not cover remote access to those same chips hosted in third-country facilities — letting Chinese firms effectively use restricted hardware by renting capacity abroad. The November 19 rule extended the compliance boundary to remote access, and regulators increasingly view cloud and IaaS pathways as part of the export-control perimeter. Nvidia&\#x27;s new contract terms are an attempt to operationalize that rule through the cloud layer, with the company also facing scrutiny over how such curbs are enforced.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html">Nvidia asks AI cloud firms to vet downstream customers</a></li>
<li><a href="https://news.marketflux.io/news/us-commerce-department-issues-rule-restricting-remote-access-to-cb07c27da18d92fa99fb8ee338942fae.html">US Commerce Department Issues Rule Restricting Remote Access ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-16/us-moves-to-limit-remote-access-to-advanced-ai-chips">US Moves to Curb China’s Remote Access to Nvidia’s AI Chips</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#nvidia`, `#AI-chips`, `#AI-infrastructure`, `#policy-regulation`

---

<a id="item-5"></a>
## [Claude launches free system-wide AI dictation on Mac, plus live translation](https://www.cultofmac.com/news/claude-brings-free-ai-powered-dictation-almost-every-mac-app) ⭐️ 6.0/10

Anthropic is rolling out a beta feature called Quick Write in Claude&\#x27;s desktop app that lets users hold the Right Command key to dictate into almost any Mac app or webpage, then have Claude clean up, rewrite, or draft text from the voice input. The feature is available to all personal plans including the free tier, and dictation language support has expanded from 23 to 60 languages. Claude&\#x27;s mobile apps also gained a live translation beta supporting 50 voice-mode languages for Pro, Max, and Ultra subscribers. This is Anthropic&\#x27;s move from a chat window into the operating system&\#x27;s input layer, putting Claude in direct competition with dedicated AI dictation tools such as Wispr Flow and Whisper-based Mac utilities, while undercutting them by bundling the capability into a free tier. System-level dictation that works everywhere lowers the friction for voice-first workflows across email, documents, and messaging without requiring users to switch apps. Quick Write is push-to-talk only, does not capture screenshots, asks permission before reading unselected text, and does not store audio, though voice requests and the cleaned-up text are saved; it is deliberately disabled in terminals and password input fields. On macOS users must grant Accessibility and Microphone permissions after enabling &quot;Dictate anywhere&quot; in Settings, and non-English languages remain in beta. The live translation mode works when two people share one phone and Claude translates out loud for both.

telegram · zaihuapd · Dec 18, 08:19

**Background**: AI dictation tools transcribe speech to text using speech recognition and then use a large language model to remove filler words, fix grammar, and format the result, which typically produces cleaner output than the built-in OS dictation. Claude is Anthropic&\#x27;s AI assistant, available as a chat app on web, desktop, and mobile; previously its voice input lived inside the Claude app itself rather than in other applications. Apple&\#x27;s macOS ships with its own Dictation feature, but third-party tools have grown popular because of better accuracy and LLM-based cleanup.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/talk-instead-of-type">Talk instead of type with Claude in more apps and languages</a></li>
<li><a href="https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop">Use quick write in Claude Desktop | Claude Help Center</a></li>
<li><a href="https://www.forbes.com/sites/barrycollins/2026/12/18/claudes-new-quick-write-feature-lets-you-dictate-into-almost-any-app/">Claude Takes On AI Dictation Apps With New Quick Write Feature</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI Dictation`, `#macOS`, `#Product Release`

---

<a id="item-6"></a>
## [Huawei targets over 2 million AI chips in 2027 as HBM shortage looms](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 6.0/10

Reuters reported on December 18, citing three people familiar with the matter, that Huawei has issued planning guidance to suppliers to ship more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume. Sources said high-bandwidth memory \(HBM\) shortages could derail the target, and Huawei has asked some customers to supply their own HBM while warning that certain products may fall back to older HBM2, HBM2E or LPDDR5 memory. If achieved, doubling output would mark a major step toward China&\#x27;s compute self-sufficiency and put Huawei&\#x27;s Ascend line in a position to supply a substantial share of domestic AI data-center demand. The HBM constraint shows that even with expanding logic-chip capacity, China&\#x27;s AI hardware roadmap is still gated by advanced memory supply and export controls. The 2 million figure is only a planning guideline sent to suppliers, not a committed delivery forecast, and Huawei rotating chairman Eric Xu previously said Ascend shipments had already passed 1 million units in 2026. Falling back to HBM2/HBM2E or LPDDR5 would cut memory bandwidth substantially compared with current-generation HBM, potentially limiting the performance of the affected accelerators.

telegram · zaihuapd · Dec 18, 10:37

**Background**: HBM stacks multiple DRAM dies vertically using through-silicon vias and places them right next to the GPU or NPU package, delivering terabytes-per-second bandwidth that AI training and inference workloads depend on; it is one of the tightest bottlenecks in the AI server supply chain. Older generations such as HBM2/HBM2E offer far less bandwidth, while LPDDR5 is a low-power mobile-class memory that trades bandwidth for lower cost and power. Huawei&\#x27;s Ascend chips are China&\#x27;s leading domestic alternative to Nvidia GPUs, with trend reports putting 2026 Ascend shipments above 1 million units and projecting roughly tenfold growth over five years.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnblogs.com/wujianming-110117/p/19019556">从概念到架构：一文彻底读懂 HBM 技术本质 - 吴建明wujianming - 博客园</a></li>
<li><a href="https://news.qq.com/rain/a/20261213A0ALL300">华为昇腾年出货超100万卡，其他国产芯片产能也在提升</a></li>
<li><a href="https://www.expreview.com/115431.html">华为预计昇腾芯片出货量五年增长十倍，国内AI模型2027年将达10T参数</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#AI-chips`, `#HBM`, `#semiconductor-supply-chain`, `#China-tech`

---

<a id="item-7"></a>
## [Tsinghua postdoc publishes 37-page AI-generated preprint claiming classical elliptic-curve discrete log algorithm](https://www.kaiyizhang.com/articles/discrete-logarithms.html) ⭐️ 6.0/10

Tsinghua University postdoctoral researcher Kaiyi Zhang released a 37-page preprint claiming a deterministic classical algorithm for computing discrete logarithms on arbitrary elliptic curves, developed with the help of &quot;GPT-6.3 Astra.&quot; The author explicitly labels the paper as largely AI-generated, states that no part has yet been human-verified or understood, and notes that the accompanying Lean 4 formalization covers only the algorithm&\#x27;s existence, not the computational cost estimates. If validated, a classical polynomial- or sub-exponential-time attack on the elliptic curve discrete logarithm problem would undermine elliptic curve cryptography, which secures most modern TLS traffic and widely used signature schemes. As it stands, the paper is more significant as a case study in how AI-generated research claims, self-declared lack of human verification, and formal-methods jargon can generate attention without breaking any cryptography. Zhang&\#x27;s own rough estimate says the new algorithm needs about 2^151 operations on a 256-bit elliptic curve, which is worse than the roughly 2^128 operations of existing classical methods, so it offers no practical speedup. The Lean 4 formalization only establishes algorithm existence, and an independent developer has done a preliminary check of that proof, while the full conclusion still awaits independent verification.

telegram · zaihuapd · Dec 18, 11:28

**Background**: Elliptic curve cryptography rests on the hardness of the elliptic curve discrete logarithm problem \(ECDLP\): given a base point P and a point Q = kP on a well-chosen curve, recovering the secret integer k is believed to be infeasible for every known classical algorithm. Quantum computers running Shor&\#x27;s algorithm could solve it efficiently, which is why post-quantum cryptography has become a major research area. Lean 4 is a proof assistant and functional programming language in which mathematical proofs are machine-checked, so a formalization gives strong guarantees about the statement it actually encodes — but only about that statement, not about informal claims like complexity estimates that were not formalized.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant ) - Wikipedia</a></li>
<li><a href="https://hexagonmath.org/2612.02490v1">Elliptic Curve Discrete Logarithms in L [1/2] Time · Hexagon</a></li>

</ul>
</details>

**Discussion**: Discussion was thin on technical substance: one developer reported having done a preliminary check of the Lean formalization, and commenters noted that the researcher&\#x27;s GPT account was reportedly banned by OpenAI as a result of this episode. Overall sentiment treated the paper mainly as an unverified AI-generated claim rather than a confirmed breakthrough.

**Tags**: `#AI-generated research`, `#cryptography`, `#elliptic curve discrete log`, `#Lean 4 formalization`, `#research integrity`

---

<a id="item-8"></a>
## [Leak: Moonshot AI&\#x27;s internal &\#x27;kimi-k3.2-flash&\#x27; model spotted in testing](https://x.com/lyraxana/status/2133894221237191048) ⭐️ 6.0/10

X user lyra reported that Moonshot AI has built and deployed an internal model called kimi-k3.2-flash, which is now being tested by early testers. A screenshot shared in the post lists a context window of 1,048,576 tokens \(roughly 1 million\) along with vision, video and reasoning support, and reportedly marks it as Moonshot&\#x27;s first Flash-tier model. If accurate, this would be Moonshot&\#x27;s first entry into the low-latency &\#x27;Flash&\#x27; tier popularized by Google&\#x27;s Gemini Flash line, suggesting the Chinese lab is preparing a cheaper, faster model to complement its flagship Kimi K-series rather than relying only on top-end models. A 1M-token window combined with multimodal input on a cost-optimized tier could make long-document and long-video workflows far cheaper for developers. The claim rests on a single X user&\#x27;s screenshot with no official confirmation or statement from Moonshot AI, and the exact reported token count of 1,048,576 corresponds to 1 Mi \(2^20\) tokens. Flash-tier models typically trade some reasoning depth for speed and lower price, so whether the reported vision, video and reasoning capabilities survive at that tier remains unverified.

telegram · zaihuapd · Dec 18, 15:25

**Background**: Moonshot AI is a Chinese AI lab known for its Kimi assistant and its Kimi K-series models; its flagship Kimi K3.1 Pro is an open-weight multimodal reasoning model that accepts text, image and video input with a 1M-token context window. In industry terminology, &\#x27;Flash&\#x27; denotes a faster, cheaper tier of a model family — a naming convention popularized by Google&\#x27;s Gemini Flash line — positioned below flagship &\#x27;Pro&\#x27; models for high-throughput, latency-sensitive workloads. A context window is the amount of text, measured in tokens, that a model can consider in a single request; pushing to roughly 1 million tokens lets a model read entire books, codebases or long video transcripts at once, at the cost of higher compute and memory demands during inference.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sandbase.ai/models/moonshotai/kimi-k3.1-pro">Kimi K 3.1 Pro API: Multimodal Reasoning with... | SandBase</a></li>
<li><a href="https://bota.chat/kimi-k3/1m-token-context-window/">1 Million Token Context Window Explained: What Fits</a></li>
<li><a href="https://www.ibm.com/think/topics/context-window">What is a context window ? | IBM</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#Moonshot AI`, `#LLM`, `#multimodal`, `#rumor/leak`

---

<a id="item-9"></a>
## [OpenAI Releases GPT-Live-1.2 With Full-Duplex Video in ChatGPT Voice](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 6.0/10

OpenAI introduced GPT-Live-1.2, a speech model that lets ChatGPT listen, speak, and see simultaneously, adding live camera video and phone screen sharing on iOS and Android. The model is the default for Plus, Pro, Business, and Enterprise users, while Free and Go users get a lighter variant called GPT-Live-1.2 Quip; developers can access the model and its video capability through the OpenAI API, and ChatGPT now offers 41 voices after adding 15 new ones. Full-duplex multimodal interaction — where the model watches a live feed while talking, rather than waiting for turn-taking — is the direction every major voice assistant is racing toward, and putting it in ChatGPT&\#x27;s default voice mode exposes it to hundreds of millions of users at once. Shipping the same capability in the API also lets developers build voice agents that can see what a user is showing them, which matters for support, education, accessibility, and field-service use cases. Capability is tiered: paid tiers get the full GPT-Live-1.2 with video and screen sharing, while Free and Go users default to the GPT-Live-1.2 Quip variant, and video/screen sharing is limited to the iOS and Android apps rather than desktop. The announcement is so far a brief product blurb with no published latency figures, benchmarks, or demo links, so performance claims around real-time video understanding remain unverified.

telegram · zaihuapd · Dec 18, 16:03

**Background**: Full-duplex speech models process incoming audio and video while generating speech at the same time, instead of the half-duplex pattern where the user speaks and the assistant waits its turn before responding. That requires the model to track evolving audio and visual cues, decide what is task-relevant, and react mid-conversation — the same direction Google has taken with its Gemini Live Duplex model. OpenAI&\#x27;s model family here builds on the Realtime API, which since 2024 has let developers stream speech-to-speech audio \(and later images\) over low-latency WebRTC, WebSocket, or SIP connections. Naming like &quot;Quip&quot; denotes a smaller, lower-latency variant aimed at free-tier, everyday voice conversations.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT - Live - 1 . 2 with full-duplex video | OpenAI</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/realtime">Getting started with the Realtime API | OpenAI API</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#multimodal AI`, `#realtime voice/video`, `#product release`, `#API`

---

<a id="item-10"></a>
## [DeepSeek Opens deepseek-flash-security API Access With 10M RMB Capital Requirement](https://telegram.me/zaihuapd/45870) ⭐️ 6.0/10

DeepSeek has opened API applications for a model called deepseek-flash-security, requiring applicant enterprises to generally have at least 10 million RMB in paid-in registered capital and to deposit 100,000 RMB as a security bond after passing review. Pricing is identical to deepseek-flash and each account is capped at 5,000 total concurrent calls. Gating a security-focused model behind a high capitalization threshold and a cash deposit is an unusual access-control pattern that shows how Chinese AI labs are building compliance and misuse-prevention mechanisms directly into commercial API distribution. Developers and smaller teams, including startups and academic or non-profit users, will likely be excluded from this tier, which could shape who gets to build on top-tier domestic security-oriented models. Applicants must explain how they will implement real-name verification, and DeepSeek reserves the right to deduct the deposit or revoke the license if accounts are lent out, resold, or otherwise misused. The model&\#x27;s chain-of-thought is delivered encrypted, so callers do not see the raw reasoning trace.

telegram · zaihuapd · Dec 18, 17:24

**Background**: DeepSeek is a Chinese AI lab whose model family includes &quot;flash&quot; tiers positioned as faster and cheaper API options, so deepseek-flash-security is being offered at the same price as the standard flash model. Chain-of-thought refers to the step-by-step reasoning a model generates before answering, which many providers hide or encrypt because raw reasoning traces can leak internal techniques or be exploited. Requiring real-name verification is a common compliance expectation for generative AI services in China, and attaching a deposit to API keys is a way to enforce contractual bans on account sharing and resale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.promptingguide.ai/techniques/cot">Chain - of - Thought Prompting | Prompt Engineering Guide</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2795209">【收藏备用】2026年 DeepSeek 全系列模型梳理：从DeepSeek-V3到V4.1 F...</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI Safety`, `#API Access`, `#AI Regulation`, `#China Tech`

---