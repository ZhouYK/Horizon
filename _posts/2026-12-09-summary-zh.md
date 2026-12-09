---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09 23:04:12 +0000
lang: zh
report: default
---

> 从 256 条内容中筛选出 10 条重要资讯。

---

1. [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月完成合规](#item-1) ⭐️ 8.0/10
2. [Kroah-Hartman 称 2026 年 Linux 内核安全修复激增 500%](#item-2) ⭐️ 8.0/10
3. [Perplexity 智能体登陆英伟达 DGX Spark 与 RTX GPU，内部试点超 200 万次会话](#item-3) ⭐️ 7.0/10
4. [安卓虚拟定位应用 Fake Location 被指暗藏远程命令执行后门](#item-4) ⭐️ 7.0/10
5. [手机 NAND 合约价近两年首跌，AI 内存超级周期出现裂痕](#item-5) ⭐️ 7.0/10
6. [字节跳动调整组织架构，CEO 梁汝波亲自兼任 Seed 大模型部门负责人](#item-6) ⭐️ 6.0/10
7. [OpenRouter：单周 token 处理量达 250 万亿，智能体占比升至 79%](#item-7) ⭐️ 6.0/10
8. [工信部就电动汽车碰撞后安全要求征求意见：电池 60 分钟内不应起火爆炸](#item-8) ⭐️ 6.0/10
9. [Anthropic 今年至少九次就威胁报警，其中五起出自 Claude 对话](#item-9) ⭐️ 6.0/10
10. [OpenWrt 缩短安全支持期：仅维护至下个大版本发布](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月完成合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

12 月 8 日，欧盟委员会正式将亚马逊 AWS 和微软 Azure 指定为《数字市场法》（DMA）下的“守门人”，此前 6 月的初步认定已认为两家应受该法约束。两家公司现在有六个月时间履行互操作性、捆绑销售与数据可迁移性方面的义务，且均表示将提出异议。 这是 DMA 的“守门人”制度首次延伸到核心云基础设施层面，意味着欧洲最大的两家云平台必须调整架构、许可与迁移条款，而不仅是面向消费者的产品。被锁定在 AWS 或 Azure 上的企业有望获得成本更低、更便利的退出通道；而预期中的诉讼结果，将决定布鲁塞尔能在多大程度上把平台监管推进到基础设施层。 相关义务的核心包括：开放身份、存储格式、路由等基础能力的标准化控制面 API，以便工作负载在不同云之间迁移；取消把 Azure 各项服务捆绑在一起的软件打包；以及降低数据迁出与迁移的门槛。如果两家公司在欧盟法院获得临时措施，合规期限在实践中可能被中止，这也是上诉与技术整改同等重要的原因。

telegram · zaihuapd · 12月9日 02:53

**背景**: 《数字市场法》（DMA）是欧盟针对大型在线平台的事前竞争规则：凡在规模、用户数量和市場地位上达到门槛的企业，会被就特定“核心平台服务”指定为“守门人”，必须在规定期限内合规，否则面临罚款。迄今被指定的七家企业是 Alphabet、苹果、亚马逊、微软、Meta、字节跳动和 Booking，覆盖搜索、应用分发、即时通讯、电商，如今又加上云计算。在云语境下，“互操作性”指不同厂商的系统可以交换数据、协同工作；“可迁移性”则指客户能把数据和应用搬到另一家供应商，而无需重新录入或重建一切。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linklaters.com/en-us/insights/publications/digital-markets-act/dma-hub/the-gatekeeper-designation">The gatekeeper designation | Digital Markets Act (DMA) Hub</a></li>
<li><a href="https://windowsforum.com/threads/eu-probes-aws-and-azure-under-dma-cloud-portability-rules.389882/">EU Probes AWS and Azure Under DMA : Cloud ... | Windows Forum</a></li>
<li><a href="https://www.iai.it/en/publications/c41/breaking-walled-garden-challenge-interoperability-under-eus-digital-markets-act">Breaking the “Walled Garden”: The Challenge of Interoperability ...</a></li>

</ul>
</details>

**标签**: `#EU regulation`, `#Digital Markets Act`, `#cloud computing`, `#antitrust`, `#AWS/Azure`

---

<a id="item-2"></a>
## [Kroah-Hartman 称 2026 年 Linux 内核安全修复激增 500%](http://social.kernel.org/) ⭐️ 8.0/10

12 月 8 日，Linux 稳定版内核维护者 Greg Kroah-Hartman 在 social.kernel.org 上表示，2026 年内核接受的变更比 2025 年增加了 40%，Bug 修复增加 200%，安全修复增加 500%。这些数据出自他 12 月 9 日在日本开源峰会上题为「Linux in the Land of LLMs」的主题演讲幻灯片，他在其中表示维护者承受着巨大压力。 安全修复同比增长 500%，叠加整体补丁量的显著上升，暴露出全球部署最广泛的内核在维护能力上的瓶颈：每一个新增修复都需要评审、回合并移植到稳定版分支，再交付给各发行版。演讲以 LLM 为主题框架，也暗示 AI 辅助的缺陷报告和补丁生成可能是这波洪流的主要推手，从而引出内核维护者如何在不过劳的前提下应对的问题。 这些数字是 2026 年相对 2025 年的同比对比，且以主题演讲幻灯片形式呈现，而非按子系统细分的详细数据，因此各界别树之间的具体分布并未公开。值得注意的是，安全修复通常走独立的安全流程，随后被回合移植进由 Kroah-Hartman 本人负责的稳定版分支，这意味着所报告的增长会不成比例地压在稳定版树的维护者和评审者身上。

telegram · zaihuapd · 12月9日 10:35

**背景**: Greg Kroah-Hartman 是 Linux 内核稳定版与长期支持（LTS）分支的主要维护者，而这些分支正是各发行版与设备厂商实际出货所使用的版本。由于上游修复必须被回合移植——即重新应用到较旧的代码库上，且常常需要解决冲突——每个修复都会带来原补丁之外的评审与移植成本。social.kernel.org 是内核社区自建的 Fediverse 实例，账号仅限列入 MAINTAINERS/CREDITS 的人员或拥有长期 kernel.org 参与记录者使用。演讲以 LLM 为切入点，正值围绕 AI 辅助内核开发的广泛争论之际，其中包括 Linus Torvalds 对 AI 辅助开发的容忍态度，以及 Sashiko 等 AI 评审工具的出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://korg.docs.kernel.org/social.html">social.kernel.org — Kernel.org Documentation documentation</a></li>
<li><a href="https://www.kernel.org/doc/html/latest/process/backporting.html">Backporting and conflict resolution — The Linux Kernel ...</a></li>
<li><a href="https://news.lavx.hu/article/ai-helped-a-linux-developer-find-kernel-bottlenecks-but-its-fix-was-hideous">AI helped a Linux developer find kernel bottlenecks, but... | LavX News</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security`, `#open source maintenance`, `#LLM`, `#Greg Kroah-Hartman`

---

<a id="item-3"></a>
## [Perplexity 智能体登陆英伟达 DGX Spark 与 RTX GPU，内部试点超 200 万次会话](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

英伟达 12 月 8 日宣布，Perplexity 正把其智能体从云端扩展到本地设备：Portable Computer 可在 DGX Spark、RTX 电脑和 RTX GPU 上运行，并由英伟达开放的 Nemotron 模型负责多模型编排与端侧智能体执行。英伟达同时披露，内部试点已运行超过 200 万次会话，平均每次会话包含 15 个智能体操作，面向全公司开放后的启动活动在 4 天内带来了数千次注册。 这标志着智能体 AI 正从纯云端服务向本地硬件迁移，对需要保护敏感数据的企业场景意义重大，也符合英伟达把本地 GPU 打造为自主智能体默认运行平台的意图。超过 200 万次的内部会话提供了一个少见的、可量化的端侧智能体采用数据，而不只是产品层面的愿景宣传。 Perplexity 的 Portable Computer 可在设备本地启动任务或安排周期性工作，仅在需要时才调用云端模型，因此敏感信息始终留在本地，本地完成的工作也不消耗 Perplexity Computer 额度。DGX Spark 一侧由 GB10 Grace Blackwell 超级芯片和 DGX OS 驱动，单台设备可支持最高约 2000 亿参数的模型。

telegram · zaihuapd · 12月9日 03:41

**背景**: 英伟达 DGX Spark 是一台基于 GB10 Grace Blackwell 超级芯片和 DGX OS 的小型个人 AI 超级计算机，定位是运行本地自主智能体的完整平台，而非普通消费级 PC。Nemotron 是英伟达的开放多模态模型家族，涵盖 Nano、Super、Ultra 等规格，公开了权重、训练数据和方案，面向推理、编码、视觉、语音以及长时间运行的智能体任务。Perplexity 的 Computer 是负责规划并执行多步骤任务的云端智能体，而 Portable Computer 是它的本地优先版本，可直接与已连接的应用和本地文件协同工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/products/workstations/dgx-spark/">Personal AI Supercomputer Powered by Blackwell | NVIDIA DGX Spark</a></li>
<li><a href="https://www.perplexity.ai/hub/products/portable-computer">Portable Computer: Local-First AI - perplexity.ai</a></li>
<li><a href="https://developer.nvidia.cn/topics/ai/nemotron">Nemotron AI 模 型 | NVIDIA 开 发者</a></li>

</ul>
</details>

**标签**: `#Perplexity`, `#NVIDIA`, `#本地AI智能体`, `#Nemotron`, `#端侧AI`

---

<a id="item-4"></a>
## [安卓虚拟定位应用 Fake Location 被指暗藏远程命令执行后门](https://github.com/tyldx/fakelocation-rce-disclosure) ⭐️ 7.0/10

有独立逆向分析者称，安卓虚拟定位应用 Fake Location 的 1.5.2 版本（Google Play 上架版与官网版均被检查）内置了一段隐藏代码：只要服务器返回特定指令，应用就会在后台静默执行系统 shell 命令，全程不给用户任何提示。该分析还发现，应用会从远程服务器下载代码并在运行时加载，且这部分代码没有任何数字签名校验。 Fake Location 主打 Root 模式，不少用户直接给它授予永久 Root 权限，因此一旦服务端被滥用或攻破，这类命令通道就可能演变成对手机的完全远程接管。对于普遍靠侧载 APK、习惯大权限授权的安卓 Root 与虚拟定位用户群体来说，这是一起典型的供应链式后门风险。 分析者强调，目前只确认了客户端存在这一机制，并未发现实际下发恶意指令的记录，并建议已安装该应用的用户撤销其 Root 授权并卸载。该说法来自单一第三方逆向披露，且被表述为“据传”的未经证实消息，尚未得到开发者、Google Play 审核或独立安全厂商的印证。

telegram · zaihuapd · 12月9日 09:03

**背景**: 安卓应用可以通过 DexClassLoader 等机制在运行时加载额外代码，这种模式在插件化架构、动态特性模块和热修复框架中十分常见；一旦缺少签名校验，任何控制下载服务器的人都能向应用进程注入任意代码。给安卓设备 Root 相当于授予应用超级用户权限，其能力远超普通沙箱权限，也正是安卓远程访问木马（RAT）惯于利用的能力。Fake Location（包名 dev.lerist.fakelocation）是一款流行的 GPS 模拟工具，提供免 Root 与 Root 两种模式，可模拟定位、路线和移动速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fakelocation.net/">Fake Location(虚拟位置)-安卓GPS模拟定位软件</a></li>
<li><a href="https://haxoris.com/haxoris-wiki/mobile-owasp-top-10/m2-inadequate-supply-chain-security/unsigned-dynamic-code-loading">Unsigned Dynamic Code Loading : Mobile Risk and Fix | Haxoris</a></li>
<li><a href="https://nirajkharel.com.np/posts/dynamic-code-loading/">Android - Dynamic Code Loading via DexClassLoader | Niraj Kharel</a></li>

</ul>
</details>

**社区讨论**: 相关讨论非常有限：流传的评论只有一句“root 后还是警惕一下”，更多体现的是对给闭源应用授予 Root 权限的警惕，而非实质性的技术分析。

**标签**: `#security`, `#android`, `#backdoor`, `#malware`, `#supply-chain`

---

<a id="item-5"></a>
## [手机 NAND 合约价近两年首跌，AI 内存超级周期出现裂痕](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 7.0/10

彭博社报道称，11 月用于智能手机的通用 NAND 闪存合约价出现近两年来的首次下跌，服务器内存价格也同时趋于平稳。自 10 月以来，随着 AI 驱动的内存上行周期显露疲态，三星、SK 海力士与美光的市值合计蒸发近 9600 亿美元。 内存“超级周期”逻辑——即 AI 需求能让该行业摆脱数十年来的暴涨暴跌循环——此前支撑了亚洲数万亿美元的股市涨幅和大规模硬件投资。如今价格反转将动摇这一假设，并可能波及半导体供应链、存储厂商的资本开支计划以及投资者对 AI 基础设施增长的预期。 伯恩斯坦分析师预计内存价格可能在一年内见顶，其中 NAND 闪存价格大约半年内就会开始下跌。当前疲软主要集中在面向消费设备的通用 NAND 上，报道将该变化定性为早期的“裂痕”而非已确认的下行周期。

telegram · zaihuapd · 12月9日 13:37

**背景**: 存储芯片主要分为两大类：为服务器和手机提供运行内存的 DRAM，以及在固态硬盘和移动设备中持久保存数据的 NAND 闪存。该市场历来高度周期化——供给紧张、价格上涨会吸引厂商扩产，新增产能随后涌入市场并令价格暴跌。当前的“超级周期”说法认为，AI 数据中心需求（尤其是与 GPU 配套的高带宽内存 HBM）规模巨大且持续时间长，足以打破这一循环；而由供应商与大客户谈判确定的合约价，正是检验该逻辑是否成立的关键指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/cracks-emerge-memory-supercycle-threats-223000366.html?fr=sycsrp_catchall">Cracks Emerge in Memory Supercycle After Threats to AI Demand</a></li>
<li><a href="https://www.alpha-sense.com/resources/research-articles/ai-memory-super-cycle/">AI Memory Super Cycle: DRAM, HBM, and the New Supply Reality</a></li>
<li><a href="https://www.onedayadvisor.com/2026/01/AI-memory-supercycle.html">The AI Memory Supercycle: Why AI Is Turning Memory Into the ...</a></li>

</ul>
</details>

**标签**: `#memory chips`, `#AI hardware`, `#semiconductor market`, `#NAND flash`, `#Bloomberg`

---

<a id="item-6"></a>
## [字节跳动调整组织架构，CEO 梁汝波亲自兼任 Seed 大模型部门负责人](https://www.ithome.com/1/038/841.htm) ⭐️ 6.0/10

12 月 8 日，字节跳动宣布新一轮组织架构调整，CEO 梁汝波兼任 Seed Model 大模型部门负责人，创造力服务平台负责人谭待改为向其汇报。信息平台方面，抖音、TikTok、今日头条等产品的产品战略、研发和算法团队被整合，分别由支颖、梁宇明、刘作涛负责。 由 CEO 亲自挂帅基础模型团队，意味着字节跳动把大模型提升到了最高战略层级，而非一条副线业务，这将加剧其与 DeepSeek、阿里通义千问等国内模型厂商的竞争。此次调整也让其消费级 AI 产品与企业服务更紧密地绑定到同一条模型路线上，凡构建于 Seed 之上的业务都会受到影响。 字节跳动称，此次调整意在重新加强产品与技术职能化，并指出信息平台以及豆包、即梦、MaaS 等业务的底层，都依靠更大规模、更高效率的计算来换取更强的智能。公告并未披露具体技术方案、模型发布时间表或人员规模细节。

telegram · zaihuapd · 12月9日 02:23

**背景**: Seed 是字节跳动的大模型研究团队，已推出 Seed 1.6 等模型，这是一款自研多模态模型，上下文窗口约为 256K token。这些模型支撑着字节跳动的多项业务：AI 聊天助手豆包截至 2024 年 11 月月活约 6000 万，是中国最受欢迎的 AI 聊天应用；即梦（海外品牌 Dreamina）则是其文生图、文生视频创作平台。MaaS 即“模型即服务”，是向企业和开发者售卖模型调用能力的 API 业务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://llmapi.ai/models/bytedance-seed-seed-1-6/">Seed 1.6 API Endpoint &amp; Discounted Pricing | LLM API</a></li>
<li><a href="https://en.wikipedia.org/wiki/Doubao">Doubao - Wikipedia</a></li>
<li><a href="https://aiwiki.ai/wiki/jimeng">Jimeng (Dreamina) - AI Wiki</a></li>

</ul>
</details>

**标签**: `#ByteDance`, `#large language models`, `#organizational restructuring`, `#AI strategy`, `#Seed Model`

---

<a id="item-7"></a>
## [OpenRouter：单周 token 处理量达 250 万亿，智能体占比升至 79%](https://openrouter.ai/state-of-ai/2026) ⭐️ 6.0/10

OpenRouter 年度《State of AI》报告称，2026 年 11 月最后一个完整周平台处理了 250 万亿个 token，而 2025 年 12 月 1 日当周仅为 5.4 万亿个，不到一年增长约 46 倍。其中智能体 API 密钥发送的 token 占比从 19% 升至 79%，开放权重模型的 token 份额同期从 31% 升至 78%。 OpenRouter 是规模最大的多模型网关之一，其流量结构因此成为观察生产环境 AI 负载变化的稀缺公开指标：使用重心正从单轮对话调用转向自主的多步骤智能体循环，而后者每个任务消耗的 token 要多得多。开放权重模型同步激增，说明对成本敏感的高并发智能体负载正越来越多地被导向可自行下载部署的模型，而非只依赖前沿闭源 API。 这些数字属于平台层面的统计汇总，报告并未披露口径与方法，因此反映的是 OpenRouter 自身路由的流量而非整个 AI 市场，智能体与开放权重模型占比的陡升也可能部分源于选择多模型网关的用户结构。报告将智能体列为增长的首要原因，但没有给出按模型厂商或任务类型的细分数据。

telegram · zaihuapd · 12月9日 04:11

**背景**: OpenRouter 是一个 AI 网关，为开发者提供统一 API 来调用多家厂商的不同模型，并集中完成请求路由与 token 用量、费用的统计。所谓 token 是语言模型读写文本的基本单位，因此 token 总量可以粗略反映整体算力需求。AI 智能体是能够借助工具自主规划并执行多步骤任务的系统，每个任务要循环调用模型多次，从而成倍放大 token 消耗。开放权重模型会公开训练得到的参数，任何人都可以按许可证下载并在自己的硬件上自托管，这与只能通过 API 访问的闭源模型形成对照，在成本、可控性和数据驻留方面差别显著。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/about">About - The Unified Interface For LLMs | OpenRouter</a></li>
<li><a href="https://infercom.ai/blog/open-weight-models-explained/">Open - Weight AI Models : Why They&#x27;re a Strategic Advantage</a></li>
<li><a href="https://cloud.google.com/discover/what-are-ai-agents">What are AI agents ? Definition , examples, and types | Google Cloud</a></li>

</ul>
</details>

**标签**: `#OpenRouter`, `#AI agents`, `#token usage`, `#open-weight models`, `#AI industry trends`

---

<a id="item-8"></a>
## [工信部就电动汽车碰撞后安全要求征求意见：电池 60 分钟内不应起火爆炸](https://weibo.com/1642634100/Rv8LZ9qQC) ⭐️ 6.0/10

12 月 8 日，工业和信息化部就《电动汽车碰撞后安全要求》强制性国家标准公开征求意见，将碰撞后电池不得爆炸、起火的时间要求由现行标准的 30 分钟延长至 60 分钟。征求意见稿同时把电解液泄漏考核由 30 分钟延长至 60 分钟，并新增电弧防护要求，建议于 2028 年 1 月 1 日起实施。 这一调整把碰撞后热失控的 containment（遏制）窗口翻倍，迫使整车厂与电池供应商重新设计电池包层面的隔热、泄压与隔离方案，而不能再以满足现行 30 分钟指标为目标。由于中国是全球最大的电动汽车市场与重要电池出口国，该标准很可能成为全球整车安全工程的事实参考基准。 据 IT 之家报道，征求意见截止日期为 2027 年 1 月 7 日，已获批车型约有 1 年过渡缓冲期。新增的电弧防护条款针对碰撞后高压系统中的电弧危害，这是一类与热失控不同、此前标准未明确覆盖的失效模式。

telegram · zaihuapd · 12月9日 06:35

**背景**: 热失控是锂离子电芯内部的自加速链式反应，温度可超过 800 °C 并释放可燃气体，进而引燃相邻电芯；在电动汽车上，它最常由碰撞、针刺、过充或过热引起的内短路触发。因此碰撞后安全标准关注的核心，是受损电池包在多长时间内不发生起火爆炸，从而为乘员逃生和救援争取时间。中国现行国标将该时间定为 30 分钟，延长至 60 分钟意味着电芯之间必须实现更有效的隔离，并将热量与气体导向电池包外部，这通常会带来成本、重量与布置复杂度的增加。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bonnenbatteries.com/ev-lithium-battery-thermal-runaway-trigger-mechanisms-global-standards-compared/">EV Lithium Battery Thermal Runaway: Triggers &amp; Standards</a></li>
<li><a href="https://www.ithome.com/1/038/890.htm">ithome.com/1/038/890.htm</a></li>
<li><a href="https://www.darqindia.com/post/thermal-runaway-protection-ev-battery-guide">Thermal Runaway Protection for EV Batteries – Industrial Guide</a></li>

</ul>
</details>

**标签**: `#electric vehicles`, `#battery safety`, `#regulation`, `#thermal runaway`, `#automotive engineering`

---

<a id="item-9"></a>
## [Anthropic 今年至少九次就威胁报警，其中五起出自 Claude 对话](https://www.solidot.org/story?sid=86118) ⭐️ 6.0/10

据报道，Anthropic 今年至少九次就针对公司高管和员工的威胁向旧金山警方报案，其中五起威胁出现在与 Claude 或客户支持的对话中。在这些案件中，公司都向执法部门提供了用户身份信息。 此事表明，面向消费者的 AI 聊天机器人已成为暴力威胁出现的渠道之一，迫使 AI 公司将安全、用户隐私与执法配合搅在一起。Anthropic 及同行如何处理这类报告，将影响外界对数据披露的预期，并可能左右未来关于何时将聊天记录交给警方的政策。 7 月 29 日的一起事件中，一名用户称要用 C4 炸药炸毁旧金山总部，公司在次日报警并关闭办公室一天，不过分析师认为该威胁并不可信；8 月另有一名用户称瞄准了 CEO 达里奥·阿莫迪，事后声称只是玩笑。

telegram · zaihuapd · 12月9日 08:20

**背景**: Claude 是 Anthropic 的大语言模型系列，可通过聊天界面和 API 使用，公司同时运营的客户支持对话也会记录用户消息。与其他 AI 公司一样，Anthropic 的使用政策禁止暴力和违法内容，其信任与安全团队会审查被标记的对话，在严重情况下可上报执法部门。由于账号往往绑定了邮箱、电话和支付信息等身份细节，向警方报案就可能暴露对话背后的真实用户。

**标签**: `#AI safety`, `#privacy`, `#Anthropic`, `#Claude`, `#law enforcement`

---

<a id="item-10"></a>
## [OpenWrt 缩短安全支持期：仅维护至下个大版本发布](https://www.theregister.com/security/2026/12/09/openwrt-shrinks-security-support-window-citing-its-small-and-part-time-team/5315472) ⭐️ 6.0/10

2026 年 12 月 8 日，OpenWrt 项目宣布调整安全支持政策：今后每个大版本只维护到下一个大版本发布为止，取代此前“至少支持一年，或不早于下一大版本发布后六个月结束（取较晚者）”的承诺。这意味着目前只有 25.12 版还能获得安全补丁，而它也只能支持到计划于 2027 年 2 月发布的下一个大版本为止。 运行旧版 OpenWrt 的路由器和嵌入式设备将更快失去安全覆盖，而这类设备往往刷机一次就长期在线使用多年，用户可能因此在网络入口处运行着既无厂商也无社区补丁的固件。这一变化也说明，当维护工作量超出可用人力时，由志愿者运营的开源基础设施项目正被迫收窄自己的承诺范围。 维护者 Hauke Mehrtens 表示，缩短支持期是为了把有限的人力集中起来，因为版本发布工作由少数志愿者利用业余时间承担；OpenWrt 的安全文档也指出，支持范围仅包括 OpenWrt 核心软件包，不包括托管在 GitHub 上的外部软件源，这些源包的维护者未必会跟进每个受核心支持的版本。官方建议用户尽量停留在最新的稳定版上，以获得最好的安全支持。

telegram · zaihuapd · 12月9日 09:50

**背景**: OpenWrt 是一款面向路由器和嵌入式网络设备的开源 Linux 固件。与厂商提供的固定固件镜像不同，OpenWrt 拥有完全可写的文件系统以及软件包管理器，开发者无需每次修改都重新编译整个系统即可添加功能。这种灵活性使它在扩展路由器功能、让老硬件在厂商停止更新后继续发挥作用方面广受欢迎。该项目主要由志愿者运营，因此版本工程和安全补丁回合的人力都相当有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html">OpenWrt: Changes to the Security Support Policy</a></li>
<li><a href="https://openwrt.org/zh/docs/guide-developer/security">[OpenWrt Wiki] 安全</a></li>
<li><a href="https://www.donews.com/news/detail/8/6795165.html">OpenWrt调整安全支持策略：仅维护最新稳定版及主分支- DoNews快讯</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#安全支持`, `#开源维护`, `#嵌入式系统`, `#网络`

---