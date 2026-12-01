---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01 23:04:09 +0000
lang: zh
report: default
---

> 从 184 条内容中筛选出 6 条重要资讯。

---

1. [DeepSeek 开源面向华为昇腾的 DeepInfer 生产级推理代码](#item-1) ⭐️ 8.0/10
2. [黄仁勋在美国国会听证中为婚外情道歉](#item-2) ⭐️ 8.0/10
3. [马来西亚要求美国提供英伟达 AI 芯片买家名单以协助出口管制](#item-3) ⭐️ 7.0/10
4. [Nscale 与腾讯、字节跳动签署 30 亿美元算力租约](#item-4) ⭐️ 7.0/10
5. [牛津 2026 年度词汇揭晓：“slopaganda”使用频率暴涨 1300%](#item-5) ⭐️ 6.0/10
6. [英伟达发布 Kyber Galaxy 太空数据中心，与 SpaceX 联合设计](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [DeepSeek 开源面向华为昇腾的 DeepInfer 生产级推理代码](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 8.0/10

DeepSeek 将其内部大规模推理框架 DeepInfer 全面开源，并同步公开了面向华为昇腾平台的生产级优化代码，覆盖核心算子、通信与内存管理、推理流程以及任务调度。官方表示，该系统已在生产环境中承接 DeepSeek V4.1 Flash 的大规模线上用户流量。 开源一套经过真实生产验证的昇腾推理栈，相当于为国产 AI 硬件生态提供了可参考的落地实现，而不只是跑分演示。这也说明 DeepSeek 在非英伟达芯片上的服务成本与时延已具备竞争力，对正在评估用昇腾替代英伟达 GPU 的团队具有直接参考价值。 在昇腾 950DT-PC16 UBL128 机型上，模型线上平均输入长度为 98K Tokens，DeepSeek 给出的 P50 首字时延为 277 ms，单流输出速度为 138 Tokens/s，按闲时价格折算单卡每小时收入约 118 元。该框架支持分布式推理、推测解码、SWA Bounded Replay 与结构化输出等能力，并同时兼容英伟达与华为昇腾平台。

telegram · zaihuapd · 12月1日 12:34

**背景**: 华为昇腾是国产 AI 加速器产品线，其软件栈成熟度长期落后于英伟达的 CUDA，这也是大模型难以在昇腾上高效运行的主要障碍。DeepInfer 是 DeepSeek 内部自用的推理服务框架；像 DeepSeek V4.1 Flash 这类长上下文、稀疏混合专家（MoE）模型，既要承受巨大的 KV Cache 显存压力，又有繁重的芯片间通信开销，服务难度很高。首字时延（TTFT）和单流输出吞吐是衡量此类模型能否真正投入生产的两项核心指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/314.htm">国产算力换挡提速：DeepSeek...</a></li>
<li><a href="https://www.iheima.com/article-403218.html">DeepSeek 开源 推 理 框 架 DeepInfer ，披露单卡每小时收入约254...</a></li>
<li><a href="https://www.guancha.cn/CaiJing/2026_10_20_905121.shtml">DeepSeek 宣布：将内部 推 理 框 架 DeepInfer 全面开源</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#Huawei Ascend`, `#LLM inference`, `#open source`, `#AI infrastructure`

---

<a id="item-2"></a>
## [黄仁勋在美国国会听证中为婚外情道歉](https://www.politico.com/f/?id=000001a2-31e1-dd77-a5eb-f1e545860000) ⭐️ 8.0/10

英伟达 CEO 黄仁勋在美国国会听证会的开场陈述中承认，他与新加坡云服务商 Megaspeed 前高管 Alice Huang 存在婚外情，称这是其私生活中的“严重错误”，并向家人和同事道歉。在同一份陈述中，他否认自己认为对方是中国情报人员或间谍，表示从未收到美国政府关于她的防御性情报简报，也不认为自己曾向她提供敏感或机密信息，且据他所知 Megaspeed 未向中国转运芯片。 这场听证使全球市值最高的芯片公司掌门人的个人操守及其对华合规记录直接置于国会审查之下，而此时华盛顿正在收紧先进 AI 加速器的出口规则。议员们如何对待黄仁勋的陈述，可能影响英伟达中国业务所处的政治环境，以及更广泛的出口管制立法走向。 黄仁勋表示自己从未收到关于 Alice Huang 的所谓防御性情报简报，并且据他所知 Megaspeed 没有向中国转运芯片——这些说法与美方正对该公司展开的调查存在张力。陈述还阐述了政策主张：美国应通过让全球基于美国技术建设 AI 基础设施来取胜；限制美国供应商可能像 5G 那样让华为获得受保护的国内市场；开源模型对美国保持 AI 领导地位至关重要。由于该消息源自 Telegram 频道，听证会具体细节仍需以一手信源核实。

telegram · zaihuapd · 12月1日 15:53

**背景**: Megaspeed 是一家总部位于新加坡的云与算力服务商，美方正调查其涉嫌将英伟达 AI 芯片走私至中国的指控，该公司对此予以否认；Epoch AI 援引的彭博调查报道指出，其马来西亚数据中心所持有的芯片数量似乎远少于其进口量。美国出口管制限制先进 AI 加速器的出口、再出口与境内转移，因此“转运”（diversion）与经第三国中转成为执法关注的核心。依据这些规则，英伟达必须审查客户，并对遵守美国国家安全与出口管制法律负有法律责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dw.com/en/megaspeed-and-the-battle-to-go-high-end-nvidia-chips-into-china/a-79909129">Megaspeed : Nvidia partner at the center of the spy affair</a></li>
<li><a href="https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/">Huang defends China chip strategy, denies national... | TechCrunch</a></li>
<li><a href="https://epoch.ai/publications/chip-smuggling">Diversion and resale: estimating compute smuggling to China | Epoch AI</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#AI chips`, `#export controls`, `#congressional testimony`, `#Jensen Huang`

---

<a id="item-3"></a>
## [马来西亚要求美国提供英伟达 AI 芯片买家名单以协助出口管制](https://www.bloomberg.com/news/articles/2026-12-01/malaysia-asks-us-for-nvidia-chip-buyer-list-to-aid-enforcement) ⭐️ 7.0/10

马来西亚投资、贸易与工业部长佐哈里·阿卜杜勒·加尼周二在议会表示，马来西亚政府已要求美国提供进口英伟达 AI 芯片的公司名单，并称本国缺乏执行华盛顿收紧后的先进技术出口限制所需的基本信息。他表示，政府和海关需要英伟达数据中心客户的信息，以便在公共登记册中建立记录，并监控相关设备此后是否被转运到其他地方。 马来西亚是 AI 服务器的重要组装与物流枢纽，因此该国在买家层面的透明度会直接影响英伟达最昂贵的 GPU 在东南亚的流向。这一请求表明出口管制正从国家层面的许可审批，转向对第三国货物和最终用户的逐笔追踪，这可能加重马来西亚组装厂商及其客户的合规负担与法律风险。 这一请求针对的是英伟达的数据中心客户，而非消费级显卡；马来西亚将其定位为弥补本国执法能力的缺口，而不是建立新的许可制度。目前没有公开迹象显示华盛顿已同意分享该名单，而此类客户数据对英伟达及其买家而言都具有商业敏感性。

telegram · zaihuapd · 12月1日 08:41

**背景**: 自 2022 年 10 月起，美国商务部工业与安全局（BIS）对先进计算集成电路实施出口管制，并于 2025 年 5 月发布行业指引，帮助企业识别和防范此类芯片的非法转运与转移。马来西亚是全球半导体封装、测试和 AI 服务器组装的关键节点，因此成为高端 GPU 在美国、中国及其他市场之间流动的天然检查点。东南亚既是芯片制造枢纽，也是公认的转运风险地区，这促使监管机构要求追踪芯片的所有权与最终用途，而不仅仅是目的地国家。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bis.gov/media/documents/si-counter-diversion-industry-guidance-may-13-2025.pdf">4. Industry Guidance to Prevent Diversion of Advanced ...</a></li>
<li><a href="https://economy.ac/review/2026/06/202606289435">China Transshipment and the Southeast Asian Weak Link in Chip ...</a></li>
<li><a href="https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/">Huang defends China chip strategy, denies national... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#export controls`, `#Nvidia`, `#Malaysia`, `#supply chain`

---

<a id="item-4"></a>
## [Nscale 与腾讯、字节跳动签署 30 亿美元算力租约](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 7.0/10

英国 GPU 云服务商 Nscale 与腾讯、字节跳动签署了未公开条款的租约，容量至少 30MW，英国《金融时报》估算交易价值约 30 亿美元。其中腾讯在其印尼站点获得 6000 张英伟达 GB300，占该站点初期 24MW 容量的一半，预计 2027 年初交付；字节跳动则是 Nscale 冰岛和挪威站点的客户。 这批交易是首批落入美国新许可制度审查范围的中国大型 AI 算力采购之一，该制度针对的是从第三国向中国客户出租先进芯片的行为，实际上把出口管制从硬件出货延伸到了远程算力供给。如果许可证获批，这一先例将允许中国超大规模云厂商继续在海外用英伟达硬件训练前沿模型；若被拒，则会进一步把它们推向国产加速器。 GB300 是英伟达 Blackwell Ultra 世代的 Grace-Blackwell 芯片，单卡配备 288GB HBM3e 显存、功耗约 1400W 并需要液冷散热，仅印尼站点这一笔分配就对应数十亿美元的硬件。这些租约目前正接受美国方面审查，而价格、期限以及容量是否可扩展等条款均未披露。

telegram · zaihuapd · 12月1日 09:18

**背景**: Nscale 属于所谓“新云”（neoclouds）阵营，即类似 CoreWeave、专门出租 GPU 算力而非提供通用云服务的 AI 基础设施公司；该公司 2024 年从一家加密货币挖矿企业分拆而来，此前还与微软、Anthropic 签下过大单。11 月 16 日，美国商务部工业与安全局（BIS）发布了关于管控先进半导体远程访问的临时最终规则，首次要求第三国数据中心向中国客户出租先进 AI 芯片算力时申请许可证。该规则于 11 月 19 日生效，标志着出口管制的重心从芯片的物理流向转向谁能远程使用这些算力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eet-china.com/news/202611171218.html">美国商务部发布先进AI芯片出口管制新规：东南亚五国纳入许可清单，中...</a></li>
<li><a href="https://news.qq.com/rain/a/20261118A0EBT300">不止芯片！美国把算力租赁也纳入监管，行业怎么办？_腾讯新闻</a></li>
<li><a href="https://www.nvidia.com/en-gb/data-center/gb300-nvl72/">NVIDIA GB300 NVL72</a></li>

</ul>
</details>

**标签**: `#AI算力`, `#出口管制`, `#Nscale`, `#腾讯`, `#字节跳动`

---

<a id="item-5"></a>
## [牛津 2026 年度词汇揭晓：“slopaganda”使用频率暴涨 1300%](https://corp.oup.com/news/slopaganda-is-the-oxford-word-of-the-year-2026/) ⭐️ 6.0/10

牛津大学出版社宣布“slopaganda”当选 2026 年度词汇，并将其定义为“借助生成式人工智能制作、并在网上尤其是社交媒体上广泛传播的低质量宣传”。牛津表示，该词的相对使用频率较上一年增长了 1300%，击败了同样入围的 doomerism、microdrama 和 post-literate。 这一选择表明，对 AI 生成操纵内容的担忧已从科技圈进入主流公共语言，让平台、监管机构和新闻编辑室有了一个统一的词来描述这一现象。把这类内容称为“slop”（低质填充物）而非精准投放的虚假信息，也把关注点转向其工业化、低成本、大批量的生产模式。 “slopaganda”由“slop”（指 AI 批量生成的低成本、低质量网络内容）与“propaganda”（宣传）拼合而成，研究者认为它具有参与式和分布式特征，而不只是数量上的现象。这个词其实并不全新：据称早在 1925 年《The Pathfinder》杂志的目录中就曾以“轻浮、煽情写作”的含义出现过，2025 年又由蒂尔堡大学的 Michał Klincewicz 等学者重新带火。

telegram · zaihuapd · 12月1日 06:01

**背景**: 牛津大学出版社出版《牛津英语词典》，每年都会选出一个旨在反映过去十二个月社会情绪与关注焦点的年度词汇。“slop”本身是 2020 年代的网络俚语，指用生成式 AI 批量产出的数字内容，通常被认为缺乏投入、质量低劣或毫无意义，多为赚取广告收入或欺骗他人而高频生产——韦氏词典和美国方言学会都把“slop”选为 2025 年度词汇。而“propaganda”（宣传）指为推广某种政治主张或立场而传播的信息，常伴随对事实的扭曲或省略。两者结合，指的是不靠精心设计的话术、而靠廉价自动化内容在社交媒体信息流中大量刷屏来施加影响的行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://corp.oup.com/news/slopaganda-is-the-oxford-word-of-the-year-2026/">Slopaganda is the Oxford Word of the Year 2026 - Oxford University...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Slopaganda">Slopaganda</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop</a></li>

</ul>
</details>

**标签**: `#AI-generated content`, `#misinformation`, `#social media`, `#linguistics`, `#propaganda`

---

<a id="item-6"></a>
## [英伟达发布 Kyber Galaxy 太空数据中心，与 SpaceX 联合设计](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 6.0/10

英伟达在华盛顿 GTC 大会上发布“NVIDIA Space Computing”太空计算平台，其核心是与 SpaceX 联合设计的 Kyber Galaxy 系统——它是 Vera Rubin NVL72 机架的太空版本，体积约为地面版本的三分之一。该系统计划于明年搭载 SpaceX 的太阳能卫星进入近地轨道，用于处理卫星观测数据，同时承接来自地面的 AI 推理任务。 这是主流数据中心厂商首次将机架级 AI 基础设施产品化并推向轨道，可能让部分 AI 算力扩张从受土地和电力制约的地面数据中心转向太空。若计划落地，卫星运营商将能在轨完成推理而无需下传原始影像，从而影响云服务商、对地观测企业以及整个 AI 基础设施供应链。 Kyber Galaxy 将 72 颗 Rubin GPU 与 36 颗 Vera CPU（与 Vera Rubin NVL72 相同的 NVLink 互连机架级架构）集成到体积约为地面版本三分之一的机箱中，但英伟达尚未公布功耗、散热方式、抗辐射设计、单星算力、除“明年”之外的时间表以及成本。英伟达将目标负载定位在灾害响应与气候监测等场景——在这些场景中，在轨的低延迟推理优于把原始数据回传地面。

telegram · zaihuapd · 12月1日 13:46

**背景**: Vera Rubin NVL72 是英伟达的旗舰机架级 AI 超级计算机，通过第六代 NVLink 将 72 颗 Rubin GPU 和 36 颗 Vera CPU 连接成一个共享内存的整机系统；英伟达称其每百万 token 的推理成本仅为 Blackwell 的十分之一。而“Kyber”正是英伟达用于这类系统的机架架构名称。在太空一侧，SpaceX 已向美国联邦通信委员会（FCC）申请发射大规模太阳能轨道 AI 数据中心星座，并展示了 AI1 卫星设计方案，因此此次合作是 SpaceX 既有计划的延伸，而非从零开始。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html">Nvidia Kyber Galaxy space AI system to launch with SpaceX</a></li>
<li><a href="https://datacentremagazine.com/news/spacex-codesigns-nvidia-kyber-galaxy-orbital-data-centre">SpaceX Codesigns NVIDIA&#x27;s Kyber Galaxy Orbital Data Centre</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/">Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#SpaceX`, `#space computing`, `#AI infrastructure`, `#data centers`

---