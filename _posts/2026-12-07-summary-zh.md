---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07 23:02:28 +0000
lang: zh
report: default
---

> 从 85 条内容中筛选出 10 条重要资讯。

---

1. [美国国家安全局拟限制 AI 密码学研究，谷歌、OpenAI 与 Anthropic 已暂停相关工作](#item-1) ⭐️ 8.0/10
2. [Telegram 曝高危 RCE 漏洞：播放特制语音消息即可执行任意代码](#item-2) ⭐️ 8.0/10
3. [古尔曼：苹果内部讨论打造 AI 智能体应用商店](#item-3) ⭐️ 7.0/10
4. [pnpm 12.10.0 之前版本存在 CVSS 10 分路径遍历漏洞](#item-4) ⭐️ 7.0/10
5. [哈佛论文：仅 2.9%美国消费者付费使用 AI，年留存率 20%至 45%](#item-5) ⭐️ 7.0/10
6. [特斯拉因估值分歧终止与 SpaceX 合并谈判](#item-6) ⭐️ 7.0/10
7. [纳斯达克正式开启“23/5”全天候交易模式](#item-7) ⭐️ 6.0/10
8. [达里奥·阿莫代伊：Anthropic 与美国不应单方面暂停 AI，但会参与可核查的全球暂停](#item-8) ⭐️ 6.0/10
9. [纽约时报评论：Anthropic 的沉默把 RSA 风波变成一场「假 AI 恐慌」](#item-9) ⭐️ 6.0/10
10. [Telegram 官网上线账号恢复申诉页面 telegram.org/restore](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [美国国家安全局拟限制 AI 密码学研究，谷歌、OpenAI 与 Anthropic 已暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

两名知情人士向路透社透露，美国国家安全局（NSA）正在考虑限制 AI 公司的密码学研究，措施包括要求研究人员持有安全许可，并让 NSA 优先获取 AI 破解密码的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究；OpenAI 与 Anthropic 周六表示，放缓正当研究并不能阻止对手取得类似成果。 若安全许可要求落地，这将成为 1990 年代以来美国对密码学研究最严格的限制，直接影响头部 AI 实验室开展安全研究的方式。它还将引发关于开放研究规范、潜在出口管制以及 AI 安全与安保工作能否留在公共领域的尖锐争议，其影响会外溢到学术界、初创公司和国际合作伙伴。 据报道，这些措施结合了人员层面的审查（要求研究人员获得安全许可）与优先审阅安排（让 NSA 提前看到突破性成果），而不是对该领域一刀切禁止。NSA 与相关公司均未证实细节，而实验室方面的立场是：暂停正当的防御性研究主要拖慢的是防御方，对手则会继续推进。

telegram · zaihuapd · 12月7日 01:24

**背景**: AI 密码分析指的是利用大语言模型及相关机器学习方法来分析密码体制——发现弱点、自动化侧信道分析，并辅助传统上依赖人类专家经验的破译工作。报道中提到的“1990 年代”指向“密码战争”：冷战期间直至 1990 年代，美国通过 CoCom 以及后来的《瓦森纳安排》等机制实施出口管制，限制强加密技术外流，曾迫使 Netscape 等公司在海外发行 40 位加密浏览器、而在国内使用 128 位密钥。随着电子商务发展，这些管制在 1990 年代末大幅放松。如今 AI 被用于后量子密码评估等问题，而这正是情报机构希望掌握可见度的两用安全研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cryptography_law">Cryptography law - Wikipedia</a></li>
<li><a href="https://www.wikiwand.com/en/Export_of_cryptography_from_the_United_States">Export of cryptography from the United States - Wikiwand</a></li>
<li><a href="https://grokipedia.com/page/export_of_cryptography">Export of cryptography</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#NSA`, `#research regulation`, `#AI safety`

---

<a id="item-2"></a>
## [Telegram 曝高危 RCE 漏洞：播放特制语音消息即可执行任意代码](https://x.com/k_firsov/status/2129867812432732298) ⭐️ 8.0/10

12 月 7 日，安全公司 FearsOff 联合创始人兼 CTO Kirill Firsov 与研究人员 h4x0r\_dz 披露了 Telegram 的一个高危远程代码执行（RCE）漏洞：攻击者发送特制音频消息后，受害者只要点击播放就会执行任意代码。在演示视频中，macOS 版 Telegram 播放该音频后直接启动了系统计算器；研究人员称该漏洞影响 iOS、Android 与桌面端，Telegram 安全团队已确认并发布了修复补丁。 Telegram 是全球使用最广泛的即时通讯应用之一，而语音消息是一项几乎零门槛的核心功能——无需下载文件、无需确认附件、无需额外权限，只要点一下播放——因此一个能通过普通聊天消息触发的 RCE 对海量用户而言风险极高。这也再次说明，像 FFmpeg 这样的共享依赖一旦出现解码缺陷，就可能同时波及移动端和桌面端，演变为跨平台的安全事件。 该漏洞被认为源自 Telegram 用于音频处理的开源多媒体库 FFmpeg，研究人员还提到在漏洞挖掘过程中使用了 AI Agent 辅助。截至披露时，具体漏洞成因、受影响版本范围及 CVE 编号均未公开，因此建议用户尽快更新到最新的 Telegram 版本；只有在各客户端完成修复推送、用户实际安装补丁后，风险才算真正消除。

telegram · zaihuapd · 12月7日 11:11

**背景**: FFmpeg 是一个被广泛使用的开源音视频编解码框架，不仅内嵌于 Telegram，也出现在浏览器、播放器和流媒体服务器中。解码器必须解析来自攻击者的不可信数据，因此编解码器中的缓冲区溢出、越界写入等内存安全问题一旦被利用，就可能篡改内存并劫持程序执行流程——这正是从“畸形媒体文件”走向“远程代码执行”的经典路径。Telegram 的语音消息由客户端在本地解码，所以一旦开始播放，存在漏洞的代码就在用户设备上运行了。此次事件也遵循典型的协同披露流程：研究者先私下报告，厂商修复后再公开技术细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vuldb.com/zh/cve/CVE-2026-8461">CVE-2026-8461 in FFmpeg - vuldb.com</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability-disclosure`, `#RCE`, `#telegram`, `#ffmpeg`

---

<a id="item-3"></a>
## [古尔曼：苹果内部讨论打造 AI 智能体应用商店](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

彭博社记者马克·古尔曼 12 月 6 日报道称，苹果内部已讨论过为 AI 智能体打造专门的应用商店，其中一种设想是用户下载 iPhone 应用时自动安装配套智能体，类似于目前应用可附带 iMessage 扩展的做法。他还提到 iOS 27 已内置隐藏机制，可在安装应用时添加“Ask ChatGPT”等 Siri 扩展，苹果能通过配置更新远程封禁扩展，目前白名单中仅有 ChatGPT。 如果苹果把智能体做成应用商店中的一个品类，就能在把 AI 变成 iPhone 体验主入口的同时，保住现有的分发与营收模式——古尔曼估计这块业务年收入超过 200 亿美元。这将使苹果与 OpenAI、谷歌、Anthropic 的智能体平台正面竞争，也会迫使每一位 iOS 开发者思考在应用之外是否还要附带一个智能体。 该计划被描述为尚未确定、仍处于内部讨论阶段，并非已确认的产品。技术上的抓手是类似扩展的捆绑方式，加上服务端白名单与远程封禁开关，使苹果能严密控制哪些第三方 AI 模型可以接入 Siri——目前该机制只允许 ChatGPT 进入。

telegram · zaihuapd · 12月7日 02:01

**背景**: 马克·古尔曼是彭博社长期跟踪苹果的记者，他的 Power On 通讯经常披露苹果内部正在考虑的产品与战略，不过这类早期讨论往往最终并未落地。在苹果生态中，“扩展”（extension）是一种随宿主应用打包的轻量插件：iMessage 扩展可以让 iOS 应用在“信息”里提供功能，苹果会把它们与主应用一同列在 App Store 上。据报道，iOS 27 的 Siri 扩展把同样的封装思路用在 AI 模型上，让 Siri 把自身无法处理的请求转交给 ChatGPT、Gemini 或 Claude 等第三方助手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.apple.com/imessage/">iMessage Apps and Stickers - Apple Developer</a></li>
<li><a href="https://applemagazine.com/siri-extensions-2026/">Siri Extensions Turn Developers Into Apple’s AI... - AppleMagazine</a></li>
<li><a href="https://abhs.in/blog/apple-ios-27-siri-extensions-chatgpt-gemini-claude-distribution-tax-2026">Apple Made Siri the #1 AI Platform Without Training a Single Model</a></li>

</ul>
</details>

**标签**: `#Apple`, `#AI agents`, `#App Store`, `#Mark Gurman`, `#iOS`

---

<a id="item-4"></a>
## [pnpm 12.10.0 之前版本存在 CVSS 10 分路径遍历漏洞](https://www.rapid7.com/db/vulnerabilities/cve-2026-145650/) ⭐️ 7.0/10

Rapid7 漏洞库于 12 月 6 日收录了 CVE-2026-145650，指出 pnpm 12.0.0 起至 12.10.0 之前的版本存在路径遍历漏洞，CVSS 评分为满分 10.0。当启用 enable-global-virtual-store 选项时，恶意依赖可以利用构造的版本字符串把文件写到存储目录之外（包括覆盖 git hooks），从而实现代码执行。 pnpm 是使用最广泛的 JavaScript 包管理器之一，一个仅靠安装恶意依赖就能触发的满分远程代码执行漏洞，会对整个 JavaScript 生态构成严重的供应链风险。任何在使用受影响 pnpm 12 版本并启用了全局虚拟存储的团队都应高度重视，因为攻击者除了让用户正常安装依赖之外无需任何额外操作。 该漏洞源于安装阶段构建槽位路径直接由依赖清单中未经校验的版本字段推导，使得写入可以逃逸出全局虚拟存储目录，落到 .git/hooks/ 之类的位置，并在下一次 git 操作时执行脚本。值得注意的是，公告中提到的 12.x 版本线并不在当前已发布的 pnpm 版本范围内（项目目前仍在发布 10.x），因此在采取行动前应先核实版本号并查阅 pnpm 官方的安全公告。

telegram · zaihuapd · 12月7日 06:48

**背景**: pnpm 是一款 JavaScript 包管理器，以内容寻址的全局存储著称：包在磁盘上只保存一份，再链接进各项目的 node\_modules，从而节省空间并加快安装速度。实验性的 enable-global-virtual-store 选项更进一步，把依赖放进一个共享的虚拟存储中，其目录名根据每个包完整依赖图的哈希生成，而不是每个项目各自的 .pnpm 目录。该机制一旦出现路径遍历漏洞，就意味着本应把依赖文件限制在已知目录内的隔离边界可以被突破。git hooks 是存放在 .git/hooks 中的脚本，git 在提交、检出等事件时会自动执行它们，因此历来是持久化与代码执行的经典目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medium.com/javascript-decoded-in-plain-english/pnpm-10-12-1-the-game-changer-that-made-my-installs-5x-faster-e6afba361724">pnpm 10.12.1: The Game-Changer That Made My Installs... | Medium</a></li>
<li><a href="https://github.com/pnpm/pnpm/issues/9739">enable - global - virtual - store breaks TypeScript type inference · Issue...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#pnpm`, `#supply-chain`, `#package-managers`

---

<a id="item-5"></a>
## [哈佛论文：仅 2.9%美国消费者付费使用 AI，年留存率 20%至 45%](https://fortune.com/2026/12/06/ai-subscription-retention-harvard-study/) ⭐️ 7.0/10

哈佛商学院教授马克·伊根（Mark Egan）牵头的工作论文显示，截至 2026 年 4 月，约 2.9%的美国消费者至少为一项主流生成式 AI 服务付费；OpenAI、Anthropic、谷歌和 xAI 的年留存率为 20%至 45%。该研究基于 1.74 亿消费者、1140 亿笔银行卡交易，并估算价格上涨 10%会使需求下降 46%。 这些发现表明，消费者对生成式 AI 的付费意愿仍然有限且流失率高，削弱了市场对订阅驱动 AI 收入的乐观假设。若年留存率停留在 20%至 45%，AI 厂商可能更依赖企业客户、广告或捆绑销售来支撑巨额基础设施投入。 该研究仍是未经同行评审的工作论文，银行卡交易数据也可能遗漏部分应用商店或企业账单渠道；论文还指出，几乎所有付费用户都选择每月不超过 30 美元的基础套餐。其隐含的价格弹性约为-4.6，意味着提价 10%就会使需求下降 46%，消费者端提价空间有限。

telegram · zaihuapd · 12月7日 09:28

**背景**: ChatGPT、Claude、Gemini 和 Grok 等生成式 AI 服务通常提供免费套餐，并搭配按月订阅的付费档位。“年留存率”衡量付费用户一年后仍继续付费的比例，是订阅业务的关键指标，因为高流失率会限制单个用户的终身收入。“需求价格弹性”描述需求量对价格变化的敏感程度；弹性很高的产品在价格小幅上涨后就会流失大量客户。工作论文是在同行评审和期刊发表前流传的研究，因此其结论应被视为初步结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Price_elasticity_of_demand">Price elasticity of demand - Wikipedia</a></li>
<li><a href="https://www.appflow.ai/blog/optimize-subscription-retention">How to Optimize Subscription Retention Rates for Mobile Apps</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#AI economics`, `#subscription retention`, `#consumer adoption`, `#pricing`

---

<a id="item-6"></a>
## [特斯拉因估值分歧终止与 SpaceX 合并谈判](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

特斯拉于 12 月 7 日向美国证券交易委员会提交 8-K 文件，宣布终止与 SpaceX 有关潜在业务合并的谈判。文件显示，特斯拉董事会为此设立的特别委员会已经解散，其聘请的顾问也已停止服务。 特斯拉与 SpaceX 均由埃隆·马斯克领导，两家公司若合并，将形成规模庞大且结构复杂的交易，因此谈判终止表明双方在估值和治理方面存在重大障碍。这一结果还可能影响投资者对马斯克旗下企业进一步整合的预期。 文件显示，两家公司此前各自成立特别委员会，就潜在合并的具体条款进行谈判，但在估值等多项交易条款上未能达成一致。该披露属于简短的临时报告，并未包含财务条款或谈判破裂的详细原因。

telegram · zaihuapd · 12月7日 12:22

**背景**: 8-K 文件是美国上市公司在定期报告之外向 SEC 提交的临时报告，用于披露重大事件，例如大型公司交易。特别委员会是董事会下设的小组，用于处理可能存在利益冲突的交易，通常会聘请独立顾问评估公平性和估值。估值往往是合并谈判中最棘手的问题，因为双方必须就资产、增长前景和风险的定价方式达成一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.debevoise.com/-/media/files/insights/publications/2026/03/special-committees-in-conflict-transactions-a-prac.pdf?rev=0487b00388954d7897cace0929d9a1ea&amp;hash=DF6B775F0C63867BFD12486A3BEE0901">Special Committees in Conflict Transactions: A Practical Guide</a></li>
<li><a href="https://fastercapital.com/content/Special-Committee--The-Power-of-the-Special-Committee-in-Private-Transactions.html">Special Committee: The Power of the Special Committee in ...</a></li>
<li><a href="https://umbrex.com/resources/private-equity-board-member-handbook/special-committees/">Special Committees - umbrex.com</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#SpaceX`, `#business merger`, `#SEC filing`, `#tech industry`

---

<a id="item-7"></a>
## [纳斯达克正式开启“23/5”全天候交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 6.0/10

纳斯达克于当地时间 2026 年 12 月 6 日（北京时间 12 月 7 日 10:00）正式启动每周 5 天、每天 23 小时的交易模式，将一天划分为隔夜交易、盘前交易、常规交易和盘后交易四个时段，并保留北京时间 09:00 至 10:00 的一小时维护暂停。新日程把每日交易时长拉长到 23 小时，全天只留下一个维护窗口。 这一调整让美国股市接近“全天候”运行，意味着美股的定价过程将越来越多地在亚洲市场开盘时进行，并与 A 股交易时间产生数小时重叠。中国及其他地区的投资者和券商由此面临新的格局：隔夜跳空风险可能被摊平，但市场间的波动也可能实时相互传导。 以北京时间计算，各时段为：隔夜交易 10:00—17:00（纳斯达克时段至 16:55），盘前交易 17:00—22:30，常规交易 22:30—次日 05:00，盘后交易 05:00—09:00，随后是 09:00—10:00 的维护暂停。纳斯达克将此次推行定位为围绕系统韧性、透明度、监管一致性和投资者保护，但隔夜时段的流动性预计将明显薄于常规时段，买卖价差也更宽。

telegram · zaihuapd · 12月7日 02:41

**背景**: 长期以来，美国股市由约 6.5 小时的常规交易时段加上盘前、盘后延时段组成，流动性最集中的始终是常规时段。“23/5”指的是交易所在每周五个交易日里每天开放 23 小时，隔夜交易依托延展后的交易基础设施而非独立平台撮合，从而使订单几乎可以全天候成交。A 股即在上海和深圳上市、按北京时间交易的中国股票，过去与美国交易时段几乎没有重叠。美股交易时间拉长后，在美国收盘后发布的新闻、财报和宏观数据，可以在亚洲市场开盘前就被计入价格。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nasdaq.com/23-5-trading">23/5 Trading Information Hub - Nasdaq</a></li>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.markets.com/education-centre/nasdaq-23-hour-trading">Nasdaq 23-Hour Trading Explained: How Will 23/5 US Stock ...</a></li>

</ul>
</details>

**标签**: `#Nasdaq`, `#trading hours`, `#market structure`, `#financial markets`, `#A-shares`

---

<a id="item-8"></a>
## [达里奥·阿莫代伊：Anthropic 与美国不应单方面暂停 AI，但会参与可核查的全球暂停](https://x.com/darioamodei/status/2129780817027379486) ⭐️ 6.0/10

12 月 7 日，Anthropic CEO 达里奥·阿莫代伊在 X 上重申：Anthropic 与美国 AI 行业都不应单方面暂停研发，但若达成一项涵盖中国且可核查的全球暂停协议，他愿意参与；不过他坦言这一设想实现并长期维持的可能性极低。他转而主张推动“全球协同放缓”，即通过民主国家内部的强监管、芯片出口管制、打击模型蒸馏以及强化实验室安全来共同实现。 这番表态把 Anthropic 的政策立场讲得更具体：在 AI 安全讨论从抽象警告转向现实政策工具的背景下，它将芯片出口管制和反蒸馏执法定位为安全手段而非单纯的贸易措施。由于 Anthropic 是最具影响力的前沿实验室之一，其 CEO 实际上主张“拖慢竞争对手”是争取对齐研究时间的正当路径，因此该表态会被政策制定者与竞争对手密切关注。 阿莫代伊估计，监管、出口管制、反蒸馏措施与实验室安全这套组合拳大概率能为 AI 安全与对齐研究争取到至少一到两年的关键时间；他还提到技术快速落地带来的就业冲击，认为这是需要适度放缓部署节奏的理由。他自己点出的关键前提是可核查性：只有当各方（尤其是中国）的遵守情况能够被实际核查时，暂停才有意义。

telegram · zaihuapd · 12月7日 04:19

**背景**: 前沿 AI 实验室长期争论是否应当暂停研发：单方面暂停通常被视为自损，因为会把领先地位让给继续推进的竞争者，因此讨论往往会转向协调一致或可核查的多边限制。模型蒸馏——用大模型的输出训练小模型——本是常见技术，但 OpenAI、Google、Anthropic 等美国实验室近来把 DeepSeek 等中国对手未经授权的蒸馏行为定性为法律与伦理问题。美国自 2022 年 10 月起对华实施并多次收紧先进 AI 芯片出口管制，限制高性能加速器销往中国；而对齐研究指的则是确保先进 AI 系统与人类价值观保持一致的技术工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/United_States_New_Export_Controls_on_Advanced_Computing_and_Semiconductors_to_China">United States New Export Controls on Advanced Computing and ...</a></li>
<li><a href="https://www.storyboard18.com/digital/openai-google-anthropic-join-hands-to-curb-ai-model-copying-by-chinese-rivals-94420.html">OpenAI, Google, Anthropic join hands to curb AI model ... - Storyboard18</a></li>
<li><a href="https://aisecurityandsafety.org/en/glossary/ai-alignment-research/">AI Alignment Research — AI Safety &amp; Security Definition</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#AI safety`, `#Anthropic`, `#US-China tech competition`, `#export controls`

---

<a id="item-9"></a>
## [纽约时报评论：Anthropic 的沉默把 RSA 风波变成一场「假 AI 恐慌」](https://www.nytimes.com/2026/12/05/opinion/anthropic-ai-panic-research.html) ⭐️ 6.0/10

纽约时报一篇评论文章认为，最近的「Anthropic RSA 风波」是又一场「假 AI 恐慌」：起因是关于一篇尚处禁发期、据说能攻破 RSA 加密的数学研究的传闻，以及一名 Anthropic 安全工程师在周日凌晨关联了一个预告「即将发布声明」的站点。文章的核心观点是，局面失控并非因为传闻本身，而是因为 Anthropic 保持沉默，任由政府、网络评论者和地方电视台去填补信息真空。 文章主张，当传闻涉及公共安全时，AI 公司有义务作出说明；监管也不应被一轮又一轮的恐慌推着走，而应建立在透明与问责之上。这一论点的影响远超本次事件本身，因为它定下了 AI 公司、政府和公众未来如何应对下一波耸动（且可能毫无根据）的 AI 说法的基调。 评论指出，对懂行的人来说，线索早就指向虚惊一场；但信息空白却被政府表态、要求立刻采取极端措施的呼声，以及认真讨论「Anthropic 是不是把互联网弄坏了、而且可能永远坏了」的地方电视台节目所填满。由此引发的争论与其说关乎密码学，不如说关乎 AI 实验室在研究仍处禁发期时究竟该公开到什么程度。

telegram · zaihuapd · 12月7日 05:38

**背景**: RSA 是历史最悠久、使用最广泛的公钥密码系统之一，其安全性建立在分解两个大素数乘积的难度之上，银行、医院、通信网络等场景的安全数据传输都依赖它，因此「RSA 被攻破」的可信说法本身就会构成真正的全球性安全事件。Anthropic 是一家总部位于旧金山的 AI 安全与研究公司，属于公益公司（PBC），旗舰产品是 Claude 系列大语言模型，并公开以「负责任地开发 AI」自我定位——正因如此，它的沟通选择才会成为公共利益议题。所谓「禁发期」（embargo）是指研究或新闻材料在约定日期之前不得公开发表的前提下提前提供给特定对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RSA_encryption">RSA encryption</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anthropic">Anthropic - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 这篇评论获得了 Yann LeCun、Steven Pinker 等人的转发与赞同，但也有人提出反驳，争论集中在 AI 实验室对未经证实或仍处禁发期的研究究竟应该公开到什么程度。总体情绪分成两派：一方要求更高的透明度，另一方则警告过早披露本身也可能放大虚假恐慌。

**标签**: `#AI policy`, `#AI panic`, `#Anthropic`, `#public communication`, `#cryptography`

---

<a id="item-10"></a>
## [Telegram 官网上线账号恢复申诉页面 telegram.org/restore](http://telegram.org/restore) ⭐️ 6.0/10

Telegram 在官网新增 telegram.org/restore 页面，供账号被他人获得访问权限或已无法登录的用户提交恢复申诉。页面会逐步询问用户的具体情况，并把申诉转交给 Telegram 平台管理方审核处理。 在此之前，Telegram 并没有一个公开、官方的自助渠道供无法登录的用户求助，丢失手机号、忘记两步验证密码或账号被劫持的用户往往只能求助于收费的第三方“找回服务”，或者干脆放弃账号。官方申诉入口为受影响用户提供了一条正当的找回路径，也降低了他们轻信非官方中介的风险。 Telegram 建议用户尽量使用平时登录账号的设备和网络连接填写申诉，以便更快得到处理。该页面属于申诉制而非自动处理流程，账号能否恢复由平台管理方判断，官方并未公布成功率的保证或处理时限。

telegram · zaihuapd · 12月7日 10:24

**背景**: 通常情况下，Telegram 账号与手机号绑定：在新设备登录需要短信或应用内验证码，若开启了两步验证还需输入云端密码。一旦手机号丢失，或把一次性验证码交给钓鱼攻击者（即常见的“Telegram 验证码骗局”），用户就可能永久无法登录；长期不活跃的账号还可能按 Telegram 的不活跃政策被删除。由于 Telegram 过去几乎不提供直接的人工客服支持，各类找回教程和收费的“账号找回服务”便填补了这一空白。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Telegram_verification_code_scam">Telegram verification code scam</a></li>
<li><a href="https://drfone.wondershare.com/app-password/how-to-recover-telegram-account.html">How to Recover a Telegram Account in 2026 (Quick Guide)</a></li>
<li><a href="https://tg-staff.com/en/blog/telegram-support-for-account-recovery/">Telegram Account Recovery Guide: Efficient Customer... | TG-Staff</a></li>

</ul>
</details>

**标签**: `#Telegram`, `#account recovery`, `#security`, `#privacy`, `#product update`

---