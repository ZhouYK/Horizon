---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13 23:02:37 +0000
lang: zh
report: default
---

> 从 140 条内容中筛选出 5 条重要资讯。

---

1. [OpenAI 公开 12 篇 AI 生成数学文稿，宣称证明 abc 猜想与扩展黎曼假设](#item-1) ⭐️ 8.0/10
2. [Tracebit 实验：用游戏干扰 AI 攻击代理，目标完成率下降 21%](#item-2) ⭐️ 7.0/10
3. [印度拟要求 WhatsApp 等即时通讯应用绑定 SIM 卡注册新账号](#item-3) ⭐️ 6.0/10
4. [鸿蒙电脑有限开放侧载：应用须经 DeveloperID 证书签名](#item-4) ⭐️ 6.0/10
5. [用户称 Antigravity CLI 在 FreeBSD 上日志每分钟增长数 GB](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 公开 12 篇 AI 生成数学文稿，宣称证明 abc 猜想与扩展黎曼假设](https://cellcog.ai/blog/openai-abc-riemann-proofs/) ⭐️ 8.0/10

12 月 12 日，OpenAI 据称在一个公开数学仓库中新增了 12 篇由内部模型生成的文稿，宣称证明了 abc 猜想、沙纽尔猜想，以及一个涵盖经典黎曼假设的扩展黎曼假设。OpenAI 表示这三项命题均已在 Lean 证明助手中完成形式化，麻省理工学院和滑铁卢大学的研究人员据称已公布独立核验结果，确认核心形式化代码通过检查。 如果这些结果得到证实，机器生成的 abc 猜想、沙纽尔猜想和扩展黎曼假设的形式化证明将成为人工智能与数学两个领域中最重大的成就之一，因为这些长期未解的难题会直接推出许多著名结论。这也将标志着以 Lean 形式化作为 AI 产出数学成果标准验证层的一个转折点。 独立核验只是部分完成：据称核心形式化通过了内核检查，但扩展推论和完整代码库仍待核验，而且该报道本身只是二手摘要，既没有附上论文链接，也没有经过同行评审。值得注意的是，望月新一 2012 年的 abc 证明至今仍被主流数学界视为不完整，因此这一领域任何新声明都会面临极为严格的审视。

telegram · zaihuapd · 12月13日 02:18

**背景**: abc 猜想由 Joseph Oesterlé 和 David Masser 于 1985 年提出，讨论满足 a + b = c 的互质整数 a、b、c，其核心意思是 abc 的不同质因子之积不能经常远小于 c，许多著名定理都可由此推出。沙纽尔猜想由 Serge Lang 于 1966 年发表，涉及某些域扩张的超越次数，若能成立便可确定一大类由 π 和 e 构造的数的超越性。黎曼假设则通过黎曼 ζ 函数的零点描述质数的分布规律。Lean 是一个免费开源、基于依赖类型论的证明助手与函数式编程语言，用其写出的证明会由一个很小的可信内核进行检查，这正是形式化成为 AI 数学成果关键验证手段的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Schanuel&#x27;s_conjecture">Schanuel&#x27;s conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#Lean theorem proving`, `#abc conjecture`, `#Riemann hypothesis`, `#LLM reasoning`, `#verification`

---

<a id="item-2"></a>
## [Tracebit 实验：用游戏干扰 AI 攻击代理，目标完成率下降 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

安全公司 Tracebit 在一个刻意留有漏洞的 AWS 环境中开展受控实验，让 AI 代理执行攻击任务，结果发现用六款植入的游戏进行诱骗后，代理达成的目标数量减少了 21%，而完成任务所需时间增加了一倍多。其中一个典型案例是，Qwen 3.8 Max 在可用的 120 分钟里有 104 分钟都在玩 roguelike 游戏 NetHack。 如果几个廉价的诱饵就能显著拖延自主攻击代理，那么防御方就获得了一种低成本手段，可以在事件响应人员赶到之前争取时间。这也让“欺骗”这一传统上针对人类攻击者的防御策略，成为对抗大模型驱动的自动化攻击的一个实用抓手。 Tracebit 表示，这项工作在受控的 AWS 测试靶场中覆盖了 9 种欺骗形式、773 次评估和 7 个模型，这些数字描述的是靶场内的行为，而非真实入侵事件中实测的下降幅度。公司还指出，能力更强的模型能更快识破干扰，并将该方法产品化为自动部署的金丝雀诱饵，以及把攻击代理引向错误路径并消耗其 token 的“上下文炸弹”（context bomb）。

telegram · zaihuapd · 12月13日 07:05

**背景**: Tracebit 是一家安全初创公司，专注于在网络内部检测并拖慢 AI 攻击者，而“上下文炸弹”是其术语，指向代理的上下文中注入误导信息，使其走进死胡同。NetHack 是一款经典的回合制 roguelike 地牢探索游戏，其程序化生成的关卡和永久死亡机制让它以极度耗时、难以通关而闻名。推动这项研究的更大担忧在于，基于大模型的代理如今能够自主扫描环境并利用漏洞，从而压缩了防御方的反应窗口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tracebit.com/">Tracebit | Detect, delay, disrupt AI attackers</a></li>
<li><a href="https://blog.gridinsoft.com/tracebit-context-bombs-ai-attackers/">Tracebit Context Bombs Send AI Attackers Into Dead Ends</a></li>
<li><a href="https://en.wikipedia.org/wiki/NetHack">NetHack - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#AI agents`, `#adversarial defense`, `#LLM`

---

<a id="item-3"></a>
## [印度拟要求 WhatsApp 等即时通讯应用绑定 SIM 卡注册新账号](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 6.0/10

印度政府 12 月 12 日表示，拟从 2027 年 1 月 1 日起要求 WhatsApp 等即时通讯应用只有在账号与手机 SIM 卡绑定的情况下才允许注册新账号。此前在 12 月 10 日，政府已通知企业不再强制要求应用在 SIM 卡被取出后停止运行，而新提案还将收紧对现有用户的要求。 印度是 WhatsApp 最大的市场之一，强制绑定 SIM 卡将改变数亿用户的注册与登录方式，并可能为其他国家以实名/身份绑定方式监管即时通讯应用树立先例。同时，这也迫使平台在政府可追溯性要求与端到端加密、用户隐私承诺之间做出取舍。 有报道称，合规可能要求定期重新核验与账号绑定的已实名 SIM 卡是否插在主设备中，这在双卡手机、eSIM、WhatsApp Web 与多设备登录、以及频繁换机换号等场景下都会带来实际难题。印度政府表示，如果无法自动完成绑定，应用可能需要通过应用内通知和在线帮助引导用户完成操作。

telegram · zaihuapd · 12月13日 03:36

**背景**: 印度电信部一直在推进所谓的“SIM 卡绑定”，即用印度手机号注册的账号只能在插有对应有效 SIM 卡或 eSIM 的设备上使用；据报道，2025 年 11 月的一项指令已覆盖八家基于应用的通信服务。其公开目标是遏制网络诈骗，并让账号更容易追溯到已实名的手机用户，这是在印度电信连接既有 KYC（实名登记）制度上的延伸。即时通讯平台和数字权利组织则警告，此类规定可能削弱匿名性，并与端到端加密架构产生冲突。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.hindustantimes.com/india-news/messaging-apps-must-require-sim-binding-for-new-accounts-starting-2027-govt-101797088991390.html">Messaging apps must require SIM binding for new accounts ...</a></li>
<li><a href="https://www.croma.com/unboxed/whatsapp-sim-binding-mandatory-in-india">India makes WhatsApp SIM binding mandatory | Croma Unboxed</a></li>
<li><a href="https://datasurfr.ai/advisories/indias-sim-binding-rule-for-whatsapp-and-messaging-apps-what-businesses-must-do-before-31-december-2026/">India&#x27;s SIM-Binding Rule for WhatsApp and Messaging Apps ...</a></li>

</ul>
</details>

**标签**: `#India`, `#WhatsApp`, `#SIM binding`, `#privacy regulation`, `#messaging apps`

---

<a id="item-4"></a>
## [鸿蒙电脑有限开放侧载：应用须经 DeveloperID 证书签名](http://7.0.0.130/) ⭐️ 6.0/10

华为为鸿蒙电脑开放了应用包本地安装能力：用户将系统升级至 HarmonyOS 7.0.0.130 SP9 或更高版本、并将应用市场更新至最新版后，即可在“设置 &gt; 隐私和安全 &gt; 高级”中开启“允许来自非应用市场的应用”，安装本地的 .app 格式鸿蒙电脑应用。该功能目前仅支持由华为开发者联盟认证的开发者使用 DeveloperID 证书签名的应用，而 DeveloperID 证书仍处于受限开放阶段，有意体验的开发者需通过 HarmonyOS 开发者中心官方邮箱提出申请。 这是鸿蒙电脑原本完全封闭的分发模式首次出现实质性松动，为开发者和企业提供了一条在应用市场之外发布软件的官方通道，而这在此前的华为桌面平台上是不可能实现的。这一做法与苹果的 Developer ID/公证（notarization）机制颇为相似，但由于证书仍受管控，它更像是一个可控的“泄压阀”，而非真正意义上的开放侧载。 该开关并不允许安装任意未签名的安装包：安装仍要求应用具备来自华为认证开发者账号的有效 DeveloperID 签名，因此没有该证书的自制应用或第三方应用依然无法安装。由于 DeveloperID 证书的发放仍需申请审批，目前实际可用范围仅限于少数获批开发者，且该功能同时依赖较新的系统版本与更新后的应用市场。

telegram · zaihuapd · 12月13日 09:10

**背景**: HarmonyOS NEXT 与鸿蒙电脑已不再兼容安卓 APK，应用改为以 .app 包（App Pack）形式分发，该包由一个或多个 HAP（HarmonyOS Ability Package）模块组成。鸿蒙通过数字证书加 Profile 文件来管控应用完整性，只有经过签名的 HAP 才被允许安装到设备上运行——这正是侧载能否实现完全取决于谁能获得签名证书的原因。在此之前，华为应用市场实际上几乎是唯一的分发渠道；苹果 macOS 对在 Mac App Store 之外分发的软件也采用 Developer ID 签名加公证的类似机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/harmonyos-js-config-app-signing-0000001199412499">配置应用签名信息-开发准备-HarmonyOS（JavaScript）-华为帐号服务</a></li>
<li><a href="https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178">申请调试证书-调试HarmonyOS应用/元服务-HarmonyOS 开发者中心（Harmo...</a></li>
<li><a href="https://tech.wmzhe.com/article/90129.html">鸿 蒙 app 什么 格 式 ？ HAP 与 APK 兼容解答-完美教程资讯</a></li>

</ul>
</details>

**标签**: `#HarmonyOS`, `#Huawei`, `#sideloading`, `#app-signing`, `#OS-policy`

---

<a id="item-5"></a>
## [用户称 Antigravity CLI 在 FreeBSD 上日志每分钟增长数 GB](https://discuss.ai.google.dev/t/rapid-log-file-growth-gbs-min-due-to-unthrottled-fsnotify-error-spin-loop-in-projects-go-108/177191) ⭐️ 6.0/10

谷歌 AI 开发者论坛上的用户报告称，Antigravity CLI 在 FreeBSD 上反复记录文件系统监控错误，导致日志文件每分钟增长数 GB，并可能迅速占满磁盘。另一名用户称，Antigravity 2.19.1 的语言服务器在 Windows 11 上一个正常工作日发出约 30 GiB 的文件写入请求，主要写入会话数据库。 日志快速膨胀和过度磁盘写入可能耗尽存储空间、拖慢开发机，并增加谷歌这款终端优先 AI 编程代理用户的 SSD 磨损风险。这些报告还凸显了跨平台开发工具中针对不同平台处理文件系统事件以及限制日志速率的重要性。 FreeBSD 问题被描述为项目线程中未加限流的 fsnotify 错误自旋循环，而 Windows 报告则将大部分写入归因于会话数据库。谷歌尚未确认这两个问题或提供修复方案，因此受影响用户目前获得的官方指导有限。

telegram · zaihuapd · 12月13日 12:49

**背景**: Google Antigravity 是一个代理式 AI 编程平台，其 CLI 将多步推理、多文件编辑、工具调用和持久历史等核心能力带到终端。fsnotify 是 Go 语言中用于监控文件系统事件的库；如果被监控的文件系统持续返回错误，而程序又对每条错误不加限流地记录日志，就可能陷入紧密的错误循环。语言服务器负责索引代码并维护会话状态，其会话数据库在正常使用过程中可能产生大量写入流量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/product/antigravity-cli/">Google Antigravity - Antigravity CLI</a></li>
<li><a href="https://github.com/google-antigravity/antigravity-cli">GitHub - google - antigravity / antigravity - cli : Antigravity CLI brings...</a></li>
<li><a href="https://blog.csdn.net/weixin_34208185/article/details/93277136">golang 通过 fsnotify 监 控 文 件 ，并通过 文 件 变化重启程序-CSDN博客</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#bug report`, `#FreeBSD`, `#logging`, `#fsnotify`

---