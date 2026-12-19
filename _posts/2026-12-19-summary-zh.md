---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19 23:02:47 +0000
lang: zh
report: default
---

> 从 146 条内容中筛选出 6 条重要资讯。

---

1. [OpenAI 模型 28 小时从零写出 Etched 推理内核，达到 roofline 97%](#item-1) ⭐️ 7.0/10
2. [博客园因 170 万篇 GEO 黑产软文污染 AI 搜索被罚 100 万元](#item-2) ⭐️ 7.0/10
3. [复旦大学研制可吞服&quot;面条电池&quot;，以胃液为电解质](#item-3) ⭐️ 7.0/10
4. [Anthropic 将屏蔽 Claude 用于大模型预训练研究](#item-4) ⭐️ 6.0/10
5. [Grok Build 云端智能体新增 macOS 虚拟机，支持 Xcode 构建 iOS 应用](#item-5) ⭐️ 6.0/10
6. [约 2000 万台智能手机已用上翻新内存，明年预计翻倍](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 模型 28 小时从零写出 Etched 推理内核，达到 roofline 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI 与芯片公司 Etched 公布了合作成果：在仅提供架构文档、模型此前从未见过该架构的情况下，OpenAI 的模型自主编写并优化了推理内核。模型从零写出 Kimi-K3 Gated MLA 内核，并在 28 小时内优化到 roofline 上限的 97%；在已经调优过的 Kimi-K3 上，模型用 30 小时把单芯片 prefill 吞吐提升了 14.2%，输出余弦相似度超过 0.999。 为新硅片编写内核历来需要稀缺的资深工程师投入数月时间，因此一个能够仅凭文档、无需人工干预就逼近 roofline 性能的 AI 系统，可能大幅缩短新型加速器的软件成熟周期，并改变软硬件协同设计的方式。这也说明过去被认为必须依赖人类深厚经验的性能工程（AI-for-systems）已经部分可自动化。 除 Kimi-K3 之外，模型在并发度为 1、16、256 时分别把 DeepSeek-V3.1 671B 的解码吞吐提升了 27%、49% 和 116%，并把 Kimi KDA Decode 内核在并发 8 时的性能提升了 21.25%。97% 这一数字针对的是 roofline 模型——它以硬件的峰值算力或内存带宽作为内核性能的上界，因此该结果是相对理论天花板而言，而非与某个对手实现对比。

telegram · zaihuapd · 12月19日 04:18

**背景**: Etched 是一家芯片创业公司，其 Sohu ASIC 专为运行 transformer 模型而设计，以牺牲通用性换取相对 GPU 的效率，因此其软件栈高度依赖手写内核。为新加速器做内核优化通常需要工程师深入钻研微架构，而进展往往用 roofline 模型来衡量——这是一个由峰值浮点算力和内存带宽决定的可视化性能上界。本次涉及的内核针对注意力机制的变体：多头潜在注意力（MLA）及其门控形式被近期 Kimi 与 DeepSeek 模型采用，而 Kimi Delta Attention（KDA）是 Kimi Linear 架构中的线性注意力机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/kimi-k3-architecture-notes.html">Kimi K3 Architecture Notes - Sebastian Raschka, PhD</a></li>
<li><a href="https://techcrunch.com/2024/06/25/etched-is-building-an-ai-chip-that-only-runs-transformer-models/">Etched is building an AI chip that only runs one type of... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#AI-for-systems`, `#kernel-optimization`, `#LLM-inference`, `#hardware-co-design`, `#OpenAI`

---

<a id="item-2"></a>
## [博客园因 170 万篇 GEO 黑产软文污染 AI 搜索被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

监管机构对博客园运营主体杭州语源科技有限公司开出 100 万元罚单，原因是该平台放任客户批量发布约 170 万篇付费软文与违规营销内容，日均发稿超过 4000 篇、平均每篇仅 3 元，被 GEO（生成式引擎优化）黑产团伙用于污染 AI 语料库、干扰 AI 模型输出结果并误导消费者。杭州市西湖区市场监督管理局责令其立即停止违法行为、停止付费发帖业务并立即清理相关软文。 这是一次罕见且具有判例意义的处罚：它把“AI 数据投毒”从抽象的模型安全问题，转化为内容平台需要承担的法律责任，表明监管层要求托管平台对可能进入大模型语料的內容进行治理。这对所有 UGC 社区、论坛和博客站点都是警示——批量售卖发帖能力如今可能直接招致监管处罚；同时也凸显当 SEO 式操纵迁移到生成式搜索后，AI 回答质量的脆弱性。 该处罚由杭州市西湖区市场监督管理局于 11 月 12 日作出，并于 12 月中旬被媒体披露：涉及约一年内发布的 170 万篇软文，按每篇均价 3 元计算，为博客园带来 500 多万元收入。监管要求不只是罚款，还包括强制退出付费发帖业务、清理违规软文——这一点尤为关键，因为只有删除内容才能真正阻止其被再次抓取进入 AI 语料库。

telegram · zaihuapd · 12月19日 10:32

**背景**: GEO（生成式引擎优化）相当于生成式 AI 时代的 SEO：它不再追求在搜索结果列表中排名靠前，而是通过优化内容、结构和外部信源，让大模型在生成的答案中引用和推荐某个品牌。由于模型依赖网络抓取数据和检索信源，向被搜索引擎充分收录的站点灌入大量堆砌关键词的文章，就能有效把虚假或带偏向性的说法注入 AI 助手的回答之中——这是一种规模化后极难被发现的数据投毒。博客园是中国老牌的开发者博客社区，有报道指出该公司在 2023 年曾公开请求用户捐款和购买会员，此后付费 GEO 发文业务成为其重要收入来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261219A05YQU00">博客园承接GEO黑产需求被罚100万元：170万篇软文AI投毒</a></li>
<li><a href="https://zh.wikipedia.org/wiki/%E7%94%9F%E6%88%90%E5%BC%8F%E5%BC%95%E6%93%8E%E4%BC%98%E5%8C%96">生成式引擎优化 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.liulinblog.com/13989.html">博客园GEO软文被罚100万：一年发170万篇赚500多万，AI语料投毒踩红线</a></li>

</ul>
</details>

**标签**: `#AI data poisoning`, `#GEO/SEO spam`, `#content moderation`, `#AI regulation`, `#China tech policy`

---

<a id="item-3"></a>
## [复旦大学研制可吞服&quot;面条电池&quot;，以胃液为电解质](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学研究人员研制出一种可吞服的&quot;B-noodle&quot;面条状电池，单条长 5 厘米，以胃液作为电解质，可储存 11 毫瓦时电量，约为起搏器每日所需能量的 18 倍。该电池已在啮齿动物和猪身上完成测试且未见不良反应，但受胃肠蠕动和消化液影响，仅能工作约 24 小时。 如果能在安全性和寿命上取得突破，这种依靠胃液激活的可食用电源有望让植入式和可吞服设备省去笨重的预装电池——据相关报道，整体系统体积最多可缩小 90%。这将为起搏器、神经刺激器和各类体内传感器等&quot;瞬态&quot;诊疗电子设备打开空间，使其侵入性远低于现有植入硬件。 研究团队指出的局限同样关键：电池中的锌用量接近人体可耐受摄入上限，动物实验仅持续 30 天，而植入设备通常需要工作数年至数十年，24 小时的工作时长对于长期使用而言远远不够。因此，尽管啮齿动物和猪的实验结果令人鼓舞，该电池距离人体试验仍有多年时间。

telegram · zaihuapd · 12月19日 11:44

**背景**: 生物电池（biobattery）是指利用生物或有机材料与过程发电的电源，其生物燃料电池形式依靠两个电极上的氧化还原反应产生电能。在可吞服与植入式设备领域，研究者近年来转向&quot;瞬态&quot;或生物可吸收电池，即完成任务后在体内安全溶解、无需二次手术取出的电源。相比之下，传统植入设备依赖密封的刚性电池（如锂电池），这类电源占据整机很大一部分体积，且电量耗尽后必须通过手术更换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible &quot; battery noodles &quot; used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>
<li><a href="https://en.wikipedia.org/wiki/Biobattery">Biobattery - Wikipedia</a></li>

</ul>
</details>

**标签**: `#wearable/implantable tech`, `#bioelectronics`, `#batteries`, `#research breakthrough`, `#biomedical engineering`

---

<a id="item-4"></a>
## [Anthropic 将屏蔽 Claude 用于大模型预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 6.0/10

据报道，Anthropic 计划从下一代 Opus 模型起，屏蔽 Claude 被用于大模型预训练相关研究，范围涵盖预训练数据、分词器、模型架构、优化器与扩展（scaling）。该屏蔽据称对用户可见：应用内会自动回退到早期 Claude 模型，而 API 开发者需要主动选择启用。 若消息得到确认，这将是前沿实验室首次限制自家商用模型被用于竞争对手的核心预训练研究之一，也会引发关于此类限制究竟是真正的安全防护，还是意在拖慢竞争对手的争论。它将直接影响那些使用 Claude 进行数据筛选流程、分词器实验、架构对比或扩展规律分析的机器学习研究者。 据称大部分强化学习与 GPU 内核相关工作目前不受限制，但 Anthropic 预计未来会增加限制，可能包括强化学习；非大模型的编程任务与一般机器学习工作不在限制范围内，内部研究模型也不受这些约束。信源本身只是一则简短的第二手摘要，其中模型名称令人困惑（如“Claude Fable 5.2”“Opus 5.5”），且未附 Anthropic 官方原文链接，因此在官方公告确认之前，具体版本号与生效时间仍属未经证实。

telegram · zaihuapd · 12月19日 02:45

**背景**: 大模型预训练是构建基础模型时成本最高的第一阶段，模型在海量经过筛选的语料上学习下一词元预测；其“配方”包括数据筛选、分词器设计、架构选择（如混合专家模型）、优化器，以及用于预测能力随算力和数据增长的扩展规律（scaling laws）。强化学习通常作为后训练环节出现在其后，用于强化推理能力；而 GPU 内核则是手工调优的数值计算例程，用来保证训练与推理的高效运行。由于像 Claude 这样的助手模型能够协助编写代码、综合文献和设计实验，实验室担心强大的模型会显著加速竞争对手的预训练研究，这正是该政策背后的张力所在。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.rottenwifi.com/a-comprehensive-guide-to-llm-pretraining-data-compute-systems-and-evaluation/">LLM Pretraining Explained: Data, Scaling , Architecture, and Training</a></li>
<li><a href="https://garden.azl.au/ai/other/kernels">Kernels</a></li>
<li><a href="https://arxiv.org/pdf/2607.16097">Understanding Reasoning from Pretraining to Post - Training</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#LLM pretraining`, `#API terms of service`, `#AI research restrictions`

---

<a id="item-5"></a>
## [Grok Build 云端智能体新增 macOS 虚拟机，支持 Xcode 构建 iOS 应用](https://x.com/build/status/2133990381687918854) ⭐️ 6.0/10

Grok Build 宣布其云端智能体现可启动 macOS 虚拟机（目前处于测试阶段），从而能够在 Xcode 中构建 iOS 应用、在模拟器中运行测试，并为 PR 录制演示视频。官方同时表示云端智能体现已可在所有操作系统上并行运行，演示中智能体基于 Grok 4.7 High Fast 完成了免运费结账流程的构建与验证。 长期以来，iOS 开发一直是云端编码智能体的盲区，因为 Apple 的工具链实质上需要 macOS 硬件；新增 macOS 虚拟机因此为希望让 AI 智能体端到端接管移动端构建与测试流程的团队补齐了一块重要短板。如果测试版表现稳定，Grok Build 将能在移动端流水线这一能力上与提供同类支持的 CI 服务和后台智能体竞品正面竞争。 macOS 虚拟机能力被明确标注为测试版，公告未提供基准测试数据、定价或虚拟机规格、并发上限，以及如何满足 Apple 对 macOS 虚拟化的授权要求等信息。Grok Build 另外提到，其 Linux 云端智能体中的 Android 模拟器支持依赖嵌套虚拟化来实现硬件加速。

telegram · zaihuapd · 12月19日 03:34

**背景**: 云端编码智能体是运行在远程沙箱而非开发者本地电脑上的 AI 智能体，可以自主克隆代码仓库、执行命令并发起 pull request。构建 iOS 应用需要 Apple 的集成开发环境与工具链 Xcode，而 Xcode 只能在 macOS 上运行，因此部署在 Linux 容器中的智能体无法编译或测试 iOS 代码。Bitrise 等服务和自建的 GitLab CI runner 长期通过预装 Xcode 与模拟器的 Apple silicon 机器来解决这一问题，此次更新把同样的思路引入了智能体产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grok.com/news/grok-build-adds-mac-vms">Build for any mobile platform with Cloud Agents . | Grok</a></li>
<li><a href="https://artificialanalysis.ai/articles/benchmarking-grok-4-7">Benchmarking Grok 4 . 7 | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#cloud development`, `#macOS/iOS`, `#Xcode`, `#product announcement`

---

<a id="item-6"></a>
## [约 2000 万台智能手机已用上翻新内存，明年预计翻倍](https://mp.weixin.qq.com/s/gLxtWfAOfoIlJgR5WNlJzA) ⭐️ 6.0/10

据调研机构 Counterpoint Research 的数据，2026 年全球约有 2000 万台智能手机搭载翻新或回收内存，到 2027 年这一数字预计将超过 5000 万台，约占智能手机总出货量的 5%。推动这一转变的主要原因是内存价格大幅上涨，12GB+256GB 存储组合的采购价在一年内从约 500 元攀升至 2200 元。 这是反映内存价格暴涨如何重塑硬件供应链的一个具体指标：成本压力正把对价格敏感的厂商推向灰色渠道的元器件。由于主流品牌尚未采用这类内存，这一趋势主要集中在低价、外观模仿旗舰机的非正规产品上，给消费者带来质量和安全方面的隐患。 小米集团合伙人、总裁卢伟冰指出成本上涨近 4 倍，而回收芯片的价格要低 40% 至 60%，其来源主要是废旧手机主板的拆解与翻新。需要注意的细节是：主流品牌厂商目前尚未采用此类内存，使用翻新内存的设备多为售价较低、外观模仿旗舰机型的非正规产品，其芯片型号往往无法查询，因此消费者应对价格异常低廉的机型保持警惕。

telegram · zaihuapd · 12月19日 14:51

**背景**: 过去一年 DRAM 与 NAND 闪存价格大幅飙升，原因是存储原厂把产能优先倾斜到 HBM 等高毛利的 AI 与服务器产品，挤压了面向消费电子产品的通用存储供给；中文媒体援引 TrendForce 集邦咨询的数据称，2025 年 9 月至 2026 年 1 月 DRAM 与 NAND 闪存现货价格累计上涨超过 300%。所谓翻新（回收）内存，指从报废设备的电路板上拆解下来、经清洗、重新打标或重新测试后再出售的芯片，价格通常大幅低于新品。这类芯片没有 X 射线检测或开盖测试等专业手段几乎无法辨别真伪，其可靠性与使用寿命也无法像原厂全新芯片那样得到保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261214A0EBGI00">CounterPoint 预计明年超 5000 万部智能手机将采用翻新回收内存_腾讯...</a></li>
<li><a href="https://post.smzdm.com/p/aomvgr0m/">NAND 还要再 涨 20%，双11... | 什么值得买</a></li>
<li><a href="https://m.anytesting.com/news/1967622.html">存储芯片翻新识别与质量鉴别方法_检测资讯_嘉峪检测网</a></li>

</ul>
</details>

**标签**: `#memory`, `#smartphones`, `#supply-chain`, `#hardware`, `#recycling`

---