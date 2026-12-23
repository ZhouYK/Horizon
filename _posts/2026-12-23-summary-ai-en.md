---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23 23:03:43 +0000
lang: en
report: ai
---

> From 176 items, 10 important content pieces were selected

---

1. [Claude Writes Nearly 100% of Merged Code at Anthropic, Says Claude Code Creator](#item-1) ⭐️ 8.0/10
2. [World Labs Releases Martel: Single-Photo, Editable 3D World Model](#item-2) ⭐️ 8.0/10
3. [Google Open-Sources GNM Parametric Human Model Ecosystem Under Apache 2.0](#item-3) ⭐️ 8.0/10
4. [Alloyed Electrodes Stabilize High-Resistance Memristors for Low-Energy AI Hardware](#item-4) ⭐️ 7.0/10
5. [India&\#x27;s CCI Probes Meta Over WhatsApp Ban on Third-Party AI Agents](#item-5) ⭐️ 7.0/10
6. [AI-Designed Parkinson&\#x27;s Stem Cell Therapy Cleared for Human Trials](#item-6) ⭐️ 7.0/10
7. [Trump Creates &\#x27;Super Intelligence Force&\#x27; AI Task Force](#item-7) ⭐️ 6.0/10
8. [Nature Paper Proposes Engineering Process Plants as Code for the Agentic AI Era](#item-8) ⭐️ 6.0/10
9. [China Warns of Countermeasures Against New U.S. AI Export Controls](#item-9) ⭐️ 6.0/10
10. [The Centaur Is Not Dying—It Is Stratifying](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Claude Writes Nearly 100% of Merged Code at Anthropic, Says Claude Code Creator](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

In a December 21 post titled &quot;We are entering the software singularity,&quot; Claude Code creator Boris Cherny wrote that when Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic, that figure passed 80% roughly fifteen months later, and today it is nearly 100% — with Cherny adding he hasn&\#x27;t written a line by hand in over a year. He also said the Claude Code team has given up on long-term roadmapping, because roadmaps that once took 4-6 months to complete then took 2-3 months, then one month, so the team now focuses instead on improving its process for iterating and deciding what to build next. The claim comes from the person who built Anthropic&\#x27;s flagship coding agent, and it directly challenges standard assumptions about engineering productivity, planning horizons, and how much human review capacity remains in the loop when code generation outpaces deliberation. If the pattern generalizes, roadmap-driven software organizations may need to restructure around process and iteration speed rather than fixed multi-month plans. The figures are self-reported by an Anthropic insider and refer specifically to code merged inside Anthropic, not to the broader industry, and &quot;merged&quot; still implies passing the company&\#x27;s review and CI processes. Cherny&\#x27;s &quot;software singularity&quot; is deliberately narrower than the Kurzweil-style technological singularity: it is described as the point at which software becomes faster to build than to plan, requiring only machines that can turn an idea into working software faster than humans can decide what comes next, not machines smarter than humans.

rss · Simon Willison · Dec 23, 10:29

**Background**: Claude Code is Anthropic&\#x27;s agentic coding tool for the terminal and IDE, which reads a codebase, edits files, runs commands, and completes multi-step development tasks; it launched in February 2025. The term &quot;singularity&quot; usually refers to the technological singularity popularized by figures such as Ray Kurzweil, the hypothetical point where AI surpasses human intelligence. Cherny is reusing the word for a narrower, more immediate phenomenon in software engineering, where AI-generated code volume starts to compress planning cycles and strain human review, a bottleneck observers have already flagged as AI writes code faster than reviewers can keep up.

<details><summary>References</summary>
<ul>
<li><a href="https://borischerny.com/ai/2026/12/21/software-singularity.html">We are entering the software singularity</a></li>
<li><a href="https://code.claude.com/">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://en.wikipedia.org/wiki/Technological_singularity">Technological singularity - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI coding`, `#Claude Code`, `#Anthropic`, `#AI agents`, `#software engineering`

---

<a id="item-2"></a>
## [World Labs Releases Martel: Single-Photo, Editable 3D World Model](https://www.aibase.com/news/33063) ⭐️ 8.0/10

Fei-Fei Li&\#x27;s World Labs released Martel, a generative 3D world model that turns a single ordinary photo into an editable 10x10-meter 3D scene in roughly one minute, with no coding or manual modeling required. It uses voxel representations and three sets of diffusion Transformers totaling about 14 billion parameters, and supports scene edits such as dragging a stone tower away while the model automatically fills the vacated pit. Martel pushes the hot spatial-intelligence and 3D world-model race forward by making editable, persistent 3D scene creation fast enough to feel like a routine creative tool rather than a research demo. If the one-minute turnaround and editability hold up on more than cherry-picked photos, it could reshape workflows for game level design, film and AR/VR previsualization, and robotics simulation, where teams currently rely on slow manual modeling or multi-view capture and stitching. According to World Labs, Martel generates persistent 3D worlds from a single image and represents them as 3D Gaussian splats or textured meshes, guaranteeing persistence because every subsequent view is rendered from the same world; it also builds on the company&\#x27;s Atlas model, combining view generation with explicit 3D generation in a single multimodal world model rather than relying solely on multi-view stitching. The 10x10-meter scale, ~14B-parameter configuration, and one-minute claim come from a brief aggregator-style write-up, and no benchmark numbers or primary technical documentation have been published to substantiate quality claims.

aibase · AIbase · Dec 23, 15:01

**Background**: World Labs is the spatial-intelligence startup founded by Stanford professor Fei-Fei Li, and it has shipped two related systems: Atlas, an autoregressive diffusion model that unifies generation and reconstruction through view synthesis, and now Martel, which produces explicit persistent 3D scenes. A diffusion Transformer applies the diffusion generative approach to Transformer backbones, while voxels are a 3D analogue of pixels — a regular grid of volume cells that makes scenes straightforward to store and edit. A 10x10-meter scene is roughly room-sized, making single-image generation relevant to interior and level design rather than just isolated objects.

<details><summary>References</summary>
<ul>
<li><a href="https://worldlabs.ai/blog/martel">Martel: A Persistent 3D World Generator | World Labs</a></li>
<li><a href="https://worldlabs.ai/atlas">Atlas | World Labs</a></li>
<li><a href="https://www.youtube.com/watch?v=kAufkn7WNmw">Martel: A Persistent 3 D World Generator - YouTube</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#world models`, `#diffusion transformers`, `#spatial intelligence`, `#World Labs`

---

<a id="item-3"></a>
## [Google Open-Sources GNM Parametric Human Model Ecosystem Under Apache 2.0](https://www.aibase.com/news/33061) ⭐️ 8.0/10

Google has published the GNM \(Generative aNthropometric Model\) ecosystem on GitHub under the Apache 2.0 license, with the repository already at roughly 8.3K stars and 751 forks. The current release ships GNM Head, a high-fidelity statistical 3D head model, together with GNM Prediction, an open-source inference and fitting suite that converts unconstrained RGB images and monocular video into expressive 3D head meshes. The dominant prior art for parametric human bodies, the SMPL/SMPL-X family, carries restrictive commercial licensing, so a permissively licensed alternative from Google removes a major legal friction point for game studios, film and TV pipelines, XR interaction teams, and generative AI developers building digital humans. The rapid star and fork growth suggests strong community appetite for an Apache 2.0 human-model foundation that can be shipped in commercial products without bespoke license negotiation. The published roadmap describes a family of statistical human models plus a perception and analysis stack, but the open-source drop currently centers on the head model and monocular fitting rather than a finished full-body model, so full-body support should be treated as forthcoming. The repo notes the license is suitable for both non-commercial and commercial use, and the Prediction component is explicitly designed to generalize across ages, ethnicities, facial geometries, lighting conditions, and expressive performances; the source write-up gives no architectural details, benchmarks, or quantitative evaluations, and references a technology release dated July 2026.

aibase · AIbase · Dec 23, 12:01

**Background**: Parametric human models are statistical 3D body or head models that map compact parameters such as identity shape, expression, and pose onto mesh vertices, letting pipelines generate and animate realistic humans without scanning a real person each time. SMPL and its successor SMPL-X have become the de facto standard for representing 3D human bodies in research and production, but their license terms restrict commercial use. Google&\#x27;s GNM is positioned as an anatomically grounded alternative released under Apache 2.0, aimed at applications such as games, film, XR avatars, and generative AI pipelines that need to reconstruct and drive digital humans from ordinary single images or video.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/GNM">GitHub - google/GNM: An open ecosystem of parametric human ...</a></li>
<li><a href="https://google.github.io/GNM/prediction/">GNM Head Prediction | GNM Ecosystem - google.github.io</a></li>
<li><a href="https://google.github.io/GNM/">GNM — The blueprint of digital humans</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#digital-human`, `#3D-reconstruction`, `#generative-AI`, `#licensing`

---

<a id="item-4"></a>
## [Alloyed Electrodes Stabilize High-Resistance Memristors for Low-Energy AI Hardware](https://news.google.com/rss/articles/CBMiX0FVX3lxTE40Wk5mejNuWklJWVFVMmE4cWJzQmNTMkVTZGR3UlhXRFFYSGR4VnAxWkxoUVllR2dpZ1FhQ19JdlhGQWd5WDE5MktVblU3c2hWWWc1YTlZTHItTXNjVTY0?oc=5) ⭐️ 7.0/10

Nature reports a device-level study in which alloyed electrodes are used to stabilize the high-resistance state of memristors, a long-standing weak point in resistive switching memory. The work is framed as a route toward low-energy artificial intelligence hardware built on such devices. Stability of the high-resistance state — and the retention and variability problems that come with it — is one of the main obstacles keeping memristors out of practical neuromorphic chips, so a materials-level fix could make analog in-memory computing for AI more viable. If the approach generalizes, it would affect developers of energy-efficient AI accelerators and edge inference hardware. In oxide-type memristors the resistance state is set by oxygen-vacancy drift that forms and ruptures a conductive filament, and the high-resistance state is typically the one that degrades as the filament slowly re-forms or dissolves. The accessible report gives only the headline, so alloy composition, endurance and retention numbers, switching uniformity, and array-level demonstrations still need to be verified in the full text.

google\_news · Nature · Dec 23, 10:37

**Background**: A memristor is a two-terminal device whose resistance can be reversibly switched between a high-resistance \(OFF\) and a low-resistance \(ON\) state by applying electric fields, and it retains that state after power is removed. In oxide memristors, the switching comes from oxygen vacancies drifting to build or break a nanoscale conductive filament between the electrodes, which is why electrode materials strongly influence reliability. Because a memristor&\#x27;s conductance can act like a synaptic weight, these devices are widely studied as artificial synapses for neuromorphic computing, where weights are stored and multiplied in place rather than shuttled between memory and processor. Their practical adoption has been held back by device-to-device variability, endurance, and loss of the high-resistance state over time.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Memristor">Memristor - Wikipedia</a></li>
<li><a href="https://www.researchgate.net/publication/342021814_Memristors_with_alloyed_electrodes">Memristors with alloyed electrodes | Request PDF</a></li>
<li><a href="https://link.springer.com/article/10.1007/s40820-025-01705-4">Low -Power Memristor for Neuromorphic Computing : From Materials...</a></li>

</ul>
</details>

**Tags**: `#memristors`, `#neuromorphic computing`, `#AI hardware`, `#low-energy computing`, `#materials science`

---

<a id="item-5"></a>
## [India&\#x27;s CCI Probes Meta Over WhatsApp Ban on Third-Party AI Agents](https://www.aibase.com/news/33073) ⭐️ 7.0/10

Reuters reported that the Competition Commission of India \(CCI\) is examining whether Meta abused its dominant market position by blocking third-party AI agents from offering services through WhatsApp. The complainant, Together We Fight Society, has submitted confidential documents asking the regulator for a temporary order lifting the ban while the investigation proceeds. The case tests whether a messaging platform with roughly 500 million Indian users can shut out rival AI assistants and then launch its own, a gatekeeping pattern regulators are increasingly scrutinizing. A ruling against Meta would set a precedent for how platform owners in India and elsewhere must treat third-party AI agents on their infrastructure. The controversy centres on Meta&\#x27;s December 14 blocking of third-party AI assistants in multiple markets, followed two days later by the Indian launch of its own agent Muse on iOS and WhatsApp for users aged 18 and over, with Android promised later. WhatsApp is Meta&\#x27;s largest market in India with more than 500 million users, and the complainant&\#x27;s request for an interim order is contained in a confidential filing.

aibase · AIbase · Dec 23, 18:01

**Background**: WhatsApp offers a Business API through which third parties can build messaging services, and its terms bar general-purpose AI providers from that access — a restriction now under investigation by the Common Market for Eastern and Southern Africa \(COMESA\). Italy&\#x27;s antitrust authority has separately opened a probe into Meta AI&\#x27;s integration into WhatsApp, and the CCI itself found in a November 2024 order that WhatsApp abused its dominance through a 2021 privacy policy. Meta AI, the company&\#x27;s assistant, had more than 400 million monthly users by late 2024, making the bundling of a first-party assistant with a dominant messaging app a live competition question.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/">Meta brings Muse to India after forcing Instinct off WhatsApp</a></li>
<li><a href="https://about.fb.com/news/2026/12/muse-is-now-available-in-india-the-worlds-first-personal-ai-agent-built-for-everyone/">Muse Is Now Available in India: The World’s First Personal AI ...</a></li>
<li><a href="https://www.linkedin.com/posts/onyeka-aralu-830878104_comesa-whatsapp-business-and-antitrust-activity-7437081646098649088-D3-1">COMESA Investigates WhatsApp Business Terms | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#antitrust`, `#Meta`, `#WhatsApp`, `#AI agents`, `#India regulation`

---

<a id="item-6"></a>
## [AI-Designed Parkinson&\#x27;s Stem Cell Therapy Cleared for Human Trials](https://www.aibase.com/news/33064) ⭐️ 7.0/10

An AI-designed stem cell therapy for Parkinson&\#x27;s disease has reportedly been approved to begin human trials after the system screened roughly 40 billion candidate variations in cell differentiation. According to the report, the AI narrowed this enormous combinatorial space down to a selected candidate that is now moving into clinical evaluation. If confirmed, this would be a notable milestone for AI-driven drug and cell therapy discovery, showing that machine learning can optimize multi-dimensional differentiation protocols that are impractical to explore by traditional trial-and-error experimentation. Success would also strengthen the broader push toward off-the-shelf dopaminergic neuron replacement therapies for Parkinson&\#x27;s, a field that has struggled with inconsistent graft outcomes for decades. The report originates from an aggregator \(aibase.com\) and provides no supporting detail — no named developer, institution, regulatory body, protocol design, or trial phase — so the 40-billion figure and the approval status should be treated with caution until corroborated by primary sources. For context, the therapy concerns generating midbrain dopaminergic neurons, typically via floor-plate-based differentiation of embryonic or induced pluripotent stem cells, where small changes in timing and signaling factors strongly affect graft efficacy.

aibase · AIbase · Dec 23, 15:01

**Background**: Parkinson&\#x27;s disease is characterized by the progressive loss of dopaminergic neurons in the midbrain, which has made dopamine cell replacement one of the oldest and most pursued regenerative strategies for the disease, spanning more than three decades of research from fetal tissue grafts to stem-cell-derived neurons. Turning stem cells into the right kind of midbrain dopaminergic neuron requires tuning many culture conditions — timings, growth factors, and signaling cues — and the outcome is sensitive to small perturbations, which is why protocols have historically been developed through slow, manual trial and error. AI and machine learning are increasingly applied to this problem, analyzing high-dimensional profiling data from differentiating cells to predict and optimize protocols in a data-driven rather than empirical way.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Stem-cell_therapy">Stem - cell therapy - Wikipedia</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC5345652/">Replacing Dopamine Neurons in Parkinson ’ s Disease : How did it...</a></li>
<li><a href="https://www.wjgnet.com/1948-0210/full/v18/i9/118676.htm">Integration of stem cell therapy and artificial intelligence ...</a></li>

</ul>
</details>

**Tags**: `#AI drug discovery`, `#stem cell therapy`, `#Parkinson&\#x27;s disease`, `#clinical trials`, `#biotech`

---

<a id="item-7"></a>
## [Trump Creates &\#x27;Super Intelligence Force&\#x27; AI Task Force](https://news.google.com/rss/articles/CBMitAFBVV95cUxPM3dJODJ0VnUzb3h1TEFnMjNya292VzlNODgyUzZHYkR1eVJ1VE9QdHRmM1A5VGhNcjR4ZUw5bnBCQzdOaXRfd0FEbEYwNVJmU2NlbjRFVnVLZGJQYkpVRUYxSENsT0lKQVhtMUZ1TkVhaWI5MXRSSmFSQTM5dFo4NDdYaFVtb0V2X3QtcmxwaXhTaUtRT2pXUVRaZUI0a0xObnhmdlB5Q0hNTVViMDEzWWJBSEfSAboBQVVfeXFMTWNUMjlJXzBRWF9MbENnMkFVWVV2dS1ld2Y4ZV9hXzRCTFNaM0Zhdk5uZWt3ekMxMDZpTTdMazl6WEF6LW1IYzhDLTU5MkJWX29GRHVqS0xYVlhjTmFrVE9JYmx1OFBrUlBnVW1TS3UtMk1GLU9mY1c1NnlnZHRNLUhNUVdobzNBckRLVTF0ZHlBdk9LVmJXWUY4Y1BaUWpTb3B1OGNQdlRJb2ZhMGlyaXc0YkVGSlduaDN3?oc=5) ⭐️ 6.0/10

President Donald Trump formally announced the creation of a federal artificial intelligence task force branded the &\#x27;Super Intelligence Force,&\#x27; which he said will work to promote American AI dominance while protecting American lives and interests. Jay Clayton, a former SEC chairman, has been tapped to lead the new body, which is intended to coordinate federal action and engage outside stakeholders. The move signals that the White House intends to centralize AI policy coordination under a single branded task force rather than leaving it spread across existing agency efforts, which could reshape how federal agencies procure, regulate and deploy AI. It also sets the tone for how the US balances AI dominance against safety and security concerns, affecting AI companies, federal contractors and state-level regulators. The announcement was made as part of a broader push in which the administration is rebranding artificial intelligence as &\#x27;super intelligence&\#x27; and issuing AI-related executive actions, including a December 2025 presidential action aimed at eliminating state-law obstacles to a national AI policy framework. So far the coverage is thin on concrete deliverables: the mandate as described centers on coordination and external stakeholder engagement rather than new regulatory authority or funding.

google\_news · ABC News - Breaking News, Latest News and Videos · Dec 23, 16:48

**Background**: Federal AI governance in the United States is already fragmented: laws such as the AI in Government Act of 2020 and the Advancing American AI Act, along with executive orders and guidance, direct agency AI efforts, and the Government Accountability Office has identified around 10 executive-branch oversight groups with a role in federal AI use. A new branded task force sits on top of that existing machinery, so its practical power depends on whether it can set priorities, budgets or rules that outrank those bodies. The naming choice — &\#x27;super intelligence&\#x27; rather than &\#x27;artificial intelligence&\#x27; — echoes language usually used for hypothetical future AI systems far exceeding human capability, adding to the uncertainty about what the task force is actually meant to pursue.

<details><summary>References</summary>
<ul>
<li><a href="https://abc7news.com/story/president-donald-trump-announces-creation-super-intelligence-force-ai-task/19907473/">President Donald Trump announces creation of &#x27; Super Intelligence ...</a></li>
<li><a href="https://builtin.com/articles/trump-super-intelligence-force">Everything We Know About Trump ’s Super Intelligence Force | Built In</a></li>
<li><a href="https://www.gao.gov/products/gao-25-107933">Artificial Intelligence: Federal Efforts Guided by ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#government`, `#AI governance`, `#United States`, `#news`

---

<a id="item-8"></a>
## [Nature Paper Proposes Engineering Process Plants as Code for the Agentic AI Era](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1UY1VMdElORS1aMW8tU1JFYTBXV2M4MU1qZWFKUENPMHkyMTNxd0VERU84cGcyMEIyRzRnZkZrNlk0blVIZFpNNXZTQWZFSmFBSFJCdlNPcXlSX0hJOVJB?oc=5) ⭐️ 6.0/10

A Nature article titled &quot;Engineering process plants as code in the age of agentic artificial intelligence&quot; argues that chemical and industrial process plants should be represented as code artifacts, with agentic AI serving as the engineering orchestrator that works over those representations. The framing is outlined in stages covering why plant engineering needs a new paradigm, how process plants can be encoded as code, and how agentic AI acts as the orchestrator on top of them. If process plants can be treated as versioned, machine-readable code, engineering, review, and change management for large industrial facilities could become as auditable and collaborative as software development, opening a path for AI agents to participate in design and operations. That would touch chemical engineering, industrial automation, and the broader ecosystem of infrastructure-as-code tooling now being extended from IT into physical industry. The paper&\#x27;s argument is structured as &quot;why plant engineering needs a new paradigm,&quot; &quot;engineering process plants as code,&quot; and &quot;agentic AI as engineering orchestrator,&quot; pointing to a model where plant definitions live as plain files that tools check and that both engineers and AI agents edit. A closely related community effort, ChemE-as-Code, already describes chemical plants as plain files in git with a &quot;Process Atlas&quot; of chemical processes, while vendors such as Siemens have introduced orchestrator-style AI agent architectures for industrial automation.

google\_news · Nature · Dec 23, 11:22

**Background**: Infrastructure as code \(IaC\) is a widely used DevOps practice in which computing infrastructure — networks, virtual machines, load balancers — is defined in configuration files kept under version control, so changes can be reviewed, diffed, and reproduced, as in HashiCorp Terraform. Agentic AI refers to systems built on large language models that can plan, use tools, and act autonomously toward a goal rather than simply answering prompts, and industrial vendors are now building such agent architectures for automation. The proposal transfers both ideas to process plant engineering, where designs are traditionally captured in drawings, P&amp;IDs, and proprietary vendor tools rather than in auditable, machine-readable text.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2610.40239">Engineering process plants as code in the age of agentic AI</a></li>
<li><a href="https://cheme-as-code.org/">ChemE- as - Code · Chemical engineering as code</a></li>
<li><a href="https://press.siemens.com/global/en/pressrelease/siemens-introduces-ai-agents-industrial-automation">Siemens introduces AI agents for industrial automation</a></li>

</ul>
</details>

**Tags**: `#agentic AI`, `#process engineering`, `#infrastructure-as-code`, `#industrial automation`, `#research`

---

<a id="item-9"></a>
## [China Warns of Countermeasures Against New U.S. AI Export Controls](https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ25ORy1reVFuSFdOTnQzczJvV0pWd3ZTX1dpQkphWS1kdnF6VWpxVkRneFQwV0dkTmtpWXB3MHItZWkzQVVkSmtCakhQZXRnYkV1OHpHVl9tVEx2d2ZxNDBtX3ZOdlhmUXhtZERCWGVNekc5YzR5ZkpyVUpkcmZZZ0dnQVhFMk42OWdpZ083eVdwVHplYTJfMHRaRDZtQWdHaGZEMDJaMTM?oc=5) ⭐️ 6.0/10

China&\#x27;s Foreign Ministry warned that Beijing will take countermeasures if the United States moves ahead with a new package of AI chip export control legislation, with spokesperson Guo Jiakun saying China firmly opposes Washington &quot;overstretching the concept of national security, abusing export controls and imposing illicit sanctions.&quot; The statement followed the U.S. House advancing bills that would further tighten restrictions on China&\#x27;s access to advanced AI chips. The exchange marks a further escalation in U.S.-China tech-trade tensions that directly shapes the global AI hardware supply chain, affecting chipmakers such as NVIDIA and AMD, their customers, and data center buildouts worldwide. Because Beijing&\#x27;s likely retaliation targets critical minerals, the dispute could ripple beyond semiconductors into rare-earth-dependent manufacturing far outside the AI sector. According to reports, Beijing is weighing new rare earth export restrictions — including a possible outright ban — and may extend controls to foreign-made chipmaking equipment that contains Chinese rare earths. Existing Chinese controls imposed in April 2025 have already cut shipments of yttrium, dysprosium and terbium by roughly 50%, and separate tungsten restrictions have sent prices soaring.

google\_news · PBS · Dec 23, 14:00

**Background**: Export controls are U.S. rules that restrict which technologies — here, advanced AI accelerators and the tools to make them — can be sold to specific countries, and Washington has layered increasingly strict rounds of them on China in recent years, including a 2025 &quot;AI Diffusion Rule&quot; that was formally rescinded by the Commerce Department&\#x27;s BIS in November 2026 and replaced with a case-by-case license review for chips such as the NVIDIA H200 and AMD MI325X. China&\#x27;s counter-leverage is rare earth elements, a group of 17 metals that are essential for chipmaking, optics, magnets and defense hardware, and over which China dominates global processing. The two sides had been working toward a truce on rare earth flows, which the new U.S. chip bill now puts at risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html">Chip stocks fall after House passes bill tightening AI export controls</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/23/china-rare-earth-exports-us-curbs-ai-chips">China reportedly considering rare earth export ban after US curbs on...</a></li>
<li><a href="https://asiatimes.com/2026/12/us-ai-chip-bill-tightens-squeeze-as-rare-earth-truce-nears-end/">US AI chip bill tightens squeeze as rare earth truce nears... - Asia Times</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#export controls`, `#geopolitics`, `#semiconductors`, `#US-China relations`

---

<a id="item-10"></a>
## [The Centaur Is Not Dying—It Is Stratifying](https://news.google.com/rss/articles/CBMifEFVX3lxTE1LZFpBRzhlNXQ3cEhvb1lwSkRuU20wdGlyTW9saDQ2dUt0YnFiYVZKdkpGSGpyWTFFSjVQRDBoemtOVm1RUE16ZGh6bWZnXzNlZWFyNTJLeGZkbk9YVFhSRFBGbE1OUVd1V3FqSkJ6Y3l6dDBrdGtTRmN0cjE?oc=5) ⭐️ 6.0/10

A Communications of the ACM article argues that human-AI centaur collaboration is not fading away but is instead dividing into distinct tiers or forms. The piece reframes the debate from whether centaurs survive to how different kinds of human-AI partnerships are stratifying. The argument matters for future-of-work planning, AI strategy, and how organizations design roles and evaluate human-AI collaboration. It warns against treating AI adoption as a simple binary choice between replacement and assistance. The available excerpt does not specify the tiers, criteria, or empirical evidence behind the stratification thesis, so it should be read as a conceptual framing rather than a verified empirical result. Readers would need the full article to assess how the proposed categories are defined and tested.

google\_news · Communications of the ACM - · Dec 23, 15:34

**Background**: The term &\#x27;centaur&\#x27; for human-AI collaboration comes from advanced chess, introduced by Garry Kasparov in 1998, where a human and computer jointly play and a mixed team can outperform either alone. Recent research distinguishes centaurs—humans working with AI in a constrained, deliberate way—from cyborgs who collaborate closely with AI and self-automators who delegate tasks more fully. The article&\#x27;s argument builds on this broader debate about how to classify and evaluate human-AI joint work.

<details><summary>References</summary>
<ul>
<li><a href="https://hdsr.mitpress.mit.edu/pub/3rvlzjtw">Effective Generative AI: The Human-Algorithm Centaur</a></li>
<li><a href="https://mitsloan.mit.edu/ideas-made-to-matter/3-ways-to-use-ai-are-you-a-cyborg-a-centaur-or-a-self-automator">3 ways to use AI: Are you a cyborg, a centaur, or a self ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Advanced_Chess">Advanced chess - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#human-AI collaboration`, `#centaur AI`, `#future of work`, `#AI strategy`, `#CACM`

---