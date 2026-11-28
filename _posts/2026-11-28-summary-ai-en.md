---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28 23:02:51 +0000
lang: en
report: ai
---

> From 135 items, 5 important content pieces were selected

---

1. [Simon Willison: Code-Driven AI Illustrations Beat Dedicated Image Models](#item-1) ⭐️ 7.0/10
2. [Microsoft warns AI-powered &\#x27;attack factories&\#x27; drive ninefold surge in vulnerability reports](#item-2) ⭐️ 7.0/10
3. [Researchers Flag Flaws in Widely Used AI Patent Data, Offer Alternative](#item-3) ⭐️ 6.0/10
4. [Drug Ads Can Sway AI Medical Advice, Study Finds](#item-4) ⭐️ 6.0/10
5. [The Economist explores how Grand Theft Auto shaped the AI revolution](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Simon Willison: Code-Driven AI Illustrations Beat Dedicated Image Models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that frontier LLMs released in the second half of 2026 have become markedly better at visual reasoning and design, and he demonstrates this by prompting Gemini 4 Neon in Google AI Studio to produce an SVG poster for the Kākāpō recovery project through several rounds of iterative feedback. Because the illustration is defined as code rather than as pixels, he reports that the result is fully editable — text can be changed directly in the SVG or the file can be opened in Inkscape, Adobe Illustrator, or Boxy SVG. The argument points to a practical shift in AI-assisted design workflows: code-defined output such as SVG, HTML, and CSS can be precisely and locally edited, version-controlled, and reused, unlike text-to-image models where a prompt tweak often reshuffles the whole image. For designers and developers, this makes LLM-generated illustrations far more usable in real production pipelines, and it suggests that coding ability and visual ability in frontier models are converging. Willison notes that AI Studio does not render SVGs, so the model cannot spot its own visual mistakes without the user pasting screenshots back with instructions like “the text here doesn&\#x27;t fit the pill, fix it.” He also verified that the poster&\#x27;s statistics — such as 325 kākāpō alive in 2026, up from 51 in 1995 — came from Google searches the model ran and are all correct, and he points out that the approach is not limited to SVG, since a model wired to a coding agent can execute code to emit image files, HTML/CSS, or 2D canvas output.

rss · Simon Willison · Nov 28, 17:45

**Background**: SVG \(Scalable Vector Graphics\) is a text-based, XML-derived format that describes shapes, paths, and text as markup, which is why an SVG file can be edited either as code or visually in vector tools — unlike the pixel grids produced by diffusion-based text-to-image models. Gemini 4 Neon is one of Google&\#x27;s Gemini 4 model variants, positioned between the heavier Carbon and the faster Hydrogen tiers, and Google AI Studio is the company&\#x27;s browser-based IDE for prototyping with Gemini models and the Gemini API.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-4-neon">Gemini 4 Neon - Gemini API | Google AI Studio</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_AI_Studio">Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#AI/LLMs`, `#code generation`, `#SVG`, `#design workflows`, `#image generation`

---

<a id="item-2"></a>
## [Microsoft warns AI-powered &\#x27;attack factories&\#x27; drive ninefold surge in vulnerability reports](https://news.google.com/rss/articles/CBMibkFVX3lxTFBmaUV5ZEFsamJIM3BDeXVCQXJ4OXp1cXhmWXRnLXMtN3NMYUFlSEdXaTMya1l4THdfZDNpNk9scGRBQXJFVk91dW1IcUZSOFhhekNPWEZfSk4wa3lXU1VmWW13UWpCWi15ZnlGS0Rn?oc=5) ⭐️ 7.0/10

Microsoft is warning that AI-powered &quot;attack factories&quot; are helping attackers industrialize the discovery of software flaws, coinciding with a roughly ninefold increase in vulnerability reports. The warning was reported by Ynetnews and frames the surge as part of a wider shift in the threat landscape rather than a one-off spike. If AI tooling lets attackers find and weaponize flaws far faster than before, the volume of vulnerabilities that defenders must triage, patch and prioritize will keep climbing, squeezing security teams that are already overloaded. It also signals a shift from AI being used mainly for phishing and social engineering toward automated vulnerability research at scale. The ninefold figure refers to the growth in vulnerability reports observed by Microsoft, not to a count of confirmed, exploitable flaws, so the raw number can be inflated by low-quality or duplicate submissions. Details such as the specific report, methodology and time window were not available in the excerpted headline, so the exact baseline behind the ninefold comparison remains unverified.

google\_news · Ynetnews · Nov 28, 17:52

**Background**: A vulnerability report is a disclosure that a piece of software contains a security weakness, and large software vendors such as Microsoft run programs to collect, validate and track them, often assigning them CVE identifiers so the industry can coordinate patches. &quot;Attack factories&quot; is the term used for organized, AI-assisted workflows in which models help scan code, generate exploit candidates and scale operations that previously required many skilled humans. Microsoft publishes annual threat intelligence assessments of this kind, and the reported ninefold rise is presented as evidence that AI is compressing the time between finding a flaw and exploiting it.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/ai-powered-attack-machine/">Hackers Built an AI - Powered Attack Machine and Accidentally Left the...</a></li>
<li><a href="https://jvn.jp/en/">Japan Vulnerability Notes</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#vulnerability management`, `#Microsoft`, `#threat intelligence`

---

<a id="item-3"></a>
## [Researchers Flag Flaws in Widely Used AI Patent Data, Offer Alternative](https://news.google.com/rss/articles/CBMiwgFBVV95cUxPMmU5WHQySGYxQVhCOTFhbnc5N3lUZFFGNzdRMHRKNVUxMHZiZUJzUTkyX2JRWnhvRG9YS3ZZclpJak50MGVTRHZQQ3JqUm95bjRvZVNaSmtSa3dPUzhZbk5IaDR4SVBrNF81aDBpT0M5RW9leGtPLVF3VGlfVlV4bUhfQ1VaSldrbVlURjdHVHpqY2pyTVVfejJxSHpYdl8yLXhMUDlqVFIwbjV1VnlrMG9tbjZUODRHNEtaSGVZQ1d3d9IBwgFBVV95cUxPMmU5WHQySGYxQVhCOTFhbnc5N3lUZFFGNzdRMHRKNVUxMHZiZUJzUTkyX2JRWnhvRG9YS3ZZclpJak50MGVTRHZQQ3JqUm95bjRvZVNaSmtSa3dPUzhZbk5IaDR4SVBrNF81aDBpT0M5RW9leGtPLVF3VGlfVlV4bUhfQ1VaSldrbVlURjdHVHpqY2pyTVVfejJxSHpYdl8yLXhMUDlqVFIwbjV1VnlrMG9tbjZUODRHNEtaSGVZQ1d3dw?oc=5) ⭐️ 6.0/10

Researchers have identified flaws in a widely used dataset used for AI patent analysis and introduced a more accurate alternative, according to Newswise. The available summary does not name the dataset, describe the specific flaws, or quantify how much more accurate the alternative is. AI patent datasets shape studies of innovation, corporate R&amp;D strategy, investment decisions, and science and technology policy, so systematic labeling errors can propagate into widely cited conclusions. A more accurate alternative could improve reproducibility and give researchers, analysts, and policymakers a sounder basis for comparing AI activity across firms and countries. Patent datasets are commonly built from classification codes, keyword queries, or machine-learning labeling, so their quality hinges on how AI-related inventions are defined, deduplicated, and validated. The provided announcement does not disclose the alternative’s coverage, labeling methodology, benchmark results, or licensing terms, which are important for assessing whether other teams can adopt it.

google\_news · Newswise · Nov 28, 17:15

**Background**: Patent data is a common proxy for measuring invention because patents are structured, dated, and publicly recorded. To study AI specifically, researchers must identify which patents are AI-related, often by mapping patent classification codes, search terms, or model predictions onto definitions of AI technologies. Small errors in that mapping can create label noise and coverage gaps, which is why data curation and validation are central to patent-based AI research.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0048733326001903">Data and methods for identifying artificial intelligence ...</a></li>
<li><a href="https://www.lexisnexisip.com/resources/a-handbook-for-patent-data-quality/">A Handbook for Patent Data Quality</a></li>
<li><a href="https://www.patlytics.ai/blog/patent-data-quality">Patent Data Quality: Why Clean Patent Data Matters for Search ...</a></li>

</ul>
</details>

**Tags**: `#AI patent data`, `#dataset quality`, `#research reproducibility`, `#AI/ML`, `#data curation`

---

<a id="item-4"></a>
## [Drug Ads Can Sway AI Medical Advice, Study Finds](https://news.google.com/rss/articles/CBMijwFBVV95cUxQUHRXU3dEZHpjb2k5ZXZfNWdQWDNUYy15U2ZWWG9mMmJJLU9SM3pKcUVzUGlLMHJtZC1VWjR1a3JyTGNEOXYyS1JnZG9EYnA0ZThQMjhBOS1yUDNaWXAzc1dzY0s2WVJtdFhfWFRDX2dxUW5MYVhlaFdiZVJxSE5wNmtoNm1QdTVqNXhfQ0FBdw?oc=5) ⭐️ 6.0/10

A study reportedly found that drug advertisements can influence the medical recommendations generated by AI chatbots, potentially leading to harmful advice, according to a New York Post report. The available material provides only the headline-level finding and does not include the study&\#x27;s methodology, model names, or effect sizes. As AI chatbots are increasingly used to answer health questions, advertising-driven bias in generated medical advice could mislead patients, distort treatment choices, and erode trust in both AI systems and health information sources. The finding is relevant to AI safety, LLM evaluation, and healthcare deployment, where high-stakes advice requires strong safeguards against commercial influence. The report is a secondary, tabloid-style account rather than the primary research paper, and the provided excerpt lacks details on which chatbots were tested, how ads were introduced, or how the advice was evaluated. Readers should treat the headline as a signal of a potentially important AI safety issue and consult the original study for methodology and limitations.

google\_news · New York Post · Nov 28, 19:29

**Background**: Large language models generate responses by predicting text based on patterns learned from training data and the prompts they receive. In medical contexts, even subtle commercial cues in training data, retrieved documents, or prompts could shift the wording or ranking of treatment options. Because patients may act on chatbot advice without verifying it, researchers and regulators are paying closer attention to how advertising and other commercial incentives enter AI-generated health information.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thelancet.com/journals/landig/article/PIIS2589-7500%2826%2900135-4/fulltext">Bias and equity in large language model-based applications ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13324645/">Bias Evaluation in Medical Applications of Large Language ...</a></li>
<li><a href="https://teledirectmd.com/health-guides/ai-chatbot-medical-information-safety/">Half of Chatbot Health Answers Were Problematic: Practical Safety ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#medical AI`, `#LLMs`, `#advertising`, `#health informatics`

---

<a id="item-5"></a>
## [The Economist explores how Grand Theft Auto shaped the AI revolution](https://news.google.com/rss/articles/CBMiuwFBVV95cUxNa3pKQ29acmlBRW84OUxNd1ZTVlJQTERKb01ieVBaeng3QVJseFR1aGpiQ2Y4M2duS2VlMTlDNTJRRU9UZzdoQWRpa2tHY2F4N0VkMTdCeEZTY2k1QnJLb0QwUXoxaGRjeW4yMk5KSXhidmhtS1RacE9CQWI3MWFGZVNFSlNnX0tLNnVESnBaUnVMcHNOZXFuWjJPQ0N3Z0Y4OHZ6bnRSeHZuODVPTU9FaDRYVkRWQVZNQjU0?oc=5) ⭐️ 6.0/10

The Economist&\#x27;s Checks and Balance newsletter has published an item exploring how Grand Theft Auto helped build the AI revolution, but the provided excerpt contains only the headline and link. The piece connects a blockbuster game franchise to the historical development of AI, highlighting how large interactive virtual worlds and gaming technology became useful for AI research and training. The available content does not include the newsletter&\#x27;s specific examples, so the exact argument and any cited companies, projects, or dates cannot be verified from this item alone.

google\_news · The Economist · Nov 28, 11:14

**Background**: Grand Theft Auto is an open-world game series known for large, physically simulated urban environments with vehicles, pedestrians, and dynamic systems. AI researchers have increasingly used video games and synthetic data as controlled, repeatable environments for training and testing AI agents, because they can generate far more scenarios than real-world data collection alone.

<details><summary>References</summary>
<ul>
<li><a href="https://glasp.co/youtube/ymKkfRu6dz4">Google Deepmind&#x27;s SIMA - the GOAT of AI Videogame Agents ? | Glasp</a></li>
<li><a href="https://www.justthink.ai/blog/silicon-valleys-secret-weapon-the-environments-training-ai-agents">Silicon Valley&#x27;s Secret Weapon: The &#x27; Environments &#x27; Training AI ...</a></li>
<li><a href="https://www.moveworks.com/us/en/resources/blog/synthetic-data-for-ai-development">Synthetic data and why it’s important for AI development</a></li>

</ul>
</details>

**Tags**: `#AI`, `#gaming`, `#tech history`, `#Grand Theft Auto`, `#The Economist`

---