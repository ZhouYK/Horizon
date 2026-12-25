---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25 23:03:34 +0000
lang: zh
report: ai
---

> 从 178 条内容中筛选出 10 条重要资讯。

---

1. [智谱开源 7540 亿参数的 GLM-5.4 循环 Transformer 模型](#item-1) ⭐️ 8.0/10
2. [荷兰法院裁定 Meta 停售智能眼镜，指其违反 GDPR](#item-2) ⭐️ 8.0/10
3. [Anthropic &quot;巴拿马计划&quot;销毁性扫描 212 万册图书用于 Claude 训练](#item-3) ⭐️ 8.0/10
4. [Anthropic 的 OSS Scanner 两个月内促成 21,337 个开源项目修复](#item-4) ⭐️ 7.0/10
5. [协同攻击活动借 Hugging Face 瞄准人工智能基础设施](#item-5) ⭐️ 7.0/10
6. [美国芯片管制或为对华 AI 竞赛争取时间](#item-6) ⭐️ 6.0/10
7. [OpenAI CEO 山姆·奥特曼主张设立美国专属人工智能监管机构](#item-7) ⭐️ 6.0/10
8. [日本选定 Sakana AI 研发可自我进化的机器人与无人机 AI](#item-8) ⭐️ 6.0/10
9. [主播 xQc 用 Claude 20 分钟克隆未发行独立游戏，引发开发者抗议](#item-9) ⭐️ 6.0/10
10. [AI 实验室把完整语音合成模型塞进 2795 字节二维码](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [智谱开源 7540 亿参数的 GLM-5.4 循环 Transformer 模型](https://www.aibase.com/news/33118) ⭐️ 8.0/10

智谱在 Hugging Face 上开源了 7540 亿参数的旗舰模型 GLM-5.4 权重，同时提供 MXFP8 与 BF16 两种格式，允许部署、微调及商业使用。这是该公司首个循环 Transformer（Loop Transformer）模型，通过门控渐进更新（gated progressive updates）复用 28 个中间层，将有效深度从 78 层提升至 106 层。 以开放权重和宽松的商业许可提供旗舰级模型，为开放权重生态带来了稀缺的研究、微调与私有化部署资源。循环 Transformer 的设计也表明，头部实验室的竞争正从单纯堆叠参数量转向更高算力效率的深度扩展方式。 根据第三方分析，GLM-5.4 采用 26 层前置块、28 个重复执行两遍的中间层以及 24 层收尾块，物理层数为 78 层但有效深度达 106 层，每 token 的运算量超过其参数规模所隐含的水平。同时提供 MXFP8 与 BF16 权重，使用户可以用少量精度换取约一半的显存占用；不过该消息未给出任何基准测试结果来量化这一架构带来的收益。

aibase · AIbase · 12月25日 17:01

**背景**: 循环 Transformer（looped/recurrent-depth Transformer）会把同一组共享层反复作用于不断演化的隐藏表示，因此可以在不按比例增加存储参数的情况下展开出更深的计算，并支持灵活的推理深度。由于同一循环层的两次执行可能相互干扰，门控渐进更新引入了可学习的门控权重，逐层控制两轮信息如何融合。在数值格式方面，MXFP8 是 OCP 定义的微缩放（MX）块浮点格式，每 32 个连续数值共享一个缩放因子，以 E4M3/E5M2 元素实现接近 FP32 精度的 FP8 存储与计算。智谱（Z.ai）是一家中国 AI 实验室，其 GLM 系列是使用广泛的开放权重模型线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.orcarouter.ai/blog/glm-5-4-loop-transformer">GLM-5.4 Loop Transformer: What Z.ai Actually Built</a></li>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#Zhipu AI`, `#GLM-5.4`, `#model release`, `#transformer architecture`

---

<a id="item-2"></a>
## [荷兰法院裁定 Meta 停售智能眼镜，指其违反 GDPR](https://www.aibase.com/news/33105) ⭐️ 8.0/10

荷兰一家法院裁定，Meta 必须立即停止在荷兰销售其带摄像头的智能眼镜，并停止处理荷兰居民的录音影像用于 AI 训练，理由是其在隐私保护措施不足的情况下处理摄像头拍摄内容，违反了 GDPR。Meta 必须在 1 月 18 日前遵守裁决，否则将面临每日 10 万欧元、总计最高 1000 万欧元的罚款。 这是首批直接禁止销售主流 AI 智能眼镜、并切断某一国家数据流入大型 AI 训练管线的法院命令之一，表明各国监管机构与法院可以对消费级硬件下达硬性禁令，而不仅仅是罚款。此举开创了先例，可能促使其他欧盟成员国采取类似行动，也提高了所有为模型训练收集环境摄像头或音频数据的公司的合规门槛。 该命令由荷兰消费者与数字权利组织推动，它们认为内置摄像头会让佩戴者在他人不知情或未同意的情况下进行拍摄；若不遵守，将触发按日递增的罚款，最高达 1000 万欧元上限。Meta 的 Ray-Ban 智能眼镜集成了 1200 万像素拍照、3K 视频拍摄与内置 AI 助手，因此该裁决同时影响消费级硬件销售和 Meta AI 背后的数据管线。

aibase · AIbase · 12月25日 10:01

**背景**: Ray-Ban Meta 等智能眼镜内置摄像头、麦克风与 AI 助手，因此会拍摄到从未同意被录制的人们的图像和音频。欧盟《通用数据保护条例》（GDPR）要求在处理个人数据前必须具备合法依据和适当保障措施；欧洲数据保护委员会 2024 年 12 月的意见则讨论了 AI 模型何时可被视为匿名化，以及合法利益能否作为用个人数据训练模型的依据。荷兰消费者与数字权利组织于 2026 年 11 月提起诉讼，法院的裁决如今迫使 Meta 要么改变拍摄与使用影像的方式，要么让这类设备退出荷兰市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://www.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over ...</a></li>
<li><a href="https://www.edpb.europa.eu/news/edpb-opinion-on-ai-models-gdpr-principles-support-responsible-ai_en">EDPB opinion on AI models: GDPR principles support ...</a></li>

</ul>
</details>

**标签**: `#GDPR`, `#privacy`, `#Meta`, `#smart glasses`, `#AI training`

---

<a id="item-3"></a>
## [Anthropic &quot;巴拿马计划&quot;销毁性扫描 212 万册图书用于 Claude 训练](https://www.aibase.com/news/33104) ⭐️ 8.0/10

据媒体援引法院文件与货运记录报道，Anthropic 自 2024 年初启动代号为&quot;巴拿马计划&quot;（Project Panama）的项目，通过日本和韩国的第三方渠道购入超过 851 吨、约 212 万册纸质书。这些书籍被运往美国后拆掉书脊、分离书页，再由高速扫描设备转为数字文本，用作模型训练数据。 该报道把 AI 训练数据的来源问题推到台前：一家头部实验室并非只依赖授权语料或网络抓取，而是以工业化规模获取实体书，这显著放大了围绕版权的法律与声誉风险。对出版业和作者而言，这也提出了尖锐问题——大量绝版书和二手书在作者与出版社毫不知情的情况下被永久消耗。 所谓&quot;销毁性扫描&quot;意味着扫描后实体书不复存在，法院文件中引用的内部规划文档将巴拿马计划描述为&quot;销毁性扫描世界上所有书籍&quot;的努力。据报道，所购书籍涵盖常见书、二手书、冷门书和绝版书；需要留意的是，该消息来源是基于解封诉讼材料的二手媒体报道，而非 Anthropic 的公开承认。

aibase · AIbase · 12月25日 10:01

**背景**: 大语言模型需要海量长文本，而书籍因篇幅长、经过编辑、质量高而备受青睐，但极少以开放授权数据集的形式存在。销毁性扫描是一种工业化流程（常被称为&quot;切书脊&quot;）：先去掉装订，让散页能送入高速扫描仪和 OCR 系统；图书馆和数字化服务商也会用它做文献保存，但代价是原始实体书被消耗掉。&quot;数据来源（data provenance）&quot;指的是记录训练数据从何而来、依何种权利获取，随着诉讼迫使 AI 公司披露内部采购记录，这一领域正受到越来越多的审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Project_Panama">Project Panama - Wikipedia</a></li>
<li><a href="https://www.erecordsusa.com/destructive-book-scanning-ai-training-data">AI Book Scanning for Training Data: How Destructive Scanning ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/16/meta-planned-to-scan-and-destroy-books-to-train-ai-systems-documents-show">Meta planned to scan and destroy books to train AI systems ...</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright`, `#Anthropic`, `#data provenance`, `#publishing`

---

<a id="item-4"></a>
## [Anthropic 的 OSS Scanner 两个月内促成 21,337 个开源项目修复](https://news.google.com/rss/articles/CBMijAFBVV95cUxPU2o4b3lIZ3hoSVlvTVlGZThBOFJBb1Zqa0E1c2RfOEk0Y2o0Q3lEUno2WFhmUW1mUDhHcVBySDlRM0ZuMGUtUlVRakZPMDhsdUw0U096WDRob2htMG9URGZvcDJ3NjN2d2dTU0dsTUR0cVBCMDFGU2RTSEdRR290aFNUdktoMGFtNFNoOA?oc=5) ⭐️ 7.0/10

Anthropic 公布，其 OSS Scanner 这项免费、可选择加入的服务使用该公司最强的模型对开源仓库进行定期安全扫描，在上线头两个月内促成了 21,337 个开源项目修复。除修复数量外，Anthropic 还公布了关于补丁提交率、准确性和补丁质量的早期结果，并推出了 GitHub Security Advisory 报告和依赖告警等新功能。 开源维护者通常是缺乏报酬的志愿者，面对大量漏洞报告不堪重负，因此一个能生成可用补丁而不只是发出告警的 AI 系统，可能切实改变开源安全的成本结构。如果补丁质量经得起检验，这为 AI 厂商如何回馈其自身产品所依赖的软件供应链提供了一个范例。 该服务采取自愿加入模式并进行周期性扫描，而非一次性审计，这意味着项目需要主动选择参与，才能获得报告和推荐的修复补丁。Anthropic 在这份更新中将 21,337 这个数字定位为早期结果，并同时讨论了补丁的准确性与质量，承认数量本身并不能保证修复正确或被维护者采纳。

google\_news · The Next Web · 12月25日 17:12

**背景**: 开源项目构成了大多数商业软件的基石，但漏洞报告和 CVE 往往因为维护者无暇分诊与修复而长期得不到解决。OpenVAS、Trivy 等传统扫描工具主要依据数据库识别已知漏洞，但通常不会自行编写修复代码。OSS Scanner 则用大语言模型分析仓库代码并提出补丁，这属于 AI 辅助漏洞检测与自动化修复这一更广泛的行业趋势的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://red.anthropic.com/oss-scanner/">OSS Scanner - red.anthropic.com</a></li>
<li><a href="https://www.anthropic.com/research/oss-scanner-dec-2026">OSS Scanner: Early results and updates \ Anthropic</a></li>
<li><a href="https://github.com/anthropics/oss-scanner">GitHub - anthropics/oss-scanner</a></li>

</ul>
</details>

**标签**: `#open-source security`, `#Anthropic`, `#vulnerability scanning`, `#AI security`, `#developer tools`

---

<a id="item-5"></a>
## [协同攻击活动借 Hugging Face 瞄准人工智能基础设施](https://news.google.com/rss/articles/CBMitAFBVV95cUxQZXpFVFYwN0gwLWo2OEYzTDk4RXFmLUV5SW84Rmw3eGJDODRJQVhzWjNUMmJPdE1TVUZ6UXE4bV9NXzdVYXA2TWRYcTRGOGUtbHAzNmxRdGRDU3VGeFZaYnFSUkxBNmFKQllSZkpSZ0lubF9qQnFxdTVZSTRIdEV4NThzcUMtWUNMRWtjaHM5QVBjZnJBV3FTNTRxTlRqLTQ1OVV2djA0c2JERWhpOHIyV05sVlU?oc=5) ⭐️ 7.0/10

SC Media 报道称，一场协同网络攻击活动正通过 Hugging Face 平台瞄准人工智能基础设施，该平台是目前使用最广的机器学习模型和数据集公共托管中心。就目前可获得的信息来看，该报道仅停留在标题层面，尚未披露具体攻击手法、受影响的代码仓库或用户数量，以及 Hugging Face 方面采取的修复措施。 Hugging Face 处于现代人工智能供应链的关键环节，因此针对它的协同攻击可能沿着依赖链波及下游的训练流水线、CI/CD 系统以及自动拉取模型的企业部署环境。这也再次说明，人工智能制品如今需要接受与传统软件包和容器镜像同等级别的审查，包括来源溯源、签名验证和安全扫描。 目前可获得的报道没有给出任何技术细节，例如恶意软件家族、受影响的命名空间，或者恶意制品是直接托管在该平台上还是通过关联依赖传播。因此在完整报道或厂商公告给出失陷指标之前，相关信息应被视为尚未证实。

google\_news · SC Media · 12月24日 22:37

**背景**: Hugging Face Hub 托管着数百万公开共享的模型、数据集和演示空间，许多机器学习工作流在训练或推理脚本中会自动从该平台下载内容。长期存在的隐忧在于，大量模型仍以 Python 的 pickle 格式序列化，而该格式在加载文件时可以执行任意代码，这也是更安全的 safetensors 格式被推广的原因。此前的研究已经在实践中记录了这一风险：2024 年一项学术研究发现该平台上存在大量可能易受攻击的代码仓库，2025 年 2 月 ReversingLabs 又发现了两款恶意模型，它们使用了其称为 nullifAI 的技术来绕过常规的 pickle 扫描器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2410.04490">[2410.04490] A Large-Scale Exploit Instrumentation Study of ... Paper page - A Large-Scale Exploit Instrumentation Study of ... A Large-Scale Exploit Instrumentation Study of AI/ML Supply ... Malicious ML models on Hugging Face Hub | PointGuard AI AI Supply Chain Security: Hugging Face Malicious ML Models Takedowns That Don’t Hold: Model Hub Re-Uploads and Agent ... Model Hub Supply Chain Attacks: Malicious Models, Tokenizer ...</a></li>
<li><a href="https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face">Malicious ML models discovered on Hugging Face platform | RL Blog</a></li>
<li><a href="https://aisbom.io/blog/safetensors-vs-pickle">Safetensors vs. Pickle: A Security Comparison | AIsbom</a></li>

</ul>
</details>

**标签**: `#AI security`, `#supply chain attack`, `#Hugging Face`, `#cybersecurity`, `#malware`

---

<a id="item-6"></a>
## [美国芯片管制或为对华 AI 竞赛争取时间](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNUGJCNFBQbEc2YXJLREJTMVpRLUxLQXJBOU5EWjlPN2RaVG9vYUxwbmp5ZTh4bk9jX3NHbDNvdk1LcnRod0VaTF9qMmVjRjM0VXhmSGNLeHBXcXY3S3hXRHNsOTd0dmh3N3F3cS1rbjRLWExvR2xmNWE1anRFc0pERWtrczZfdFlN?oc=5) ⭐️ 6.0/10

《纽约时报》一篇报道认为，美国对芯片出口的限制可能延缓中国人工智能发展，并为美国保持 AI 领先争取时间。 对先进 AI 芯片的出口管制直接影响谁能训练和部署前沿模型，因此中国获取高端加速器受限可能重塑 AI 和半导体领域的竞争格局。 目前仅提供标题和链接，没有正文、具体规则变更、日期或数据，因此仅凭该条目无法评估所报道限制措施的技术范围和新增内容。

google\_news · The New York Times · 12月25日 20:18

**背景**: 美国对先进芯片的出口管制由商务部工业与安全局（BIS）负责执行，该机构在 2022 年 10 月和 2023 年 10 月发布重大更新，限制先进 AI 芯片和半导体制造设备的出口。这些规则针对 NVIDIA 的 A100 和 H100 等高性能加速器，它们是训练和运行大型 AI 模型的核心硬件。分析人士和官员一直在讨论这种以硬件为中心的管制能在多大程度上延缓中国，因为中国企业已寻求走私、软件优化和远程访问海外算力等变通方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bis.gov/">Homepage | Bureau of Industry and Security</a></li>
<li><a href="https://cset.georgetown.edu/article/bis-2023-update-explainer/">Explainer: The Commerce Department&#x27;s October 2023 Export ...</a></li>
<li><a href="https://www.cfr.org/articles/how-china-obtained-billions-of-dollars-of-export-controlled-ai-chips-and-how-to-stop-it">How China Obtained Export-Controlled AI Chips—and How to Stop ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#export controls`, `#semiconductors`, `#US-China tech competition`, `#AI hardware`

---

<a id="item-7"></a>
## [OpenAI CEO 山姆·奥特曼主张设立美国专属人工智能监管机构](https://news.google.com/rss/articles/CBMid0FVX3lxTE9OU1h4eVZRVEVjTjI3NnQyMnkzRkxveFBHYlh4RkRmcnBhYUdyZVFBN2hMT3cwQ0pMTDdzdTJteE00T3ZmUUtFbUlLQ1Eya3g4clFoQU9vVXRpNVVZQmdrMi1peWNaMnFhSjRFZjRPcnB2U1REZkNj?oc=5) ⭐️ 6.0/10

OpenAI 首席执行官山姆·奥特曼公开呼吁设立一个专门的美国政府机构，负责对人工智能进行监管与监督。该消息由 SFG Media 报道，被视为来自业界最具影响力的高管之一的政策信号。 一位领先的人工智能公司 CEO 公开支持设立专门监管机构，标志着行业与监管关系的重要转变，并可能影响国会和联邦机构未来搭建人工智能监督体系的方式。这也表明，人工智能企业可能更倾向于面对一个统一且可预期的联邦主管机构，而不是各州各自为政的规则拼图。 该报道仅提供了标题层面的摘要，没有正文内容，因此奥特曼所提议机构的具体职能范围、组织架构或监管权限，以及它与联邦贸易委员会（FTC）、美国国家标准与技术研究院（NIST）等现有机构的关系，在现有材料中均未详细说明。提供的文本中也没有标注该表态的时间或场合。

google\_news · SFG Media · 12月25日 20:03

**背景**: OpenAI 是 GPT 系列模型和 ChatGPT 的开发者，其 CEO 已成为人工智能行业最具话语权的代表人物之一。美国目前并没有一个专责的人工智能监管机构，相关监督职能分散在联邦贸易委员会（FTC）、美国国家标准与技术研究院（NIST）以及白宫科技政策办公室等机构手中，同时各州层面的 AI 立法也在不断增加。随着人们对模型安全、透明度以及市场集中度的担忧加剧，设立专门机构的讨论日益升温，而欧盟则通过《人工智能法案》走出了一条全面立法的路径。

**标签**: `#AI policy`, `#AI regulation`, `#OpenAI`, `#AI governance`, `#tech industry news`

---

<a id="item-8"></a>
## [日本选定 Sakana AI 研发可自我进化的机器人与无人机 AI](https://news.google.com/rss/articles/CBMieEFVX3lxTE5KS0ZIXzE1cEJma2U2QTJhUjJiTmNvck1nczQ1UUhHcjNEaUxHTE5xd3NReGt1YmFjc2w2a0gtd2VDa2V2RnRQN1NLZ3h0NjNGUlBWTDE5NkNpZWRiLV93aVg1bjNhNlI5aUxfMnotR21FTUI4eDJzRA?oc=5) ⭐️ 6.0/10

据 The Next Web 报道，日本已选定总部位于东京的 AI 研究公司 Sakana AI 来开发面向机器人和无人机的可自我改进 AI 系统。这一消息表明日本政府正推动将自我进化类 AI 方法从纯软件领域延伸到机器人平台与无人机等具身智能系统。 政府出资支持面向机器人与无人机的自我改进 AI，可能加速从静态、人工调参的控制软件向能在变化环境中自我适应与自我优化的系统转变。若项目成功，将增强日本在自主系统领域的地位，并为公共部门投资进化式 AI 研究树立先例。 Sakana AI 以进化式方法著称，例如“进化模型合并”（Evolutionary Model Merge）利用进化算法寻找组合现有开源模型的最优方式，而非从头训练新模型；此外还有可自动完成科研流程的 AI Scientist 系统。目前该消息仅有标题，尚未公布面向机器人与无人机的技术范围、时间表、预算或性能指标。

google\_news · The Next Web · 12月25日 17:57

**背景**: Sakana AI 是一家总部位于东京的 AI 研究公司，其研究重点是 AI 的进化与集体智能，强调借鉴自然界的原理，而不仅仅依靠暴力扩大规模。所谓可自我改进 AI，指的是能够自行生成训练信号、自行设计实验，或迭代优化自身算法与权重的系统，这一方向前景可观但伴随风险，正受到研究与政策层面的双重关注。将此方法应用于机器人与无人机，意味着要在真实物理约束环境中解决适应性问题，而其中的失误会带来实际代价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Sakana_AI">Sakana AI - Wikipedia</a></li>
<li><a href="https://sakana.ai/evolutionary-model-merge/">Evolving New Foundation Models : Unleashing the Power of...</a></li>
<li><a href="https://research.contrary.com/company/sakana-ai">Report: Sakana AI Business Breakdown &amp; Founding Story | Contrary...</a></li>

</ul>
</details>

**标签**: `#AI`, `#robotics`, `#drones`, `#Sakana AI`, `#Japan`

---

<a id="item-9"></a>
## [主播 xQc 用 Claude 20 分钟克隆未发行独立游戏，引发开发者抗议](https://news.google.com/rss/articles/CBMivwJBVV95cUxOQU1fUUFBd2JsU0VLNnctbGlXUjVtbzRwTkFjS0R2NU1JQ2QwazI5SmFRVDJRUmdoOEtMYjVFX2NGSm9Hdm4wZ0ZtLUJkZm90TGtjOWZtdE44WjNTRzIzQjFxOURMZk9GeUNzQXBoTXBYR3pnemhBLXlIYXhYYXFKZ2NycjdsQTREWllvczVmTlVxWTBFbTZEQXlIOXJoX3ctU0NzUEZ4M1VoUGlmMVNQdmQ5UWhmRk5aYklPQ3Jwc1FWdjlmYVNGd0NPOTZMV1NLQ0dqZmx0blFxX2k1RVJmblVFRXdWa2FwNzFmS0E5Q1lqZV9uVFlCOGF4M1FzR3pBZEUtaDB1MndMWTBrRjRoSXdyS3ZVTE5CYWxFYUtvOXZwd2kzS0RYN3Q5YUtLZUcteTlfNTFhRGxXSWdOTGdB?oc=5) ⭐️ 6.0/10

知名主播 Félix「xQc」Lengyel 在直播中用 Anthropic 的 Claude 通过「氛围编程」克隆了尚未发行的独立游戏《Basement to the Sky》，据称约 20 分钟就做出了可玩版本。原开发者与发行商 CEO 公开表达不满，并担忧会有更多 AI 抄袭者盯上小型工作室——尽管 xQc 表示自己并不打算发布这款克隆游戏。 这一事件是一个具体且有高曝光度的案例，说明智能体编码工具能把数月的独立游戏开发压缩到几十分钟，也暴露出当前版权与平台规则在应对 AI 生成的山寨作品时有多么无力。依赖单一作品发行收入的独立开发者最容易受到冲击，发行商也警告称会有大量「AI 垃圾内容」涌入商店。 由于游戏玩法机制和美术风格不像代码或素材那样受到保护，即便 xQc 并未发行该克隆游戏，其在法律上仍属灰色地带；而《Basement to the Sky》尚未正式上线，这一时间点让开发者格外难受。此次抵制也呼应了本月早些时候的另一起事件：独立工作室 Rozz Games 称一个用 ChatGPT 生成的山寨品在 20 分钟内复制了他们近五年的心血，事后开发者因遭到氛围编程社群的人身攻击而宣布退出游戏开发。

google\_news · Tom&\#x27;s Hardware · 12月25日 15:33

**背景**: 「氛围编程」（vibe coding）指的是用自然语言提示大模型来开发软件，几乎不需要人工编写代码；这类工具通常是 Anthropic 的 Claude Code 之类的智能体，能够自行写文件、执行命令并反复迭代。对于简单的 2D 或网页风格游戏，智能体可以在一次会话中根据一段简短的自然语言描述生成美术素材、物理效果、关卡和菜单。这使得制作一款在外观和玩法上都仿照他人作品的游戏成本大幅降低，而平台与版权体系目前无法快速区分原创与仿制品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eurogamer.net/xqc-generative-ai-clone-basement-to-the-sky">Backlash erupts as popular streamer xQc AI - clones indie game live...</a></li>
<li><a href="https://www.youtube.com/watch?v=sk8vyc30Gx8">AI is Cloning Indie Games within 24 Hours (and flooding...) - YouTube</a></li>

</ul>
</details>

**标签**: `#AI coding`, `#copyright/IP`, `#generative AI`, `#indie games`, `#Claude`

---

<a id="item-10"></a>
## [AI 实验室把完整语音合成模型塞进 2795 字节二维码](https://news.google.com/rss/articles/CBMirwJBVV95cUxNR1IyWkZqRlpGbk1YNmNVYnQwTGJScFhLMTRaemkxTEFxeWtHMnVONDJqVG1Qd29KTVlLaUlwaFFHX2pneFdJQUpDamZ3QlVBSHltRHpPemRRbkdiWWl5eXd1cVdVLTBvVTRoX0ptT0NXSm5WdmNiS19sYndnNUp3MTZDajB0LTdRRHN1QTZNc2lYa0hYYl8ybTlhaVo5SWNxcVNjSktkaFdCX2JWR0RyZVM3QTlHNFNVc3I3ZlkyZ1pmd1FLZm9nMHpBU0h3S0oyN3VtSGpjWU5nMTBrNV9PNTlTWElUZFZZRlN2Q19CSGtzSjVndnhWVkVqcU9WSE9iVzRLR2NHOXpBdllMMGtfWl84M012TTNLNi1CR0tsSXlSVXNweGVDdGhfQVVLSjA?oc=5) ⭐️ 6.0/10

一家 AI 实验室使用约 2.5 位压缩，将一个 8,979 参数的文本转语音模型压缩到 2,795 字节，并把整个模型嵌入到一张二维码中，使其无需下载即可运行。扫描二维码即可加载该网络，二维码图像本身就成了模型的分发载体。 这展示了激进量化能将一个可运行的神经网络压缩进通常只存放网址的载体中，为没有网络、存储空间极小或无法安装应用的设备提供语音输出指出了一个方向。更广泛的意义在于其压缩技术本身，而非这个具体的语音模型。 按每个参数约 2.5 位计算，权重每个占用不到一个字节，因此整个模型能够放进一张 version-40 二维码中，该版本在最低纠错级别的字节模式下容量上限约为 2,953 字节。不过，8,979 个参数的网络比生产级文本转语音系统小几个数量级，因此这更像是对极限压缩的验证性演示，而非实用的语音引擎。

google\_news · Tom&\#x27;s Hardware · 12月25日 13:00

**背景**: 量化是一种模型压缩技术，通过降低网络权重的数值精度来减小体积，通常从 16 位浮点降到 8 位、4 位甚至更少，以小幅精度损失换取大幅降低的存储占用。二维码是一种标准的二维条码，其最大版本在最低纠错级别下可容纳略低于 3 KB 的二进制数据，这正是这个规模的模型能被印成可扫描图像的原因。典型的文本转语音系统通常依赖数千万乃至数亿参数，因此把一个模型压缩到几千字节属于极端的工程挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Quantization_%28signal_processing%29">Quantization (signal processing) - Wikipedia</a></li>
<li><a href="https://thepromptbench.com/local-models/quantization-explained-for-llms/">Quantization Explained for LLMs | The Prompt Bench</a></li>

</ul>
</details>

**标签**: `#model-compression`, `#text-to-speech`, `#quantization`, `#edge-ai`, `#tiny-models`

---