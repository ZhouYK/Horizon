---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10 23:02:42 +0000
lang: en
report: default
---

> From 98 items, 10 important content pieces were selected

---

1. [OpenAI releases textGrain watermarking with ~90% detection on unedited text](#item-1) ⭐️ 8.0/10
2. [Researchers claim proof of symmetric q-stability conjecture for Boolean functions, checked in Lean 4](#item-2) ⭐️ 8.0/10
3. [US Bipartisan TRACE Act Would Require KYC Checks on Open-Source AI Model Platforms](#item-3) ⭐️ 8.0/10
4. [TIME Reportedly Names Anthropic CEO Dario Amodei 2026 Person of the Year](#item-4) ⭐️ 8.0/10
5. [Cloudflare to Pull 1.1.1.1 Public DNS Out of Belgium on January 2, 2027](#item-5) ⭐️ 8.0/10
6. [Kimi to launch first Flash model with domestic chip inference support](#item-6) ⭐️ 7.0/10
7. [DeepSeek Reportedly Eyes Shanghai STAR Market IPO at ~$250 Billion Valuation](#item-7) ⭐️ 7.0/10
8. [YMTC Plans Four New Wuhan Fabs From 2027, Expanding to Seventh Plant](#item-8) ⭐️ 7.0/10
9. [Anthropic ends Claude Duet research preview, opens it to 150+ countries](#item-9) ⭐️ 7.0/10
10. [CAICT December LLM Benchmark: Claude Leads, MiniMax M4 the Only Chinese Model in Top 10](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI releases textGrain watermarking with ~90% detection on unedited text](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 8.0/10

OpenAI, together with researchers from the University of Pennsylvania and Yale, published a paper introducing textGrain, a text watermarking technique that detects roughly 90% of unedited watermarked GPT-5.4 output. The method has already been deployed for eligible ChatGPT and Codex text outputs in the EU, and API customers can voluntarily enable it on supported models. Reliable AI-text provenance matters as regulators and platforms push for labeling machine-generated content, and textGrain is notable because it is not just a research result but a technique OpenAI says is already running in production in the EU. If detection holds up on real outputs, it gives OpenAI, platform operators and auditors a practical way to attribute text to a model. Detection is highly fragile to editing: randomly deleting 20% of words drops the detection rate to 47.26%, though that still beats Google&\#x27;s SynthID-Text and Meta&\#x27;s TextSeal. The approach is described as entropy-calibrated, making the average sampling entropy an explicit, tunable budget that trades off text quality against watermark strength.

telegram · zaihuapd · Dec 10, 06:30

**Background**: Text watermarking works by subtly biasing how a language model samples its next token, so that the resulting text carries a statistical pattern that is invisible to readers but recoverable with the right secret key. Detection then scores a passage against that key to estimate whether it was produced by the watermarked model. Google DeepMind&\#x27;s SynthID has been applied to Gemini text, and Meta&\#x27;s TextSeal is a localized watermark designed for provenance and distillation detection, so textGrain is being benchmarked directly against these established systems.

<details><summary>References</summary>
<ul>
<li><a href="https://cdn.openai.com/pdf/e9508624-d767-41b6-a26d-e34ca798ada6/textgrain-entropy-calibrated-watermarking-for-language-model-text.pdf">textGrain technical report</a></li>
<li><a href="https://www.alphaxiv.org/abs/2610.textgrain-entropy-calibrated-watermarking">textGrain : Entropy-Calibrated Watermarking for Language Model Text</a></li>
<li><a href="https://github.com/facebookresearch/textseal">GitHub - facebookresearch/ textseal : Codebase for generation-time and...</a></li>

</ul>
</details>

**Tags**: `#AI watermarking`, `#OpenAI`, `#LLM provenance`, `#AI safety`, `#content detection`

---

<a id="item-2"></a>
## [Researchers claim proof of symmetric q-stability conjecture for Boolean functions, checked in Lean 4](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

Adel Javanmard, Vahab Mirrokni and David P. Woodruff posted an arXiv preprint on December 7, 2026 claiming to prove the symmetric q-stability conjecture for Boolean functions for all q in \[1/2, 9\] and all correlation values ρ in \[-1, 1\]. The paper states that the main theorem has been fully formalized in the Lean 4 proof assistant, with code released in a google-research GitHub repository. A proof covering the full range of q would be a substantive advance in Boolean function analysis, generalizing noise-stability results of the &\#x27;Majority is Stablest&\#x27; family that underlie hardness-of-approximation and dictatorship-testing arguments in theoretical computer science. The accompanying machine-checked Lean 4 formalization substantially raises confidence in a result that would otherwise take the community a long time to vet by hand. According to the summary, both endpoints q = 1/2 and q = 9 are tight and cannot be relaxed further, which is what makes the interval claim notable rather than partial. The result is so far only an arXiv preprint with no independent vetting or public discussion, and the specific identifier and theorem statements should be verified against the actual paper and repository.

telegram · zaihuapd · Dec 10, 08:30

**Background**: The symmetric q-stability of a Boolean function measures how sensitive it is to random perturbations of its input when the noise is applied through a q-ary symmetric channel; q = 2 recovers the classical noise stability used in the Majority-is-Stablest theorem of Mossel, O&\#x27;Donnell and Oleszkiewicz. A central claim in this line of work is that dictator functions \(which depend on a single coordinate\) maximize such stability among balanced functions, a statement formalized as the symmetric q-stability conjecture; earlier work on dictator local optimality and the Courtade–Kumar and Li–Médard conjectures used majorization of noise operators, hypercontractivity and computer-assisted checks to push toward it. Lean 4 is a dependently typed proof assistant and functional programming language whose small typechecking kernel verifies proof terms from first principles, and it has become a popular tool for machine-checking advanced mathematics.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2410.10147">Local Optimality of Dictator Functions with</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant ) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#theoretical computer science`, `#Boolean function analysis`, `#Lean 4`, `#formal verification`, `#arXiv preprint`

---

<a id="item-3"></a>
## [US Bipartisan TRACE Act Would Require KYC Checks on Open-Source AI Model Platforms](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 8.0/10

On December 9, US Representatives Josh Gottheimer and John Moolenaar introduced the bipartisan TRACE Act, which would require code and model hosting platforms such as GitHub and Hugging Face to perform KYC-style identity verification and registration on users who upload or download certain AI models, agents, and hacking tools linked to &quot;countries of concern&quot; such as China, Iran and North Korea, or models whose capability scale exceeds thresholds set by the Department of Commerce. Platforms that fail to comply could be fined up to $50,000, while violating individuals could face fines of up to $10,000. This is the first serious legislative attempt to extend financial-style KYC obligations into open-source code and model hosting, which would affect not just US companies but every developer, researcher and startup worldwide that uses these platforms. If enacted, it could add identity friction to routine model downloads, fragment the open-weight AI ecosystem, and set a precedent that other governments may copy. The bill covers both uploads and downloads, leaving the actual capability thresholds to be defined later by the Commerce Department, and the proposed penalties are small relative to the revenue of large platforms, so the real deterrent is likely compliance cost rather than fines. It is also unclear how the rules would apply to self-hosted mirrors, forks, torrents and re-uploads of model weights that have already left the original platform.

telegram · zaihuapd · Dec 10, 13:22

**Background**: KYC \(&quot;Know Your Customer&quot;\) is a standard banking compliance process in which institutions verify a customer&\#x27;s real-world identity before providing a service; the TRACE Act would transplant that model to developer platforms. Hugging Face is the dominant hub for open-weight AI models and datasets, while GitHub hosts a large share of the world&\#x27;s open-source code, so both sit at the chokepoints of open AI distribution. The bill also follows public remarks by Microsoft President Brad Smith, whose company owns GitHub, suggesting KYC-style verification for frontier compute.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/">Hugging Face – The AI community building the future.</a></li>
<li><a href="https://shuftipro.com/">Identity Verification , KYC , AML &amp; Fraud Prevention | Shufti</a></li>

</ul>
</details>

**Discussion**: Some open-source developers on forums worry that the bill would raise the barrier for individual research and development and restrict the free flow of open-source software, and they question how platforms would collect and store identity data. Others acknowledge the intent of preventing misuse of AI hacking tools, but argue that identity checks on downloads would punish ordinary users rather than determined attackers.

**Tags**: `#AI policy`, `#open source`, `#KYC regulation`, `#export controls`, `#AI governance`

---

<a id="item-4"></a>
## [TIME Reportedly Names Anthropic CEO Dario Amodei 2026 Person of the Year](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/?utm_source=twitter&amp;amp;utm_medium=social&amp;amp;utm_campaign=editorial&amp;amp;utm_content=101226) ⭐️ 8.0/10

According to the news item, TIME announced on December 10 that Dario Amodei, co-founder and CEO of Anthropic, was named its 2026 Person of the Year and will appear on the December 28 cover. The same report says Anthropic has completed a $1.5 trillion IPO, making roughly 5,300 employees wealthy, and that Amodei and six other co-founders each pledged 80% of their Anthropic equity to charity. If confirmed, the recognition would elevate Anthropic and its safety-focused AI agenda to mainstream prominence, signaling that frontier AI leaders have become central cultural and economic figures. The reported IPO and philanthropy pledges would also rank among the largest wealth-creation and charitable-pledge events in tech history, affecting employees, investors, and broader debates over AI governance and concentrated power. The item provides no independent confirmation, source links, or details on how the reported $1.5 trillion IPO valuation was structured, and TIME&\#x27;s Person of the Year is an editorial designation for influence rather than an award. The IPO figure and the 80% equity pledge should therefore be treated as reported claims until corroborated by primary sources.

telegram · zaihuapd · Dec 10, 13:56

**Background**: Anthropic is an AI company founded in 2021 by former OpenAI researchers, including Dario Amodei, and is known for the Claude family of large language models. TIME&\#x27;s Person of the Year is an annual editorial designation for the person or group deemed most influential in the news, not necessarily an honor. An IPO is the process by which a private company lists shares on a public exchange, creating liquidity and potential wealth for employees and early investors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/introducing-claude">Introducing Claude \ Anthropic</a></li>
<li><a href="https://www.platformer.news/anthropic-goes-public/">Anthropic goes public</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Dario Amodei`, `#TIME Person of the Year`, `#AI industry`, `#IPO`

---

<a id="item-5"></a>
## [Cloudflare to Pull 1.1.1.1 Public DNS Out of Belgium on January 2, 2027](http://1.1.1.1/) ⭐️ 8.0/10

Cloudflare announced that from January 2, 2027 it will stop offering its 1.1.1.1 public DNS resolution service to users located in Belgium, meaning Belgian IP addresses will no longer be able to resolve domain names through it. The move follows an order from the Brussels Commercial Court, requested by rightsholders DAZN and The 12th Player, that requires Cloudflare, Google and Cisco to block allegedly infringing sites through their public DNS resolvers under threat of fines of €100,000 per day; Cloudflare says it has appealed. This is one of the first cases where a major neutral public DNS resolver has chosen to exit an entire country rather than comply with a site-blocking order, extending copyright enforcement from ISPs to the infrastructure layer of the internet. Because the ruling treats open resolvers as liable intermediaries, it sets a precedent that could be copied by courts elsewhere, raising concerns about DNS-level censorship, net neutrality and the fragmentation of a globally uniform public DNS. Non-compliance carries a penalty of €100,000 per day, and the order reportedly allows dynamic blocking of pirated sports-streaming domains rather than a fixed list. Cloudflare has appealed the decision, so the withdrawal date is set far in advance; in the meantime, Belgian users would need to switch to another resolver, and Cisco&\#x27;s OpenDNS has reportedly also withdrawn from Belgium.

telegram · zaihuapd · Dec 10, 15:04

**Background**: A DNS resolver is the component that translates human-readable domain names such as example.com into the IP addresses devices need to reach a server; Cloudflare launched 1.1.1.1 in 2018 in partnership with APNIC as a free, privacy-focused recursive resolver, and it is widely used both directly and through apps and routers. Courts in Europe have long ordered internet service providers to block pirate sites, but those orders traditionally targeted local ISPs rather than third-party public resolvers. The Belgian case is notable because it applies the same logic to companies whose DNS service is a global, neutral utility, which is why Cloudflare argues it cannot practically filter results for one country without compromising the service.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/1111-withdrawal-from-belgium/">Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/1.1.1.1">1 . 1 . 1 . 1 - Wikipedia</a></li>
<li><a href="https://lawyerd.net/news/brussels-dns-blocking-dazn-google-cloudflare-opendns/">Belgium DNS blocking upheld: DAZN v Google, Cloudflare | Lawyerd</a></li>

</ul>
</details>

**Tags**: `#DNS`, `#Cloudflare`, `#internet-policy`, `#censorship`, `#net-neutrality`

---

<a id="item-6"></a>
## [Kimi to launch first Flash model with domestic chip inference support](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

According to a LatePost exclusive, Moonshot&\#x27;s Kimi is preparing to release its first lightweight Flash model, with an experience version already available; its activated parameters are only a fraction of the flagship K3.1 Pro&\#x27;s 104 billion activated parameters \(out of 2.8 trillion total\). If confirmed, the model would target DeepSeek-class inference speed and cost while running on T-Head and other Chinese accelerators, strengthening China&\#x27;s domestic AI chip software ecosystem and reducing reliance on Nvidia hardware for serving. It also frees up Nvidia B-series compute for training the next flagship, reflecting a broader industry push toward cheaper, faster inference. The Flash model is said to retain as much of K3&\#x27;s core capability as possible and to run efficiently on Nvidia H-series GPUs as well as domestic chips, but the report provides no architecture, benchmark, or pricing details and has not been officially confirmed by Moonshot.

telegram · zaihuapd · Dec 10, 10:49

**Background**: Kimi is the chatbot brand of Chinese AI startup Moonshot AI. The &\#x27;Flash&\#x27; label generally denotes a lighter, lower-latency model tier, as popularized by Google&\#x27;s Gemini Flash line. Modern large models often use Mixture-of-Experts \(MoE\) architectures, where only a subset of parameters—the &\#x27;activated parameters&\#x27;—is used per token, so a model with trillions of total parameters can still be cheap to serve. T-Head \(Pingtouge\) is Alibaba&\#x27;s in-house chip design unit, and its AI accelerators are part of China&\#x27;s push to build domestic alternatives to Nvidia GPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lanjinger.com/d/1787241536427589108">阿里吴咏铭： 平 头 哥 芯 片 训练 推 理 多样性 国 产 第一_资讯-蓝鲸财经</a></li>
<li><a href="https://www.cnblogs.com/muziji/p/19646237">一文读懂 MOE ：大 模 型 背后的&quot; 专 家 分工&quot;智慧 - 木子吉 - 博客园</a></li>

</ul>
</details>

**Tags**: `#AI/ML`, `#LLM inference`, `#Kimi/Moonshot`, `#domestic AI chips`, `#model efficiency`

---

<a id="item-7"></a>
## [DeepSeek Reportedly Eyes Shanghai STAR Market IPO at ~$250 Billion Valuation](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) ⭐️ 7.0/10

Reuters reported on December 10, citing people familiar with the matter, that DeepSeek plans to submit an application for a Shanghai STAR Market listing by February 6, 2027, with a target valuation of roughly $250 billion. The sources expect a mid-2027 debut if regulatory review moves quickly, though both the timetable and the valuation are said to be not yet finalized. A listing at that level would be one of the largest AI-related IPOs ever and a strong signal for China&\#x27;s domestic AI sector, giving public-market investors direct exposure to a leading Chinese model developer. It would also provide DeepSeek with a large pool of capital to fund compute and talent amid intensifying competition with established AI labs. The reported $250 billion target is far above the valuation of more than 600 billion yuan \(about $90 billion\) DeepSeek reached after its October 2026 funding round, and the report is single-sourced and unconfirmed by the company. The timeline hinges on regulatory approval speed, so both the filing date and the eventual listing window could slip.

telegram · zaihuapd · Dec 10, 12:15

**Background**: DeepSeek \(深度求索\) is a Chinese AI company known for openly released large language models that it trains at comparatively low cost, which brought it wide international attention. The STAR Market \(科创板\) is the Shanghai Stock Exchange&\#x27;s board for science and technology innovation companies, launched in 2019 with looser profitability requirements to make it easier for hard-tech firms to raise public capital. A STAR Market listing would therefore let DeepSeek tap domestic investors without going overseas.

<details><summary>References</summary>
<ul>
<li><a href="https://www.deepseek.com/">DeepSeek | 深度求索</a></li>
<li><a href="https://www.bilibili.com/video/BV1F4fiBmEHE/">五分钟搞懂 科 创 板 ：普通人布局硬 科 技的捷径_哔哩哔哩_bilibili</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#IPO`, `#AI industry`, `#China tech`, `#STAR Market`

---

<a id="item-8"></a>
## [YMTC Plans Four New Wuhan Fabs From 2027, Expanding to Seventh Plant](https://equity.jiji.com/market_watch/2026120800504) ⭐️ 7.0/10

Yangtze Memory Technologies \(YMTC\) plans to build four additional fabs in Wuhan starting in 2027, according to people familiar with the matter, which would bring the company up to a seventh fab. YMTC is China&\#x27;s largest NAND flash memory manufacturer. A major YMTC capacity expansion could significantly increase global NAND flash supply and pressure memory prices, potentially hurting competitors such as Kioxia Holdings. It also signals China&\#x27;s push to build domestic memory capacity and reduce reliance on foreign suppliers. The report says the new fabs would be completed successively from 2027 but does not disclose investment amounts, wafer capacity, or process technology, so the actual supply impact will depend on ramp timing and yields. Fabs are extremely capital-intensive facilities, and adding four would be a major undertaking for any memory maker.

telegram · zaihuapd · Dec 10, 15:53

**Background**: YMTC was established in Wuhan in July 2016 as an integrated device manufacturer focused on designing and manufacturing 3D NAND flash memory. NAND flash is non-volatile storage used in SSDs, smartphones, USB drives, and memory cards, where high capacity and low cost are important. A fab is a semiconductor fabrication plant where integrated circuits are manufactured, and modern fabs cost tens of billions of dollars to build. YMTC&\#x27;s plan to expand from its existing Wuhan base to as many as seven fabs would therefore be a notable increase in China&\#x27;s NAND production footprint.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ymtc.com/en/intro.html">Company Profile- YMTC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NAND_flash_memory">NAND flash memory</a></li>
<li><a href="https://en.wikipedia.org/wiki/Semiconductor_fabrication_plant">Semiconductor fabrication plant</a></li>

</ul>
</details>

**Tags**: `#YMTC`, `#NAND flash`, `#semiconductor manufacturing`, `#China tech`, `#supply chain`

---

<a id="item-9"></a>
## [Anthropic ends Claude Duet research preview, opens it to 150+ countries](https://x.com/claudeai/status/2131090969177334183) ⭐️ 7.0/10

Anthropic announced that Claude Duet, its proactive office agent, has graduated from research preview and is now available without a waitlist to Pro, Max, Ultra, and Team subscribers in more than 150 countries. Duet can look into connected tools such as email and calendar and start working on tasks without waiting for the user to issue an instruction. This marks Anthropic&\#x27;s shift from a limited, US-only waitlist experiment to a broadly distributed agentic product, putting it in direct competition with workplace agents from OpenAI and other major AI vendors. It also signals that proactive, background-working agents are moving from demos into mainstream paid subscription tiers. Duet is a separate app experience that uses your existing Claude account settings and counts against your plan&\#x27;s usage limits, and it is positioned to check in on connected apps periodically and ask for confirmation before acting on your behalf. Availability is still gated to the paid Pro, Max, Ultra, and Team tiers rather than the free plan.

telegram · zaihuapd · Dec 10, 18:51

**Background**: Claude Duet is Anthropic&\#x27;s &quot;proactive agent&quot; for work: instead of only answering when prompted, it sends a morning brief, preps you for meetings, flags things you may have missed, and drafts work you hand off, continuing even while you are away. It originally launched as a research preview limited to Pro and Max \(later Ultra\) subscribers in the United States, accessible only through a waitlist, and it runs on Anthropic&\#x27;s flagship Claude Opus 5.5 model. Anthropic&\#x27;s plan lineup spans Free, Pro, Max, Ultra, Team, and Enterprise tiers, so lifting the waitlist and adding 150+ countries substantially widens the product&\#x27;s reach.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/claude-duet-waitlist-lifted">Work has a new rhythm with Claude Duet | Claude by Anthropic</a></li>
<li><a href="https://claude.com/resources/articles/claude-duet">Introducing Claude Duet | Claude by Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/17631495-get-started-with-claude-duet">Get started with Claude Duet | Claude Help Center</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI agents`, `#product launch`, `#AI productivity`

---

<a id="item-10"></a>
## [CAICT December LLM Benchmark: Claude Leads, MiniMax M4 the Only Chinese Model in Top 10](https://finance.sina.com.cn/tob/2026-12-10/doc-inkcrnar8892524.shtml) ⭐️ 6.0/10

China&\#x27;s Academy of Information and Communications Technology \(CAICT\) released its December 2026 &quot;FangSheng&quot; large-model benchmark, with Anthropic&\#x27;s Claude Fable 5.2 taking first place overall at 70.95 points, followed by OpenAI&\#x27;s GPT-6.2 Astra and Google&\#x27;s Gemini 4 Carbon. MiniMax M4 ranked 10th with 61.5 points, making it the only domestic Chinese model in the top 10. This is an official benchmark from a Chinese government-affiliated research institute, so the ranking carries weight in domestic procurement and policy discussions, and it shows frontier US models still hold a clear lead over Chinese ones at the very top of the field. The fact that only one domestic model made the top 10 highlights both the gap and MiniMax&\#x27;s position as China&\#x27;s closest contender. CAICT said it ran 132 evaluations covering more than 30 domestic and international models or agents. It also flagged capability bottlenecks, noting that representative scores were 54.8% on research-grade complex reasoning but only 3% on frontier-exploration-level reasoning.

telegram · zaihuapd · Dec 10, 07:45

**Background**: CAICT \(中国信息通信研究院\) is a research institute under China&\#x27;s Ministry of Industry and Information Technology, and its &quot;FangSheng&quot; \(方升\) benchmark is one of the more closely watched domestic evaluation programs for large models. Benchmark suites like this typically score models across reasoning, coding, knowledge and agentic tasks, producing a single composite score that is easy to compare but hides per-task strengths and weaknesses. MiniMax M4, released on December 3, 2026, is a natively multimodal flagship with 2.74 trillion total parameters and 66 billion activated per token, supporting a million-token context window.

<details><summary>References</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45687">在花 科技圈 – Telegram</a></li>
<li><a href="http://sh.people.com.cn/n2/2026/1204/c134768-41770350.html">国产 大 模 型 再迎新进展 MiniMax M 4 发布</a></li>
<li><a href="https://openrouter.ai/zh-TW/compare/minimax/minimax-m3/minimax/minimax-m4">MiniMax M 3 與 MiniMax M 4 - AI 模 型 比較 | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#LLM benchmarks`, `#AI evaluation`, `#Claude`, `#GPT`, `#MiniMax`

---