---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04 23:03:53 +0000
lang: zh
report: default
---

> 从 252 条内容中筛选出 6 条重要资讯。

---

1. [千问开源 Qwen4-35B-A3B：原生多模态 MoE，推理仅激活 30 亿参数](#item-1) ⭐️ 8.0/10
2. [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 的 CA 密钥](#item-2) ⭐️ 8.0/10
3. [特朗普签署两党许可法案，加快电力设施建设并称要赶上中国](#item-3) ⭐️ 6.0/10
4. [Anthropic 公测 Terraform Provider，可用代码管理 Claude 智能体](#item-4) ⭐️ 6.0/10
5. [抖音推出官方 CLI，让 AI Agent 直接操作账号](#item-5) ⭐️ 6.0/10
6. [比尔·盖茨警告 Anthropic、OpenAI 与马斯克旗下 AI 公司掌握“前所未有”的权力，呼吁政府加强约束](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [千问开源 Qwen4-35B-A3B：原生多模态 MoE，推理仅激活 30 亿参数](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 上以 Apache 2.0 协议开源了 Qwen4-35B-A3B 的模型权重，开发者可免费下载、部署并用于商业用途。该模型为原生多模态模型，采用稀疏混合专家（MoE）架构，总参数 350 亿，但每次推理仅激活约 30 亿参数，并支持百万词元上下文窗口。 350 亿总参数却只激活约 30 亿，使这一前沿级多模态模型的推理成本大幅下降，千问还称量化版本可在单张显卡上运行。加上 Apache 2.0 协议不限制商用，这显著降低了中小团队和研究者使用长上下文多模态模型的门槛，无需依赖昂贵的闭源 API。 该模型接受文本、图像和视频输入并输出文本，发布当天即获得多个本地与生产级推理框架的支持。需要注意的是，第三方信息与官方口径存在出入：有报道称 Hugging Face 模型卡显示参数量为 570 亿，也有实测文章称每词元激活约 38 亿而非恰好 30 亿参数；此外，本次发布本身并未附带基准测试成绩。

telegram · zaihuapd · 12月4日 02:50

**背景**: 混合专家（MoE）是一种把模型拆成多个专门化子网络（即“专家”）、并为每个词元只挑选少量专家参与计算的架构。由于每次只运行被激活的专家，模型可以在不按比例增加算力的前提下扩大总容量，这正是“总参数数百亿、实际开销接近小模型”的原因。所谓“原生多模态”，指模型从训练之初就同时学习多种模态，而不是事后外挂一个视觉编码器；百万词元的上下文窗口则意味着单次提示即可容纳整个代码库、长达数小时的视频或大批文档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.qwencloud.com/models/qwen4-35b-a3b">qwen4-35b-a3b - QwenCloud</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.unite.ai/qwen4-35b-a3b-brings-1m-token-multimodal-ai-to-local-machines/">Qwen4-35B-A3B Brings 1M-Token Multimodal AI to Local ...</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#multimodal`, `#MoE`, `#open-source`, `#LLM`

---

<a id="item-2"></a>
## [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 的 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

12 月 3 日，Google Chrome 安全团队宣布，自 2027 年 3 月 15 日起 Chrome 将不再信任使用 ECDSA P-256（secp256r1）密钥的 CA；证书链中包含此类 CA 密钥的网站必须更换证书，否则将看到全屏警告页。同日 Mozilla 表示，Firefox 将调整 TLS 密钥共享配置，在无法使用混合后量子密钥交换时优先选择 P-384 而非 P-256，理由是遵循美国政府关于尽快迁移的指引。 ECDSA P-256 是 Web PKI 中部署最广泛的签名算法之一，目前约九成新签发的 TLS 证书仍使用 P-256 或 RSA-2048 密钥，因此这一信任策略变更可能迫使大量网站和内部 PKI 运营方在固定期限内重新签发证书。这也标志着后量子迁移迈出实质性一步：浏览器开始引导整个生态在量子威胁到来前转向更强的曲线。 此次不信任针对的是使用 ECDSA P-256 的 CA 密钥，受影响的运营方需要一个证书链中不含任何 P-256 CA 密钥的新证书，最好由符合 CNSA 类指引的 CA 签发，并应在 2027 年 3 月截止日期之前尽早规划迁移。Mozilla 的调整是另一回事，针对的是 TLS 密钥共享组（密钥交换）而非证书签名；混合后量子密钥交换只解决密钥协商问题，并不覆盖迁移中的签名与 PKI 部分。

telegram · zaihuapd · 12月4日 06:27

**背景**: TLS 证书依赖公钥密码学：证书颁发机构用自身的 CA 密钥为网站证书签名，浏览器只有在信任该 CA 密钥和算法时才接受这张证书。ECDSA P-256（secp256r1）是这类签名中广泛使用的椭圆曲线算法，RSA-2048 则是另一项传统主力，两者在长期安全裕度上都被认为弱于 P-384。NIST 的后量子迁移指引以及美国国安局 CNSA 2.0 套件推动更强参数与「经典+后量子」的混合方案，因此浏览器开始调整其偏好的曲线与密钥交换组。需要注意的是，Chrome 信任列表中的证书透明度（CT）日志本身就用 P-256 密钥签名时间戳，可见该算法嵌入之深。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P - 256 CA Keys in March 2027 Amid...</a></li>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">9 in 10 new TLS certificates use P -256 or RSA-2048 | ctlogs.dev</a></li>
<li><a href="https://www.itechguides.com/post-quantum-tls-key-exchange-is-standardized-authentication-still-lags/">Post - Quantum TLS : Hybrid Key Exchange Is Here, Authentication Isn’t</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#TLS certificates`, `#ECDSA`, `#post-quantum cryptography`, `#web security`

---

<a id="item-3"></a>
## [特朗普签署两党许可法案，加快电力设施建设并称要赶上中国](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 6.0/10

美国总统特朗普签署了「两党减负与就业法案」，通过缩短环境审查与许可时间，放宽对发电站、输电网和管道等设施的监管，并在原则上禁止后续政府对已获批项目进行干预。该法案还要求数据中心运营商承担全部输电费用。 许可审批与电网接入的延误已成为美国新增发电与输电能力的硬性瓶颈，压缩这些流程时间有望在 AI 数据中心推动用电需求快速增长之际加快电力供应建设。同时，把全部输电成本转嫁给数据中心运营商也改变了超大规模项目的经济性，可能影响新增 AI 算力的选址。 该法案缩短了发电、输电和管道项目的环境审查与许可时限，特朗普将其定位为美国在基础设施建设上追赶中国的手段。环保组织批评这是过去 60 年来环境保护的最大倒退；不过目前这份简要报道并未说明具体的审查期限或适用项目门槛。

telegram · zaihuapd · 12月4日 01:20

**背景**: 美国大型能源项目在开工前通常必须通过联邦环境审查与许可程序，这一过程可能耗时数年，常被认为是电网扩建缓慢的原因。跨州输电项目还面临额外的选址障碍，导致许多新建发电厂和数据中心排队等待并网。AI 训练与推理的快速增长大幅推高了用电需求，使电力供应成为数据中心扩张的关键制约因素。

**标签**: `#energy policy`, `#infrastructure regulation`, `#data centers`, `#AI compute`, `#US politics`

---

<a id="item-4"></a>
## [Anthropic 公测 Terraform Provider，可用代码管理 Claude 智能体](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 6.0/10

Anthropic 将 Terraform provider 推进到公开测试阶段，开发者只需写一份声明式配置，就能创建和管理 Claude 托管智能体、工作区以及成员。在演示中，执行一条命令就同时建好了工作区、成员和智能体，并且改动生效前可以先通过 plan 预览审查；使用时将 provider 设为 anthropics/anthropic 即可。 这意味着 Claude 的智能体平台被纳入团队管理云资源时已经在用的同一套基础设施即代码工作流，智能体、工作区和成员权限都可以做版本管理、代码评审并在不同环境间复现，而不必在控制台里手工点选。这也说明 AI 平台正在向标准 DevOps 工具链靠拢，对那些运行大量智能体或需要跨多个项目统一权限策略的团队尤其重要。 该 provider 目前仍处于早期公开测试，覆盖范围仅限托管智能体、工作区和成员，且这一消息仅以一条简短的社交媒体推文发布，没有深入的文档说明或迁移指引。与所有 Terraform provider 一样，其可靠性取决于 plan/apply 流程能否给出准确的预览，因此在正式版发布前，团队应预期 schema 会发生变动。

telegram · zaihuapd · 12月4日 04:35

**背景**: Terraform 是 HashiCorp 推出的基础设施即代码工具：你用人类可读的配置文件描述想要的资源，Terraform 计算出需要创建、修改或删除什么并加以执行，从而让目标状态可以被版本控制和共享。provider 则是教会 Terraform 如何与某个平台 API 对话的插件，HashiCorp 的 AWS provider 是最知名的例子。Claude 托管智能体是 Anthropic 在 Claude 平台上提供的托管服务，通过少量接口替你运行长周期智能体任务，将智能体逻辑与执行它的运行时分离。此前配置这套环境大多要靠手工操作或编写脚本调用 API，而新的 provider 让它像其他基础设施一样声明化、可审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7306509575682818089">Terraform provider 开 发 实战-01 什 么 是 terraform provider ...</a></li>
<li><a href="https://github.com/hashicorp/terraform-provider-aws">GitHub - hashicorp/ terraform - provider -aws: The AWS Provider ...</a></li>
<li><a href="https://grafana.org.cn/docs/grafana/latest/as-code/infrastructure-as-code/terraform/terraform-cloud-provider-o11y/">使用 Terraform 在 Grafana Cloud... - Grafana 教程</a></li>

</ul>
</details>

**标签**: `#terraform`, `#infrastructure-as-code`, `#anthropic`, `#claude`, `#ai-agents`

---

<a id="item-5"></a>
## [抖音推出官方 CLI，让 AI Agent 直接操作账号](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md) ⭐️ 6.0/10

抖音开放平台正式发布官方跨平台命令行工具 douyin-open-cli，支持 macOS、Linux 和 Windows，并配套推出「抖音 AI 分身 CLI」。用户在抖音 App 中扫码完成一次 OAuth 授权后，Codex、Claude Code 等 AI Agent 即可查询自己账号的作品与互动数据、上传并发布视频、回复评论、提取视频逐字稿，以及创建和管理 AI 分身。 这是国内主流短视频平台首次以官方身份开放「Agent 操作账号」的能力，把创作者后台变成可脚本化的接口，而不是依赖非官方的逆向 API。它显著降低了自动化内容运营的门槛，也可能促使其他平台跟进推出面向 AI Agent 的官方工具。 该工具覆盖 9 大模块共 37 条命令，所有结果以 JSON 返回以便大模型解析；写操作需要加 --yes 确认，并配有安全预演与用户确认流程。登录凭证有效期仅为 1 天，过期后需重新扫码；目前仅支持抖音个人账号、不支持企业号，且暂不开放播放量等核心数据指标。

telegram · zaihuapd · 12月4日 08:12

**背景**: 抖音是字节跳动旗下的短视频平台，其开放平台是面向开发者提供 API 与工具的官方入口。CLI（命令行工具）是一种基于文本的交互方式，程序与 AI Agent 可以直接调用，这使得本就擅长执行 shell 命令的 LLM Agent 比通过图形界面或复杂 SDK 更容易接入服务。此前，自动化操作抖音账号大多依赖非官方手段，因此一个官方支持、基于 OAuth 授权的 CLI 标志着平台策略的明显转变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.csdn.net/aidoudoulong/article/details/171869393">抖音 CLI 正式上线，安装使用指南：扫码授权，让 AI Agent 直接帮你发...</a></li>
<li><a href="https://developer.open-douyin.com/forum/synthesize/post/6b11b48ad8bbe09fad62690b">【重磅】抖音CLI上线，快来用AI打开抖音新玩法！ - 抖音开放平台</a></li>
<li><a href="https://queqiaoaiai.com/docs/tech/douyin-open-cli-skill-guide.html">抖音官方开放 CLI（douyin-open-cli）怎么用？安装、接入 ChatGPT / d...</a></li>

</ul>
</details>

**社区讨论**: 社区讨论不多但很务实：有群友指出最主要的痛点——单次授权只有一天有效期。这一较短的凭证时效很可能成为持续自动化工作流的最大障碍。

**标签**: `#douyin`, `#cli`, `#ai-agents`, `#automation`, `#social-media`

---

<a id="item-6"></a>
## [比尔·盖茨警告 Anthropic、OpenAI 与马斯克旗下 AI 公司掌握“前所未有”的权力，呼吁政府加强约束](https://www.forbes.com/sites/maryroeloffs/2026/12/03/bill-gates-warns-of-anthropic-openai-and-elon-musks-unprecedented-power/) ⭐️ 6.0/10

在《经济学人》于 12 月 3 日发布的访谈中，比尔·盖茨表示 Anthropic、OpenAI 以及马斯克旗下 AI 公司的领导者掌握着“前所未有”的权力，认为这些企业已无法自行调控 AI，应由政府加以约束。他呼吁国会“做好准备、变得更懂”AI，而不是把监管交给企业自律。 盖茨是少数公开点名要求立法者约束几家前沿模型开发商的重量级公众人物之一，为原本主要由 AI 公司自身和安全研究者主导的争论增添了主流声音。他的表态可能为美国及其他地区针对“少数 AI 开发商权力集中”的监管提案提供背书，而不仅仅聚焦技术风险。 盖茨点名网络安全、生物安全和就业是他最担心的三个方面，但同时认为 AI 有望推动全球儿童死亡率趋近于零。这些言论出自《经济学人》的一次综合性访谈，并未对应任何具体法案或政策提案，因此更多是一种立场表达，而非可执行的监管方案。

telegram · zaihuapd · 12月4日 12:19

**背景**: Anthropic（Claude 系列模型的开发商）与 OpenAI（ChatGPT 和 GPT 系列模型的开发商）是美国领先的前沿 AI 实验室，而马斯克于 2023 年创立的 xAI 则开发 Grok 系列模型，并与 X 平台、星链及 SpaceX 等马斯克旗下业务日益深度绑定。由于最强大的模型掌握在少数几家公司手中，政策制定者和研究者一直在争论：企业自律、政府许可，还是设立新的监管机构，才是管理自动化网络攻击、生物领域滥用和就业冲击等风险的合适路径。作为微软联合创始人及长期投身全球健康的慈善家，盖茨此前已多次撰文和发言谈及 AI 的前景与危险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E5%9F%83%E9%9A%86%C2%B7%E9%A9%AC%E6%96%AF%E5%85%8B">埃隆· 马 斯 克 - 维基百科，自由的百科全书</a></li>
<li><a href="https://svtr.ai/articles/xai">xAI ， 马 斯 克 的大模型 公 司 · SVTR</a></li>
<li><a href="https://www.163.com/dy/article/KKSGAD8N0511TCAU.html">SpaceX收购 xAI ： 马 斯 克 打造AI×通信×航天×算力超级版图</a></li>

</ul>
</details>

**标签**: `#AI 监管`, `#AI 政策`, `#比尔·盖茨`, `#OpenAI`, `#Anthropic`

---