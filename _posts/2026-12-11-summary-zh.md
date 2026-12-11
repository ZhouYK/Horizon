---
layout: default
title: "Horizon Summary: 2026-12-11 (ZH)"
date: 2026-12-11 23:03:12 +0000
lang: zh
report: default
---

> 从 193 条内容中筛选出 4 条重要资讯。

---

1. [OpenAI 据称发布 GPT-6.3 Astra：原生音视频理解与持久模式](#item-1) ⭐️ 9.0/10
2. [英伟达拟保留海外 AI 芯片所有权，以遏制走私](#item-2) ⭐️ 7.0/10
3. [Home Assistant 发布紧急安全更新 2026.12.2，旧版本云端远程访问被强制关闭](#item-3) ⭐️ 6.0/10
4. [闲鱼规范 AI 相关商品与服务，明确重点治理范围](#item-4) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 据称发布 GPT-6.3 Astra：原生音视频理解与持久模式](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI 据称发布了新的旗舰模型 GPT-6.3 Astra，当天即向 ChatGPT 与 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户以及 API 开放，API 价格保持不变，仍为每百万 token 输入 8 美元、输出 40 美元。该版本据称首次支持原生音频与视频理解，Plus、Pro、Business 用户的用量提升至上一代的 3 倍，API 速度提升 25%，并新增“持久模式”（Persistent mode），模型可在单个请求上自主工作数小时乃至一天以上。 如果消息属实，在不涨价的前提下提供原生音视频输入，将消除让大多数生产级应用只能停留在文本与图片上的主要成本门槛；而“持久模式”则把 OpenAI 从对话式助手推向长周期自主智能体，与其他实验室正在竞逐的多小时任务执行能力正面竞争。3 倍配额提升和 25% 的 API 提速，也会直接改变现有开发者所面对的单位成本结构。 据称的基准提升集中在 24 小时限时下的长周期技术任务：数学研究难题得分从 67.3% 提升到 78.5%，而用于评测编写高性能 AI 硬件内核的 KernelGen 基准则从 60.8% 提升到 76.5%。该消息源自一条简短的 Telegram 频道帖文，没有配套的模型卡、系统卡或独立评测，因此在 OpenAI 官方模型文档出现之前，版本号、基准数据与定价都应视为未经证实。

telegram · zaihuapd · 12月11日 19:04

**背景**: 这里的“多模态”指模型直接接受音频与视频作为输入，而不必经过独立的转写或抽帧流水线；Google 的 Gemini 一直是单一模型原生处理文本、图像、音频与视频的参照对象。“持久模式”则属于业界向长周期智能体演进的大趋势，这类智能体需要连续工作数小时乃至数天，通常要通过保存进度、反复重读状态来实现，而不是依赖一个巨大的上下文窗口。KernelGen 是评测大模型生成 GPU/NPU 内核能力的基准——内核是决定 AI 负载在硬件上实际跑多快的底层代码，其得分通常以硬件的速度上限（speed-of-light）目标为参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.happyrock.cloud/blog/integration-and-alignment-of-multimodal-ai-cross-modal-understanding-from-text-image-to-video-audio-20260616140300/">Integration and Alignment of Multimodal AI : Cross-Modal... | HappyRock</a></li>
<li><a href="https://augmenter.dev/articles/ais-next-leap-long-running-agents-that-persist-beyond-chat-1778279485619/">AI ’s next leap: long - running agents that persist ... | Augmenter.dev</a></li>
<li><a href="https://arxiv.org/html/2601.15727">Towards Automated Kernel Generation in the Era of LLMs</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#persistent agents`, `#API pricing`

---

<a id="item-2"></a>
## [英伟达拟保留海外 AI 芯片所有权，以遏制走私](https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/) ⭐️ 7.0/10

12 月 10 日，英伟达首席执行官黄仁勋在美国众议院一场闭门听证会上表示，公司计划保留向部分海外云服务商交付的 AI 芯片的所有权，并定期进行检查，以防这些硬件被转运至中国。此举实际上把部分区域云服务商的采购模式从直接销售转变为设备租赁，未经英伟达许可，客户不得转售这些系统。 这一提议标志着英伟达硬件业务模式的一次明显转变：把芯片销售变成可追踪的自有资产，以回应美国议员和执法机构的关切。如果大范围推行，它可能重塑海外云服务商的合同条款、资本开支和会计处理方式，并为其他美国芯片厂商如何监管其硬件的最终用途树立先例。 英伟达尚未披露哪些客户、多大比例的海外业务会纳入租赁模式，据称美国大型科技巨头暂时不受影响。众议院情报委员会民主党领袖吉姆·海姆斯认为，这一措施来得太迟、力度也不够，而具体的追踪与检查机制目前仍未公开。

telegram · zaihuapd · 12月11日 01:56

**背景**: 自 2022 年起，美国对向中国出口高端 AI 加速芯片实施限制，并多次收紧规则，因此关注点转向经由第三国间接流入中国的芯片。美国与新加坡有关部门正调查英伟达前客户 Megaspeed 是否通过东南亚设施将先进芯片转运至中国，美国检方近日也就该案起诉了数人。由于芯片一旦售出便难以追踪其物理位置，英伟达希望通过保留法律意义上的所有权，来审计硬件的实际运行地点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/nvidia-megaspeed-justice-department-chips-china-67fe564c3127ff479cc61f6b170ee8e5">US says a Chinese CEO working with Megaspeed diverted Nvidia ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in ...</a></li>
<li><a href="https://www.gate.com/news/detail/nvidia-shifts-to-lease-only-model-for-ai-chips-to-block-china-exports-26213633">NVIDIA Shifts to Lease-Only Model for AI Chips to Block China ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#semiconductors`, `#US-China tech`

---

<a id="item-3"></a>
## [Home Assistant 发布紧急安全更新 2026.12.2，旧版本云端远程访问被强制关闭](https://ourl.co/155675) ⭐️ 6.0/10

开源智能家居系统 Home Assistant 发布紧急安全更新 2026.12.2，将存在安全漏洞的 orjson 依赖替换为安全公司维护的临时分支，并要求用户把 Core 与 Supervisor 都升级到该版本。仍运行 2026.12.1 及更早版本的用户，其 Home Assistant Link（原 Nabu Casa Cloud）云端远程访问将被强制关闭，直至完成升级。 由于漏洞出在被广泛使用的 Python JSON 库而非 Home Assistant 自身代码中，所有锁定旧依赖的安装都继承了这一风险，而强制关闭云端远程访问则把一次隐蔽的供应链问题变成了用户无法忽视的服务中断。这也说明单一上游库漏洞可以多么迅速地波及整个开源智能家居技术栈，而许多用户正依赖它远程控制自己的家。 受影响的用户可以在 Nabu Casa 账号页面临时重新启用远程访问，或先通过局域网本地访问实例完成升级，再重新开启远程访问。这一修复属于权宜之计而非最终方案：Home Assistant 暂时改用由安全公司维护的 orjson 分支，用户应预期在上游发布正式补丁后回归官方版本。

telegram · zaihuapd · 12月11日 11:27

**背景**: orjson 是一款高性能 Python JSON 库，因为它序列化 dataclass、日期时间、numpy 数组和 UUID 的速度远快于标准 json 模块而被广泛使用；近期有报道称 orjson 存在尚未修复的严重漏洞，可能允许在 Python 应用中执行代码或绕过访问控制。在 Home Assistant 中，Supervisor 是基于容器的管理守护进程，负责安装、更新、备份并运行 Home Assistant Core 及其附加组件，因此公告要求这两个组件都要升级。Home Assistant Link（由 Home Assistant Cloud 更名而来）是 Nabu Casa 提供的付费远程访问服务，让用户无需开放端口或配置 VPN 即可从家外访问自己的实例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/orjson: Fast, correct Python JSON library ... Orjson Library in Python - GeeksforGeeks Critical Python JSON Library orjson Flaws Let Hackers Execute ... Unpatched critical orjson Python library flaws allow code ... orjson-qpython · PyPI Releases · ijl/orjson · GitHub</a></li>
<li><a href="https://contributors.home-assistant.io/glossary/supervisor/">Supervisor | Home Assistant Contributors</a></li>
<li><a href="https://www.nabucasa.com/link/">Home Assistant Link (formerly Home Assistant Cloud ) | Nabu Casa</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security update`, `#smart home`, `#open source`, `#orjson`

---

<a id="item-4"></a>
## [闲鱼规范 AI 相关商品与服务，明确重点治理范围](https://www.jiemian.com/article/15439315.html) ⭐️ 6.0/10

12 月 11 日，闲鱼社区发布关于规范 AI 相关商品及服务的治理公告，明确重点治理范围包括境外大模型相关商品及服务、境内外大模型 API 密钥及中转服务、大模型 Token 相关商品、AI 模型越狱/破解、去除 AI 生成合成内容标识相关商品及服务，以及 AI 深度伪造/滥用工具。平台要求发布者对照检查并删除不符合要求的商品，核实后将删除违规商品或信息，并可视情节限制发布、冻结账号。 闲鱼这类二手交易平台此前是转卖 API 额度、Token 和越狱提示词的灰色低门槛渠道，平台层面的封禁收窄了普通用户获取受限境外模型或“去标识”服务最便捷的路径之一。这也说明中国的 AI 治理正从模型提供方延伸到商品上架环节，直接影响到个人转卖者和小型 API 中转经营者。 公告覆盖的是商品与服务两类标的，处理方式呈阶梯式：先删除违规商品或信息，再视情节限制发布、冻结账号。值得注意的是，公告并未说明具体的识别技术手段或整改截止时间，执行上主要依赖事后核查与举报。

telegram · zaihuapd · 12月11日 13:48

**背景**: 闲鱼是阿里巴巴旗下的消费者对消费者二手交易平台，用户常在上面出售在大陆难以直接购买的数字商品。所谓“API 中转/Tokken 转卖”，是指批量采购境外模型的调用额度、拆分后转售给国内用户，监管对此类业务风险认定较高，已有案例被以非法经营追责。越狱提示词则是绕过模型安全防护的构造性输入；而自 2025 年 9 月 1 日起施行的《人工智能生成合成内容标识办法》要求服务提供者和使用者为 AI 生成内容添加显式与隐式标识，这正是“去除 AI 标识”类服务被列入治理范围的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/2039746211180171547">AI大模型Token中转站违法风险及警示总结 - 知乎</a></li>
<li><a href="https://m.mp.oeeee.com/a/BAAFRD0000202509011119589.html">AI 生 成 内 容 9月起必须“亮明身份”，一图看懂 标 识 怎么添加 | 南都N视频</a></li>
<li><a href="https://programnotes.cn/ai-deepseek-jailbreak2/">Deepseek 大 模 型 越 狱 / 破 甲 提 示 词 | 编程笔记</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#platform policy`, `#China tech`, `#API resale`, `#deepfakes`

---