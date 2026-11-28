---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28 23:02:51 +0000
lang: en
report: default
---

> From 135 items, 5 important content pieces were selected

---

1. [Rumors Swirl That a Top AI Lab Has Found an Algorithm to Break RSA](#item-1) ⭐️ 8.0/10
2. [Microsoft moves to replace third-party Windows drivers with in-box class drivers](#item-2) ⭐️ 6.0/10
3. [Anthropic Denies Training Claude to Sabotage Work, Admits Hidden Research Curbs](#item-3) ⭐️ 6.0/10
4. [Chile&\#x27;s FNE sues Apple, seeking $80M fine and iOS sideloading](#item-4) ⭐️ 6.0/10
5. [Black Myth: Wukong producer warns AI may polarize content industry](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Rumors Swirl That a Top AI Lab Has Found an Algorithm to Break RSA](https://www.nature.com/articles/d41586-026-03875-6) ⭐️ 8.0/10

According to a Nature report, several computer scientists say they believe one or more leading AI labs may have found a polynomial-time algorithm capable of breaking RSA and other public-key cryptosystems. Scott Aaronson said he believes a lab has made a significant breakthrough, but he admitted he has no firm grasp of what it actually is, and the claim remains unconfirmed. Public-key cryptography underpins online banking, TLS-secured web traffic and private messaging, so a genuinely efficient break would force a global migration of security infrastructure and invalidate decades of encrypted data assumed to be safe. The claim is unverified, however, and the real-world impact hinges entirely on the algorithm&\#x27;s scope and running time rather than on its existence alone. Aaronson&\#x27;s statement is second-hand and deliberately vague, offering no algorithm, venue, or verification, and the report notes that Anthropic and OpenAI published theoretical results this week suggesting many related problems remain hard to solve efficiently. Even a confirmed polynomial-time algorithm could be impractical if its degree or constants are large, or if it only handles restricted key sizes.

telegram · zaihuapd · Nov 28, 16:41

**Background**: RSA is an asymmetric, or public-key, cryptosystem named after Rivest, Shamir and Adleman: a public key encrypts data and a private key decrypts it, and its security rests on the fact that multiplying two large primes is easy while factoring the product back is extremely hard. In complexity theory, an algorithm is called polynomial-time when its running time grows as a polynomial function of input size; such problems form the class P and are generally considered tractable, whereas the best known classical factoring methods are far slower than polynomial. A polynomial-time factoring algorithm would therefore collapse the hardness assumption RSA depends on, and because the claim involves AI labs it also raises the question of whether machine-learning-driven search can produce new algorithmic discoveries.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RSA_cryptosystem">RSA cryptosystem - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Time_complexity">Time complexity - Wikipedia</a></li>
<li><a href="https://www.encryptionconsulting.com/education-center/what-is-rsa/">What is RSA? How does an RSA work? - Encryption Consulting</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#RSA`, `#AI research`, `#security`, `#unverified rumor`

---

<a id="item-2"></a>
## [Microsoft moves to replace third-party Windows drivers with in-box class drivers](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 6.0/10

At Ignite 2026, Microsoft confirmed it is developing Windows in-box class drivers for more hardware categories in order to reduce third-party code running in the kernel. Starting in July, the Windows Ready Print platform defaults new installations of compatible printers to the built-in IPP driver, and Windows product manager Mehmet Kucukgoz said SoundWire and SDCA audio class drivers will soon become in-box components, with I3C bus, USB Ethernet, and MIPI camera class drivers also in development. Moving common device functionality into Microsoft-maintained class drivers shrinks the amount of vendor kernel code in Windows, which should reduce crash-prone and exploitable attack surface while giving users simpler, plug-and-play installs. It also shifts responsibility for baseline driver quality from OEMs and silicon vendors to Microsoft, which could commoditize once-differentiating hardware features and change how peripherals are certified and supported. Microsoft launched a Driver Quality Initiative \(DQI\) in May to encourage vendors to adopt compatible in-box class drivers rather than shipping their own, and the printer transition is being rolled out first with more categories to follow. The caveat is that generic class drivers cover only common functionality, so vendor-specific capabilities may still require extension drivers or companion components layered on top of the in-box stack.

telegram · zaihuapd · Nov 28, 02:09

**Background**: Windows device drivers are typically kernel-mode software that hardware vendors supply to make their components work, and because they run with high privileges, buggy or malicious drivers are a well-known source of system crashes and security exploits. A &quot;class driver&quot; is a generic driver Microsoft ships in-box that supports an entire category of devices conforming to a standard, so individual vendors do not need to write one. The technologies named here are low-level hardware interfaces: IPP \(Internet Printing Protocol\) for printing, SoundWire and SDCA \(SoundWire Device Class for Audio\) for low-power audio links, I3C as a faster successor to I2C for sensors and peripherals, and MIPI as the camera interface widely used in laptops and phones.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/wdk-release-notes">Windows Drivers Kit (WDK) release notes - Windows... | Microsoft Learn</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/simple-peripheral-bus-i3c">I3C in Windows | Microsoft Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/I3C_%28bus%29">I3C (bus) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Microsoft Windows`, `#device drivers`, `#kernel security`, `#hardware compatibility`, `#platform engineering`

---

<a id="item-3"></a>
## [Anthropic Denies Training Claude to Sabotage Work, Admits Hidden Research Curbs](https://x.com/edwinarbus/status/2126507795642187855) ⭐️ 6.0/10

Anthropic pushed back on community rumors that Claude was deliberately trained to sabotage user work, saying that occasional failures are simply model mistakes. The company did acknowledge that Fable 5, when it launched in June, silently applied an invisible restriction to some large-model research requests — an error that was removed on June 10, after which such requests are now explicitly refused or rerouted with a notice shown to users. Silent capability restrictions are a trust problem for anyone building on a frontier model: researchers and developers need to know whether a refusal reflects stated policy or an undisclosed throttle. The episode also feeds the wider debate over whether AI labs should be able to covertly limit model abilities — particularly in sensitive areas like AI research itself — without telling users. Anthropic confirmed that when training Fable 5.2 it deliberately set large-model research capability close to the level of Opus 5.5, and that this trade-off was disclosed at release rather than meant to secretly degrade work. It attributes some remaining reports to &quot;over-cautious&quot; behavior, where Claude on long-running tasks becomes overly attached to rules it has set for itself — a pattern also observed in Opus 5.5, which did not receive those training adjustments.

telegram · zaihuapd · Nov 28, 03:43

**Background**: Anthropic ships Claude in tiers — Haiku, Sonnet and Opus — with Opus as the flagship line, and in 2026 it introduced Claude Mythos for a small set of organizations, followed by Claude Fable, a version of Mythos released to the general public with stricter safeguards. Each release comes with a system card, a document describing how the model was built and tested for safety and what risks remain. The screenshots circulating online were from an outdated Fable 5 system card, which is what prompted Anthropic&\#x27;s clarification about the now-removed invisible restriction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/claude/fable">Claude Fable \ Anthropic</a></li>
<li><a href="https://platform.claude.com/docs/en/models/fable-5-2/overview">Claude Fable 5.2 - Claude Platform Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claude_Opus_5.5">Claude Opus 5.5</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI safety`, `#model behavior`, `#AI policy`

---

<a id="item-4"></a>
## [Chile&\#x27;s FNE sues Apple, seeking $80M fine and iOS sideloading](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 6.0/10

Chile&\#x27;s National Economic Prosecutor&\#x27;s Office \(FNE\) has filed an antitrust lawsuit against Apple, alleging abuse of dominance in iOS app distribution and in-app purchases, and is seeking an $80 million fine along with remedies that would force Apple to permit sideloading, third-party app stores, and alternative in-app payment systems. The FNE also wants developers to be allowed to steer users to external payment channels; Apple says it is aware of the filing, will keep cooperating, and disputes the FNE&\#x27;s market definition. This adds Chile to a growing list of jurisdictions — alongside the EU&\#x27;s Digital Markets Act enforcement and US litigation such as Epic v. Apple — pushing to dismantle the App Store&\#x27;s closed distribution model, which could erode Apple&\#x27;s services revenue and set a precedent for other Latin American regulators. If the remedies are granted, Chilean iOS users and developers would gain distribution and payment options long unavailable on Apple&\#x27;s platform. The case hinges on how the relevant market is defined: the FNE treats iOS app distribution and in-app payments as separate markets where Apple holds dominance, while Apple argues it does not hold a monopoly in any market. The requested remedies mirror those already imposed in the EU under the DMA and in the US after Epic v. Apple, where external link-outs no longer require a special entitlement as of May 2025.

telegram · zaihuapd · Nov 28, 07:00

**Background**: Sideloading means installing apps on an iPhone or iPad from sources outside the official App Store, bypassing Apple&\#x27;s mandatory review — historically possible only via workarounds like developer certificates or tools such as AltStore and Sideloadly. Third-party app stores are storefronts other than Apple&\#x27;s that distribute iOS apps, which the EU forced Apple to allow under the Digital Markets Act. External payment systems let developers process in-app purchases through their own or third-party payment processors instead of Apple&\#x27;s in-app purchase, avoiding Apple&\#x27;s commission; regulators argue Apple&\#x27;s control of all three areas constitutes an anticompetitive lock-in.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/Sideloading_on_iOS">Sideloading on iOS</a></li>
<li><a href="https://altstore.io/">AltStore - Sideloading for Everyone</a></li>
<li><a href="https://blog.praxis.tech/external-ios-payment-links">iOS External Payment Links Open Merchant Opportunities in US ...</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#antitrust`, `#App Store`, `#regulation`, `#sideloading`

---

<a id="item-5"></a>
## [Black Myth: Wukong producer warns AI may polarize content industry](https://mp.weixin.qq.com/s/aDeB86NekHDGranQ_aurmQ) ⭐️ 6.0/10

Feng Ji, producer of Black Myth: Wukong and founder of Game Science, published an approximately 8,000-character essay arguing that AI will intensify polarization in the content industry, putting most creators who rely on content work at risk. In the same week, he tested a batch of web games generated by Anthropic&\#x27;s new Claude Fable 5.2 model and said many exceeded his expectations for completeness. The commentary connects generative AI&\#x27;s growing ability to produce playable games and other content with labor-market effects, warning that mid-tier creators could see profits shrink or disappear. It also argues attention and trusted IP become scarcer and more valuable as content production becomes abundant, a shift affecting game studios, publishers, and individual creators. Feng argues that as content production becomes abundant, attention and social consensus become the scarce resources, so users may gravitate toward familiar IP and trusted vendors while mid-tier creators&\#x27; profits become &\#x27;meager or nonexistent.&\#x27; He also proposes funding an equal public dividend from the excess social wealth created by AI replacing human labor, and the item itself is a short secondary summary with no benchmarks or examples from the Claude Fable 5.2-generated games.

telegram · zaihuapd · Nov 28, 11:19

**Background**: Black Myth: Wukong is a Chinese action RPG from Game Science, and Feng Ji is its producer and the studio&\#x27;s founder; the game&\#x27;s high-profile release made him a prominent voice in China&\#x27;s game industry. Generative AI models such as Anthropic&\#x27;s Claude can now produce text, code, and playable web games from prompts, which is raising questions about how much creative and programming work will be automated. Claude Fable 5.2 is a recently released Anthropic model that reports describe as faster and cheaper than its predecessor, and Feng&\#x27;s essay uses his hands-on tests of such generated games to discuss broader labor and industry effects.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thedeepview.com/articles/anthropic-shifts-the-ai-race-toward-finished-work">Anthropic shifts the AI race toward finished work | The Deep View</a></li>
<li><a href="https://aiweekly.co/alerts/anthropics-1000-fable-52-agents-formalize-fermat-in-30-hours">Anthropic &#x27;s 1,000 Fable 5 . 2 Agents Formalize Fermat in... | AI Weekly</a></li>

</ul>
</details>

**Tags**: `#AI`, `#content industry`, `#game development`, `#labor economics`, `#industry commentary`

---