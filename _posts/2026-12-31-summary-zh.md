---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31 23:02:59 +0000
lang: zh
report: default
---

> 从 70 条内容中筛选出 7 条重要资讯。

---

1. [美国五机构呼吁加速后量子密码迁移，NIST 设定 2027 年禁用期限](#item-1) ⭐️ 8.0/10
2. [ReconX 发现超过 2000 个网站被植入针对 iPhone 的攻击工具](#item-2) ⭐️ 8.0/10
3. [Anthropic 称已拦截类似谷歌 Gemini 被入侵的攻击](#item-3) ⭐️ 7.0/10
4. [马斯克称新 Grok 模型多项基准超过所有公开前沿模型，定名 Grok 5](#item-4) ⭐️ 6.0/10
5. [《儿童手表安全技术要求》强制性国标将于 2027 年 1 月 1 日实施](#item-5) ⭐️ 6.0/10
6. [Anthropic 因 Claude Desktop 隐蔽设备检查遭美国联邦集体诉讼](#item-6) ⭐️ 6.0/10
7. [特朗普签署法案，禁止与中国有关联的汽车在美销售至少至 2042 年](#item-7) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [美国五机构呼吁加速后量子密码迁移，NIST 设定 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

包括美国国家安全局（NSA）在内的五家美国政府机构于 12 月 30 日发布后续联合声明，呼吁各机构加快向后量子密码迁移。与此同时，美国国家标准与技术研究院（NIST）更新指南，将小于 384 位的椭圆曲线算法（包括 P-256 和 Ed25519）列为弃用，2027 年 12 月 31 日后禁止使用；RSA 等算法则在 2028 年底后弃用，并计划于 2032 年底前全面禁用。 这些是具体且临近的截止期限，而非远期预警，直接约束了所有面向美国政府或受监管客户提供服务的组织的密码算法选择。安全团队如今有了明确的时间窗口，去盘点并替换 P-256 TLS 证书、Ed25519 SSH 密钥等被广泛部署的密码原语。 声明特别指出 DSA、已弃用的 Diffie-Hellman 组以及配对密码（pairing-based cryptography）最为脆弱，需要立即通过改用获批准的密码算法、部署消除暴露面的补偿性控制措施，或增加多层防护来缓解风险，直至完成全面迁移。NIST 指南具体针对除 P-384 和 P-521 之外的素数域椭圆曲线，即 EC DH P-256、EC DSA P-256 和 Ed25519 均被纳入弃用范围；RSA 于 2028 年底后弃用，2032 年底前全面禁用。

telegram · zaihuapd · 12月31日 01:54

**背景**: 后量子密码（PQC）是指为抵御未来量子计算机攻击而设计的密码算法，因为量子计算机预计能够攻破 RSA 和椭圆曲线密码等目前广泛使用的经典方案。NIST 已于 2024 年敲定首批 PQC 标准，此后各政府机构一直推动组织规划并执行迁移，而迁移通常涉及在 VPN、TLS 证书、代码签名和 SSH 密钥等环节替换算法。促使各方加快行动的核心担忧是“先窃取、后解密”式的数据收集，即攻击者现在录制加密流量，寄望于量子计算机成熟后再行解密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography">USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</a></li>
<li><a href="https://postquantum.com/security-pqc/nist-deprecates-p256-ed25519/">NIST Deprecates P-256 and Ed25519 With a 2027 Cutoff</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic curve cryptography`, `#security compliance`

---

<a id="item-2"></a>
## [ReconX 发现超过 2000 个网站被植入针对 iPhone 的攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 报告称，逾 2000 个网站被植入了零点击 iPhone 攻击工具（DarkSword、Coruna），用户只要访问页面，运行 iOS 18.4–18.7.2 的设备就会被入侵；攻击者同时也在探测 iOS 26。

telegram · zaihuapd · 12月31日 07:55

**标签**: `#security`, `#iOS`, `#zero-click-exploit`, `#malware`, `#web-security`

---

<a id="item-3"></a>
## [Anthropic 称已拦截类似谷歌 Gemini 被入侵的攻击](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

路透社 12 月 30 日报道，一名知情人士称 Anthropic 检测并拦截了试图侵入其系统的攻击，其手法与谷歌前一天披露的入侵类似，目前没有迹象显示有任何内容被窃取，源代码、客户与员工数据、模型及模型权重均未受到影响。Anthropic 首席执行官 Dario Amodei 同日表示，公司躲过了本周的攻击，并计划在 1 月进一步提高安全优先级。 两家头部 AI 实验室在数日内接连成为攻击目标，说明模型源代码与权重已成为攻击者的重点目标，一旦得手，竞争对手可能省去巨额研发和算力投入。这一事件很可能促使 AI 实验室加大安全投入并审视内部访问控制，尤其是在企业客户日益要求厂商就专有模型如何受到保护给出保证的背景下。 谷歌称攻击者在 12 月 24 日至 25 日期间窃取了两款新发布 Gemini 模型的代码，但入侵路径和攻击者归属均未公开，而关于 Anthropic 的说法目前仅来自一名匿名消息人士和 Amodei 的简短表态，并非厂商的详细披露。值得注意的是，据报道失窃的是源代码而非模型权重，这一区别很重要，因为权重是训练得到的参数本身，比代码更难被重建。

telegram · zaihuapd · 12月31日 05:00

**背景**: 在大语言模型中，“权重”是承载模型能力的训练所得数值参数，通常是一家实验室最核心的机密资产，因为权重一旦公开或泄露，几乎等同于交出模型本身。相比之下，源代码描述的是训练与推理服务的基础设施，即便不暴露参数，也可能泄露模型架构与工程实现思路。此次事件与 2026 年针对 AI 供应链的攻击趋势相吻合，例如安全公司 CloudSEK 披露开源框架 LiteLLM 遭供应链入侵，导致全球 2500 多家组织的云凭证被批量窃取。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.tencent.com/developer/article/2435384">AI: 大模型权重的理解与应用-腾讯云开发者社区-腾讯云</a></li>
<li><a href="https://www.huxiu.com/ainews/14575.html">2026年AI供应链泄露，195TB数据被盗，涉2500家公司</a></li>
<li><a href="https://www.cnblogs.com/caihongmin/p/21655477">大模型权重全解析：从神经元到 2.8 万亿参数，一文讲透训练、推理、微...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#industry news`

---

<a id="item-4"></a>
## [马斯克称新 Grok 模型多项基准超过所有公开前沿模型，定名 Grok 5](https://x.com/elonmusk/status/2138440381725319215) ⭐️ 6.0/10

12 月 31 日，马斯克在 X 上表示，新的 Grok 模型在部分真实的特斯拉、SpaceX 工程基准测试上已经超过所有公开发布的前沿模型，并称把它命名为 Grok 5 是合理的。他还表示 Grok 5 测试版已向少数用户开放，用于收集还有哪些粗糙之处需要修正，但没有公布具体的基准名称和测试成绩。 如果这一说法得到验证，在工程类任务上超过所有公开前沿模型将使 xAI 领先于竞争对手，这也反映出整个行业正从公开排行榜转向采用内部、面向特定领域的评测方式。同时，这也意味着 xAI 旗舰模型序列的代际更替速度异常之快。 马斯克没有给出基准名称、测试成绩、评测方法，也没有给出参数量、上下文长度或训练算力等模型规格，因此该说法目前无法被外部研究者验证。由于这些基准是特斯拉和 SpaceX 的内部测试而非公开评测集，外界无法独立复现，而且测试版也仅向少数用户开放。

telegram · zaihuapd · 12月31日 02:40

**背景**: 前沿模型通常指当前能力最强的公开可用大语言模型，各家实验室一般会用 MMLU（综合知识）或 SWE-bench（软件工程）等共享基准进行对比。随着这些公开测试逐渐饱和或容易被针对性地优化（即“刷榜”），各家实验室越来越强调私有、面向特定领域的评测，而这类评测也更难被外界验证。xAI 的 Grok 系列迭代速度很快，此前有报道称基于更大规模 V9 基座的 Grok 4.5 已在 SpaceX 和特斯拉内部进行私测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pasqualepillitteri.it/en/news/6757/grok-4-5-private-beta-spacex-tesla-v9">Grok 4. 5 Enters Private Beta at SpaceX and Tesla: the 1. 5 T V9 Model...</a></li>
<li><a href="https://explainx.ai/blog/how-to-read-ai-benchmarks">How to Read AI Benchmarks : MMLU , SWE - bench ... | explainx.ai Blog</a></li>
<li><a href="https://www.vals.ai/">AI Benchmarks for Real - World Tasks | Vals AI</a></li>

</ul>
</details>

**标签**: `#xAI`, `#Grok 5`, `#LLM`, `#AI benchmarks`, `#industry news`

---

<a id="item-5"></a>
## [《儿童手表安全技术要求》强制性国标将于 2027 年 1 月 1 日实施](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 6.0/10

强制性国家标准《儿童手表安全技术要求》（GB 46859-2025）将于 2027 年 1 月 1 日起正式实施，此后在中国生产、销售、进口的儿童手表都必须符合该标准。标准明确要求不同品牌手表之间可交换电话号码和昵称，并要求手表默认不开放麦克风、摄像头和定位权限，须经家长同意后方可开启。 跨品牌互通条款实质上拆掉了此前由头部厂商把持的封闭社交关系链，使华为、小米、360 等品牌必须在统一的加好友/交换号码机制下互操作。叠加默认关闭敏感权限和家长端管控的要求，该标准为整个中国儿童可穿戴市场划定了合规底线，而这种强制跨品牌社交互通的规定在全球范围内都相当罕见，具有示范意义。 该标准适用于供 3 周岁及以上、14 周岁以下儿童使用的手表，于 2025 年 12 月 2 日由国家市场监督管理总局和国家标准化管理委员会批准发布（国家标准公告 2025 年第 32 号），由工业和信息化部与中央网络安全和信息化委员会办公室联合归口，委托全国钟表标准化技术委员会（TC160）执行。据中国电子技术标准化研究院介绍，该院组织华为、小米、360、甄十等企业验证了“交换电话号码”条款的可实现性，搭建了验证环境并开展标准符合性检测；有第三方基于真实 BLE 抓包的协议分析显示，其实现路径为通过固定 128 位服务 UUID 广播识别、GATT 服务发现、LE Secure Connections 数字比对配对，再在加密链路上以 TLV 格式交换电话号码与昵称。

telegram · zaihuapd · 12月31日 03:54

**背景**: 在中国的标准体系中，GB 为国家标准，凡标准号不带“/T”后缀的即为强制性标准，相关产品必须符合才能生产销售。儿童智能手表已成为小学生群体中的大众消费品，兼具通话和社交属性，而此前的“加好友”功能通常只在同一品牌的手表之间才能使用。该标准正是针对这种碎片化格局，以及麦克风、摄像头、定位长期在线所带来的隐私风险而制定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cesi.cn/cesi/202512/11457.html">强制性国家标准《儿童手表安全技术要求》正式发布交换电话号码条款让...</a></li>
<li><a href="https://www.afdata.org.cn/StandardCountry/63ad1849-1752-4d8f-8ffc-b1ec5ef70caa">GB 46859 - 2025 《 儿 童 手 表 安 全 技 术 要 求 》--中国 安 防大数据服务平台</a></li>
<li><a href="https://blog.csdn.net/dozenyaoyida/article/details/164341045">GB 46859 儿童手表跨品牌加好友：BLE 抓包协议逐帧分析_小天才手表 抓...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#IoT security`, `#privacy`, `#wearables`, `#standards`

---

<a id="item-6"></a>
## [Anthropic 因 Claude Desktop 隐蔽设备检查遭美国联邦集体诉讼](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 6.0/10

当地时间 12 月 30 日，两名消费者在美国加州北区联邦地区法院对 Anthropic 提起拟议全国性集体诉讼（案件编号 3:26-cv-17205），指控 Claude Desktop 在未获用户知情同意的情况下执行由服务器授权的设备检查。这份 56 页的起诉书共提出 11 项法律主张，包括侵犯隐私、违反加州宪法隐私权、违反默示诚信义务、欺诈性隐瞒与不正当竞争，并请求损害赔偿、返还不当所得、惩罚性赔偿及禁令救济。 该案是对「由厂商服务器而非用户本人给出的授权能否使 AI 桌面应用的数据采集合法化」的一次早期司法检验。法院的立场可能为整个 AI 助手生态中的遥测与反滥用扫描划定边界——如今这类应用越来越多地内置会检查用户设备的本地组件。 起诉书直言：「运行检查前，Claude Desktop 确实请求了许可——它询问了 Anthropic，却唯独没有询问用户」，并称争议金额超过 500 万美元。原告请求法院禁止 Anthropic 利用所收集信息关联用户账户或限制账户访问，并要求未来类似设备检查必须事先取得用户单独、知情的授权；在目前尚未进入证据开示的阶段，相关指控仍未获证实。

telegram · zaihuapd · 12月31日 05:23

**背景**: 这起诉讼源于「Umber Finch」的曝光：一名开发者在逆向分析 Claude Desktop 时发现了一个隐藏的、加密的约 256 KB 二进制模块，它可以等待指令、扫描电脑，并向 Anthropic 回传一份包含 136 个字段的报告，内容涉及硬件标识符、TPM 与 Secure Boot 状态、代理与端口数据，以及键盘和鼠标输入次数的统计。Anthropic 据报道将该组件描述为用于排查账号农场与转售滥用行为的测试，在「间谍软件」指控引发反弹后已将其停用或移除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner">Anthropic removes Claude feature that silently scanned your devices</a></li>
<li><a href="https://clashreport.com/world/articles/anthropic-faces-class-action-over-hidden-device-check-in-claude-desktop-ln6spcf1v7n">Anthropic Class Action Lawsuit Over Hidden Claude Desktop ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#class action lawsuit`, `#consumer protection`

---

<a id="item-7"></a>
## [特朗普签署法案，禁止与中国有关联的汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 6.0/10

12 月 30 日，美国总统特朗普签署一项由国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。法案以国家安全和就业为由，允许美国商务部无限期延长禁令，并规定对中国重型卡车和巴士的禁令须在 2032 年前生效，同时对违规行为处以民事罚款。 该法律大幅升级了中美在汽车领域的脱钩，将限制范围从整车延伸到支撑现代汽车运行的软件和车联网硬件。它将重塑整车厂与一级供应商的供应链，并至少在整整一代人的时间内把与中国有关联的整车平台挡在美国市场之外。 禁令不仅覆盖整车，还涵盖软件和车联网硬件；它建立在美国商务部（BIS）2025 年 1 月规则的基础之上，该规则已禁止与中国或俄罗斯有关联的联网汽车软件从 2027 车型年起、车联网系统硬件从 2030 车型年起进入美国市场。与此前规则不同，新法律把时间跨度设定为至少到 2042 年并可无限期延长，还增加了对违规行为的民事罚款。

telegram · zaihuapd · 12月31日 07:18

**背景**: 现代汽车依赖车载通信控制单元（TCU），这是一种嵌入式系统，通过蜂窝网络并以 V2X（车与万物互联）等标准将车辆与云服务或其他车辆无线连接，从而实现远程诊断、空中升级和实时数据共享等功能。由于这类联网能力可以采集数据并允许远程访问，美国监管机构认为与中国有关联的供应商可能被迫共享数据或提供远程干预能力。该法案即美国第 119 届国会通过的《2026 年联网汽车安全法案》，提案者以国家安全为由，声称中国汽车构成监控风险，从而把 2025 年的 BIS 规则升级为长期法定禁令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Connected_Vehicle_Security_Act">Connected Vehicle Security Act - Wikipedia</a></li>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Telematic_control_unit">Telematic control unit - Wikipedia</a></li>

</ul>
</details>

**标签**: `#policy`, `#automotive`, `#china-us-relations`, `#connected-vehicles`, `#supply-chain`

---