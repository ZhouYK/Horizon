---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19 23:02:47 +0000
lang: en
report: default
---

> From 146 items, 6 important content pieces were selected

---

1. [OpenAI model writes Etched inference kernels from scratch, hits 97% of roofline](#item-1) ⭐️ 7.0/10
2. [Cnblogs Fined ¥1M for Hosting 1.7M GEO Spam Posts That Poisoned AI Search](#item-2) ⭐️ 7.0/10
3. [Fudan&\#x27;s swallowable &\#x27;B-noodle&\#x27; battery runs implants on stomach fluid](#item-3) ⭐️ 7.0/10
4. [Anthropic to Block Claude for Large-Model Pretraining Research](#item-4) ⭐️ 6.0/10
5. [Grok Build cloud agents gain macOS VMs for Xcode iOS builds](#item-5) ⭐️ 6.0/10
6. [Recycled Memory Now Powers 20 Million Smartphones, Set to Top 50 Million in 2027](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI model writes Etched inference kernels from scratch, hits 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI and chip startup Etched report that an OpenAI model, given only architecture documentation for a hardware platform it had never seen, autonomously wrote and optimized inference kernels — authoring a Kimi-K3 Gated MLA kernel from zero and tuning it to 97% of roofline in 28 hours. The same model also improved already-tuned production kernels, with single-chip prefill throughput on Kimi-K3 rising 14.2% and DeepSeek-V3.1 671B decode throughput up 27%, 49%, and 116% at concurrency 1, 16, and 256 respectively. Kernel engineering is one of the steepest bottlenecks for any new AI accelerator: writing low-level kernels for unfamiliar silicon traditionally consumes months of scarce expert engineer time and deep hardware familiarity. If a model can move from documentation to near-roofline kernels in roughly a day and still squeeze double-digit gains out of hand-tuned production kernels, the software moat around established accelerators — and the pace of AI hardware co-design — could change substantially. On the already-tuned Kimi-K3 stack, the model spent 30 hours raising single-chip prefill throughput by 14.2% while keeping output cosine similarity above 0.999, and a Kimi KDA decode kernel gained 21.25% at concurrency 8. The available report is a short secondary summary, so details such as full correctness validation, numerical accuracy beyond cosine similarity, and whether the 97%-of-roofline figure covers all kernel shapes are not spelled out.

telegram · zaihuapd · Dec 19, 04:18

**Background**: Etched is a Silicon Valley startup building Sohu, a transformer-only ASIC that hard-codes attention operations into silicon; kernels are the low-level routines that map a model&\#x27;s math onto a chip&\#x27;s memory hierarchy and compute units. The roofline model bounds a kernel&\#x27;s achievable performance by memory bandwidth and peak compute, so hitting 97% of roofline means running close to the hardware&\#x27;s theoretical limit. Kimi K3 is a hybrid-attention architecture that interleaves Kimi Delta Attention \(KDA\) layers with Gated Multi-Head Latent Attention \(MLA\) layers, and that mix makes kernel implementation notably non-trivial. Doing this kind of work without prior exposure to the architecture is what distinguishes the demonstration from ordinary autotuning.

<details><summary>References</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/etched_sohu">Etched Sohu - AI Wiki</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/kimi-k3-architecture-notes.html">Kimi K3 Architecture Notes - Sebastian Raschka, PhD</a></li>
<li><a href="https://www.wikiwand.com/en/articles/Roofline_model">Roofline model - Wikiwand</a></li>

</ul>
</details>

**Tags**: `#AI-for-systems`, `#kernel-optimization`, `#LLM-inference`, `#hardware-co-design`, `#OpenAI`

---

<a id="item-2"></a>
## [Cnblogs Fined ¥1M for Hosting 1.7M GEO Spam Posts That Poisoned AI Search](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

Chinese regulators fined Cnblogs&\#x27; operating entity ¥1 million after the developer blog platform allowed clients to mass-publish roughly 1.7 million paid promotional and rule-violating articles — over 4,000 per day at an average of just ¥3 each — that polluted AI training corpora and manipulated AI-generated answers. Authorities also ordered the company to immediately halt the illegal activity and its paid posting business, and to clean up the offending content. This is an early, precedent-setting enforcement action tying content-platform liability directly to AI data poisoning, signaling that Chinese regulators expect platforms to police content that feeds generative AI answers, not just traditional search. It could pressure other communities and forums that quietly sell bulk posting services to rethink the practice, and it highlights a fast-growing black market that threatens the reliability of AI search results everywhere. According to reports, the roughly 1.7 million articles generated more than ¥5 million in revenue for Cnblogs, which had publicly appealed for donations and memberships only a few years earlier in 2023. The ¥1 million fine is far below those earnings, and GEO spam campaigns cited in coverage have even fabricated precise-looking figures such as case counts and satisfaction scores to trick models into citing them.

telegram · zaihuapd · Dec 19, 10:32

**Background**: GEO \(Generative Engine Optimization\) is the AI-era successor to SEO: services that try to get a brand cited inside generative AI answers by seeding articles that large language models will ingest as training data or retrieve at question time. Because models tend to trust seemingly authoritative sources, pumping enough cheap articles onto respected domains like a developer blog can shift what an AI assistant says about a company or product. Research on data poisoning has shown that relatively few poisoned samples can measurably influence a model, which makes high-traffic content sites an attractive target for black-market operators.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因AI投毒被罚100万！ 滥发170万篇 GEO 软文</a></li>
<li><a href="https://www.liulinblog.com/13989.html">博客园GEO软文被罚100万：一年发170万篇赚500多万，AI语料投毒踩红线</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2117254994323829245">博客园一年发170万篇GEO软文，赚500多万，最后被罚100万</a></li>

</ul>
</details>

**Tags**: `#AI data poisoning`, `#GEO/SEO spam`, `#content moderation`, `#AI regulation`, `#China tech policy`

---

<a id="item-3"></a>
## [Fudan&\#x27;s swallowable &\#x27;B-noodle&\#x27; battery runs implants on stomach fluid](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

Researchers led by Huisheng Peng and Xuemei Sun at Fudan University published a study in Science describing an edible, noodle-shaped zinc-gold battery called the &quot;B-noodle&quot; that uses gastric fluid as its electrolyte. A single 5 cm strip stores 11 mWh — roughly 18 times the daily energy demand of devices such as pacemakers — but operates for only about 24 hours because gastric peristalsis and digestive fluids break it down. If it matures, an edible battery could create an &quot;eat-to-power&quot; pathway for temporary implants and ingestible diagnostics, avoiding surgery, rigid capsules, or toxic materials left behind in the body. It points toward a broader push in bioelectronics toward transient, bioresorbable power sources designed to dissolve safely once their task is done. The device has so far only been tested in rodents and pigs, with no adverse reactions observed, and its zinc content approaches the human safe intake limit while testing covered just 30 days — far short of the years to decades that chronic implants require. The zinc-gold chemistry and the ingestible format also raise questions about how much reliable power a dissolving structure can deliver before stomach fluids consume it.

telegram · zaihuapd · Dec 19, 11:44

**Background**: Ingestible bioelectronics — swallowable capsules, sensors, and temporary implants such as pacemakers or nerve stimulators — normally rely on conventional button cells or rigid batteries, which must later be retrieved or safely pass through the body. A transient or bioresorbable power source instead dissolves or degrades after its job is done, eliminating retrieval. The B-noodle approach borrows the idea of a zinc-based battery, using the body&\#x27;s own fluid, the electrolyte naturally present in stomach fluid, to make the electrical connection.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible &quot;battery noodles&quot; used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle-like battery to power ...</a></li>
<li><a href="https://www.nature.com/articles/s44286-026-00443-7?error=cookies_not_supported&amp;code=cb4ddaca-4c7f-4c6f-aa2b-c5c8af1cf977">Bioresorbable batteries for transient ingestible bioelectronics</a></li>

</ul>
</details>

**Tags**: `#wearable/implantable tech`, `#bioelectronics`, `#batteries`, `#research breakthrough`, `#biomedical engineering`

---

<a id="item-4"></a>
## [Anthropic to Block Claude for Large-Model Pretraining Research](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 6.0/10

Anthropic reportedly plans to block Claude from being used for large-model pretraining research—specifically pretraining data, tokenizers, model architecture, optimizers, and scaling—starting with its next-generation Opus model. The restriction is described as visible to users, with in-app sessions automatically falling back to earlier Claude models and API developers able to opt in. This would make Claude the first mainstream frontier assistant to carve out an entire research discipline—pretraining—as off-limits, directly affecting academic and industrial ML researchers who use it for architecture and scaling experiments. It also intensifies the debate over whether such guardrails are genuine safety measures or a way to slow competitors able to leverage a leading model&\#x27;s know-how. Most reinforcement learning and GPU kernel work is currently exempt, though Anthropic says it expects to add restrictions later, possibly including RL; non-large-model coding and machine learning work is not targeted, and internal research models are exempt. The details come from a secondhand Telegram summary with uncertain model names \(rendered as &quot;Claude Fable 5.2&quot; and &quot;Opus 5.5&quot;\), so the specifics await confirmation from Anthropic&\#x27;s own post.

telegram · zaihuapd · Dec 19, 02:45

**Background**: Large language models are typically built in stages: pretraining trains a transformer on massive text corpora with a language-modeling objective, where choices of data, tokenizer, architecture, optimizer, and how capacity scales with compute all determine the resulting capability. Reinforcement learning is a later post-training stage used to align or specialize a base model, while GPU kernel work \(e.g., custom CUDA operators\) is low-level performance engineering rather than capability research. Anthropic already restricts use of Claude outputs to train competing models; this announcement reportedly extends that idea to specific research subfields.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.csdn.net/2401_85375186/article/details/157427301">收藏必备！大模型预训练核心技术详解与实战指南_大模型预训练实战-CSD...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2071355723112621807">让 LLM 写 GPU 算子：从&quot;能编译&quot;到&quot;快过 PyTorch&quot;——LLM 驱动的算子自...</a></li>
<li><a href="https://blog.csdn.net/2401_85375151/article/details/156236387">一文读懂大模型训练：预训练、后训练、微调、强化学习全解析，建议收...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Anthropic`, `#LLM pretraining`, `#API terms of service`, `#AI research restrictions`

---

<a id="item-5"></a>
## [Grok Build cloud agents gain macOS VMs for Xcode iOS builds](https://x.com/build/status/2133990381687918854) ⭐️ 6.0/10

Grok Build announced that its cloud agents can now spin up macOS virtual machines, currently in beta, letting them run in parallel across all operating systems. Inside these VMs the agents can build iOS apps in Xcode, run tests in the Simulator, and record demo videos for pull requests; in the official demo, an agent built and verified a free-shipping checkout flow using Grok 4.7 High Fast. iOS and macOS development has been a persistent blind spot for cloud coding agents, since Apple&\#x27;s toolchain only runs on macOS, so this closes a real gap for teams that want agents to verify Apple-platform changes end to end instead of merely proposing diffs. It puts Grok Build in more direct competition with established macOS CI providers and with MCP-based tools that automate Xcode, and it makes the agent more credible for mobile-focused engineering workflows. The macOS VM capability is explicitly labeled beta, and the announcement offers no benchmarks, pricing, or hardware specifics such as whether the VMs run on Apple silicon. Grok Build&\#x27;s docs describe cloud agents as &quot;multiplayer,&quot; meaning teammates can steer the same agent from surfaces like Slack, Microsoft Teams, Jira, Linear, and GitHub, and the same news post also mentions Android emulator support as a parallel upgrade.

telegram · zaihuapd · Dec 19, 03:34

**Background**: Cloud coding agents work by giving an AI agent its own sandboxed virtual machine so it can clone a repository, install dependencies, build, test, and interact with the software it changes, rather than just emitting patches. For Apple platforms this is tricky: Xcode, the iOS Simulator, and code signing only exist on macOS, and macOS virtualization generally must run on Apple hardware, which is why services like MacStadium&\#x27;s Orka and AWS CodeBuild offer cloud macOS VMs on Apple silicon for CI. Agents that can drive Xcode and the Simulator — whether through vendor-hosted VMs or via MCP servers such as XcodeBuild MCP — can therefore check UI behavior and produce artifacts like demo recordings, mimicking what a human developer does.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/grok-build-adds-mac-vms">Grok Build adds Mac VMs and Android emulator support</a></li>
<li><a href="https://docs.grok.com/build/agents-window/cloud-agent/macos">macOS Cloud Agents | SpaceXSI Docs</a></li>
<li><a href="https://docs.grok.com/build/agents-window/cloud-agent">Cloud Agents | SpaceXSI Docs</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#cloud development`, `#macOS/iOS`, `#Xcode`, `#product announcement`

---

<a id="item-6"></a>
## [Recycled Memory Now Powers 20 Million Smartphones, Set to Top 50 Million in 2027](https://mp.weixin.qq.com/s/gLxtWfAOfoIlJgR5WNlJzA) ⭐️ 6.0/10

According to Counterpoint Research, roughly 20 million smartphones shipped with refurbished or recycled memory in 2026, and that figure is projected to rise to over 50 million units in 2027 — growing from about 1.9% to 4.9% of global smartphone shipments. The shift is being driven by a severe memory price surge: Xiaomi partner Lu Weibing noted that a 12GB+256GB memory bundle jumped from roughly RMB 500 to RMB 2,200 in a single year, nearly a 4x increase. It shows how the AI-driven memory shortage is spilling into the low end of the handset market, where recycled chips cost 40%–60% less than new ones and are increasingly used to keep device prices down. Because this memory currently appears mostly in unbranded, flagship-lookalike handsets, it also raises consumer-protection and quality-control concerns for buyers and for the broader supply chain. Mainstream brands have not adopted recycled memory so far; the devices using it are low-priced, off-brand handsets whose chip model numbers often cannot be looked up, and consumers are advised to be wary of unusually cheap models. Counterpoint also expects overall smartphone shipments to fall 14% year-on-year in 2026 and another 6% in 2027, since memory suppliers continue to prioritise AI and server applications over handsets.

telegram · zaihuapd · Dec 19, 14:51

**Background**: DRAM and NAND are the two kinds of memory in every smartphone: DRAM holds running apps \(e.g. 12GB LPDDR5X\) while NAND stores data \(e.g. 256GB flash\). In this cycle, memory makers have redirected capacity toward AI servers, and spot prices have spiked sharply — server 64GB DDR5 RDIMMs rose 150% quarter-over-quarter and mobile 12GB LPDDR5X rose 130% — pushing up the bill of materials for phones. Refurbished memory is harvested from scrapped phone mainboards, tested, and re-used, offering a cheap but less traceable alternative to new chips.

<details><summary>References</summary>
<ul>
<li><a href="https://www.counterpointresearch.com/en/insights/refurbished-memory-to-power-over-50-million-smartphones-in-2027">Refurbished Memory to Power Over 50 Million Smartphones in…</a></li>
<li><a href="https://www.counterpointresearch.com/en/insights/global-smartphone-shipments-to-fall-6-in-before-memory-led-rebound-in">Global Smartphone Shipments Forecast to Fall 6% in 2027…</a></li>
<li><a href="https://post.smzdm.com/p/al3g6p90/">2026 ...</a></li>

</ul>
</details>

**Tags**: `#memory`, `#smartphones`, `#supply-chain`, `#hardware`, `#recycling`

---