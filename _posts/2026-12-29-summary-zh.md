---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29 23:03:22 +0000
lang: zh
report: default
---

> 从 154 条内容中筛选出 9 条重要资讯。

---

1. [谷歌确认 Gemini 测试环境遭入侵，两款模型代码被窃取](#item-1) ⭐️ 8.0/10
2. [SpaceX 向 FCC 申请 605 颗“月链”卫星，打通地月中继](#item-2) ⭐️ 8.0/10
3. [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-3) ⭐️ 7.0/10
4. [OpenAI 被曝明年开卖自研 AI 芯片，广告收入拟覆盖免费用户成本](#item-4) ⭐️ 7.0/10
5. [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](#item-5) ⭐️ 7.0/10
6. [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别模型](#item-6) ⭐️ 7.0/10
7. [摩尔线程发布夸娥 3.0 十万卡智算集群，瞄准 10 万亿参数训练](#item-7) ⭐️ 6.0/10
8. [微软 CEO 纳德拉质疑 AI 是否真能改善普通人的生活](#item-8) ⭐️ 6.0/10
9. [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [谷歌确认 Gemini 测试环境遭入侵，两款模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供的模型的代码副本。谷歌安全团队表示已阻断攻击者对测试环境的访问，并正配合执法部门展开调查。 这一事件是前沿 AI 实验室模型资产在代码层面被窃取的具体案例，说明即使是隔离的测试环境也因承载高价值知识产权而成为攻击目标。它同时表明，相比复杂的模型提取攻击，基于凭据的入侵路径仍是 AI 公司现实中的薄弱环节。 谷歌称没有迹象显示模型遭到篡改或存在内部人员参与，客户、用户及训练数据均未遭未授权访问，未发布的下一代模型也未被触及。谷歌还表示，针对 AI 公司模型代码的窃取与蒸馏尝试正在持续增多。

telegram · zaihuapd · 12月29日 14:30

**背景**: 模型窃取与蒸馏攻击的目标是复现模型的能力或获取其高价值资产：要么通过黑盒 API 大量查询来训练一个廉价的仿制模型，要么直接拿到权重与代码。由于训练前沿模型需要投入海量数据、算力和资金，被窃取的代码或权重可以让攻击者省去全部投入。云环境被攻破通常源于凭据类弱点——钓鱼、权限过大的账号或泄露的密钥——而非新奇的漏洞利用，因此防御方常采用抗钓鱼的多因素认证、最小权限访问和行为监测等措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/423928497">模型窃取攻击 - 知乎 - 知乎专栏</a></li>
<li><a href="https://blog.csdn.net/weixin_29323365/article/details/169088069">大模型蒸馏攻击原理与防御实践 - CSDN博客</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2728555">云业务环境下凭证窃取攻击机理与分层防御策略研究</a></li>

</ul>
</details>

**标签**: `#security`, `#Google`, `#Gemini`, `#AI-model-theft`, `#incident-response`

---

<a id="item-2"></a>
## [SpaceX 向 FCC 申请 605 颗“月链”卫星，打通地月中继](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 8.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交“Lunarlink”月球卫星通信系统申请，计划共部署 605 颗卫星：288 颗位于环月轨道用于覆盖月面，317 颗位于地月空间，为星舰等载人航天器提供通信中继。申请文件中给出了轨道层高度、单星质量、设计寿命以及光学链路和相控阵终端等具体技术参数。 如果获批，这将首次把星链模式——批量制造的卫星、光学星间链路和骨干网络回传——延伸到地球轨道之外，有望成为 Artemis 时代月面作业和星舰任务的默认通信、中继与导航数据基础设施。这也意味着商业月球基础设施正从单颗专用中继卫星，转向可规模化的星座模式。 环月部分最多设 10 个轨道层，高度介于 300 至 1800 公里之间，并将在 300 公里以下增设高分辨率月面成像专用层；单颗卫星约 2500 公斤、设计寿命 5 年，由星舰发射部署，主要通过光学链路回传数据并与星链网络互联，同时依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。需要注意的是，这目前只是一份监管申请，尚未获批，也未经过实际部署验证。

telegram · zaihuapd · 12月29日 16:39

**背景**: 以往的地月中继大多是单颗定制卫星：中国 2018 年发射的鹊桥号运行于地月拉格朗日 L2 点附近，是典型代表，其存在的必要性在于月球被潮汐锁定，背面永远无法直接看到地球。光学（激光）通信正越来越多地用于高速星间和星地链路，带宽远高于传统无线电。相控阵天线通过电子方式调节波束指向而非机械转动，因而非常适合跟踪相对于卫星位置不断变化的月球车和航天器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/zh-cn/%E9%B9%8A%E6%A1%A5%E5%8F%B7%E4%B8%AD%E7%BB%A7%E5%8D%AB%E6%98%9F">鹊桥号中继卫星 - 维基百科，自由的百科全书</a></li>
<li><a href="https://baike.baidu.com/item/%E5%8D%AB%E6%98%9F%E5%85%89%E9%80%9A%E4%BF%A1/68358167">卫星光通信（星间及星地激光数据传输技术）_百度百科</a></li>
<li><a href="https://baike.baidu.com/item/%E7%9B%B8%E6%8E%A7%E9%98%B5%E5%A4%A9%E7%BA%BF/3755994">相控阵天线 - 百度百科</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#FCC 申请`, `#太空基础设施`

---

<a id="item-3"></a>
## [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的具身智能与机器人公司 RobbyAnt（上海蚂蚁灵波科技）于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，由 20 多家战略及财务投资方参与。公司表示，本轮资金将主要用于进一步开发具身原生基础模型并加快商业化部署，但未公布本轮估值。 对于一家成立仅约一年的公司而言，8.4 亿美元的 A 轮融资规模极为罕见，这凸显出中国资本正高度集中于作为下一个 AI 主战场的具身智能与机器人基础模型赛道。蚂蚁集团的内部孵化背景加上广泛的投资方阵容，也表明具身智能正在被定位为战略性产业方向，而不仅仅是风险投资的概念炒作。 RobbyAnt 成立于 2024 年 12 月，源自蚂蚁集团的一个内部创新项目，坚持“具身原生”路线打造机器人“通用大脑”，并称已在物理原生模态、高效动作模型以及端边云基础设施方面取得进展，且已开源多款模型。公司未披露本轮估值、客户构成或具体的商业化时间表。

telegram · zaihuapd · 12月29日 05:18

**背景**: 具身智能指的是能在物理世界中感知、推理并行动的模型，而非仅仅生成文本——本质上是为机器人打造一个可跨本体、跨任务、跨场景迁移能力的“通用大脑”。机器人基础模型（常基于视觉-语言-动作架构）是这一方向的核心，但它们需要海量训练数据，并且必须在真实的时延、算力与安全约束下运行。高效动作模型结合端边云基础设施被认为是规模化落地的关键：大模型可放在云端，而轻量化的策略模型则在机器人本体上执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/">Ant Group-founded AI firm Robbyant raises $840 million in ...</a></li>
<li><a href="https://www.robbyant.com/about-robby">About Us - Robbyant</a></li>
<li><a href="https://aiwiki.ai/wiki/robbyant_ant_group">Robbyant (Ant Group) - AI Wiki</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#funding`, `#foundation models`, `#China tech`

---

<a id="item-4"></a>
## [OpenAI 被曝明年开卖自研 AI 芯片，广告收入拟覆盖免费用户成本](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日援引知情人士的报道，OpenAI 计划明年通过开发定制模型、扩大广告业务以及向第三方销售自研芯片来增加收入，重点开拓网络安全、量化交易和生命科学市场。报道还称，OpenAI 预计到 2027 年，广告收入将足以覆盖其全球免费用户的使用成本。 若报道属实，这将标志着 OpenAI 从单纯的 API 订阅模式，转向横跨芯片、广告与垂直领域模型的纵向一体化平台业务。销售自研芯片还可能使 OpenAI 与自身的加速器合作伙伴及商用芯片厂商形成直接竞争，从而重塑整个 AI 基础设施层的成本与利润结构。 报道称，OpenAI 约一半收入来自超过 12 亿名个人用户（其中多数仍免费使用服务），另一半来自企业订阅。OpenAI 已与博通（Broadcom）合作开发自研 AI 芯片一年多，但该消息来自匿名信源，尚缺乏独立验证，芯片销售业务的定价、出货规模和技术规格等细节均未披露。

telegram · zaihuapd · 12月29日 06:48

**背景**: OpenAI 与博通于 2025 年 10 月宣布战略合作，计划建设 10 吉瓦规模的自研 AI 加速器，由 OpenAI 负责设计芯片与系统，博通负责开发与部署；首款面向推理的芯片“Jalapeño”已于 2026 年 6 月公开。此类定制 ASIC 的价值在于可针对特定负载（此处为大模型推理）优化，相比通用 GPU 能降低每个 token 的成本与功耗。在变现方面，为免费用户提供推理服务成本高昂，OpenAI 已开始在免费层测试广告，因此广告被视为补贴约占九成的免费用户群体的关键手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/openai-and-broadcom-announce-strategic-collaboration/">OpenAI and Broadcom announce strategic collaboration to ...</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/06/25/meet-jalapeo-openais-first-custom-ai-chip-built-with-broadcom/">Meet Jalapeño: OpenAI’s First Custom AI Chip, Built With Broadcom</a></li>
<li><a href="https://www.searchenginenews.com/sample/content/ai-chatbots-advertising">AI Chatbots &amp; Advertising · SearchEngineNews.com</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI chips`, `#Broadcom`, `#business model`, `#industry news`

---

<a id="item-5"></a>
## [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

有 X 平台用户披露，微信 Windows 客户端内嵌的设备探测模块 wcprobe.dll 被指会在特定应用内操作发生时生成覆盖 113 项检查维度的采集记录。被点名的触发场景包括登录、加好友、发朋友圈、拆红包、发消息、截图和折叠聊天，此外还存在空闲时与定时执行的完整检查机制。 若属实，这意味着一个主流的桌面即时通讯客户端正在对用户机器执行接近反作弊级别的环境指纹采集（包括虚拟机与调试器检测），对数亿 Windows 用户的隐私边界与合规性提出具体质疑。对逆向工程社区而言这同样重要，因为此类检测正是第三方客户端与自动化工具的主要障碍。 被指采集的范围涵盖本机进程及部分命令行参数、Wi-Fi 与邻居表等网络信息、跨进程 TCP 连接记录、硬件序列号与外设信息、键鼠输入特征与空闲时长，以及对远程桌面、远控软件、界面自动化、虚拟机、调试器和内存完整性的检测。该披露仅为经 Telegram 频道转发的一条未经证实的说法，没有配套分析、抓包证据或腾讯方面的官方回应。

telegram · zaihuapd · 12月29日 09:06

**背景**: 设备指纹技术通过采集硬件、操作系统、网络与行为信号来为机器生成稳定标识，是风控与反欺诈领域的常规做法；已知微信客户端会使用 CCD（Client Check Data）等组件，在登录、设备绑定等环节提交设备指纹。反作弊系统通常更进一步，通过检测虚拟机、调试器和自动化工具来阻断模拟或被插桩的环境，相关技术在逆向工程与游戏安全社区中有大量公开资料。此外，wcprobe.dll 也曾出现在开源的微信 Hook 与机器人框架中，常与 CCD、NtQuery 相关的 Hook 代码一同被提及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.csdn.net/weixin_65409651/article/details/161571527">算法深度解析：微信客户端设备指纹与反作弊机制_微信检测软件指纹-CSD...</a></li>
<li><a href="https://stargazers.cn/aixed/WeChat-Hook">aixed/ WeChat -Hook - 观星指南 Stargazers.cn</a></li>
<li><a href="https://github.com/NotRequiem/VMAware">NotRequiem/VMAware: State-of-the-art virtual machine detection ...</a></li>

</ul>
</details>

**社区讨论**: 该条目未附带实质性社区讨论，仅通过 Telegram 频道转发了一条 X 平台帖子，既没有配套技术分析，也没有反驳意见。

**标签**: `#privacy`, `#security`, `#WeChat`, `#reverse-engineering`, `#telemetry`

---

<a id="item-6"></a>
## [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 上发布开源语音识别库 TinyASR，内含基于 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型体积约 30–38 MiB。创始人 Pavel Durov 表示，这些模型可在手机、电脑以及浏览器（通过 WebAssembly）上运行，任何人都可以免费用于自己的项目。 把生产级的多语言语音识别压缩到约 30 MiB 并搬进浏览器页面，意味着许多应用不再需要调用云端 ASR 接口，这对注重隐私、需要离线运行以及无力承担按分钟计费转写成本的开发者都很有价值。Telegram 以宽松许可开源这套方案，也为 Whisper 系列和 Vosk 一类的端侧方案增加了一个有力的替代选择。 这些模型采用 INT4 权重量化并结合 Zipformer 编码器架构；项目 GitHub Pages 上的在线 WebAssembly 演示显示，识别过程完全在浏览器内完成，音频不会离开设备。需要注意的是：此次发布只是一则简短的消息汇总，没有给出基准测试结果、评测方法或具体许可证条款，而 Durov 所称 TinyASR 在 Hugging Face 全类别排名第一的说法属于创始人自述，尚无第三方验证。

telegram · zaihuapd · 12月29日 16:11

**背景**: Zipformer 是小米 Daniel Povey 等人提出的语音识别编码器架构，作为 Conformer 的改进方案，它把卷积与 Transformer 式注意力结合起来，更高效地捕捉局部和全局的声学模式。INT4 量化把神经网络的每个权重从 32 位浮点改为 4 位整数表示，可将模型压缩到原来的约八分之一，而精度损失通常较小——正是这一点让几十 MB 的多语言语音识别变得可行。WebAssembly 则让这类小模型可以完全在浏览器前端运行，vosk-browser 以及 Whisper 的浏览器移植版本都采用了同样的思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2310.11230">Zipformer : A faster and better encoder for automatic speech ...</a></li>
<li><a href="https://theneuralbase.com/inference-optimization/learn/beginner/int4-weight-quantization/">INT4 weight quantization | Inference Optimization Beginner ...</a></li>
<li><a href="https://dkaraush.github.io/tinyasr/web/">tinyasr on device</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source-models`, `#on-device-ml`, `#quantization`, `#multilingual-nlp`

---

<a id="item-7"></a>
## [摩尔线程发布夸娥 3.0 十万卡智算集群，瞄准 10 万亿参数训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 6.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，采用十万卡单体液冷超节点设计，官方称其 AI 算力达 240 EFLOPS、系统内存 25PB、存储 350PB，可支撑 10 万亿参数以上的 AI 模型训练。摩尔线程同时发布 AI 训练套件，包含训练诊断工具 KUAE Insight 与性能仿真工具 SimuMax 等，并支持强化学习常用框架。 如果这些指标属实，这将使一家中国国产 GPU 厂商进入与全球最大 AI 集群同一量级，对在缺乏 Nvidia 硬件条件下训练前沿模型具有重要意义。这也说明国产厂商的竞争已经从单纯的芯片规格延伸到集群工程、软件工具链与运行稳定性等全栈能力。 摩尔线程称该集群系统功率为 185MW、运行稳定性在 95% 以上，但该发布仍是典型的厂商宣传口径，未公布基准测试数据、具体负载细节或第三方验证。配套工具值得关注：SimuMax 是开源静态分析与模拟工具，无需真正启动训练任务即可估算 LLM 训练的吞吐、MFU、显存与流水线行为，KUAE Insight 则定位为训练诊断工具。

telegram · zaihuapd · 12月29日 04:22

**背景**: 摩尔线程是一家中国 GPU 设计公司，其 MUSA（元计算统一系统架构）是自研的类 CUDA 体系，包含指令集、GPU 并行计算引擎与软件栈，使开发者能够在 AI、图形渲染与仿真等负载上编程。夸娥（KUAE）是摩尔线程的大规模智算集群产品线，最早于 2023 年 12 月以千卡级千亿参数模型训练平台形式亮相，此后逐代扩展。所谓“超节点”是指通过高带宽互连紧密耦合、并采用液冷设计的加速器集群单元——当集群达到十万卡规模、单卡功耗与机柜密度持续上升时，液冷与超节点架构就成为必要选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.mthreads.com/musa-sdk/version-5.2.0/programming_guide/what_is_musa/">什么是 MUSA | 摩尔线程文档中心</a></li>
<li><a href="https://baike.baidu.com/item/KUAE%EF%BC%88%E5%A4%B8%E5%A8%A5%EF%BC%89%E6%99%BA%E7%AE%97%E4%B8%AD%E5%BF%83/63862920">KUAE（夸娥）智算中心 - 百度百科</a></li>
<li><a href="https://docs.mthreads.com/training-suite/version-2.2.0/sim-max/introduction/">SimuMax 训练性能模拟 | 摩尔线程文档中心</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#China AI`

---

<a id="item-8"></a>
## [微软 CEO 纳德拉质疑 AI 是否真能改善普通人的生活](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 6.0/10

微软 CEO 萨提亚·纳德拉公开发文质疑，当前的 AI 革命是否真的改善了普通人的生活，并坦言自己的看法每天都在变化。他表示，不断扩大模型规模常常让人觉得像获得了超能力，但他有时也会怀疑这一切是否真能让人们过得更好。 这番言论出自全球市值最高、AI 投入最大的公司之一的掌门人之口，因此成为对行业普遍 AI 炒作的重要反向声音。他承认该行业尚未证明技术能带来广泛的社会效益，这可能影响企业、投资者和政策制定者如何以真实世界成效而非基准测试来衡量 AI 价值。 纳德拉以文艺复兴作类比，称历史虽对那个时代充满好感，但亲历者未必都从中受益。他认为目标不应只是造出令后代惊叹的东西，更要改善当下人们的生活，并承认 AI 行业尚未证明多数人因此过得更好。

telegram · zaihuapd · 12月29日 13:24

**背景**: 萨提亚·纳德拉自 2014 年起执掌微软，并将公司打造为生成式 AI 最激进的企业采用者和支持者之一，包括与 OpenAI 的数十亿美元级合作以及在 Windows 和 Office 中全面集成 AI 功能。行业叙事很大程度上由“扩展规模”（scaling）驱动——即模型越大、算力越多就能稳定带来更好结果——同时也建立在对生产力大幅提升的预期之上。批评者则指出采用并不均衡、投资回报不明确，以及日常生活出现可衡量改善的证据有限，这番表态正是对这一争论的回应。

**标签**: `#AI`, `#Industry Commentary`, `#Microsoft`, `#AI Societal Impact`, `#Tech Leadership`

---

<a id="item-9"></a>
## [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 6.0/10

对安卓版 Google 应用进行 APK 拆解后发现，测试界面将 Gemma 4 列为可下载模型，下载包约 2.6 GB，可让 Gemini 在无网络情况下本地生成回复。该界面还支持在同一次对话中在云端模型与端侧模型之间切换。 Gemini 支持端侧离线推理，对隐私和延迟都有实质意义：提示词与回复可以留在手机本地，而不必上传到谷歌服务器。这也表明谷歌准备让其开源 Gemma 系列成为面向普通用户的人工智能的核心，而不是把本地模型交给第三方应用。 拆解出的字符串包含后台下载、校验和验证以及失败重试等机制，说明针对约 2.6 GB 的模型包已有一套相对完整的下载流程。谷歌尚未公布任何上线时间，该功能目前也无法实际测试，因此离线回复的真实效果仍属未知。

telegram · zaihuapd · 12月29日 15:26

**背景**: Gemma 是谷歌的开源权重模型系列，被定位为面向本地下载运行的轻量级版本，与闭源的 Gemini 模型形成互补；Gemma 4 据称原生支持多模态输入与本地 AI Agent 能力。端侧 AI 指的是直接在手机上进行模型推理而非在云端运行，好处是数据留在本地且无需联网，但受手机内存与算力限制。谷歌此前已提供可在手机上本地运行 Gemma 的应用，本次拆解显示类似能力正被整合进 Gemini 本身。APK 拆解是安卓报道中常见的手段，即通过检查已发布应用包中的字符串与代码来预览尚未上线的功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://post.smzdm.com/p/al3vkeep/">Google DeepMind 发布 Gemma 4 ： 端 侧 原生支持多 模 态与本地 AI ...</a></li>
<li><a href="https://m.163.com/dy/article/KS3BBSR4051100B9.html">谷 歌 Gemma ...</a></li>
<li><a href="https://blog.csdn.net/2601_96304560/article/details/162006911">端侧大模型入门：聊聊本地离线运行的优势、原理与适用场景_端侧离线 ...</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#Gemma`, `#on-device AI`, `#Android APK teardown`, `#offline inference`

---