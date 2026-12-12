---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12 23:03:06 +0000
lang: zh
report: default
---

> 从 185 条内容中筛选出 9 条重要资讯。

---

1. [研究人员公开未修复的 iOS 沙箱逃逸漏洞 Hotd0g](#item-1) ⭐️ 8.0/10
2. [研究人员称联发科 mt\_wifi 驱动漏洞可绕过 WPA2/WPA3 认证](#item-2) ⭐️ 8.0/10
3. [密码学研究者联名呼吁 Anthropic 与 OpenAI 开放模型用于漏洞研究](#item-3) ⭐️ 7.0/10
4. [徐直军：华为 2026 年营收有望首破 1 万亿元，昇腾发货量已超百万](#item-4) ⭐️ 7.0/10
5. [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](#item-5) ⭐️ 7.0/10
6. [OpenFreeMap 称 GitHub Sponsors 搞反抽成比例，吞掉约 5400 美元赞助](#item-6) ⭐️ 6.0/10
7. [OpenAI 商用产品营收据称距第四季度目标仍差 42%](#item-7) ⭐️ 6.0/10
8. [据报道 OpenAI 考虑于 2027 年初上市](#item-8) ⭐️ 6.0/10
9. [Kimi 与华为昇腾完成 K3.1 Pro 超节点训练与推理适配](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [研究人员公开未修复的 iOS 沙箱逃逸漏洞 Hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

安全研究人员 lostfnm 于 12 月 11 日在 GitHub 上公开了名为 Hotd0g 的沙箱逃逸漏洞，称其影响 iOS 15.0 至 iOS 27.3 候选发布版，可让应用越权读写其他应用的部分数据。该研究人员表示已于 2026 年 7 月 24 日向苹果报告此漏洞，但在公开披露时漏洞仍未修复。 iOS 沙箱是阻止一个应用访问另一个应用文件的核心屏障，因此一个可用的逃逸漏洞会动摇保护应用容器内凭证、令牌和私钥的应用隔离模型。由于该漏洞已公开且据称覆盖范围极广、尚未修复，在苹果发布补丁前被利用的风险上升，也可能促使加密钱包用户等高价值目标加强防护。 该披露声称影响范围从 iOS 15.0 一直延伸到 iOS 27.3 候选发布版，若属实将横跨异常多的系统版本，但公开材料对漏洞根因和利用前提的技术细节描述有限。文中还称只能读写其他应用的“部分”数据，说明这更像是对沙箱容器的部分突破而非完全攻陷。

telegram · zaihuapd · 12月12日 01:13

**背景**: 苹果的 iOS 安全模型让每个第三方应用都运行在沙箱之中：这是一个受限环境，应用只能访问自己的容器，以及通过 entitlement 显式授予的系统资源。“沙箱逃逸”指任何能让应用突破这些边界的漏洞或配置错误，例如读取其他应用的容器，或利用内核漏洞获取更高权限。正是这种隔离机制，阻止了恶意或被攻陷的应用直接读取银行、通讯和加密钱包类应用存储的数据库、会话令牌与密钥材料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pentestlab.wiki/news/ios-sandbox-escape-is-public-and-apple-hasnt-confirmed-a-fix">iOS Sandbox Escape Is Public, and Apple Hasn’t Confirmed a Fix</a></li>
<li><a href="https://support.apple.com/guide/security/security-of-runtime-process-sec15bfe098e/web">Security of runtime process in iOS, iPadOS, and visionOS</a></li>
<li><a href="https://developer.apple.com/documentation/security/protecting-user-data-with-app-sandbox">Protecting user data with App Sandbox - Apple Developer</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#Apple`, `#mobile security`

---

<a id="item-2"></a>
## [研究人员称联发科 mt\_wifi 驱动漏洞可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究员 Mohammed al-Ramadany 于 12 月 12 日披露，联发科专有的 mt\_wifi 驱动存在漏洞，攻击者无需密码即可接入 WPA2 或 WPA3 网络，并在 GL.iNet GL-MT6000（Flint 2）路由器上完成了验证。他还声称该漏洞可用于恢复 WPA3 会话密钥，并能在认证之前触发路由器重启，而他检查过的所有固件版本均未修复。 mt\_wifi 驱动被 GL.iNet、华硕、小米、TP-Link、Cudy 等厂商的众多路由器所采用，因此一个能绕过认证前置检查并泄露 WPA3 会话密钥的漏洞，将直接动摇 WPA3 的核心安全承诺，可能影响数量庞大的消费级与中小企业路由器。由于目前只是邮件列表中的简短披露，尚无 CVE 编号或厂商公告，防御方除了关注厂商固件更新之外几乎无从着手。 该结论基于对单台运行未修复固件的 GL.iNet GL-MT6000 的实测，公开报告中并无漏洞利用代码、根本原因分析或受影响版本清单，因此可复现性以及在其他联发科芯片机型上的适用范围仍未得到确认。值得注意的是，恢复会话密钥这一声称超出了传统 WPA2 攻击的范畴——此前的 KRACK 与 Dragonblood 研究都明确指出无法恢复客户端与接入点之间的共享会话密钥。

telegram · zaihuapd · 12月12日 15:44

**背景**: WPA2 与 WPA3 是 Wi-Fi 联盟制定的安全认证标准，用于加密客户端与接入点之间的通信；WPA3 用 Dragonfly（SAE）握手取代了 WPA2 的预共享密钥握手，旨在抵御针对抓包密码的离线字典攻击。mt\_wifi 是联发科的闭源驱动，路由器厂商将其打包进自家 Wi-Fi 芯片组的固件中，因此其中的漏洞会横跨多个品牌扩散，而难以一次性修复。从历史看，KRACK 等 Wi-Fi 攻击针对的是协议握手本身，而本次报告指向的是厂商驱动代码这一更难审计、也更难在各设备上统一修补的层面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access">Wi-Fi Protected Access - Wikipedia</a></li>
<li><a href="https://discuss.privacyguides.net/t/gl-inet-reports-security-incident-affecting-some-routers-and-kvm-devices/42384">GL . iNet Reports Security Incident Affecting Some Routers and KVM...</a></li>

</ul>
</details>

**标签**: `#security`, `#Wi-Fi`, `#MediaTek`, `#WPA3`, `#vulnerability`

---

<a id="item-3"></a>
## [密码学研究者联名呼吁 Anthropic 与 OpenAI 开放模型用于漏洞研究](https://cryptography-letter.ai/) ⭐️ 7.0/10

12 月 11 日，一批密码学研究者通过 cryptography-letter.ai 发表联名声明，呼吁 Anthropic 和 OpenAI 调整政策，在防范滥用的前提下向密码学界开放前沿模型，用于查找密码算法的弱点。研究者指出，攻击者可以转而使用其他模型寻找同样的漏洞，因此单方面限制防御方只会让攻击者占据优势。 这封联名信把 AI 实验室“防滥用”政策与防御方想用同等前沿能力做安全研究之间的矛盾公开化。如果两家公司作出回应，可能会为安全、生物等敏感领域中“经审核的研究者如何获得两用模型访问权”树立先例。 该诉求的定位并非要求无条件开放或开源权重，而是在具备防滥用保障的前提下有条件地开放访问；此前两家公司都曾表示 AI 已暴露出部分广泛使用的密码学实现中的缺陷，并对模型用于此类安全研究作出限制。联名信的核心论点是一种“不对称”逻辑：有心的攻击者并不受任何单一厂商使用政策的约束。

telegram · zaihuapd · 12月12日 05:23

**背景**: 前沿模型是 Anthropic、OpenAI 等实验室发布的能力最强的 LLM，其可接受使用政策通常禁止将模型用于攻击性网络活动，包括攻击密码系统。密码学本身具有两用性：帮助审计者发现弱协议或实现缺陷的推理能力，同样可以帮助他人攻破系统，因此实验室必须判断如何区分防御性研究与攻击行为。与此同时，AI 系统在代码审计、数学推理和模式识别等方面表现日益增强，而这些恰恰是密码分析所需要的技能。这封联名信实际上是学术密码学界在主张：一刀切的限制只会把正当的防御性研究推向限制更少的工具。

**标签**: `#AI safety`, `#cryptography`, `#vulnerability research`, `#open models`, `#AI policy`

---

<a id="item-4"></a>
## [徐直军：华为 2026 年营收有望首破 1 万亿元，昇腾发货量已超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

在 2026 全球核心供应伙伴大会上，华为轮值董事长徐直军表示，公司 2026 年营收有望首次突破 1 万亿元人民币，整体表现好于预期。他还透露，昇腾芯片今年发货量已突破百万颗，超出年初预期，并预计未来 5 年昇腾有望实现 10 倍增长，昇腾芯片将接近每年更新一代、每代算力翻倍。 营收突破 1 万亿元将使华为跻身极少数达到这一规模的中国企业之列，表明其在美国多年的出口管制下基本完成了业务重建。昇腾百万级的发货量对 AI 硬件竞争同样关键：这是迄今最明确的公开信号，说明中国在英伟达 GPU 受限的背景下，实际可部署的国产加速器产能已达到相当规模。 两项数据均由华为心声社区在面向合作伙伴的场合发布，并未提供经审计的财务数据、业务分部拆分或产品结构，因此无法判断这百万级发货量在昇腾 910B/910C 级别的训练芯片与推理卡、模组之间如何分配。华为也没有说明将如何获得足够先进制程产能和高带宽内存，以支撑近乎每年一代的芯片迭代和 10 倍出货增长。

telegram · zaihuapd · 12月12日 06:17

**背景**: 昇腾是华为的 AI 处理器家族，由旗下海思半导体基于达芬奇架构自研设计，并搭配华为自己的 CANN 算子库和 MindSpore AI 框架，构成一套完整的软硬件栈，被定位为英伟达 GPU 的国产替代方案。华为此前的半导体业务受到美国规则的严重冲击，海思被切断美国工具及台积电等代工厂的供应，这也使麒麟 9000S 这类本土制造芯片具有了标志性意义。华为实行轮值董事长制度，由三位副董事长轮流担任最高领导，每人任期六个月；徐直军本轮任期自 2026 年 10 月 1 日至 2027 年 3 月 31 日。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Huawei_Ascend_%28chip%29">Huawei Ascend (chip)</a></li>
<li><a href="https://chinabizinsider.com/huawei-ascend-how-china-built-its-own-ai-chip-ecosystem-under-sanctions/">Huawei Ascend AI Chip: How It Works &amp; Why It Matters</a></li>
<li><a href="https://www.huawei.com/en/news/2026/9/rotating-chairman">Notice on Rotating Chairman Tenure - Huawei</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#Ascend`, `#AI chips`, `#semiconductors`, `#industry news`

---

<a id="item-5"></a>
## [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 上披露，日本证书颁发机构 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器的种子来生成证书序列号，导致序列号随机性不足、可被复现。该问题由第三方研究者发现，Mozilla 于 10 月 30 日通报，受影响证书约 101 万张；SECOM 已于 11 月 5 日更换生成器并移除时间依赖种子，截至 11 月 30 日仍有 143,179 张受影响证书处于有效状态。 序列号是 X.509 证书唯一性与吊销机制的核心标识，生成器可预测会动摇整个依赖 SECOM 签发证书的 PKI 生态的信任基础，涉及 TLS 服务器与企业客户端等场景。由于涉事 CA 属于 Mozilla 根证书 store 计划的成员，这一事件也检验了根存储监管机制如何应对大规模生成缺陷，而非单张证书的误签发。 缺陷根源在于熵源不符合密码学要求：用进程或系统启动时间给随机数生成器做种子，使输出可被猜测，违反了对 CA 序列号须由密码学安全生成器提供至少 64 位熵的预期。即便修复完成，大量仍然有效的证书仍意味着依赖方可能要承担吊销与重签成本，而可预测的序列号也会削弱抗碰撞能力以及证书的唯一可追踪性。

telegram · zaihuapd · 12月12日 13:39

**背景**: 证书颁发机构（CA）是受信任的实体，负责签发将公钥与身份绑定的公钥证书；浏览器和操作系统只有在 CA 根证书位于其信任存储（例如 Mozilla 的根存储）中时才会接受这些证书。每张 X.509 证书都带有由 CA 分配的序列号，该序列号在同一颁发者下必须唯一，并被用于吊销列表（CRL/OCSP）中精确标识被吊销的是哪一张证书。历史上序列号可预测之所以重要，是因为攻击者可以预先算出目标序列号，再结合碰撞攻击（例如 2007 年针对真实证书的 MD5 选择前缀碰撞）伪造出看似合法的证书，这也是标准组织要求序列号必须来自密码学安全随机源的原因。Mozilla 的根存储政策要求 CA 保持监督与合规，严重事故可能导致被取消信任或强制整改。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/">Mozilla Root Store Policy — Mozilla</a></li>
<li><a href="https://en.wikipedia.org/wiki/Public_key_certificate">Public key certificate - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator">Cryptographically secure pseudorandom number ... - Wikipedia</a></li>

</ul>
</details>

**标签**: `#PKI`, `#certificate security`, `#RNG`, `#Mozilla`, `#CA incident`

---

<a id="item-6"></a>
## [OpenFreeMap 称 GitHub Sponsors 搞反抽成比例，吞掉约 5400 美元赞助](https://hyperknot.com/blog/github-sponsors-fee-bug/) ⭐️ 6.0/10

OpenFreeMap 于 12 月 10 日称，自 2024 年 9 月收到首笔一次性赞助以来，GitHub Sponsors 已把约 5400 美元赞助款计为手续费。逾 4200 美元的个人赞助因本应 0% 的抽成被搞反成 100% 而分文未到账，一笔 1000 美元的机构赞助只到账 60 美元——恰好是按全额收取 6% 手续费后的余额。 GitHub Sponsors 是小型开源项目筹资的主要渠道之一，把承诺的 0% 抽成变成 100% 扣款的 bug，直接动摇了这些项目赖以生存的可持续性模式。这一事件还引发平台信任问题：如果打款与手续费核算能悄无声息地颠倒数月，维护者恐怕会重新考虑是否通过 GitHub 接受捐赠。 据 OpenFreeMap 自述，GitHub 为那笔机构赞助开具的收据显示赞助金额 60 美元、赞助手续费 1000 美元、合计 1060 美元，意味着赞助方被全额扣款，而捐款本身却被记成了 GitHub 的手续费。OpenFreeMap 表示已提交支持工单，并建议支持者在问题解决前改用月度赞助。

telegram · zaihuapd · 12月12日 02:04

**背景**: OpenFreeMap 是一个开源地图托管服务，让开发者可以把基于 OpenStreetMap 数据和 MapLibre 的自定义地图嵌入网站和应用，而无需为瓦片托管付费。GitHub Sponsors 是 GitHub 内置的打赏赞助系统，其设计是对个人账户的赞助收取 0% 手续费，对通过组织账户支付的赞助收取约 6% 的小比例手续费，使维护者几乎能全额拿到筹到的钱。这件事之所以受关注，是因为在众多企业使用开源软件却少有出资支持的背景下，这类平台正处在开源基础设施如何筹资的讨论中心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hyperknot.com/blog/github-sponsors-fee-bug/">GitHub Sponsors took a $1,000 fee on a $1,000 donation</a></li>
<li><a href="https://www.gemlist.io/blog/how-much-does-github-sponsors-pay">How Much Does GitHub Sponsors Pay? Developer Earnings... | Gemlist</a></li>
<li><a href="https://www.vibedmarket.com/app/openfreemap">OpenFreeMap — App | Vibed Market</a></li>

</ul>
</details>

**标签**: `#open-source`, `#github-sponsors`, `#funding`, `#platform-bug`, `#oss-sustainability`

---

<a id="item-7"></a>
## [OpenAI 商用产品营收据称距第四季度目标仍差 42%](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 6.0/10

据《华尔街日报》报道，截至 2026 年 11 月，OpenAI 从个人订阅到企业销售的几乎全部业务都落后于内部预期，其中商用产品营收距公司自己设定的第四季度目标仍差 42%。OpenAI 高管据称承认，于 2026 年 11 月 17 日发布的 GPT-6.2 Astra 市场反响不佳，公司希望借助后续新模型的推出重新拉动营收增长。 OpenAI 是生成式 AI 热潮的风向标，如此大的内部营收缺口意味着前沿模型的需求可能比行业支出计划所假设的更快趋于成熟。这一差距的影响远超 OpenAI 本身，因为它直接关系到云厂商、芯片厂商和投资者所作出的巨额数据中心与算力投入，能否被真实的 AI 产品营收所支撑。 该报道覆盖截至 2026 年 11 月的季度，描述的是横跨个人订阅和企业销售的普遍疲软，而非单一业务板块的问题。公开资料显示 GPT-6.2 Astra 具备 100 万 token 上下文窗口、图像理解和工具调用能力，但资深用户评价褒贬不一，批评其错误频发、相较前代模型在实际使用中的提升十分有限。

telegram · zaihuapd · 12月12日 02:23

**背景**: OpenAI 通过个人订阅以及企业/API 两种方式销售其模型，同时已承诺了规模庞大的算力与基础设施支出，而这些投入依赖于营收的快速增长。GPT-6.2 Astra 属于该公司 GPT-6.2 模型家族，于 2026 年 11 月 17 日与 GPT-6.2 Sol 一同发布，且仅面向付费用户开放，外界普遍预期这次发布能成为重要的营收支柱。《华尔街日报》的这篇报道之所以重要，是因为 OpenAI 并未上市、财务披露极少，有关其内部目标的爆料与报道因而成为外界了解其真实经营状况的少数窗口之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GPT-6.2_Astra">GPT-6.2 Astra</a></li>
<li><a href="https://deepai.org/chat/gpt-6.2-astra">GPT - 6 . 2 Astra - DeepAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI business`, `#revenue`, `#GPT-6.2`, `#tech industry`

---

<a id="item-8"></a>
## [据报道 OpenAI 考虑于 2027 年初上市](https://www.businessinsider.com/openai-to-aim-for-a-first-half-of-2027-2026-12) ⭐️ 6.0/10

据报道，OpenAI 已向 IPO 行业相关人士表示，公司在推进 2027 年上半年上市的计划，一位近期与公司管理层讨论过时间安排的人士称，公司私下目标是尽快就绪、争取年初上市。此前首席财务官 Sarah Friar 与总裁 Greg Brockman 曾公开表示，OpenAI 在 2027 年内某个时点上市的可能性较大。 OpenAI 若上市，将成为史上规模最大的科技 IPO 之一，让公开市场投资者首次直接持有领先 AI 实验室的股份，可能重塑整个 AI 板块的估值，并促使竞争对手明确各自的融资路径。同时，上市也会让公司的财务状况与治理结构面临远高于私营阶段的披露要求和审视。 该报道属于推测性消息，依据的是未具名的知情人士，并指出上市估值需要超过 OpenAI 近期融资时设定的 1.25 万亿美元。目前尚无招股文件、承销商、交易所以及确认的时间表披露，因此 2027 年的目标仍可能推迟。

telegram · zaihuapd · 12月12日 02:49

**背景**: IPO（首次公开募股）是私营公司向公众发行股票并在证券交易所上市的过程，使早期投资者的股份转为可交易的股票。OpenAI 最初是一家非营利研究实验室，后来设立了设有利润上限的营利实体，并由基金会控制，它已从微软、软银等投资者处筹集了数百亿美元，但至今仍未上市。2027 年时间表的传闻出现在一批 AI 公司及其投资方寻求上市、以支持巨额算力与数据中心支出的浪潮之中。

**标签**: `#OpenAI`, `#IPO`, `#AI industry`, `#business news`, `#2027`

---

<a id="item-9"></a>
## [Kimi 与华为昇腾完成 K3.1 Pro 超节点训练与推理适配](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 6.0/10

据《科创板日报》12 月 12 日从 2026 昇腾开源软件大会获悉，Kimi 与华为昇腾已完成 K3.1 Pro 大模型在昇腾超节点上的训练和推理适配及协同优化。双方完成了该模型的首日推理适配，并在 128 卡昇腾 Atlas 950 SuperPOD 上完成了 LoRA 微调验证。 这是国产 AI 基础设施栈的一个重要里程碑，表明中国头部大模型能够在华为昇腾硬件上完成端到端的训练与推理，而不必依赖英伟达 GPU。在中国实验室获取美国加速器仍受限的背景下，这一进展增强了昇腾超节点支撑前沿规模模型开发的可行性论据。 此次验证运行在 128 卡 Atlas 950 SuperPOD 上，这只是华为宣称可扩展至 1024 卡“像一台计算机”运行的系统中的一小部分，因此并未披露大规模训练基准数据。公告没有给出吞吐、MFU、时延等指标，也未说明模型参数量；“首日推理适配”更多表明该模型发布当天即可在昇腾上运行，而非描述某项性能结果。

telegram · zaihuapd · 12月12日 09:07

**背景**: 华为昇腾超节点架构（旗舰产品为 Atlas 950 SuperPOD）通过自研 UB Link 互联技术把大量 NPU 连接起来，使其像一台计算机一样工作，面向数据中心内万亿参数级模型的训练与推理。与通用 GPU 集群不同，昇腾要求模型、算子与框架针对 CANN 软件栈专门移植与优化。LoRA（低秩适配）由微软研究人员于 2021 年提出，是一种参数高效微调方法：冻结模型绝大部分权重，只训练少量低秩矩阵，从而大幅降低将大模型适配到新任务所需的算力与显存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.hiascend.com/en-sg/hardware/cluster">Atlas 950 SuperPoD - hiascend.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/LoRA_%28machine_learning%29">LoRA (machine learning) - Wikipedia</a></li>
<li><a href="https://agentaibox.com/en/articles/ascend-supernode-rebuilds-ai-compute-foundation">Ascend Supernode Rebuilds AI Compute Foundation: Why the Agent...</a></li>

</ul>
</details>

**标签**: `#Kimi`, `#Huawei Ascend`, `#LLM infrastructure`, `#training/inference`, `#LoRA`

---