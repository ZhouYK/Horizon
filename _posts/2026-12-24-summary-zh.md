---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24 23:02:37 +0000
lang: zh
report: default
---

> 从 71 条内容中筛选出 5 条重要资讯。

---

1. [腾讯混元发布并开源 Hy4.1 flash，电脑操作能力显著提升](#item-1) ⭐️ 7.0/10
2. [路透社：追觅搁置港股 IPO、裁员约万人，国资输血断流后获京东纾困](#item-2) ⭐️ 7.0/10
3. [7 万星项目 DSH-Go 开发者称账号遭 GitHub 自动过滤误封，仓库 404](#item-3) ⭐️ 6.0/10
4. [安卓 QQ 9.5.5 灰度版接入金标联盟 VoIP 通话框架](#item-4) ⭐️ 6.0/10
5. [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，Go 及以上付费用户可用](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [腾讯混元发布并开源 Hy4.1 flash，电脑操作能力显著提升](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash 模型，总参数 2200 亿（含 640 亿 Engram 参数），每个 token 仅激活 120 亿，原生支持图文输入与 100 万 token 上下文窗口。该模型在 OSWorld 2.1 电脑操作基准上的任务成功率达到 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与上一代持平；旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。 OSWorld 2.1 上 74.9% 的成绩让混元跻身较强的开源电脑操作智能体行列，而这一能力正是桌面自动化与办公效率工具的核心。由于模型总参数 2200 亿但每 token 仅激活 120 亿，并以开源权重、与上代持平的价格发布，它降低了团队基于国产模型构建图形界面智能体的推理成本与获取门槛。 2200 亿总参数中包含 640 亿 Engram 参数，模型的实际效率来自 MoE 设计下每 token 仅激活 120 亿参数。开源权重已发布于 Hugging Face 与 GitHub；需要留意的是，Epoch AI 对 OSWorld 2.1 的 108 项任务抽样审核了 50 项，发现其中 36 项存在错误，因此跨实验室、跨评测框架的榜单数字应谨慎比较。

telegram · zaihuapd · 12月24日 07:34

**背景**: 混合专家（MoE）模型是一种稀疏架构，每个 token 只被路由到部分专家网络，因此总参数量的增长速度远快于单 token 的计算开销，这正是 2200 亿总参数对应 120 亿激活参数的原因。OSWorld 2.1 是一个多模态基准，它在真实虚拟机中评估智能体执行长链条桌面任务的能力，任务从修改 PowerPoint 到金融调研不等，因此常被用作真实电脑操作能力的代理指标。腾讯混元（Hy）是其大模型系列，其中“flash”代表成本优化档位，而非旗舰 Hy4 主线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent/Hy4.1-flash · Hugging Face</a></li>
<li><a href="https://epoch.ai/benchmarks/osworld-2-1/review">OSWorld 2.1 – Benchmark review | Epoch AI</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source`, `#MoE`, `#agents`, `#Tencent Hunyuan`

---

<a id="item-2"></a>
## [路透社：追觅搁置港股 IPO、裁员约万人，国资输血断流后获京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社基于约 20 名知情人士的调查报道称，中国硬件厂商追觅已搁置原计划 2027 年赴港、前轮估值约 700 亿元的 IPO，并在四个月内将员工规模从约 2.3 万人削减至约 1.3 万人（减少约 1 万人）。今年 6 月地方基金审批收紧后，累计 142 亿元的地方国资承诺出资落空，公司相继关停卫星、造车与航空业务，最终转向京东寻求纾困。 这一案例是对中国“硬科技”扩张模式的一次高关注度检验——该模式以地方政府引导基金替代市场化资本，同时也给关注港股上市的投资人敲响了公司治理的警钟。追觅的急剧收缩可能让地方政府与 IPO 承销机构对支持那些由创始人驱动、业务横跨卫星、造车与航空的集团化公司更加谨慎。 据路透社报道，追觅旗下天空工场（Sky Factory）关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业；前员工称创始人俞浩把政府资金视为“替代性收入来源”，甚至要求员工施压称“苏州政府必须免费支持我们”。俞浩此前还高调提出打造 100 万亿美元生态、卫星数量超过马斯克，并被指要求一个尚无飞机的航空部门在 2027 年 1 月 CES 前开通中美航线。

telegram · zaihuapd · 12月24日 10:17

**背景**: 地方政府引导基金是由财政资金出资、按市场化方式运作的投资载体，通常会附加“返投”要求，即基金或其被投企业必须在出资地投入资金或落地项目，以换取地方产业与税收回报。追觅以扫地机器人和清洁电器闻名，近年通过自建投资平台“天空工场创投”（Sky Factory）大举扩张到核心硬件之外；据国内基金数据平台统计，该平台管理 29 只基金、管理规模约 252 亿元，投资了数十家公司，其中不少与追觅自身存在关联关系。随着今年地方政府收紧新基金审批，这条融资通道受阻，集团现金流吃紧；京东已于 12 月 22 日发布声明宣布向追觅注资，帮助其恢复经营连续性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1024358531_99897610">追觅系背后“天空工场创投”：29只基金规模超200亿元，几乎都有地方国资...</a></li>
<li><a href="https://www.tmtpost.com/7529426.html">今年，国资LP不怕亏了-钛媒体官 方 网站</a></li>
<li><a href="https://news.qq.com/rain/a/20261222A0E8VT00">刘强 东 为何 救 俞浩于水火？_ 腾讯新闻</a></li>

</ul>
</details>

**标签**: `#China tech industry`, `#corporate governance`, `#state capital &amp; subsidies`, `#IPO`, `#investigative journalism`

---

<a id="item-3"></a>
## [7 万星项目 DSH-Go 开发者称账号遭 GitHub 自动过滤误封，仓库 404](https://x.com/cccch1mneyyyy/status/2135719558799556920) ⭐️ 6.0/10

12 月 23 日，拥有逾 7 万星标的开源项目 DSH-Go 开发者 Chimney 表示，GitHub 的自动垃圾内容过滤系统在未发送任何警告邮件的情况下封禁了他的账号，导致项目仓库随之下线、页面返回 404。他称数万名用户已无法下载、更新或克隆仓库，目前已提交恢复申请并公开请求 GitHub 人工复核。 这一事件凸显出：平台一次自动化的内容审核决定，就可能瞬间切断一个被广泛使用的开源项目的访问，给下游用户带来供应链和镜像同步方面的麻烦。它同时也说明，把如此多的开源分发集中在一个申诉流程缓慢且不透明的平台上，存在明显的治理风险。 DSH-Go 是基于 DeepSeek Harness 构建的免费开源社区客户端，可让 Claude Code 等智能体在手机上运行，并支持遥控电脑，其发布页提供 arm64 架构 APK 安装包以及用于自动更新的 update.json、SHA256SUMS 等文件。GitHub 官方针对此类情况的流程是提交申诉与恢复表单，而目前此事仅为开发者单方说法，尚无 GitHub 方面的独立确认。

telegram · zaihuapd · 12月24日 00:30

**背景**: DeepSeek Harness（dsh）是深度求索开源的智能体框架（Agent Harness），采用 MIT 许可证、以 TypeScript 编写，目前处于预览阶段，其插件架构允许把模型和工具组合成智能体。DSH-Go 则是建立在它之上的社区客户端，模型请求会直接发往用户自行配置的服务商。GitHub 长期依赖自动化的垃圾与滥用检测来封禁账号，受影响用户可通过平台的“申诉与恢复”表单提出异议，GitHub 透明度中心表示复核后可能会恢复账号或仓库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ccch1mneyyy/dsh-go">GitHub - ccch1mneyyy/dsh-Go: dsh-go — DeepSeek Harness Claude ...</a></li>
<li><a href="https://www.runoob.com/deepseek-harness/deepseek-harness-intro.html">DeepSeek Harness 简介 | 菜鸟教程</a></li>
<li><a href="https://docs.github.com/en/site-policy/acceptable-use-policies/github-appeal-and-reinstatement">GitHub Appeal and Reinstatement</a></li>

</ul>
</details>

**标签**: `#open-source`, `#github`, `#platform-moderation`, `#developer-community`, `#ai-agents`

---

<a id="item-4"></a>
## [安卓 QQ 9.5.5 灰度版接入金标联盟 VoIP 通话框架](https://www.ithome.com/0/876/314.htm) ⭐️ 6.0/10

据 LibChecker 快照显示，腾讯安卓 QQ 9.5.5 灰度版本已接入移动智能终端生态联盟（金标联盟）的 VoIP Service Kit 通话框架。接入后，即便 QQ 后台进程被清理，系统仍可在来电时拉起应用进程并弹出通话界面，用户无需先手动启动应用。 这是国内头部通讯应用开始采用手机厂商联盟统一、由系统托管的来电唤醒通道的早期信号，其形态类似苹果的 CallKit，有望减少应用长期常驻后台的需要。若微信等高频应用跟进，将对中国安卓手机上的 VoIP 通话与后台唤醒机制产生实质影响。 金标联盟于 2025 年 8 月推出 VoIP Service Kit，作为标准化的通话管理服务接口，应用未运行时可通过厂商推送消息唤醒并接收通话邀请。目前 QQ 的支持仅限灰度版本，该能力预计将随后续正式版逐步向全量用户开放。

telegram · zaihuapd · 12月24日 02:16

**背景**: 移动智能终端生态联盟（金标联盟）是由小米、OPPO、vivo、荣耀等国内主要安卓手机厂商组成的产业组织，推动统一推送、隐私权限与系统级能力等标准。由于国内安卓生态普遍未接入谷歌的推送体系，各厂商各自运行自有推送服务，导致后台唤醒行为碎片化，业界因此推动统一标准。苹果通过 CallKit 提供了类似能力，华为也推出了相近接口，使第三方 VoIP 应用可以呈现系统级来电界面。LibChecker 是一款分析安卓应用安装包内第三方库与四大组件的工具，此次正是通过它发现了 QQ 对该框架的集成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/VoIP+Service+Kit/67802166">VoIP Service Kit - 百度百科</a></li>
<li><a href="https://news.qq.com/rain/a/20250818A081B500">金标联盟官宣推出 VoIP Service Kit，支持应用系统级接听通话</a></li>
<li><a href="https://post.smzdm.com/p/apw8k527/">CallKit能力登陆安卓！金标联盟推出VoIP Service Kit：不用解锁直接语...</a></li>

</ul>
</details>

**标签**: `#Android`, `#VoIP`, `#mobile-platform`, `#China-tech`, `#push-notifications`

---

<a id="item-5"></a>
## [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，Go 及以上付费用户可用](https://deploymentsafety.openai.com/sound) ⭐️ 6.0/10

OpenAI 在 ChatGPT 和 Codex 中正式上线声音生成功能，用户可以用自然语言描述需求，生成高保真立体声效、环境声、器乐和语音，用于视频、动画和游戏制作。该功能由新训练的模型驱动，面向全球付费的 ChatGPT 网页版与桌面版用户默认开放，并设有使用额度限制。 这使 ChatGPT 和 Codex 从文本、图像、视频进一步扩展到完整的多模态创作套件，创作者不必离开聊天界面即可产出音频，也让 OpenAI 与专门的 AI 音频及音效工具正面竞争。同时，它也为 AI 生成音频如何内建来源水印和生成前后双重安全审查提供了一个示范。 该系统在生成前和生成后各设一道审查，并为每段输出嵌入谷歌 DeepMind 的 SynthID 水印；OpenAI 称自残类与性内容类的综合拦截率最低，分别为 96.3% 和 96.6%。该功能不支持编辑已有录音，ChatGPT 端需使用 Work 模式（Instant 模式和 API 暂不支持），且仅对 Go 及以上付费档位开放。

telegram · zaihuapd · 12月24日 04:16

**背景**: SynthID 是谷歌 DeepMind 推出的 AI 生成内容水印工具，它会在生成媒体中嵌入人耳听不见的信号，以便日后识别内容是否由 AI 生成——DeepMind 已将其用于 Lyria 等 AI 音乐模型。文中引用的拦截率数字来自 OpenAI 发布在其 Deployment Safety Hub 上的系统卡，该站点是 OpenAI 记录已部署系统安全评估结果的地方。Codex 是 OpenAI 的 AI 编程智能体，已包含在 ChatGPT 付费方案中，此次声音生成功能也同步在其上提供。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://deepmind.google/models/synthid/">Google SynthID — Google DeepMind</a></li>
<li><a href="https://openai.com/codex/">Codex | AI Coding Partner from OpenAI | OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#音频生成`, `#AI 安全`, `#SynthID 水印`, `#产品发布`

---