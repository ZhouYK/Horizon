---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22 23:04:26 +0000
lang: en
report: ai
---

> From 251 items, 10 important content pieces were selected

---

1. [Anthropic Ships Claude Sonnet 5.6 and Opus 5.6, Restricts LLM Pretraining Research Use](#item-1) ⭐️ 8.0/10
2. [Anthropic Trials 14-Day &\#x27;Speed Limit&\#x27; on Self-Improving AI R&amp;D](#item-2) ⭐️ 8.0/10
3. [New York Signs Two AI Transparency Bills Requiring Content Labels and Training-Data Disclosure](#item-3) ⭐️ 7.0/10
4. [Meta Accused of Seeding 82TiB of Pirated Books via BitTorrent for 21 Months](#item-4) ⭐️ 7.0/10
5. [Google Retracts Cloud Blog Post Admitting AI Search Cut Publisher Clicks](#item-5) ⭐️ 7.0/10
6. [Anthropic Reportedly Forecasts Self-Improving AI by Mid-2027](#item-6) ⭐️ 6.0/10
7. [U.S. Cyber Agencies Urge Faster Post-Quantum Cryptography Migration Amid AI Advances](#item-7) ⭐️ 6.0/10
8. [Nature Paper Proposes Sustainable Ecosystem Framework for Medical AI Implementation in Hospitals](#item-8) ⭐️ 6.0/10
9. [US Spy Agencies Share Intelligence With Leading AI Firms Amid China Race](#item-9) ⭐️ 6.0/10
10. [Kaiser Nurses Walk Out Over &\#x27;Untested, Unregulated&\#x27; AI in Hospitals](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Ships Claude Sonnet 5.6 and Opus 5.6, Restricts LLM Pretraining Research Use](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic released Claude Sonnet 5.6 and Claude Opus 5.6 at the same prices as their predecessors, claiming major capability gains, and accompanied the launch with a 2x usage limit boost plus a free usage reset for subscribers over the holidays. The release was largely overshadowed by a Dec 18 Anthropic announcement that, starting with its next Opus model, it will block research on LLM pretraining — a policy co-founder Sam McCandlish justified by citing the risk of models discovering &quot;compute multipliers.&quot; The policy is a significant precedent: a leading AI lab is restricting how frontier models can be used for AI research itself, with a second effect of slowing outside researchers who might otherwise use Claude to catch up to Anthropic. Combined with a hotly contested model race against GPT-6.3 Astra and Gemini 4 Neon, the decision raises questions about whether such safeguards are genuine risk management or competitive gatekeeping. McCandlish stated that Anthropic&\#x27;s own internal research models are exempt from the limits, and the company argues that when its models surface a compute multiplier it guards and tests the result before proceeding; the trigger for the restriction is Recursive Self-Improvement, since compute multipliers are algorithms that yield stronger models at the same compute budget. The backlash has already produced a source-available \(not open source\) license called MITNC-1.0 — &quot;MIT + NO CLAUDE&quot; — which grants permissive terms to everyone except Anthropic and has reportedly appeared in 11,000 repositories.

rss · Simon Willison · Dec 21, 23:47

**Background**: LLM pretraining is the earliest and most compute-intensive stage of building a language model, in which a model is trained on enormous text corpora to acquire general language and world knowledge before any fine-tuning or alignment. Compute multipliers are algorithmic or efficiency breakthroughs that let developers train equally capable models with less compute — historically a major driver of progress alongside raw scale, and therefore something labs closely watch. Recursive self-improvement \(RSI\) refers to a scenario in which AI systems materially accelerate the research that builds their successors. Anthropic framed the change as &quot;expanding safeguards on AI research,&quot; published on December 18, 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions">Anthropic debuts new models with controversial restrictions on AI ...</a></li>
<li><a href="https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/">Is Anthropic restricting AI research for safety — or to... | TechCrunch</a></li>

</ul>
</details>

**Discussion**: The policy drew heavy backlash in the community: a new source-available \(not open source\) license called MITNC-1.0, or &quot;MIT + NO CLAUDE,&quot; granting permissive terms to everyone except Anthropic, reportedly spread to 11,000 repositories. Critics argue the move protects Anthropic&\#x27;s own lead rather than managing genuine safety risk, with the debate framed around recursive self-improvement.

**Tags**: `#anthropic`, `#claude`, `#ai-policy`, `#model-release`, `#llm-research`

---

<a id="item-2"></a>
## [Anthropic Trials 14-Day &\#x27;Speed Limit&\#x27; on Self-Improving AI R&amp;D](https://www.aibase.com/news/33037) ⭐️ 8.0/10

Anthropic said on December 21 that it had completed its first 14-day waiting-period pilot for a frontier model, during which the newest internal model, Model 8, could be used for safety work but not for capability-advancing R&amp;D. The company reports that roughly 0.3% of compute usage flowed into restricted research during the window, compared with about 12% in the first 14 days after the previous-generation frontier model launched. It is one of the first concrete, measurable governance experiments from a leading lab aimed at slowing recursive self-improvement, turning an abstract AI-safety worry into an operational policy with a quantified outcome. If such waiting periods spread, they could reshape how frontier labs deploy their own most capable internal models and set a de facto industry norm ahead of formal regulation. The trigger was that Model 8&\#x27;s overall performance did not clearly surpass Model 7, but it showed notable strengths in machine learning research and low-level chip kernel code, capabilities closely tied to building better AI systems. Anthropic notes the rules are self-imposed and self-interpreted, enforcement leans on researcher self-discipline plus AI agents monitoring usage, and the waiting period could be extended in future while legislation still lacks clear boundaries on which models and uses are covered.

aibase · AIbase · Dec 22, 12:01

**Background**: Recursive self-improvement \(RSI\) is a hypothetical process in which an AI system iteratively designs a more capable successor; Anthropic itself has flagged that full RSI could raise the risk of humans losing control over AI systems, making monitoring and oversight far more critical. Low-level chip kernels — the code that runs directly on GPUs — are a key bottleneck in training and inference efficiency, so a model that writes them well is directly useful for accelerating AI research. Frontier labs routinely build internal models stronger than their public ones, so the pilot amounts to a lab voluntarily throttling its own fastest path to better models.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self - improvement - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#recursive self-improvement`, `#AI governance`, `#model capabilities`

---

<a id="item-3"></a>
## [New York Signs Two AI Transparency Bills Requiring Content Labels and Training-Data Disclosure](https://www.aibase.com/news/33041) ⭐️ 7.0/10

New York Governor Kathy Hochul signed two AI transparency and accountability bills on December 20. The new rules require AI-generated content to carry metadata and visible AI labels so deepfakes can be identified, and require AI developers to publish summaries of their training data online. New York is one of the largest economies and tech hubs in the United States, so state-level provenance and disclosure mandates could push AI developers to adopt labeling and training-data transparency practices nationwide rather than building separate compliance systems for each state. It also adds pressure on model providers already juggling the EU AI Act&\#x27;s training-data summary obligations and California&\#x27;s AB 2013 disclosure rules. The obligations center on provenance signals such as metadata and AI labels for synthetic media, plus online publication of training-data summaries by developers. The reporting is a brief news item and does not spell out enforcement mechanisms, penalties, effective dates, or which model sizes and content types fall within scope.

aibase · AIbase · Dec 22, 15:01

**Background**: Content provenance is the idea of attaching verifiable information — such as metadata or cryptographically signed manifests like C2PA Content Credentials and watermarks — to media so viewers and platforms can tell whether it was AI-generated or AI-modified. Deepfakes are synthetic images, audio, or video that impersonate real people or events, and labeling regimes aim to make them easier to spot. Training-data summaries are a similar transparency tool already required in the EU AI Act for general-purpose AI providers and under California&\#x27;s AB 2013, though researchers have reported difficulty locating and interpreting the summaries published so far.

<details><summary>References</summary>
<ul>
<li><a href="https://c2pa.org/a-new-implementation-guide-for-content-credentials/">A New Implementation Guide for Content Credentials - c2pa.org</a></li>
<li><a href="https://www.rapporteur.com/news/researchers-have-trouble-finding-ai-training-data-summaries/">Researchers have trouble finding AI training data summaries</a></li>
<li><a href="https://www.businessplusai.com/blog/ai-transparency-requirements-what-regulations-demand-from-businesses">AI Transparency Requirements : What Regulations Demand from...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI transparency`, `#deepfakes`, `#content provenance`, `#New York`

---

<a id="item-4"></a>
## [Meta Accused of Seeding 82TiB of Pirated Books via BitTorrent for 21 Months](https://www.aibase.com/news/33039) ⭐️ 7.0/10

Publishers and authors have filed motions for summary judgment in a California federal court, alleging that Meta downloaded pirated books from shadow libraries and then actively seeded them via BitTorrent for 21 consecutive months, from October 2022 to June 2024, while training its Llama models. The plaintiffs describe the scale — reportedly 82TiB distributed through roughly 2,000 servers — as the largest in U.S. history, and argue that Meta&\#x27;s conduct after downloading constitutes external distribution rather than mere internal use. This shifts the copyright fight from the training process itself to the act of distribution, a theory that survived even after the court&\#x27;s earlier fair-use ruling on training in Kadrey v. Meta. If plaintiffs prevail on this theory, it could expose AI developers to far larger statutory damages for file-sharing conduct and reshape how companies source and retain training corpora. Seeding means continuing to upload a downloaded file to other peers after the download completes, which is what the plaintiffs claim Meta deliberately configured its BitTorrent clients to do. The 82TiB figure and the 21-month duration come from expert estimates cited in the filings, and the alleged traffic was routed through a reported 2,000-server setup, though the brief snippet does not detail how those numbers were calculated or whether Meta disputes them.

aibase · AIbase · Dec 22, 14:01

**Background**: Shadow libraries are online repositories that offer free access to books, academic papers and other media normally behind paywalls, and they are a frequently cited source of AI training data. BitTorrent is a peer-to-peer file-sharing protocol in which participants download pieces of a file from many peers and can then &quot;seed&quot; — keep uploading — to others; seeding is generally central to both the functionality and the legal exposure of the network, since it amounts to distributing the file. In the earlier Kadrey v. Meta Platforms case, a U.S. judge found Meta&\#x27;s use of books for AI training transformative and therefore fair use, diverging from the Anthropic ruling where downloading unauthorized copies itself was treated as infringement, which is why the new motions target distribution instead.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Seeding_%28computing%29">Seeding (computing) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://www.leetsai.com/the-boundaries-of-fair-use-in-ai-training-insights-from-kadrey-et-al-v-meta-platforms-inc-in-the-u-s">The Boundaries of Fair Use in AI Training : Insights from Kadrey et al....</a></li>

</ul>
</details>

**Tags**: `#AI copyright`, `#Meta Llama`, `#BitTorrent`, `#training data`, `#legal`

---

<a id="item-5"></a>
## [Google Retracts Cloud Blog Post Admitting AI Search Cut Publisher Clicks](https://www.aibase.com/news/33032) ⭐️ 7.0/10

Google apologized and pulled down a Google Cloud blog post on December 21, calling it an editorial error, after the post acknowledged that growing AI search use had sharply reduced click-through traffic to original sources. Google said the post was written by its Cloud Networking team for customers focused on specific AI agent crawling use cases, but was framed too broadly and did not reflect Google Search&\#x27;s guidance. The retraction spotlights the mounting tension between AI-powered search platforms and publishers who depend on referral traffic, and it raises questions about how transparent platform companies are when internal content touches on commercially sensitive admissions. Any such acknowledgment becomes evidence in the broader debate over how AI summaries redirect or eliminate the clicks that fund web content. The original post promoted tools such as Cloud CDN to condense text, lower transmission costs for AI crawlers, and improve citation efficiency — an approach that involves serving pre-rendered Markdown or llms.txt-style summaries directly to AI agents at the edge. Google insists the guidance applies only to specific AI agent crawling scenarios, not to Google Search itself, and withdrew the piece to avoid confusion.

aibase · AIbase · Dec 22, 10:01

**Background**: AI search products increasingly answer questions directly with generated summaries instead of sending users to source websites, a shift that has led to widely reported declines in outbound click traffic for publishers. Cloud CDN is Google Cloud&\#x27;s caching service that stores content at global edge locations, and it is now being marketed for AI use cases where sites serve condensed, machine-readable versions of pages to crawlers. Concepts like llms.txt are emerging conventions for telling AI crawlers which content to ingest, part of a broader effort by site owners to be cited by AI assistants rather than ignored.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/networking/make-your-website-ai-crawler-ready-with-cloud-cdn">Make your website AI-crawler ready with Cloud CDN | Google ...</a></li>
<li><a href="https://www.seroundtable.com/google-far-fewer-people-click-through-to-see-the-source-42804.html">Google Writes: Far Fewer People Click Through To See The Source</a></li>
<li><a href="https://www.digimau.com/llms-txt-ai-crawlers-guide-2026/">llms.txt in 2026: AI Crawler Setup Guide - digimau.com</a></li>

</ul>
</details>

**Tags**: `#AI search`, `#Google`, `#publishers`, `#web traffic`, `#content moderation`

---

<a id="item-6"></a>
## [Anthropic Reportedly Forecasts Self-Improving AI by Mid-2027](https://aa.com.tr/en/science-technology/anthropic-expects-self-improving-ai-to-emerge-by-mid-2027-report/4167654) ⭐️ 6.0/10

An Anthropic report reportedly forecasts that self-improving AI could emerge by mid-2027, according to a secondary news report from Anadolu Agency. The report describes AI systems that can meaningfully contribute to building more capable successors, rather than a specific product launch or model release. Timelines for self-improving AI are central to AI safety debates, because a system that accelerates its own successor development could compress the time available for alignment research, evaluation, and regulation. Anthropic is one of the leading frontier labs, so its forecasts are widely watched by policymakers, competitors, and investors planning around AI progress. The claim is a forecast rather than a demonstrated capability, and the secondary report gives little technical detail on what counts as self-improvement or which benchmarks would confirm it. Anthropic has signaled it treats the issue as a governance problem, having piloted a &\#x27;speed limit&\#x27; under which a new frontier model would face a 14-day waiting period during which it could be used for safety work but not capabilities research.

gdelt · aa.com.tr · Dec 22, 18:15

**Background**: Recursive self-improvement \(RSI\) refers to a process in which an AI system contributes to the development of more capable successor systems, which are in turn better able to build subsequent generations, creating a positive feedback loop. Anthropic has published working-paper analysis applying an economic model of RSI to interpret recent acceleration in its version of the Epoch Capabilities Index, an aggregate measure of AI performance. Interest in such forecasts has grown alongside tracker projects that collect and compare AGI timeline predictions from researchers and executives.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self-improvement - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/research/working-papers/2026-04">Recursive Self-Improvement and the Pace of AI Progress</a></li>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self -improvement \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI`, `#self-improving AI`, `#Anthropic`, `#AI safety`, `#AGI timelines`

---

<a id="item-7"></a>
## [U.S. Cyber Agencies Urge Faster Post-Quantum Cryptography Migration Amid AI Advances](https://news.google.com/rss/articles/CBMijwJBVV95cUxPRFU4dERIQ2t1WjB2OHQ3YlAzbk80bnJMeHM0X2JBU0lXLUYxZmVQQnpyMEVTMDhDLUlqOUxTUFlVZEdOckVmcWFFTXU1S2w5cFBvU1NrR1VTREE3czN0WjhqWk0tMzh4eWtraFBpVGQ3X043LWhSU0pfOVFBYmY2QzNybHA0Q1ZCYkxTUVVJODJsSmJPSHZUaUhWczZmMmRSRW5mMmNNbW02b2FsN2RyakZCbmY4R1pMR1lYQ2Y3NDdWUmxoa2ZrdlRvejhHMXlQWXpNU1FfTzhhXzNsM2tfa1ZvaXVtS0M0d2NJaXpScmd0WEJ4Y2FBWnJwVTAwRHJGY1JyM2RtQmdjMW0tQXpV?oc=5) ⭐️ 6.0/10

U.S. government cybersecurity agencies are reportedly pressing organizations to speed up their transition to post-quantum cryptography, pointing to rapid advances in artificial intelligence as a reason the migration can no longer be treated as a distant project. The development was reported by Inside Privacy, the privacy and cybersecurity law blog of law firm Covington &amp; Burling. The guidance signals that federal cyber agencies now frame post-quantum migration as an urgent operational priority rather than a long-horizon research topic, which affects any organization relying on RSA or elliptic-curve cryptography, including banks, cloud providers, critical infrastructure operators and government contractors. If AI progress compresses the timeline for cryptographically relevant quantum computers, the window for protecting long-lived sensitive data from &quot;harvest now, decrypt later&quot; collection shrinks accordingly. The item is a headline and link with no substantive body text, so it does not name the specific agencies involved \(for example CISA, NSA or NIST\), the recommended deadlines, or the technical measures being urged. For context, NIST finalized its first three post-quantum algorithms — ML-KEM for key encapsulation and ML-DSA and SLH-DSA for digital signatures — in August 2024, and actual migration requires inventorying cryptographic dependencies, planning hybrid modes during the transition period, and accepting larger key sizes, signatures and performance overhead.

google\_news · Inside Privacy · Dec 22, 18:35

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against attacks from a future quantum computer; today&\#x27;s widely used public-key schemes such as RSA and elliptic-curve cryptography would be broken by a sufficiently powerful quantum machine running Shor&\#x27;s algorithm. Because adversaries can already steal encrypted data and store it for later decryption — a strategy known as &quot;harvest now, decrypt later&quot; — data that must stay confidential for many years is considered at risk even before quantum computers arrive. NIST released its first finalized post-quantum standards in August 2024, and its National Cybersecurity Center of Excellence runs a migration project with industry and federal partners to help organizations find and prioritize vulnerable systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards">NIST Releases First 3 Finalized Post-Quantum Encryption Standards</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#AI`, `#policy`, `#government`

---

<a id="item-8"></a>
## [Nature Paper Proposes Sustainable Ecosystem Framework for Medical AI Implementation in Hospitals](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA3TEhDYkpQRjI4NjN1Qm16RkVpdm5ZZEVhbzVfd1B4QXNGZy12eWNjUGc4MUhGbnEwU2cxOTZqWkFld1E1X09hZFJ6UnNkZlM5Ql90cFV5YXdFTTV6M2tF?oc=5) ⭐️ 6.0/10

A Nature paper presents a framework for building a sustainable ecosystem for implementing medical AI within healthcare institutions, according to the available title and summary. Many medical AI tools struggle to move from pilots into routine clinical practice, so a framework focused on sustainable institutional ecosystems addresses the operational, governance, and lifecycle gaps that determine whether AI actually reaches patients. The provided item contains only the title and a link, so the paper&\#x27;s specific mechanisms, evidence base, and applicability across health systems cannot be verified from this summary; at this stage it is best understood as a framework proposal rather than a demonstrated clinical result.

google\_news · Nature · Dec 22, 18:40

**Background**: Medical AI refers to machine-learning and other AI systems used for diagnosis, triage, monitoring, or administrative support in healthcare. Getting such tools into routine use involves the full deployment lifecycle—local validation, monitoring, incident response, and decisions to restrict or discontinue use—not just model accuracy. Governance discussions increasingly emphasize that approval should be an ongoing capability rather than a one-time checkpoint.

<details><summary>References</summary>
<ul>
<li><a href="https://www.healthcareitnews.com/news/who-should-bear-liability-when-clinical-ai-goes-wrong">Who should bear liability when clinical AI goes... | Healthcare IT News</a></li>
<li><a href="https://www.beckershospitalreview.com/healthcare-information-technology/healthcare-doesnt-need-more-ai-governance-it-needs-better-ai-governance/">Healthcare doesn’t need more AI governance — It needs better AI ...</a></li>
<li><a href="https://www.arnia.com/ai-in-healthcare-from-diagnosis-to-deployment-what-engineering-teams-need-to-build/">AI in Healthcare - From Diagnosis to Deployment ... - Arnia Software</a></li>

</ul>
</details>

**Tags**: `#medical-ai`, `#healthcare`, `#ai-deployment`, `#clinical-ai`, `#systems-implementation`

---

<a id="item-9"></a>
## [US Spy Agencies Share Intelligence With Leading AI Firms Amid China Race](https://news.google.com/rss/articles/CBMitgFBVV95cUxNbnNGUW14b2c5RmZ2MG0tWUhiQnZmOXpjdXpBdEJnUDFuQi1NSTVUX0VMRGpZUExGTldKWV83ZVRVc01XQ0FDTnZHN0RJd3B0VlMxWFRDT3p3TnB4OWdhVzhNaTNNa20yUjFmRjBLdDFPWHAtU1RvLVZNMDZRMGkzSDVjd1RfbHQ3dXlXWEU2WDI1dzItVHFGODJCZmpINWdqOVp1VEJFcXExaVBFajljQi1rU3RGUQ?oc=5) ⭐️ 6.0/10

Bloomberg reports that US intelligence agencies are now sharing intelligence with top artificial intelligence companies as the United States races against China for AI leadership. The report frames the intelligence-sharing as a direct response to national security concerns tied to the AI competition. The arrangement signals that frontier AI labs are increasingly treated as part of the national security apparatus rather than ordinary technology vendors, blurring the line between commercial AI development and state intelligence work. It could shape how US labs prioritize threat detection, and it may accelerate a bifurcation of the global AI stack along US-China lines. The available report is a headline-level summary, so the specific agencies involved, the companies named, and the nature or classification level of the shared intelligence are not disclosed. The framing echoes earlier US government efforts to secure AI models against theft and sabotage, including the NSA&\#x27;s Artificial Intelligence Security Center, established in 2023, and congressional pressure over the risk of Chinese acquisition of sensitive model weights.

google\_news · Bloomberg.com · Dec 22, 19:56

**Background**: Frontier AI labs hold assets that are attractive to foreign intelligence services, including trained model parameters \(often called model weights\), research methods, infrastructure knowledge, and product roadmaps. Because training cutting-edge models costs enormous compute and capital, stealing weights could let a rival skip years of investment. In response, the US has built out AI-security institutions — the NSA announced its Artificial Intelligence Security Center in September 2023 to protect US AI systems from theft and sabotage — while lawmakers have pressed companies for data on any Chinese access to sensitive code. Intelligence sharing with private labs extends this model by giving companies state-derived threat information they would not otherwise see.

<details><summary>References</summary>
<ul>
<li><a href="https://aisecurityandsafety.org/en/organizations/nsa-aisc/">NSA AI Security Center — Secure deployment Government (Est. 2023)</a></li>
<li><a href="https://www.odni.gov/">Office of the Director of National Intelligence</a></li>
<li><a href="https://www.loo.ski/insights/frontier-ai-espionage-on-premises-control">Frontier AI Espionage Risk and On-Premises Control | Looski</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#national security`, `#US-China competition`, `#intelligence sharing`, `#industry news`

---

<a id="item-10"></a>
## [Kaiser Nurses Walk Out Over &\#x27;Untested, Unregulated&\#x27; AI in Hospitals](https://news.google.com/rss/articles/CBMivgFBVV95cUxOUlpCa2VzM1lFd0JsVlBMX3VZa1JZam5JcE5xWHduM0xPODJYbjM0blBBbnktSlJhcDJLSWUxbzlaVzRZVkZEcnA4ejNtYURTM2tVVWE2dWZ1WEZPOXJoMUF0cUpLSll3QmItVUtWc25QTkRXdE1mZEZZZTFJQVVjRTBnZzN1a0piMXI4VmpVMHE0YzFxNTM3TzBvNkw2TFU3MFB1UUhMLU9Kc0RPZ2ZxQklQMW9Nd2VsN183VUNR?oc=5) ⭐️ 6.0/10

Thousands of Kaiser Permanente nurses in California launched a 48-hour strike, with protesters carrying the message &quot;Patients are not guinea pigs&quot; to oppose what they describe as untested and unregulated AI systems being rolled out in hospitals. The walkout is the latest escalation of a dispute between the nurses&\#x27; union and Kaiser over algorithmic tools used for clinical decision support and for monitoring staff. This is one of the largest labor actions explicitly framed around clinical AI governance, showing that frontline clinicians—not just regulators or vendors—are becoming a de facto check on how fast AI enters patient care. It could pressure health systems toward formal AI review committees, clinician sign-off requirements, and transparency about which algorithms touch patient data. Nurses&\#x27; specific complaints include AI-driven workplace surveillance—Kaiser began piloting a tool in summer 2024 that attempts to assess empathy and tone in the voices of nurses and patients—alongside clinical decision support tools, many of which sit below the FDA&\#x27;s Software as a Medical Device \(SaMD\) oversight threshold because they augment rather than replace clinician judgment. Prior research has also flagged predictive algorithms such as the Epic Sepsis Model as lacking predictive power, underscoring the accuracy concerns behind the protest.

google\_news · www.the-independent.com · Dec 22, 16:01

**Background**: Software as a Medical Device \(SaMD\) is the FDA category covering software that performs a medical purpose on its own; the key factor is intended use, and AI tools that autonomously classify or diagnose generally require FDA clearance, while those that merely inform a clinician often fall below that threshold. This gap is exactly what nurses&\#x27; unions point to when they call hospital AI &quot;untested and unregulated.&quot; Kaiser Permanente nurses have protested AI deployments before, including an April 2024 rally outside Kaiser&\#x27;s San Francisco hospital under the slogan &quot;Trust nurses, not AI,&quot; and the current action extends those concerns to voice-analysis surveillance tools.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/kaiser-nurses-strike-ai-union-california-concerns-803d996affaf3bcfedfd927ed1dbe6dc">Kaiser Permanente nurses in California go on strike over AI ...</a></li>
<li><a href="https://calmatters.org/economy/technology/2026/07/kaiser-nurses-workplace-surveillance-ai/">Kaiser nurses say surveillance of them is undermining healthcare</a></li>
<li><a href="https://www.movo-x.com/what-is-fda-samd">What is FDA SaMD ( Software as a Medical Device)? · MOVO-X</a></li>

</ul>
</details>

**Tags**: `#healthcare AI`, `#AI regulation`, `#clinical safety`, `#labor action`, `#AI governance`

---