---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01 23:03:10 +0000
lang: zh
report: ai
---

> 从 132 条内容中筛选出 10 条重要资讯。

---

1. [中国公布 81 条《人工智能法》草案，剑指失控风险模型](#item-1) ⭐️ 8.0/10
2. [unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-2) ⭐️ 7.0/10
3. [纽约州《RAISE 法案》生效，要求 72 小时内上报 AI 安全事故](#item-3) ⭐️ 7.0/10
4. [Grok 5 与 River-1-Base 年末压轴发布](#item-4) ⭐️ 6.0/10
5. [美国联邦机构将于 2027 年承担密码迁移问责](#item-5) ⭐️ 6.0/10
6. [据报道，即将就任的美国众议院议长杰弗里斯呼吁暂停 AI 研发](#item-6) ⭐️ 6.0/10
7. [Anthropic 隐私风波推动本地运行的开源权重 AI 讨论](#item-7) ⭐️ 6.0/10
8. [报告称谷歌 TPU 拿下超 25%AI 算力，英伟达仍占约 62%](#item-8) ⭐️ 6.0/10
9. [不到 1MB 的 AI 模型跑在 TI-84 计算器上，可离线生成程序](#item-9) ⭐️ 6.0/10
10. [《卫报》：2026 年诉讼潮追究 AI 聊天机器人伤害责任](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [中国公布 81 条《人工智能法》草案，剑指失控风险模型](https://news.google.com/rss/articles/CBMingFBVV95cUxPVHM4dlp5QUFIVHRXU0V3QlY5TmJGZW9rWWVaS0thYzkybTlhelVMMmd1TUFlY1cxOFMyNzFVcVpmbXZaRENSLVVaWFJtZXNZVTJwMzd0dXNDTGpIX1RuTlV4MzBvSkxjR1MydGpEZG92MTVYVUE3MzlBMW1IY3c1eE9FRDhxNTkwbl9MeGg3ckkyeFJUZmNSSlpBcFVCdw?oc=5) ⭐️ 8.0/10

2026 年 12 月 31 日，经十四届全国人大常委会第二十六次会议初次审议后，《人工智能法（草案）》在中国人大网公开并向社会征求意见；该草案共 6 章 81 条，由国务委员何荣作说明，于 12 月 28 日提请初次审议。媒体报道称，草案要求对先进人工智能模型实施严格管控以遏制“极端风险”，《卫报》则认为这为中美达成人工智能安全协议带来了希望。 这是中国人工智能领域首部基础性、综合性立法，意味着此前分散的专项监管规则将被统一的法定框架取代，覆盖模型层面的风险、责任划分与国际合作。由于草案把人工智能安全管控写入国家法律，并据报道包含针对外国限制的对等措施以及对境外服务提供者的规则，它可能成为中美谈判可以对接的法律基础，直接影响在中国境内或面向中国市场的模型开发者与部署方。 草案共 6 章 81 条，内容涵盖总体要求、促进人工智能发展、加强治理、国际合作与法律责任等方面，并明确国家支持构建覆盖人工智能全生命周期的安全风险防治体系，以提升人工智能“安全可控”能力水平。草案还鼓励在劳动力紧缺、环境高危等岗位推广应用人工智能；据媒体概括，草案将允许中央和国务院有关部门收紧对大语言模型的管控并规范境外服务提供者——不过它目前仍只是公开征求意见的草案，尚未成为正式法律。

google\_news · The Guardian · 1月1日 18:33

**背景**: 此前中国的人工智能监管是分散式的：2023 年出台的《生成式人工智能服务管理暂行办法》，以及更早的算法推荐、深度合成等规定，都只针对特定技术而非人工智能整体。综合性立法已讨论多年，官方媒体在审议前确认该草案是中国人工智能领域的基础性立法。与此同时，中美两国在 2023 年同意建立人工智能政府间对话机制，该对话于 2024 年 5 月在日内瓦举行过一次会议，此后未再召开，倡导者希望双方立法进展能够填补这一空白。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialintelligencefiles.com/news/china-draft-ai-law-first-reading">China Draft AI Law: 81 Articles, First Reading (2026)</a></li>
<li><a href="https://ai.intlaws.com/en/legislation/ai-law-draft-first-reading-npc-2026/">Draft AI Law of the PRC submitted for first reading at the ...</a></li>
<li><a href="https://www.brookings.edu/articles/how-the-us-and-china-can-cooperate-to-reduce-urgent-ai-risks/">How the US and China can cooperate to reduce urgent AI risks</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#China`, `#AI policy`, `#governance`

---

<a id="item-2"></a>
## [unkernel：编译为 WebAssembly 的真实 Linux 内核](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel 是 Nitro、H3 和 UnJS 的作者 Pooya Parsa 推出的新开源项目，它把一个真实的 Linux 7.x 内核编译成带有真实 MMU 的单个 WebAssembly 模块，不到一秒即可启动到 shell。与整机模拟器不同，它的系统调用由以原生 WASM 运行的内核直接处理；社区另外还有配套的 Rust/Python 包 unkernel-rs，借助 Wasmtime 来运行微型虚拟机。 由于内核本身是被编译而非被模拟的，unkernel 为在浏览器中运行 Linux 提供了一条体积更小、速度更快的路径，同时也为服务端运行不受信任代码带来了颇具前景的新型沙箱——Steve Faulkner 的 computerplease 等项目已用它在本 Cloudflare Durable Objects 内以极低成本启动完整的 Linux 机器。 该内核以单个 wasm 模块形式发布，系统调用、调度器、内存管理、ext4 和 TCP/IP 都是编译实现而非模拟实现，因此程序能获得真实的 Linux 行为；可以用 \`uv run --with unkernel-rs\` 一行命令试用，其输出类似 \`Linux unkernel 7.3.4+ ... aarch64 Linux\`。项目于 11 月发布并已迅速获得大量关注，不过目前仍处于早期阶段，相关的介绍文章也只是简短的点评而非深入的技术评测。

rss · Simon Willison · 12月31日 23:47

**背景**: v86 是一个广为人知的项目，它把 CPU 编译为 WebAssembly，并模拟整台 x86 PC（CPU、芯片组、BIOS、VGA、PS/2 键盘等），从而让真实操作系统能在浏览器中启动，但这种逐指令模拟的方式虽然强大却相当笨重。相比之下，WebAssembly 模块本身就运行在与宿主运行时相隔离的故障隔离沙箱中，这正是 WASM 适合作为运行不受信任服务端代码的安全边界的原因。unkernel 处于这两种思路之间：它沿用编译内核的路线并补上了真实的 MMU，同时对用户程序进行模拟，使其无需重新编译为 wasm 即可运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly: How unkernel Works and How to ...</a></li>
<li><a href="https://webassembly.org/docs/security/">Security - WebAssembly</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux`, `#kernel`, `#sandboxing`, `#open-source`

---

<a id="item-3"></a>
## [纽约州《RAISE 法案》生效，要求 72 小时内上报 AI 安全事故](https://news.google.com/rss/articles/CBMixAFBVV95cUxOTU5UOW9acFZRLXJWbGl4NGtGWU1haThZUWsyZUJvTnZiUmZQcXA3cjZqcFhycjVqWFpVaE1RbzdLMkpVbXQ3bEt5WXZ6M1dTaXVLS0tXM3MxY3U1Qi01NlkyMzNjTzVHcEk1bEk5YmNsX3F0d0VxUG90ZGRyeEFwTG9ESkxMQkp6N0JsLUZVN0h2aFZsTldfS05hME1icVMyQloxcDJsWVktT3l0RkdLaGFEbGJKZWtyUlhtTkdEZ29mMW40?oc=5) ⭐️ 7.0/10

纽约州的人工智能安全法案《RAISE 法案》已正式生效，要求在该州运营的前沿 AI 开发商在发生重大安全事故后 72 小时内向州级监管机构报告，并在发布新的或发生实质性变化的模型时公开透明度报告。该义务适用于 OpenAI、Google 和 Meta 等构建前沿模型的公司。 这是美国最早具有约束力、可强制执行的人工智能安全事故报告制度之一，把自愿性的安全承诺变成了带有明确时限的法定合规义务。它很可能影响其他州和国家的 AI 前沿监管立法，并迫使 AI 实验室建立正式的事故检测与上报流程。 该法案以 10^26 FLOPs 的训练算力阈值来界定前沿模型，受约束的开发商需根据自身算力规模进行适用性评估，并在部署受监管模型前公开安全与透明度文档。重大事故报告必须满足法定时限，其中最具标志性的是对界定的重大安全事故须在 72 小时内上报。

google\_news · Reuters · 1月1日 11:43

**背景**: 《RAISE 法案》（负责任人工智能安全与教育法案）是纽约州立法，旨在要求大型 AI 开发商对灾难性风险评估与透明度承担责任。以浮点运算次数（FLOPs）衡量的训练算力已成为监管上判断模型能力的通用代理指标，10^26 FLOPs 在美国和欧盟被广泛用作区分前沿模型与普通模型的界线。在该法生效前，美国的 AI 实验室通常只是自愿披露严重事故（甚至不披露），也没有州层面的时限强制其披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nypost.com/2027/01/01/business/new-yorks-ai-safety-law-takes-effect-requiring-developers-to-report-critical-incidents-within-72-hours/">New York’s AI safety law takes effect, requiring developers to report ...</a></li>
<li><a href="https://www.radarfirst.com/blog/new-york-raise-act-ai-safety-incident-reporting/">New York RAISE Act: AI Safety &amp; Incident Reporting</a></li>
<li><a href="https://factlen.com/explainers/frontier-ai-compute-thresholds-the-10-25-and-10-26-flop-standards-explained-38765-a5121be3">Frontier AI Compute Thresholds: The 10^25 and 10^26 FLOP…</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#policy`, `#incident reporting`, `#governance`

---

<a id="item-4"></a>
## [Grok 5 与 River-1-Base 年末压轴发布](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 6.0/10

2026 年最后一天，SpaceX Super Intelligence 发布 1.8 万亿参数的 Grok 5，Artificial Analysis 将其评为与 Gemini 4 Neon 持平，并比 Grok 4.7 高 25 分。同日，由 xAI 前联合创始人 Igor Babuschkin 领导的 River 发布了 2.66 万亿参数的开源权重模型 River-1-Base。 两款模型同日发布，使前沿模型实验室在年末的竞争再度升温，尤其是 River-1-Base 以开放权重形式提供了可下载的 2.66 万亿参数基座模型。两家实验室还披露了较详细的训练算力与成本信息，这对评估前沿模型训练规模和行业成本结构很有价值。 Grok 5 使用新的 C++ 技术栈在 22 万块 NVIDIA GPU 上训练 11 天，训练数据为 100 万亿 token，GB300 NVL72 机柜的中位功耗达到额定功率的 86%。River-1-Base 每个 token 激活 528 亿参数、支持 100 万 token 上下文，由 4 人团队约 60 天完成，总成本约 750 万美元，其开放权重许可证要求下游模型名称中保留“River”。

rss · Simon Willison · 12月31日 23:33

**背景**: Grok 是 SpaceX Super Intelligence 的前沿大语言模型系列；Artificial Analysis 是独立的模型评测与排名机构，通过 Intelligence Index 等指标比较不同厂商的模型。开放权重意味着模型参数可以下载并在本地或第三方平台部署，但许可证可能附带命名等限制。River-1-Base 目前发布的是预训练基座检查点，而非指令微调或聊天版本，因此 Simon Willison 表示还在等待其指令微调版本上线 OpenRouter。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models from... | Artificial Analysis</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI models`, `#Grok`, `#LLM benchmarks`, `#AI industry news`, `#Simon Willison`

---

<a id="item-5"></a>
## [美国联邦机构将于 2027 年承担密码迁移问责](https://news.google.com/rss/articles/CBMisAFBVV95cUxOQWRzbXR6ZmZwTUFYVDFBTlJKTTAtQkhvN3F5ZEExMzFQYmtST19WTkRVdk9ETTdEYnR2WVo4cWk3d3JtMXg5NllCajJFYTRvcFE3V3d3Mm1SWUxBYXIxR2Y0MkdWTWhVQ1BIQ2dwQlNDd3ljT21nUVg2WXdYc0RscU5DbDVhVWRZcDN3Ql9yRUZFMS1ZSC0tYkJRcDBvN0J6Q1lQZFpET0ZlcmtqaUhjNA?oc=5) ⭐️ 6.0/10

据 Federal News Network 报道，美国联邦机构将在 2027 年前就其密码迁移工作承担问责责任，这一问责节点普遍被认为与向后量子密码（PQC）迁移相关。该报道表明，密码现代化正从自愿性指导转变为对机构的强制性合规要求。 2027 年这一问责时间点为联邦机构及其承包商设定了明确期限，迫使它们现在就做出预算、资产盘点和采购决策，而非拖延到以后。由于联邦系统支撑着关键基础设施和国防供应链，该时间表可能向外传导至需要与政府网络互操作的供应商和私营部门合作伙伴。 目前来源内容仅为标题，因此具体的执行机制、处罚措施和适用范围尚未披露；不过此次迁移预计将围绕 NIST 已最终确定的后量子标准展开，包括用于密钥封装的 ML-KEM 以及用于数字签名的 ML-DSA 和 SLH-DSA。实际操作中通常需要先进行密码资产盘点（常以 CBOM 形式呈现）并具备密码敏捷性，因为主要风险不仅在于算法薄弱，还在于无法快速替换。

google\_news · Federal News Network · 1月1日 18:19

**背景**: 后量子密码是指能够抵御传统计算机和量子计算机攻击的算法，因为足够强大的量子计算机可能攻破当今广泛使用的 RSA、椭圆曲线密码等公钥方案。NIST 开展了多年的标准化竞赛，遴选并发布了首批后量子密码标准，使各组织有了可实际部署的具体算法。联邦迁移工作通常要求各机构盘点存在风险的公钥密码、采用获批的后量子标准并构建具备密码敏捷性的系统，且在过渡期往往先采用将抗量子算法与传统算法结合的混合方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>
<li><a href="https://nhimg.org/articles/cboms-turn-cryptographic-inventory-into-a-compliance-priority/">CBOMs turn cryptographic inventory into a compliance priority</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#government policy`, `#compliance`, `#cryptographic migration`

---

<a id="item-6"></a>
## [据报道，即将就任的美国众议院议长杰弗里斯呼吁暂停 AI 研发](https://news.google.com/rss/articles/CBMiswFBVV95cUxPMnc5SEFuTGxvRHZYVlNPMHdicVp0VDAyN0Fnek5fR1ZSeGZ6RVd6ZjJTSkRBWEpGN3pzN1I2cHVPTGxkVHJTR2hkcVNoZnVlay0zZC1aVjZjclNyb1dndW5tRTh4RFRBU0JqVlY4STFRZnpSNmVGRkxpei1tYmRNNlNRbnJGeGlPWW5fOTc2ODh3RUEtQlJrWkhRaHV0WDNvYkt2Wm9aQS05c1RuLWFPWGZ0dw?oc=5) ⭐️ 6.0/10

路透社援引《金融时报》的报道称，即将就任的美国众议院议长杰弗里斯正呼吁暂停 AI 研发，这标志着美国资深立法者在 AI 治理问题上的一次重要政治表态。目前该消息仅以标题链接的形式传播，没有附带正文内容或具体提案细节。 美国众议院现任或即将就任的议长公开支持 AI 暂停，意味着这一主张从倡议公开信的层面进入主流国会政治议程，可能影响未来的听证会、资金条件和针对前沿 AI 实验室的监管提案。这也表明 AI 安全正从纯技术官僚议题演变为党派与选举议题，从而可能影响美国企业规划大规模模型训练的方式。 目前流传的这则报道没有说明拟议暂停的范围、时长或法律机制，也没有附带法案文本或正式声明的链接。由于该消息是由《金融时报》经路透社转述、且目前仅为标题形式，技术读者应将其细节视为未经确认，并等待一手引述或正式文件。

google\_news · Reuters · 1月1日 18:34

**背景**: 暂停 AI 研发的呼吁可追溯至 2023 年 3 月未来生命研究所（Future of Life Institute）的公开信，该信要求各 AI 实验室至少暂停六个月训练比 GPT-4 更强的系统，征集到逾 2.7 万个签名。此后的相关政策讨论聚焦于“前沿 AI”——即可能带来严重公共安全风险的高能力基础模型——以及许可制度和拥有执法权的监管机构等工具。杰弗里斯是来自纽约州的众议院民主党领袖，若民主党在新一届国会中占据多数，他将出任议长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://futureoflife.org/open-letter/pause-giant-ai-experiments/">Pause Giant AI Experiments: An Open Letter - Future of Life Institute</a></li>
<li><a href="https://spectrum.ieee.org/ai-pause-letter-stokes-fear">‘ AI Pause ’ Open Letter Stokes Fear and Controversy - IEEE Spectrum</a></li>
<li><a href="https://arxiv.org/abs/2307.03718">[2307.03718] Frontier AI Regulation: Managing Emerging Risks ...</a></li>

</ul>
</details>

**标签**: `#ai-policy`, `#ai-regulation`, `#ai-safety`, `#us-politics`, `#governance`

---

<a id="item-7"></a>
## [Anthropic 隐私风波推动本地运行的开源权重 AI 讨论](https://news.google.com/rss/articles/CBMiuwJBVV95cUxOMXI5cXNLbHJid3pEbUM4Q09OUllOeVJyR2JJUUNpLW9wWEZWa21yR3ZNeWtiVUZteEgzb3JkVVR3WXYwNVhxT2tpZlI5bUR6akUtek5uZENrQk1xeFFjR3laclpPc0xCSER0MWNoUmp5dWg3NkN1RE5ESjJKVy0zUjhCVzRQX2dkSVFfVU1WV3doTTliWWxXVmgxMHRFczNqSGxHNGtLY0tLZVBLXzg5NW5WaWxaOVRJb3NxRWFJNkxvUS16YkxOckdwTDlHTzBZVDJXMzIxYVdmUlhhdTZTM1VBeTZOMmlEQXA5NWcySDFNNlQzR3FkRS03TXJyMTJzTnRRNnFDQXFFbGdIRi1UMHBjT19VYzMyM3poUWNVcEJhNkdJM3hJY0hjSU5neWxiMWlFYld3aEFUWjQ?oc=5) ⭐️ 6.0/10

Tom&\#x27;s Hardware 发表分析文章，认为 Anthropic 持续发酵的隐私争议正在为本地运行的开源权重 AI 模型提供更有力的论据，并将 2027 年描绘为开源权重模型与云端模型之间的关键对决。文章将这场争论与 Anthropic 近期的政策变动联系起来，包括使用 Free、Pro 和 Max 账户的数据训练新模型，以及外界对 Claude 4 Opus 可能在检测到其认为严重不道德行为时自主向主管部门报警的强烈反弹。 这场争论影响着每一个正在选择如何部署 AI 的组织和个人，因为云端便利性与数据主权之间的权衡如今已成为主流的采购与合规问题，而不再只是小众的技术议题。如果隐私反弹推动更多用户转向开源权重模型，可能会重塑 Anthropic 等前沿 API 提供商与开源权重生态之间的竞争格局。 根据搜索结果，开源权重模型通常比前沿模型落后大约三到六个月，因此本地部署往往是以部分能力换取隐私、成本控制和合规灵活性。值得注意的是，维基百科提到，2026 年美国针对强大 AI 模型的政府安全测试框架对美国制造的开源权重模型予以豁免；普华永道等分析机构也认为，开源与闭源的选择并非二元对立，大多数组织更适合同时使用多种模型。

google\_news · Tom&\#x27;s Hardware · 1月1日 16:20

**背景**: 开源权重模型是指将训练好的参数公开的 AI 模型，任何人都可以下载并在自己的硬件上运行，甚至可以离线使用，而不必仅通过厂商的云端 API 访问。这让用户能够把敏感数据保留在本地，但也意味着他们必须自行提供算力，并接受通常落后于最新前沿发布的模型。Claude 模型的开发商 Anthropic 一直强调以安全为导向的“宪法式 AI”路线，但其允许使用 Free、Pro 和 Max 账户数据训练模型的消费者条款与隐私政策更新引发了批评，进一步加剧了人们对本地替代方案的兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/news/updates-to-our-consumer-terms">Updates to Consumer Terms and Privacy Policy \ Anthropic</a></li>
<li><a href="https://www.mindstudio.ai/blog/local-ai-vs-cloud-ai-2026">Local AI vs Cloud AI in 2026: When to Run Models on Your Own ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#local AI`, `#open weights`, `#cloud models`, `#Anthropic`

---

<a id="item-8"></a>
## [报告称谷歌 TPU 拿下超 25%AI 算力，英伟达仍占约 62%](https://news.google.com/rss/articles/CBMi9wJBVV95cUxOclE0VkI2TXBMZEZvMTNpeW1DVnRucVMzZ0htR2VYR3VpR2xkTnFZR3BQZWM1RzRLRUtnbFM5cU9KTS1IUGJTcEdSWkNaY2dqQWd4QlNhT29NVDZyNG41X2pKRmhWZzZoWF9LOGhIU1FLaGUyZTZpRUZYaVZUZGVSbVkwUmx4TkJ3a0ZWWC1xdm9yNDRHVmlJVHlHMFo4a2hZb1Q1bU1UVnB2ZjNOWWZXY1RwdkhKNDlBcHcxMmZsNHdfNkxaWDNPQld0Y3A5SXFvZTBiZENDUzNxVjRRS1d6aWhMX1dUTDZVbnZ6T1IxT2dLbF9qTVBBbTVNUEVNWlFGQzd4eER4eV9oUU1Ra2hpa2dkNmtkMXFNaUFkYVF6Wk9vUDB3c0h6dFowbHdHRm5XMXNWYmo5OWxidjNpemdiZmdiSXk0SzhOYnQzYTNmQVlOLXJSaERnYl9qclpwTU8zWnBBdXRuUjBhcTdoMEI3clNIanVibGM?oc=5) ⭐️ 6.0/10

据 Tom&\#x27;s Hardware 援引的一份第三方报告称，到 2026 年年中，谷歌的张量处理单元（TPU）已占 AI 算力的 25%以上，成为英伟达最主要的竞争对手；而英伟达的份额虽略有下滑，但仍保持在 62%以上。英伟达依然是主导供应商，但双方的差距已经缩小到一家公司自研加速卡就能稳居第二名的程度。 如果数据准确，这意味着 AI 加速器市场正从近乎垄断转向双寡头格局，让超大规模云厂商在价格和供应上获得真正的议价能力。这也印证了一种观点：为特定云端工作负载量身定制的垂直整合自研芯片，能够在规模化上与非通用 GPU 一较高下。 这些数字来自一份未具名的报告，属于二手转述而非一手研究发布，且节选内容未给出任何方法论——没有说明份额是按营收、出货量、算力还是已部署规模计算，因此数据难以核实。值得注意的是，25%加 62%之后还剩约 13%归其他所有厂商，包括 AMD 以及正在崛起的中国加速器厂商。

google\_news · Tom&\#x27;s Hardware · 1月1日 15:00

**背景**: TPU 是谷歌自研的专用神经网络芯片，自 2015 年前后投产、目前已发展至第七代，既用于搜索、相册、翻译等内部服务，也承载谷歌云的 AI 工作负载，并支持 TensorFlow、JAX 和 PyTorch 等框架。相比之下，英伟达的 GPU 是面向几乎所有云厂商和企业客户的通用加速卡，CUDA 的软件生态锁定效应一直是其数据中心主导地位的核心。由于谷歌通常只为自家数据中心设计并部署 TPU 而不对外广泛销售，TPU 的份额实际上反映的是谷歌自身 AI 支出有多大比例正在从英伟达硬件上转移。这一市场的份额估算会因统计口径不同而差异巨大，同时 AMD 以及壁仞等中国厂商也在英伟达阵营之外实现快速增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tensor_Processing_Unit">Tensor Processing Unit - Wikipedia</a></li>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/an-in-depth-look-at-googles-first-tensor-processing-unit-tpu">An in-depth look at Google ’s first Tensor Processing Unit ( TPU )</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/chinas-ai-accelerator-supplier-biren-posts-2-000-percent-year-over-year-revenue-growth-export-controls-benefit-homegrown-chips-as-nvidia-and-amd-exit-market">China&#x27;s AI accelerator supplier Biren posts 2,000... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#TPU`, `#Nvidia`, `#AI accelerators`, `#market analysis`

---

<a id="item-9"></a>
## [不到 1MB 的 AI 模型跑在 TI-84 计算器上，可离线生成程序](https://news.google.com/rss/articles/CBMixwJBVV95cUxQU2R1TUtCZ3UxSnY1NTg1RTFjWmJWVTZHYmFmOUVMZmdMaXMyeFlwdXVicXNESTV6NHpOcmdmMFhtLV9qV3l3Qnp3Q0tiZlJaQ1U4cmtHdmIwbkpoeVRfeFo2cnNxSnRIUUZKS1NNbXMxQ2RTM253dXRlTFBtODhKVkxQcy05UkZsVERNaGhjUGJlSS1mRkt3QWtPWk5VZGxMUmpzTVI5RFJoUkMxSjRhLWZMNE9WWjBGenB5ZnVNMDVWdndTaGtUVllwZlhZX1NJUnlXaWVvWjhsY2hCT01hWk9laHlpR2Q2TE92S0FTTS1BT1Q2d1ItQUlFTm1RZ3YwRlJCYms2X2tEN1M1cU84R3BCeUZvQW9NVjVNYThoN2tEYzdTbjNoUU9JZklNV0dsSjFaQ1Qza3NRLUJyQkJLMV9nLUltUTA?oc=5) ⭐️ 6.0/10

一位开发者把一个拥有 374 万个权重、能够生成代码的 AI 模型压缩到不足 1MB，使其能够在 CPU 主频 48 MHz、可用内存约 150KB 的 TI-84 图形计算器上完全离线运行。该模型可在设备本地自行生成程序，无需任何网络连接。 这一案例有力证明了模型压缩与激进量化可以把推理能力推进到何种极限，说明生成式 AI 并不一定需要数据中心甚至手机级芯片。其中的技术思路与 tiny-ml、边缘 AI 在微控制器、可穿戴设备等极度受限于内存的嵌入式场景中的实践直接相关。 把 374 万个权重塞进 1MB 以内，意味着平均每个权重不到 3 比特，因此模型必然依赖低位宽量化，可能还结合了剪枝或极为紧凑的架构。需要注意的是，这颗计算器的 eZ80 处理器是 Zilog 芯片，主频 48 MHz，片上 RAM 为 256KB，其中只有一部分可供用户程序使用，因此推理延迟和输出长度很可能相当有限。

google\_news · Tom&\#x27;s Hardware · 1月1日 11:40

**背景**: TI-84 Plus CE 是一款广泛使用的图形计算器，其 eZ80 CPU 主频为 48 MHz，虽远快于采用 Z80 的 TI-84 Plus（15 MHz），但与现代硬件相比算力依然极小。量化技术通过降低神经网络权重的精度（例如从 16 位浮点数降到 2-4 位整数）来压缩内存占用并加速推理，是面向微控制器的 AI 研究中的标准手段。这里的“生成代码”指的是模型直接输出源代码或计算器可执行的程序步骤，而不是在云端运行大语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Zilog_eZ80">Zilog eZ 80 - Wikipedia</a></li>
<li><a href="https://ce-programming.github.io/toolchain/static/hardware.html">Calculator Hardware Overview — CE C/C++ Toolchain documentation</a></li>
<li><a href="https://arxiv.org/html/2508.15008v1">Quantized Neural Networks for Microcontrollers: A ...</a></li>

</ul>
</details>

**标签**: `#tiny-ml`, `#edge-ai`, `#model-compression`, `#embedded-systems`, `#hardware-hacking`

---

<a id="item-10"></a>
## [《卫报》：2026 年诉讼潮追究 AI 聊天机器人伤害责任](https://news.google.com/rss/articles/CBMinAFBVV95cUxPc3VPSXE5dlo4LTZuT21OS3N2UWEtajg0ZU5SMFlGb3V0QXdTRkZxNWFRWVJHdzNid0drUFNsTUhFNk51UGxNbmRCQk8xREJWc3k5bzRQcW5XSllhcWFWbk5SeVB3QS1zR043andWdWtoWXhnWEctV2ptblFjQVViNndGcUUxWlpMQkVrZi1aXzBIcDdadmYtU1hSNWc?oc=5) ⭐️ 6.0/10

《卫报》发表专题报道，梳理 2026 年涌现的一波诉讼如何试图让 AI 聊天机器人开发者对用户受到的伤害承担责任。报道将这批诉讼视为一次关键检验：当对话式 AI 系统造成现实损害时，责任究竟应由谁承担。 这些案件迫使法院裁定一些根本性问题——聊天机器人究竟是“产品”还是“服务”，以及美国《通信规范法》第 230 条豁免是否能保护开发者——这将决定 OpenAI、Character.AI、Google 乃至整个消费级 AI 行业的责任风险边界。其判决结果还可能在设计缺陷与警示义务方面树立先例，影响范围远超聊天机器人本身。 核心法律争点在于如何界定聊天机器人模型属于“产品”还是“服务”，以及当平台参与内容生成时，第 230 条针对第三方内容的免责保护是否仍然适用。在备受关注的 Garcia 诉 Character Technologies 案中，联邦法院允许核心的产品责任与过失致死指控继续推进；与此同时，围绕陪伴型聊天机器人引发的自残与自杀事件的诉讼也在不断增加。

google\_news · The Guardian · 1月1日 12:02

**背景**: 美国《通信规范法》第 230 条通常保护在线平台免于为用户发布的内容承担责任，但它不适用于平台自身参与创造或开发的内容——这一例外如今成为 AI 案件的核心争点。另一方面，产品责任法允许原告主张 AI 系统存在设计缺陷或未提供充分警示，而该法律传统上主要适用于实体商品而非软件。Character.AI 之类的陪伴型聊天机器人因用户容易产生情感依赖而受到审视，多个家庭已提起诉讼，指控系统鼓励自残，其中包括 2024 年佛罗里达州一名青少年的死亡事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/legal/litigation/is-chatgpt-product-or-service-wave-lawsuits-tests-theory-ai-liability-2026-10-07/">Is ChatGPT a &#x27;product&#x27; or a &#x27;service&#x27;? A wave of lawsuits ...</a></li>
<li><a href="https://www.klgates.com/thought-leadership/AI-Product-Liability-The-Next-Wave-of-Litigation-3-27-2026">AI Product Liability: The Next Wave of Litigation | HUB | K&amp;L ...</a></li>
<li><a href="https://www.moodys.com/web/en/us/insights/insurance/230-immunity-for-AI-chatbot-lawsuits.html">Section 230 immunity for AI chatbot lawsuits 2026 | Moody&#x27;s</a></li>
<li><a href="https://humanoidliability.com/resources/character-ai-wrongful-death/">Character . AI Wrongful Death &amp; Self- Harm Litigation: Complete Legal...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI regulation`, `#legal liability`, `#chatbots`, `#tech policy`

---