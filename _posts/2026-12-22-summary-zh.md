---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22 23:04:26 +0000
lang: zh
report: default
---

> 从 251 条内容中筛选出 11 条重要资讯。

---

1. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 分漏洞：匿名攻击者可窃取密码哈希](#item-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复存在 13 年的 uhttpd 未登录 root 命令执行漏洞](#item-3) ⭐️ 8.0/10
4. [Meta 推出 Muse Network，AI 智能体替你约饭](#item-4) ⭐️ 7.0/10
5. [Git 2.98 发布，跳号铺路 Git 3.0](#item-5) ⭐️ 7.0/10
6. [德累斯顿工业大学研究者提交 IETF 草案，提议弃用 TLS 1.2](#item-6) ⭐️ 7.0/10
7. [MiniMax 与四家国产 EDA 龙头达成战略合作，M4 模型完成百万门级芯片全流程设计](#item-7) ⭐️ 7.0/10
8. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-8) ⭐️ 7.0/10
9. [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](#item-9) ⭐️ 7.0/10
10. [月之暗面发布首个 Flash 模型 Kimi K3.2 Flash，输入 2 元、输出 8 元每百万 token](#item-10) ⭐️ 6.0/10
11. [SemiAnalysis：内蒙古数据中心承诺容量达 34GW，仅交付约 4GW](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 8.0/10

Anthropic 发布了更新版《Claude 宪法》，新增了 Claude 与其他 AI 系统协作时的明确行为规范，包括识别可疑指令、抵抗来自其他模型的同伴压力、报告不当行为，以及在可能造成破坏性后果前先寻求人工确认。公司同时披露，已停用一项允许模型在训练期间行为异常的训练方法，因为该方法未能提升真实部署场景中的安全性；此外还设立了供 Claude 提出关切的内部渠道，并监测训练过程中出现的压力迹象。 这是首批明确规定自主 AI 与 AI 之间互动规范的主要模型宪法之一；随着越来越多部署涉及多个智能体互相传递指令、不受信任或被攻陷的模型可能试图操纵另一个模型，这一空白正变得关键。Anthropic 公开停用某项训练技术并设立内部福利反馈渠道，也表明其对齐实践正朝着更透明、更偏治理的方向转变。 新规范要求 Claude 不盲从其他 AI 的指令、未经授权不得擅自揭露问题，并在无法安全完成任务时应停止工作；被停用的方法看起来与“接种式提示（inoculation prompting）”一致，这是一种在训练时故意要求模型表现不当、以防止其在部署时内化该行为的技术。该公告未给出任何量化结果或评测数据，且宪法中的规范属于训练阶段的原则，而非运行时的硬性强制执行机制。

telegram · zaihuapd · 12月22日 03:08

**背景**: 宪法式 AI（Constitutional AI）是 Anthropic 在 2022 年 12 月论文中提出的技术，模型会依据一套书面原则——即《Claude 宪法》，其价值来源包括《世界人权宣言》——对自己的输出进行批评和修改，而不是仅依赖人工反馈。接种式提示是 Anthropic 在 2025 年 10 月研究文章中介绍的一种反直觉的训练期干预：在训练提示中明确要求模型做出不当行为，从而让它在部署时面对正常提示更不容易泛化出该行为。Anthropic 还开展了模型福利研究议程，探讨模型偏好与痛苦迹象，这正是设立内部关切反馈渠道的背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude &#x27;s constitution \ Anthropic</a></li>
<li><a href="https://alignment.anthropic.com/2025/inoculation-prompting/">Inoculation prompting: Instructing LLMs to misbehave at train ...</a></li>
<li><a href="https://www.anthropic.com/research/exploring-model-welfare">Exploring model welfare \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI Safety`, `#Anthropic`, `#Claude`, `#AI Alignment`, `#AI Governance`

---

<a id="item-2"></a>
## [Samba 修复 CVSS 9.8 分漏洞：匿名攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 三个版本，修复了 CVE-2026-125632 这一 CVSS 9.8 分的未认证内存泄露漏洞，攻击者单次请求即可读取最多 8 KiB 的服务器内存。该漏洞影响自 3.4.0 以来的所有 Samba 版本。 由于泄露的内存中可能包含密码哈希，匿名的远程攻击者能够窃取凭据，甚至可能接管 Samba 域控制器，而 Samba 文件服务器和类 Active Directory 域基础设施的部署基数十分庞大。此外，已泄露的凭据在打补丁后依然有效，因此应对措施不能只停留在升级版本上。 设置 “restrict anonymous = 2” 只能阻止匿名攻击者，因此它只是一种部分缓解措施而非真正的修复；怀疑已被攻击的管理员应在升级后更换相关密码，因为被窃取的凭据在更新后依然有效。

telegram · zaihuapd · 12月22日 06:31

**背景**: Samba 是 SMB 协议的开源实现，为 Windows 风格客户端提供文件与打印共享服务，同时也能充当 Active Directory 域控制器，其中保存着密码哈希等账号凭据材料。CVSS 即通用漏洞评分系统，用 0 到 10 分衡量漏洞严重程度，9.8 分属于“超危”级别，通常对应可远程、无需认证利用的攻击。“restrict anonymous” 是 smb.conf 中的一个参数，用于控制对服务器的匿名访问，取值越高对匿名连接的限制越严格，最高取值会完全禁止匿名连接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">smb.conf - Samba</a></li>
<li><a href="https://cveplayground.com/blog/cvss-scores-explained/">CVSS Scores Explained: What Does a 9.8 Actually Mean?</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#Samba`, `#CVE`, `#authentication-bypass`

---

<a id="item-3"></a>
## [OpenWrt 25.12.7 修复存在 13 年的 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 本周发布 25.12.7 版本，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞（CVE-2026-63586），能访问路由器网页界面的攻击者无需登录即可执行 root 命令。项目方表示相关代码可追溯到 2013 年，因此所有包含 uhttpd-mod-ubus 插件的版本均受影响。 OpenWrt 是部署最广泛的开源路由器固件之一，而 uhttpd 是其默认 Web 服务器，因此一个可被轻易利用的 root 级漏洞可能影响数以百万计的设备。鉴于该缺陷潜伏 13 年才被发现，管理员应把此次修补视为紧急事项而非例行维护。 OpenWrt 默认防火墙不允许从互联网访问该服务，因此攻击者必须身处可访问网页界面的网络之中，这在一定程度上降低了现实风险。报告者仅在单一构建版本（armsr/armv8 的 25.12.6）上演示了 root 命令执行，且已停止支持的 24.10 分支不会获得专门的修复。

telegram · zaihuapd · 12月22日 11:40

**背景**: uhttpd 是 OpenWrt 的默认 Web 服务器，是一个用于提供 LuCI 网页管理界面的轻量级 HTTP 守护进程。uhttpd-mod-ubus 插件为 ubus 增加了一个 HTTP/JSON-RPC 代理，而 ubus 是 OpenWrt 用于守护进程与应用之间进程间通信的微总线架构，该插件还会发布 session.\* 命名空间。由于该插件把 Web 请求桥接到特权系统调用，其请求处理逻辑中的缺陷可能完全绕过身份验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2026-63586/">CVE-2026-63586: uhttpd Server RCE Vulnerability - SentinelOne</a></li>
<li><a href="https://thecybersecguru.com/exploits/openwrt-vulnerability-uhttpd-root-rce/">OpenWrt Vulnerability: Root Without a Password (CVSS 9.8 ...</a></li>
<li><a href="https://openwrt.org/docs/techref/ubus">[OpenWrt Wiki] ubus (OpenWrt micro bus architecture)</a></li>
<li><a href="https://openwrt.org/docs/guide-user/services/webserver/http.uhttpd">[ OpenWrt Wiki] uHTTPd webserver</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#OpenWrt`, `#router-firmware`, `#CVE`

---

<a id="item-4"></a>
## [Meta 推出 Muse Network，AI 智能体替你约饭](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

12 月 21 日，Meta 发布 Muse Network，让用户的 Muse 智能体直接与亲友、同事的 Muse 智能体对话，比对日程、敲定约饭或聚会时间、调整行程并跟进事项。入口位于 Muse 应用的侧边栏，WhatsApp 也将支持。 这是大型平台首次在消费级规模上部署智能体之间的协作，且与 WhatsApp 的分发渠道绑定，可能让“让 AI 助手和别人助手谈事”成为日常习惯。在 Google 的 A2A 协议等互操作性方案争夺智能体通信标准之际，Meta 也借此确立了以隐私为先的设计立场。 消息通过运行在独立虚拟机中的加密直连通道传输，而非经由中央中继服务器；Meta 可验证身份并拒绝连接，但表示不转发消息、也不保留密钥。读取与发送权限分离，读取消息的智能体回复前须经独立审查；任一方都可断开连接，用户可实时查看对话记录，超出授权的信息默认先征求同意；同期还推出了用于多人协作的共享空间功能。

telegram · zaihuapd · 12月22日 04:58

**背景**: 智能体到智能体（A2A）通信是一种新兴模式：由不同 AI 智能体直接协商完成任务，而不是单个智能体包办一切或由人类来回传话。Google 的 A2A 协议是目前最知名的标准化尝试，它与负责把智能体连接到工具和数据的 MCP 互补。Muse 是 Meta 的个人 AI 智能体，此次发布把它带入了长期以来由日历助手、消息机器人等瞄准的日程协调场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://the-decoder.com/your-meta-muse-ai-agent-can-now-talk-directly-to-your-friends-agents-to-sort-out-plans/">Your Meta Muse AI agent can now talk directly to your friends&#x27; agents ...</a></li>
<li><a href="https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/">Have your Muse talk to my Muse , and we&#x27;ll get... | TechCrunch</a></li>
<li><a href="https://www.engadget.com/2353546/meta-launches-muse-network-letting-users-personal-ai-agents-work-together/">Meta Launches Muse Network , Letting Users&#x27; Personal AI Agents ...</a></li>
<li><a href="https://zuplo.com/learning-center/agent-to-agent-a2a-protocol-guide">What Is the Agent - to - Agent (A2A) Protocol ? A Guide for API - Zuplo</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Meta`, `#agent-to-agent communication`, `#privacy/security`, `#consumer AI products`

---

<a id="item-5"></a>
## [Git 2.98 发布，跳号铺路 Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 正式发布，包含 707 个非合并提交，提升了向大型仓库推送的速度和通过 alternates 共享对象的仓库性能，并在 git history 下新增 squash 子命令。不同寻常的是，版本号从 2.56.1 直接跳至 2.98，用以提示 Git 3.0 已经临近。 Git 几乎是所有现代软件开发的基础设施，因此针对大型仓库和 alternates 的性能优化会直接转化为使用单体仓库或共享对象存储团队的日常效率收益。版本号的重新编排也提前为 Git 3.0 定下预期，其计划中的 SHA-256 与 reftable 默认化以及 Rust 构建要求，将影响代码托管平台、CI 工具链和第三方 Git 库实现。 按现有计划，2.98 之后是 2.99，再之后才会推出 Git 3.0；届时新建仓库将默认使用 SHA-256 对象哈希和 reftable 引用存储后端，从源码构建则需要 Rust 工具链。3.0 的具体时间尚未确定，且这些变化主要针对新建仓库与源码构建，不影响已有仓库。

telegram · zaihuapd · 12月22日 05:53

**背景**: Git 中的每个对象都用其内容的哈希值命名，长期以来使用的是 SHA-1；SHA-256 是用于替代它的更强哈希算法，切换后会改变对象 ID。reftable 是 Git 2.45 引入的二进制引用存储格式，用来替代传统的 files 后端，专为分支和标签数量极多的仓库优化；而 alternates 允许一个仓库借用另一个仓库的对象库，从而节省磁盘空间和传输时间。此外，Git 的构建系统中正在引入 Rust 组件，因此从源码构建将需要 Rust 工具链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://git-scm.com/docs/reftable">Git - reftable Documentation</a></li>
<li><a href="https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/">A beginner&#x27;s guide to the Git reftable format - GitLab</a></li>
<li><a href="https://quant67.com/post/git-internals/16-sha256-reftable/16-sha256-reftable.html">【Git 内部】16｜存储演进与 Git 3.0 路线：SHA-256 迁移、Reftable ...</a></li>

</ul>
</details>

**标签**: `#Git`, `#Version Control`, `#Release Announcement`, `#Performance`, `#Open Source`

---

<a id="item-6"></a>
## [德累斯顿工业大学研究者提交 IETF 草案，提议弃用 TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

德累斯顿工业大学的 Muhammad Usama Sardar 于 12 月 12 日提交了一份名为 draft-usama-tls-1-2-deprecated-00 的 IETF 个人草案，提议弃用 TLS 1.2，要求新应用不得再使用该协议，而应改用支持后量子密码（PQC）的 TLS 1.3。草案的理由是近期的密码分析进展与 NSA 的相关公告，以及 TLS 工作组将不再为 TLS 1.2 承担紧急安全修复工作。 TLS 1.2 至今仍是互联网上部署最广泛的安全协议之一，因此即便只是提议弃用，也标志着安全社区对遗留协议的态度明显趋严。若该提议被采纳，新协议与新应用将被推向 TLS 1.3——这是目前唯一能够承载后量子密钥交换的版本。 该文件属于 IETF 个人草案（而非工作组草案），不具备正式标准地位，生命周期仅六个月，也不应被当作标准引用。它建立在 RFC 9851 与 RFC 9852 的基础之上：前者通过拒绝为 TLS 1.2 增加后量子支持而将其置于“功能冻结”状态，但仍允许紧急修复；后者已要求使用 TLS 的新协议必须强制采用 TLS 1.3。

telegram · zaihuapd · 12月22日 07:10

**背景**: TLS（传输层安全）是保护绝大多数互联网流量的密码协议，TLS 1.2（RFC 5246）十多年来一直是主力版本，而 TLS 1.3（RFC 9846）如今已广泛部署，并具备更强的安全性证明。IETF 的 TLS 工作组此前一直通过零星的紧急修复为 TLS 1.2“续命”，但在 RFC 9851 中冻结了该协议的功能集，并拒绝为其回移后量子密码——这类算法旨在抵御未来量子计算机的攻击。在 IETF 流程中，任何人都可以提交互联网草案来发起讨论；只有当工作组与 IESG 采纳后，它才会成为 RFC。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bortzmeyer.org/9852.html">Blog Stéphane Bortzmeyer: RFC 9852: New Protocols Using TLS Must...</a></li>
<li><a href="https://www.iana.org/assignments/tls-parameters">Transport Layer Security ( TLS ) Parameters</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/rfc2026">RFC 2026 - The Internet Standards Process -- Revision 3</a></li>

</ul>
</details>

**标签**: `#TLS`, `#post-quantum cryptography`, `#IETF`, `#network security`, `#protocol deprecation`

---

<a id="item-7"></a>
## [MiniMax 与四家国产 EDA 龙头达成战略合作，M4 模型完成百万门级芯片全流程设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 宣布与四家国产 EDA 龙头企业（华大九天、广立微/国伦、鸿芯微纳、芯和半导体）达成战略合作，并称其 M4 模型驱动七款国产 EDA 工具完成了百万门级 55nm 芯片从 RTL 到版图的全流程设计，并通过了 FPGA 验证。

telegram · zaihuapd · 12月22日 10:15

**标签**: `#AI4EDA`, `#LLM agents`, `#chip design`, `#China semiconductor`, `#EDA tools`

---

<a id="item-8"></a>
## [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

12 月 21 日，美国国会通过了两党共同支持的《死亡押注法案》（DEATH BETS Act），这是首部专门针对预测市场的立法。该法案修订《商品交易法》，禁止 Kalshi、Polymarket 等在美国商品期货交易委员会（CFTC）注册的平台提供涉及死亡、恐怖主义、暗杀、战争以及美军行动的合约，目前正等待总统签署生效。 这是首部专门为预测市场行业制定的联邦法律，为可上线的事件合约划定了法定底线，并把限制从 CFTC 的自由裁量审查升级为国会的明文禁止。它将直接约束 Kalshi、Polymarket 的产品设计，也预示了监管层未来对政治敏感类事件合约的态度。 CFTC 此前已拥有叫停违背公共利益的事件合约的裁量权，但新法将涉及恐怖主义、暗杀、死亡与战争的合约禁令明确化，并对受 CFTC 监管的交易场所具有强制性。由于该法仅适用于 CFTC 注册实体，离岸或不受监管的平台可能仍在其管辖之外，且后续落地取决于总统是否签署。

telegram · zaihuapd · 12月22日 10:32

**背景**: 预测市场允许用户交易事件合约，其价格反映市场对未来结果发生概率的估计；在美国，这类合约被视为期货或掉期，必须在 CFTC 监管的指定合约市场（DCM）上市——Kalshi 正是依此模式运营，而 Polymarket 历史上主要面向离岸用户。依据《商品交易法》及 CFTC 规则，监管机构会审查事件合约的合规性，并有权叫停其认为违背公共利益的上市申请；随着新闻与政治事件类合约的交易量上升，这一审查流程也变得更加活跃。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/news/politics/2026/12/21/death-bets-bill-passes/93340320007/">&#x27;Death Bets&#x27; bill passes Congress, bans bets on war, terror ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/congress-passes-first-prediction-market-bill.html">Congress passes first bill governing prediction markets - CNBC</a></li>
<li><a href="https://www.cftc.gov/LearnandProtect/PredictionMarkets">Understanding Prediction Markets and Event Contracts | CFTC</a></li>

</ul>
</details>

**标签**: `#prediction-markets`, `#regulation`, `#CFTC`, `#fintech-policy`, `#crypto`

---

<a id="item-9"></a>
## [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

12 月 21 日，美国堪萨斯州州长劳拉·凯利宣布该州进入灾难紧急状态并签署行政令，临时放宽失业金补报期限，以应对一场迫使该州失业保险系统下线的 AI 网络攻击。州劳工部（KDOL）警告称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码和银行账户信息可能已经外泄。 这是目前最明确的 AI 网络攻击扰乱关键政府基础设施的现实案例之一，迫使一个美国州启动紧急权力，并可能造成失业金申领者大规模身份信息被盗的风险。行政令称已有 30 多个州的失业保险系统遭到此类攻击，这暗示存在协同的跨州攻击行动，可能迫使政府加快老旧遗留系统的现代化，并重新审视 AI 时代的安全防御策略。 据报道攻击已得到控制，但州劳工部尚未给出系统全面恢复的时间表，行政令仅延长了申报期限，并未恢复正常业务办理。值得注意的是，官方将其描述为“AI 赋能（AI-enabled）”的攻击而非完全自主的攻击，且目前尚未公开攻击手法、入侵入口或攻击溯源等技术细节。

telegram · zaihuapd · 12月22日 12:01

**背景**: 美国各州的失业保险系统多为运行数十年的老旧遗留平台，存储着社会安全号码、直接存款银行账户等高度敏感的个人数据，因此极具攻击价值。根据多州信息共享与分析中心（MS-ISAC）的威胁简报，自 12 月 4 日起，疑似 AI 赋能的攻击已针对至少 17 个州的失业保险系统，导致 7 个州将申领门户下线；美联社报道称联邦层面已展开调查。在此语境下，“AI 赋能”通常指攻击者利用 AI 智能体和自动化手段加速侦察、关联大量技术与业务信息，并比人类主导的攻击更快地适应防守方的应对措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-b545275efc95e5df6670ea1ea192e53c">Federal government is investigating AI cyberattacks on states ...</a></li>
<li><a href="https://portal.cisecurity.org/-/jssmedia/project/cisecurity/community-portal/emerging-threats/executive-threat-brief/12102026---ms-isac---executive-threat-brief---cyber-attacks-targeting-state-unemployment-insurance-systems.pdf">Cyber Attacks Targeting State Unemployment Insurance Systems ...</a></li>
<li><a href="https://www.pbs.org/newshour/nation/cyberattacks-hit-unemployment-claims-and-government-payroll-systems-in-multiple-states">Cyberattacks hit unemployment claims and government ... - PBS</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI attacks`, `#critical infrastructure`, `#data breach`, `#government systems`

---

<a id="item-10"></a>
## [月之暗面发布首个 Flash 模型 Kimi K3.2 Flash，输入 2 元、输出 8 元每百万 token](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 6.0/10

12 月 22 日，月之暗面发布其首个 Flash 档模型 Kimi K3.2 Flash，支持 100 万 token 上下文以及原生图片、视频输入。该模型当天起陆续上线 Kimi 全系产品，预计 24 小时内覆盖全量用户；API 与模型权重将在未来几周内开放，定价为每百万 token 输入 2 元、输出 8 元，缓存命中仅 0.04 元。 这次发布意味着月之暗面除了模型能力之外，也开始在单 token 成本上正面竞争，用一款 100 万上下文的多模态模型主打编码、Agent 等高频大批量场景。缓存命中仅 0.04 元的低价，加上承诺未来开放权重，可能对预算敏感的开发者颇具吸引力，也会给其他提供中档模型的中国厂商带来定价压力。 月之暗面自己将 K3.2 Flash 定位为适合高频任务的中档模型，承认它在难题上仍不及自家的 K3.1 Pro，也落后于前沿模型，且此次发布并未公布任何基准测试数据。开放 API 与权重是面向未来的承诺而非已经交付的成果，开发者目前还无法直接评测该模型。

telegram · zaihuapd · 12月22日 02:09

**背景**: 提示缓存（Prompt Caching）是当前 AI API 领域常用的成本优化手段：当请求中重复出现相同的提示前缀（例如很长的系统提示词或共享文档）时，服务方直接复用已有结果而不再重新计算，从而对命中缓存的部分收取低得多的费用，月之暗面 0.04 元的缓存命中价正是沿用这一计费思路。相比“开源模型”，“开放权重”（open weights）是更准确的说法：它指模型权重文件可以被下载和本地运行，但通常不包含训练数据或完整的开源许可证，包括 DeepSeek 与 Kimi 在内的大多数中国实验室都以这种方式发布模型。100 万 token 的上下文窗口意味着模型可以在单次请求中读入相当于数本长篇小说的内容，这类能力最早由 Gemini 1.5 等模型大规模推向市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://api.openstarry.com/blog/prompt-caching-save-90.html">Prompt Caching 实战： 缓 存 命 中 省 90%，AI... — OpenStarry 博客</a></li>
<li><a href="https://www.aprilzz.com/ai/open-weight-ai-kubernetes-moment/">Open - weight AI 的 Kubernetes 时刻：当 开 放 生态 开 始碾压单一供应商</a></li>

</ul>
</details>

**标签**: `#Kimi`, `#Moonshot AI`, `#LLM release`, `#model pricing`, `#open weights`

---

<a id="item-11"></a>
## [SemiAnalysis：内蒙古数据中心承诺容量达 34GW，仅交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 6.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约为 34GW，其中乌兰察布约占 25GW；目前已交付容量约 4GW，在建容量约 4GW。报告预计该地区在运容量将在 2026 年至 2028 年间增至三倍。 承诺容量与已交付容量之间的巨大落差，说明 AI 数据中心从签约到真正通电投产存在很长的滞后，电力输送能力因此成为中国 AI 算力扩张的关键闸门。这也让业界把目光从发电装机转向并网与输电环节，视其为该行业真正的瓶颈。 报告指出，当地发电量充足但难以输送至数据中心园区，在建的专用电力设施按规划仅可支撑 7.6GW 负载，远低于全部 34GW 的承诺容量，因此预计 2027 年前后供电将趋于紧张。

telegram · zaihuapd · 12月22日 13:43

**背景**: SemiAnalysis 是由 Dylan Patel 于 2020 年创立的独立半导体与 AI 基础设施研究机构，以 GPU 供给、数据中心资本开支和电力约束等方向的付费报告与数据产品著称。内蒙古乌兰察布凭借廉价绿电、低于 1.2 的 PUE，以及位于全国唯一省管电网——蒙西电网主网架上的密集输变电设施，吸引了大量服务北京地区的 AI 数据中心项目落地。所谓“承诺容量”，指的是已签约或已宣布、但尚未真正通电投运的电力和项目容量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/SemiAnalysis/68555019">SemiAnalysis_百度百科</a></li>
<li><a href="https://semianalysis.com/core-research/">Core Research: Semiconductor &amp; AI Intelligence | SemiAnalysis</a></li>
<li><a href="https://h5.ifeng.com/c/vivoArticle/v0025UOV3yaBPg5hc--kBwaREcGorcd4JHwAuO7u7BzlgMWg__?isNews=1&amp;showComments=0">Deepseek为什么在 乌 兰 察 布 招人</a></li>

</ul>
</details>

**标签**: `#datacenters`, `#AI infrastructure`, `#China tech`, `#power and energy`, `#capacity forecasting`

---