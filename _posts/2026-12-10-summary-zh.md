---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10 23:02:42 +0000
lang: zh
report: default
---

> 从 98 条内容中筛选出 10 条重要资讯。

---

1. [OpenAI 发布文本水印技术 textGrain，未编辑 GPT-5.4 文本检测率约 90%](#item-1) ⭐️ 8.0/10
2. [三名研究者声称证明布尔函数对称 q 稳定性猜想（q∈\[1/2,9\]），并用 Lean 4 完成机器验证](#item-2) ⭐️ 8.0/10
3. [美国两党议员提出《TRACE 法案》，拟对 AI 模型上传下载实施 KYC 核验](#item-3) ⭐️ 8.0/10
4. [《时代》周刊将 Anthropic CEO 达里奥·阿莫代伊评为 2026 年度人物](#item-4) ⭐️ 8.0/10
5. [Cloudflare 将于 2027 年 1 月 2 日起在比利时停止提供 1.1.1.1 公共 DNS 服务](#item-5) ⭐️ 8.0/10
6. [Kimi 将发首款轻量级 Flash 模型，已完成平头哥等国产芯片推理适配](#item-6) ⭐️ 7.0/10
7. [消息称 DeepSeek 拟登陆科创板，目标估值约 2500 亿美元](#item-7) ⭐️ 7.0/10
8. [长江存储计划在武汉新建四座工厂，产能将扩至第 7 工厂](#item-8) ⭐️ 7.0/10
9. [Anthropic 结束 Claude Duet 研究预览，向 150 多个国家开放](#item-9) ⭐️ 7.0/10
10. [信通院 12 月大模型测试：Claude 居首，MiniMax M4 为前十唯一国产模型](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 发布文本水印技术 textGrain，未编辑 GPT-5.4 文本检测率约 90%](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 8.0/10

OpenAI 联合宾夕法尼亚大学和耶鲁大学的研究人员发表论文，介绍了名为 textGrain 的文本水印技术，对未经编辑的水印 GPT-5.4 文本检测率约为 90%。该技术已在欧盟地区用于符合条件的 ChatGPT 与 Codex 文本输出，API 客户也可在受支持的模型上自愿开启。 在监管机构与内容平台纷纷推动对机器生成内容进行可靠标注之际，这为 OpenAI 提供了一套可落地的生产级文本溯源信号，而且它已进入真实产品，而非停留在研究阶段。但在文本被编辑后检测能力会明显下降，因此它对改写或轻度润色过的文本的实际识别价值仍然有限。 该水印采用熵校准（entropy-calibrated）方式，即通过影响模型选词的概率来实现，而不是插入隐藏字符，因此无法靠删除不可见字符来简单去除。在随机删除 20% 的单词后，GPT-5.4 文本的检测率降至 47.26%，但仍高于基线方法 SynthID-Text 和 TextSeal；论文标题也确认了“熵校准”这一技术路线。

telegram · zaihuapd · 12月10日 06:30

**背景**: 文本水印是在语言模型生成过程中的词元选择里嵌入一种统计信号：一个密钥会偏好某些候选词，而持有相同密钥的检测器之后可以检验文本是否呈现出这种模式。由于信号存在于正常的选词之中而非隐藏字符里，它能经受复制粘贴，但随着文本被编辑、改写或翻译会逐渐减弱。谷歌 DeepMind 的 SynthID-Text 采用了类似的锦标赛采样（tournament sampling）方法，TextSeal 则是较新的方案，强调在人机混合文本中进行局部检测，因此 textGrain 进入的是一个已有成熟竞争者的领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cdn.openai.com/pdf/e9508624-d767-41b6-a26d-e34ca798ada6/textgrain-entropy-calibrated-watermarking-for-language-model-text.pdf">textGrain technical report</a></li>
<li><a href="https://unmark.dev/textgrain">textGrain Watermark — OpenAI ’s ChatGPT Watermark Explained</a></li>
<li><a href="https://huggingface.co/blog/synthid-text">Introducing SynthID Text</a></li>

</ul>
</details>

**标签**: `#AI watermarking`, `#OpenAI`, `#LLM provenance`, `#AI safety`, `#content detection`

---

<a id="item-2"></a>
## [三名研究者声称证明布尔函数对称 q 稳定性猜想（q∈\[1/2,9\]），并用 Lean 4 完成机器验证](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

2026 年 12 月 7 日，Adel Javanmard、Vahab Mirrokni 和 David P. Woodruff 在 arXiv 发布预印本（2612.11578），声称证明了布尔函数对称 q 稳定性猜想对全部 q∈\[1/2,9\]、相关系数 ρ∈\[-1,1\] 均成立。作者同时表示核心定理已用 Lean 4 完成形式化验证，代码发布在 google-research 的 GitHub 仓库中，并指出 q=1/2 与 q=9 这两个端点都是紧的、无法再放宽。 如果这一声明通过独立核查，那么在完整区间 q∈\[1/2,9\] 上解决该猜想，将扩展支撑理论计算机科学中近似困难性论证的“多数函数最稳定”（Majority is Stablest）类极值结果家族。配套的 Lean 4 形式化验证（尤其是给出了可证明为紧的端点）显著降低了存在隐蔽漏洞的风险，使这一结果在刚发布的预印本中拥有相当高的可信度。 作者强调 q=1/2 与 q=9 是精确边界，也就是说该定理是最优的，而不仅仅是在已知区间上的一次改进；不过这一成果在理论计算机科学内部仍属较窄的分支，而本条消息来自一段简短的二手摘要、并未经过独立审阅，因此在引用前应当在原始出处核实 arXiv 编号与具体细节。

telegram · zaihuapd · 12月10日 08:30

**背景**: 布尔函数分析研究超立方体 \{-1,1\}^n 上的实值函数，其中一个核心量是 f 的 ρ-噪声稳定性，大致是指当 y 由 x 对每个坐标以概率 \(1-ρ\)/2 重新采样得到时，f\(x\) 与 f\(y\) 之间的相关性。“多数函数最稳定”定理指出，在影响度较小的函数中，多数型函数使这一稳定性最大化，而正是这一极值命题被用来推出近似困难性结果，例如在唯一博弈猜想下 MAX-CUT 的不可近似性。q 稳定性猜想是这一稳定性概念的一族单参数推广，近期相关工作也已经提出了同类的极值猜想，例如“独裁函数在所有平衡布尔函数中同时最大化对称与非对称 1/2-稳定性”这一命题。Lean 4 是一种依赖类型证明助手兼编程语言，定理可以被机器一直检查到内核层面，因此 Lean 形式化让读者无需逐行人工审查即可信任一个证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2410.10147">Local Optimality of Dictator Functions with Applications to...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#theoretical computer science`, `#Boolean function analysis`, `#Lean 4`, `#formal verification`, `#arXiv preprint`

---

<a id="item-3"></a>
## [美国两党议员提出《TRACE 法案》，拟对 AI 模型上传下载实施 KYC 核验](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 8.0/10

12 月 9 日，由众议员 Josh Gottheimer 与 John Moolenaar 领衔的美国两党议员联合提出《TRACE 法案》，要求 GitHub、Hugging Face 等代码与模型托管平台对上传或下载涉及中国、伊朗、朝鲜等“受关注国家”的 AI 模型、智能体及黑客工具，或能力规模超过美国商务部所定门槛的模型的用户，进行 KYC 身份核验与登记。未履行义务的平台最高可被罚款 5 万美元，违规个人最高可被罚款 1 万美元。 若法案最终通过，出口管制式的身份核验将被嵌入开源 AI 开发的日常流程，GitHub、Hugging Face 等平台可能从相对中立的托管服务转变为必须筛查用户的“把关人”。这将提高全球研究者与独立开发者的使用门槛，并为监管开放权重模型的分发树立先例。 触发义务的标准主要有两条：一是与指定的外国对手或黑客工具类别相关，二是模型能力达到美国商务部设定的门槛，这与现行以算力（FLOPs）为基准的出口管制思路相呼应。该法案目前仅为提案，仍需经国会两院通过并由总统签署后才能生效。

telegram · zaihuapd · 12月10日 13:22

**背景**: KYC（“了解你的客户”）是金融业常见的合规做法，要求机构在提供服务前核实客户身份。Hugging Face 是规模最大的 AI 模型与数据集开放托管平台，GitHub 则承载了全球大部分开源代码，二者处于开放 AI 资源流通的中心位置。美国现有的出口管制已限制先进 AI 芯片以及超过特定算力阈值的前沿模型转移，但此前并未要求对普通模型下载进行身份核验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/">Hugging Face – The AI community building the future.</a></li>
<li><a href="https://www.mindstudio.ai/blog/ai-model-export-controls-claude-fable-5-shutdown-explained">AI Model Export Controls Explained: What the Claude... | MindStudio</a></li>

</ul>
</details>

**社区讨论**: 部分开源社区开发者在论坛上表达了担忧，认为该要求会抬高个人研究者的参与门槛，并影响开源生态的自由流通。此外，拥有 GitHub 的微软公司总裁布拉德·史密斯在前一日发表演讲，建议对前沿算力实施 KYC 身份核验，这一表态被视为对类似监管思路的呼应。

**标签**: `#AI policy`, `#open source`, `#KYC regulation`, `#export controls`, `#AI governance`

---

<a id="item-4"></a>
## [《时代》周刊将 Anthropic CEO 达里奥·阿莫代伊评为 2026 年度人物](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/?utm_source=twitter&amp;amp;utm_medium=social&amp;amp;utm_campaign=editorial&amp;amp;utm_content=101226) ⭐️ 8.0/10

《时代》周刊 12 月 10 日宣布，Anthropic 联合创始人兼首席执行官达里奥·阿莫代伊当选 2026 年度人物，并将登上 12 月 28 日刊的封面。同一则消息还称，Anthropic 已完成 1.5 万亿美元规模的 IPO，约 5300 名员工因此获得巨额财富，而阿莫代伊与另外 6 名联合创始人各自承诺把所持 Anthropic 股权的 80% 捐给慈善事业。 如果消息得到证实，把“年度人物”头衔与万亿美元级别的上市放在一起，意味着 AI 实验室已成为这一年最具决定性的经济与文化力量；同时也让 Anthropic 跻身于创始人承诺捐出大部分个人财富的少数公司之列。这一结果会直接影响 Anthropic 的员工、投资方以及 OpenAI、谷歌等竞争对手，并为该公司“安全优先”的定位提供一个极为显眼的大众传播平台。 这些数字来自一则通过 Telegram 传播的简短社交媒体消息，并未获得独立证实；而且其措辞把 IPO 规模与公司估值混为一谈——1.5 万亿美元的上市规模将远超以往任何一次 IPO，而 IPO 通常只募集公司总价值的一小部分。在 Anthropic、TIME 或监管文件予以印证之前，读者应把 IPO 与慈善捐赠的细节视为未经核实的信息。

telegram · zaihuapd · 12月10日 13:56

**背景**: 《时代》周刊自 1927 年起每年评选“年度人物”，该称号授予被认为对当年事件影响最大的人或群体——无论影响是好是坏——并非荣誉或背书。Anthropic 是一家 AI 公司，由达里奥·阿莫代伊与达妮埃拉·阿莫代伊兄妹等前 OpenAI 研究员于 2021 年创立，开发 Claude 系列大语言模型，并以 AI 安全研究作为核心卖点，获得了亚马逊和谷歌的大额投资。IPO 即首次公开募股，指一家私营公司把股份在公开交易所挂牌、向公开市场投资者募集资金的过程。

**标签**: `#Anthropic`, `#Dario Amodei`, `#TIME Person of the Year`, `#AI industry`, `#IPO`

---

<a id="item-5"></a>
## [Cloudflare 将于 2027 年 1 月 2 日起在比利时停止提供 1.1.1.1 公共 DNS 服务](http://1.1.1.1/) ⭐️ 8.0/10

Cloudflare 宣布自 2027 年 1 月 2 日起在比利时停止提供 1.1.1.1 公共 DNS 解析服务，届时 IP 定位在比利时的用户将无法通过该服务解析域名。此举源于布鲁塞尔法语商业法院应 DAZN 和 The 12th Player 的请求作出的裁定，要求 Cloudflare、谷歌和思科在公共 DNS 层面屏蔽涉嫌侵权网站，违者每日罚款 10 万欧元；Cloudflare 表示已提起上诉。 这是少数几起大型中立 DNS 服务商宁可从一个国家整体撤出公共服务、也不愿遵守网站屏蔽令的案例之一，为 DNS 层面的过滤义务如何适用于第三方解析器树立了先例。若其他法院效仿，可能加速互联网碎片化，并促使用户转向加密 DNS 或其他替代解析服务，对网络中立性和信息自由获取产生直接影响。 该裁定针对的是公共递归解析器而非单个网站，每日 10 万欧元的罚款按不合规天数累计，这也是 Cloudflare 选择整体撤出而非做小范围屏蔽的原因。影响范围仅限于 IP 定位在比利时的用户，生效日期为 2027 年 1 月 2 日，在上诉进行期间留出约一年的缓冲期；谷歌和思科同样被列入该裁定，但尚未宣布类似的撤出决定。

telegram · zaihuapd · 12月10日 15:04

**背景**: 1.1.1.1 是 Cloudflare 与 APNIC 合作于 2018 年 4 月 1 日推出的免费公共递归 DNS 解析器，负责把人类可读的域名转换为 IP 地址，并支持 DNS over HTTPS（DoH）和 DNS over TLS（DoT）来加密查询。由于它是任何用户都可自行配置的第三方解析器，在解析器层面屏蔽某个网站实际上等于切断了该地区所有使用者的访问，这也是版权方日益把矛头从运营商转向 DNS 服务商的原因。DNS 层面的屏蔽是常见的反盗版与审查手段，但其有效性和正当性一直存在争议，因为这种手段较为粗糙、用户更换解析器即可绕过，且容易造成误伤式的过度屏蔽。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/1.1.1.1">1 . 1 . 1 . 1 - Wikipedia</a></li>
<li><a href="https://developers.cloudflare.com/1.1.1.1/">1 . 1 . 1 . 1 ( DNS Resolver) · Cloudflare 1 . 1 . 1 . 1 docs</a></li>
<li><a href="https://www.privacyguides.org/en/dns/">DNS Resolvers - Privacy Guides</a></li>

</ul>
</details>

**标签**: `#DNS`, `#Cloudflare`, `#internet-policy`, `#censorship`, `#net-neutrality`

---

<a id="item-6"></a>
## [Kimi 将发首款轻量级 Flash 模型，已完成平头哥等国产芯片推理适配](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

据《晚点 LatePost》独家报道，月之暗面（Kimi）近期将发布首款轻量级 Flash 模型，目前已有体验版。该模型的激活参数仅为旗舰 K3.1 Pro（总参数 2.8 万亿、激活参数 1040 亿）的几分之一，目标是对标 DeepSeek 同类模型的推理速度与低成本，并尽可能保留 K3 的核心能力。 此次发布表明月之暗面正在加入“低成本、高速度推理档位”的竞争，即以极低的成本提供接近旗舰水平的能力，这与 DeepSeek 相关模型的策略相似。同样值得关注的是，该模型已完成对阿里平头哥等国产加速卡的适配，这不仅壮大了中国国产 AI 芯片生态，也让实验室在模型推理服务上有了英伟达硬件之外的可行替代方案。 除平头哥芯片外，该 Flash 模型据称也能在英伟达 H 系列芯片上高效运行，从而腾出更多 B 系列算力用于训练下一代旗舰模型。报道并未披露该模型的架构、具体激活参数量或基准测试数据，月之暗面与芯片合作方也都尚未公开确认上述消息。

telegram · zaihuapd · 12月10日 10:49

**背景**: Kimi K3.1 Pro 是月之暗面目前的旗舰模型，属于 3 万亿参数级别的开源权重模型，采用混合专家（MoE）架构：总参数达 2.8 万亿，但每个 token 仅激活约 1040 亿参数，因此推理成本远低于参数规模所暗示的水平。“Flash” 这一命名因谷歌 Gemini Flash 系列而流行，通常指更小或激活更稀疏、主打低延迟与低成本的模型变体。平头哥是阿里巴巴旗下的芯片设计部门，正在推进国产 AI 加速卡的产品路线图；由于英伟达最高端的 GPU 受美国对华出口管制限制，这类国产芯片正越来越多地被用作替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tianliaos.com/post/kimi-k3-open-source-model-deep-dive">Kimi ...</a></li>
<li><a href="https://news.mydrivers.com/1/1123/1123564.htm">真武M890只是开胃菜！阿里 平 头 哥 首曝路线图：V900+J900两年两代</a></li>
<li><a href="https://post.smzdm.com/p/aww7v75m/">真武M890只是开胃菜！ 阿里 平 头 哥 首曝路线图：V900+J900...</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#LLM inference`, `#Kimi/Moonshot`, `#domestic AI chips`, `#model efficiency`

---

<a id="item-7"></a>
## [消息称 DeepSeek 拟登陆科创板，目标估值约 2500 亿美元](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) ⭐️ 7.0/10

路透社 12 月 10 日援引知情人士称，DeepSeek 计划在 2027 年 2 月 6 日前提交上海科创板上市申请，目标估值约 2500 亿美元。知情人士预计，若监管审核加快，公司有望在 2027 年年中上市，但时间表和估值均尚未敲定。 若以约 2500 亿美元估值上市，这将成为全球规模最大的 AI 相关 IPO 之一，对中国本土 AI 产业是一个强烈信号，也让公开市场投资者得以直接持有这家国内旗舰大模型公司的股份。这同时将检验科创板的估值承载能力能否支撑如此体量的公司，并可能促使更多中国 AI 初创企业选择境内而非香港或纽约上市。 该报道仅有单一信源且未获官方确认，2500 亿美元是目标估值而非确定定价——值得注意的是，DeepSeek 在 2026 年 10 月完成一轮融资后的估值超过 6000 亿元人民币（约 900 亿美元），这意味着 IPO 目标估值远高于其上一轮私募估值。路透社还指出，申报日期与最终上市窗口取决于监管机构的审核速度。

telegram · zaihuapd · 12月10日 12:15

**背景**: DeepSeek 是一家中国 AI 研究公司，因发布 DeepSeek-V3 以及主打推理的 DeepSeek-R1 等开放权重大语言模型而为全球所知，这些模型以远低于西方领先模型的训练成本取得有竞争力的表现。科创板是上海证券交易所设立的科技板块，于 2019 年推出，旨在为创新型企业提供比主板更灵活的公开融资渠道，并允许未盈利企业上市。该板块面向硬科技企业，对个人投资者设有 50 万元资产加 24 个月交易经验的门槛，反映其较高的风险特征。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/JNL1SFCE05562Q9E.html">爆肝 36 小时，关于 DeepSeek ，看这一篇文章就够了！</a></li>
<li><a href="https://china.cnr.cn/yaowen/20190703/t20190703_524677249.shtml">[问答 科 创 板 ] 科 创 板 投资者门槛高 高在哪里？_ 央广网</a></li>
<li><a href="https://www.jfdaily.com/sgh/detail?id=1509292">DeepSeek ，你也太懂金山了吧！_ 上观新闻</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#IPO`, `#AI industry`, `#China tech`, `#STAR Market`

---

<a id="item-8"></a>
## [长江存储计划在武汉新建四座工厂，产能将扩至第 7 工厂](https://equity.jiji.com/market_watch/2026120800504) ⭐️ 7.0/10

据日本财经媒体援引多名知情人士报道，中国最大的 NAND 型闪存厂商长江存储科技（YMTC）计划在武汉新建四座工厂，新工厂将自 2027 年起陆续建成投产，使其工厂总数最多增至第 7 座。 若该扩产计划如期推进，长江存储新增的产能可能显著改变全球 NAND 闪存的供给格局，并对存储价格形成下行压力，铠侠控股等厂商可能因此受到冲击。这也表明，尽管面临先进芯片制造设备的出口管制，这家中国存储旗舰企业仍在继续扩大规模。 报道披露的细节有限，仅提到四座工厂将建在武汉、自 2027 年起分阶段建成，并未公布投资金额、晶圆产能或堆叠层数等技术参数。长江存储的技术特色是 Xtacking 架构，而在现行出口管制下，其扩产仍取决于能否获得所需设备。

telegram · zaihuapd · 12月10日 15:53

**背景**: 长江存储于 2016 年 7 月在武汉成立，是一家专注于 3D NAND 闪存的集成器件制造商（IDM），并不涉及 DRAM 业务。NAND 闪存是一种非易失性存储技术，广泛应用于固态硬盘、存储卡、U 盘和智能手机，其优势在于高密度、低成本，但每个存储块的擦写次数相对有限。全球 NAND 市场长期由三星、SK 海力士（Solidigm）、铠侠和美光等少数厂商主导，因此中国厂商的大规模扩产对价格的影响备受关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ymtc.com/en/intro.html">Company Profile- YMTC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NAND_flash_memory">NAND flash memory</a></li>

</ul>
</details>

**标签**: `#YMTC`, `#NAND flash`, `#semiconductor manufacturing`, `#China tech`, `#supply chain`

---

<a id="item-9"></a>
## [Anthropic 结束 Claude Duet 研究预览，向 150 多个国家开放](https://x.com/claudeai/status/2131090969177334183) ⭐️ 7.0/10

Anthropic 宣布办公智能体 Claude Duet 结束研究预览阶段，取消排队机制，直接向 150 多个国家的 Pro、Max、Ultra 和 Team 订阅用户开放。Duet 可以查看已连接的邮箱、日历等工具，无需用户下达明确指令即可主动着手处理任务。 这标志着 Anthropic 正从对话式助手转向可自主行动的“常驻型”主动智能体，与 OpenAI、Google 和微软的同类办公智能体产品正面竞争。无需排队、覆盖四档付费订阅的大范围开放，意味着大量既有订阅用户会默认获得智能体自动化能力，可能迅速改变知识工作者处理邮件、会议和行政事务的方式。 Duet 的主要能力包括每日晨间简报、会议准备、提醒用户可能遗漏的事项，以及为交给它的工作起草初稿，同时覆盖业务行政事务和处理仪表盘等大型文件等场景。其主动性依赖于用户连接邮箱、日历等外部工具，而且该能力刚刚走出研究预览阶段，具体行为与防护机制可能仍会持续调整。

telegram · zaihuapd · 12月10日 18:51

**背景**: AI 智能体（agent）指的是能够代替用户在外部软件中执行多步操作的系统，而不只是在聊天窗口里回答问题。所谓“主动型”智能体则更进一步，无需用户提示就会自行发起工作，例如在夜间扫描日历和收件箱、为早上生成简报。“研究预览”是厂商在正式发布前用于小范围测试可靠性与安全性的早期访问阶段，结束研究预览意味着 Anthropic 认为 Duet 已经足够稳定，可以面向大规模付费用户提供。Claude Duet 属于 Claude 订阅体系，其中 Pro、Max、Ultra 和 Team 代表价格逐级提高的不同档位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/product/claude-duet">Claude Duet | Proactive AI agent for work</a></li>
<li><a href="https://www.datacamp.com/blog/claude-duet">Claude Duet : Anthropic &#x27;s AI Agent That Messages You... | DataCamp</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI agents`, `#product launch`, `#AI productivity`

---

<a id="item-10"></a>
## [信通院 12 月大模型测试：Claude 居首，MiniMax M4 为前十唯一国产模型](https://finance.sina.com.cn/tob/2026-12-10/doc-inkcrnar8892524.shtml) ⭐️ 6.0/10

中国信通院发布 2026 年 12 月“方升”大模型基准测试结果，Anthropic 的 Claude Fable 5.2 以 70.95 分位居综合能力榜首，OpenAI GPT-6.2 Astra 紧随其后，谷歌 Gemini 4 Carbon 排在 GPT-6.2 Astra 之后。MiniMax M4 以 61.5 分排名第 10，是前十名中唯一的国产模型。 来自工信部直属研究机构的官方基准测试提供了相对标准化的前沿模型对比，也凸显出目前进入全球第一梯队的国产模型仍然很少，这可能影响企业选型以及关于国产 AI 差距的政策讨论。 此次测试覆盖 30 余个国内外大模型或智能体，共进行 132 次评估；信通院称科研级复杂推理代表性成绩为 54.8%，前沿探索级推理仅 3%，表明模型仍存在能力瓶颈。

telegram · zaihuapd · 12月10日 07:45

**背景**: 中国信通院是工业和信息化部直属的研究机构，其“方升”大模型基准测试是国内针对大语言模型的评测体系之一。这类基准测试通过推理、编程、智能体等任务给模型打分，为企业选型和政策制定提供参考。MiniMax 是 M4 背后的中国 AI 初创公司，于 2026 年 12 月 3 日发布该模型，称其是原生多模态旗舰模型，总参数 2.74 万亿，单 Token 激活 660 亿参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_10_911898.shtml">DeepSeek寻求明年IPO，估值或超阿里巴巴</a></li>
<li><a href="http://sh.people.com.cn/n2/2026/1204/c134768-41770350.html">国产 大 模 型 再迎新进展 MiniMax M 4 发布</a></li>

</ul>
</details>

**标签**: `#LLM benchmarks`, `#AI evaluation`, `#Claude`, `#GPT`, `#MiniMax`

---