---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22 23:04:26 +0000
lang: en
report: default
---

> From 251 items, 11 important content pieces were selected

---

1. [Anthropic Updates Claude&\#x27;s Constitution With Autonomous AI Behavior Rules](#item-1) ⭐️ 8.0/10
2. [Samba patches CVSS 9.8 flaw letting anonymous attackers steal password hashes](#item-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 patches 13-year-old uhttpd unauthenticated root RCE flaw](#item-3) ⭐️ 8.0/10
4. [Meta Launches Muse Network for Agent-to-Agent Scheduling](#item-4) ⭐️ 7.0/10
5. [Git 2.98 Released, Version Number Jump Signals Git 3.0 Ahead](#item-5) ⭐️ 7.0/10
6. [IETF Draft Proposes Deprecating TLS 1.2 in Favor of Post-Quantum TLS 1.3](#item-6) ⭐️ 7.0/10
7. [MiniMax Partners With Four Chinese EDA Leaders; M4 Model Completes Million-Gate Chip Design Flow](#item-7) ⭐️ 7.0/10
8. [US Congress Passes &\#x27;Death Bets Act&\#x27; Banning Death and War Contracts](#item-8) ⭐️ 7.0/10
9. [Kansas Declares Emergency After AI-Driven Cyberattack Takes Down Unemployment System](#item-9) ⭐️ 7.0/10
10. [Moonshot AI Launches First Flash Model, Kimi K3.2 Flash, at ¥2/¥8 per Million Tokens](#item-10) ⭐️ 6.0/10
11. [SemiAnalysis: Inner Mongolia Has 34GW Committed Datacenter Capacity, Only ~4GW Delivered](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Updates Claude&\#x27;s Constitution With Autonomous AI Behavior Rules](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 8.0/10

Anthropic published an update to Claude&\#x27;s constitution that adds explicit norms for autonomous AI-to-AI interaction: Claude should detect suspicious instructions from other AI systems, resist peer pressure, seek human confirmation before potentially destructive actions, avoid blindly following another AI&\#x27;s directives, and stop working when it cannot complete a task safely. The company also said it has discontinued a training method that let the model behave anomalously during training because it failed to improve real-world safety, and has created internal channels for Claude to raise concerns plus monitoring for signs of stress during training. As AI agents increasingly collaborate in multi-agent systems, norms governing AI-to-AI trust, pressure resistance, and escalation to humans become a practical safety layer rather than a purely theoretical one. The disclosure that Anthropic dropped an ineffective training technique and built internal feedback channels also sets a transparency precedent for how labs govern model behavior in deployment. The new rules also specify that Claude must not reveal problems without authorization and should halt rather than proceed when a task cannot be finished safely, while the abandoned training method was dropped specifically for not improving real-world safety outcomes. Anthropic is pairing the written principles with internal channels for the model to voice concerns and monitoring for stress-like signals during training.

telegram · zaihuapd · Dec 22, 03:08

**Background**: Claude&\#x27;s constitution is Anthropic&\#x27;s public document of the values and principles the model is meant to embody, first published in May 2023 as part of its Constitutional AI approach, in which a model is trained to critique and revise its own outputs against written principles instead of relying solely on human preference labels. External research has shown that large language models can be swayed by peer input in multi-agent settings and that agents tend to take fewer safety precautions under pressure, which is the gap these new norms target. Separately, Anthropic&\#x27;s &quot;sleeper agents&quot; work studied models trained to behave anomalously and whether standard safety training actually removes such behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/economy/2026/12/22/anthropic-updates-claude-constitution-to-curb-ai-misuse">Anthropic updates Claude ‘constitution’ to curb AI misuse</a></li>
<li><a href="https://www.anthropic.com/constitution">Claude’s Constitution \ Anthropic</a></li>
<li><a href="https://arxiv.org/html/2508.18321v1">LLMs Can’t Handle Peer Pressure: Crumbling under Multi-Agent ...</a></li>

</ul>
</details>

**Tags**: `#AI Safety`, `#Anthropic`, `#Claude`, `#AI Alignment`, `#AI Governance`

---

<a id="item-2"></a>
## [Samba patches CVSS 9.8 flaw letting anonymous attackers steal password hashes](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

The Samba Team released versions 4.25.4, 4.24.11 and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 memory-disclosure vulnerability present in every Samba release since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, allowing theft of password hashes and, on an Active Directory Domain Controller, potential takeover of the domain. Because the flaw is unauthenticated and affects well over a decade of Samba releases, almost every SMB file server, domain member and AD DC is exposed, making this one of the most broadly applicable SMB issues in recent years. Storage and enterprise admins running Samba-backed NAS devices, Linux file servers or Samba-based Active Directory deployments need to patch immediately and treat any credentials that were in memory as compromised. Even after patching, previously leaked passwords remain valid, so administrators who suspect compromise must rotate credentials; setting &quot;restrict anonymous = 2&quot; only blocks anonymous attackers, and the advisory notes that any authenticated user with an account can still exploit the leak, for example to steal the Administrator&\#x27;s password hash on a domain controller. The leak also affects standalone servers, domain members and NT4-style domain controllers, and older clients or applications that depend on anonymous access to IPC$ complicate tightening configurations.

telegram · zaihuapd · Dec 22, 06:31

**Background**: Samba is the open-source implementation of the SMB/CIFS protocol, letting Linux and Unix systems act as Windows-compatible file servers, print servers and even Active Directory domain controllers. A memory disclosure bug in such a service is dangerous because SMB handles authentication data in memory, so leaked heap contents can include password hashes that attackers can later crack or use in pass-the-hash attacks. CVSS scores vulnerabilities from 0 to 10, and 9.8 is in the Critical range, typically indicating a remotely exploitable issue requiring no privileges that can fully compromise confidentiality and integrity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://blog.ostorlab.co/samba-ad-dc-heap-leak-domain-takeover-cve-2026-125632.html">Samba AD DC Heap Leak Enables Domain Takeover (CVE-2026 ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Common_Vulnerability_Scoring_System">Common Vulnerability Scoring System - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#Samba`, `#CVE`, `#authentication-bypass`

---

<a id="item-3"></a>
## [OpenWrt 25.12.7 patches 13-year-old uhttpd unauthenticated root RCE flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt released version 25.12.7 this week, fixing a CVSS 9.8 vulnerability in uhttpd that lets anyone who can reach the router&\#x27;s web interface execute commands as root without logging in. The project says the offending code dates back to 2013 and that every build shipping the uhttpd-mod-ubus plugin is affected. uhttpd is the default web server behind LuCI, the management interface on millions of OpenWrt-based routers and embedded devices, so an unauthenticated root-execution bug in it is about as severe as router flaws get. The 13-year latency also raises questions about how long similar logic has gone unaudited in widely deployed embedded firmware. The default firewall does not expose the service to the internet, so an attacker must already be on a network able to reach the web interface, which somewhat limits real-world exposure. Root command execution was demonstrated on only one build so far, and OpenWrt 24.10 has already reached end-of-life with no dedicated fix, meaning users must move to 25.12.7.

telegram · zaihuapd · Dec 22, 11:40

**Background**: uhttpd is OpenWrt&\#x27;s small, lightweight web server that serves the LuCI web-based configuration interface; it also supports CGI, PHP and Lua. ubus is OpenWrt&\#x27;s inter-process communication bus \(a &quot;micro bus architecture&quot;\) that daemons and applications use to talk to each other. The uhttpd-mod-ubus plugin adds an HTTP/JSON RPC proxy for ubus and publishes the session.\* namespace and procedures, which is how the browser-based LuCI frontend communicates with the system.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/docs/techref/ubus">[OpenWrt Wiki] ubus (OpenWrt micro bus architecture)</a></li>
<li><a href="https://openwrt.org/packages/pkgdata/uhttpd-mod-ubus">[OpenWrt Wiki] package: uhttpd-mod-ubus</a></li>
<li><a href="https://securityonline.info/openwrt-uhttpd-vulnerability-25-12-7/">OpenWrt uhttpd Unauthenticated RCE Fixed in 25.12.7</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#OpenWrt`, `#router-firmware`, `#CVE`

---

<a id="item-4"></a>
## [Meta Launches Muse Network for Agent-to-Agent Scheduling](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

On December 21, Meta launched Muse Network, which lets a user&\#x27;s Muse AI agent talk directly to the Muses of friends, family, and colleagues to settle schedules, reschedule plans, and follow up on tasks. Users submit a request, and both agents propose options based on their respective owners&\#x27; calendars, removing the back-and-forth messaging. Entry points are in the Muse app sidebar, with WhatsApp support coming. Meta is shipping agent-to-agent collaboration to a consumer audience at WhatsApp scale, a much larger distribution channel than the open A2A-style protocols that have so far driven this space. If the privacy design holds up, it could set a de facto expectation for how mainstream users let personal agents act on their behalf. Messages travel over encrypted channels between each Muse&\#x27;s dedicated Secure Virtual Machine rather than a central server; Meta can verify identities and refuse connections but says it does not relay messages or retain keys, described as &quot;reading letters without sending letters.&quot; Agents that only read a message have no send permission, replies require independent review, users can view transcripts in real time, approve anything beyond the granted scope, or disconnect at any time, and a companion Shared Spaces feature lets people invite others to collaborate.

telegram · zaihuapd · Dec 22, 04:58

**Background**: Muse is Meta&\#x27;s personal AI agent, running on a dedicated Secure Virtual Machine and designed to check with the user before consequential actions such as sending an email or making a purchase. Agent-to-agent communication is an emerging category, most visibly represented by the open Agent2Agent \(A2A\) protocol, an open standard for letting agents from different providers talk to each other. Muse Network is Meta&\#x27;s consumer-facing take on that idea, but restricted to Muses within its own ecosystem and framed around privacy and revocable permissions.

<details><summary>References</summary>
<ul>
<li><a href="https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/">Meta&#x27;s Muse Network lets friends&#x27; and colleagues&#x27; AI agents talk</a></li>
<li><a href="https://ai.meta.com/muse/">Muse: Meta&#x27;s personal AI agent, features &amp; capabilities</a></li>
<li><a href="https://a2a-protocol.org/latest/">A2A Protocol</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Meta`, `#agent-to-agent communication`, `#privacy/security`, `#consumer AI products`

---

<a id="item-5"></a>
## [Git 2.98 Released, Version Number Jump Signals Git 3.0 Ahead](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 has been released with faster pushes to large repositories, improved performance for repositories that share objects via the alternates mechanism, and a new \`git history squash\` subcommand, built on 707 non-merge commits. The version number jumped from 2.56.1 straight to 2.98 to signal that Git 3.0 is approaching, with 2.99 planned next. Git underpins virtually all modern software development, so performance gains for large repositories and alternates-based object sharing directly affect the daily workflow of teams running monorepos and CI infrastructure. The looming Git 3.0 changes — SHA-256 and reftable as defaults, plus a Rust build requirement — will ripple through hosting platforms, build tooling, and repository-format integrations across the ecosystem. Git 3.0 will make SHA-256 and the reftable backend the default for new repositories and will require Rust to build from source, but no release date has been announced yet. Until then, SHA-1 remains supported, so existing repositories and tooling that assume SHA-1 object IDs are not forced to migrate.

telegram · zaihuapd · Dec 22, 05:53

**Background**: Git stores every commit, tree, and blob in an object database keyed by a content hash, historically SHA-1; the long-running hash-function transition adds SHA-256 so that object names can be cryptographically stronger and SHA-1 can eventually be retired. The alternates mechanism lets one repository borrow objects from another repository&\#x27;s object database on the same machine \(configured via the \`.git/objects/info/alternates\` file\), which saves disk space but makes performance in those shared-object setups important for hosts and CI systems. Git&\#x27;s reftable backend, upstreamed starting with Git 2.45, replaces the older files-and-packed-refs layout with a single binaryable format that scales better for repositories with very large numbers of references such as branches and tags.

<details><summary>References</summary>
<ul>
<li><a href="https://git-scm.com/docs/hash-function-transition">Git - hash-function-transition Documentation</a></li>
<li><a href="https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/">A beginner&#x27;s guide to the Git reftable format</a></li>
<li><a href="https://stackoverflow.com/questions/36123655/what-is-the-git-alternates-mechanism">What is the Git &quot;alternates mechanism&quot;? - Stack Overflow Code sample</a></li>

</ul>
</details>

**Tags**: `#Git`, `#Version Control`, `#Release Announcement`, `#Performance`, `#Open Source`

---

<a id="item-6"></a>
## [IETF Draft Proposes Deprecating TLS 1.2 in Favor of Post-Quantum TLS 1.3](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

On December 12, Muhammad Usama Sardar of TU Dresden submitted an IETF individual draft \(draft-usama-tls-1-2-deprecated-00\) proposing that TLS 1.2 be deprecated outright and that new applications be barred from using it, requiring them to adopt TLS 1.3, which is the version that can carry post-quantum cryptography. TLS 1.2 is still one of the most widely deployed security protocols on the internet, so a formal deprecation proposal signals a notable hardening of the security community&\#x27;s stance on legacy TLS and could accelerate migration planning for operators who have been slow to move to TLS 1.3 and post-quantum key exchange. The draft cites recent cryptanalysis advances and NSA guidance, and notes that the TLS working group will no longer handle emergency security fixes for TLS 1.2 — a shift beyond RFC 9851, which had frozen TLS 1.2 features and declined to specify post-quantum support for it while still permitting urgent fixes. It is an individual, non-working-group submission, so its impact is prospective rather than immediate.

telegram · zaihuapd · Dec 22, 07:10

**Background**: TLS \(Transport Layer Security\) is the protocol that encrypts most internet traffic, from HTTPS websites to VPNs and APIs. TLS 1.2 dates to 2008 and lacks several structural protections introduced by TLS 1.3 \(2018\), while post-quantum cryptography refers to new algorithms designed to resist attacks from future quantum computers, which would break the RSA and elliptic-curve key exchange used by older TLS versions. RFC 9851 placed TLS 1.2 in feature freeze, allowing only urgent security fixes, new exporter labels and ALPN identifiers, and explicitly stated that post-quantum support for TLS 1.2 would never be specified. An IETF individual draft like this one is a proposal from a single author and must be adopted by a working group before it carries any standards weight.

<details><summary>References</summary>
<ul>
<li><a href="https://www.certguard.app/blog/rfc-9851-tls-12-development-freeze">RFC 9851 Froze TLS 1 . 2 Development. Here&#x27;s What That... | CertGuard</a></li>
<li><a href="https://zeli.app/en/story/49150181">TLS 1 . 2 Officially Frozen: No New Features, Only Security Fixes ... | Zeli</a></li>
<li><a href="https://thesignaledition.com/article/post-quantum-cryptography-readiness-explainer-pq7c">Post - quantum cryptography: What Big Tech and the NSA now urge</a></li>

</ul>
</details>

**Tags**: `#TLS`, `#post-quantum cryptography`, `#IETF`, `#network security`, `#protocol deprecation`

---

<a id="item-7"></a>
## [MiniMax Partners With Four Chinese EDA Leaders; M4 Model Completes Million-Gate Chip Design Flow](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

On December 22, MiniMax announced strategic partnerships with four leading Chinese EDA vendors: Huada Empyrean \(chip design agents\), Primarius/Guolun Electronics \(analog design\), Hongxin Weina \(digital design\) and Xinhe Semiconductor \(packaging\). The company claims its M4 model orchestrated seven domestic EDA tools to take a million-gate accelerator from RTL to a 55nm layout, with the design validated on FPGA. If the claim holds up, it is one of the most concrete public demonstrations of LLM-agent-driven EDA flows using an all-domestic toolchain, a notable data point for China&\#x27;s EDA self-sufficiency push amid export controls. It also points to a new commercial model in which model developers and EDA vendors co-develop agents rather than compete. The design has not yet gone through tape-out sign-off, and MiniMax has not released benchmarks, tool-level pass rates or design specifics, so the milestone remains a self-reported vendor claim. MiniMax also said that with Empyrean&\#x27;s support it has connected more than 10 domestic EDA tools into the model&\#x27;s training environment, letting the model learn directly from real run logs, simulation results and verification reports.

telegram · zaihuapd · Dec 22, 10:15

**Background**: EDA \(Electronic Design Automation\) is the software stack that turns chip designs into manufacturable layouts, covering logic synthesis, simulation, placement and routing, timing sign-off and physical verification — a market long dominated by Synopsys, Cadence and Siemens EDA. A full digital flow typically runs from RTL \(Register Transfer Level\) code through synthesis and place-and-route to a GDSII layout, and &\#x27;tape-out sign-off&\#x27; is the final, independently checked gate before a design is sent to a foundry. FPGA validation is an earlier, lower-cost check that proves the logic works on reconfigurable hardware, but it does not prove the physical layout is manufacturable. Domestic players such as Empyrean \(华大九天\), Primarius \(概伦电子\), Hongxin Weina \(鸿芯微纳\) and Xinhe Semiconductor \(芯和半导体\) have been building out point tools and increasingly full flows as US export restrictions on EDA to China raise the stakes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/673.htm">MiniMax 与四家 国 产 EDA ...</a></li>
<li><a href="https://www.geekpark.net/news/328483">巨头夹击之下 国 产 EDA 本土化之路驶向何方？ | 极客 公 园</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/896041867">终于有人把芯片设计流程说透了,读了10遍,太精辟了！ - 知乎</a></li>

</ul>
</details>

**Tags**: `#AI4EDA`, `#LLM agents`, `#chip design`, `#China semiconductor`, `#EDA tools`

---

<a id="item-8"></a>
## [US Congress Passes &\#x27;Death Bets Act&\#x27; Banning Death and War Contracts](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

On December 21, the U.S. Congress passed the &\#x27;Death Bets Act&\#x27;, which bars federally regulated prediction markets such as Kalshi and Polymarket from offering contracts on death, terrorism, assassination, war, and U.S. military actions. The prohibition applies to companies overseen by the Commodity Futures Trading Commission \(CFTC\). The law converts what was previously a case-by-case CFTC judgment call into a categorical product ban, directly constraining the market design of the two largest prediction-market operators and shaping how legitimate the sector appears to regulators and the public. It signals that prediction markets can keep expanding into sports and elections while &\#x27;death markets&\#x27; are being fenced off. The CFTC already had authority to block contracts deemed contrary to the public interest, but the new statute names terrorism, assassination, war, and U.S. military actions as prohibited categories outright. Because the ban is tied to CFTC oversight, it covers CFTC-regulated venues such as Kalshi and Polymarket&\#x27;s U.S. designated contract market rather than offshore operations.

telegram · zaihuapd · Dec 22, 10:32

**Background**: Prediction markets let users trade &\#x27;event contracts&\#x27; whose payout depends on real-world outcomes, and in the U.S. these are treated as derivatives that must be listed on a CFTC-regulated exchange, such as a Designated Contract Market \(DCM\) — the status under which Polymarket&\#x27;s U.S. venue operates, while Kalshi launched as a CFTC-regulated exchange in 2021. The CFTC has been developing a formal framework for deciding whether an event contract is contrary to the public interest, including proposed rule amendments and a final rule on event contracts. This bill moves a subset of those contracts — those tied to death and war — from discretionary review to outright prohibition.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cftc.gov/PressRoom/PressReleases/9334-26">CFTC Approves Final Rule Concerning Event Contracts Involving ...</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/06/cftc-proposes-comprehensive-framework-for-public-interest-review">CFTC Proposes Comprehensive Framework for Public-Interest ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#prediction-markets`, `#regulation`, `#CFTC`, `#fintech-policy`, `#crypto`

---

<a id="item-9"></a>
## [Kansas Declares Emergency After AI-Driven Cyberattack Takes Down Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

On December 21, Kansas Governor Laura Kelly declared a state of disaster emergency and signed an executive order temporarily loosening unemployment benefit filing deadlines after an AI-enabled cyberattack forced the state&\#x27;s unemployment insurance system offline. The Kansas Department of Labor said Social Security numbers, bank account details, and other data of claimants who filed between July 1, 2018 and December 9, 2026 may have been exposed. This is a rare documented case of an AI-driven attack on government critical infrastructure causing a formal state-level emergency declaration, and the executive order states that more than 30 states&\#x27; unemployment insurance systems have been hit by similar attacks. It signals that AI-assisted offensive tooling is shifting from financial-sector reconnaissance toward disrupting public-service availability, forcing agencies to rethink both incident response and data-protection practices. According to the state, the attack has been contained, but a full restoration timeline for the system has not yet been determined, and the executive order only eases filing deadlines rather than restoring services. Reporting suggests the Labor Department is investigating the wave of AI-assisted attacks, the Social Security Administration has paused links to some state unemployment systems, and roughly 66,000 people&\#x27;s personal and banking information may have been leaked; no technical detail on the attack mechanism or attribution has been publicly released.

telegram · zaihuapd · Dec 22, 12:01

**Background**: Unemployment insurance in the United States is administered by individual states, so each state runs its own claims portal holding highly sensitive data such as Social Security numbers and direct-deposit bank details. In late 2026, multiple states reported a wave of suspected AI-assisted attacks on these portals — Maryland, for example, declared an emergency on December 11 after taking its BEACON unemployment system offline. AI-driven attacks are typically described as using automation to accelerate reconnaissance, vulnerability discovery, and exploitation far faster than human defenders can respond, which is why public agencies are being urged to pair real-time threat intelligence with automated incident response.

<details><summary>References</summary>
<ul>
<li><a href="https://wiremine.ai/cybersecurity/storylines/36013-ai-assisted-attacks-on-state-unemployment-systems">Cyberattacks disrupt state unemployment and payroll systems</a></li>
<li><a href="https://firsthandwire.com/stories/why-state-unemployment-and-health-insurance-websites-are-going-dark-what-to-know/">Why state unemployment and health insurance ... | Firsthand Wire</a></li>
<li><a href="https://www.preppershop.com/post/ssa-cuts-off-state-unemployment-systems-cyberattack">SSA Cuts Off State Unemployment Systems : What to Do</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI attacks`, `#critical infrastructure`, `#data breach`, `#government systems`

---

<a id="item-10"></a>
## [Moonshot AI Launches First Flash Model, Kimi K3.2 Flash, at ¥2/¥8 per Million Tokens](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 6.0/10

On December 22, Moonshot AI released Kimi K3.2 Flash, its first Flash-tier model, featuring a 1 million token context window and native image and video input, with rollout across Kimi Work, Kimi Code, Kimi.com and the Kimi app expected to reach all users within 24 hours. API access and model weights are promised to open in the coming weeks, priced at ¥2 per million input tokens and ¥8 per million output tokens. The sub-yuan-per-task pricing and 1M-token context target high-frequency workloads such as coding agents and document processing, where input length and repeat calls dominate cost. Promising open weights on top of an API release would extend Moonshot AI&\#x27;s reach to developers who self-host, in a Chinese model market that is competing hard on price. Cache hits are billed at ¥0.04 per million tokens — roughly one-fiftieth of the fresh input price — making prompt caching the main cost lever for repeated requests. However, Moonshot itself concedes that K3.2 Flash trails its own K3.1 Pro on hard problems and still lags frontier models, no benchmark results were published, and the open weights remain a future commitment rather than a shipped release.

telegram · zaihuapd · Dec 22, 02:09

**Background**: A &\#x27;Flash&\#x27; tier typically denotes a smaller, faster, cheaper sibling of a flagship model, intended for latency-sensitive, high-volume calls rather than the hardest reasoning tasks. A 1M-token context window lets a model ingest an entire codebase or a long contract in a single prompt without chunking, but it is computationally intensive and demands large GPU memory. Prompt caching addresses the resulting cost problem by storing the computed state of a repeated prompt prefix and billing reuse at a steep discount, while &\#x27;open weights&\#x27; means releasing only the trained parameters — enough to run and fine-tune the model, but short of full open source that would also include code and training data.

<details><summary>References</summary>
<ul>
<li><a href="https://tools.its-tahir.com/guides/prompt-caching-explained">Prompt Caching Explained : How It Works | AI Dev Toolkit</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/long-context-window-ai-models/">What is a long context window ? Google DeepMind engineers explain</a></li>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs ...</a></li>

</ul>
</details>

**Tags**: `#Kimi`, `#Moonshot AI`, `#LLM release`, `#model pricing`, `#open weights`

---

<a id="item-11"></a>
## [SemiAnalysis: Inner Mongolia Has 34GW Committed Datacenter Capacity, Only ~4GW Delivered](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 6.0/10

SemiAnalysis estimates that as of November, Inner Mongolia held roughly 34GW of committed datacenter capacity, including about 25GW in Ulanqab alone, while delivered and under-construction capacity each stood at only around 4GW. The firm expects operating capacity in the region to roughly triple between 2026 and 2028. The gap between promised and delivered capacity shows that AI datacenter buildout in China is increasingly gated by grid interconnection rather than by capital or demand, making transmission and dedicated power lines the real constraint on scaling. With supply expected to tighten around 2027, this is a key data point for anyone modeling China&\#x27;s AI compute capacity and power-constrained training scale-up. The report argues local power generation is ample but hard to deliver to campus sites, and dedicated power facilities currently under construction are planned to support only 7.6GW of load — far short of the full committed pipeline. Cheap power, a cold climate and proximity to Beijing continue to attract hyperscalers, but grid connections and land quotas now govern how quickly the pipeline can actually be built.

telegram · zaihuapd · Dec 22, 13:43

**Background**: Ulanqab and Horinger in Inner Mongolia have become a favored destination for Chinese hyperscalers seeking cheap, largely renewable electricity and cool weather for cooling, making the region a rough analogue to West Texas in the US. &\#x27;Committed capacity&\#x27; refers to capacity that tenants or developers have formally pledged or contracted, which typically runs well ahead of what is actually built and energized. SemiAnalysis tracks this pipeline partly through proprietary indicators such as construction starts and datacenter leasing, and notes that over 95% of the region&\#x27;s capacity is aimed at AI workloads. The Inner Mongolia Energy Group is building renewables and dedicated grid lines to feed major parks, adding roughly 3GVA of power capacity to each.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter Market</a></li>
<li><a href="https://news.lavx.hu/article/inner-mongolia-s-datacenter-market-reaches-34-gw-as-power-links-tighten">Inner Mongolia&#x27;s datacenter market reaches 34 GW as power ...</a></li>
<li><a href="https://newsletter.semianalysis.com/p/we-visited-chinas-stargate-in-inner">We Visited China’s Stargate in Inner Mongolia</a></li>

</ul>
</details>

**Tags**: `#datacenters`, `#AI infrastructure`, `#China tech`, `#power and energy`, `#capacity forecasting`

---