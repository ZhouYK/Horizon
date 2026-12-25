---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25 23:03:34 +0000
lang: zh
report: default
---

> 从 178 条内容中筛选出 4 条重要资讯。

---

1. [谷歌发现 Debian 的 anacron 软件包藏有后门，可以 root 权限执行代码](#item-1) ⭐️ 8.0/10
2. [ZeroTier 承认系统遭未授权访问，建议用户重建网络](#item-2) ⭐️ 7.0/10
3. [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](#item-3) ⭐️ 6.0/10
4. [八家 AI 巨头承诺年底前接受外部安全评估，逾期无罚则](#item-4) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [谷歌发现 Debian 的 anacron 软件包藏有后门，可以 root 权限执行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队在 oss-security 邮件列表披露，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本中被植入了后门，攻击者可借此以 root 权限执行一个特定的 4 KB 载荷。该后门据称藏在一项错误修复提交中，自 2025 年 12 月起就存在于软件包内，团队在本地验证其可用后于 12 月 23 日通报了 Debian。 anacron 在 Debian 和 Ubuntu 系统上以 root 身份周期性运行，因此一个被广泛打包的基础工具中出现恶意提交，属于可与 XZ Utils 事件相提并论的供应链入侵，会影响大量管理员通常不会去审计的服务器和容器。这也说明风险位于发行版上游，藏在打包者往往不做深入审查就直接合并的匿名补丁流程之中。 根据对该披露的报道，只有当本地存在一个大小恰好为 4 KB 且 SHA-256 哈希匹配特定值的文件时，载荷才会被触发；从不运行 anacron 的主机无法执行这个隐藏任务。附带 anacron 2.3-50ubuntu1 的 Ubuntu 26.10 与开发版 Ubuntu 27.04 也被列为受影响版本，而载荷的实际内容仍然未知，推测是用于加载更多代码的加载器。

telegram · zaihuapd · 12月25日 04:40

**背景**: anacron 是一个小型 Linux 定时调度工具，功能类似 cron，但它不假设机器持续开机，因此常用于笔记本、容器和可能离线的服务器上的每日、每周或每月维护任务。它通常由 systemd 定时器或 cron 条目以 root 身份调用，这意味着其中的代码会以完整权限执行。Debian 软件包由志愿者维护，他们会应用来自上游和贡献者的补丁，而 2024 年的 XZ Utils 后门事件已经表明，一个有耐心的攻击者只要在上游获得提交权限，就能把恶意代码伪装成日常的缺陷修复工作藏进去。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ostorlab.co/zh/anacron-backdoor-root-payload.html">anacron 后门以 root 身份运行隐藏载荷 | Ostorlab</a></li>
<li><a href="https://www.geekfan.net/news/1225460302.html">Google 披露 Debian Anacron 隐藏后门特定 4KB 载荷可按 root 权限执...</a></li>
<li><a href="https://daily.steinslab.io/events/2026-12-25-anacron-upstream-backdoor/">潜伏一年的供应链后门：上游 anacron 曝出 root 执行漏洞</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain-attack`, `#debian`, `#backdoor`, `#linux`

---

<a id="item-2"></a>
## [ZeroTier 承认系统遭未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 表示，公司于 2026 年 12 月 21 日发现系统遭到未授权访问，初步判断入侵发生在 12 月 18 日至 22 日之间，涉及内部网络、数据库、有限的账单数据，代码仓库也可能受到影响。该公司警告攻击者可能接触过其托管网络控制器的密钥，并建议用户新建网络、迁移设备、重置多因素认证，并留意账户异常活动。 ZeroTier 被广泛用于远程接入、企业组网和物联网连接，其托管控制器密钥一旦泄露，攻击者无需破解流量加密即可篡改客户的私有网络配置。对许多组织而言，这意味着必须把托管控制面视为不可信，并付出重建网络、重新注册设备的较高代价，而不只是改一次密码。 ZeroTier 强调用户流量的端到端加密并未被攻破，但理论上其托管控制器密钥可能被用于未经授权的配置变更，例如向网络中添加设备；公司目前没有证据显示密钥已被访问或发生过篡改。其补救建议也不止于轮换密钥——由于失陷的控制面可能已签署过非法成员资格，用户被要求从头重建网络并迁移设备。

telegram · zaihuapd · 12月25日 04:13

**背景**: ZeroTier 是一款虚拟局域网/软件定义网络产品，它让设备加入一个私有覆盖网络，就像连在同一段本地以太网上一样。它采用“控制器—代理”架构：每台设备上运行本地软件代理，而网络成员资格与配置由控制器统一管理。对于托管网络，这个控制器由 ZeroTier 代为运营，因此它持有决定哪些设备可加入网络的签名密钥——这是一条与数据面是否加密无关的信任边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ic.work/article/zerotier-discloses-december-breach-controller-keys-at-risk">ZeroTier通报12月18至22日遭入侵，托管控制器密钥存风险并建议重建网...</a></li>
<li><a href="https://cyberinsider.com/zerotier-data-breach-network-security/">ZeroTier confirms data breach, urges users to recreate their ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security-incident`, `#zerotier`, `#networking`, `#data-breach`, `#vpn`

---

<a id="item-3"></a>
## [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 6.0/10

日本数字厅 12 月 25 日公布，其运营的 Mynaportal 电子申请系统与法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号（My Number）和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常并于当天停用相关服务，争取明年 1 月尽早恢复。 此次外泄涉及与税收、社会保障和行政记录绑定的 12 位国民个人编号，一旦流出会显著增加身份冒用与钓鱼攻击的风险。这也让外界再次质疑日本数字厅主导的电子政务基础系统的安全防护水平。 目前尚未确认出现二次损害，数字厅提醒相关数字可能随调查进展而变化；受影响的是个人编号门户 Mynaportal，以及可让创业者在线上完成设立登记的法人设立一站式服务。

telegram · zaihuapd · 12月25日 09:10

**背景**: 日本的个人编号制度为每位居民分配 12 位个人编号、为国内法人分配 13 位法人编号，用于税收和社会保障等行政手续。Mynaportal 是政府面向个人编号相关申请与证明的在线门户，而法人设立一站式服务则允许申请人通过单一在线表单向多个机关提交设立登记材料，并可较快取得法人编号。2021 年成立的数字厅负责统筹这些数字政府服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dl.ndl.go.jp/view/prepareDownload?itemId=info:ndljp/pid/13122991">デジタル時代の マ イ ナ ン バ ーカードの役割 と 諸外国の動向</a></li>
<li><a href="https://pandatwin.com/japanese-ky/b2-3l-fix-digital-signature-errors-on-government-websites/">Japanese Digital Filing: 電 子 申 請 , マ イ ナ ポ ー タ ル &amp; 電 子 署名検証</a></li>
<li><a href="https://nagk.net/blog/2022/06/11/make-alone-company-online/">法 人 設 立 ワ ン ス ト ッ プ サ ー ビ ス で一 人 合同会社を作ったメモ | nagk.net</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#Japan`, `#e-government`, `#privacy`

---

<a id="item-4"></a>
## [八家 AI 巨头承诺年底前接受外部安全评估，逾期无罚则](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 6.0/10

据前沿模型论坛（Frontier Model Forum）周三发布的更新，包括 OpenAI、谷歌、Meta 和英伟达在内的八家 AI 开发商承诺在 12 月 31 日前由外部机构评估其安全控制措施。该更新并未对逾期未完成设定任何罚则或后果。 这是美国自愿性前沿 AI 安全框架中首批附带明确截止日期的承诺之一，可能为第三方核查模型安全防护措施如何走向常态化树立模板。但由于承诺完全出于自愿且不具强制力，这一宣布也检验了在没有法律强制的情况下，行业自律能否提供可信的外部审查。 该协议源自特朗普政府 9 月发起的一项倡议，据 The Information 报道，政府还要求前沿模型论坛聘请外部律师来协调合规事宜。值得注意的是，包括 OpenAI、谷歌、Meta 和英伟达在内的八大开发商仅受声誉约束，因为错过 12 月 31 日这一期限并不会招致任何制裁。

telegram · zaihuapd · 12月25日 16:00

**背景**: 前沿模型论坛是一个由行业支持的非营利组织，由多家领先 AI 实验室于 2023 年 7 月成立，旨在通过共享最佳实践、研究协调和信息交流来推动前沿 AI 安全的自我治理。“前沿模型”指当前能力处于或接近最前沿的最强通用 AI 系统，它们受到监管和安全审查的关注也最多。第三方评估——即对开发商安全与安保声明的独立验证——被普遍视为让自愿性安全承诺变得可信的关键机制，但目前具备开展严格评估所需权限与专业能力的机构仍寥寥无几。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.frontiermodelforum.org/">Frontier Model Forum</a></li>
<li><a href="https://www.frontiermodelforum.org/technical-reports/third-party-assessments/">Third-Party Assessments - Frontier Model Forum</a></li>
<li><a href="https://www.averi.org/ourwork/frontier-ai-auditing">Frontier AI Auditing: Toward Rigorous Third-Party Assessment ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#policy`, `#Frontier Model Forum`, `#regulation`

---