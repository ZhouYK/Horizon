---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24 23:02:37 +0000
lang: en
report: default
---

> From 71 items, 5 important content pieces were selected

---

1. [Tencent Hunyuan Open-Sources Hy4.1 flash: 220B MoE With Strong Computer-Use Skills](#item-1) ⭐️ 7.0/10
2. [Reuters: Dreame&\#x27;s State-Funded Expansion Ends in Shelved IPO and JD.com Bailout](#item-2) ⭐️ 7.0/10
3. [Developer of 70k-star DSH-Go says GitHub auto-filter wrongly banned his account](#item-3) ⭐️ 6.0/10
4. [Android QQ 9.5.5 beta adopts ITGSA VoIP Service Kit for call wake-ups](#item-4) ⭐️ 6.0/10
5. [OpenAI Adds Sound Generation to ChatGPT and Codex for Paid Users](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Tencent Hunyuan Open-Sources Hy4.1 flash: 220B MoE With Strong Computer-Use Skills](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

On December 24, Tencent&\#x27;s Hy team released and open-sourced Hy4.1 flash, a 220-billion-parameter mixture-of-experts model that activates only 12 billion parameters per token and supports image-text input with a 1-million-token context window. It reaches a 74.9% success rate on the OSWorld 2.1 computer-use benchmark, a 6.8 percentage-point improvement over Hy4 flash, while keeping the same pricing. The release puts an open-weight model near the frontier of computer-use agents, a capability that underpins AI tools able to actually operate software and desktops rather than just answer questions. Achieving the gains at unchanged pricing signals that Chinese labs are competing hard on cost-efficiency and agentic capabilities rather than raw parameter counts. The flagship Hy4 was also updated in the same announcement, with reduced over-thinking and lower token consumption at an unchanged price. The 12B active parameters keep inference cheap enough for high-volume office and agent workloads, though the 220B total still implies substantial memory requirements to host the full model file.

telegram · zaihuapd · Dec 24, 07:34

**Background**: Mixture-of-experts \(MoE\) models split their weights into many sub-networks and route each token through only a few of them, so the headline &\#x27;total parameters&\#x27; describes how much the model knows while &\#x27;active parameters&\#x27; determines how much compute any single token touches. OSWorld is a benchmark that measures whether an AI agent can complete realistic, multi-step computer tasks such as navigating applications and manipulating files, with version 2.1 raising the bar toward longer-horizon workflows. A 1M-token context window lets a single request hold an entire codebase or a long document set at once instead of relying on retrieved fragments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.benchmarkalmanac.com/benchmarks/osworld-2-1/">OSWorld 2 . 1 leaderboard and scores... | Benchmark Almanac</a></li>
<li><a href="https://theneuralbase.com/mixture-of-experts/learn/beginner/total-parameters-vs-active-parameters/">Total parameters vs active parameters | Mixture Of Experts ...</a></li>
<li><a href="https://broadrouter.com/blog/million-token-context-window-guide/">1 M - token context window - when it helps and what it costs</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-source`, `#MoE`, `#agents`, `#Tencent Hunyuan`

---

<a id="item-2"></a>
## [Reuters: Dreame&\#x27;s State-Funded Expansion Ends in Shelved IPO and JD.com Bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing roughly 20 sources including former employees, reports that Dreame has shelved its planned Hong Kong IPO \(its last round valued it at about RMB 70 billion\), shut down its satellite, EV and aviation units, and cut staff from about 23,000 to 13,000 in four months after RMB 14.2 billion in local state-fund pledges dried up. On December 22, JD.com said it would inject capital into the company to help it restore continuity of operations. The case is a rare, detailed look at how Chinese hardware companies can build sprawling &\#x27;hard tech&\#x27; portfolios on local government guidance-fund money, and how quickly that model unwinds when funding approvals tighten. It raises governance questions for investors and policymakers about subsidy dependence, related-party fund structures, and the credibility of IPO pipelines built on state capital. Per Reuters and Chinese financial media, Dreame&\#x27;s affiliated manager Sky Factory \(天空工场创投\) runs 29 funds with about RMB 25.2 billion under management across more than 10 cities, with 23 of the funds backed by local governments and many portfolio companies linked to Dreame; former staff said government money was treated as an &\#x27;alternative revenue source,&\#x27; and CEO Yu Hao reportedly demanded employees press Suzhou officials for free support, while asking an aviation unit with no aircraft to open a China–US route before CES in January 2027. JD.com has not disclosed the size of its investment, though it said it conducted due diligence and will also add channel support.

telegram · zaihuapd · Dec 24, 10:17

**Background**: Local government guidance funds \(政府引导基金\) are vehicles in which municipal or provincial governments act as limited partners, typically requiring the fund manager to invest a multiple of the state money back into local companies or lure portfolio firms to register locally — a requirement known as the &\#x27;boomerang investment ratio&\#x27; \(返投比例\). Such funds proliferated after 2015–2016 and became a major source of capital for Chinese hardware and &\#x27;hard tech&\#x27; startups, but they are vulnerable to sudden slowdowns when local fiscal priorities or approval rules tighten. Dreame is a Chinese hardware maker best known for robot vacuums and cordless appliances, which under Yu Hao expanded ambitiously into satellites, electric vehicles and aviation on the back of this funding model.

<details><summary>References</summary>
<ul>
<li><a href="https://www.toutiao.com/article/7641221810251399690/">追觅系背后“天空工场创投”：29只基金规模超200亿元，几乎都有地方国资...</a></li>
<li><a href="https://m.21jingji.com/article/20261222/herald/ca1543a8553dc4c10a2cfcb312ee9752.html">京东决定注资追觅科技 帮助其缓解当前的资金压力 - 21财经</a></li>
<li><a href="https://news.qq.com/rain/a/20230616A032V900">政府引导基金返投困境：升也不是，降也不是_腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#China tech industry`, `#corporate governance`, `#state capital &amp; subsidies`, `#IPO`, `#investigative journalism`

---

<a id="item-3"></a>
## [Developer of 70k-star DSH-Go says GitHub auto-filter wrongly banned his account](https://x.com/cccch1mneyyyy/status/2135719558799556920) ⭐️ 6.0/10

On December 23, Chimney, the developer of the 70k-star open source project DSH-Go, reported that GitHub&\#x27;s automated spam filter banned his account without any warning email, taking the repository offline so its page now returns a 404. He says tens of thousands of users can no longer download, update, or clone the repo, and he has filed a restoration request while publicly asking GitHub for a human review. The incident highlights how a single automated moderation decision on a code-hosting platform can instantly cut off a large open source project and its downstream users, a platform-governance and supply-chain risk that is growing as AI agent tooling draws huge developer audiences. Because GitHub hosts the canonical repository and distribution channel for most OSS projects, opaque false-positive bans can break dependency resolution, CI pipelines, and community trust overnight. DSH-Go is a free, open source, unofficial community Android client built on DeepSeek Harness that can run agent runtimes such as Claude Code on a phone or remote-control a PC, and the developer notes that model requests go directly to whichever provider the user configures. The claim comes from a single developer statement reposted via a Telegram aggregator, with no independent confirmation or documented GitHub response yet.

telegram · zaihuapd · Dec 24, 00:30

**Background**: DeepSeek Harness \(DSH\) is DeepSeek&\#x27;s preview-stage agent framework, built around composable plugins for working with documents, spreadsheets, code, and scheduled tasks; a &quot;harness&quot; in this sense is the layer that keeps an AI agent on track while it performs multi-step work, similar in role to the runtimes inside Claude Code or Cursor. DSH-Go is a community client that either installs Ubuntu, Node.js, and a DSH runtime on the phone \(local mode\) or connects to a PC or server over SSH / DSH Remote \(remote mode\). GitHub applies automated spam and abuse filters to accounts, and false positives can suspend an entire account along with every repository it owns, which is why GitHub maintains a separate appeal process.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ccch1mneyyy/dsh-go">GitHub - ccch1mneyyy/dsh-Go: dsh-go — DeepSeek Harness Claude ...</a></li>
<li><a href="https://blog.csdn.net/2601_96207100/article/details/170920379">【独家】dsh-Go 使用教程：手机运行的 2 种模式、接入 API 与 8 条安...</a></li>
<li><a href="https://www.deepseek.com/harness/">DeepSeek Harness | Explore the limits of intelligence</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#github`, `#platform-moderation`, `#developer-community`, `#ai-agents`

---

<a id="item-4"></a>
## [Android QQ 9.5.5 beta adopts ITGSA VoIP Service Kit for call wake-ups](https://www.ithome.com/0/876/314.htm) ⭐️ 6.0/10

Tencent&\#x27;s Android QQ pushed a grayscale \(limited beta\) build of version 9.5.5 that, according to a LibChecker snapshot, now integrates the Golden Standard Alliance \(ITGSA\) VoIP Service Kit call framework. With this integration, the system can wake QQ&\#x27;s process and display the incoming-call UI even after the app&\#x27;s background process has been cleared, so users no longer need to launch the app manually first. QQ is one of China&\#x27;s largest messaging apps, so its adoption is a strong signal that the OEM-backed VoIP Service Kit is moving from specification to real-world deployment, and it could pressure other apps such as WeChat to follow. The framework standardizes CallKit-style, system-managed call wake-ups across Chinese Android OEMs, reducing the need for apps to keep a persistent background process just to receive calls. The integration was spotted via LibChecker, an open-source Android tool that inspects the libraries and SDKs bundled in APKs, rather than through an official Tencent announcement. The capability is currently limited to a grayscale build of 9.5.5, with the report saying it is expected to reach all users in subsequent official releases; no benchmarks, call-flow details, or device compatibility lists were provided.

telegram · zaihuapd · Dec 24, 02:16

**Background**: The VoIP Service Kit is a standardized VoIP call management interface launched by the Mobile Intelligent Terminal Ecosystem Alliance \(ITGSA, known in Chinese as 金标联盟\) in August 2025; the alliance is a non-profit industry body jointly founded by leading Chinese smart terminal makers such as OPPO, vivo, Xiaomi, Honor, and Lenovo. Apps that integrate the kit get system-level incoming-call answering, and when an app is not running, the kit can wake it through the vendor&\#x27;s PUSH channel delivering a VoIP message. The idea is analogous to Apple&\#x27;s CallKit, with Huawei also offering a comparable interface; it lets a WeChat or QQ voice call pop up full-screen like a native phone call instead of appearing only as a lock-screen notification.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/VoIP+Service+Kit/67802166">VoIP Service Kit - 百度百科</a></li>
<li><a href="https://news.qq.com/rain/a/20250818A081B500">金标联盟官宣推出 VoIP Service Kit，支持应用系统级接听通话</a></li>
<li><a href="https://www.itgsa.com/">金标联盟 | ITGSA | 移动智能终端生态联盟</a></li>

</ul>
</details>

**Tags**: `#Android`, `#VoIP`, `#mobile-platform`, `#China-tech`, `#push-notifications`

---

<a id="item-5"></a>
## [OpenAI Adds Sound Generation to ChatGPT and Codex for Paid Users](https://deploymentsafety.openai.com/sound) ⭐️ 6.0/10

OpenAI has launched a sound generation feature in ChatGPT and Codex that converts natural-language prompts into high-fidelity stereo sound effects, ambience, instrumentals, and speech for video, animation, and games. It is enabled by default for paid ChatGPT web and desktop users globally \(Go tier and above\) with usage limits, while Instant mode and the API are not yet supported. By embedding sound generation directly into ChatGPT and Codex, OpenAI turns a standalone audio-generation category into a native capability inside its coding and writing workflows, letting developers and creators produce sound assets without leaving the assistant. Its pairing of pre- and post-generation review with DeepMind&\#x27;s SynthID watermark also sets a reference model for how AI-generated audio can be provenance-tagged at scale. According to OpenAI&\#x27;s system card, the feature is driven by a newly trained model and cannot edit existing recordings, and it enforces a two-layer review both before and after generation. OpenAI reports that self-harm and sexual content categories have the lowest combined block rates, at 96.3% and 96.6% respectively.

telegram · zaihuapd · Dec 24, 04:16

**Background**: SynthID is Google DeepMind&\#x27;s watermarking technology, which embeds imperceptible digital signals directly into AI-generated images, audio, text, or video so that the output can later be detected as machine-generated. AI sound generation typically relies on generative models trained on large audio datasets to synthesize effects and ambience from text prompts, rather than recording or editing real audio. OpenAI&\#x27;s Deployment Safety Hub publishes system cards that document safety evaluations for its deployed models, the same channel used for this sound feature.

<details><summary>References</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://deepmind.google/models/synthid/">Google SynthID — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#音频生成`, `#AI 安全`, `#SynthID 水印`, `#产品发布`

---