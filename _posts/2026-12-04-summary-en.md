---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04 23:03:53 +0000
lang: en
report: default
---

> From 252 items, 6 important content pieces were selected

---

1. [Qwen open-sources Qwen4-35B-A3B: native multimodal MoE with 3B active parameters](#item-1) ⭐️ 8.0/10
2. [Chrome to Stop Trusting ECDSA P-256 CA Certificates From March 15, 2027](#item-2) ⭐️ 8.0/10
3. [Trump Signs Bipartisan Law Easing Permitting for Power Plants and Transmission](#item-3) ⭐️ 6.0/10
4. [Anthropic Opens Public Beta of Terraform Provider for Claude Agents](#item-4) ⭐️ 6.0/10
5. [Douyin launches official CLI that lets AI agents operate user accounts](#item-5) ⭐️ 6.0/10
6. [Bill Gates Warns Anthropic, OpenAI and Musk&\#x27;s AI Firm Hold &\#x27;Unprecedented&\#x27; Power, Urges Government Oversight](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Qwen open-sources Qwen4-35B-A3B: native multimodal MoE with 3B active parameters](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

On December 4, the Qwen team released the weights of Qwen4-35B-A3B on ModelScope and Hugging Face under the Apache 2.0 license, allowing developers to download, deploy and use it commercially for free. The model is natively multimodal, built on a Mixture-of-Experts architecture with 35 billion total parameters, roughly 3 billion activated per inference, and support for a million-token context window. A permissively licensed, natively multimodal model that activates only about 3B parameters per token lowers the cost barrier for both inference and commercial deployment, which matters to teams building multimodal applications that previously relied on closed APIs. The Apache 2.0 terms and single-GPU quantized deployment make it especially attractive for startups and researchers who need on-premise or self-hosted multimodal capability. The headline 35B figure refers to total parameters, while only around 3B are activated per token through MoE routing, so real compute cost is closer to a small dense model than to a 35B one. The team says a quantized version runs on a single GPU, but the announcement itself ships no benchmark numbers, and the million-token context claim has not yet been independently validated.

telegram · zaihuapd · Dec 4, 02:50

**Background**: Mixture-of-Experts \(MoE\) is an architecture that combines many specialized sub-networks \(&\#x27;experts&\#x27;\) with a routing mechanism that activates only a small subset for each input, letting models scale total parameter counts without a proportional rise in compute. &\#x27;Native multimodal&\#x27; means the model was trained jointly on multiple modalities such as text and images from the start, rather than bolting a separate vision encoder onto a text-only model afterwards, which generally yields better cross-modal reasoning. A million-token context window means the model can ingest extremely long inputs — roughly the scale of a full book or a large codebase — in a single pass. Apache 2.0 is a permissive open-source license that allows modification, redistribution and commercial use with minimal restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://deepwiki.com/datawhalechina/unlock-deepseek/3-moe-%28mixture-of-experts%29">MoE ( Mixture of Experts ) | datawhalechina/unlock-deepseek | DeepWiki</a></li>
<li><a href="https://webiano.digital/knowledge-base/artificial-intelligence/multimodal-ai/native-multimodality/">Native multimodality – Artificial intelligence</a></li>
<li><a href="https://amritsharma.com/blog/million-token-context-window">One Million Token Context Window - Amrit Sharma</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#multimodal`, `#MoE`, `#open-source`, `#LLM`

---

<a id="item-2"></a>
## [Chrome to Stop Trusting ECDSA P-256 CA Certificates From March 15, 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team announced on December 3 that starting March 15, 2027, Chrome will stop trusting certificate authorities whose keys use ECDSA P-256, meaning any site whose certificate chain leads back to such a CA must obtain a new certificate or face a full-screen interstitial warning. On the same day, Mozilla said Firefox will change its TLS key-share preferences so that when hybrid post-quantum key agreement is unavailable, it prefers P-384 over P-256, citing NSA guidance to migrate to post-quantum cryptography immediately. This is a broad Web PKI trust-policy change: because P-256 is one of the most common elliptic curves used in CA keys, a large number of HTTPS deployments may need to re-issue certificates or change intermediates before the deadline. It also signals that browsers are now actively pushing the ecosystem toward post-quantum-ready cryptography rather than waiting for the quantum threat to materialize. The change targets CA keys in the certificate chain rather than leaf certificates themselves, and Google reportedly also plans to support Merkle Tree Certificates as part of the post-quantum transition. Mozilla&\#x27;s adjustment is a fallback ordering preference for TLS key share, so it affects key agreement \(ECDHE\) rather than certificate signatures, and only applies when a hybrid post-quantum scheme is not negotiated.

telegram · zaihuapd · Dec 4, 06:27

**Background**: HTTPS relies on a chain of trust in which certificate authorities sign certificates with their own keys; browsers ship a root store and refuse connections whose chains do not validate. ECDSA P-256 \(also called secp256r1\) is a widely used elliptic-curve algorithm for both certificate signing and TLS key agreement, valued for small keys and fast verification. Post-quantum migration refers to replacing or hybridizing the public-key algorithms that a future quantum computer could break; NIST has standardized ML-KEM, and TLS 1.3 hybrid key exchanges such as X25519MLKEM768 combine a classical ECDHE exchange with ML-KEM so that traffic stays safe if either one holds. P-384 is a larger elliptic curve that is part of the NSA&\#x27;s Commercial National Security Algorithm Suite, which is why it is being favored in the fallback path.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/">Google Chrome to block ECDSA P-256 CA ... - BleepingComputer</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/04/google-chrome-sets-march-15-2027-deadline-for-ecdsa-p-256-certificate-authority-changes/">Google Chrome Sets March 15, 2027, Deadline for ECDSA P-256 ...</a></li>

</ul>
</details>

**Tags**: `#Chrome`, `#TLS certificates`, `#ECDSA`, `#post-quantum cryptography`, `#web security`

---

<a id="item-3"></a>
## [Trump Signs Bipartisan Law Easing Permitting for Power Plants and Transmission](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 6.0/10

President Trump signed the bipartisan &quot;American Affordability and Jobs Act&quot; into law, shortening environmental review and permitting timelines for power plants, transmission lines and pipelines, and in principle barring later administrations from intervening in already-approved projects. The law also requires data-center operators to bear the full cost of the transmission capacity they use. Trump framed the move as a way for the United States to catch up with China on energy infrastructure buildout. Transmission and interconnection bottlenecks are now one of the tightest constraints on adding new generation and on connecting large loads such as AI data centers, so faster federal permitting could accelerate grid buildout in the US. At the same time, forcing data-center operators to pay full transmission costs shifts a burden that has historically been spread across all utility ratepayers onto the AI industry, potentially raising the cost of compute expansion. The law aims to shorten environmental reviews and permitting timelines and to prevent later administrations from reopening approvals, though it only does so &quot;in principle,&quot; leaving room for legal challenges. Environmental groups have criticized it as the biggest rollback of environmental protection in 60 years, and the full-transmission-cost provision for data centers echoes recent moves by regulators and utilities such as Dominion to assign grid upgrade costs directly to large loads.

telegram · zaihuapd · Dec 4, 01:20

**Background**: Under the National Environmental Policy Act \(NEPA\), major energy projects typically require environmental assessments or impact statements plus federal permitting, a process that can take years and is a central target of the permitting-reform debate in the 119th Congress, including changes to judicial review of agency decisions. In parallel, grid operators such as PJM and ERCOT have seen large-load interconnection queues surge, much of it from data centers, while the traditional US model has utilities build power lines and recover the costs through rates spread broadly across all customers.

<details><summary>References</summary>
<ul>
<li><a href="https://salatainstitute.harvard.edu/data-centers-ai-artificial-intelligence-grid-permitting-transmission-electricity-energy/">The data center boom is colliding with the grid’s hardest problems...</a></li>
<li><a href="https://bipartisanpolicy.org/explainer/permitting-101-nepa-reform/">Permitting 101: NEPA Reform • Bipartisan Policy Center</a></li>
<li><a href="https://www.utilitydive.com/news/ferc-nominees-hearing-senate-climate-gas-transmission/711085/">Senators press FERC nominees on climate, natural gas, transmission ...</a></li>

</ul>
</details>

**Tags**: `#energy policy`, `#infrastructure regulation`, `#data centers`, `#AI compute`, `#US politics`

---

<a id="item-4"></a>
## [Anthropic Opens Public Beta of Terraform Provider for Claude Agents](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 6.0/10

Anthropic has moved its Terraform provider into public beta, letting developers create and manage Claude managed agents, workspaces, and members by writing a single declarative configuration file. In the demo, one command provisions a workspace, members, and an agent after users set &\#x27;anthropics/anthropic&\#x27; as the provider. This brings infrastructure-as-code practices to AI platform resources, so teams already managing cloud infrastructure with Terraform can version, review, and roll out Claude agents and access control the same way they handle other systems. It signals AI vendors converging on mainstream DevOps tooling, which matters most for platform and MLOps teams running Claude at organizational scale. The provider supports plan-and-preview before apply, so changes can be reviewed before taking effect, and configuration can be version-controlled alongside the rest of a team&\#x27;s infrastructure. It is still an early public beta with a limited resource scope covering agents, workspaces, and members only, and Anthropic has not detailed the full schema or migration story.

telegram · zaihuapd · Dec 4, 04:35

**Background**: Terraform is HashiCorp&\#x27;s infrastructure-as-code tool: instead of clicking through consoles, you describe the desired end state of your systems in configuration files, and Terraform works out and applies the changes. Providers are separately distributed plugins that teach Terraform how to talk to a specific platform&\#x27;s APIs, so a new provider is how any product becomes scriptable and versionable. Claude managed agents are Anthropic&\#x27;s suite of composable APIs for building and deploying cloud-hosted agents at scale, previously configured through consoles or direct API calls.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.hashicorp.org.cn/terraform/language/providers">提供程序 - 配置语言 | Terraform | HashiCorp Developer - 技术教程</a></li>
<li><a href="https://platform.claude.com/docs/zh-CN/managed-agents/overview">Claude Managed Agents 概述 - Claude Platform Docs</a></li>
<li><a href="https://claude.com/resources/articles/claude-managed-agents">Claude Managed Agents: get to production 10x faster</a></li>

</ul>
</details>

**Tags**: `#terraform`, `#infrastructure-as-code`, `#anthropic`, `#claude`, `#ai-agents`

---

<a id="item-5"></a>
## [Douyin launches official CLI that lets AI agents operate user accounts](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md) ⭐️ 6.0/10

Douyin&\#x27;s open platform released an official cross-platform command-line tool \(douyin-open-cli\) for macOS, Linux and Windows, bundled with a separate &quot;Douyin AI Avatar CLI&quot;, that lets an AI agent connect to a user&\#x27;s Douyin account after a QR-code OAuth login and analyze posts, publish submissions, and handle comment interactions. According to coverage of the release, the toolset ships 9 modules and 37 commands, with every write operation requiring an explicit --yes confirmation. This is one of the first times a major Chinese short-video platform has shipped first-party agent-facing tooling rather than leaving automation to unofficial, reverse-engineered scripts, which could make compliant AI-driven account operation and content workflows far more accessible. It signals that platforms are beginning to design interfaces specifically for AI agents, a shift that will affect creators, marketing teams, and third-party social-media tool vendors. Authorization is reported to last only one day per QR-code login, meaning agents need frequent re-authorization and long-running unattended automation is limited. Coverage also notes that although the CLI can upload videos, reply to comments, fetch transcripts and export watch history, it does not yet expose core metrics such as play counts.

telegram · zaihuapd · Dec 4, 08:12

**Background**: A CLI \(command-line interface\) is a text-based way to drive software through typed commands instead of a graphical app, which makes it easy for AI agents to call programmatically. Douyin is the Chinese short-video app operated by ByteDance, and its open platform is the official gateway for third-party developers to access account and content capabilities. &quot;AI Avatar&quot; \(AI 分身\) refers to Douyin&\#x27;s digital-persona feature that can act on a creator&\#x27;s behalf, including generating voice or video content.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.csdn.net/aidoudoulong/article/details/171869393">抖音 CLI 正式上线，安装使用指南：扫码授权，让 AI Agent 直接帮你发...</a></li>
<li><a href="https://agihunt.info/e/1a23f4835f6b2736c725072b272">抖音官方CLI上线,Agent可接管账号运营(2026-12-04)· AGI Hunt</a></li>
<li><a href="https://www.toutiao.com/article/7715360858649510434/">抖音官方CLI上线：Agent扫码授权查数据做复盘 - 今日头条</a></li>

</ul>
</details>

**Discussion**: Discussion is thin, but the one notable comment flags that a single authorization lasts only one day, pointing to a real friction for anyone hoping to run persistent agent-driven automation on top of the tool.

**Tags**: `#douyin`, `#cli`, `#ai-agents`, `#automation`, `#social-media`

---

<a id="item-6"></a>
## [Bill Gates Warns Anthropic, OpenAI and Musk&\#x27;s AI Firm Hold &\#x27;Unprecedented&\#x27; Power, Urges Government Oversight](https://www.forbes.com/sites/maryroeloffs/2026/12/03/bill-gates-warns-of-anthropic-openai-and-elon-musks-unprecedented-power/) ⭐️ 6.0/10

In an interview published by The Economist on December 3, Bill Gates said the leaders of Anthropic, OpenAI and Elon Musk&\#x27;s AI company wield &quot;unprecedented&quot; power and that governments — not the companies themselves — should restrain it. He argued firms can no longer self-regulate AI and called on Congress to &quot;get ready and get smarter&quot; about the technology. The remarks add one of the tech industry&\#x27;s most recognizable figures to the growing push for formal AI regulation, lending credibility to calls for legislative oversight of a handful of frontier labs whose models increasingly sit inside government, defense and consumer products. If lawmakers act on such warnings, the compliance burden would fall on a very small number of companies that currently shape the direction of the entire AI ecosystem. Gates singled out cybersecurity, biosecurity and employment as his top three concerns, while also arguing that AI could help drive global child mortality close to zero — a cause his foundation has long championed. The interview offers no specific legislative proposal, and the piece is a short news summary without technical detail on how such oversight would be structured.

telegram · zaihuapd · Dec 4, 12:19

**Background**: Anthropic is a San Francisco AI public benefit corporation founded in January 2021 by former OpenAI researchers, including CEO Dario Amodei, and is known for its Claude family of large language models and its explicit focus on AI safety. OpenAI is the developer of ChatGPT and the original employer of many of Anthropic&\#x27;s founders, while Musk&\#x27;s AI venture began as xAI — maker of the Grok models — and, according to reports, was folded into SpaceX as SpaceXAI in 2026. Gates, the co-founder of Microsoft, now devotes most of his public work to the Gates Foundation&\#x27;s global health agenda, which explains his framing of AI risk alongside AI&\#x27;s potential to reduce child mortality.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anthropic">Anthropic - Wikipedia</a></li>
<li><a href="https://zh.wikipedia.org/wiki/SpaceXAI">SpaceXSI - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**Tags**: `#AI 监管`, `#AI 政策`, `#比尔·盖茨`, `#OpenAI`, `#Anthropic`

---