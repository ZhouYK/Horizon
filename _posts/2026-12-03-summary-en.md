---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03 23:03:21 +0000
lang: en
report: default
---

> From 187 items, 8 important content pieces were selected

---

1. [Eight tech giants jointly back NIST post-quantum cryptography migration](#item-1) ⭐️ 8.0/10
2. [China Appellate Court Upholds Conviction of AI Companion App Alien Chat Developers](#item-2) ⭐️ 8.0/10
3. [China&\#x27;s MIIT Moves to Ban Humanoid Robots From Inducing Emotional Dependency](#item-3) ⭐️ 8.0/10
4. [MiniMax M4 debuts as 2.74T-parameter multimodal MoE with 1M-token context](#item-4) ⭐️ 8.0/10
5. [Cloudflare launches Turnstile bot verification endpoints in mainland China, claiming 10x faster validation](#item-5) ⭐️ 7.0/10
6. [Anthropic opens on-premises Claude deployments via AWS AI Factories](#item-6) ⭐️ 7.0/10
7. [DeepSeek Publishes AI Systemic Risk Policy With Three-Tier Open-Weight Rules](#item-7) ⭐️ 7.0/10
8. [South Korea Claims &quot;AI for All&quot; Hits 90% of Paid AI, Independent Benchmarks Show Up to 58-Point Gap](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Eight tech giants jointly back NIST post-quantum cryptography migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement endorsing U.S. government guidance that urges organizations to adopt NIST post-quantum cryptography algorithms and to accelerate migration as quickly as possible. The statement follows a December 1 NSA cybersecurity advisory telling National Security System operators to immediately speed up their PQC transition, starting with cryptographic asset inventories and upgrading TLS to 1.3 with compliant cipher configurations. A coordinated statement from eight companies that collectively run a huge share of the world&\#x27;s cloud, browser, CDN and AI infrastructure signals that post-quantum migration is moving from a research topic to a procurement and roadmap requirement. Because these vendors control TLS stacks, certificate authorities, hardware security modules and major client software, their alignment will pull the rest of the ecosystem toward ML-KEM and ML-DSA on a much shorter timeline than customers might otherwise plan for. Cryptography engineer Filippo Valsorda&\#x27;s reading of the NSA guidance is that it effectively rules out 256-bit elliptic curves such as P-256 and Ed25519, leaving RSA-3072 and P-384 as transitional options only, with ML-DSA for signatures and ML-KEM for key establishment as the actual migration targets. Cloudflare CEO Matthew Prince amplified the statement on social media, calling the shift urgent and describing the new standards as &quot;post-quantum \(maybe more appropriately called post-AI\)&quot; while saying he could not yet share all the details.

telegram · zaihuapd · Dec 3, 04:50

**Background**: Shor&\#x27;s algorithm means a sufficiently large quantum computer could break the RSA and elliptic-curve cryptography that secures most of today&\#x27;s internet traffic, and encrypted data captured now could be decrypted later — the so-called harvest-now-decrypt-later risk. In August 2024 NIST finalized its first three post-quantum standards: FIPS 203 \(ML-KEM\) for key encapsulation, FIPS 204 \(ML-DSA\) for digital signatures, and FIPS 205 \(SLH-DSA\), the result of a multi-year international standardization process begun in 2016. Migration is hard because these algorithms have much larger keys and signatures than elliptic curves and must be rolled into TLS, certificates, code signing and embedded devices without breaking compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization</a></li>
<li><a href="https://evertrust.io/guide/pqc-algorithms/">ML-KEM, ML-DSA, SLH-DSA: The NIST Post-Quantum Algorithms ...</a></li>

</ul>
</details>

**Discussion**: The most prominent public reaction came from Cloudflare CEO Matthew Prince, who told followers not to ignore or underestimate the announcement, confirming that the companies had been briefed on something significant and could not yet disclose all details. His framing of the transition as urgent — and his hint that AI, not just quantum computing, is part of the motivation — set a notably more alarmist tone than the measured language of the joint statement itself.

**Tags**: `#post-quantum-cryptography`, `#security`, `#standards`, `#NIST`, `#industry-news`

---

<a id="item-2"></a>
## [China Appellate Court Upholds Conviction of AI Companion App Alien Chat Developers](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 8.0/10

On the morning of December 3, the Shanghai First Intermediate People&\#x27;s Court handed down its appellate ruling in China&\#x27;s first criminal case against AI service providers over obscene content, convicting the two defendants of &\#x27;producing and disseminating obscene materials for profit&\#x27; and upholding prison terms of four years and one and a half years respectively. The first-instance verdict in September 2025 had convicted them under the narrower charge of &\#x27;producing&\#x27; obscene materials for profit with the same sentences, and the appeal changed only the classification of the offense, not the punishment. This is China&\#x27;s first criminal conviction of an AI service provider over sexual content generated in user conversations with AI agents, making it a landmark precedent for how courts assign liability for AI-mediated content. It directly affects developers of AI companion and other NSFW-adjacent products, who now face criminal exposure for how their models and moderation systems handle user-driven sexual dialogue rather than only for content they author themselves. The appellate court added &\#x27;disseminating&\#x27; to the original &\#x27;producing&\#x27; charge, suggesting the judges treated the app&\#x27;s delivery of AI-generated sexual content to users as an act of distribution, while leaving both prison terms unchanged. The case targeted the main developer and operator of Alien Chat, meaning individual founders and engineers—not just the company—bore criminal responsibility.

telegram · zaihuapd · Dec 3, 10:33

**Background**: Alien Chat \(AC\) is an AI companion chat app in which users converse with customizable AI agents, a format similar to Character.AI or Replika. Under Chinese criminal law, producing, copying, publishing, or disseminating obscene materials for the purpose of profit is a crime punishable by imprisonment, and the case extends this framework to content co-created by users and a model rather than authored by a human publisher. The ruling comes amid tightening Chinese regulation of generative AI, including rules requiring providers to filter and take responsibility for outputs their services generate.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mindfulsuite.com/reviews/best-ai-companion-apps">Best AI Companion Apps 2026: 25 Compared | Mindful Suite</a></li>
<li><a href="https://www.startuphub.ai/ai-news/insights/2026/best-ai-companion-apps-2026">The 20 Best AI Companion Apps in 2026 - startuphub.ai</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#AI companion apps`, `#China tech policy`

---

<a id="item-3"></a>
## [China&\#x27;s MIIT Moves to Ban Humanoid Robots From Inducing Emotional Dependency](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) is preparing a mandatory national ethical standard for humanoid robots and will open the draft to public comment. The proposal would ban robots from inducing emotional dependency in users, require them to continuously identify themselves as machines while powered on, mandate explicit prior user confirmation for intimate physical contact, and give users a one-tap switch to turn off emotional-companion mode. If finalized, this could be the first mandatory national ethical standard for humanoid robots anywhere, turning AI-ethics principles from voluntary guidance into legally enforceable market requirements. It would directly reshape China&\#x27;s fast-growing companion-robot and embodied-AI industry, since non-compliant products could be barred from sale, and it signals that Beijing intends to regulate emotional and social effects of AI rather than only safety and data security. The draft covers the full robot lifecycle, spanning data privacy, algorithms, human–computer interaction, social equity and accountability. On data, biometric information must be stored encrypted and all data must be irreversibly wiped when the robot is scrapped or decommissioned, and the rules also constrain the emotional-companionship function specifically rather than robot capability in general.

telegram · zaihuapd · Dec 3, 13:04

**Background**: In China&\#x27;s standards system, a mandatory national standard \(GB\) is legally binding, unlike recommended standards \(GB/T\), so products that fail to comply can effectively be blocked from the market — similar to how CCC certification gates many consumer goods. The draft targets a real concern in the companion-robot sector: the more human-like a robot appears, the stronger the psychological, ethical and functional risks, with some reports suggesting heavy users of companion robots reduce real-world social contact over time. Rules on biometric data also echo wider privacy practice, where regulators favour data minimisation and irreversible templates over long-term retention of raw face or voice data.

<details><summary>References</summary>
<ul>
<li><a href="https://alpha-bionic.info/zh/jiqiren-buyao-guoyu-xiang-ren/">为什么 机 器 人 不应过于像 人 | Alpha Bionic</a></li>
<li><a href="https://didit.me/zh/blog/gdpr-biometric-data-storage-retention-zh/">GDPR 生物识别数据存储：合规与零保留. - didit.me</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#humanoid robots`, `#AI ethics`, `#China policy`, `#data privacy`

---

<a id="item-4"></a>
## [MiniMax M4 debuts as 2.74T-parameter multimodal MoE with 1M-token context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

On December 3, MiniMax published a technical report for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 660 billion activated per token, and a 1 million token context window. The company also said M4 went live on MiniMax Code the same day, with API pricing of $0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached prompt tokens. If the claims hold, M4 becomes one of the largest open-weights-class models announced to date and puts MiniMax at the front of the Chinese model race on coding and agentic tasks. Its reported throughput on Huawei Ascend 950DT also matters, since it would show domestic AI accelerators can serve a frontier-scale model competitively, a key issue as Chinese labs hedge against export restrictions on Nvidia hardware. The report claims 1,589 tokens/s single-chip decoding throughput and 100 tokens/s per user on Ascend 950DT, said to beat smaller open-source models running on GB300. Caveats: model weights have not been released, so independent benchmarks are impossible, and the Ascend comparison is against smaller models rather than like-for-like hardware peers.

telegram · zaihuapd · Dec 3, 15:09

**Background**: Mixture-of-Experts \(MoE\) models split the network into many specialized sub-networks plus a gating mechanism that routes each token to only a few of them, so total parameter count can be enormous while per-token compute stays modest — hence M4&\#x27;s 2.74T total versus 660B active parameters. Prompt caching, meanwhile, stores the stable prefix of a long input \(system prompts, documents, code repositories\) so repeat requests skip recomputation, which is why cached reads are priced far below fresh input; with a 1M-token window this matters a lot for agent workloads. Ascend 950DT is Huawei&\#x27;s domestic AI accelerator, positioned as an alternative to Nvidia GPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/zh-hans/%E6%B7%B7%E5%90%88%E4%B8%93%E5%AE%B6%E6%A8%A1%E5%9E%8B">混合专家模型 - 维基百科，自由的百科全书</a></li>
<li><a href="https://developer.volcengine.com/articles/7530878888651145262">Anthropic 功能解读： 提 示 词 缓 存 （ Prompt Caching ...</a></li>
<li><a href="https://www.cls.cn/detail/2552377">DeepSeek跑上 昇 腾 ，国产算力替代还要闯几关</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#MoE`, `#multimodal`, `#model release`, `#AI hardware`

---

<a id="item-5"></a>
## [Cloudflare launches Turnstile bot verification endpoints in mainland China, claiming 10x faster validation](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/) ⭐️ 7.0/10

On December 2, Cloudflare announced that its Turnstile bot-verification service now has endpoints located inside mainland China, so challenge requests and token validation are handled domestically instead of being routed across the border. Cloudflare claims this makes verification roughly 10x faster than the previous cross-border path. For any site with a large mainland Chinese user base, CAPTCHA-style widgets sit directly in the critical path of logins, sign-ups and checkouts, so cross-border round trips have long been a visible source of latency and flaky verification. Moving validation onshore removes that bottleneck and also sidesteps the reliability problems caused by unstable international connectivity, though the benefit is currently gated to Enterprise customers. The China region is included with Turnstile Enterprise and does not require a separate Cloudflare China Network subscription, but the region must be selected when the widget is created and cannot be changed afterwards — an irrevocable choice that teams should plan for. The 10x figure is Cloudflare&\#x27;s own before-and-after comparison of domestic versus cross-border validation, not an independent benchmark.

telegram · zaihuapd · Dec 3, 06:23

**Background**: Turnstile is Cloudflare&\#x27;s CAPTCHA alternative: a snippet that runs a silent browser challenge and issues a token the site&\#x27;s backend verifies with Cloudflare, so visitors usually never see a puzzle. That verification step is a server-to-server call to Cloudflare&\#x27;s challenge platform, which for mainland Chinese users previously meant a request crossing the border over congested and sometimes unreliable international links. Cloudflare already runs a separate China Network — data centers inside mainland China operated with a local partner, JD Cloud — to deliver CDN, WAF and DDoS protection domestically, and this Turnstile launch extends that in-country footprint to bot mitigation while remaining a separate product from the China Network subscription.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/turnstile/">Overview · Cloudflare Turnstile docs</a></li>
<li><a href="https://www.cloudflare.com/products/china-network/">Cloudflare China Network - High-Performance Web Solutions in China</a></li>
<li><a href="https://developers.cloudflare.com/china-network/">Overview · Cloudflare China Network docs</a></li>

</ul>
</details>

**Tags**: `#Cloudflare`, `#Turnstile`, `#China`, `#Bot Mitigation`, `#CDN/Edge Networking`

---

<a id="item-6"></a>
## [Anthropic opens on-premises Claude deployments via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

On December 2, Anthropic announced that enterprises in approved regions can now run Claude inside their own data centers through AWS AI Factories and Amazon Bedrock, with inference performed entirely on-premises. AWS builds and operates the dedicated infrastructure while the customer supplies the data center space, power, and cooling. This gives regulated industries such as finance, healthcare, and government a way to use a frontier model without sending prompts or outputs off their premises, addressing data sovereignty requirements that previously blocked cloud-only Claude access. It also intensifies competition with OpenAI, whose models are likewise being offered through AWS AI Factories. The deployment is limited to approved regions and geographies, and AWS states that Claude and OpenAI model availability varies by location. AWS says the Nitro System provides zero operator access for Trainium and NVIDIA GPUs, preventing even AWS operators and model providers from reaching customer data, and the on-premises deployment is held to the same security and operational standards as a standard AWS Region.

telegram · zaihuapd · Dec 3, 07:00

**Background**: AWS AI Factories are dedicated AI infrastructure packages that AWS installs in a customer&\#x27;s own facility, combining NVIDIA accelerated computing, AWS Trainium chips, AI services, and low-latency networking, aimed at organizations with strict sovereignty needs. Amazon Bedrock is AWS&\#x27;s managed service that exposes foundation models from multiple providers through a unified API. Running a model &quot;on-premises&quot; means the inference happens on hardware the customer physically controls, so data never crosses the public cloud boundary.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories</a></li>
<li><a href="https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/">Amazon Web Services | AI Factories - aws.amazon.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Amazon_Bedrock">Amazon Bedrock - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AWS`, `#Claude`, `#on-premises`, `#enterprise AI`

---

<a id="item-7"></a>
## [DeepSeek Publishes AI Systemic Risk Policy With Three-Tier Open-Weight Rules](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published a summary of its AI systemic risk management policy, which evaluates model-weight releases and web/API services separately and grades risk across four domains on an L1-to-L3 scale. Every model proposed for open release must first be evaluated with service-layer guardrails disabled; L1 models may publish their weights openly, L2-and-above releases require approval from an ethics committee, and L3 models that reach or exceed the frontier in a given domain must additionally pass a red-line analysis showing sufficient safety margin. This gives one of the most prominent Chinese AI labs a public, tiered rulebook that ties open-weight releases to explicit risk evaluation, at a time when regulators and safety researchers are pushing for pre-release assessment of frontier models. Because DeepSeek&\#x27;s open-weight releases have been widely adopted, its internal thresholds could become a de facto template for other labs deciding when a model is too risky to release openly. The most notable technical requirement is that evaluations must be run with serving-side safeguards turned off, meaning base-model capability is being judged without safety filters or refusal behavior masking what the weights can do. For L3 models, the red-line analysis must show that residual risk leaves adequate safety margin and that the underlying reasoning is documented, though the published document is a policy summary rather than a full technical methodology.

telegram · zaihuapd · Dec 3, 14:18

**Background**: Open-weight models are those whose trained parameters are published, so anyone can download and run them on their own hardware — often without the accompanying training code or data. That openness makes capability control difficult: once weights are public, safety filters added at the API or chat layer can be stripped away, which is why the policy evaluates models with those filters disabled. &quot;Red lines&quot; in AI safety refer to thresholds of risk that, if approached, should trigger stronger safeguards or a decision not to deploy; red-line analysis is the process of measuring how much margin remains before such a threshold is crossed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://cesia.org/en/publications/it-is-urgent-to-define-red-lines-that-must-not-be-crossed/">It is urgent to define red lines that must not be crossed</a></li>
<li><a href="https://mistral.ai/research/">Mistral Models &amp; AI Research | Open - Weight Frontier Models</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#model governance`, `#open-source AI`, `#risk management`, `#DeepSeek`

---

<a id="item-8"></a>
## [South Korea Claims &quot;AI for All&quot; Hits 90% of Paid AI, Independent Benchmarks Show Up to 58-Point Gap](https://www.thelec.net/news/articleView.html?idxno=16122) ⭐️ 6.0/10

The South Korean government says its public AI service &quot;AI for All,&quot; scheduled to launch on December 15, reaches 90% of the performance of overseas paid AI services. However, Artificial Analysis benchmark data as of December 2 shows major Korean models scoring only 8 to 14 on its intelligence index — Upstage Solar Pro 4 at 14 and KT Mi:dm K 3.0 Pro at 11 — versus 66 for Anthropic&\#x27;s Claude Fable 5.2, a gap of as much as 58 points. The contrast is a reality check on national AI initiatives that promise near-frontier quality from domestically built models, and it matters for Korean citizens and enterprises who will be offered this service as a public alternative to paid foreign APIs. It also highlights how a government&\#x27;s internal performance target and third-party composite benchmarks can diverge sharply depending on what is measured and how. The service is being built by three consortia led respectively by SK Telecom, Kakao and KT, with a requirement that at least 50% of the underlying foundation model be domestically developed, which constrains how much foreign frontier capability can be plugged in. The 90% figure refers to the government&\#x27;s own comparison against overseas paid services, while the Artificial Analysis Intelligence Index is a composite score aggregating multiple evaluations, so the two numbers are not directly comparable.

telegram · zaihuapd · Dec 3, 09:26

**Background**: The Artificial Analysis Intelligence Index is a composite benchmark that aggregates roughly nine challenging evaluations covering reasoning, math, coding, science and general knowledge into a single score, intended as a quick overall capability snapshot rather than a breakdown of individual skills. The Korean models cited are recent releases: Upstage&\#x27;s Solar Pro 4 is a cost-efficient model with a 524K-token context window aimed at long-horizon agentic and document-heavy tasks, while KT&\#x27;s Mi:dm K 3.0 Pro is a mixture-of-experts reasoning model with 120B total and 12B active parameters, a hybrid Mamba/MoE/attention architecture and a context window of about 262K tokens.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index">Artificial Analysis Intelligence Index v5.0.2</a></li>
<li><a href="https://openrouter.ai/upstage/solar-pro4">Solar Pro 4 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://www.latgenhub.com/model/midm-k-3-0-pro/">Mi:dm K 3.0 Pro by KT: context window, API pricing and specs ...</a></li>

</ul>
</details>

**Discussion**: Community reaction in the supplied snapshot is essentially a single joking comment — &quot;can it beat Doubao?&quot; — which sums up a skeptical, wait-and-see attitude rather than substantive technical debate, so there is little real validation either way.

**Tags**: `#AI benchmarks`, `#South Korea AI policy`, `#LLM evaluation`, `#national AI strategy`, `#AI hype vs reality`

---