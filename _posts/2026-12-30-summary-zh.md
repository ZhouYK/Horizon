---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30 23:03:38 +0000
lang: zh
report: default
---

> 从 177 条内容中筛选出 12 条重要资讯。

---

1. [潜伏 26 年的 glibc 漏洞：改个语言设置即可拿到 root](#item-1) ⭐️ 8.0/10
2. [阿里发布 Qwen-Audio-4 系列语音模型，TTS 拿下两项全球第一](#item-2) ⭐️ 7.0/10
3. [甲骨文拟向博通借款 157 亿美元购买 OpenAI Jalapeño 芯片并回租给 OpenAI](#item-3) ⭐️ 7.0/10
4. [Qwen 发布 Qwen-Image-3.5 图像生成与多轮编辑模型](#item-4) ⭐️ 7.0/10
5. [小米发布 Xiaomi-Robotics-2 具身模型，可连续作业 20 小时](#item-5) ⭐️ 7.0/10
6. [中国首个 L2 组合驾驶辅助强制性国标将于 2027 年 1 月 1 日实施](#item-6) ⭐️ 7.0/10
7. [希腊 1 月 1 日起禁止 15 岁以下儿童使用社交媒体，为欧盟首例](#item-7) ⭐️ 7.0/10
8. [SpaceX 工程师被指用 Anthropic 模型训练 Grok，访问权限遭切断](#item-8) ⭐️ 7.0/10
9. [Reddit 用户称 Claude 桌面版仍内置两款 Anthropic 指纹识别服务](#item-9) ⭐️ 6.0/10
10. [淘宝闪购、美团因强制商户参与促销各被罚 200 万元](#item-10) ⭐️ 6.0/10
11. [Seedance 年化收入回落，字节计划春节前后推出 Seedance 3.0](#item-11) ⭐️ 6.0/10
12. [谷歌应用代码暗示 Gemini Live 或将实时操控安卓应用](#item-12) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [潜伏 26 年的 glibc 漏洞：改个语言设置即可拿到 root](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 8.0/10

Wakefield 的安全研究人员披露了编号为 CVE-2026-136270 的 glibc 漏洞，该漏洞已潜伏 26 年：在 UTF-7 区域设置下解析非法选项时产生的报错信息，可被用来以 root 权限写入内存。该漏洞由其 AI 智能体在测试德语报错信息时发现，并已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现出 root 权限，补丁于 12 月 8 日提交。 glibc 是几乎所有主流 Linux 发行版都依赖的 C 标准库，因此一个只需普通 shell 权限、无需密码即可利用的本地提权漏洞，会影响数量庞大的服务器、桌面和容器部署。此次披露还展示了漏洞研究的新范式：由自主 AI 智能体去模糊测试诸如本地化报错信息这类被忽视的代码路径，据称生成利用程序的成本只有几分钱。 根据 Wakefield 的研究说明，一个标记显示翻译后的报错信息越过了译文末尾、延伸到攻击者可控的字节，随后 getopt 又把该翻译字符串作为格式化字符串参数传给 fprintf。相关分析还提到 2020 年引入的空字符终止相关改动，以及环境变量处理问题——2000 年前后为 setuid 程序准备的环境变量剥离清单包含了 NLSPATH 和 RES\_OPTIONS，却漏掉了 OUTPUT\_CHARSET。目前多数系统仍未修复，未更新的用户应立即打补丁。

telegram · zaihuapd · 12月30日 05:37

**背景**: glibc（GNU C 库）为 Linux 系统提供 printf、getopt 和区域设置处理等核心例程，而许多特权程序带有 setuid 位，使 su、passwd 这类普通命令能以 root 身份运行。区域设置通过 LC\_ALL、OUTPUT\_CHARSET 等环境变量传入，因此与 locale 相关的 glibc 代码格外敏感——它会在 setuid 进程中处理受攻击者影响的输入。UTF-7 是一种已经过时的 7 位编码，用 Base64 表示非 ASCII 字符，长期被认为存在安全风险。在 setuid 程序获取 root 权限之前，glibc 会先执行区域设置与消息翻译代码，因此精心构造的 locale 下的报错信息就可能成为攻击面；2023 年名为 Looney Tunables 的 glibc 漏洞（CVE-2023-4911，通过 GLIBC\_TUNABLES 环境变量触发）就是类似的本地提权案例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#ai-agents`

---

<a id="item-2"></a>
## [阿里发布 Qwen-Audio-4 系列语音模型，TTS 拿下两项全球第一](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴于 12 月 30 日发布全新一代语音模型 Qwen-Audio-4 系列，包含实时交互（Live）、语音合成（TTS）和语音识别（ASR）三款专项模型，部分后训练在自研平头哥真武 810 芯片上完成。官方称其 TTS 模型在 Artificial Analysis 榜单上拿下语音合成与声音复刻两项全球第一，三款模型已通过千问 AI 平台提供 API，Live 每分钟低至 0.18 元。 在 Artificial Analysis 这类独立评测榜单上拿下头名，同时覆盖 138 种语言和 24 种中文方言，使阿里的语音技术栈在快速增长的语音智能体市场中，直接对标 Google、OpenAI 以及专注语音的厂商。部分后训练使用自研真武芯片完成，也显示出阿里在模型研发流程中降低对外部加速器依赖的意图。 阿里公布该 TTS 模型的中文错误率为 2.16%，并支持音色与说话风格解耦以及面向声音复刻的多种复刻模式。根据阿里云文档，复刻音色在创建时即与 target\_model 绑定，无法跨模型复用，这对需要多模型组合的开发者来说是一个实际限制。

telegram · zaihuapd · 12月30日 07:04

**背景**: Artificial Analysis 是一个独立评测网站，从质量、价格和延迟等维度对比 AI 模型与 API 服务商，其语音榜单在语音 AI 领域常被视为较为中立的参考。真武 810 来自阿里旗下平头哥半导体，型号为 810E 的版本已于 2026 年初公开亮相，配备 96GB HBM2e 显存，并在阿里云上完成了多个万卡集群部署。Qwen-Audio 是阿里的语音模型系列，其 TTS 能力通过阿里云百炼（千问 AI 平台）对外商业化提供。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.aliyun.com/zh/model-studio/qwen-audio-4-tts">qwen-audio-4-tts 模型信息-大模型服务平台百炼 (Model Studio)-阿里...</a></li>
<li><a href="https://news.qq.com/rain/a/20260129A03LY900">刚刚，阿里AI芯片“真武810E”来了！已实现多个万卡集群部署</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#speech-models`, `#TTS`, `#ASR`, `#Alibaba`, `#Qwen`, `#model-release`

---

<a id="item-3"></a>
## [甲骨文拟向博通借款 157 亿美元购买 OpenAI Jalapeño 芯片并回租给 OpenAI](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士消息，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的定制 Jalapeño 芯片，并可将其回租给 OpenAI。两家公司在监管文件中披露的条款相互吻合，但均未点名交易对手或具体芯片型号。 这是本轮 AI 基建中已披露的规模最大的供应商融资安排之一，表明芯片供应商与基础设施运营商实际上正在为客户的硬件采购提供资金。这也会进一步加深 OpenAI、博通与甲骨文之间的相互绑定，引发人们对 AI 基础设施支出中“循环融资”和集中度风险的关注。 具体条款尚未公开，报道仅依赖匿名消息源，甲骨文与博通所引用的监管文件中也没有点名 OpenAI 或该芯片。至多 157 亿美元的借款将专门用于采购 Jalapeño——OpenAI 首款定制推理 ASIC，也就是说芯片由甲骨文出资购买，最终服务于 OpenAI 自身的推理负载。

telegram · zaihuapd · 12月30日 07:31

**背景**: Jalapeño 是 OpenAI 首款自研 AI 芯片，是一款专注于推理的 ASIC，由 OpenAI 与博通合作开发并于 2026 年中发布；OpenAI 称其相比所测试的替代硬件在响应速度和单位功耗性能上都有显著提升。甲骨文是大型云与数据中心运营商，已成为 OpenAI 最重要的算力合作方之一。向芯片供应商借钱购买该供应商自己的产品、再回租给最终用户，这种模式与互联网泡沫时期盛行的“供应商融资”颇为相似，而它如今又成为 2020 年代中期 AI 基建热潮的标志性特征——芯片厂商和云服务商通过提供资金、担保和采购承诺支持购买其硬件的公司。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/jalapeno-first-results/">Jalapeño ’s first results show industry-leading speed and... | OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/2020s_AI_infrastructure_financing">2020s AI infrastructure financing - Wikipedia</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/custom-ai-asics-examined-from-broadcom-to-mtia">The custom AI ASIC state of play (May 2026) — Broadcom deals...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#OpenAI`, `#Oracle`, `#Broadcom`, `#custom chips`, `#vendor financing`

---

<a id="item-4"></a>
## [Qwen 发布 Qwen-Image-3.5 图像生成与多轮编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，统一支持文生图、图生图和多轮编辑工作流。官方宣称该模型经过 100 轮以上编辑仍能保持像素级一致，最多可参考 10 张图片，原生输出 RGBA 透明图像并支持数十种语言文本渲染，定价为输入每张 0.008 美元、输出 1K 每张 0.012 美元、2K 每张 0.024 美元。 多轮编辑中的一致性和原生透明通道输出，是图像编辑产品落地时最实际的两个瓶颈，一个模型同时解决这两点可以省去大量后处理拼装的工程代码。同时，其透明且低廉的按图计费方式，也会对中国和海外厂商的图像生成与编辑产品形成直接的价格压力。 关于一致性、参考图数量和多语言渲染的说法目前来自官方宣传而非已发布的技术报告，文档还显示模型除文本与图像输入外支持负向提示词（Negative Prompt）。输入价格对 1K 与 2K 图片相同，但 2K 输出价格翻倍，模型通过阿里云百炼（Model Studio）与 QwenCloud 提供。

telegram · zaihuapd · 12月30日 09:56

**背景**: 多轮图像编辑指把图片和指令反复送回模型进行修图、换物、换风格，而常见的失败模式是“漂移”：经过若干轮后，未被编辑的区域会发生偏移、画质退化或主体身份丢失。RGBA 输出指图像每个像素都带 Alpha 透明通道，因此贴纸、图标、商品抠图所需的透明效果可由模型原生生成，而不必事后用抠图算法近似。Qwen 是阿里巴巴的模型家族，Qwen-Image-3.5 是在前代 Qwen-Image 基础上升级而来，官方称其推理更快、视觉一致性更好，并通过阿里云的托管模型平台对外提供。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://theresanaiforthat.com/model/qwen-image-3-5/">Qwen Image 3 . 5 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**标签**: `#image-generation`, `#Qwen`, `#multimodal-models`, `#image-editing`, `#model-release`

---

<a id="item-5"></a>
## [小米发布 Xiaomi-Robotics-2 具身模型，可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布通用机器人基础模型 Xiaomi-Robotics-2，号称是国内首个面向真实场景“开箱即用”的具身模型，在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。在小米汽车工厂的拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱；小米还计划开源该模型并提供 API 服务。 一家大型消费科技公司不仅给出真实工厂产线上的运行数据，还承诺开源模型并提供 API，这对目前主要由初创公司和研究机构推动的具身智能赛道是重要的产业背书。若开源落地，将显著降低机器人开发商和制造业企业把通用视觉-语言-动作策略适配到自有工位的门槛。 小米称该模型在未见环境中仅依靠自然语言指令和单一套权重即可完成 200 多项开放任务，覆盖可变形物体、铰链开合和工具使用，而 48 项评测则涵盖物体移动、对齐、位姿调整与铰接机构操作。小米还表示仅用五分之一微调数据即可达到上一代全量数据训练的水平；上述数据均为企业自报，尚无第三方独立验证。

telegram · zaihuapd · 12月30日 11:40

**背景**: 这里的“具身智能”指的是视觉-语言-动作（VLA）模型：以相机图像加上文字或语音指令作为输入，直接输出机器人动作，让同一套策略在不同任务间泛化，而不再为每个动作单独写代码。难点在于让这类模型走出实验室——真实产线要处理可变形物体、料箱和门这类铰接结构，还要撑过长时间不间断的班次，微小误差会不断累积。“零样本”或开箱即用的泛化能力，即无需针对具体任务微调就能完成未见任务，正是当前该领域的竞争焦点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000738077_L3XLYV2W8IZLUD6PSG4UG">科技1分鐘： VLA （ Vision Language Action ） | DIGITIMES 科技網</a></li>
<li><a href="https://finance.sina.com.cn/cj/2025-02-27/doc-inemwpwv3536617.shtml">自动驾驶新风向： VLA （ Vision - Language - Action ） 模 型 是 如何崛起的？</a></li>
<li><a href="https://www.qbitai.com/2026/12/514914.html">登顶Robocurve 具 身 模 型 实 测榜，来自破壳机器人的Poke-Aurora | 量子位</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#foundation-models`, `#xiaomi`, `#open-source`, `#VLA`

---

<a id="item-6"></a>
## [中国首个 L2 组合驾驶辅助强制性国标将于 2027 年 1 月 1 日实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准自 2027 年 1 月 1 日起实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，按功能分为基础单车道、基础多车道、领航驾驶辅助三类。 这意味着在全球最大的汽车市场上，所有销售 L2 辅助驾驶功能的整车企业首次面对具有约束力的安全要求，而非自愿性指南，将显著提高驾驶员监控、人机交互和数据记录的工程门槛。标准还厘清了驾驶员与系统之间的责任边界，对事故责任认定具有直接影响，并可能为其他监管机构提供范本。 标准对驾驶员状态监测（DMS）与人机交互（HMI）提出了明确要求，界定了驾驶员与系统的责任边界，试验场景纳入了施工区域识别与响应、环岛通行等国内典型道路场景，并规定了数据记录要求。该标准以国家标准公告 2026 年第 28 号发布，2027 年 1 月的实施日期为企业留出了合规过渡期。

telegram · zaihuapd · 12月30日 13:38

**背景**: L2 级组合驾驶辅助是指车辆可在特定条件下同时控制转向和车速，但驾驶员必须全程监督并随时准备接管；领航驾驶辅助（NOA）是其中更高级的形态，可完成变道和路径导航。在这项标准之前，我国主要依靠推荐性标准和厂商自我声明来管理这类功能，而对驾驶员状态监测系统（DMS）和自动驾驶数据记录系统（DSSAD）的详细要求分散在 GB 44497-2024 等单独文件之中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国家标准| GB 47955 - 2026</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2062548880110122983">篇一（★）GB 47955-2026 对 L2 组合驾驶辅助的数据记录要求，车企怎么...</a></li>

</ul>
</details>

**标签**: `#autonomous-driving`, `#regulation`, `#ADAS`, `#China`, `#automotive-safety`

---

<a id="item-7"></a>
## [希腊 1 月 1 日起禁止 15 岁以下儿童使用社交媒体，为欧盟首例](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 7.0/10

希腊自 1 月 1 日起正式执行全国性的 15 岁以下儿童社交媒体禁令，成为欧盟首个实施此类禁令的成员国。该法律于 10 月通过，涵盖 Facebook、Instagram、TikTok 和 LinkedIn，而 YouTube 与 Snapchat 仅对其社交功能施加部分限制。 作为欧盟内部首个针对 15 岁以下人群的全国性社交媒体禁令，该法律树立了监管先例，其他成员国可能效仿，同时也迫使各大平台大规模构建基于出生年份的年龄门槛与账号停用机制。这使年龄验证与儿童安全合规成为在欧洲运营的每家大型平台工程路线图上的必答题。 法律规定以出生年份划线：2012 年出生者仍可使用账号，而 2013 年出生者须等到 2028 年 1 月 1 日。Meta 与 TikTok 已承诺停用未成年账号，不合规的平台最高将面临全球年销售额 6% 的罚款。

telegram · zaihuapd · 12月30日 15:23

**背景**: 多个国家已开始限制未成年人使用社交媒体，但执行的关键在于年龄保证（age assurance）——即在不收集过多个人数据的前提下确认用户年龄；相关研究指出这在技术上可行，却伴随隐私与准确性风险。在欧盟层面，《数字服务法》（DSA）本就要求平台保护未成年人在线安全，欧盟委员会也在与成员国合作开发用户友好且保护隐私的年龄验证方案。希腊此举更进一步，采用的是设定固定年龄上限的一刀切禁令，而非依赖平台逐项进行风险评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/legal/litigation/greece-passes-social-media-ban-children-under-15-2026-10-23/">Greece passes social media ban for children under 15 | Reuters</a></li>
<li><a href="https://apnews.com/article/greece-social-media-ban-kids-teens-09d77cffc61021a46990db45742bf9c9">Greece bans social media for kids under 15 starting Jan. 1 ...</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/eu-age-verification">The EU approach to age verification | Shaping Europe’s ...</a></li>

</ul>
</details>

**标签**: `#social-media-regulation`, `#age-verification`, `#eu-policy`, `#platform-compliance`, `#child-safety`

---

<a id="item-8"></a>
## [SpaceX 工程师被指用 Anthropic 模型训练 Grok，访问权限遭切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据知情人士透露，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人，Anthropic 高管得知后向 SpaceX 提出异议。随后 SpaceX 立即切断员工对 Anthropic 模型的访问，并叫停涉及数百名员工训练 Grok 的项目，特斯拉工程师的访问也在同期被切断。 这起纠纷为 AI API 使用条款的执行提供了一个相当具体的判例：一家前沿实验室因涉嫌竞品用其模型输出训练对手模型，而切断了对知名客户的访问。它也凸显了马斯克体系内部的深层张力——xAI 与 Anthropic 直接竞争，而马斯克旗下其他公司此前却在依赖 Claude。 据报道，在切断访问几天后，特斯拉恢复了访问权限，部分 SpaceX 工程师也获恢复，但参与 Grok 训练的人员被永久切断访问。指控所指的具体技术手法、涉及的数据规模以及独立佐证目前均未披露。

telegram · zaihuapd · 12月30日 15:59

**背景**: Anthropic 的商业服务条款限制将 Claude 的输出用于训练竞争性 AI 模型，这是前沿实验室中的常见条款，目的是防止竞争对手低成本地复制模型能力。此类做法属于“模型蒸馏”，即利用更强的教师模型的输出来合成训练数据，用以训练更小或竞争性的学生模型；而蒸馏其他厂商模型在业内长期处于灰色地带。Anthropic 近期也在收紧其政策，宣布下一代 Claude Opus 模型将拒绝协助外部用户进行大语言模型预训练研究，但公司内部研究不受限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/legal">Legal Center \ Anthropic</a></li>
<li><a href="https://news.qq.com/rain/a/20261220A07RA900">“是时候抛弃Claude了！”Anthropic“对外封禁预训练，只供内部”引众怒</a></li>
<li><a href="https://notes.kamacoder.com/llm/intro/model_distillation.html">大模型蒸馏到底是什么？硬蒸、软蒸、蒸馏其他厂商模型，一篇讲明白 | ...</a></li>

</ul>
</details>

**标签**: `#AI industry news`, `#Anthropic`, `#xAI/Grok`, `#AI policy &amp; terms of use`, `#SpaceX/Tesla`

---

<a id="item-9"></a>
## [Reddit 用户称 Claude 桌面版仍内置两款 Anthropic 指纹识别服务](http://s-cdn.anthropic.com/) ⭐️ 6.0/10

一名 Reddit 用户称，Claude 桌面版 20.3155.2 版本——也就是 Anthropic 宣称已移除 Umber Finch 设备检查的版本——仍然包含名为 Sift 和 Glistening Summit 的两项指纹识别服务。该用户称，此版本仍会下载脚本 s-122.js，登录页向 s-cdn.anthropic.com 请求一个 1×1 GIF，链接携带多达 79 个参数，涉及屏幕尺寸、内存、CPU 线程数和时区，并检查自动化、隐私浏览与广告拦截。Anthropic 尚未就这一新说法作出回应。 在一款被广泛使用的 AI 桌面客户端中做设备指纹识别，属于信任与隐私问题：那些认为此前曝光的回滚已经解决问题的用户，可能仍在被类似设备标识符的数据画像。由于这一说法仅来自一条未经证实的 Reddit 帖子、相关报道中没有独立佐证，它也凸显出外部很难审计闭源 AI 客户端究竟打包了什么。 一份开发者分析称这两项机制并不等同：Sift 是来自第三方反欺诈厂商的活跃欺诈检测脚本，而 Glistening Summit 被描述为一个处于关闭状态的第二模块。另一份发布在 GitHub 上的代码分析报告称，s-cdn.anthropic.com/js/s-122.js 以 claude.ai 为 referer 返回 v122 脚本，代码定义了两组键共最多 54 + 31 = 85 个键外加一个固定后缀，抓取到的信标在登录页携带 77 个参数、登录后携带 79 个参数。

telegram · zaihuapd · 12月30日 05:06

**背景**: 指纹识别是一种收集浏览器与硬件特征——屏幕分辨率、内存容量、CPU 核心数、时区、字体等——并组合成一个可重新识别设备（即便没有 cookie）的数值的技术；其经典实现方式是让脚本回传数据到追踪端点，常伪装成一个 1×1 的不可见 GIF，把载荷放在查询字符串里。Anthropic 最近移除了一位外部开发者在 Claude Desktop 中发现的隐藏组件（据报被昵称为 Umber Finch 的设备信息采集能力），并表示会删除已收集的数据。当下的说法针对的正是 Anthropic 所宣称的“已修复”版本。Sift 是商业化的反欺诈与风险评分服务，被许多网站嵌入使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026">Claude Desktop Sift and Glistening Summit: What Is Verified ...</a></li>
<li><a href="https://news.sulat.com/2026/12/30/claude-desktop-sift/">Claude Desktop’s other two device checks: Sift explained</a></li>
<li><a href="https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md">claude-risk-control-report/README.en.md at main...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#device-fingerprinting`, `#anthropic`, `#claude-desktop`, `#telemetry`

---

<a id="item-10"></a>
## [淘宝闪购、美团因强制商户参与促销各被罚 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 6.0/10

上海市市场监督管理局对淘宝闪购罚款 200 万元，处罚事由是该平台未与参加“爆品团”业务的商户协商，即擅自取得新建商品、删除商品、修改商品结算价和修改商品名称等本应由商户自主行使的核心经营权限。北京市市场监督管理局对美团罚款 200 万元，原因是其多次收到商家被强制参加“拼好饭”活动的投诉举报却未核查处置，也未建立系统性排查整改机制，未经商户授权擅自开通业务的情形持续存在。 两起处罚表明，中国监管机构正把矛头对准低价团购频道中侵蚀商户自主权的日常平台行为，而不只是标志性的反垄断大案。对于正在外卖与即时零售领域激烈争夺份额的美团和阿里系即时电商而言，这一裁决释放出明确信号：促销活动必须建立在商户同意的基础上，而非平台单方面掌控。 两笔罚款均为 200 万元，相对于平台营收而言金额有限，案件依据的是对商户自主经营权的保护，而非垄断认定。美团一案的特殊之处在于，监管不仅追究强制开通业务本身，还追究平台对投诉举报未核查处置、缺乏系统性排查整改机制的责任。

telegram · zaihuapd · 12月30日 09:01

**背景**: “爆品团”是淘宝闪购的优惠频道，聚合品牌商户的餐饮与零售活动商品，主打免配送费、免包装费、无起送要求；“拼好饭”则是美团的一口价低价团购模式，商家核算成本后报价给平台，由美团加价后上架销售。两种模式都依靠规模效应压低成本，但屡屡遭到商家抱怨被裹挟进低毛利经营。国家发展改革委、市场监管总局、国家网信办印发的《互联网平台价格行为规则》（发改价格规〔2025〕1607 号）明确，平台经营者与平台内经营者依法行使自主定价权，价格应通过合同、订单等方式约定或变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E7%88%86%E5%93%81%E5%9B%A2/70326182">爆品团 - 百度百科</a></li>
<li><a href="https://www.gov.cn/gongbao/2026/issue_12606/202603/content_7061753.html">国家发展改革委 市场监管总局 国家网信办关于印发《互联网平台价格行...</a></li>
<li><a href="https://www.163.com/dy/article/J66DNMBA0531V6WY.html">163.com/dy/article/J66DNMBA0531V6WY.html</a></li>

</ul>
</details>

**标签**: `#regulation`, `#China tech`, `#platform governance`, `#e-commerce`, `#antitrust`

---

<a id="item-11"></a>
## [Seedance 年化收入回落，字节计划春节前后推出 Seedance 3.0](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 6.0/10

据《晚点 LatePost》报道，字节跳动计划在 2027 年春节前后推出视频生成模型 Seedance 3.0，其参数规模更大并强化 Agent（智能体）功能，最初方案是将生成与编辑合一，让用户用简短指令生成视频后再通过对话逐处修改。同一报道称，Seedance 的年化经常性收入在下半年一度接近 45 亿美元但目前已回落，部分原因是国内漫剧公司减产，而火山引擎相关负责人称该数据不实。 即便存在争议，这一收入数字仍说明 AI 视频生成正在成为一条规模达数十亿美元的业务线；而围绕智能体化、对话式“生成+编辑”的路线图，则表明字节认为下一阶段的竞争点在于反复迭代的编辑体验，而非一次性的视频产出。选择春节前后发布，也正好卡在中国内容消费需求最旺盛、影视与广告方对视频需求最高的时间窗口。 报道称 Seedance 的年化经常性收入在下半年一度接近 45 亿美元后出现回落，随着国内漫剧制作降温，海外收入目前的占比已超过一半；火山引擎方面已公开否认该数据。相关信息属于二手报道，模型的具体参数规模、发布时间与定价均未获得官方确认。

telegram · zaihuapd · 12月30日 09:39

**背景**: Seedance 是字节跳动 Seed 团队的视频生成模型系列，通过字节跳动旗下 AI 云平台火山引擎（Volcengine）连同豆包大模型体系一起对外提供服务。已发布的版本包括 Seedance 2.0，其采用统一的多模态音视频联合生成架构，支持文本、图像、音频与视频输入，此后还有 2.5 与 2.6 版本。在中国，AI 生成的漫剧是这类模型最大的商业化场景之一，因此制作方的减产会直接反映在模型收入上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/seedance2_0">Seedance 2.0 - seed.bytedance.com</a></li>
<li><a href="https://seed.bytedance.com/en/models">Seed Models - seed.bytedance.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Volcano_Engine">Volcano Engine - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI video generation`, `#ByteDance`, `#Seedance`, `#AI business/revenue`, `#industry news`

---

<a id="item-12"></a>
## [谷歌应用代码暗示 Gemini Live 或将实时操控安卓应用](https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/) ⭐️ 6.0/10

Android Authority 对谷歌应用 17.88 版进行代码拆解（APK teardown）时发现，其中出现了与前台屏幕控制相关的代码引用，以及 Gemini Live 快捷入口旁新增的一个光标按钮，长按提示文字为“Start Real Time Computer Use”。该按钮目前点击无效，说明功能仍处于开发阶段。 如果该功能最终上线，Gemini Live 将从对话式助手升级为能真正操控屏幕上应用的智能体（AI agent），这是谷歌在安卓端推进 AI 智能体布局的重要一步，也意味着它将与现有的第三方无障碍服务类手机自动化工具直接竞争。 代码还显示，前台会话可能只被允许启动部分应用；这些内容均来自尚在开发中的代码，功能未必会正式推出。Android Authority 指出该按钮目前无法使用，因此还没有可运行的演示来验证实际表现。

telegram · zaihuapd · 12月30日 12:10

**背景**: Gemini Live 是谷歌 Gemini 应用中的实时语音对话模式，可以在你说话的同时以地图、天气卡片、照片等可视化信息作出回应。“Computer use（计算机使用）”是业界术语，指 AI 模型能够看到屏幕并直接操作它，例如点击、输入和导航，而不仅仅是回答问题。在安卓平台上，类似的第三方智能体通常依赖无障碍服务（Accessibility Service）API 读取界面树并点击控件，这也引发了关于安全与权限的担忧。APK teardown 是科技媒体常见的报道手法，即反编译应用安装包，从中寻找尚未启用的功能线索与代码字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/">Gemini Live could let you control Android apps by voice</a></li>
<li><a href="https://www.digitaltrends.com/phones/google-gemini-live-may-soon-control-android-apps-in-real-time/">Google is working on a way to let Gemini Live control Android ...</a></li>
<li><a href="https://gemini.google/overview/gemini-live/">Gemini Live – Ask AI a question in any mode you choose</a></li>

</ul>
</details>

**标签**: `#Gemini Live`, `#Android`, `#AI agents`, `#Google`, `#APK teardown`

---