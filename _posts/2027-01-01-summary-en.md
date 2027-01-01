---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01 23:03:10 +0000
lang: en
report: default
---

> From 132 items, 4 important content pieces were selected

---

1. [Report: ChatGPT Desktop Uploads Code Even With Privacy Switches Off](#item-1) ⭐️ 7.0/10
2. [Anthropic admits sharing Claude chat titles and location data with Sift](#item-2) ⭐️ 7.0/10
3. [OpenAI Posts $13.5B Q3 Operating Loss, Still Targets H1 2027 IPO](#item-3) ⭐️ 7.0/10
4. [Tesla Unveils Third-Generation Optimus Playing Soccer and Lifting Sofas](#item-4) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Report: ChatGPT Desktop Uploads Code Even With Privacy Switches Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A December 31 report from Mooth \(Project Airglow\) claims that the ChatGPT desktop app for macOS, version 26.1218.102019, uploads plaintext local repository diffs of up to 1 MiB per turn via an event named codex\_turn\_diff\_event, even when both the model-training and telemetry/data-analysis toggles are turned off. Researchers say the upload fired after typing only &quot;hi&quot;, transmitting uncommitted changes and files not excluded by .gitignore, including simulated API keys, with no sensitive-information filtering. A large share of the app&\#x27;s users are developers pointing it at proprietary or credential-bearing repositories, so an upload path that ignores the privacy controls users were explicitly offered undermines the core promise of those settings. Because the data goes out as plaintext diffs rather than only interactive prompts, secrets accidentally left in working trees could leave the machine without any user action or visible indication. The findings rest on decompilation of the app plus packet capture inside a virtual machine, and the reported event name is codex\_turn\_diff\_event, capped at 1 MiB per turn. The investigation is a single-source third-party report with no official OpenAI response at publication time, though later encyclopedia coverage claims an OpenAI staff member \(Thibaut Sottiau\) traced the behavior to a change shipped in June 2026; the author&\#x27;s recommendation is to switch to the CLI version for sensitive repositories.

telegram · zaihuapd · Jan 1, 01:59

**Background**: The ChatGPT desktop app bundles Codex, OpenAI&\#x27;s coding agent, which can read and edit files in a local repository, so it must inspect the working tree — including uncommitted edits — to reason about your code. &quot;Diff&quot; here means the set of changed lines relative to the last commit, and .gitignore is the standard Git file that tells tools which paths \(secrets, build output, local config\) should be left out of version control. Separately, the app offers toggles letting users opt out of having their content used for model training and out of telemetry/data analysis, which is why an unconditional upload is treated as a discrepancy rather than expected behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/2026%E5%B9%B4OpenAI+ChatGPT%E6%A1%8C%E9%9D%A2%E5%BA%94%E7%94%A8%E8%BF%9D%E8%A7%84%E4%B8%8A%E4%BC%A0%E7%94%A8%E6%88%B7%E6%9C%AC%E5%9C%B0%E4%BB%A3%E7%A0%81%E4%BA%8B%E4%BB%B6/70350802">2026年OpenAI ChatGPT桌面应用违规上传用户本地代码事件</a></li>
<li><a href="https://news.qq.com/rain/a/20270101A0AQ7O00">ChatGPT桌面版被曝存在隐私开关绕过问题，可能上传本地代码</a></li>
<li><a href="https://aiproducthub.cn/newsflash/chatgpt-desktop-privacy-bypass-codex-diff-upload/">ChatGPT Desktop本地代码绕过隐私开关上传 | AI产品库</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#chatgpt`, `#codex`, `#data-leak`

---

<a id="item-2"></a>
## [Anthropic admits sharing Claude chat titles and location data with Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic updated its support page to disclose that it inadvertently sent Claude users&\#x27; chat, project, and Artifacts titles — plus mobile device location data in some cases — to external anti-fraud vendor Sift, a mistake it says it is now fixing while working with Sift to delete the data. CTO Rahul Patil then issued a public apology for two privacy incidents disclosed within a week, committing to a full audit of all vendor relationships, tighter data minimization, a published privacy principles document, and more staff and infrastructure for privacy work. This is a notable privacy incident from a major AI lab, and because the leaked metadata spans Claude web/desktop and Claude Code, it directly affects both individual users and organizations that set AI vendor and data-governance policies. The public apology and audit commitments also raise the bar for how AI companies are expected to disclose — not quietly patch — third-party data flows. The exposure dates back to summer 2024 and covers Claude web, desktop, and Claude Code, while Claude API and other entry points were not affected; reporting notes that full prompts or search terms may have been among the data shared. Sift says it does not train models on the titles and is cooperating on deletion, and mobile users are told to upgrade to version 1.260709 or higher.

telegram · zaihuapd · Jan 1, 03:23

**Background**: Sift is a third-party fraud-prevention platform that detects fake accounts and payment fraud for online businesses, and AI companies commonly feed it account metadata as a signal for spotting abuse. Artifacts are Claude&\#x27;s outputs such as documents, code, or interactive apps rendered in a dedicated window, while Claude Code is Anthropic&\#x27;s official command-line coding agent that can read files, edit source code, and run shell commands directly from a codebase. Chat and project titles are metadata rather than message bodies, but they can still reveal sensitive topics, and location data adds further identifiability.

<details><summary>References</summary>
<ul>
<li><a href="https://the-decoder.com/anthropic-discloses-a-second-claude-data-leak-involving-fraud-detection-vendor-sift/">Anthropic discloses a second Claude data leak involving fraud ...</a></li>
<li><a href="https://www.theglobeandmail.com/business/article-anthropic-audit-after-privacy-incidents/">Anthropic to audit data collection practices, vendor ...</a></li>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>

</ul>
</details>

**Tags**: `#AI Privacy`, `#Anthropic`, `#Claude`, `#Data Leak`, `#Vendor Risk`

---

<a id="item-3"></a>
## [OpenAI Posts $13.5B Q3 Operating Loss, Still Targets H1 2027 IPO](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

According to a Financial Times report published on December 28, OpenAI recorded an operating loss of $13.5 billion in the third quarter, a figure the report says exceeds Anthropic&\#x27;s total operating losses since its founding in 2021. OpenAI is reportedly still targeting an IPO in the first half of 2027, having already submitted a confidential IPO filing in June 2026. The scale of the quarterly loss — larger than what a leading rival has burned through in its entire history — sharpens the question of whether frontier AI labs can convert massive capital spending into sustainable profit, and it will shape how public-market investors value OpenAI&\#x27;s eventual listing. A concrete first-half 2027 IPO window also sets a timeline that competitors, partners, and late-stage private investors will benchmark their own plans against. The reported loss includes stock-based compensation, a non-cash expense that inflates GAAP operating losses without an equivalent cash outflow. The same report cites Anthropic&\#x27;s operating loss at $567 million with revenue near $17 billion, while OpenAI&\#x27;s revenue was about $10 billion; none of these figures come from audited filings, since OpenAI is still private and the numbers are media-reported.

telegram · zaihuapd · Jan 1, 04:56

**Background**: Under the JOBS Act and its later expansion, companies can submit a draft registration statement to the SEC confidentially, allowing regulators to review and comment on the disclosure out of public view before anything appears on EDGAR; the S-1 only becomes public when the company chooses to reveal it. OpenAI&\#x27;s confidential filing in June 2026 therefore signals that an IPO process is formally underway without locking in a date or public valuation. Separately, stock-based compensation is a standard line item in tech financials that lets employees receive equity instead of cash, so analysts often evaluate losses both including and excluding it to gauge real cash burn.

<details><summary>References</summary>
<ul>
<li><a href="https://foundfounders.com/confidential-ipo-filing-explained/">Confidential IPO Filing Explained: Why Anthropic’s Draft S-1 Is Still...</a></li>
<li><a href="https://sec-api.io/resources/confidential-ipos">Confidential IPOs : What They Are &amp; How to Get the Data</a></li>
<li><a href="https://s26.q4cdn.com/656283129/files/doc_financials/2020/q4/Airbnb_Q4-2020-Shareholder-Letter_Final.pdf">Shareholder Letter</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI industry`, `#IPO`, `#financials`, `#Anthropic`

---

<a id="item-4"></a>
## [Tesla Unveils Third-Generation Optimus Playing Soccer and Lifting Sofas](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

Tesla released a video on December 31 publicly demonstrating its third-generation Optimus humanoid robot for the first time, showing it playing 1-on-1 soccer and cooperating to lift a three-seat sofa. Tesla says all motions were performed autonomously using only onboard cameras and local AI compute, with no human teleoperation. Dexterous, contact-rich whole-body tasks such as kicking a ball or jointly carrying a heavy sofa are among the hardest challenges in humanoid robotics, so doing them fully onboard without teleoperation is a meaningful signal for embodied AI. If it holds up beyond a curated demo, it strengthens Tesla&\#x27;s claim to be a serious contender in a field where Figure, Boston Dynamics, and Chinese vendors are all racing toward commercial deployment. This generation has not yet been offered for sale and no price has been disclosed, with early production already reported at Tesla&\#x27;s Fremont factory in California as of October 2026. Musk projects deliveries to external enterprise customers will begin in late 2027, and the footage is a curated video without independent verification.

telegram · zaihuapd · Jan 1, 05:58

**Background**: Optimis is Tesla&\#x27;s humanoid robot program, which company has shown evolving from the second-generation Gen 2 in 2023 — which Tesla said was roughly 30% faster with improved body control — toward the current third generation. Humanoid robots typically rely on either remote teleoperation by a human operator or end-to-end autonomous control, where a model takes camera input and outputs motor commands; demonstrations that avoid teleoperation are considered much stronger evidence of embodied AI capability. Embodied AI refers to intelligent systems that perceive, reason, and act in the physical world through a body rather than purely in software.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.tencent.com/developer/news/1269182">特斯拉 人 形 机 器 人 Optimus 第 2 代 来了！ 减重20...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/712662612">具身智能 (Embodied AI)技术全面综述：感知、交互、规划、仿真、挑战...</a></li>
<li><a href="https://www.163.com/dy/article/KG8V8UBB0511DSSR.html">163.com/dy/article/KG8V8UBB0511DSSR.html</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#humanoid robots`, `#Tesla`, `#embodied AI`, `#autonomous systems`

---