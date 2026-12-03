---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03 23:03:21 +0000
lang: en
report: ai
---

> From 187 items, 10 important content pieces were selected

---

1. [Tencent Hunyuan Hy4 series hits 100 trillion daily tokens, open-sources both models at 0.5 yuan per million input tokens](#item-1) ⭐️ 8.0/10
2. [AWS Partners with Anthropic and OpenAI to Bring Frontier LLMs On-Premise](#item-2) ⭐️ 7.0/10
3. [Meta Reportedly to Rent Tens of Billions in Google TPUs, Starting With Crux AI](#item-3) ⭐️ 7.0/10
4. [Datasette Charts plugin auto-suggests visualizations for any table or query](#item-4) ⭐️ 6.0/10
5. [Bernie Sanders Calls AI a &\#x27;National Emergency,&\#x27; Urges Pause and Superintelligence Ban](#item-5) ⭐️ 6.0/10
6. [NASA Releases BridgeRNA Open-Source AI Model for Spaceflight and Cancer Research](#item-6) ⭐️ 6.0/10
7. [Reuters: Chinese AI Models Help Find Encryption Flaws as Security Fears Grow](#item-7) ⭐️ 6.0/10
8. [Bank of England publishes 2026 AI Consortium report on financial AI risks](#item-8) ⭐️ 6.0/10
9. [FERC Issues First AI Compliance Guidance for Energy Traders and Large Loads](#item-9) ⭐️ 6.0/10
10. [Defence24: Russian Propaganda Already Surfaces in AI-Generated Answers](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Tencent Hunyuan Hy4 series hits 100 trillion daily tokens, open-sources both models at 0.5 yuan per million input tokens](https://www.aibase.com/news/32676) ⭐️ 8.0/10

Tencent announced that its Hunyuan Hy4 series surpassed 100 trillion tokens of single-day usage, and that both models in the series are now open-sourced. The company also set Hy4flash pricing at 0.5 yuan per million input tokens, an aggressively low rate for a large model API. Open-sourcing a flagship-class model alongside sub-yuan pricing puts direct pressure on DeepSeek, Alibaba&\#x27;s Qwen and other Chinese open-weight vendors, and lowers the cost floor for developers building on LLM APIs. The 100 trillion daily token figure is also a strong signal of how quickly inference demand is scaling in China&\#x27;s consumer and enterprise applications. Hy4 is a 770B-parameter mixture-of-experts model that activates around 49B parameters per token, supports vision and computer-use tasks, offers a 1M-token context window, and reports a 7.2% hallucination rate. Hy4flash is a lighter 220B-parameter MoE with roughly 12B active parameters, accepts text and image input, and keeps the 1M-token context, making it the cheaper high-throughput option.

aibase · AIbase · Dec 3, 11:01

**Background**: Mixture-of-experts \(MoE\) architectures split a large model into many specialized sub-networks and route each token through only a few of them, so a 770B-parameter model can run at the cost of a ~49B-parameter one — this is why total and active parameter counts are usually quoted together. &quot;Open-sourced&quot; here typically means open weights: the trained model files are published \(Tencent&\#x27;s Hy4-preview is available on Hugging Face\), so anyone can download, self-host and fine-tune it, though not necessarily with full training data or code. Token pricing is quoted per million tokens, the industry standard unit for comparing API costs, and input tokens \(what you send\) are usually far cheaper than output tokens \(what the model generates\).

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>
<li><a href="https://chinabizinsider.com/tencents-hunyuan-hy4-challenges-open-source-ai-with-770b-parameter-model/">Tencent Hunyuan Hy 4 : 770B Model Cuts Hallucinations 44%</a></li>
<li><a href="https://artificialanalysis.ai/models/tencent-hy4-flash">Tencent Hy 4 Flash - Intelligence, Performance... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-source`, `#Tencent Hunyuan`, `#AI pricing`, `#model release`

---

<a id="item-2"></a>
## [AWS Partners with Anthropic and OpenAI to Bring Frontier LLMs On-Premise](https://www.aibase.com/news/32691) ⭐️ 7.0/10

AWS is reportedly teaming up with Anthropic and OpenAI to let enterprises run frontier large models inside their own data centers for the first time, according to a report from AIbase. The arrangement would extend AWS&\#x27;s model-hosting relationships beyond its own cloud regions into customer-controlled facilities. If confirmed, this would remove a major blocker for regulated industries such as finance, healthcare and government that have resisted cloud-hosted AI over data-residency and compliance concerns. It also signals that cloud providers are repositioning from &quot;AI runs only in our cloud&quot; toward hybrid delivery, a shift that could reshape enterprise AI procurement and competition among AWS, Azure and Google Cloud. The report is headline-level only: no model versions, pricing, hardware requirements, availability dates or named launch customers were disclosed. Because frontier models are typically very large, running them in enterprise facilities would likely require substantial GPU capacity and raises open questions about whether weights, encrypted containers or vendor-managed appliances are involved.

aibase · AIbase · Dec 3, 16:01

**Background**: Frontier models are the most capable, general-purpose foundation models available, and they have conventionally been accessed through vendor APIs hosted in the provider&\#x27;s own cloud. On-premise deployment, by contrast, keeps the model and data inside a customer&\#x27;s own network, which is attractive for organizations that cannot send sensitive data to third-party endpoints. AWS already offers Anthropic&\#x27;s Claude models through Bedrock, and OpenAI models have increasingly appeared on AWS alongside Microsoft Azure, so this reported move would deepen those existing partnerships rather than create new ones from scratch.

<details><summary>References</summary>
<ul>
<li><a href="https://www.diuna.ae/post/frontier-model-enterprise-guide">What Counts as a Frontier Model</a></li>
<li><a href="https://www.booleanbeyond.com/solutions/private-llm-deployment">Private LLM Deployment India | On - Premise AI | Boolean &amp; Beyond</a></li>
<li><a href="https://mistral.ai/">Mistral | #1 in Sovereign AI: Frontier Open Models You Own</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#Anthropic`, `#OpenAI`, `#enterprise AI`, `#on-premise deployment`

---

<a id="item-3"></a>
## [Meta Reportedly to Rent Tens of Billions in Google TPUs, Starting With Crux AI](https://www.aibase.com/news/32688) ⭐️ 7.0/10

Meta is reportedly preparing to spend tens of billions of dollars renting Google Tensor Processing Units \(TPUs\), with Crux AI named as the first deployment partner in the plan. The claim, currently circulated at headline level without published contract terms, pricing, capacity figures or timelines, describes a large-scale expansion of Meta&\#x27;s AI compute capacity through Google silicon rather than Nvidia GPUs. If accurate, a deal of this size would mark one of the largest endorsements of Google TPUs by a hyperscaler that has historically relied on Nvidia GPUs, strengthening TPU&\#x27;s position as a credible alternative for frontier-scale training and inference. It would also add meaningful demand pressure to an already tight AI compute supply chain and could shift bargaining power among chip vendors, cloud providers and large AI labs. Notably, the report frames the arrangement as renting rather than buying, which points to Google Cloud&\#x27;s TPU rental model \(Cloud TPU pods billed while nodes are in a READY state\) as the likely delivery mechanism, avoiding the capital expense of building custom silicon. Caveats abound: the item provides no contract value breakdown, no chip generation \(e.g. Trillium/Ironwood-class\), no datacenter locations, and no confirmation from Meta, Google or Crux AI, so the figures should be treated as unverified.

aibase · AIbase · Dec 3, 15:01

**Background**: TPUs are application-specific integrated circuits \(ASICs\) designed by Google specifically to accelerate neural network workloads, particularly the matrix multiplications that dominate deep learning; Google has used them internally since 2015 and has offered them to third parties through Google Cloud since 2018, supporting TensorFlow, JAX and PyTorch. Renting TPU capacity from Google Cloud has become an increasingly common way for AI companies to train large models and, especially, to lower the cost of inference. Crux AI is described in public listings as a newly formed, U.S.-based integrated AI infrastructure company that aims to deliver dedicated compute at industrial scale by combining power, facilities and hardware rather than selling discrete components.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tensor_Processing_Unit">Tensor Processing Unit - Wikipedia</a></li>
<li><a href="https://cloud.google.com/tpu/pricing">TPU Pricing | Google Cloud</a></li>
<li><a href="https://www.linkedin.com/company/cruxai-infra">Crux AI | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#Meta`, `#Google TPU`, `#AI infrastructure`, `#cloud computing`, `#semiconductors`

---

<a id="item-4"></a>
## [Datasette Charts plugin auto-suggests visualizations for any table or query](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 6.0/10

Simon Willison released Datasette Charts, a new plugin announced on December 2, 2026 as the second day of the Datasette Advent series, which automatically suggests chart types based on the shape of a Datasette table, view or SQL query. Every table, view and SQL query page now gets a &quot;Suggested charts&quot; panel at the top showing a row of thumbnails, best match first, each with a title and the reason it was suggested, and he published a video demo exploring iNaturalist brown pelican sightings with maps, line charts, bar charts, calendar heatmaps and box charts. Chart suggestions lower the barrier to exploring a dataset in Datasette, since users no longer need to know which visualization fits a given set of columns before getting a first look at the data. It is a meaningful ergonomic win for the Datasette community and open-data publishers who expose datasets through the tool, even though it is an incremental step within a niche ecosystem rather than a broad platform shift. The plugin can be installed with \`datasette install datasette-charts\` in the same environment as Datasette, and it works across tables, views and arbitrary SQL queries rather than only pre-configured datasets. Its suggestions are heuristic, driven by column types and data shape, so the panel offers candidates with stated reasoning rather than guaranteeing a single correct chart.

rss · Simon Willison · Dec 2, 23:59

**Background**: Datasette is an open-source tool created by Simon Willison, co-creator of Django, for exploring and publishing data; it serves databases such as SQLite as browsable, queryable web pages, and the original version requires a Python installation and some command-line comfort. Datasette has a plugin system that third parties extend with features like authentication, exports and visualization. A calendar heatmap is a chart that draws one colored cell per day laid out like a wall calendar, familiar from GitHub&\#x27;s contribution graph, and a box chart \(box plot\) summarizes a distribution through quartiles and outliers.

<details><summary>References</summary>
<ul>
<li><a href="https://pypi.org/project/datasette-charts/">datasette-charts · PyPI</a></li>
<li><a href="https://charts.datasette.io/">Datasette Charts: charts for any Datasette table, view or SQL ...</a></li>
<li><a href="https://nologin.tools/blog/3-free-browser-tools-no-login-hidden-gems/">3 Free Browser Tools That Do More Than You&#x27;d Expect... | nologin. tools</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#data-visualization`, `#plugins`, `#open-source-tools`, `#simon-willison`

---

<a id="item-5"></a>
## [Bernie Sanders Calls AI a &\#x27;National Emergency,&\#x27; Urges Pause and Superintelligence Ban](https://news.google.com/rss/articles/CBMi3AFBVV95cUxQbmphc2NOQkl6d3pYZG5qc0JDV3Z2ZHluTWJfbjJOR1QyM1B3Mm56VV9ranJZTmtyaFktejBpaml3Wlk4QnJ5eEFaQXk1Ri1PanBVU2h3Yjc1TmctRWRNSUQwbnpHNkVCQ1d1b2N3QUE1dWpRaGMyck1kTTUwci1wV29lMWp6enhKWk5KUzZCRGtwMDZRbTUxUkRYamlVUElsdllKMGl3TEQxYThyRnBxblNjREw4UTg4eUtKbUtVc19hWmIwSFFxQzI2Um1LT3B2aTFRSnBoazRiQUh5?oc=5) ⭐️ 6.0/10

On Dec. 2, Sen. Bernie Sanders \(I-VT\) spoke on the Senate floor and declared artificial intelligence a &quot;national emergency,&quot; calling on Congress to pass legislation that would pause advanced AI development and ban superintelligence outright. The remarks push the once-fringe &quot;pause AI&quot; and superintelligence-ban agenda into the mainstream of US federal politics, and a prominent senator framing AI as a national emergency could widen the policy window beyond transparency and safety-reporting bills toward outright development restrictions. That prospect matters directly to frontier labs, AI investors, and any company whose roadmap depends on continued scaling. The item is only a short social-media link and does not include the full speech text, a bill number, or a specific legislative vehicle, so it is unclear whether Sanders intends to introduce standalone legislation. Terms like &quot;advanced AI&quot; and &quot;superintelligence&quot; also have no settled legal definition, which makes any statutory ban difficult to draft and enforce.

google\_news · Facebook · Dec 3, 17:46

**Background**: Superintelligence generally refers to a hypothetical agent whose intelligence far surpasses the most gifted human minds; philosopher Nick Bostrom popularized the definition in his 2014 book as &quot;any intellect that greatly exceeds the cognitive performance of humans in virtually all domains of interest.&quot; Pause and moratorium proposals are among the most direct governance interventions for AI safety, aiming to slow or halt frontier development so that safety research, regulation, and societal preparation can catch up with rapidly advancing capabilities. Sanders, an independent from Vermont and a long-time progressive voice, is borrowing the &quot;national emergency&quot; framing typically reserved for wars, pandemics, or financial crises.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Superintelligence">Superintelligence - Wikipedia</a></li>
<li><a href="https://www.longtermwiki.com/wiki/pause-moratorium">Pause / Moratorium | Longterm Wiki</a></li>
<li><a href="https://pauseai.info/">We need to Pause AI</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI regulation`, `#AI safety`, `#superintelligence`, `#US politics`

---

<a id="item-6"></a>
## [NASA Releases BridgeRNA Open-Source AI Model for Spaceflight and Cancer Research](https://news.google.com/rss/articles/CBMilwFBVV95cUxPM0t6SjFRdHA5Y3FZaEx1VXpLVF9QZ05kQ2xFb0RweDVZaDlSWXdHdzlnbWdOakJ6NkJxMnhrQTg4RGFoemlBTHdMeng3LTR0MG9kZ0E3N2xGTjdpZi1kSmpOMGxxMkF0SXJwNlVfVUNNZ29qQWFDTlZMRHFkalpmekM0cTBxU0hsOFl5Zl9fS05DZlFCNFFj?oc=5) ⭐️ 6.0/10

NASA has released BridgeRNA, an open-source foundation model trained on human and mouse gene expression data, to support research into astronaut health during spaceflight and into cancer. The model is available for researchers to study how spaceflight affects astronauts, analyze patient survival outcomes, identify disease-linked genes, and predict drug sensitivity across cancer types. This gives academic and clinical researchers a freely reusable pretrained model for gene-expression analysis, lowering the barrier to biomedical AI work that would otherwise require large proprietary datasets and compute. It also ties two domains NASA cares deeply about — protecting astronaut health on long-duration missions and translating space-biology findings into Earth-based cancer research. BridgeRNA is a foundation model, meaning it is pretrained on broad gene-expression data and can be adapted to downstream tasks such as survival analysis, gene-disease association, and drug-response prediction rather than being built for a single benchmark. It is a research tool trained on human and mouse data, so its usefulness depends on how closely a researcher&\#x27;s data matches those species and tissue contexts, and it is not presented as a clinical diagnostic system.

google\_news · ExecutiveGov · Dec 3, 21:34

**Background**: A foundation model is a large AI model pretrained on broad data that can be fine-tuned for many specific tasks, the same pattern behind large language models but applied here to biological measurements. Gene expression data records how active each gene is in a cell or tissue, typically measured through RNA sequencing, and these patterns change in space due to microgravity and radiation as well as in cancer. NASA has long studied astronaut health on the International Space Station, and open-sourcing a model lets outside labs reproduce and extend that work without starting from scratch.

<details><summary>References</summary>
<ul>
<li><a href="https://science.nasa.gov/science-research/biological-foundation-model-open-source/">NASA Launches Foundation Model to Support Medical Research</a></li>
<li><a href="https://www.executivegov.com/articles/nasa-bridgerna-open-source-ai-model-spaceflight-cancer">NASA Introduces BridgeRNA AI Model for Biomedical Research</a></li>
<li><a href="https://mhealthspot.com/2026/12/nasas-bridgerna-brings-open-source-ai-to-gene-expression-research/">NASA&#x27;s BridgeRNA brings open-source AI to gene expression ...</a></li>

</ul>
</details>

**Tags**: `#NASA`, `#open-source AI`, `#spaceflight`, `#cancer research`, `#healthcare AI`

---

<a id="item-7"></a>
## [Reuters: Chinese AI Models Help Find Encryption Flaws as Security Fears Grow](https://news.google.com/rss/articles/CBMiwwFBVV95cUxORjc0MmRaTGdnTW1LTDVHWWxvQUdxcml5Q1lUV25RV19PMnF4aHdxZ1dpbXFpQTNvMGYxOHhBeFAyYjlfU3d0ZnZIY1poR0JDSmE3dFV3b1BMY1g4ZzdET1VGMGVURzE2XzdMN21ENDJJbkhQV3I1b2NhcWk4SnY3V053RW1HRURVNDhuTElRVUk0b0Z1Wms3Tzh5Q3RqZXdnN244T1I0OVRoeHBJUjN2MFhNVGFzRFFnLTFZOFdSYlFQLXc?oc=5) ⭐️ 6.0/10

Reuters reported that Chinese AI models are helping identify encryption flaws at a time of rising global concern about AI-enabled cyber capabilities. The report is presented at headline level and does not disclose which models, encryption schemes, or techniques were involved. If AI can systematically surface weaknesses in encryption, it could lower the barrier to cryptanalysis, shorten the window between vulnerability discovery and patching, and reshape security planning for enterprises, standards bodies, and governments. The advance also intensifies U.S.-China competition over AI models with offensive and defensive cyber capabilities. Public information so far is limited to the Reuters headline and summary, so it is unclear whether the flaws are implementation defects or weaknesses in the underlying cryptographic mathematics; that distinction is critical for assessing risk. Earlier AI-security research has mostly involved finding implementation bugs such as memory-safety errors and protocol flaws, while AI-assisted attacks on cryptographic mathematics remain a newer frontier.

google\_news · Reuters · Dec 3, 17:02

**Background**: Modern encryption protects online banking, messaging, and software updates by relying on mathematical problems believed to be hard to solve. AI-assisted cryptanalysis is an emerging field in which machine-learning models search for weaknesses in cryptographic designs or their implementations. Until recently, most AI security work focused on implementation bugs such as memory-safety errors and protocol mistakes, but researchers have begun reporting AI contributions to attacks on the underlying mathematics of some cryptographic schemes. Chinese AI models have also been narrowing the cyber-capability gap with leading U.S. models, according to Georgetown&\#x27;s CSET.

<details><summary>References</summary>
<ul>
<li><a href="https://cset.georgetown.edu/article/chinese-ai-models-narrow-cyber-gap-with-us-rivals/">Chinese AI models narrow cyber gap with US rivals</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-cryptanalysis-assumption-horizon-202610/">AI Cryptanalysis and the Cryptographic Assumption Horizon</a></li>
<li><a href="https://www.reuters.com/world/china/chinese-ai-model-carries-out-complex-cyberattacks-controlled-tests-researchers-2026-10-29/">Chinese AI model carries out complex cyberattacks in ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#encryption`, `#cryptanalysis`, `#China`

---

<a id="item-8"></a>
## [Bank of England publishes 2026 AI Consortium report on financial AI risks](https://news.google.com/rss/articles/CBMilAFBVV95cUxPOWFJM013TnR0YnZ6SVNWTWtRR0lSX1JIYmRRMUFUQ2I4Unp1aHZnQnoydGNMekQwemhJQXVBQVE5c3RHN1ZTa3M2eXc0cEQ0Z0VraWtQWUg5ZmpnQTQ2XzFiUC1kNE1fZjJOd3c2QVlLLVFXQVE0VTdLTFJZaFNmZ016QnMybzV4VUhPNU0tVjduQUxy?oc=5) ⭐️ 6.0/10

On 3 December 2026, the Bank of England published its Artificial Intelligence Consortium Report 2026, summarizing insights developed by Consortium members through workshops on explainability and transparency in generative AI, emerging AI edge cases, concentration risk, and the potential system-wide implications of AI adoption in financial services. The report signals that UK authorities are moving from general AI principles toward concrete supervisory thinking on where AI could amplify fragility in finance, particularly through vendor and model concentration. Its conclusions are likely to shape supervisory expectations for banks, insurers and fintechs deploying generative AI, and may inform parallel work at other central banks. The analysis is drawn from member workshops rather than new quantitative data or binding rules, so it functions as a dialogue and horizon-scanning output rather than formal guidance. The focus on explainability and transparency in generative AI, edge cases and concentration risk points to concerns about third-party model dependency and the difficulty of auditing opaque AI systems.

google\_news · Bank of England · Dec 3, 10:49

**Background**: The Bank of England and the Financial Conduct Authority established the Artificial Intelligence Consortium as a public-private platform to gather stakeholder input on the capabilities, development, deployment and use of AI in UK financial services. Such consortia complement the BoE&\#x27;s regular survey work and sit alongside international efforts, such as the Bank for International Settlements&\#x27; guidance on AI governance at central banks, which recommends adapting existing risk frameworks like the three lines of defence model.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bankofengland.co.uk/report/2026/artificial-intelligence-consortium-report-2026">Artificial Intelligence Consortium Report 2026 - Bank of England</a></li>
<li><a href="https://www.regulationtomorrow.com/2026/12/ai-consortium-report-2026/">AI Consortium Report 2026 - Global Regulation Tomorrow</a></li>
<li><a href="https://www.bankofengland.co.uk/research/fintech/artificial-intelligence-consortium">Artificial Intelligence Consortium | Bank of England – the UK ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#financial regulation`, `#central banking`, `#AI governance`, `#Bank of England`

---

<a id="item-9"></a>
## [FERC Issues First AI Compliance Guidance for Energy Traders and Large Loads](https://news.google.com/rss/articles/CBMikwJBVV95cUxObDhndDNzN2ZCZmFOV1ZGRDU1YlV4X1J2OE5IRVJqNnozLXpWQS1VdnZzMjg4OGxmN2VtczBJSTdvVlFMbjBneUE5VEh1MTV3NVdMMVdvVVZvTElEOFZ6a3JPVDhDSmZoX21tVEt2dkxQcDNPN0NRTFRpLXFUaW1uSmVnNXAzeGpGVlBhdk9ycHN4U1l1RFc2Y1FlMWNETUZWWjNHcEdsWGdzeE82Z0pQNUdmQndtNERPamZ4YUxBaVYzMklsM3pjRTliUDdGcDhVUmxpeWNvcHBCcE80ZTd3Y3RWMnJaLUoxZjJOcXJiSW93VXRSQko0VmQ0alFnX2FSTFNYbDlEbFRWdWdJeExjTml5WQ?oc=5) ⭐️ 6.0/10

The Federal Energy Regulatory Commission \(FERC\) has, for the first time, issued compliance guidance addressing how energy traders and large electricity loads may use artificial intelligence, as reported by Legal 500. The guidance marks the agency&\#x27;s first formal attempt to clarify how existing market rules apply when AI is used in trading and in large-load operations. This signals that AI in wholesale energy markets is moving from an unaddressed grey area into active regulatory scrutiny, which matters for trading firms deploying algorithmic or AI-driven bidding strategies and for data centers and other large loads whose demand increasingly shapes power markets. It sets an early precedent for how regulators may treat AI-driven conduct under existing market-integrity rules, potentially shaping compliance expectations well beyond the US. The document is framed as compliance guidance rather than a new binding rule, so it does not create a separate AI regulatory regime but instead explains how long-standing obligations — such as prohibitions on market manipulation, accurate reporting, and recordkeeping — apply to AI-assisted trading and load behavior. Notably, it covers both the trading side and the demand side \(large loads such as data centers\), reflecting FERC&\#x27;s recognition that AI affects markets from both directions.

google\_news · Legal 500 · Dec 3, 22:38

**Background**: FERC is the US federal agency that regulates the interstate transmission of electricity, natural gas and oil, and oversees wholesale electricity markets to ensure fair competition and just and reasonable pricing. &quot;Large loads&quot; in this context generally refers to very-high-demand customers — most prominently data centers, and increasingly AI training and inference facilities — whose rapid growth is reshaping grid planning and wholesale market operations. Energy trading has long been increasingly automated, but the spread of machine-learning models that can bid, schedule and respond to market signals raised open questions about accountability under existing anti-manipulation rules. FERC&\#x27;s guidance is an attempt to answer those questions without writing an entirely new rulebook.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ferc.gov/frequently-asked-questions-faqs-about-ferc">Frequently Asked Questions (FAQs) About FERC | Federal Energy ...</a></li>
<li><a href="https://www.georgetownclimate.org/articles/large-electric-loads-intro.html">Blog | “Large Electric Loads”: What They Are, Why They Matter ...</a></li>
<li><a href="https://www.esig.energy/reports-briefs/large-loads-markets-operations/">Wholesale Market Design and Operations for Systems with Large ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#energy markets`, `#compliance`, `#policy`, `#AI governance`

---

<a id="item-10"></a>
## [Defence24: Russian Propaganda Already Surfaces in AI-Generated Answers](https://news.google.com/rss/articles/CBMi5AFBVV95cUxQajRrU0l1VENqTnhXd3N5WEtSenNSSXU2SWdDOUdwbzh2RjhVcVFlUUFuTkRCOGJsaW8xa3gxQkYycHA2ZEtiWk42NU5reUt6SmJ6cG5NX2wzT3ZHZzVtdVVLZVNDTGs0d0QwTnd2cmMxSVFhZlFHcndybjFzeXI4SURqb01zTUg3ZU15Tm5LdDA3UmoxLUJXUy1xNno1UnNuLXF6WUhxRkNoM1QwVjV4LXlYbk84TkljMU9YQl9MZDlETGJXN3M0aDhlbFBiR2JlRkZjNnd5OEpQbk9YYmttTTB6dHQ?oc=5) ⭐️ 6.0/10

A Defence24.com report argues that Russia does not need to seize or operate AI models directly, because its propaganda narratives are already showing up in answers produced by AI chatbots and answer engines. The piece frames this as indirect influence achieved by shaping the web content that models learn from and retrieve, rather than by controlling any model provider. If AI answer engines repeat state propaganda, users who treat chatbot responses as neutral summaries lose a key check on information integrity, especially during elections and conflicts. The issue affects AI developers, platform operators and regulators, and fits a broader trend of treating training-data and retrieval poisoning as a core LLM security risk rather than a fringe concern. The report is journalistic analysis rather than a controlled experiment, so it does not quantify how often such narratives appear or isolate which mechanism is responsible. The plausible pathways are poisoned pre-training corpora, search-engine optimization of source pages that AI overviews cite, and manipulation of documents pulled in by retrieval-augmented generation.

google\_news · Defence24.com · Dec 3, 17:00

**Background**: Large language models learn statistical patterns from web-scale text, so whoever dominates the public web can indirectly shape what a model says, an attack class catalogued by OWASP as training data poisoning \(LLM03\) and later broadened to data and model poisoning \(LLM05:2026\). Many modern AI products also use retrieval-augmented generation, which pulls live web pages into the prompt at query time, creating a second, faster-moving attack surface via search-result manipulation. Research on LLM poisoning attacks has grown into a systematic field with its own threat models, and journalism experiments such as NPR&\#x27;s comparison of chatbots, AI summaries and traditional search suggest AI answers do not uniformly resist foreign propaganda.

<details><summary>References</summary>
<ul>
<li><a href="https://genai.owasp.org/llmrisk2023-24/llm03-training-data-poisoning/">OWASP LLM03: Training Data Poisoning</a></li>
<li><a href="https://genai.owasp.org/llm2026/llm052026-data-and-model-poisoning/">LLM05:2026 Data and Model Poisoning - genai.owasp.org</a></li>
<li><a href="https://www.npr.org/2026/08/30/nx-s1-5876436/chatbots-search-propaganda">How AI chatbots and AI overviews parse foreign propaganda : NPR</a></li>

</ul>
</details>

**Tags**: `#AI misinformation`, `#LLM security`, `#information warfare`, `#propaganda`, `#AI ethics`

---