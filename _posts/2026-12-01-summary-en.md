---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01 23:04:09 +0000
lang: en
report: default
---

> From 184 items, 6 important content pieces were selected

---

1. [DeepSeek open-sources DeepInfer inference stack for Huawei Ascend](#item-1) ⭐️ 8.0/10
2. [NVIDIA CEO Jensen Huang Apologizes for Affair in Congressional Testimony](#item-2) ⭐️ 8.0/10
3. [Malaysia Asks US for Nvidia AI Chip Buyer List to Enforce Export Curbs](#item-3) ⭐️ 7.0/10
4. [Nscale signs ~$3B compute leases with Tencent and ByteDance](#item-4) ⭐️ 7.0/10
5. [Oxford names &quot;slopaganda&quot; its 2026 Word of the Year as usage jumps 1300%](#item-5) ⭐️ 6.0/10
6. [NVIDIA unveils Kyber Galaxy space data center rack co-designed with SpaceX](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [DeepSeek open-sources DeepInfer inference stack for Huawei Ascend](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 8.0/10

DeepSeek has open-sourced DeepInfer, a production-grade inference stack optimized for Huawei Ascend NPUs \(and, according to reports, Nvidia SM100 GPUs\), covering kernel optimization, communication, memory management, scheduling, and serving. The release is already handling large-scale DeepSeek V4.1 Flash traffic, with reported metrics on an Ascend 950DT-PC16 UBL128 system of 98K-token average input, 277 ms P50 first-token latency, and 138 tokens/s single-stream output. This is a significant step for Huawei&\#x27;s Ascend software ecosystem: a leading model developer is publishing production code and concrete serving metrics for Ascend, rather than only benchmark demos. It could make Ascend a more credible alternative to Nvidia GPUs for self-hosted and cloud LLM inference in China, affecting infrastructure teams, cloud providers, and enterprises planning hardware procurement. The code is reported to be released under Apache 2.0 and optimized for both Nvidia SM100 and Ascend 950 NPUs, though the published latency and throughput numbers come from one Ascend configuration and a long 98K-token input workload, so they are not directly comparable to short-context benchmarks. The New Stack notes that DeepInfer stops short of a complete production stack, so operators may still need their own orchestration, observability, and serving layers around it.

telegram · zaihuapd · Dec 1, 12:34

**Background**: DeepSeek is a Chinese AI lab known for releasing capable open-weight models and, now, parts of its serving infrastructure. Huawei Ascend is Huawei&\#x27;s line of AI accelerators, offered as an alternative to Nvidia GPUs with its own software toolchain. LLM inference stacks handle the low-level work—optimized kernels, inter-chip communication, memory management, batching, and scheduling—needed to turn a trained model into a low-latency, high-throughput API service. DeepInfer matters because it packages these optimizations as open code that other teams can study and reuse on Ascend hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://thenewstack.io/deepseek-deepinfer-huawei-nvidia/">DeepSeek open-sources the inference engine... - The New Stack</a></li>
<li><a href="https://aicoder.com/news/news-1792507910994-u5k5e">DeepSeek Open-Sources DeepInfer Inference Engine... — AICoder</a></li>
<li><a href="https://www.gate.com/news/detail/deepseek-open-sources-deepinfer-for-huawei-ascend-npu-26004087">DeepSeek Open-Sources DeepInfer for Huawei Ascend NPU</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#Huawei Ascend`, `#LLM inference`, `#open source`, `#AI infrastructure`

---

<a id="item-2"></a>
## [NVIDIA CEO Jensen Huang Apologizes for Affair in Congressional Testimony](https://www.politico.com/f/?id=000001a2-31e1-dd77-a5eb-f1e545860000) ⭐️ 8.0/10

In an opening statement to a U.S. congressional hearing, NVIDIA CEO Jensen Huang acknowledged an extramarital affair with former Megaspeed executive Alice Huang and apologized for &quot;serious mistakes&quot; in his personal life, while denying he considered her a spy or provided sensitive information and saying he was unaware of any Megaspeed chip diversion to China. The testimony puts NVIDIA&\#x27;s export-control compliance and CEO conduct under congressional scrutiny at a time when AI chip transshipment to China is a major national-security concern, and it could intensify political pressure on the company and its leadership. Huang&\#x27;s statement also asserted that NVIDIA complied with all applicable export controls, that it did not sell restricted chips to customers it believed were diverting them to China, and that he never received a defensive intelligence briefing about Alice Huang; however, the item originates from a Telegram source and these extraordinary claims still require independent verification.

telegram · zaihuapd · Dec 1, 15:53

**Background**: NVIDIA is the dominant designer of advanced AI accelerators, and U.S. export controls restrict sales of top AI chips to China. Megaspeed, a Singapore-based cloud and data-center operator, was placed on the U.S. Entity List along with six other firms in Singapore, Malaysia and Thailand over chip-diversion risk; the listing cuts a company off from U.S.-origin goods, software and technology unless Washington grants a license. U.S. officials have been investigating how controlled chips reach China through third countries, and &quot;transshipment&quot; refers to routing goods through an intermediate country to evade restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://shattered.io/megaspeed-entity-list-six-firms-nvidia-chip-diversion-nov-24/">Megaspeed Joins Entity List With 6 Firms Over Chip Risk</a></li>
<li><a href="https://customsandinternationaltradelaw.com/2026/11/19/megaspeed-semiconductor-export-control-investigation/">The Megaspeed Investigation: What the Commerce and DOJ Joint ...</a></li>
<li><a href="https://www.csis.org/analysis/loopholes-are-exporters-not-just-taxpayers">Loopholes Are for Exporters , Not Just Taxpayers</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#AI chips`, `#export controls`, `#congressional testimony`, `#Jensen Huang`

---

<a id="item-3"></a>
## [Malaysia Asks US for Nvidia AI Chip Buyer List to Enforce Export Curbs](https://www.bloomberg.com/news/articles/2026-12-01/malaysia-asks-us-for-nvidia-chip-buyer-list-to-aid-enforcement) ⭐️ 7.0/10

Malaysia&\#x27;s government has formally asked the United States to share the list of companies importing Nvidia AI chips, with Investment, Trade and Industry Minister Johari Abdul Ghani telling parliament on Tuesday that Malaysian authorities and customs lack the basic information needed to enforce Washington&\#x27;s tightened advanced-technology export restrictions. The data would be used to build records in a public registry and to monitor whether the imported equipment is later transshipped elsewhere. The request shows how US export controls on advanced AI hardware are increasingly being enforced through third countries rather than at the point of sale, turning logistics and transshipment hubs like Malaysia into frontline gatekeepers. If Washington shares the data, Nvidia&\#x27;s data-center customers operating in Malaysia could face new documentation and auditing burdens that affect regional AI capacity build-outs. Malaysia says the gap is informational rather than a lack of political will: its customs agency cannot verify end users without US data on which local firms bought Nvidia data-center GPUs. The proposal centers on a public registry of importers plus follow-up monitoring, which raises its own questions about commercial confidentiality and how transshipment beyond Malaysia&\#x27;s borders would actually be detected.

telegram · zaihuapd · Dec 1, 08:41

**Background**: Successive rounds of US export controls restrict the sale of high-end AI accelerators such as Nvidia&\#x27;s Blackwell-class data-center GPUs to China and other restricted destinations. Because chips are often shipped through intermediate countries, enforcement increasingly focuses on transshipment — the practice of routing goods through a third country to disguise their final destination. Malaysia has become a major data-center and logistics hub in Southeast Asia, and neighboring cases, including Singapore&\#x27;s probe into AI chip flows, have put regional distribution routes under scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/raymond-wp-woo-76255116_cover-story-double-blow-for-malaysia-activity-7354292943416942592-ZX3l">Roland Berger: Malaysia to face tighter US export controls ... | LinkedIn</a></li>
<li><a href="https://aiptech.my/malaysia-cracks-down-on-illegal-ai-chip-transshipment/">Malaysia Cracks Down on Illegal AI Chip Transshipment</a></li>
<li><a href="https://asiatimes.com/2026/03/super-micro-bust-signals-tighter-us-curbs-on-nvidias-ai-chips/">Super Micro bust signals tighter US curbs on Nvidia&#x27;s AI chips</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#Malaysia`, `#supply chain`

---

<a id="item-4"></a>
## [Nscale signs ~$3B compute leases with Tencent and ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 7.0/10

UK-based GPU cloud provider Nscale has signed undisclosed compute leases with Tencent and ByteDance totaling at least 30MW of capacity, which the Financial Times estimates to be worth roughly $3 billion. Tencent secured 6,000 Nvidia GB300 GPUs at Nscale&\#x27;s Indonesia site — half of that facility&\#x27;s initial 24MW capacity — with delivery in early 2027, while ByteDance is a customer at Nscale&\#x27;s Iceland and Norway sites. The deals show Chinese hyperscalers are still securing large volumes of cutting-edge Nvidia capacity abroad despite tightening US export controls, and they push Nscale — a much smaller player than CoreWeave — into the geopolitical spotlight. Because the leases now fall under Washington&\#x27;s new licensing regime for renting AI compute to Chinese customers, the outcome will set a precedent for whether offshore token/GPU rental remains a viable workaround for Chinese AI labs. The contracts are undisclosed in value and structure, and the ~$30 billion figure is the FT&\#x27;s own estimate rather than a confirmed number; the GB300 is Nvidia&\#x27;s Blackwell Ultra-generation part with 288GB of HBM3e memory, and delivery stretching to early 2027 means the capacity is not yet online. The key caveat is regulatory: the US rule took effect on November 19 and requires licenses for such leases, so the transactions remain under review and could be blocked, conditioned, or delayed.

telegram · zaihuapd · Dec 1, 09:18

**Background**: Nscale is a British AI infrastructure company that rents out GPU capacity from its own data centers and is frequently described as a potential &quot;next CoreWeave&quot;; it raised over $1.5 billion in late 2025 and has since signed a roughly $45 billion, six-year compute agreement with Anthropic. In mid-November, the US Commerce Department&\#x27;s Bureau of Industry and Security issued an interim final rule that extended controls beyond physical chip exports to global compute services, explicitly targeting Chinese firms obtaining restricted American AI compute through third-country data centers or remote cloud rental. That change turned previously routine offshore capacity deals with Chinese customers into licensable transactions overnight.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zhitongcaijing.com/content/detail/1477265.html">AI 算 力 租 赁 新势 力 Nscale 或于9月赴美IPO...</a></li>
<li><a href="https://finance.sina.com.cn/wm/2026-11-17/doc-iniyznqf5442111.shtml">美国BIS出新规，封堵新马泰等五国远程算力租赁通道</a></li>
<li><a href="https://grokipedia.com/page/NVIDIA_GB300">NVIDIA GB300</a></li>

</ul>
</details>

**Tags**: `#AI算力`, `#出口管制`, `#Nscale`, `#腾讯`, `#字节跳动`

---

<a id="item-5"></a>
## [Oxford names &quot;slopaganda&quot; its 2026 Word of the Year as usage jumps 1300%](https://corp.oup.com/news/slopaganda-is-the-oxford-word-of-the-year-2026/) ⭐️ 6.0/10

Oxford University Press announced &quot;slopaganda&quot; as its 2026 Word of the Year, reporting a 1300% year-over-year increase in relative usage frequency. The term is a portmanteau of &quot;slop&quot; \(low-quality AI-generated content\) and &quot;propaganda,&quot; defined by Oxford as low-quality propaganda produced with generative AI and spread widely online, especially on social media. The pick signals that AI-generated junk is now being discussed as a political and informational force, not just an annoyance — a shift with implications for platforms, election integrity and media literacy. For anyone building or moderating online communities, it names a problem that is already shaping content feeds and public debate. The shortlist also included &quot;doomerism,&quot; &quot;microdrama&quot; and &quot;post-literate,&quot; all reflecting anxiety about attention, short-form entertainment and declining deep reading. Oxford&\#x27;s selection is based on corpus data on usage frequency rather than a vote, so the 1300% figure measures relative growth in mentions, not absolute prevalence.

telegram · zaihuapd · Dec 1, 06:01

**Background**: Oxford University Press has named a Word of the Year since 2004; the choice is meant to capture the mood or preoccupations of the past twelve months rather than to crown a permanent addition to the dictionary. &quot;Slop&quot; entered wide use in 2024 as a label for the flood of low-effort, machine-generated text, images and video that began appearing after generative AI tools became cheap and ubiquitous. &quot;Slopaganda&quot; extends that idea to content with a persuasive or political intent, blending it with &quot;propaganda,&quot; a term for information spread to promote a cause or damage an opponent.

<details><summary>References</summary>
<ul>
<li><a href="https://corp.oup.com/news/slopaganda-is-the-oxford-word-of-the-year-2026/">Slopaganda is the Oxford Word of the Year 2026 - Oxford University...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Slopaganda">Slopaganda</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop</a></li>

</ul>
</details>

**Tags**: `#AI-generated content`, `#misinformation`, `#social media`, `#linguistics`, `#propaganda`

---

<a id="item-6"></a>
## [NVIDIA unveils Kyber Galaxy space data center rack co-designed with SpaceX](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 6.0/10

NVIDIA announced Kyber Galaxy, an orbital AI data-center system co-designed with SpaceX, based on the Vera Rubin NVL72 architecture but compressed to roughly one-third the volume of its Earth-based counterpart. The platform is planned to ride SpaceX solar-powered satellites into low Earth orbit, where it would process satellite observation data and also handle AI inference workloads sent up from the ground. This is one of the first concrete products aimed at putting rack-scale AI compute directly in orbit, rather than merely preprocessing sensor data on satellites. If it ships, it would open a new deployment frontier for NVIDIA&\#x27;s data-center business and give SpaceX a compute layer on top of its launch and satellite-broadband assets, with implications for how Earth-observation and remote inference workloads are architected. Kyber Galaxy packs 72 Rubin GPUs and 32 Vera CPUs into the shrunken chassis — slightly fewer Vera CPUs than the 36 in the terrestrial Vera Rubin NVL72 — and is described as a compact box rather than a full rack. The item carries no published specs on power draw, thermal rejection in vacuum, bandwidth links, unit cost, or a firm launch date beyond reports pointing to a flight next year.

telegram · zaihuapd · Dec 1, 13:46

**Background**: NVIDIA&\#x27;s Vera Rubin NVL72 is a rack-scale AI system that links 72 Rubin GPUs and 36 Vera CPUs through NVLink 6 switches, alongside ConnectX-9 SuperNICs and BlueField-4 DPUs, and is designed primarily for gigascale AI training and inference in terrestrial data centers. Low Earth orbit \(LEO\) satellites have increasingly carried onboard AI chips to filter imagery before downlink, since radio bandwidth to the ground is a bottleneck. The appeal of orbital data centers is abundant unfiltered solar power and freedom from land and grid constraints, though radiating heat in vacuum and radiation hardening of GPUs remain hard problems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html">Nvidia Kyber Galaxy space AI system to launch with SpaceX</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/">Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72</a></li>
<li><a href="https://forklog.com/en/nvidia-and-spacex-develop-supercomputer-for-orbital-ai-data-centers/">Nvidia and SpaceX Develop Supercomputer for Orbital AI Data Centers</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#SpaceX`, `#space computing`, `#AI infrastructure`, `#data centers`

---