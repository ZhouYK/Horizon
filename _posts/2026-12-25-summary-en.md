---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25 23:03:34 +0000
lang: en
report: default
---

> From 178 items, 4 important content pieces were selected

---

1. [Google Finds Backdoor in Debian anacron Package Allowing Root Code Execution](#item-1) ⭐️ 8.0/10
2. [ZeroTier Discloses Unauthorized System Access, Urges Users to Rebuild Networks](#item-2) ⭐️ 7.0/10
3. [Japan Digital Agency Reports Unauthorized Access, Data of ~300,000 Potentially Leaked](#item-3) ⭐️ 6.0/10
4. [Eight AI Giants Pledge External Safety Audits by Year-End, With No Penalties](#item-4) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Google Finds Backdoor in Debian anacron Package Allowing Root Code Execution](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google security researchers say they discovered a backdoor in Debian&\#x27;s anacron package, affecting versions 2.3-46 through 2.3-53, that lets an attacker execute a roughly 4 KB payload with root privileges. They state the implant was hidden inside an error-fix code change, has been present since December 2025, and was reported to Debian through the oss-security mailing list on December 23. anacron runs with root privileges on a very large number of Debian and Debian-derived systems, so a concealed root-level code execution path in the package amounts to a supply-chain compromise comparable in severity to the XZ Utils incident. It also raises uncomfortable questions about how such a change survived maintainer review and the archive&\#x27;s signing and verification chain. The researchers verified locally that the backdoor works, but the contents and purpose of the 4 KB payload are still unknown, with speculation that it acts as a loader for pulling in further code. The published write-up is a short summary pointing to the oss-security thread, contains no technical analysis of the implant, and had no independent corroboration at the time of publication, so concerned users must consult the primary advisory.

telegram · zaihuapd · Dec 25, 04:40

**Background**: anacron is a scheduling tool that complements cron by running jobs that were missed while a machine was powered off or not continuously running, such as daily and weekly maintenance tasks; on systemd-based Debian systems it is typically triggered by anacron.timer rather than operating as a persistent daemon. Debian packages are assembled by registered Debian maintainers who sign their uploads with GPG keys, and the apt toolchain verifies archive metadata signatures and hashes at every step of that chain. Because a backdoor introduced during packaging is itself covered by those signatures, it would be installed and executed with normal trust by every system that pulled the affected versions. The incident echoes earlier supply-chain attacks in which malicious changes were slipped into widely used open-source components.

<details><summary>References</summary>
<ul>
<li><a href="https://qastack.cn/unix/411051/how-does-anacron-work-if-its-not-a-daemon">如果不 是 守护程序，那 么 anacron 如何工 作</a></li>
<li><a href="https://www.debian.org/doc/manuals/debian-faq/pkg-basics.zh-cn.html">第 7 章 Debian 软 件 包 管 理 系统基础</a></li>
<li><a href="https://blog.csdn.net/weixin_31569671/article/details/164702394">Debian包签名验证：从原理到排错的软件源信任链指南-CSDN博客</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain-attack`, `#debian`, `#backdoor`, `#linux`

---

<a id="item-2"></a>
## [ZeroTier Discloses Unauthorized System Access, Urges Users to Rebuild Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier disclosed on December 25, 2026 that it detected unauthorized access to its systems on December 21, with the intrusion believed to have occurred between December 18 and 22 and touching internal networks, databases, limited billing data, and possibly its code repository. The company warned that attackers may have reached hosted controller keys capable of altering user network configurations, and advised customers to create new networks, migrate all devices, reset MFA, and check accounts for unfamiliar devices or administrators. ZeroTier is a widely deployed virtual LAN and mesh VPN product, so a compromise of hosted controller keys could let an attacker silently add unauthorized devices to a victim&\#x27;s private network — undermining the core trust assumption of the entire overlay. Because there is no way to prove the keys were untouched, every ZeroTier Central user effectively has to treat their existing networks as potentially compromised and perform a manual rebuild. ZeroTier said it cannot confirm whether the hosted controller keys were actually accessed and found no evidence that tampering occurred, but a sophisticated adversary holding those keys could modify network configurations, including adding unauthorized devices. Networks created after the security notice use newly generated controller keys and are unaffected, while the encrypted traffic of existing networks is not itself described as compromised; the exposed billing data is characterized as limited.

telegram · zaihuapd · Dec 25, 04:13

**Background**: ZeroTier builds software-defined overlay networks that let devices join a virtual LAN as if they were on the same physical switch, and it is frequently compared with Tailscale and NetBird. Its architecture pairs a local agent running on each device with a network controller that admits members, issues certificates, and distributes default configuration — meaning whoever holds the controller&\#x27;s keys effectively decides who gets into the network. ZeroTier Central is the company&\#x27;s hosted service, so many small teams rely on ZeroTier-operated controllers rather than running their own, which concentrates risk in a single provider.

<details><summary>References</summary>
<ul>
<li><a href="https://cyberinsider.com/zerotier-data-breach-network-security/">ZeroTier confirms data breach, urges users to recreate their ...</a></li>
<li><a href="https://docs.zerotier.com/what-is-a-controller/">What is a Network Controller? | ZeroTier Documentation</a></li>
<li><a href="https://www.rescana.com/post/zerotier-central-security-incident-controller-keys-migrate-networks-reset-mfa-now">ZeroTier Central Security Incident Could Have Exposed Hosted ...</a></li>

</ul>
</details>

**Tags**: `#security-incident`, `#zerotier`, `#networking`, `#data-breach`, `#vpn`

---

<a id="item-3"></a>
## [Japan Digital Agency Reports Unauthorized Access, Data of ~300,000 Potentially Leaked](https://www.digital.go.jp/press/20261225_01) ⭐️ 6.0/10

On December 25, the Japanese Digital Agency announced that its Mynaportal online application system and the corporate establishment one-stop service were subject to unauthorized external access, potentially exposing names and addresses of roughly 300,000 people, including My Number identifiers for about 9,000 individuals and account numbers for 11,000. The agency detected the anomaly on December 19 and suspended the affected services that day. The breach involves government-held identifiers that are central to Japan&\#x27;s digital government push and can be abused for identity fraud, so it raises doubts about the security posture of the country&\#x27;s flagship e-government platform. It also affects corporate founders who used the service for legally required filings, potentially delaying company formation and other administrative procedures. No secondary harm has been confirmed so far, the agency said, and it aims to restore the services as early as possible in January next year, while noting the disclosed figures may change as the investigation continues. The incident was only made public about a week after detection, and the agency&\#x27;s report gives no technical account of the attack vector or how the data was reached.

telegram · zaihuapd · Dec 25, 09:10

**Background**: Mynaportal is the Japanese government&\#x27;s online window for individual administrative procedures, operated under the Digital Agency, allowing citizens to use their My Number card to handle things like moving notifications, passport procedures and confirmation of medical expense records. The My Number system assigns each resident a 12-digit individual number that links personal records across social security and tax agencies. The corporate establishment one-stop service, launched in January 2020, lets entrepreneurs file incorporation-related procedures with the Legal Affairs Bureau, tax offices and pension offices through Mynaportal in a single online flow rather than agency by agency.

<details><summary>References</summary>
<ul>
<li><a href="https://ja.wikipedia.org/wiki/%E3%83%9E%E3%82%A4%E3%83%8A%E3%83%9D%E3%83%BC%E3%82%BF%E3%83%AB">マイナポータル - Wikipedia</a></li>
<li><a href="https://services.digital.go.jp/mynaportal">マイナポータル | デジタル庁 ウェブサービス・アプリケーション</a></li>
<li><a href="https://www.mizuhobank.co.jp/corporate/account/tips/topic_107.html">法人設立ワンストップサービスとは？対象の手続きやメリット・注意点...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#Japan`, `#e-government`, `#privacy`

---

<a id="item-4"></a>
## [Eight AI Giants Pledge External Safety Audits by Year-End, With No Penalties](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 6.0/10

Eight AI developers, including OpenAI, Google, Meta and Nvidia, have pledged to have external auditors assess their safety controls by December 31, according to an update the Frontier Model Forum published on Wednesday. That update sets no penalties or consequences for missing the deadline. Independent scrutiny of frontier labs&\#x27; safety practices is a central demand of AI-governance advocates, so a collective pledge from the biggest developers is a meaningful step toward external accountability. But because the commitments are voluntary and unenforceable, they may end up substituting for binding regulation in the Trump administration&\#x27;s lighter-touch approach. The safety agreement was launched by Trump in September and is explicitly voluntary, and The Information reported that the administration also asked the Forum to hire outside lawyers to help coordinate compliance. The absence of penalties means the only pressure on labs is reputational and political rather than legal.

telegram · zaihuapd · Dec 25, 16:00

**Background**: The Frontier Model Forum is an industry-backed nonprofit founded in 2023 by Anthropic, Google, Microsoft and OpenAI to advance frontier AI safety and security — effectively the sector&\#x27;s main self-governance body for the most capable, general-purpose AI systems. &quot;External evaluation&quot; means independent third parties verify a developer&\#x27;s safety and security claims by examining systems and practices, ideally with secure access to non-public information, rather than labs only testing themselves. Critics have long argued that such industry self-regulation carries inherent conflicts of interest, and this is not the first voluntary pact: the UK and South Korea announced similar &quot;Frontier AI Safety Commitments&quot; in 2025.

<details><summary>References</summary>
<ul>
<li><a href="https://www.frontiermodelforum.org/">Frontier Model Forum</a></li>
<li><a href="https://aiwiki.ai/wiki/frontier_model_forum">Frontier Model Forum | AI Wiki</a></li>
<li><a href="https://arxiv.org/abs/2601.11699">[2601.11699] Frontier AI Auditing: Toward Rigorous Third ... Frontier AI Auditing: Toward Rigorous Third-Party Assessment ... Priorities and principles for effective third party assessments Strengthening our safety ecosystem with external testing Third-Party Assessments - Frontier Model Forum Proposals for Third-Party AI Assessment in 2026</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#policy`, `#Frontier Model Forum`, `#regulation`

---