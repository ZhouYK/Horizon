---
layout: default
title: "Horizon Summary: 2026-12-15 (EN)"
date: 2026-12-15 23:02:23 +0000
lang: en
report: ai
---

> From 82 items, 10 important content pieces were selected

---

1. [Sarah Drasner: AI Has Changed the Math on WebAssembly](#item-1) ⭐️ 7.0/10
2. [UK CMA Orders Meta to Keep WhatsApp Open to Third-Party AI Agents](#item-2) ⭐️ 7.0/10
3. [DeepSeek Ships V4.1-Flash-1214 With Parallel Tool Calling Across Web, App and API](#item-3) ⭐️ 7.0/10
4. [Cloudflare Signs $8.6B Seven-Year CPU Compute Deal With AI Company](#item-4) ⭐️ 7.0/10
5. [Apple Intelligence Launches in China With Alibaba&\#x27;s Qwen in Siri](#item-5) ⭐️ 7.0/10
6. [Tencent Hunyuan Releases Hy3D 3.6 Flash: 20-Second Geometry, 60% Lower Cost](#item-6) ⭐️ 6.0/10
7. [ByteDance&\#x27;s Seed3D 3.0 adds multi-view reference and part-level refinement](#item-7) ⭐️ 6.0/10
8. [Kling 4.5 Preview outputs 45-second videos from 16,000-token prompts](#item-8) ⭐️ 6.0/10
9. [AIsphere Launches PixVerse V7 With 60-Second Audio-Video Generation](#item-9) ⭐️ 6.0/10
10. [Perplexity Closes New Funding Round at $35 Billion Valuation With NVIDIA](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Sarah Drasner: AI Has Changed the Math on WebAssembly](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 7.0/10

In a December 12, 2026 blog post titled &quot;Recalculating How We Use WebAssembly,&quot; Sarah Drasner argues that AI absorbs much of the toolchain and FFI/binding friction that previously kept teams away from targeting WASM, while simultaneously creating huge new demand for fast, portable sandboxes. She contends that teams building plugin systems, edge compute, multi-client shared logic, or sandboxes for agent-generated code no longer need a Google-sized platform team to justify the investment. The argument reframes WebAssembly&\#x27;s widely perceived stalled adoption as a timing problem rather than a technical one: the same LLM agents that make WASM&\#x27;s boilerplate tolerable also generate untrusted code that needs exactly the kind of lightweight, portable isolation WASM provides. For engineers who wrote off WASM a couple of years ago, this suggests reconsidering it for plugin architectures, edge runtimes, and code-execution sandboxes. Drasner&\#x27;s claim rests on two shifts: AI tooling lowering the cost of writing bindings and build pipelines, and agent-generated code raising demand for sandboxes that avoid the overhead of heavier options like containers or Firecracker. The excerpt is a short quote and offers no benchmarks or concrete migration data, so the argument is directional rather than empirically substantiated.

rss · Simon Willison · Dec 14, 23:01

**Background**: WebAssembly \(WASM\) began as a way to run near-native-speed code inside browsers, and has since expanded to servers, edge nodes, IoT devices, and plugin systems, with the Bytecode Alliance shipping production tooling for compiling Rust, Python, Go, C++, and JavaScript to WASM. Two long-standing barriers to broader adoption have been toolchain complexity and the friction of writing foreign function interface \(FFI\) bindings to talk to host environments. Meanwhile, AI coding agents increasingly need to execute code they generate, and traditional sandboxing via containers or microVMs carries startup overhead that is awkward inside an LLM interaction loop — which is where lightweight WASM sandboxes become attractive.

<details><summary>References</summary>
<ul>
<li><a href="https://sarah.dev/blog/recalculating-how-we-use-webassembly/">Recalculating How We Use WebAssembly - sarah.dev</a></li>
<li><a href="https://blog.cosmonic.com/blog/2025-03-25-sandboxing-agentic-developers-with-webassembly/">Sandboxing agentic developers with WebAssembly | Cosmonic</a></li>
<li><a href="https://rune.codes/hub/tech-trends/webassembly-beyond-the-browser-the-universal-runtime-of-2026">WebAssembly Beyond the Browser: Universal Runtime 2026</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#sandboxing`, `#AI-agents`, `#edge-computing`, `#plugin-systems`

---

<a id="item-2"></a>
## [UK CMA Orders Meta to Keep WhatsApp Open to Third-Party AI Agents](https://www.aibase.com/news/32903) ⭐️ 7.0/10

On the 14th, the UK Competition and Markets Authority issued interim measures requiring Meta to keep WhatsApp open to third-party AI agents and to operate under the terms that were in place before the CMA opened its investigation on the 9th. The regulator stated it is concerned that Meta could abuse its market dominance by blocking third-party AI assistants from interacting with users on WhatsApp, or by interfering with the promotion of external AI agents. This is an early regulatory precedent in which a competition authority forces a major messaging platform to remain interoperable with rival AI assistants, signaling that AI assistant distribution channels are now subject to antitrust scrutiny. It directly affects Meta&\#x27;s ability to make its own Meta AI the default gateway for UK users and could shape how other regulators treat platform gatekeeping in the AI era. The measures are interim, meaning they temporarily preserve the pre-investigation status quo while the CMA&\#x27;s full investigation proceeds, and they are aimed squarely at protecting UK users&\#x27; freedom of choice and preserving a competitive AI assistant market. The action targets exclusionary conduct rather than any merger, so it is a conduct/dominance case rather than a merger review.

aibase · AIbase · Dec 15, 12:01

**Background**: WhatsApp is one of the most widely used messaging apps in the UK, and Meta has been embedding its own Meta AI assistant directly into it. Meta also tightened the WhatsApp Business API rules, prohibiting providers of large language models and general-purpose conversational AI from using the Business API when that chatbot is the primary functionality being offered, which effectively left Meta AI as the only general-purpose AI chatbot on WhatsApp. The CMA&\#x27;s inquiry therefore centres on whether that policy change constitutes an abuse of dominance that shuts out rival AI assistants and harms UK consumers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mediapost.com/publications/article/420055/meta-to-ban-third-party-ai-agents-from-whatsapp-bu.html">Meta To Ban Third-Party AI Agents From WhatsApp Business API</a></li>
<li><a href="https://windowsforum.com/news/whatsapp-blocks-third-party-ai-on-business-api-impact-on-chatgpt-and-copilot.400276/">WhatsApp Blocks Third-Party AI on Business API: Impact on ...</a></li>
<li><a href="https://www.cognativ.com/blog/whatsapp-chatbot-ban/">WhatsApp Chatbot Ban: What It Means for AI and Users</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#antitrust`, `#WhatsApp`, `#Meta`, `#platform interoperability`, `#AI agents`

---

<a id="item-3"></a>
## [DeepSeek Ships V4.1-Flash-1214 With Parallel Tool Calling Across Web, App and API](https://www.aibase.com/news/32897) ⭐️ 7.0/10

On December 14, DeepSeek released V4.1-Flash-1214 with a full rollout across its web interface, mobile app and API, keeping the invocation method unchanged while open-sourcing the weights on Hugging Face and ModelScope. The model was jointly trained on NVIDIA hardware and Huawei&\#x27;s Ascend 950DT, and its headline change is the addition of parallel tool calling, which the company says reduces the number of tool return round-trips and therefore shortens agent waiting time at similar output lengths. Parallel tool calling is one of the most impactful practical optimizations for agentic workloads, since latency in multi-step agents is dominated by sequential tool round-trips rather than raw generation speed. Shipping it in a freely downloadable open-weights model that is also available through a hosted API lowers the cost of building faster agents for developers who cannot afford frontier closed models. DeepSeek&\#x27;s announcement also claims the model can write low-level code to train itself, achieving &\#x27;recursive self-improvement&\#x27;, a sweeping claim that has not been backed by independent benchmarks or reproducible evidence. The update otherwise appears to be a focused efficiency iteration rather than a capability leap, and no third-party latency or agent-benchmark numbers were published alongside the release.

aibase · AIbase · Dec 15, 10:01

**Background**: Tool calling \(or function calling\) lets a large language model request external functions or APIs instead of only emitting text; in a traditional agent loop each call must return before the next one starts, which stacks up latency. Parallel tool calling lets the model request several tool executions in a single response so the agent runtime can dispatch them simultaneously. Recursive self-improvement is a long-discussed idea in which an AI system iteratively designs or trains a more capable successor; in practice, what LLMs have demonstrated so far is automation of parts of post-training and test-time search rather than genuine autonomous self-upgrade. Huawei&\#x27;s Ascend 950DT is China&\#x27;s flagship domestic AI accelerator, reported to offer up to 144GB of HBM, 4 TB/s memory bandwidth and up to 2 PFLOPS in FP4, and it has been closely associated with DeepSeek&\#x27;s recent model work.

<details><summary>References</summary>
<ul>
<li><a href="https://codeant.ai/blogs/parallel-tool-calling">Why Parallel Tool Calling Matters for LLM Agents - codeant.ai</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits">Huawei ’s Ascend 950 DT reportedly matches Nvidia... | Tom&#x27;s Hardware</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self - improvement - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#LLM Release`, `#DeepSeek`, `#Open Weights`, `#Agentic AI`, `#Tool Use`

---

<a id="item-4"></a>
## [Cloudflare Signs $8.6B Seven-Year CPU Compute Deal With AI Company](https://www.aibase.com/news/32894) ⭐️ 7.0/10

Cloudflare announced on the 14th that it has signed a seven-year CPU compute infrastructure agreement worth more than $8.6 billion with an unnamed leading U.S. AI company, consisting of a $7.9 billion base order plus more than $750 million in expansion options. The first 45% of compute capacity is expected to be delivered by the end of Q2 2027, with full deployment by the end of 2027. The deal represents a major strategic shift for Cloudflare, long known as a CDN and edge-security provider, into large-scale AI compute provisioning, and it is a significant data point in the broader race to lock up AI capacity. It also signals that CPU-based inference is emerging as a meaningful category alongside GPU clusters, potentially creating a cheaper serving tier for the wider AI ecosystem. The partnership is expected to require roughly $2.3 billion in new capital expenditures, about half of which will be invested this quarter, while the counterparty, target workloads and revenue recognition timeline remain undisclosed. Because the capacity is CPU-based rather than GPU-based, it most likely targets inference rather than training, though Cloudflare has not specified the models or performance characteristics involved.

aibase · AIbase · Dec 15, 10:01

**Background**: Cloudflare operates a globally distributed network best known for content delivery and DDoS protection, and in recent years it has extended that footprint into edge compute, including Workers AI for running open-weight models close to users. AI inference — the process of serving an already-trained model to answer requests — can run on CPUs as well as GPUs; CPUs are typically slower per chip but cheaper and more widely available, which makes them attractive for high-volume, latency-tolerant workloads. Cloudflare has described itself as the most widely distributed cloud-AI inference platform, and this agreement would substantially scale the physical capacity behind that claim.

<details><summary>References</summary>
<ul>
<li><a href="https://semiengineering.com/a-comprehensive-guide-to-understanding-ai-inference-on-the-cpu/">A Comprehensive Guide to Understanding AI Inference on the CPU</a></li>
<li><a href="https://www.fool.com/investing/2023/11/29/is-cloudflares-ai-business-really-a-reason-to-buy/">Is Cloudflare &#x27;s AI Business Really a Reason to Buy... | The Motley Fool</a></li>
<li><a href="https://www.cloudflare.com/">Welcome to Cloudflare - Powering the next generation of applications</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Cloudflare`, `#compute capacity`, `#cloud computing`, `#industry news`

---

<a id="item-5"></a>
## [Apple Intelligence Launches in China With Alibaba&\#x27;s Qwen in Siri](https://www.aibase.com/news/32893) ⭐️ 7.0/10

On December 15, Apple officially launched Apple Intelligence in China across eligible iPhone, iPad, and Mac devices, integrating Alibaba&\#x27;s Qwen model into Siri. After updating their system, users can turn on Qwen in Settings and log in with an existing Qwen account or use Sign in with Apple. This makes Apple the latest major foreign platform to satisfy China&\#x27;s generative AI requirements by pairing its system-level assistant with a homegrown model, giving Chinese users on-device-style access to generative AI through Siri. It also cements Alibaba&\#x27;s position as a domestic AI infrastructure provider for a flagship consumer ecosystem, a significant competitive signal against Chinese phone makers&\#x27; own assistants. The integration is consent-gated: the system obtains user permission before sending questions, photos, or documents, and answers appear directly in Siri so users can ask follow-up questions or add detail. Qwen is Alibaba Cloud&\#x27;s family of large and multimodal models, though this announcement does not specify which Qwen version or model size powers the Siri integration, nor the full device eligibility list.

aibase · AIbase · Dec 15, 10:01

**Background**: Qwen \(通义千问\) is a family of predominantly open-weight large and multimodal language models developed by Alibaba Cloud and released to both the open-source and enterprise communities. Apple Intelligence is Apple&\#x27;s system-level AI layer that combines Apple&\#x27;s own models with third-party model integrations — most notably ChatGPT outside China — inside Siri and system apps. Because China requires generative AI services to use approved domestic models, Apple needed a local partner to bring the feature into the market, which is how the Alibaba partnership came about.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://www.alibabagroup.com/en-US/ai-governance/qwen">Qwen - Alibaba Group</a></li>
<li><a href="https://www.apple.com/apple-intelligence/">Apple Intelligence and Siri - Apple</a></li>

</ul>
</details>

**Tags**: `#Apple Intelligence`, `#Qwen`, `#Alibaba`, `#AI products`, `#China tech`, `#Siri`

---

<a id="item-6"></a>
## [Tencent Hunyuan Releases Hy3D 3.6 Flash: 20-Second Geometry, 60% Lower Cost](https://www.aibase.com/news/32910) ⭐️ 6.0/10

Tencent&\#x27;s Hunyuan team launched Hy3D 3.6 Flash, a lightweight fast version of its flagship Hy3D 3.6 3D generation model that was released at the end of last month. The new model generates geometry in about 20 seconds and textures in roughly 60 seconds — less than one-third of the standard version&\#x27;s time — while cutting invocation costs by 60% for single-image and multi-image geometry generation. Speed and inference cost are two of the biggest barriers to using generative 3D models in real production pipelines, so a 3x faster, 60% cheaper variant makes iteration-heavy asset workflows far more practical for game studios, e-commerce, and AR/VR teams. It also signals that Chinese model vendors are now competing on serving efficiency, not just generation quality. Hy3D 3.6 Flash is positioned as a fast tier beneath the full Hy3D 3.6 model, which Tencent advertises as producing watertight meshes with PBR materials, clean topology, up to 2M faces, and 8K textures. The announcement is a short press release with no published benchmarks, so the speed and cost claims have not yet been independently verified against quality trade-offs.

aibase · AIbase · Dec 15, 17:01

**Background**: Hy3D is Tencent Hunyuan&\#x27;s in-house native 3D generative model family, which turns text prompts or images into production-ready 3D assets; earlier versions such as Hunyuan3D 2.0 and 2.1 were released openly on GitHub and Hugging Face. Tencent Cloud now offers a matrix of six Hy3D models covering the workflow from generation and texturing to retopology and polygon reduction. Generating 3D meshes with diffusion models typically requires iterative denoising over mesh or grid representations, which makes inference time and GPU cost the dominant practical constraints for these services.

<details><summary>References</summary>
<ul>
<li><a href="https://en.theblockbeats.news/flash/382956">Tencent Hunyuan launches 3D model Hy3D 3.6 flash: generates ...</a></li>
<li><a href="https://www.tencentcloud.com/act/pro/Hy3D_3-6">Hy3D 3.6_3D Model Generation_Text-to-3D &amp; Image-to-3D_PBR ...</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hunyuan3D-2">GitHub - Tencent - Hunyuan / Hunyuan 3 D -2: High-Resolution 3 D Assets...</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#Tencent Hunyuan`, `#generative AI`, `#model efficiency`, `#diffusion models`

---

<a id="item-7"></a>
## [ByteDance&\#x27;s Seed3D 3.0 adds multi-view reference and part-level refinement](https://www.aibase.com/news/32908) ⭐️ 6.0/10

ByteDance&\#x27;s Seed team released Seed3D 3.0 on December 14, a large 3D generation model that supports up to 4K geometry and 8K textures and adds multi-view reference generation plus part-level refinement. The model is now live on Dreamina, with a Volcano Engine API promised later, and offers five precision tiers from Low to Ultra that run in tens of seconds to several minutes. Higher-fidelity 3D generation with controllable parts pushes generative AI closer to production workflows such as physical simulation, industrial design, and game asset creation, where clean geometry and per-component editing matter more than quick previews. ByteDance pairing consumer access via Dreamina with a planned Volcano Engine API signals an intent to serve both creators and enterprise pipelines. The five precision levels scale from Low up to Ultra, with the Medium tier said to match the quality of the previous 2.0 generation, while Ultra unlocks 4K geometry and improves fine details such as text. The announcement is a short promotional blurb with no published benchmarks, evaluation methodology, or technical paper, so the claimed fidelity gains cannot yet be independently verified.

aibase · AIbase · Dec 15, 15:01

**Background**: 3D generation models turn text prompts or images into 3D assets, using diffusion-based approaches that must keep multiple viewpoints consistent so the resulting object looks correct from every angle; multi-view reference generation lets users supply several images to constrain shape and texture. Part-level refinement, meanwhile, allows a model to be split into components that can be edited individually, a capability competitors such as Tencent&\#x27;s Hunyuan 3D line also target. Dreamina is ByteDance&\#x27;s AI-native creative platform, which already hosts its Seedance video and Seedream image models alongside third-party models, and Volcano Engine is ByteDance&\#x27;s cloud platform for API access.

<details><summary>References</summary>
<ul>
<li><a href="https://dreamina.capcut.com/">Dreamina : AI-Native Creative Platform for Video &amp; Image</a></li>
<li><a href="https://tencent-hunyuan.github.io/Hunyuan3D-Buffalo1.0/">Hunyuan 3 D -Buffalo 1.0</a></li>
<li><a href="https://www.neural4d.com/features/multi-view-to-3d">Multi-View to 3D | Reconstruct 3D Models from Six Angles</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#generative AI`, `#ByteDance`, `#model release`, `#computer graphics`

---

<a id="item-8"></a>
## [Kling 4.5 Preview outputs 45-second videos from 16,000-token prompts](https://www.aibase.com/news/32904) ⭐️ 6.0/10

On December 14, Kling AI opened its Kling 4.5 Preview to members and made the corresponding API available to selected enterprise customers and developers, with support for MCP and CLI invocation. The model can directly output videos of up to 45 seconds in a single generation and raises the prompt limit to 16,000 tokens, coordinating shot order, visual features, character actions, and narrative pacing while auto-completing unspecified details. Most AI video models still produce only a few seconds per pass, forcing creators to stitch clips together and hand-manage continuity; a single 45-second multi-shot generation moves the category toward genuine short-form storytelling. The MCP and CLI hooks also position the model for agentic and automated production pipelines, not just manual web-app use, which matters for developers building on top of these APIs. According to third-party API listings, the model produces clips of roughly 3 to 45 seconds from text, a first frame, or first-and-last frames, supports 480p drafts followed by 1080p renders with native audio, and offers an API &\#x27;precision mode&\#x27; for finer shot and narrative control. However, this remains a preview release announced through promotional channels, with no independent benchmarks or technical report published to validate the claimed coherence over 45 seconds.

aibase · AIbase · Dec 15, 12:01

**Background**: AI text-to-video models typically generate very short clips and rely on the user to concatenate them into a longer sequence, which makes multi-shot storytelling laborious. A prompt limit of 16,000 tokens is notable because video prompts must describe dozens of shots, camera moves, and character actions in detail — the same &\#x27;context window&\#x27; concept that limits how much text a language model can consider at once. MCP \(Model Context Protocol\) is an open standard introduced by Anthropic in November 2024 that lets AI applications connect to external tools and data sources, so MCP support means agents like Claude or other MCP-compatible clients can call Kling directly.

<details><summary>References</summary>
<ul>
<li><a href="https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access">Kling 4 . 5 Preview is Now Live! Subscribers Get Early Access</a></li>
<li><a href="https://kie.ai/kling-4-5">Kling 4.5 API — 45s Video , 480p Drafts &amp; Audio | Kie. ai</a></li>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#video-generation`, `#model-release`, `#multimodal`, `#MCP`

---

<a id="item-9"></a>
## [AIsphere Launches PixVerse V7 With 60-Second Audio-Video Generation](https://www.aibase.com/news/32899) ⭐️ 6.0/10

AIsphere has released its flagship video generation model PixVerse V7, built on the self-developed unified omni-modal architecture PixVerse OmniCore and a dual sparsity mechanism. The company claims it can generate a 30-second 480P video in about 100 seconds — roughly one-fifth the time of comparable top-tier models — at a price cut of about 75%, while opening a beta for up to 60-second continuous audio-video generation with 0.1-second-level timestamp control. Long-form, natively synchronized audio-video generation with fine timestamp control directly targets the biggest pain points for short-drama, advertising and storyboard workflows, where creators currently stitch many short clips together. A claimed 5x speedup plus ~75% price reduction, if it holds up, would intensify price-performance competition among video generation providers such as Kling, Veo and Sora-class models. According to third-party API listings, PixVerse V7 handles 3–60 second single-pass scenes up to 2K resolution, supports 0.1-second timestamp cues, native synchronized audio, and &\#x27;Fusion&\#x27; references combining up to 30 images, 5 videos and 5 audio clips. All benchmarks \(100 seconds for 30s 480P, one-fifth the time of peers, 75% cheaper\) come from AIsphere&\#x27;s own announcement and have not been independently verified; the 60-second mode is still a beta.

aibase · AIbase · Dec 15, 11:01

**Background**: Most current AI video models generate short clips of a few seconds and keep video and audio as separate pipelines, so producers must concatenate clips and dub or generate sound separately. Sparsity-based acceleration — skipping computation in attention maps that contribute little, as explored in research such as Sparse VideoGen — is a widely used way to cut inference cost and time for diffusion video models. PixVerse&\#x27;s OmniCore is described as a unified sparse-attention plus mixture-of-experts backbone that encodes text, image, video and audio jointly, which is what enables long single-pass shots with matched audio.

<details><summary>References</summary>
<ul>
<li><a href="https://kie.ai/pixverse-v7">PixVerse V 7 API — 60s 2K Video &amp; Native Audio | Kie.ai</a></li>
<li><a href="https://reapi.ai/models/pixverse-v7">PixVerse V 7 — 60s 2K AI Video with Fusion &amp; Native Audio</a></li>
<li><a href="https://arxiv.org/abs/2505.18875">[2505.18875] Sparse VideoGen2: Accelerate Video Generation ... Sparse VideoGen2: Accelerate Video Generation with Sparse ... Sparse VideoGen2: Accelerate Video Generation with Sparse ... GitHub - svg-project/Sparse-VideoGen: [ICML2025, NeurIPS2025 ... Sparse VideoGen: LeVJEPA &amp; LpWM Architecture: Dual Sparsity for Efficient ... HierPAS: Accelerating Video Generation Models with ...</a></li>

</ul>
</details>

**Tags**: `#AI video generation`, `#multimodal AI`, `#PixVerse`, `#model release`, `#inference efficiency`

---

<a id="item-10"></a>
## [Perplexity Closes New Funding Round at $35 Billion Valuation With NVIDIA](https://www.aibase.com/news/32898) ⭐️ 6.0/10

On December 14, Perplexity CEO Aravind Srinivas disclosed in a year-end LinkedIn update that the company had closed a new funding round at a $35 billion valuation, with NVIDIA participating; the amount raised was not disclosed. The figure more than doubles the roughly $20 billion valuation from the $200 million round Perplexity raised in September 2025. A jump from $20 billion to $35 billion in about three months signals strong investor confidence in AI search and agent startups, and NVIDIA&\#x27;s participation ties a strategic AI-hardware supplier to Perplexity&\#x27;s roadmap. It also underscores a broader industry pivot from consumer subscription growth toward enterprise revenue, which now makes up a substantial share of Perplexity&\#x27;s total. The size of the round and the specific investment amount from NVIDIA were not disclosed, and no technical or product roadmap details accompanied the announcement. The disclosure came informally via a CEO social media post rather than a formal press release, so terms, investor lineup, and any governance or valuation structure remain unclear.

aibase · AIbase · Dec 15, 10:01

**Background**: Perplexity is an AI-native search and answer engine that combines large language models with live web retrieval, and it has expanded into enterprise offerings such as Slack-based agents for product questions, competitive research, and bug triage. The company also offers an Enterprise tier that orchestrates multiple models across a customer&\#x27;s files and tools. Perplexity is now emphasizing a &quot;forward-deployed engineer&quot; \(FDE\) model, a practice popularized by Palantir in which engineers are embedded with enterprise customers to customize and deploy solutions on-site — a role that has been rapidly adopted across AI companies including OpenAI, Anthropic, Databricks, and Scale AI.

<details><summary>References</summary>
<ul>
<li><a href="https://shiftlateral.com/blog/forward-deployed-model-from-palantir-to-recruiting/">The Forward Deployed Model : From Palantir&#x27;s FDEs to Your Hiring...</a></li>
<li><a href="https://www.perplexity.ai/enterprise">Perplexity Enterprise</a></li>
<li><a href="https://www.linkedin.com/pulse/everyone-copying-palantirs-forward-deployed-engineer-model-chaitanya-mh7pf">Everyone Is Copying Palantir&#x27;s Forward Deployed Engineer Model .</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#funding`, `#Perplexity`, `#NVIDIA`, `#enterprise AI`

---