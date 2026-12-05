---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05 23:02:43 +0000
lang: en
report: ai
---

> From 124 items, 5 important content pieces were selected

---

1. [OpenAI and Anthropic Disclose AI-Found Weaknesses in Internet Cryptography](#item-1) ⭐️ 9.0/10
2. [MI6 Chief Says Agency Is Tracking Potentially Catastrophic AI Risks](#item-2) ⭐️ 7.0/10
3. [Mercado Libre Blocks ChatGPT, Claude and Perplexity From Shopping on Its Site](#item-3) ⭐️ 7.0/10
4. [Lawrence Lessig Argues AI-Shaming Is Inconsistent With Delegated Writing Norms](#item-4) ⭐️ 6.0/10
5. [Judge in Tumbler Ridge Orders Disclosure of ChatGPT Conversations](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI and Anthropic Disclose AI-Found Weaknesses in Internet Cryptography](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/) ⭐️ 9.0/10

OpenAI and Anthropic issued a joint statement saying that researchers at both labs, while testing unreleased models, separately found weaknesses in the underlying mathematics of some cryptography that protects the internet. They also strongly endorsed the government&\#x27;s call to accelerate the migration to post-quantum cryptography. It is rare for two competing frontier labs to coordinate a joint security disclosure, and the fact that AI models helped surface real cryptanalytic flaws signals that AI-assisted math research could compress the timeline on which deployed encryption is trusted. The statement&\#x27;s explicit backing of an accelerated post-quantum migration directly affects security engineers, standards bodies, and anyone maintaining long-lived encrypted systems or data. The statement stresses that the weaknesses are in the underlying mathematics and have always existed, that they do not affect NIST&\#x27;s post-quantum standards, and that they are not an immediate threat to the public; it also notes the findings are unrelated to Anthropic&\#x27;s recent lattice cryptography papers. The excerpt gives no algorithm names, attack complexity, or affected protocols, so the practical scope of the flaws remains undisclosed.

rss · Simon Willison · Dec 5, 18:13

**Background**: Most internet traffic is protected by public-key schemes such as RSA, Diffie-Hellman and elliptic-curve cryptography, whose security rests on the assumed hardness of problems like integer factoring and discrete logarithms; a mathematical advance that makes those problems easier undermines every protocol built on them. Separately, these schemes could theoretically be broken by a large quantum computer running Shor&\#x27;s algorithm, which is why NIST has been standardizing post-quantum cryptography — finalizing its first standards \(including lattice-based ML-KEM and ML-DSA\) in August 2024 — and why CISA and others urge organizations to migrate early. Lattice-based constructions are a leading PQC family because they appear resistant to both classical and quantum attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice_cryptography">Lattice cryptography</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum-cryptography`, `#AI-labs`, `#security`, `#OpenAI-Anthropic`

---

<a id="item-2"></a>
## [MI6 Chief Says Agency Is Tracking Potentially Catastrophic AI Risks](https://www.darlingtonandstocktontimes.co.uk/news/national/26792212.mi6-tracking-potentially-catastrophic-risks-linked-ai---spy-chief/) ⭐️ 7.0/10

The head of MI6, the UK&\#x27;s Secret Intelligence Service, stated publicly that the agency is actively tracking risks linked to artificial intelligence that could prove potentially catastrophic. The remark frames advanced AI as a national-security concern being monitored by a foreign intelligence service rather than only a technology-policy issue. When a foreign intelligence agency publicly names AI as a potential catastrophic risk, it signals that governments are moving AI from a regulator-and-industry conversation into the core of national security planning. This is likely to strengthen arguments for tighter scrutiny of frontier model development, AI supply chains, and state-linked AI capabilities in the UK and among its allies. The public statement is a high-level policy signal and does not include technical specifics such as which AI capabilities, thresholds, or threat scenarios MI6 is tracking, nor what mitigation or monitoring measures are in place. Readers should treat it as a directional statement about intelligence priorities rather than a detailed risk assessment.

gdelt · darlingtonandstocktontimes.co.uk · Dec 5, 21:30

**Background**: MI6, formally the Secret Intelligence Service, is the UK&\#x27;s foreign intelligence agency, responsible for gathering intelligence overseas and advising government on threats. &quot;Catastrophic AI risk&quot; is a term used in research and policy to describe scenarios in which AI systems could cause harm on a global scale — for example through malicious use, accidents, or loss of human control — rather than the more everyday concerns of bias or job displacement. Academic and non-profit groups have organized these risks into categories such as malicious use, AI race dynamics, organizational risks, and rogue AI, and have pressed governments to build monitoring and mitigation capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Catastrophic_risk">Catastrophic risk</a></li>
<li><a href="https://arxiv.org/pdf/2306.12001">An Overview of Catastrophic AI Risks</a></li>

</ul>
</details>

**Tags**: `#AI risk`, `#national security`, `#intelligence`, `#AI policy`, `#MI6`

---

<a id="item-3"></a>
## [Mercado Libre Blocks ChatGPT, Claude and Perplexity From Shopping on Its Site](https://www.infobae.com/tecno/2026/12/05/mercado-libre-prohibe-a-chatgpt-claude-y-perplexity-entrar-a-su-sitio-para-comprar-por-los-usuarios/) ⭐️ 7.0/10

Mercado Libre, Latin America&\#x27;s largest e-commerce platform, has reportedly moved to block AI assistants including ChatGPT, Claude and Perplexity from accessing its website to browse and purchase on behalf of users. The restriction targets agent-style traffic rather than ordinary human shoppers, effectively shutting AI tools out of its storefront and checkout flow. This is one of the clearest examples yet of a major marketplace opting out of the emerging AI-agent shopping model, and it signals that agent access will be negotiated site by site rather than assumed. If other large retailers follow, AI assistants&\#x27; promises to shop, compare and book on a user&\#x27;s behalf could hit a wall precisely at the merchants that matter most. The block is aimed at automated agents that need real browser sessions, cookies and saved payment methods to complete a checkout, which is exactly where bot detection and rate limits bite. Details remain thin on whether Mercado Libre is using robots.txt directives, Cloudflare-style bot management, or its own detection, and whether official partner integrations might be exempted.

gdelt · infobae.com · Dec 5, 21:30

**Background**: AI &\#x27;agents&\#x27; are models such as ChatGPT, Claude and Perplexity that can take actions in a browser — opening pages, filling forms, clicking checkout — rather than just answering questions. Sites have long used robots.txt, a plain-text file at the domain root formalized as RFC 9309, to tell crawlers what they may fetch, and bot-management services now let operators set separate policies for search crawlers, training crawlers and &\#x27;agent&\#x27; traffic. As AI firms push from reading the web toward acting on it, merchants worry about fraud, scraping, checkout abuse and losing control of the customer relationship, so blocking agent traffic has become a common defensive move.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/10/06/the-next-hurdle-for-ai-agents-getting-websites-to-let-them-in/">The next hurdle for AI agents: getting websites to let them in</a></li>
<li><a href="https://www.layer3labs.io/guides/why-websites-block-ai-agents">Why Websites Block AI Agents: Causes and Workarounds</a></li>
<li><a href="https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/">AI Crawler and Agent access policies · Cloudflare bot ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#e-commerce`, `#web access control`, `#ChatGPT`, `#anti-bot policy`

---

<a id="item-4"></a>
## [Lawrence Lessig Argues AI-Shaming Is Inconsistent With Delegated Writing Norms](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) ⭐️ 6.0/10

In a quote republished by Simon Willison under the heading &quot;Against AI-shaming,&quot; legal scholar Lawrence Lessig argued that society readily accepts powerful people delegating their writing, speaking and speech preparation to staff, yet refuses the same privilege to ordinary people who use AI. He concludes that if the relatively powerless are to be shamed for using AI, consistency demands that the relatively powerful be shamed for using staff. The argument reframes AI-shaming from a question of individual authenticity into a question of privilege, suggesting that the stigma around AI-assisted writing enforces a double standard between those who can afford human help and those who cannot. This matters for workplaces, schools and academia, where judgments about acceptable AI use are currently being codified into formal policy. The remarks come from Lessig&\#x27;s post on X and are presented as an extended quote rather than a full essay, so the argument is sweeping and rhetorical rather than backed by data; it also leaves open the harder question of where legitimate delegation ends and undisclosed AI use begins.

rss · Simon Willison · Dec 5, 06:14

**Background**: Lawrence Lessig is a Harvard Law School professor and the founder of Creative Commons, long known for work on how law and technology interact. &quot;AI-shaming&quot; is a term that emerged with the spread of generative AI, describing the criticism or dismissal of people who use AI to produce text or other content — a stigma documented in academia, where AI-assisted writing is often treated as a threat to authenticity. Lessig&\#x27;s comparison draws on the older, widely accepted practice of ghostwriting and staff-drafted speeches for executives and politicians.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawrence_Lessig">Lawrence Lessig</a></li>
<li><a href="https://link.springer.com/article/10.1007/s10439-024-03582-1">AI Shaming: The Silent Stigma among Academic Writers and ...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#AI-shaming`, `#Lawrence Lessig`, `#social norms`, `#privilege`

---

<a id="item-5"></a>
## [Judge in Tumbler Ridge Orders Disclosure of ChatGPT Conversations](https://www.lejournaldejoliette.ca/actualites-nationale/tumbler-ridge-une-juge-ordonne-la-divulgation-des-conversations-sur-chatgpt/42114) ⭐️ 6.0/10

A judge in Tumbler Ridge, British Columbia has ordered that a party&\#x27;s ChatGPT conversations be disclosed as part of a legal proceeding, making the chatbot&\#x27;s chat logs subject to production in court. The ruling is being reported as one of the first local instances where a judge has explicitly compelled the handing over of AI chat history rather than merely allowing it as evidence. The order signals that courts are starting to treat AI chat logs like emails, text messages, or search histories — routine discoverable material rather than a special category of data. That has direct implications for anyone who uses consumer chatbots for sensitive personal or professional matters, and for organizations whose employees paste confidential material into ChatGPT. The reporting comes from a small local outlet and does not detail the underlying case, the scope of the production order \(full history versus specific conversations\), or whether OpenAI itself was served with any request. In practice, disclosure depends on whether the conversations still exist: ChatGPT retains chats on OpenAI&\#x27;s servers until a user deletes them, and even deleted conversations are typically kept in back-end systems for a limited period before purging, while Temporary Chat is designed not to appear in history at all.

gdelt · lejournaldejoliette.ca · Dec 5, 21:30

**Background**: In civil litigation, parties must generally hand over documents and data relevant to a dispute during the discovery process, and courts have increasingly been asked to decide whether chatbot transcripts fall under that obligation. ChatGPT, OpenAI&\#x27;s chatbot, stores conversation history tied to a user&\#x27;s account and, unless a user opts out, may use those conversations to improve its models, which is why chat logs can surface in legal disputes. Courts evaluating such records typically apply ordinary authentication and evidence rules — asking who actually typed the prompts and whether the record is a faithful copy — much as they would with emails or text messages.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/your-ai-chats-just-became-evidence-court-heres-what-nobody-yuce--6h4le">Your AI chats just became evidence in court . Here&#x27;s what nobody is...</a></li>
<li><a href="https://factually.co/fact-checks/justice/admissibility-ai-chat-logs-evidence-authenticity-voluntariness-standards-8b6cdd">Have Courts Admitted AI Chat Logs as Evidence , and Wha...</a></li>
<li><a href="https://onyri-sanitize.com/blog/is-it-safe-to-upload-documents-to-chatgpt">Is It Safe to Upload Documents to ChatGPT ? · ONYRI Sanitize</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#ChatGPT`, `#law enforcement`, `#legal precedent`, `#data disclosure`

---