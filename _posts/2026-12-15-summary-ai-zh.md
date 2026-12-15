---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15 23:02:23 +0000
lang: zh
report: ai
---

> 从 82 条内容中筛选出 10 条重要资讯。

---

1. [Sarah Drasner：AI 改变了 WebAssembly 的成本收益计算](#item-1) ⭐️ 7.0/10
2. [英国竞争与市场管理局下令 Meta 向第三方 AI 代理开放 WhatsApp](#item-2) ⭐️ 7.0/10
3. [DeepSeek 发布 V4.1-Flash-1214，主打并行工具调用缩短等待时间](#item-3) ⭐️ 7.0/10
4. [Cloudflare 签下超 86 亿美元七年期 CPU 算力大单](#item-4) ⭐️ 7.0/10
5. [Apple Intelligence 于 12 月 15 日正式登陆中国，接入阿里通义千问](#item-5) ⭐️ 7.0/10
6. [腾讯混元发布 Hy3D3.6flash：20 秒生成几何，调用成本降 60%](#item-6) ⭐️ 6.0/10
7. [字节跳动发布 Seed3D 3.0，新增多视角参考与部件级精修](#item-7) ⭐️ 6.0/10
8. [可灵 4.5 Preview 发布：单次直出 45 秒视频，支持 16000 词提示词](#item-8) ⭐️ 6.0/10
9. [爱诗科技发布 PixVerse V7：支持 60 秒连续音视频生成](#item-9) ⭐️ 6.0/10
10. [Perplexity 完成新一轮融资，估值达 350 亿美元，NVIDIA 参投](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Sarah Drasner：AI 改变了 WebAssembly 的成本收益计算](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 7.0/10

Sarah Drasner 在题为《Recalculating How We Use WebAssembly》的文章中提出，AI 已经吸收了此前让团队不愿以 WASM 为目标的大部分工具链与 FFI/绑定摩擦，同时创造出对快速、可移植沙箱的巨大新增需求。她认为，对于构建插件系统、边缘计算、多客户端共享逻辑或为智能体生成代码提供沙箱的团队来说，WASM 的成本收益计算已经改变，即使几年前曾放弃它的人也应重新评估。 这一论点重新解释了 WebAssembly 长期被诟病的采用停滞问题：突破点或许不再来自 Web 标准化的推动，而是来自需要安全执行不可信生成代码的 AI 智能体。如果这一判断成立，WASM 将成为智能体运行时、插件架构和边缘平台的默认构件，其市场远大于浏览器场景。 该论断建立在两个变化之上：编程智能体擅长处理历史上让 WASM 用起来很痛苦的绑定、工具链和 FFI 样板工作；而智能体生成的代码需要一个启动快、可移植且隔离安全的执行环境。Drasner 强调这不再需要 Google 规模的平台团队，因此对普通产品工程团队也有意义，不过该文只是一篇高层次的简短论述，并未提供基准测试或技术细节拆解。

rss · Simon Willison · 12月14日 23:01

**背景**: WebAssembly（WASM）是一种可移植的二进制指令格式，运行在沙箱化、受能力约束的环境中，因此适合运行不受信任的插件、冷启动很快的边缘函数，以及在浏览器中运行 C++/Rust 库。它在浏览器之外的采用一直受制于可用性摩擦：绑定和外部函数接口（FFI，即让一种语言编写的程序调用以另一种语言编写或编译的例程的机制）编写和维护都很繁琐，尤其是在跨越边界传递字符串和复杂对象时。与此同时，在应用服务器上不加隔离地运行 AI 生成的代码，存在泄露 API 密钥等机密信息以及耗尽 CPU、内存或网络资源的风险，这推动了对基于 WASM 的智能体沙箱的关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Foreign_function_interface">Foreign function interface - Wikipedia</a></li>
<li><a href="https://cosmonic.com/blog/2025-03-25-sandboxing-agentic-developers-with-webassembly/">Sandboxing agentic developers with WebAssembly | Cosmonic</a></li>
<li><a href="https://zylos.ai/research/2026-01-24-ai-agent-code-execution-sandboxing">AI Agent Code Execution and Sandboxing 2026 | Zylos Research</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#sandboxing`, `#AI-agents`, `#edge-computing`, `#plugin-systems`

---

<a id="item-2"></a>
## [英国竞争与市场管理局下令 Meta 向第三方 AI 代理开放 WhatsApp](https://www.aibase.com/news/32903) ⭐️ 7.0/10

2026 年 12 月 14 日，英国竞争与市场管理局（CMA）宣布采取临时措施，要求 Meta 必须继续向第三方 AI 代理开放 WhatsApp，并按照 CMA 于 12 月 9 日启动调查之前所适用的条款运营。监管机构表示，其担忧 Meta 可能滥用市场支配地位，阻止第三方 AI 助手通过 WhatsApp 与用户交互，或影响外部 AI 代理的推广，从而限制英国用户的选择权并阻碍 AI 助手市场的竞争发展。 这构成一个值得关注的监管先例：一家重要的反垄断机构在正式调查尚未结束之际，就动用具有约束力的临时措施，迫使占据主导地位的即时通讯平台继续向第三方 AI 助手开放渠道，这表明平台对 AI 代理分发渠道的“把关”行为已经成为反垄断审查的重点。如果这些措施得以维持或进一步扩展，可能会重塑 WhatsApp 以及更广泛意义上的其他通讯和应用平台在英国乃至其他地区控制 AI 代理接入用户的方式。 此举源于 2026 年 12 月 9 日依据《1998 年竞争法》第二章启动的调查，该调查针对 Meta 在英国 WhatsApp 平台上对待第三方 AI 助手和 AI 代理的方式是否构成滥用市场支配地位；临时措施实质上恢复了调查启动前的准入条款，属于调查期间的临时性安排，并不等同于对违法行为的最终认定。相关报道指出，Meta 此前收紧了 WhatsApp Business API 政策，禁止 AI 服务商将该接口用于核心聊天机器人功能，使 Meta 自家 AI 助手成为该平台上主要的通用聊天机器人。

aibase · AIbase · 12月15日 12:01

**背景**: CMA 是英国负责竞争和消费者保护的监管机构，《1998 年竞争法》第二章禁止具有市场支配地位的企业滥用其地位。临时措施是 CMA 在调查仍在进行时即可施加的临时性法律命令，用于防止损害持续扩大，而无需等待最终裁决。WhatsApp 是 Meta 旗下的旗舰即时通讯服务，也是英国用户接触第三方 AI 助手的重要入口，因此随着 AI 代理大量涌现，谁能接入这一平台已成为竞争法层面的关键问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp">CMA launches investigation into Meta preventing rival AI ...</a></li>
<li><a href="https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk">Suspected abuse of a dominant position by Meta in relation to ...</a></li>
<li><a href="https://www.cognativ.com/blog/whatsapp-chatbot-ban/">WhatsApp Chatbot Ban: What It Means for AI and Users</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#antitrust`, `#WhatsApp`, `#Meta`, `#platform interoperability`, `#AI agents`

---

<a id="item-3"></a>
## [DeepSeek 发布 V4.1-Flash-1214，主打并行工具调用缩短等待时间](https://www.aibase.com/news/32897) ⭐️ 7.0/10

12 月 14 日，DeepSeek 发布了开放权重的 V4.1-Flash-1214 模型，并已在网页端、App 和 API 全量上线，调用方式保持不变，权重同步开源至 Hugging Face 与 ModelScope。此次迭代的核心是缩短等待时间：在输出长度相近的情况下引入并行工具调用，减少工具回传轮次；官方还称新模型由 NVIDIA 与昇腾 950DT 联合训练。 串行工具调用带来的往返延迟是 Agent 类应用最现实的瓶颈之一，在一个被广泛使用的开放权重模型中默认启用并行工具调用，有望显著加快开发者在 API 上构建的智能体工作流。此外，该模型由 NVIDIA 与华为昇腾芯片联合训练，对中国本土 AI 算力栈而言也是一个值得关注的信号。 DeepSeek 在公告中宣称该模型能够编写底层代码来训练自身、实现“递归自我改进”，这一说法极为激进且目前未经验证，官方并未同步发布独立基准测试或方法说明。官方还称其 Agent 能力大幅提升，但没有公布延迟数据、工具调用成功率或评测结果来支撑上述任何一项说法。

aibase · AIbase · 12月15日 10:01

**背景**: 工具调用让大模型智能体可以获取数据或在外部系统中执行操作，而把这些调用并行执行（而非逐个串行）能减少与模型之间的往返次数，这正是用户感知“慢”的常见来源。递归自我改进指的是一种带有推测性质的想法，即 AI 系统能够改进自身或构建自己的后继模型；主流实验室将其视为长期风险议题，而非已经实现的能力。华为昇腾 950DT 是其第四代昇腾 AI 芯片的高带宽版本，面向训练与推理（decode），已有报道称其在 decode 负载上与 NVIDIA 的 GB300 相当。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.n8n.io/tool-calling-llm/">LLM tool calling : How it works and how to implement it – n8n Blog</a></li>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits">Huawei’s Ascend 950DT reportedly matches Nvidia GB300 decode ...</a></li>

</ul>
</details>

**标签**: `#LLM Release`, `#DeepSeek`, `#Open Weights`, `#Agentic AI`, `#Tool Use`

---

<a id="item-4"></a>
## [Cloudflare 签下超 86 亿美元七年期 CPU 算力大单](https://www.aibase.com/news/32894) ⭐️ 7.0/10

Cloudflare 于 14 日宣布，与一家未披露名称的美国领先 AI 公司达成七年期 CPU 计算基础设施协议，总额超过 86 亿美元，其中包括 79 亿美元的基础订单和超过 7.5 亿美元的扩展选项。首批 45% 的算力预计在 2027 年第二季度末交付，2027 年底全部部署完成，并将带来约 23 亿美元的新增资本支出，其中约一半将在本季度投入。 对一向以边缘网络和 CDN 服务而非大规模算力著称的 Cloudflare 来说，这是一笔规模异常庞大且期限很长的承诺，也说明在 AI 基建竞赛中，紧张的资源不止是 GPU，CPU 算力同样成为争夺对象。对基础设施观察者而言，该交易是 AI 算力竞赛中一个具体的参考数据，表明算力承诺正在实际交付前数年就被提前锁定。 协议包含 79 亿美元基础订单以及超过 7.5 亿美元的扩展选项（客户可在后续行使），Cloudflare 预计将产生约 23 亿美元新增资本支出，其中约一半集中在当前季度。交易对手方未披露名称，Cloudflare 也未公布所涉具体工作负载、芯片供应商或数据中心位置等技术细节。

aibase · AIbase · 12月15日 10:01

**背景**: 在 AI 基础设施中，GPU 承担大部分训练和重度推理任务，但数据预处理、传统机器学习、任务编排和小模型服务仍然依赖 CPU。随着智能体（agentic）类 AI 工作负载的增长，AI 服务器中 CPU 与 GPU 的配比正急剧变化——从大约每 4 到 8 块 GPU 配 1 颗 CPU 转向接近 1:1——这推动了 CPU 供应紧张和价格上涨。Cloudflare 依托 Workers 和 Workers AI 等产品，已从 CDN 主业扩展到边缘计算与 AI 推理领域；而这类大规模算力合同通常由“承诺基础订单 + 扩展选项”构成，让客户日后按事先约定的条件追加算力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/cpus/shifting-need-for-cpus-in-ai-workloads-drives-intensifying-shortages-price-hikes">CPU requirements for AI workloads are multiplying, driving ...</a></li>
<li><a href="https://io.net/blog/gpu-vs-cpu-for-ai">GPU vs CPU for AI: Complete Performance, Cost, and Use Case ...</a></li>
<li><a href="https://www.morganlewis.com/blogs/datacenterbytes/2026/01/contracting-for-cloud-computing-capacity-key-concerns-for-customers">Contracting for Cloud Computing Capacity: Key Concerns for ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Cloudflare`, `#compute capacity`, `#cloud computing`, `#industry news`

---

<a id="item-5"></a>
## [Apple Intelligence 于 12 月 15 日正式登陆中国，接入阿里通义千问](https://www.aibase.com/news/32893) ⭐️ 7.0/10

12 月 15 日，Apple 在中国正式上线 Apple Intelligence，支持符合条件的 iPhone、iPad 和 Mac 设备，并将阿里巴巴的通义千问（Qwen）模型接入 Siri。用户在更新系统后可在“设置”中启用 Qwen，并使用已有 Qwen 账号登录，或选择“通过 Apple 登录”。 这是 Apple 首次在中国市场推出生成式 AI 功能，而该市场要求其必须与本土厂商合作，而不能直接引入自家的全球模型。此次合作使阿里巴巴成为 Apple 在这一地区最大硬件生态的基础 AI 供应商，也为其他海外平台如何应对中国 AI 监管提供了一个范本。 该功能设置了授权环节：在把问题、照片或文档发送给 Qwen 之前，系统会先征求用户同意；回答会直接显示在 Siri 中，用户可以继续追问或补充更多细节。根据此前报道，该功能自 11 月初起在开发者测试版中进行测试，并随 12 月的正式系统版本向中国用户推送。

aibase · AIbase · 12月15日 10:01

**背景**: Apple Intelligence 是 Apple 对其覆盖 iOS、iPadOS 和 macOS 的生成式 AI 功能的统称，包括写作工具、照片清理、实时翻译以及全新版本的 Siri。Qwen（通义千问）是阿里云的大语言模型与多模态模型系列，大量以开放权重形式发布，被中国国内外的开发者广泛使用。由于中国监管要求面向消费者的 AI 服务必须由本土拥有并运营的模型提供，Apple 无法直接上线自家的全球模型，只能与本土厂商合作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://i6eal.de/en/newsroom/alibaba-qwen-apple-intelligence-china-partnership/">Alibaba &#x27;s Qwen to be integrated into Apple Intelligence | i6eal</a></li>
<li><a href="https://www.magicboat.net/mobile/en/news/apple-intelligence-china-beta-qwen-3">Apple Intelligence Approved for China Beta, Built on Alibaba &#x27;s Qwen</a></li>

</ul>
</details>

**标签**: `#Apple Intelligence`, `#Qwen`, `#Alibaba`, `#AI products`, `#China tech`, `#Siri`

---

<a id="item-6"></a>
## [腾讯混元发布 Hy3D3.6flash：20 秒生成几何，调用成本降 60%](https://www.aibase.com/news/32910) ⭐️ 6.0/10

腾讯混元团队发布 Hy3D3.6flash，这是 Hunyuan3D 3.6 生成模型的轻量版本，可在约 20 秒内生成三维几何，同时将调用成本降低 60%。该版本定位为面向高频、大批量三维资产生成的快速低成本方案。 生成速度与单次调用价格一直是三维生成模型进入生产流程的两大瓶颈，更快更便宜的版本降低了游戏工作室、电商以及 AR/VR 团队批量生产资产的门槛。这也说明国内模型厂商的竞争焦点正从单纯的生成质量转向推理经济性。 该消息属于新闻稿式发布，并未公布 flash 版本的基准测试、质量对比或分辨率细节，因此 20 秒与 60% 这两个数字目前仅为厂商说法。作为参照，完整的 Hunyuan3D 3.6 主打高面数生成，支持最高约 200 万面模型、8K 贴图与 PBR 材质，轻量版本很可能在这些指标上有所取舍。

aibase · AIbase · 12月15日 17:01

**背景**: 混元 3D 是腾讯的三维生成模型家族，也是其一站式三维内容创作平台的基础，该平台支持文生 3D、图生 3D、三维动画生成与贴图生成等功能。这类系统通常使用基于扩散的方法构建几何，即通过迭代去噪把随机信号逐步塑造成结构化的三维形状或贴图。由于这类模型计算开销很大，厂商越来越多地推出蒸馏或剪枝后的“flash”轻量版本，并辅以量化、批处理等技术来降低推理成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://3d.hunyuan.tencent.com/">3 d .hunyuan. tencent .com</a></li>
<li><a href="https://poyo.ai/models/hunyuan-3d-3-6">Hunyuan 3 D 3 . 6 API - 2M-Face Models , 8K Textures, PBR | PoYo</a></li>
<li><a href="https://cwchenwang.github.io/data/survey.pdf">Diffusion models for 3D generation: A survey</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#Tencent Hunyuan`, `#generative AI`, `#model efficiency`, `#diffusion models`

---

<a id="item-7"></a>
## [字节跳动发布 Seed3D 3.0，新增多视角参考与部件级精修](https://www.aibase.com/news/32908) ⭐️ 6.0/10

字节跳动 Seed 团队于 12 月 14 日发布大型 3D 生成模型 Seed3D 3.0，面向物理仿真、工业设计等场景。该模型支持最高 4K 几何精度与 8K 纹理分辨率，并新增多视角参考生成和部件级精修功能，目前已上线 Dreamina，后续将通过火山引擎提供 API。 更高的几何与纹理精度，加上对单个部件进行再编辑的能力，使 3D 生成式 AI 更接近仿真、工业设计和游戏美术等生产级工作流——这些场景要求资产经得起近距离审视和二次修改。Dreamina 的上线以及计划中的火山引擎 API，也降低了个人创作者与开发者采用该模型的门槛。 该模型提供从 Low 到 Ultra 的五档精度，生成耗时任选在数十秒到数分钟之间；其中 Medium 档位相当于上一代 2.0 的水平，而 Ultra 档位支持 4K 几何并改善文字等细节表现。目前这次发布仅为宣传性公告，尚未公布基准测试数据、技术方法或定价信息。

aibase · AIbase · 12月15日 15:01

**背景**: 3D 生成模型可接受文本或图像输入并生成 3D 资产（通常是带纹理的网格模型），可直接用于游戏引擎、仿真工具或设计软件；几何精度决定形体的细节程度，纹理分辨率则决定表面外观的清晰度。多视角参考生成允许用户输入同一物体的多张图片，使模型重建得更忠实；部件级精修则让用户只编辑某个具体组件，而不必重新生成整个资产。字节跳动 Seed 团队成立于 2023 年，负责公司前沿模型研发；Dreamina 是字节面向海外市场的 AI 创作平台，火山引擎则是其提供 API 编程访问的云平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://kie.ai/blog/what-is-seedance-2-5">What Is Seedance 2.5? ByteDance &#x27;s 30-Second Video Model</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#generative AI`, `#ByteDance`, `#model release`, `#computer graphics`

---

<a id="item-8"></a>
## [可灵 4.5 Preview 发布：单次直出 45 秒视频，支持 16000 词提示词](https://www.aibase.com/news/32904) ⭐️ 6.0/10

12 月 14 日，可灵 AI 向会员开放 Kling 4.5 Preview 体验，并向部分企业客户和开发者开放 API，支持 MCP 与 CLI 调用。新版可单次直接生成最长 45 秒的视频，文本输入上限提升至 16000 tokens，并能统一调度镜头顺序、画面特征、角色动作与叙事节奏。 从几秒短片迈向约 45 秒的单次生成，意味着 AI 视频从演示素材走向可用的叙事内容，减少了对多段生成再拼接的依赖。MCP 与 CLI 支持则表明可灵正把自身定位为智能体与开发者工具链可直接调用的基础设施，而不仅是面向消费者的网页应用。 模型会在保留用户核心意图的前提下自动补全未指明的细节，企业用户还可通过 API 的精准模式对分镜与叙事进行细粒度控制。此次为预览版本，API 仅面向部分企业客户和开发者开放，尚未全面开放。

aibase · AIbase · 12月15日 12:01

**背景**: 可灵（Kling AI）是快手旗下的 AI 视频生成模型家族，Kling 4.5 Preview 是可灵 4.0 的下一代早期版本，支持文生视频与图生视频并带原生音频。此次强调的能力直指视频模型的一个已知短板：多数模型擅长单镜头片段，却难以生成需要灵活镜头编排与角色一致性的多镜头叙事视频。MCP（Model Context Protocol，模型上下文协议）是 Anthropic 于 2024 年 11 月推出的开放标准，用于规范 AI 系统与外部工具、数据源的连接方式，因此支持 MCP 意味着 Claude 等助手和各类开发工具无需定制集成即可调用可灵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kling.ai/feature/kling-4-5-preview">Kling 4.5 Preview: Generate AI Videos up to 45s</a></li>
<li><a href="https://higgsfield.ai/kling/4-5">Kling 4.5 Preview: 45-Second AI Video Generator | Higgsfield</a></li>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol - Wikipedia</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#video-generation`, `#model-release`, `#multimodal`, `#MCP`

---

<a id="item-9"></a>
## [爱诗科技发布 PixVerse V7：支持 60 秒连续音视频生成](https://www.aibase.com/news/32899) ⭐️ 6.0/10

爱诗科技（AIsphere）发布旗舰视频生成模型 PixVerse V7，采用自研的统一全模态架构 PixVerse OmniCore 与双重稀疏机制。该版本首次开放最长 60 秒连续音视频生成的 Beta 测试，并支持 0.1 秒级时间戳控制，同时宣称在复杂指令遵循、多模态参考编辑和商品级修复方面均有增强。 单次生成 60 秒且自带原生音频并支持精确时间戳控制，可减少把大量短镜头拼接起来的需求，这正是叙事类和广告类视频制作的关键瓶颈。其宣称的约 5 倍生成速度提升与约 75%的价格下降如果得到验证，将对比 Seedance 等竞品顶级视频生成模型形成直接的成本压力。 爱诗科技宣称 V7 生成一段 30 秒 480P 视频仅需约 100 秒，约为同类顶级模型耗时的五分之一，价格下降约 75%；第三方集成文档显示其支持最高 2K 输出，并在 ComfyUI 中提供文生视频、图生视频和参考生视频模式。这些数据来自单一来源的宣传性发布，缺乏独立基准测试，因此速度、质量与价格方面的说法仍未得到验证。

aibase · AIbase · 12月15日 11:01

**背景**: 传统 AI 视频生成模型每次通常只能产出几秒钟的无声音视频，创作者要么把短片段拼接起来，要么为配乐和人声另建流水线。像 OmniCore 这样的统一全模态架构将文本、图像、视频和音频联合编码进同一个骨干网络，从而在一次生成中同时产出原生音频与长时连续镜头。所谓“双重稀疏”指的是稀疏注意力与混合专家（MoE）等技术，通过跳过冗余计算来降低视频扩散模型高昂的推理成本，这是该领域被广泛研究的方向。PixVerse 是爱诗科技面向消费者的 AI 视频平台，时间戳控制意味着提示词可以精确到十分之一秒地指定某个描述事件或镜头切换的发生时刻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.comfy.org/tutorials/partner-nodes/pixverse/pixverse-v7">PixVerse V7 in ComfyUI: Text, Image, and Reference to Video</a></li>
<li><a href="https://kie.ai/pixverse-v7">PixVerse V7 API — 60s 2K Video &amp; Native Audio | Kie. ai</a></li>
<li><a href="https://pixverse.ai/en">The Generative Core for AI Video &amp; Interactive Worlds | PixVerse AI</a></li>

</ul>
</details>

**标签**: `#AI video generation`, `#multimodal AI`, `#PixVerse`, `#model release`, `#inference efficiency`

---

<a id="item-10"></a>
## [Perplexity 完成新一轮融资，估值达 350 亿美元，NVIDIA 参投](https://www.aibase.com/news/32898) ⭐️ 6.0/10

12 月 14 日，Perplexity 首席执行官 Aravind Srinivas 在 LinkedIn 发布的年终总结中透露，公司已完成新一轮融资，估值达到 350 亿美元，NVIDIA 参与投资，但具体融资金额并未披露。这一估值较 2025 年 9 月 Perplexity 融资 2 亿美元时的 200 亿美元估值上涨约 75%。 估值的快速抬升表明投资者对 AI 搜索与 AI 智能体企业的热情依然强劲，而 NVIDIA 的参投则强化了 Perplexity 在 AI 应用层的战略位置。与此同时，公司转向以企业市场和“前置部署工程师”（FDE）为核心的商业模式，说明竞争焦点正从消费级搜索流量转向能产生实际收入的企业级部署。 Perplexity 未披露本轮融资规模、领投方以及 NVIDIA 的具体投资金额。公司表示企业客户已贡献总收入的相当大一部分，并正在围绕 FDE 驱动的业务模式进行调整，即由工程师直接与客户协作部署 AI 智能体。

aibase · AIbase · 12月15日 10:01

**背景**: Perplexity 最初是一个带引用来源的 AI 问答引擎，之后逐步扩展到智能体产品以及面向企业团队的搜索与研究服务，帮助客户在内部文件、已连接应用和公开网络中获取准确答案。前置部署工程师（FDE）是 Palantir 带火的模式：工程师直接驻场客户公司，把业务问题转化为可运行的 AI 系统，而不仅仅是销售软件。OpenAI、德勤和 Atlassian 近期都推出了类似的 FDE 计划，帮助企业把 AI 从试点推进到生产环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/business/forward-deployed-engineering/">Forward deployed engineering for enterprise AI | OpenAI</a></li>
<li><a href="https://www.atlassian.com/enterprise/success/fde">Forward Deployed Engineering for Enterprise AI | Atlassian</a></li>
<li><a href="https://www.perplexity.ai/enterprise">Perplexity Enterprise</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#funding`, `#Perplexity`, `#NVIDIA`, `#enterprise AI`

---