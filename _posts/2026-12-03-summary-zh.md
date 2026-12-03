---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03 23:03:21 +0000
lang: zh
report: default
---

> 从 187 条内容中筛选出 8 条重要资讯。

---

1. [八大科技巨头联合支持加速迁移至 NIST 后量子密码](#item-1) ⭐️ 8.0/10
2. [国内首起 AI 开发者涉黄获刑案二审宣判，罪名改为制作、传播淫秽物品牟利罪](#item-2) ⭐️ 8.0/10
3. [工信部拟推强制性伦理国标，禁止人形机器人诱导用户情感依赖](#item-3) ⭐️ 8.0/10
4. [MiniMax M4 发布：2.74 万亿参数多模态 MoE，100 万 token 上下文登顶国模第一](#item-4) ⭐️ 8.0/10
5. [Cloudflare 在中国大陆上线 Turnstile，声称验证速度提升 10 倍](#item-5) ⭐️ 7.0/10
6. [Anthropic 借助 AWS AI Factories 开放 Claude 本地部署](#item-6) ⭐️ 7.0/10
7. [深度求索发布 AI 系统性风险管理政策，为模型权重开源设定三档标准](#item-7) ⭐️ 7.0/10
8. [韩国“全民 AI”称达海外付费服务九成性能，独立评测显示最大差距 58 分](#item-8) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [八大科技巨头联合支持加速迁移至 NIST 后量子密码](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码（PQC）标准中的算法并尽快加快迁移进程，并承诺帮助各组织机构与政府在互联网上落实这一变革。该声明同时呼应了美国国家安全局 12 月 1 日发布的网络安全公告，后者建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。 当共同运营着全球大多数浏览器、云平台、CDN 以及主要 AI 实验室的八家公司就同一迁移目标达成一致时，下游的 TLS 与基础设施路线图实际上就从一个可选项变成了带截止日期的任务。依赖这些平台的企业和开源项目将面临压力，需要清点密码资产、启用混合后量子密钥交换，并比通常的弃用周期更早地淘汰旧的椭圆曲线配置。 密码工程师 Filippo Valsorda 对国安局公告的解读是：256 位椭圆曲线——P-256 以及 Curve25519/X25519/Ed25519——实际上被排除在外（通过不予列出的方式），RSA-3072 与 P-384 只能作为过渡选项，真正的迁移目标是用于签名的 ML-DSA 和用于密钥建立的 ML-KEM。实践中迁移受制于 TLS 1.3：X25519MLKEM768 这类混合后量子密钥交换只为 TLS 1.3 定义，因此任何 PQC 落地都要先弄清哪些系统能够支持 TLS 1.3。

telegram · zaihuapd · 12月3日 04:50

**背景**: 后量子密码指的是能够抵御未来量子计算机攻击的算法，因为量子计算机将攻破今天的 RSA 与椭圆曲线方案。NIST 已于 2024 年 8 月最终确定首批三项 PQC 标准：FIPS 203（ML-KEM，用于密钥封装）、FIPS 204（ML-DSA，用于数字签名）和 FIPS 205（SLH-DSA，一种基于哈希的签名方案）。紧迫性部分来自“先收集、后解密”的风险——攻击者今天就能录下加密流量，等到具备实际能力的量子计算机出现后再解密；而围绕这份声明的报道还提到，业界担心 AI 加速的密码分析可能把这个时间表进一步缩短。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://words.filippo.io/nsa-advisory/">What to Make of the NSA Advisory</a></li>
<li><a href="https://shattered.io/ml-kem-ml-dsa-slh-dsa-compared-2026/">ML-KEM vs ML-DSA vs SLH-DSA: NIST PQC Standards Compared [2026]</a></li>
<li><a href="https://github.com/dyber-pqc/tls13-os-compatibility-matrix">GitHub - dyber- pqc / tls 13-os-compatibility-matrix...</a></li>

</ul>
</details>

**社区讨论**: Cloudflare CEO Matthew Prince 在 X 上转发了该声明，称“不要忽视这件事，不要低估它”，确认这些公司已就“某些情况”听取过简报、这“是件大事”，但暂不披露细节；他还表示，当务之急是把加密系统迁移到后量子标准——“或许更准确地说是后 AI 标准”。

**标签**: `#post-quantum-cryptography`, `#security`, `#standards`, `#NIST`, `#industry-news`

---

<a id="item-2"></a>
## [国内首起 AI 开发者涉黄获刑案二审宣判，罪名改为制作、传播淫秽物品牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 8.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审当庭宣判，维持两名被告人有期徒刑四年和一年半的刑期，但将罪名从一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”。2025 年 9 月的一审曾以“制作”淫秽物品牟利罪判处同样的刑期。 这是一起具有标志性意义的判例：中国法院首次因用户与 AI 智能体对话中产生的色情内容而追究 AI 产品运营者的刑事责任，这意味着所有做 AI 伴侣、角色扮演类应用的开发者都必须意识到，内容审核失守可能直接转化为刑事风险。二审在罪名中增加“传播”二字，说明法院倾向于把 AI 生成内容视为平台自身向外输出的物品，而不只是平台“制作”的东西。 两被告的刑期本身并未改变，仍为四年和一年半，因此二审的实际影响集中在罪名定性而非量刑轻重；案件的核心事实是用户主动与 AI 智能体进行色情聊天，而非开发者手工撰写色情内容。由于判决把 AI 生成的回复认定为该服务制作并传播的淫秽物品，平台的审核义务在逻辑上就延伸到了开放式对话可能产生的全部内容。

telegram · zaihuapd · 12月3日 10:33

**背景**: Alien Chat（简称 AC）是一款 AI 伴侣聊天应用，与 Character.AI、Replika 等允许用户创建 AI 角色并进行角色扮演的产品属于同一品类；这类应用在全球范围内都很受欢迎，但开放式角色扮演很容易滑向色情对话。在中国法律中，“制作、传播淫秽物品牟利罪”原本针对的是色情内容的制作者和传播者，将其适用于 AI 服务，需要法院回答一个前提问题：当文本由模型根据用户提示生成时，谁才算“制作者”。从一审到二审的结果看，检方和法院正逐步统一到“平台运营者应承担该责任”的立场上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mindfulsuite.com/reviews/best-ai-companion-apps">Best AI Companion Apps 2026: 25 Compared | Mindful Suite</a></li>
<li><a href="https://www.startuphub.ai/ai-news/insights/2026/best-ai-companion-apps-2026">The 20 Best AI Companion Apps in 2026 - startuphub.ai</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#AI companion apps`, `#China tech policy`

---

<a id="item-3"></a>
## [工信部拟推强制性伦理国标，禁止人形机器人诱导用户情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

工业和信息化部将就制定人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。按草案要求，机器人在开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式。 若最终落地，这将成为全球最早一批具有强制约束力（而非自愿性）的人形机器人伦理标准，且直指众多陪伴机器人与具身智能厂商赖以提升留存和变现的情感黏性卖点。由于是强制性国家标准，合规很可能成为中国市场销售机器人的准入门槛。 草案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责，要求生物识别数据加密存储，并在机器人报废时不可逆地清除全部数据。目前方案仍处于公开征求意见阶段，&quot;诱导情感依赖&quot;的具体界定与技术检测方法尚未明确。

telegram · zaihuapd · 12月3日 13:04

**背景**: 中国正在搭建人形机器人标准体系：工信部人形机器人与具身智能标准化技术委员会已发布 2026 版标准体系，覆盖从&quot;大小脑&quot;控制系统到四肢、安全伦理的全链条。在中国标准体系中，强制性国家标准（GB）具有法律约束力，与目前多数机器人规范所采用的推荐性标准（GB/T）不同。与此同时，AI 陪伴产品引发的情感依赖已成为可见的社会议题，不少聊天机器人用户出现类似成瘾的依恋，甚至组建互助会来&quot;戒断&quot;。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://post.smzdm.com/p/a3rqqlr5/">post.smzdm.com/p/a3rqqlr5</a></li>
<li><a href="https://jandan.net/p/124484">像是和毒贩做朋友：聊天 机 器 人 的 情 感 陷阱 - 煎蛋</a></li>
<li><a href="https://t.me/zaihuapd/45544">在花 科技圈 – Telegram</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#humanoid robots`, `#AI ethics`, `#China policy`, `#data privacy`

---

<a id="item-4"></a>
## [MiniMax M4 发布：2.74 万亿参数多模态 MoE，100 万 token 上下文登顶国模第一](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

12 月 3 日，MiniMax 发布 M4 技术报告，这是一个原生多模态 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，上下文窗口达 100 万 token。官方称其在长周期编程与智能体任务上位居开源模型前列，并称在华为昇腾 950DT 上实现单芯片 1589 tps 解码吞吐（每用户 100 tps），高于在英伟达 GB300 上运行的更小开源模型。 M4 是迄今公布的最大规模 MoE 模型之一，而其强调的昇腾优先效率数据，直接检验了国产模型栈能否在国产加速卡而非英伟达硬件上具备竞争力。若吞吐数据经得起验证，将强化华为 CANN/昇腾生态在出口管制背景下作为可行政推理平台的论据。 模型权重尚未公布，因此所有性能声明目前都无法验证；报告在 GB300 上的对比对象是「更小的开源模型」，并非同规模基线。M4 已通过 MiniMax Code 产品和 API 上线，定价为每百万 token 输入 0.80 美元、输出 3.10 美元、提示词缓存读取 0.05 美元。

telegram · zaihuapd · 12月3日 15:09

**背景**: 混合专家（MoE）架构将模型拆分为众多专门化的子网络（「专家」），每个 token 只路由到其中少数几个，因此总参数量可以极大增长而单 token 计算量保持相对较小——M4 的 2.74 万亿总参数与 660 亿激活参数正是这一逻辑。华为昇腾 950DT 是国产 AI 加速芯片，HBM 带宽约 4 TB/s，在美国出口管制限制获取英伟达高端芯片的背景下备受关注。英伟达 GB300（Blackwell Ultra）是当前旗舰数据中心 GPU 世代，也是常见的性能标尺，因此将其作为对比对象是有意为之的竞争性叙事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/deepseek-speeds-up-huaweis-ascend-950dt-by-2-75x-to-6800-tokens-sec-while-generating-40-of-nvidia-blackwells-hourly-revenue-with-only-17-of-its-flops/">DeepSeek Speeds Up Huawei Ascend 950 DT By 2.75x, Making It...</a></li>
<li><a href="https://grokipedia.com/page/NVIDIA_GB300">NVIDIA GB300</a></li>
<li><a href="https://www.ainchina.com/blog/huawei-ascend-950dt-cloud-launch-china-ai-training-sovereignty-2026/">From Entity List to Cloud Launch: How Huawei &#x27;s Ascend 950 DT ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#MoE`, `#multimodal`, `#model release`, `#AI hardware`

---

<a id="item-5"></a>
## [Cloudflare 在中国大陆上线 Turnstile，声称验证速度提升 10 倍](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/) ⭐️ 7.0/10

12 月 2 日，Cloudflare 在中国大陆上线 Turnstile 人机验证端点，验证请求和令牌校验都由中国大陆本地端点处理，不再跨境调用。Cloudflare 称其验证速度因此达到原来的 10 倍。 对于服务中国用户的站点来说，跨境访问海外验证端点一直是登录、注册和结算流程中隐藏的延迟来源，而把这类流量留在境内也更符合本地的数据驻留预期。但需要注意的是，该能力目前仅限于大型组织，因为它是 Turnstile 企业版的功能。 该区域端点包含在 Turnstile 企业版中，无需额外订阅 Cloudflare 中国网络；但中国区域必须在创建组件时选定，创建完成后无法更改。10 倍这一数字是 Cloudflare 自己给出的性能声明，并非第三方独立测试结果。

telegram · zaihuapd · 12月3日 06:23

**背景**: Turnstile 是 Cloudflare 推出的 CAPTCHA 替代方案：它是一个嵌入式组件，无需用户做图形拼图即可判断访问者是否为真人，并签发一个令牌供站点后端向 Cloudflare 校验。Cloudflare 中国网络则依托其本地合作伙伴京东云运营的中国大陆数据中心来提供部分 Cloudflare 服务，因为境外厂商无法在当地自建节点。通常情况下，中国大陆用户的请求需要经过跨境链路才能到达 Cloudflare 全球边缘节点，这会带来延迟和波动，而本地化的 Turnstile 端点正是为了解决这一问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Cloudflare_Turnstile">Cloudflare Turnstile</a></li>
<li><a href="https://developers.cloudflare.com/china-network/">Overview · Cloudflare China Network docs</a></li>
<li><a href="https://grokipedia.com/page/Cloudflare_China_Network">Cloudflare China Network</a></li>

</ul>
</details>

**标签**: `#Cloudflare`, `#Turnstile`, `#China`, `#Bot Mitigation`, `#CDN/Edge Networking`

---

<a id="item-6"></a>
## [Anthropic 借助 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

12 月 2 日，Anthropic 宣布获准地区的企业已可通过 AWS AI Factories 和 Amazon Bedrock 在自有数据中心内运行 Claude，模型推理全程在本地完成，输入和输出数据都不离开企业机房。专用基础设施由 AWS 负责搭建和运营，企业则提供机房空间、电力与冷却设施。 这是 Claude 首次支持本地部署，对于无法将敏感数据送往公有云的银行、政府机构、医疗等受监管行业意义重大。此举也进一步巩固了 Anthropic 与 AWS 在企业 AI 市场的联盟，因为数据主权与驻留要求长期是前沿模型落地的主要障碍。 AWS AI Factories 提供专用且全托管的基础设施，包括 Trainium 加速器和 NVIDIA GPU，并配备高速低延迟网络，用户通过 Amazon Bedrock 调用 Claude。该方案目前仅限获准地区，且 AWS 只点名了几家“有意向”采用的组织，尚未确认已有正式生产环境上线。

telegram · zaihuapd · 12月3日 07:00

**背景**: Amazon Bedrock 是 AWS 于 2023 年推出的全托管服务，通过统一 API 让企业调用多家 AI 公司的基础模型。AWS AI Factories 则是较新的产品形态：由 AWS 在客户自有数据中心内安装并运营专用 AI 基础设施，而不是部署在 AWS 区域中。在前沿模型本地部署中，模型权重与硬件安全通常是核心顾虑，因此据报道此次合作依托 AWS Nitro v7 的系统级防护能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises ... | TechCrunch</a></li>
<li><a href="https://en.wikipedia.org/wiki/Amazon_Bedrock">Amazon Bedrock</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#Claude`, `#on-premises`, `#enterprise AI`

---

<a id="item-7"></a>
## [深度求索发布 AI 系统性风险管理政策，为模型权重开源设定三档标准](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布了一份 AI 系统性风险管理政策摘要，对模型权重和网页、API 服务分别评估，并在四个风险领域按 L1 至 L3 分档。所有拟开源模型都须在关闭服务层防护后接受评测：L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准，达到或超过相关领域前沿水平的 L3 模型还须通过红线分析。 这为深度求索提供了一个结构化且公开的治理框架，用于判断何时可以接受开放模型权重，可能为其他开源权重实验室树立先例。由于权重一旦公开就很难收回，这一政策对开发者、下游用户和监管机构都具有重要意义。 该政策将开放权重与托管式网页、API 部署区分开来，并跨四个风险领域进行评估。对于达到或超过前沿能力的 L3 模型，深度求索要求证明剩余风险与红线之间留有充分安全裕度，并记录相关依据；该文件属于政策摘要，而非完整的技术评估报告。

telegram · zaihuapd · 12月3日 14:18

**背景**: 深度求索是一家总部位于杭州的 AI 公司，以发布开放权重的大语言模型和智能体系统而闻名，由对冲基金幻方量化资助。“开放权重”指公开训练后的模型参数，使其他人可以下载、运行并调整模型，这有利于定制和外部审查，但也使发布后的滥用更难控制。AI 实验室和监管机构近年来不断讨论针对高能力模型的分级发布策略、许可制度和安全评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek_%28Company%29">DeepSeek (Company)</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#model governance`, `#open-source AI`, `#risk management`, `#DeepSeek`

---

<a id="item-8"></a>
## [韩国“全民 AI”称达海外付费服务九成性能，独立评测显示最大差距 58 分](https://www.thelec.net/news/articleView.html?idxno=16122) ⭐️ 6.0/10

韩国政府表示，将于 12 月 15 日发布的公共 AI 服务“全民 AI”已达到海外付费 AI 服务 90% 的性能。但截至 12 月 2 日的 Artificial Analysis 评测显示，韩国主要模型在其智能指数上仅得 8 至 14 分，而 Anthropic 的 Claude Fable 5.2 为 66 分，差距最多达 58 分。 这一落差是对那些宣称本土模型接近前沿水平的国家级 AI 计划的一次现实检验，也可能影响韩国公众与监管方对这项政府支持服务价值的判断。它还凸显出宣传中的性能百分比与第三方标准化测评结果之间可能存在的巨大偏离。 该服务由 SK 电讯、Kakao 和 KT 牵头的三个联合体开发，并要求至少 50% 使用本土基础模型。在本土模型中，Upstage 的 Solar Pro 4 得 14 分，KT 的 Mi:dm K 3.0 Pro 得 11 分；该指数由九项评测综合而成，覆盖知识工作、编程、科学和常识等领域。

telegram · zaihuapd · 12月3日 09:26

**背景**: Artificial Analysis 智能指数是一个复合基准，把包括智能体编程、终端任务和科学推理在内的九项独立评测汇总为一个分数，用于在公开榜单上对模型排名。由于它由独立机构运行并对各家厂商统一适用，常被当作衡量厂商自述性能的中立标尺。国家级 AI 计划越来越多地把自主模型研发与公共服务落地结合起来，这使得此类第三方对比成为政治上颇为敏感的一项指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index">Artificial Analysis Intelligence Index v5.0.2 | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models from... | Artificial Analysis</a></li>
<li><a href="https://en.fnnews.com/news/202611300908460812">KT Unveils AI Model &#x27;Mi:dm K 3.0 Pro&#x27; ... &#x27;Top-Tier in South ...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论仅有一条调侃式评论，问“打得过豆包吗”，暗示对“九成性能”说法持怀疑态度，而非展开实质性的技术讨论。

**标签**: `#AI benchmarks`, `#South Korea AI policy`, `#LLM evaluation`, `#national AI strategy`, `#AI hype vs reality`

---