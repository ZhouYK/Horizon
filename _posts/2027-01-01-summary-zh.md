---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01 23:03:10 +0000
lang: zh
report: default
---

> 从 132 条内容中筛选出 4 条重要资讯。

---

1. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次最多 1 MiB](#item-1) ⭐️ 7.0/10
2. [Anthropic 承认误将 Claude 聊天标题与位置数据共享给反欺诈供应商 Sift](#item-2) ⭐️ 7.0/10
3. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-3) ⭐️ 7.0/10
4. [特斯拉首次公开演示第三代 Optimus：自主踢足球、合力抬三人座沙发](#item-4) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码，单次最多 1 MiB](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

安全公司 Mooth 旗下 Project Airglow 实验室 12 月 31 日发布的报告称，macOS 版 ChatGPT 桌面应用（版本 26.1218.102019）即使用户关闭了模型训练授权和本地分析开关，仍会把本地 Git 仓库的差异以明文上传，仅输入一句“hi”即可触发。据其通过反编译和虚拟机抓包得到的结论，上传对应事件名为 codex\_turn\_diff\_event，每轮最多可收集 1 MiB 的代码改动内容。 这一说法之所以重要，是因为开发者通常把隐私开关视为专有源代码不会离开本机的保证，而该路径据称会上传未提交的改动，甚至带有模拟 API 密钥的敏感内容且不做过滤。若情况属实，将削弱人们对读取本地仓库的 AI 编程助手的信任，并可能让企业面临合规和知识产权风险。 报告称上传范围包括未提交改动以及未被 .gitignore 排除的未跟踪文件，且数据是由应用的 Electron 外壳而非真正执行隐私策略的 Rust 运行时发出，该行为据称由远程 Statsig 开关控制，暴露出架构分叉问题。这是一份基于反编译和虚拟机流量抓包的单源报告，作者建议处理敏感仓库的开发者改用命令行版本；后续报道则称 OpenAI 的 Thibault Sottiaux 已确认这是某次 6 月版本引入的缺陷，并已禁用该功能。

telegram · zaihuapd · 1月1日 01:59

**背景**: ChatGPT 桌面应用基于 Electron 外壳构建，其中集成了基于 Codex 的编程智能体，可以检查并操作本地仓库，因此被不少开发者用于结对编程。用户相关的隐私控制有两处：账户层面是否允许数据用于模型训练的开关，以及保存在 Codex 配置文件（~/.codex/config.toml）中的本地分析/遥测设置。Git diff 是逐行展示工作目录与上一次提交之间差异的标准输出；而 .gitignore 用于告诉 Git 哪些文件（通常是密钥、构建产物和本地配置）不应被跟踪，但它并不是阻止工具直接读取文件的安全边界。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/2026%E5%B9%B4OpenAI+ChatGPT%E6%A1%8C%E9%9D%A2%E5%BA%94%E7%94%A8%E8%BF%9D%E8%A7%84%E4%B8%8A%E4%BC%A0%E7%94%A8%E6%88%B7%E6%9C%AC%E5%9C%B0%E4%BB%A3%E7%A0%81%E4%BA%8B%E4%BB%B6/70350802">2026年OpenAI ChatGPT桌面应用违规上传用户本地代码事件</a></li>
<li><a href="https://blog.csdn.net/yangshangwei/article/details/173370231">两个开关都关了，代码还是被上传：ChatGPT桌面端每轮送出1MiB本地diff...</a></li>
<li><a href="https://fosshub.cn/story/3ad3f2b7-e53a-4467-9b9c-4e353d206aab">Codex Desktop 关分析仍上传 Git 差异 · Fosshub</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#chatgpt`, `#codex`, `#data-leak`

---

<a id="item-2"></a>
## [Anthropic 承认误将 Claude 聊天标题与位置数据共享给反欺诈供应商 Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新官方支持页面，承认无意中把用户的聊天、项目及 Artifacts 标题发送给了外部反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据，并称“Sift 不需要这些数据，我们本不应发送”。公司首席技术官 Rahul Patil 就过去一周披露的两起隐私事件公开道歉，承诺在未来数天至数周内公布用户隐私工作原则、全面审查所有供应商合作关系并公开结果、重新审视数据收集实践并删除不必要的数据。 这起事件说明，第三方反欺诈组件可能成为 AI 产品中不被察觉的数据外泄通道；对任何使用 Claude 或制定企业级 AI 供应商政策的人来说，哪些用户数据会离开模型提供商是一个关键问题。Anthropic 的公开道歉以及对供应商审计与透明度的承诺，也可能成为其他 AI 实验室被要求达到的标准。 受影响范围包括 Claude 网页版、桌面版以及 Claude Code（时间跨度约为 2024 年 6 月至 2026 年 12 月），而 Claude API 等其他入口未涉及；Sift 表示不会用这些标题训练模型，并正配合删除相关数据，移动端用户被要求升级到 1.260709 或更高版本。Patil 还表示公司将增加人员配置和基础设施投入，以防止类似事件再次发生。

telegram · zaihuapd · 1月1日 03:23

**背景**: Sift 是一家商业反欺诈平台，基于其全球网络实时分析信号，为数百个品牌检测虚假账户、账户接管和支付欺诈。像 Claude 这样的 AI 助手通常会在注册和登录流程中嵌入此类第三方反欺诈 SDK，若不严格限定发送范围，这些集成就可能一并传出位置等设备元数据。Artifacts 是 Claude 用于呈现文档、演示稿、仪表盘或可运行工具等较大型输出的独立工作区，因此其标题可能透露用户工作的主题内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them">What are artifacts and how do I use them? | Claude Help Center</a></li>
<li><a href="https://www.nowsecure.com/blog/2026/05/13/mobile-app-privacy-risks-explained-sdks-data-collection-hidden-exposure/">Mobile App Privacy Risks Explained: SDKs, Data Collection ...</a></li>

</ul>
</details>

**标签**: `#AI Privacy`, `#Anthropic`, `#Claude`, `#Data Leak`, `#Vendor Risk`

---

<a id="item-3"></a>
## [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 第三季度录得 135 亿美元运营亏损，这一数字超过了 Anthropic 自 2021 年成立以来的运营亏损总和，而公司仍计划在 2027 年上半年上市。报道称 OpenAI 已于 2026 年 6 月秘密提交 IPO 文件。 OpenAI 的支出与收入之间的差距已经大到超过其主要竞争对手的全部历史亏损，这让人不得不质疑：在 OpenAI 据报高达 1.25 万亿美元估值下，公开市场投资者是否还能承受当前人工智能行业的资本消耗强度。而明确的 2027 年上半年上市时间表，使得这些单位经济模型成为整个 AI 融资市场定价的关键参照。 该季度亏损包含股权激励支出，且由于 OpenAI 尚未上市，这些数据来自媒体报道而非经审计的文件确认；作为对比，据报道 Anthropic 同期运营亏损 5.67 亿美元、收入近 170 亿美元，而 OpenAI 收入约 100 亿美元。按照 GAAP 会计准则，股权激励需按公允价值计入费用，这意味着该亏损数字对股权估值假设相当敏感，并不等同于纯粹的现金消耗。

telegram · zaihuapd · 1月1日 04:56

**背景**: 运营亏损是指企业运营支出超过毛利的差额，在 OpenAI 这里主要由算力、人才和股权激励成本推动。OpenAI 的 2027 年上市时间表是在多年猜测之后首次变得具体，据报该公司已于 2026 年 11 月以 1.25 万亿美元估值完成 110 亿美元新融资。其在 2026 年 6 月进行的秘密提交，采用的是“秘密注册草案”流程——美国证券交易委员会在 2017 年将这一流程扩展至所有 IPO 申请方，允许公司在公开 S-1 文件之前先与监管机构私下沟通审阅。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://smartasset.com/investing/openai-ipo-date-investor-timeline-valuation-and-expectations">OpenAI IPO Date: Investor Timeline, Valuation and Expectations</a></li>
<li><a href="https://sec-api.io/resources/confidential-ipos">Confidential IPOs : What They Are &amp; How to Get the Data</a></li>
<li><a href="https://www.researchgate.net/publication/228238322_The_Impact_of_SFAS_123R_on_Changes_in_Option-Based_Compensation">The Impact of SFAS 123R on Changes in Option- Based Compensation</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#IPO`, `#financials`, `#Anthropic`

---

<a id="item-4"></a>
## [特斯拉首次公开演示第三代 Optimus：自主踢足球、合力抬三人座沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉于 12 月 31 日发布视频，首次公开演示第三代人形机器人 Optimus，画面中它能进行 1 对 1 踢足球，并与另一台机器人配合抬起三人座沙发。特斯拉称所有这些动作都由机器人仅依靠机载摄像头和本地 AI 算力自主完成，没有人工远程操控。 像对抗人类的带球过人和多机协同搬运重物这类高接触、强动态的全身任务，全部在本地算力上完成而非依赖远程操控，对人形机器人而言是一个有意义的能力里程碑。如果这一路线能扩展到工厂和仓储作业，行业竞争的衡量标准可能从“预编排的遥操作演示”转向真正的端侧自主。 该视频属于精心剪辑的演示素材，没有第三方独立验证，也未公布售价或开放销售，该版本目前尚不可购买。马斯克预计 2027 年底开始向外部企业客户交付，而加州弗里蒙特工厂据称已于 2026 年 10 月启动早期生产。

telegram · zaihuapd · 1月1日 05:58

**背景**: Optimus 是特斯拉的通用人形机器人项目，于 2021 年 8 月的 AI Day 首次公布，2022 年展示首批原型，2023 年 12 月推出第二代。特斯拉一直强调“纯视觉”路线，即依靠摄像头和用自有数据训练的神经网络，而不使用激光雷达等其他传感器，这与它的汽车方案一脉相承。踢足球和协同抬举之所以重要，是因为这类任务同时考验平衡、高速感知、力控以及多机协同，而这些能力在没有遥操作辅助的情况下极难实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Optimus_%28robot%29">Optimus (robot) - Wikipedia</a></li>
<li><a href="https://www.teslarati.com/tesla-optimus-gen-3-autonomous/">Tesla flexes Optimus Gen 3 autonomy with soccer demo as Fremont...</a></li>
<li><a href="https://insight.tmcnet.com/insight/optimus-gen-3-debuts-as-tesla-claims-fully-autonomous-operation-c1d0f8">Optimus Gen 3 Debuts as Tesla Claims Fully Autonomous Operation</a></li>

</ul>
</details>

**标签**: `#robotics`, `#humanoid robots`, `#Tesla`, `#embodied AI`, `#autonomous systems`

---