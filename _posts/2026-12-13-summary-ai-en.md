---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13 23:02:37 +0000
lang: en
report: ai
---

> From 140 items, 6 important content pieces were selected

---

1. [Datasette gets &quot;Sign in with Bluesky&quot; via new AT Protocol auth plugin](#item-1) ⭐️ 7.0/10
2. [GPT-6.3 Astra Surprises With Strong 2D Animation and 3D Modeling](#item-2) ⭐️ 6.0/10
3. [F1 CFD enters GPU era with 125 kW power cap for 2028](#item-3) ⭐️ 6.0/10
4. [Deleted GitHub posts suggest Baidu trained models on 6,144 banned Nvidia B300 GPUs](#item-4) ⭐️ 6.0/10
5. [Goldman Sachs to Hire ~10% Fewer Junior Bankers as AI Agents Take Over Entry-Level Work](#item-5) ⭐️ 6.0/10
6. [UK CMA Opens Antitrust Probe Into Meta&\#x27;s WhatsApp AI Restrictions](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Datasette gets &quot;Sign in with Bluesky&quot; via new AT Protocol auth plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison released datasette-auth-atproto 0.1, a new Datasette plugin that lets users sign in to any Datasette instance with a Bluesky account or any other AT Protocol identity. Announced as Advent Day 12 with an accompanying video, the plugin also comes with an introduction to Datasette&\#x27;s authentication and permissions system. Unlike OAuth plugins such as datasette-auth-github, this one works immediately after installation with no need to register an app in a third-party provider&\#x27;s developer dashboard, dramatically lowering the friction of adding real user identity to a Datasette deployment. It is also a notable practical demonstration of AT Protocol being used for plain authentication outside of social networking. Sign-in is kicked off with a URL-like identifier—Willison&\#x27;s own handle is simonwillison.net—which he compares to the experience of signing in with an OpenAI account. The plugin depends on AT Protocol&\#x27;s decentralized identity and OAuth support, parts of which are still being developed and standardized rather than fully finalized by the IETF.

rss · Simon Willison · Dec 12, 23:54

**Background**: Datasette is Simon Willison&\#x27;s open-source tool for exploring and publishing data, typically used to serve SQLite databases as browsable, queryable web sites; it has a built-in permissions system that plugins can extend to control who may view or execute what. The AT Protocol \(ATproto\) is the open, decentralized protocol behind Bluesky, built around portable, server-agnostic user identities so that an account can move between services. Because identity is resolvable from a handle rather than tied to a single OAuth provider&\#x27;s application registry, third-party apps can authenticate users without pre-registering with an identity provider.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#oauth`

---

<a id="item-2"></a>
## [GPT-6.3 Astra Surprises With Strong 2D Animation and 3D Modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 6.0/10

Just 48 hours after OpenAI made GPT-6.3 Astra generally available on December 11, 2026, Simon Willison published hands-on experiments showing the model producing a fully animated 2D video and 3D models from a single prompt. Because OpenAI retired its dedicated video model Sora earlier in the year, Astra achieved the animated result by calling the image\_gen tool for reference frames and then writing code to assemble and animate them. The demo suggests frontier reasoning models are absorbing capabilities that previously required dedicated generative-video pipelines, collapsing video, image and 3D asset creation into a single general model that writes code. If this holds up, it reshapes how creative tooling and animation workflows are built and which specialized vendors remain necessary. Astra does not appear to use a native video generator: Willison extracted the internal prompts sent to image\_gen \(likely ChatGPT Images 2.6, released November 4\) and found the animation came from generated frames plus model-written code. He also noted that the unexpected &quot;pelican on a bicycle&quot; motif came from the ChatGPT memory feature silently injecting personal context into the conversation, not from model weights, and he reiterated his dislike of that behavior.

rss · Simon Willison · Dec 13, 22:16

**Background**: GPT-6.3 Astra is OpenAI&\#x27;s flagship reasoning model, accepting text, images and PDFs with a context window of roughly 1.05 million tokens and up to 128,000 output tokens. &quot;AI slop&quot; is internet slang for low-quality, high-volume content mass-produced with generative AI, which makes it a fitting stress test since the model must imitate the aesthetic deliberately. Willison&\#x27;s &quot;pelican riding a bicycle&quot; prompt has long served as his informal benchmark for AI image generation, so its appearance in the output was a notable coincidence.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/openai/gpt-6.3-astra">GPT - 6 . 3 Astra - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://kie.ai/gpt-6-3-astra">GPT - 6 . 3 Astra API: 1.05M-Context Reasoning Model | Kie.ai</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#generative-video`, `#3D-modeling`, `#model-capabilities`

---

<a id="item-3"></a>
## [F1 CFD enters GPU era with 125 kW power cap for 2028](https://news.google.com/rss/articles/CBMisAJBVV95cUxPc1NVSTBXdTRMMVRyTjNPQllNSWpuLU5nSUhzaWdTYUpCcEVFa0RkUUhNaG5ZREVBRlh5dXppZUFNXzhwSkJlbExXY3lKTWlld0EyX0dfZ0FYZmptc3VVN0cteW1LcXFpb1JwbjZwQmJLUlEwWmxvUUJBd3YxTTV4bGV2QnNvcE9NRVVSdHpnSTFyejFpN25GbFBhQWhITEZvUF9BSGFaeHlnZkU1cHB6Qm50SG5rMGxfWjFlRzhPMk04Rk90WGc0NG9yYk9BdmxRb2dYRXd3aE9NdkhsRXlORnowbGhlM0Q2dnRNRkd4TExJdHpQdWVyRF9sTy0yem9ZNGZ3TTdSdWRNVnFqaUxwcDB1NmptTlRvVGpaX2xtdnFiRUZPWlV0dVlCV0VhOFcx?oc=5) ⭐️ 6.0/10

Formula 1 will move away from CPU-only computational fluid dynamics for the 2028 regulations by introducing GPUs and machine learning, with CFD workloads subject to a 125 kW TDP limit. This turns CPU-GPU workload partitioning and power efficiency into a new engineering battleground for F1 teams, and signals broader HPC adoption of heterogeneous computing and machine learning in motorsport simulation. The 125 kW TDP cap means teams must optimize both hardware selection and software scheduling within a fixed power budget rather than simply adding more CPU cores; the headline does not specify which GPU vendors, machine learning methods, or precise CFD allocation rules will be allowed.

google\_news · Tom&\#x27;s Hardware · Dec 13, 19:22

**Background**: Computational fluid dynamics uses numerical methods to solve fluid flow equations and is central to aerodynamic development in Formula 1. Historically these simulations ran mainly on CPUs; GPUs offer massive parallel throughput, and CPU-GPU heterogeneous computing partitions workloads between the two. TDP, or thermal design power, describes the power and heat a computing system is designed to handle, so a 125 kW cap makes efficiency part of the technical regulations.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Computational_fluid_dynamics">Computational fluid dynamics - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Thermal_design_power">Thermal design power - Wikipedia</a></li>
<li><a href="https://arxiv.org/pdf/2305.18057">CPU - GPU Heterogeneous Code Acceleration of a Finite Volume...</a></li>

</ul>
</details>

**Tags**: `#Formula 1`, `#CFD`, `#GPU computing`, `#HPC`, `#machine learning`

---

<a id="item-4"></a>
## [Deleted GitHub posts suggest Baidu trained models on 6,144 banned Nvidia B300 GPUs](https://news.google.com/rss/articles/CBMiygJBVV95cUxQS2xZMTZucVlpS0ZTTmEyYUFiUk5ka3dNbTNVX2VIQWVqY2lUZ2NVVnZ0WVdsbmZ1X3l4dWJxcEhzZjRSNjZiaWh4WDNUNkVWQWVtUU1oMU9jamVobENkTDgwa01xeWFnekNiVzVwTXJlSmg2b09oeGV0YzdWNzJycjUwZkNvbmh3VlJBa0M2U1Uyb1dlcUZOM2tncmZud3hxR0FSYS1BZFFWUzZPTVZGeEE5bERLRDNPaXdMY1BBNTRmaFljLTVaSmNGNGtBLWtMb2lSeWNOYTZqRDU4bXl1UzVkWHBOaklyV1BVbDR2MkRteW83X0MxUFdNYnBFUGpvRnJJMkNwZUV5R1lWTmxfdmg4RDZ5MHVSUm9VTnowTThqTlg5SE02NlBaMFZXUEYxYjRmRmFYS2t1VWFoNmFxLVFoTV9uRjYwVkE?oc=5) ⭐️ 6.0/10

According to Tom&\#x27;s Hardware, deleted GitHub bug reports reportedly reveal that Baidu trained AI models on a covert cluster of 6,144 Nvidia B300 GPUs labeled &quot;B30Z&quot;, a naming disguise that hides the chips&\#x27; true identity. That chip count is roughly three times the ~2,048-GPU cluster DeepSeek used to train its V3 model. If verified, the report would indicate that large-scale acquisitions of top-tier Blackwell Ultra hardware have reached Chinese hyperscalers despite U.S. export controls, potentially narrowing the compute gap between Chinese and American frontier labs. It would also intensify scrutiny of Nvidia&\#x27;s supply chain and of the enforcement mechanisms meant to keep advanced AI chips out of China. The B300 is Nvidia&\#x27;s Blackwell Ultra data-center GPU, launched in September 2025 with 144GB of HBM3e memory and a 1,400W TDP, and it is subject to U.S. export restrictions to China. The evidence here is circumstantial — it rests on now-deleted GitHub bug reports and inference about a disguised cluster name rather than on confirmed documentation or vendor statements.

google\_news · Tom&\#x27;s Hardware · Dec 13, 12:05

**Background**: U.S. export controls bar Nvidia from selling its most advanced AI accelerators, including Blackwell-generation parts, to Chinese customers, on the theory that frontier compute is a strategic bottleneck for training large language models. DeepSeek&\#x27;s V3 technical report stated that its full training run required only about 2.788 million H800 GPU hours, which the company ran on a cluster of roughly 2,048 H800 GPUs — hardware that is itself a generation behind Blackwell Ultra. Analysts have estimated that well over a gigawatt of restricted Nvidia hardware, potentially equivalent to more than a million GPUs, has nonetheless reached China through smuggling and third-party routing.

<details><summary>References</summary>
<ul>
<li><a href="https://resources.nvidia.com/en-us-dgx-systems/dgx-b300-datasheet">NVIDIA DGX B300 Datasheet</a></li>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek - V 3 Technical Report</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/mass-smuggling-of-nvidia-ai-gpus-could-be-the-underlying-cause-of-jensen-huangs-departure-analysts-claim-more-than-1-5-gigawatts-of-banned-chips-tracked-to-china-despite-export-controls">Mass smuggling of up to 1.5 million Nvidia AI GPUs ... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI hardware`, `#export controls`, `#Baidu`, `#LLM training`

---

<a id="item-5"></a>
## [Goldman Sachs to Hire ~10% Fewer Junior Bankers as AI Agents Take Over Entry-Level Work](https://news.google.com/rss/articles/CBMi1AFBVV95cUxNX0ZfR2h6YXliQkFsUXpTcE9ncURIUFZwdmdWZUFaeXdzQ2pzTHZWU3RlRENrUVFDd0FQU3p1SGRTQnFLTXQxSmc5dWdfMW81YTFleF90a1h4Z1BmTTNtNVBZMy1TTUUxRjlDVktsMDZXVXJQdE9uWmQ1cF85NGJqX2FzTldkbXNPUW5JdGNIeUdyZklFVlpjOU4xT3llbFNGOU92QnE1NnppVzhOVGdiMjhUWWJERnE5OFFxZDRvZmdldGZOaGx2VHA4MldyUUNGYVlzag?oc=5) ⭐️ 6.0/10

Goldman Sachs reportedly plans to hire roughly 10% fewer junior bankers, with its president describing AI agents as the firm&\#x27;s future &quot;robots&quot; that will absorb entry-level knowledge work. The signal comes even as the bank runs one of the busiest deal years in its history, suggesting automation is decoupling headcount from workload. A ~10% cut to junior hiring at a top-tier investment bank is a high-visibility test case for whether AI agents can genuinely displace entry-level white-collar work, not just assist it. Because Goldman is a bellwether for Wall Street, the move could accelerate similar automation-driven hiring shifts across finance, consulting, and law. The framing is not pure cost-cutting: Goldman investment banking co-head Dan Dees has said the goal is to let younger bankers spend more time on &quot;meaningful&quot; work and less on menial tasks. Notably, the bank had advised on more than $1 trillion of M&amp;A by mid-June — its fastest pace on record — meaning the busiest year is also the one in which it decided it needs fewer beginners.

google\_news · 24/7 Wall St. · Dec 13, 15:48

**Background**: Junior bankers — typically analysts and associates — have long done the &quot;grunt work&quot; of investment banking: building financial models, assembling pitchbooks, pulling comparables, and running diligence checklists. AI agents are software programs that can autonomously execute multi-step tasks such as data gathering, document drafting, and analysis, which maps closely onto exactly that kind of structured, repeatable work. Banks have been adopting these tools partly to ease the brutal hours that drive young talent out of the industry.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/economics/human-assembly-line-goldman-eyes-10-cut-junior-banker-hiring-weeks-after-its-own">&quot;A Human Assembly Line&quot;: Goldman Has Bad News For... | ZeroHedge</a></li>
<li><a href="https://en.wikipedia.org/wiki/Goldman_Sachs">Goldman Sachs - Wikipedia</a></li>
<li><a href="https://www.thehrdigest.com/wall-street-banks-opt-for-greater-automation-for-grunt-work-to-retain-talent/">Wall Street banks opt for greater automation for grunt work to retain...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#labor market impact`, `#finance industry`, `#automation`, `#enterprise AI`

---

<a id="item-6"></a>
## [UK CMA Opens Antitrust Probe Into Meta&\#x27;s WhatsApp AI Restrictions](https://news.google.com/rss/articles/CBMimAFBVV95cUxPcHFJOTgzWWZCV1c1b3NCOWI0aHdqQlJWOEd1WTdEOXNpdVozdm9KZURjZTdkdk9jSzg0bnRmYTNwYS1RekdNbmlfY1FEZFRZSDRiaFVjeXJvMGRVdVNfQ2tlTFRhbzhjWTR0eWd6X1BvbVhONTMxRGVqWmFNTGZoVDZXSGFZWUQ4T1U2X09HZmQwMjJ6ZWVKTg?oc=5) ⭐️ 6.0/10

The UK Competition and Markets Authority has opened an antitrust investigation into Meta over how WhatsApp restricts rival AI agents and third-party AI assistants from operating on the messaging platform. The probe focuses on Meta&\#x27;s business platform terms, which reportedly distinguish between general-purpose AI tools and ancillary AI features, applying restrictions specifically when AI is the primary function of a service. The case tests whether a dominant messaging platform can control which AI assistants reach its users, a question that will shape how third-party AI agents access distribution channels owned by large tech companies. A ruling against Meta could force open WhatsApp to rival AI services in the UK and set a precedent for regulators scrutinising platform-AI bundling worldwide. Meta&\#x27;s terms reportedly allow ancillary AI features inside apps but restrict services whose main purpose is an AI assistant, and reports indicate Meta plans to tighten how personal assistants use WhatsApp — with at least one AI agent, Instinct, launching a standalone app ahead of those changes while remaining on WhatsApp in Europe, Brazil and Turkey. The CMA probe is at an early, investigative stage, so no findings or remedies have been announced.

google\_news · PYMNTS.com · Dec 13, 14:35

**Background**: The Competition and Markets Authority is the UK&\#x27;s principal competition regulator, a non-ministerial government department responsible for promoting competitive markets and tackling unfair behaviour. WhatsApp is one of the world&\#x27;s largest messaging services, and Meta has embedded its Meta AI assistant across WhatsApp, Messenger and Instagram, giving its own chatbot a direct path to users that outside AI developers must negotiate for. Antitrust scrutiny of AI features typically asks whether a platform&\#x27;s technical or contractual rules unfairly favour the owner&\#x27;s own AI products over rivals.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Competition_and_Markets_Authority">Competition and Markets Authority - Wikipedia</a></li>
<li><a href="https://world-today-journal.com/uk-watchdog-investigates-meta-over-alleged-restriction-of-rival-ai-agents-on-whatsapp/">UK Watchdog Investigates Meta Over Alleged Restriction of Rival AI ...</a></li>
<li><a href="https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/">AI agent Instinct rolls out its own app ahead of WhatsApp removal</a></li>

</ul>
</details>

**Tags**: `#Meta`, `#WhatsApp`, `#antitrust`, `#AI regulation`, `#UK CMA`

---