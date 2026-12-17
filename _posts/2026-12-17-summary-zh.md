---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17 23:02:24 +0000
lang: zh
report: default
---

> 从 83 条内容中筛选出 6 条重要资讯。

---

1. [Linux 内核 kTLS 爆出“Dirty Wrap”漏洞，本地用户可提权至 root](#item-1) ⭐️ 8.0/10
2. [腾讯混元发布混元图像 3.5，主打专业视觉设计](#item-2) ⭐️ 6.0/10
3. [谷歌测试翻页需登录：不登账号看不到更多搜索结果](#item-3) ⭐️ 6.0/10
4. [中金报告：红果日活 2.24 亿，人均单日使用 173 分钟](#item-4) ⭐️ 6.0/10
5. [苹果收紧中国大陆 Apple 账户换区规则：需 +86 手机号并设 90 天等待期](#item-5) ⭐️ 6.0/10
6. [AMD 披露 Radeon 显卡 vBIOS 漏洞，RX 5000 与 RX 6000 系列确认不予修复](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Linux 内核 kTLS 爆出“Dirty Wrap”漏洞，本地用户可提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的可用利用代码。该漏洞允许本地普通用户改写其仅具备只读权限的文件在页缓存中的内容，研究者称只需一个脚本、约一秒即可在 6 个主要发行版系列的默认配置下拿到 root 权限。 该漏洞影响从 Linux v4.20 到 v7.4-rc6 的未修复内核以及包括 RHEL 8.10 在内的部分向后移植内核，波及 RHEL、AlmaLinux、Rocky、Oracle、CloudLinux 8-10 以及 Debian 12/13、Ubuntu 24.04，覆盖面极广。由于利用仅需本地代码执行权限和已加载的 tls 模块，在启用该模块的宿主机上还可作为容器逃逸通道，对多租户和共享托管环境的威胁尤为突出。 该漏洞无法远程利用，且要求已加载 tls 内核模块；RHEL/CentOS 6 和 7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块而被认为通常难以利用。Niccolini 称他曾利用该漏洞从无挂载、未添加任何额外权限的默认 Docker 容器逃逸到宿主机 root，涉及 Ubuntu 22.04 和 24.04。

telegram · zaihuapd · 12月17日 03:32

**背景**: kTLS 是 Linux 内核中的 TLS 记录层实现：TLS 握手仍在用户空间完成（例如由 OpenSSL 完成），随后把加密连接状态安装进内核，使收发数据时的加密在内核中执行，避免额外的用户空间内存拷贝，甚至可卸载到网卡硬件。所谓“Dirty Wrap”与 Dirty Pipe（CVE-2022-0847）属于同一类技术路线：内核在管理只读文件背后的内存页时出现缺陷，攻击者便能把篡改后的数据插入页缓存。这类漏洞威力很大，因为覆盖 setuid 程序或 root 属主的配置文件在缓存中的内容，可以完全绕过正常的文件权限检查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap: any user becomes root through kTLS</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27;Dirty Wrap&#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://kernel-internals.org/net/ktls/">Kernel TLS ( kTLS ) - Linux Kernel Internals</a></li>
<li><a href="https://dirtypipe.cm4all.com/">The Dirty Pipe Vulnerability — The Dirty Pipe Vulnerability ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#CVE`, `#container escape`

---

<a id="item-2"></a>
## [腾讯混元发布混元图像 3.5，主打专业视觉设计](https://mp.weixin.qq.com/s/-QoneSVOidO5HAzHU0A8yg) ⭐️ 6.0/10

腾讯混元正式发布专业级生图模型混元图像 3.5（Hy Image3.5），支持文生图、图生图、最高 2K 分辨率以及多轮连续编辑。该版本新增透明生成、组图生成、视觉指代三项能力，面向商业海报、剧集分镜、UI 设计、电商素材、Live2D 和游戏视觉等场景。 此次发布表明国内大厂正把图像模型从单次生成推向可落地到设计生产流程的方向，核心竞争点转向可控性与可编辑性。2K 图像 0.20 元/张的公开 API 定价，以及同步上线元宝、WorkBuddy 等自有应用，为国内商业生图市场提供了一个明确的价格与性能参照。 腾讯称其内部盲测显示正式版综合能力较 preview 提升超过 30%，中文文生图、中文图生图和多轮一致性分别提升 20%、27% 和近 50%。图生图路径支持单次请求最多 5 张参考图、多种画幅比例，并能在多轮编辑中较好地保持角色、产品与品牌元素一致；但官方并未披露模型架构、训练数据和评测方法，上述基准成绩为企业自测、尚无独立验证。

telegram · zaihuapd · 12月17日 08:59

**背景**: 图像生成模型通常将文本提示（文生图）或已有图片（图生图）转换为新的图像；近期的关注重点正从画面美感转向可控性——在多轮编辑中保持角色或产品一致、精确增删元素，并产出设计师真正可用的素材。透明底生成和组图（成系列一致风格）生成对 UI 素材、Live2D 角色绑定和游戏美术流程尤为重要，因为这些环节需要抠图图层和风格统一的系列变体。视觉指代则允许用户指向特定区域或参考图像，而不只依赖文字描述，从而降低提示词歧义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cls.cn/detail/2565434">腾 讯 混 元 发布 图 像 生 成 模型Hy Image3.5 大厂 生 图 竞争再升级</a></li>
<li><a href="https://ai-bio.cn/hy-image3-5-preview/">Hy Image3.5 preview – 腾 讯 混 元 推出的专业级 生 图 模型 | AI工具箱</a></li>
<li><a href="https://hunyuan.tencent.com/">腾 讯 混 元</a></li>

</ul>
</details>

**标签**: `#image-generation`, `#text-to-image`, `#Tencent Hunyuan`, `#multimodal AI`, `#model-release`

---

<a id="item-3"></a>
## [谷歌测试翻页需登录：不登账号看不到更多搜索结果](https://searchengineland.com/google-search-testing-forcing-searchers-to-sign-in-to-get-more-search-results-484223) ⭐️ 6.0/10

谷歌正在小范围测试一种新的真人验证方式：用户翻过搜索结果的前几页后，页面不再弹出验证码，而是弹出「登录以继续」的提示，要求登录谷歌账号以证明自己是真人并查看更多结果。该提示语于 2026 年 12 月被报道，已有用户在 Chrome 无痕模式下实测触发，且触发条件仅限于翻页之后，前几页结果仍可正常查看。 如果这一登录门槛大面积铺开，SEO 排名监测工具和搜索结果抓取服务将首当其冲，因为它们依赖匿名访问更深层的结果页面来批量监测关键词排名，这可能导致成本上升甚至现有抓取链路失效。同时这也标志着谷歌对开放网络访问的拦截方式发生转变，从无状态的验证码挑战转向基于身份的账号登录。 谷歌此前一直使用验证码拦截疑似机器人的访问，此次测试是用基于账号的登录门槛取代这一机制，而非完全取消验证。目前测试仅限部分用户，前几页结果不受影响，是否会从这一小规模试验扩大推广尚不明确。

telegram · zaihuapd · 12月17日 09:29

**背景**: 搜索引擎结果页（SERP）抓取是 Ahrefs、SEMrush、Serpwoo 等排名监测工具的核心手段，这类工具过去依赖 &amp;num=100 之类的参数在单次请求中获取多达 100 条结果，以减少请求次数。由于这类自动化行为看起来像机器人流量，谷歌长期用 reCAPTCHA 验证码来守护搜索入口，而抓取方则依靠代理、无头浏览器以及商业 SERP API 服务绕过拦截。用账号登录取代验证码，相当于增加了一道仅靠代理和轮换 IP 难以绕过的身份门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://drmarketing.tw/num-100/">再見了 &amp;num=100！ Google 改寫了 SEO 的遊戲規則 - DRM深耕行銷</a></li>
<li><a href="https://www.novada.com/cn/blog-ordinary/what-is-dom-at-scale-why-scrapers-break-and-how-to-fix-the-render-layer/">什么是 DOM：渲染层导致 爬 虫 失效及解决方法 - Novada</a></li>

</ul>
</details>

**标签**: `#Google Search`, `#SEO`, `#web scraping`, `#anti-bot`, `#user authentication`

---

<a id="item-4"></a>
## [中金报告：红果日活 2.24 亿，人均单日使用 173 分钟](https://weibo.com/1642634100/RwmRiDDh3) ⭐️ 6.0/10

中金公司发布《AI 应用参考（8）：AI 短剧》报告，称字节跳动旗下免费短剧平台红果 11 月日活用户达 2.24 亿，人均单日使用时长 173 分钟，高于抖音、B 站、微信和小红书。报告还指出，字节已形成由 Seedance 与即梦提供制作工具、番茄小说承接 IP 供给、抖音和红果完成分发与变现的闭环。 若数据准确，173 分钟的人均单日时长意味着一个免费短剧 App 的粘性已超过国内头部超级应用，说明 AI 短剧已从边缘试验变成主流内容品类。报告勾勒的“工具—IP—分发—变现”闭环，也为 AI 内容如何端到端商业化提供了早期范本，对其他平台和 AI 视频模型厂商都有参考价值。 报告补充称，10 月红果总榜前五名全部由 AI 短剧包揽，字节海外产品 PineDrama 月活已超 4500 万，而微信生态内的短剧时长约为红果的 10%。报告还引用 QuestMobile 数据称，截至 2026 年 5 月红果免费短剧月活达 3.56 亿、同比增长 79.1%，但未披露 173 分钟这一指标的具体统计口径。

telegram · zaihuapd · 12月17日 10:04

**背景**: 红果短剧是字节跳动于 2023 年 4 月上线的免费短剧 App，靠免费观看加广告的模式迅速做大规模，用户量已超过部分长视频平台。Seedance 是字节 Seed 团队的视频生成模型，支持文生视频和图生视频，具备多镜头叙事能力并可输出 1080p 视频；即梦（Dreamina）则是字节旗下的 AI 创作平台，可用提示词生成图像与视频内容。AI 短剧通常将这类生成工具与番茄小说等平台的 IP 剧本结合，再通过抖音和红果分发，以广告和应用内付费实现变现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://h5.ifeng.com/c/vivoArticle/v002nvp4DKyQzfIqv26bk4MXUgQkzW--qCU91sM93TwZjnds__?isNews=1&amp;showComments=0">从易烊千玺“被出演”到BuzzFeed倒闭：AI内容是否应有边界</a></li>
<li><a href="https://seed.bytedance.com/zh/seedance">Seedance</a></li>
<li><a href="https://www.amz123.com/t/FyJG5Xt7">关注｜ 红 果 短 剧 月活达1.58亿，同门Melolo... -AMZ123跨境导航</a></li>

</ul>
</details>

**标签**: `#AI短剧`, `#字节跳动`, `#行业报告`, `#用户数据`, `#内容平台`

---

<a id="item-5"></a>
## [苹果收紧中国大陆 Apple 账户换区规则：需 +86 手机号并设 90 天等待期](https://support.apple.com/zh-cn/118283) ⭐️ 6.0/10

苹果更新官方支持页面，针对涉及中国大陆的账户换区新增多项限制：用户将 Apple 账户地区切换至中国大陆时，必须关联 +86 手机号并通过短信验证，切换完成后需等待 90 天才能再次更改，且官方客服无法缩短或跳过这一等待期。此外，自 2027 年 1 月 21 日起，将账户从中国大陆迁至其他地区后也须等待 90 天才能切回；若持有人为“家人共享”组织者，该限制将同步适用于群组内所有成员。 这一调整显著限制了中国大陆用户、开发者及账号服务商在境内外迁移 Apple 账户的灵活性，使通过注册外区 Apple ID 来获取国区 App Store 未上架应用和服务的做法变得更加困难。它也表明中国在平台层面的身份与账户规则持续收紧，苹果账户体系正更紧密地与本地手机号实名验证要求对齐。 该 90 天等待期由苹果强制执行且明确不可豁免，即便联系官方客服也无法缩短；2027 年生效的扩展规则专门针对迁出中国大陆的账户，并在组织者换区时连带覆盖家人共享群组的所有成员。值得注意的是，在等待期内用户仍可将账户地区更改为其他国家或地区，限制专门针对切回中国大陆这一操作。

telegram · zaihuapd · 12月17日 13:47

**背景**: Apple 账户的地区决定了用户看到的 App Store 商店、可用的支付方式，以及能够获取的应用、订阅和媒体内容，因此用户常通过切换地区来获取本地未提供的内容。换区一向要求先清空账户余额并取消订阅，苹果近年来还不断增加验证环节，尤其是在中国——当地网络账户日益与基于手机号的实名身份核验绑定。家人共享允许一名组织者与最多五名成员共享购买项目、订阅和存储空间，这也是为何针对组织者的规则现在会波及整个群组。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/043/734.htm">苹果收紧 Apple 账 户 限 制 ：中 国 大陆需绑定 +86 手机号、新增 90...</a></li>
<li><a href="https://account.apple.com/">Manage your Apple Account</a></li>

</ul>
</details>

**标签**: `#Apple`, `#China`, `#account-policy`, `#App Store`, `#platform-regulation`

---

<a id="item-6"></a>
## [AMD 披露 Radeon 显卡 vBIOS 漏洞，RX 5000 与 RX 6000 系列确认不予修复](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 6.0/10

2026 年 12 月 8 日，AMD 发布两份安全公告（AMD-SB-6023 与 AMD-SB-6017），披露 Radeon 显卡 vBIOS 固件中的多处漏洞，其中 CVE-2023-20502 在 CVSS 4.0 下评分为 8.5 分。AMD 确认 Radeon RX 5000 和 RX 6000 系列因硬件及固件更新能力受限将不会提供修复，而 RX 7000 系列已有修复固件，RX 9000 系列不受影响。 这是一项值得关注的“生命周期终止”式安全决定：保有量庞大的 RX 5000（RDNA 1）和 RX 6000（RDNA 2）显卡将被永久置于未修复状态，厂商公开承认漏洞存在，用户却无法在固件层面加以修补。这也凸显了 GPU 固件的普遍难题——它固化在硬件之中，无法像普通软件那样通过常规驱动更新来修补。 这些漏洞的利用需要本地访问权限，因此实际攻击面相对有限；在受支持的显卡上，修复需使用 AMD 的 Radeon Firmware Updater 工具，而非普通的驱动更新。CVE-2023-20502 具体涉及视频引导加载程序（video boot loader），AMD 将旧卡无法修复归因于其硬件或固件更新能力的局限，而非单纯的停止支持决策。

telegram · zaihuapd · 12月17日 15:02

**背景**: vBIOS 是直接嵌入显卡的固件，负责在启动时初始化 GPU 并管理底层硬件操作，这与以软件形式发布、随时可以更新的常规显卡驱动不同。由于它存放在板载闪存中，修补它需要厂商提供固件更新工具，并针对每种板卡设计做验证工作。漏洞严重程度采用 CVSS 4.0 评分，这是 FIRST 维护的通用漏洞评分系统于 2023 年 11 月发布的版本，10 分中的 8.5 分属于高危级别。NVIDIA 近期也披露过类似的 vBIOS 问题，说明 GPU 固件正成为被日益审视的攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.amd.com/en/resources/product-security/bulletin/amd-sb-6023.html">AMD Video BIOS Vulnerabilities</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000...</a></li>
<li><a href="https://wccftech.com/amd-reveals-serious-security-flaws-affecting-radeon-rx-5000-rx-6000-rx-7000-gpus-but-older-cards-wont-receive-fixes/">AMD Reveals Serious Security Flaws Affecting Radeon RX 5000, RX...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#AMD`, `#GPU firmware`, `#CVE`

---