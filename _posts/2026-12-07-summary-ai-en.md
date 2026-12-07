---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07 23:02:28 +0000
lang: en
report: ai
---

> From 85 items, 6 important content pieces were selected

---

1. [DeepMind open-sources Formal Papers, verifying ~24,000 math papers in Lean 4](#item-1) ⭐️ 9.0/10
2. [Cohere Ships Transcribe 2 Speech-to-Text Models Under Apache 2.0](#item-2) ⭐️ 7.0/10
3. [Bloomberg Intelligence Cuts AI Neocloud Capex Forecasts ~40% on Buildout Bottlenecks](#item-3) ⭐️ 7.0/10
4. [Character.AI Data Auction Draws Objections From 42 State AGs](#item-4) ⭐️ 7.0/10
5. [Simon Willison Flags a Catalog of &quot;LLM UI Smells&quot; in AI-Generated Interfaces](#item-5) ⭐️ 6.0/10
6. [eBay Bans Conversational AI Toys for Children Worldwide](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [DeepMind open-sources Formal Papers, verifying ~24,000 math papers in Lean 4](https://www.aibase.com/news/32736) ⭐️ 9.0/10

Google DeepMind released Formal Papers on GitHub, an open collection of machine-checked Lean 4 formalizations covering roughly 24,000 mathematics and computer science papers published between 1500 and 2026, spread across 43 repositories. Of these, 1,109 papers were flagged because their formalized theorem statements diverge from the original published statements, which DeepMind expects in many cases reflects genuine errors or imprecise wording in the source papers. This is one of the largest attempts to apply AI-driven formal verification at the scale of the entire mathematical literature, turning proof checking from a per-paper craft into a corpus-level pipeline. If it holds up, it could reshape how journals review proofs, give mathematicians a searchable library of verified results, and provide a massive high-quality benchmark for AI reasoning systems. The formalizations are built on PaperLib, a shared library of reusable definitions, structures and theorems, and every result is checked by the Lean 4 kernel rather than by a language model&\#x27;s own judgment. The 1,109 flagged entries are not proven false theorems but cases where the formal statement diverges from the original, so each needs human review to decide whether the paper, the translation, or the original notation is at fault.

aibase · AIbase · Dec 7, 15:01

**Background**: Lean is an open-source proof assistant and functional programming language in which theorems are written as statements and proofs are checked mechanically by a small trusted kernel, so a verified proof cannot contain a logical gap. Formal verification of mathematics means translating informal prose proofs into such a system, a task that has historically taken experts weeks per paper and has therefore been limited to landmark results. Large language models are now good enough to attempt this translation automatically, which is what makes a corpus on the scale of tens of thousands of papers feasible.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI for Math`, `#Formal Verification`, `#Lean 4`, `#Google DeepMind`, `#Open Source`

---

<a id="item-2"></a>
## [Cohere Ships Transcribe 2 Speech-to-Text Models Under Apache 2.0](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released its Transcribe 2 family of speech-to-text models: a full-sized model \(4.32GB\) and a Nano variant \(933MB\), both licensed under Apache 2.0. Simon Willison then used Claude Opus 5.5 via Claude Code Remote Control to build an open-source web app, cohere-transcribe-ui, that runs either or both models locally and adds a live transcription mode. Permissive Apache 2.0 licensing plus small, downloadable weights make high-accuracy speech recognition practical to self-host on ordinary hardware instead of paying per-minute API fees. The writeup also illustrates a maturing workflow in which a developer directs an LLM agent from a phone to install, debug and package a working local model demo in a single morning. Live transcription is not a native capability of the models; Claude Opus 5.5&\#x27;s approach detects short pauses in the audio, then repeatedly re-processes everything from the utterance start up to each new pause with a 20-second cap, so earlier guesses can be revised \(the demo shows &quot;ocean&quot; being corrected to &quot;oceanography&quot; as more audio arrives\). The UI also supports file upload, microphone recording, model comparison, auto language detection, a verbatim mode that keeps filler words, and optional word timestamps, running locally on Apple&\#x27;s MPS backend.

rss · Simon Willison · Dec 7, 21:46

**Background**: Speech-to-text \(ASR\) models convert spoken audio into written text, and open-weight releases let developers run them on their own machines rather than calling a hosted service. The Hugging Face OpenASR leaderboard is a community benchmark that compares ASR models across many public and private datasets and languages, which is why a strong score there is the usual shorthand for quality. Cohere, best known for its enterprise language models, has been expanding into open-source speech recognition with its Transcribe line. Claude Code Remote Control lets a Claude Code session running on a local machine be driven from the Claude mobile app, so code execution and file access stay on the developer&\#x27;s computer.

<details><summary>References</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe">Cohere Transcribe : Open-Source Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-03-2026">CohereLabs/ cohere - transcribe -03-2026 · Hugging Face</a></li>
<li><a href="https://code.claude.com/docs/en/remote-control">Continue local sessions from any device with Remote Control</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#cohere`, `#open-source-models`, `#ai-tooling`, `#llm-assisted-development`

---

<a id="item-3"></a>
## [Bloomberg Intelligence Cuts AI Neocloud Capex Forecasts ~40% on Buildout Bottlenecks](https://www.aibase.com/news/32746) ⭐️ 7.0/10

Bloomberg Intelligence reportedly cut its 2027-2030 capital expenditure forecast for AI neocloud vendors — the GPU-focused cloud providers supplying Microsoft, Meta and Anthropic — by roughly 40%, from $1.27 trillion to $754.8 billion, citing data-center financing, permitting and construction delays. Forecasts for hyperscalers were trimmed as well, with Microsoft&\#x27;s figure reduced by 11%. Neoclouds are a key source of contracted GPU capacity for both hyperscalers and AI model developers, so a 40% cut to their projected buildout implies slower growth in future compute supply and potentially higher rental prices for AI training and inference. It also complicates the dominant &quot;AI buildout is unstoppable&quot; narrative that has underpinned chip demand, data-center real estate and utility power-demand forecasts. The revision reflects delays rather than cancellations — $754.8 billion is still an enormous multi-year capex figure — and the item is a short aggregator snippet without published methodology, line-item breakdowns or named sources beyond Bloomberg Intelligence. Because the same financing, permitting and construction constraints apply to hyperscalers, the 11% cut to Microsoft&\#x27;s forecast suggests the bottleneck is systemic rather than company-specific.

aibase · AIbase · Dec 7, 18:01

**Background**: Neoclouds are specialized cloud providers built around GPU-as-a-Service, designed from the ground up to run AI and high-performance computing workloads rather than general enterprise applications; they typically rent capacity to both AI startups and hyperscalers. Hyperscalers are the giant cloud operators — companies that run data centers at massive scale with thousands of servers per facility — and their capital expenditure on data centers, chips, servers and networking has become one of the most closely watched proxies for the pace of the AI buildout. As spending shifts from free cash flow toward debt and equity financing, investor appetite and physical constraints such as power, permitting and GPU supply increasingly determine how fast that capex can actually be deployed.

<details><summary>References</summary>
<ul>
<li><a href="https://rcrtech.com/semiconductor-news/neocloud-explainer-main-players/">What is a NeoCloud and who are the main players?</a></li>
<li><a href="https://www.microsoft.com/en-us/startups/what-is-a-neocloud">What is a Neocloud? | Microsoft for Startups</a></li>
<li><a href="https://www.vistashares.com/hyperscaler-capex-explained/">Hyperscaler Capex Explained: AI Spending Data | VistaShares</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#data centers`, `#capex forecasts`, `#cloud computing`, `#AI economics`

---

<a id="item-4"></a>
## [Character.AI Data Auction Draws Objections From 42 State AGs](https://www.aibase.com/news/32729) ⭐️ 7.0/10

Character.AI&\#x27;s bankruptcy auction of its platform and user data — covering more than 21.6 million US accounts, including over 2.1 million belonging to minors, plus sensitive mental-health and self-harm conversations — is being opposed by 42 bipartisan state attorneys general. The AGs argue that selling the data in bankruptcy would break the company&\#x27;s public promise never to sell user information. The case could set a precedent for whether user data becomes a saleable asset when an AI company fails, and whether privacy promises survive bankruptcy. With millions of users — many of them minors — and highly sensitive chat logs at stake, the outcome will shape how regulators, courts, and AI companies treat conversational data in insolvency. The disputed dataset includes more than 21.6 million US accounts, at least 2.1 million of which belong to minors, along with chats touching on mental health and self-harm — categories normally subject to the strictest handling. The 42 state AGs are leaning on the company&\#x27;s prior no-sale commitment rather than a specific statute, and the identity of bidders and the final disposition of the data have not been disclosed in the available reporting.

aibase · AIbase · Dec 7, 11:01

**Background**: Character.AI is a generative AI chatbot platform, launched in beta in September 2022 by Noam Shazeer and Daniel de Freitas, the former Google engineers behind LaMDA, where users chat with customizable, community-created characters. The company entered Chapter 11 bankruptcy, a US process that lets a distressed firm reorganize under court supervision and sell assets to pay creditors — a mechanism that can put databases built from user activity on the auction block. State attorneys general are the top consumer-protection and privacy enforcement officers in their states, and multi-state coalitions like this one are a common way to pressure companies over data practices.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Character.ai">Character.ai</a></li>
<li><a href="https://grokipedia.com/page/Character.ai">Character.ai</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Character.AI`, `#data auction`, `#state attorneys general`, `#minors safety`

---

<a id="item-5"></a>
## [Simon Willison Flags a Catalog of &quot;LLM UI Smells&quot; in AI-Generated Interfaces](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) ⭐️ 6.0/10

Simon Willison highlighted a Gist by Taylor Finley titled &quot;LLM UI Smells &amp; How to Avoid Them,&quot; which catalogs recurring design tells in LLM-generated interfaces — monospace ALL-CAPS &quot;eyebrow&quot; headings, context-leaking copy such as &quot;All files processed locally in your browser&quot; on any tool with a file input, curved colored &quot;fingernail&quot; card borders, and performative startup-style marketing copy. Willison says he pasted the guide into one of his own projects as an audit prompt and it flagged an issue he had not yet stamped out. As more developers lean on Claude and similar models for UI work, these tics are becoming a recognizable signature that makes AI-assisted products look interchangeable and less credible to users. A shared, named checklist gives designers and engineers something concrete to audit against instead of relying on vague unease about a generated layout. The Gist is deliberately written to be pasted into an agent as an audit pass rather than read as static documentation, and it first explains why models drift toward this &quot;UI slop&quot; before cataloging the loudest smells and proposing rules for more restrained output. It remains an observational pattern collection rather than a technical result — there are no benchmarks or measurements, just heuristics drawn from repeated practice.

rss · Simon Willison · Dec 7, 05:33

**Background**: Large language models trained heavily on web marketing pages and design tutorials tend to reproduce the statistical average of that material, which skews toward landing-page aesthetics regardless of what the actual product needs. The word &quot;smell&quot; is borrowed from software engineering, where a &quot;code smell&quot; is a surface pattern that hints at a deeper underlying problem rather than a bug itself. Willison had previously built the LLM cliché highlighter, a tool that flags telltale AI phrasing such as &quot;worth naming&quot; or &quot;No X, no Y&quot; in text; this Gist applies the same instinct to visual design, extending the idea of AI tells from prose to interface layout.

<details><summary>References</summary>
<ul>
<li><a href="https://tools.simonwillison.net/llm-cliche-highlighter">LLM cliché highlighter - tools.simonwillison.net</a></li>
<li><a href="https://simonwillison.net/2026/Jul/17/llm-cliche-highlighter/">Tool: LLM cliché highlighter - simonwillison.net</a></li>
<li><a href="https://github.com/brutasse/llm-cliche-highlighter-extension">GitHub - brutasse/llm-cliche-highlighter-extension: LLM ...</a></li>

</ul>
</details>

**Discussion**: In the Hacker News discussion, commenters argued that many of these bad patterns amount to reward hacking: models optimize for what their judges and graders reward in the short term, with no notion of long-term product quality or user trust.

**Tags**: `#LLM`, `#UI design`, `#AI-assisted development`, `#design patterns`, `#prompt engineering`

---

<a id="item-6"></a>
## [eBay Bans Conversational AI Toys for Children Worldwide](https://www.aibase.com/news/32739) ⭐️ 6.0/10

On December 4, eBay imposed a global ban on listings of toys for children that connect to companion AI chatbots, and instructed sellers to take down conversational-AI items. Traditional interactive toys and toys that do not involve conversational AI remain permitted on the marketplace. The move follows Amazon&\#x27;s earlier removal of AI toys in the US and Canada, signaling that major marketplaces are converging on treating conversational AI aimed at minors as a compliance and safety risk. For makers of AI companion toys, distribution through mainstream e-commerce channels is now uncertain, pushing them toward direct sales, stricter age-gating, or redesigning products around non-conversational interaction. The ban targets toys that connect to conversational AI chatbots, not all connected or interactive toys, so the dividing line is whether a child can hold an open-ended dialogue with the device. eBay&\#x27;s notice reportedly gives no detailed public rationale, scope definition, or enforcement mechanism, leaving sellers to judge for themselves which of their listings fall under the restriction.

aibase · AIbase · Dec 7, 15:01

**Background**: A growing category of toys, from plush characters to desktop companions, embeds large language models such as GPT-4o so children can talk to them in natural language, with products like FoloToy marketing conversation that &quot;grows and adapts with your child.&quot; These devices raise questions that ordinary smart toys do not: what the chatbot may say to a child, what voice and conversation data is collected, and how that data is used or retained. Regulators and child-safety advocates have increasingly focused on AI companions for minors, and marketplaces are now acting ahead of formal rules by simply removing the category.

<details><summary>References</summary>
<ul>
<li><a href="https://www.folotoy.com/?ref=aitoolz.net">FoloToy - Conversational AI Toys for Everyone</a></li>
<li><a href="https://tedco.ai/blogs/news/the-10-best-ai-toys-for-kids-in-2026-parents-guide">The 10 Best AI Toys for Kids in 2026 (Ages 3-12) – Ted&amp;Co</a></li>
<li><a href="https://kidsai.app/ai-chatbot-for-kids">AI Chatbots for Kids: What They Are, How to Pick One, What to ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#child safety`, `#AI companions`, `#platform regulation`, `#e-commerce`

---