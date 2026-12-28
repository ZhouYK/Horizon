---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28 23:04:06 +0000
lang: zh
report: default
---

> 从 239 条内容中筛选出 10 条重要资讯。

---

1. [特朗普拒签芯片出口管制法案但不行使否决权，法案将于 1 月 1 日自动成法](#item-1) ⭐️ 8.0/10
2. [Anthropic 关闭 Claude 桌面版隐藏的“Umber Finch”设备扫描模块](#item-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-3) ⭐️ 8.0/10
4. [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-4) ⭐️ 8.0/10
5. [日本自 12 月 27 日起对无驾驶座自动驾驶车免除方向盘等要求](#item-5) ⭐️ 6.0/10
6. [中国国家计算机病毒应急处理中心预警针对 AI 开发环境的 Windows 木马](#item-6) ⭐️ 6.0/10
7. [DeepSeek 工程师称今年来了很多华为卡，算子 MFU 优化至 95%以上](#item-7) ⭐️ 6.0/10
8. [国办印发实施方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](#item-8) ⭐️ 6.0/10
9. [工行、农行、建行计划 2027 年网络安全预算增长约 10% 至 15%](#item-9) ⭐️ 6.0/10
10. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [特朗普拒签芯片出口管制法案但不行使否决权，法案将于 1 月 1 日自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

特朗普总统表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系且对美国国家安全“极其有害”，但他同时表示不会行使否决权，因此该法案将于 2027 年 1 月 1 日自动生效。该法将总处理性能（TPP）、DRAM 带宽等芯片性能门槛直接写入联邦法律，明确禁止英伟达 Blackwell 级别 AI 芯片对华出口，使此前依赖商务部行政规则的管制获得法律地位。 通过把出口管制从行政规章升级为联邦法律，该法案剥夺了行政部门单方面放松限制的空间，未来若要松绑必须经过国会修法。管制范围同时扩展到全链条——芯片位置追踪、远程云算力租赁、晶圆代工产能分配以及盟友设备维护服务——可能重塑全球 AI 硬件供应链与算力可得性。 法案要求受管制芯片配备位置验证等“芯片安全机制”，要求商务部在 60 天内出台规则对远程访问美制受控 AI 芯片实施许可管理，取消通用许可批量放行并将同型号受控芯片对华及澳门的累计出货量限制在美国境内交付量的 50% 以内。管制还延伸至 ASML 光刻机、东京威力科创等关键瓶颈设备的已售设备维护服务，要求盟友在 150 天内（最多延长 90 天）对齐规则，将单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍，并规定商务部发证前须提前 15 天向国会报备；三星与 SK 海力士在华存储工厂获得豁免但需每年申请特定设备许可，欧盟委员会与荷兰政府则对域外管辖条款表示反对。

telegram · zaihuapd · 12月28日 01:01

**背景**: 美国对华先进 AI 芯片出口限制历来通过商务部工业与安全局（BIS）的行政规则实施，而非立法，这让白宫在收紧或放松管制上拥有较大裁量权；管制门槛通常以总处理性能（TPP）和 DRAM 带宽表示，二者大致反映芯片的算力吞吐与内存速度。产业界此前常通过第三国转运、不买芯片而租用境外数据中心算力、或利用其他地区代工产能等方式绕开限制，而《芯片安全法案》等近期提案试图以位置验证技术应对——让监管方能够确认受管制芯片的实际物理所在地。该法案还首次触及模型蒸馏，针对未经授权提取美国闭源 AI 模型能力的实体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chinaselectcommittee.house.gov/media/press-releases/house-committee-passes-chip-security-act">House Committee Passes Chip Security Act</a></li>
<li><a href="https://cset.georgetown.edu/publication/tracking-ai-chips/">Tracking AI Chips | Center for Security and Emerging Technology</a></li>
<li><a href="https://supercyclehq.com/blog/explainers/what-are-ai-chip-export-controls">What are U.S. AI chip export controls ? BIS rules explained</a></li>

</ul>
</details>

**标签**: `#export-controls`, `#semiconductors`, `#AI-chips`, `#US-China-policy`, `#Nvidia`

---

<a id="item-2"></a>
## [Anthropic 关闭 Claude 桌面版隐藏的“Umber Finch”设备扫描模块](https://x.com/WildVariable01/status/2137028909870858703) ⭐️ 8.0/10

独立研究人员对 Claude 桌面版进行逆向工程，发现其中内置了一个名为“Umber Finch”的 256 KB 加密二进制模块；在 Windows 离线测试中，该模块执行了 153 次系统查询并生成包含 136 个字段的报告，涵盖硬件标识、TPM 与安全启动状态、代理与监听端口、虚拟机特征以及键鼠操作计数。Anthropic 的 Addy Osmani 确认这是一项针对账号农场和转售 Claude 访问权限者的测试，声明不会读取聊天内容，并称该测试已被关闭。 这是 AI 桌面工具在“反滥用遥测”与“用户隐私”之间权衡的一个早期行业先例：一个能在硬件层面为机器打指纹的客户端模块，即便声称目的是反欺诈，仍引发了“间谍软件”的指控。由于 Claude 桌面版装机量庞大，且企业越来越多地在受管终端上部署 AI 客户端，此次披露势必加剧外界对 AI 应用中未公开数据采集的审视，并促使厂商更清晰地披露遥测行为。 据披露，该模块会等待指令后再执行扫描并将报告回传 Anthropic，其查询项包括检测 7890 端口（Clash 代理内核的默认本地端口）以及统计键盘和鼠标输入次数。Claude Code 命令行工具另有一套采集逻辑，据称涉及账号 ID、工作目录和 Git 分支；Anthropic 尚未明确说明实际采集了哪些数据，也未说明若未来恢复该机制将如何运作。

telegram · zaihuapd · 12月28日 03:28

**背景**: Claude 桌面版是 Anthropic 为其 Claude AI 助手提供的桌面客户端，Claude Code 则是配套的命令行编程代理。设备指纹识别——综合 TPM（受信任的平台模块）芯片状态、安全启动状态、硬件序列号和虚拟化特征等标识——是软件厂商常用的反欺诈手段，用以区分真实用户与自动化账号农场。检测 7890 端口上的代理之所以敏感，是因为 7890 是流行代理内核 Clash 的默认本地端口，识别到它可能暗示流量经过代理或在多个账号间被共享。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://www.datastudios.org/post/anthropic-turns-off-umber-finch-device-check-claude-desktop">Anthropic turns off Umber Finch device check in Claude ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Anthropic`, `#AI tools`, `#telemetry`, `#anti-abuse`

---

<a id="item-3"></a>
## [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条。草案从人工智能发展、治理和国际合作等方面作出规定，明确建立人工智能协调机制、分级分类治理机制和动态适应的监管体系，构建覆盖全生命周期的安全风险防治体系，并为各行业应用发展预留制度空间。 这是中国首部综合性、基础性人工智能法律进入立法审议程序，标志着 AI 治理从行政指导、部门规章转向有明确法律责任的法定义务体系。草案对研发者、部署者设定全生命周期义务，将直接影响在华运营的国内外 AI 企业的合规要求，并可能成为全球人工智能规则制定的重要参照。 草案对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任，同时有意为各行业具体应用规则留出制度空间，而非直接对每个场景作出细致规定。该草案目前仅是全国人大常委会“三审制”立法程序中的初次审议，后续两次审议中条文仍可能作出较大调整，距离最终表决通过尚需时间。

telegram · zaihuapd · 12月28日 08:18

**背景**: 根据 2000 年《立法法》确立的“三审制”，全国人大常委会审议法律草案一般要经过三次会议：一审听取提案人说明并进行初步审议，二审围绕重点、难点和较大分歧意见深入审议，三审后一般交付表决。人工智能法草案定位为基础性、综合性立法，其中“分级分类治理”指按风险等级对人工智能系统分类，管控强度与潜在危害相匹配；“全生命周期”则覆盖数据准备、模型研发、部署应用和运行监控等各阶段。据报道，相关制度探索自 2017 年起持续推进，国家新一代人工智能发展规划以及《人工智能安全治理框架》1.0（2024 年）、2.0（2025 年）等文件为此次立法积累了基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www.npc.gov.cn/c2/c30834/202509/t20250918_448088.html">关于立法“三审制” - 中国人大网</a></li>
<li><a href="https://www.cac.gov.cn/rootimages/uploadimg/1791137114683961/1791137114683961.pdf">人工智能 安全治理框架3 - cac.gov.cn</a></li>
<li><a href="https://baike.baidu.com/item/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AE%89%E5%85%A8/64119879">人工智能安全（人工智能全周期的风险防控和合规保障体系）_百度百科</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#AI safety`

---

<a id="item-4"></a>
## [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 版本受到一个严重漏洞（CVSS 9.8）影响：当 nginx 未先检查文件是否存在就把请求转发给 PHP-FPM 时，未登录的攻击者可以创建永久管理员账户。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，概念验证代码已公开，且目前尚无修复版本。 Cacti 是一款广泛部署的开源网络监控工具，常处于网络核心位置，因此这个严重程度 9.8 且已有公开利用代码的免认证绕过漏洞对采用相关 nginx/PHP-FPM 配置的运维方来说十分紧迫。由于尚无修复补丁，只能通过配置调整以及排查异常管理员账户来缓解，而无法简单靠升级解决。 利用该漏洞需要特定的部署配置，即 nginx 在未做文件存在性检查的情况下把 PHP 请求交给 PHP-FPM；研究人员已在实验室复现，并给出三种可阻止攻击的配置，包括为 PHP location 添加文件存在检查，或将 cgi.fix\_pathinfo 设为 0。目前没有已确认的在野利用，也尚未分配 CVE 编号；建议管理员限制对 Cacti 的访问、实施上述配置加固，并审查现有账户与 SNMP 团体字符串。

telegram · zaihuapd · 12月28日 13:57

**背景**: Cacti 是一个基于 RRD 的开源图表与监控前端，主要通过 SNMP 轮询网络设备，因此常被部署在可访问管理网络的区域。它通常由 nginx 或 Apache 将 PHP 请求转发给 PHP-FPM 来运行；php.ini 中的 cgi.fix\_pathinfo 设置决定了 PHP 如何解析此类请求的路径信息，是 nginx/PHP-FPM 部署中常见的安全加固项。FastCGI 路由配置的失误（例如缺少文件存在性检查）会让 nginx 把不存在的脚本路径传给 PHP，这类错误配置历史上曾多次导致代码执行与认证绕过问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eztoolset.com/how-to-find-and-set-cgi-fix_pathinfo-in-php-ini-for-nginx/">Set cgi . fix _ pathinfo =0 for Nginx and PHP - FPM</a></li>
<li><a href="https://mindmajix.com/devops/cacti-is-standard-for-graphing-and-monitoring">Cacti Graphing and Monitoring Tool - MindMajix</a></li>
<li><a href="https://shape.host/resources/cacti-network-monitoring-tool-installation-guide-debian-11">Cacti Network Monitoring Tool Installation Guide... - Shapehost</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

<a id="item-5"></a>
## [日本自 12 月 27 日起对无驾驶座自动驾驶车免除方向盘等要求](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 6.0/10

日本国土交通省 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起，对不设驾驶座的自动驾驶车免除方向盘、踏板和后视镜等要求。此次修订还引入联合国 3 级、4 级自动驾驶国际安全标准，新型车自 2027 年 1 月 30 日起适用，继续生产的车型自 2028 年 9 月 1 日起适用。 此前此类车辆只能依据《道路车辆安全标准》第 55 条逐车申请“例外”批准，改为常设规则后，日本真正无人驾驶的接驳车、配送机器人等车型的合规门槛将明显降低。同时引入联合国标准也使日本的型式认证与国际实践接轨，有利于国内外车企的认证工作。 方向盘、踏板和后视镜的豁免仅适用于手动驾驶速度不超过每小时 6 公里的车辆，碰撞乘员保护标准的放宽只适用于无驾驶座货车，乘用车和巴士仍须达标。引入的联合国标准要求自动驾驶系统的安全性不低于具备能力且谨慎的人类驾驶员。

telegram · zaihuapd · 12月28日 02:34

**背景**: 联合国第 157 号法规（自动车道保持系统）等车辆法规是国家间协调自动驾驶规则的框架；按 SAE 分级，3 级为有条件自动驾驶，系统负责驾驶但人类须响应接管请求，4 级则在限定运行区域内无需人类介入即可完成驾驶。此前日本无方向盘的车辆只能依据安全标准第 55 条逐车申请豁免，部署速度受限。国土交通省此次修订将这种个案审批转为通用标准，并为 3 级/4 级系统设定了明确的合规期限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.landerblue.co.jp/en/65402/">Japan Should Give Up on Ridesharing and Move On to Self-Driving...</a></li>
<li><a href="https://unece.org/transport/road-transport/automated-driving-0">Automated driving - UNECE</a></li>
<li><a href="https://www.synopsys.com/blogs/chip-design/autonomous-driving-levels.html">The 6 Levels of Vehicle Autonomy (SAE 0-5) Explained | Synopsys</a></li>

</ul>
</details>

**标签**: `#autonomous vehicles`, `#regulation`, `#Japan`, `#vehicle safety standards`, `#robotics`

---

<a id="item-6"></a>
## [中国国家计算机病毒应急处理中心预警针对 AI 开发环境的 Windows 木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 6.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒，它伪装成 Windows 系统服务长期驻留，劫持 CPU 和 GPU 算力进行恶意“挖矿”，并窃取用户保存的登录凭据。该病毒的目标包括 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件，以及 18 款浏览器中存储的凭据。 这标志着一种新的攻击面：开发者机器上的 AI 开发工具已经足够有价值，成为专门的恶意软件目标，因为 AI 编程助手的登录凭据可能泄露代码、代码仓库以及付费 API 或订阅权限。在本地运行模型或 GPU 任务的开发者应当默认自己的 AI 工具链已处于“挖矿劫持”和凭据窃取的威胁范围之内。 据披露，该木马通过延时休眠、反调试、代码保护、二次加密和进程镂空（process hollowing）等手段规避检测，并借助加密通信和多节点灾备维持隐蔽连接，还能根据显卡温度动态调整挖矿行为；其内置 7 款挖矿程序，可挖掘 30 余个币种。该通报只是简短公告，未给出入侵指标（IoC）、哈希值或技术分析，防御方目前缺少具体的检测依据。

telegram · zaihuapd · 12月28日 06:00

**背景**: 国家计算机病毒应急处理中心（CVERC）是中国负责计算机病毒应急处理的专门机构，主要职责是快速发现和处置计算机病毒疫情与网络攻击事件，并承担病毒防治产品检验等工作。所谓“挖矿劫持”（cryptojacking），是指未经用户知情或同意，隐蔽地占用他人计算机（包括 GPU）算力来挖掘加密货币，这类恶意软件通常最看重持久化和隐蔽性。进程镂空（process hollowing）是 MITRE ATT&amp;CK 框架中记录在案的注入技术（T1055.012）：恶意代码掏空一个合法进程的内存空间并在其中运行，从而让自身活动看起来像是正常程序。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://attack.mitre.org/techniques/T1055/012/">Process Injection: Process Hollowing , Sub- technique T1055.012...</a></li>
<li><a href="https://zh.wikipedia.org/wiki/%E4%B8%AD%E5%9B%BD%E5%9B%BD%E5%AE%B6%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%97%85%E6%AF%92%E5%BA%94%E6%80%A5%E5%A4%84%E7%90%86%E4%B8%AD%E5%BF%83">中国国家计算机病毒应急处理中心 - 维基百科，自由的百科全书</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cryptojacking">Cryptojacking - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#AI developer tools`, `#supply chain`, `#credential theft`

---

<a id="item-7"></a>
## [DeepSeek 工程师称今年来了很多华为卡，算子 MFU 优化至 95%以上](https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsnqf5235388.shtml) ⭐️ 6.0/10

DeepSeek 算子研发工程师刘胜与发布长文总结 2026 年，称公司今年“来了很多华为卡”，团队已将相关算子的 MFU（模型浮点运算利用率）优化至 95% 以上。他同时预测 2027 年 AI 会继续“碾压”各个行业，并借具身智能逐步进入物理世界，RSI（递归自我改进）飞轮也会继续转动，逐步减少人类在 AI 进化中的参与。 如果属实，这一说法是华为昇腾加速卡能够以接近英伟达 GPU 的效率运行前沿规模 AI 负载的重要信号，关系到中国在出口管制下训练和推理大模型的能力。国产芯片上报告出 95% 以上的 MFU 属于相当高的水平，会让昇腾在 AI 基础设施选型中成为更可信的替代方案。 该说法来自对一篇新浪财经报道的二手转述，既没有原始链接，也未指明具体芯片型号（如昇腾 910B 还是 910C），更没有说明测试负载是训练还是推理，以及所采用的 batch size 与数值精度。MFU 是相对硬件理论峰值算力计算的，只有在说明峰值假设和负载条件时该数字才具可比性；至于 2027 年具身智能与 RSI 的预测属于前瞻性判断，语气上也带有一定宣传色彩。

telegram · zaihuapd · 12月28日 09:15

**背景**: 华为昇腾（Ascend）系列是基于达芬奇（Da Vinci）架构的 AI 处理器，需通过华为 CANN 软件栈进行编程，被定位为英伟达 GPU 的国产替代方案；此前有报道（如 Tom&\#x27;s Hardware 的报道）称，在 DeepSeek 的推理任务中昇腾 910C 的推理性能约为英伟达 H100 的 60%。MFU（模型浮点运算利用率）指模型实际完成的有效 FLOPs 与硬件理论峰值算力之比，是衡量训练或推理栈对加速卡利用效率的标准指标。RSI（递归自我改进）指 AI 系统参与训练并改进下一代模型自身，这一话题近期已引起 OpenAI、Anthropic 和谷歌 DeepMind 的关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chinaaet.com/article/3000169983">DeepSeek推理任务中 昇 腾 910C已 达 英 伟 达 H100性能的60%</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/688248925">LLM训练：GPU利用率与MFU计算方法 - 知乎</a></li>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c00190734wc.html">AI 要 自 己造 AI 了？ Anthropic最新暴论，到底有多真？| Claude| 改 进 | RSI ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Huawei Ascend`, `#DeepSeek`, `#GPU/accelerator performance`, `#China tech industry`

---

<a id="item-8"></a>
## [国办印发实施方案：2030 年公民科学素质比例达 22%，中小学加强 AI 教育](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

12 月 28 日，国务院办公厅印发《全民科学素质行动规划纲要实施方案》并在中国政府网公开，提出到 2030 年我国公民具备科学素质的比例达到 22%，各地区、各人群科学素质发展不均衡状况进一步改善。方案部署 6 项提升行动，要求加强中小学人工智能教育、开好信息科技课程，高等教育阶段开好人工智能等前沿科技通识课程，并配套包括科普数智化建设在内的 5 项重点工程。 该方案把科学素质提升列为国家层面的量化指标，并正式将人工智能教育嵌入中小学到高校的课程体系，意味着 AI 教材、师资培训、数字课程平台与教育硬件等领域将获得长期政策支持，直接影响中国 AI 人才梯队建设。 22%的目标与改善地区、人群发展不均衡并列为要求，方案配套 6 项提升行动和 5 项重点工程，其中包括科普数智化建设。公告本身未给出考试评价、课程标准或经费等具体安排，落实细则将由各部委和地方自行制定。

telegram · zaihuapd · 12月28日 11:23

**背景**: 中国多年来通过全国性调查测算公民科学素质水平，2024 年调查结果显示，具备科学素质的公民比例约为 15.37%，基本具备科学素质的比例为 44.07%，大致呈金字塔式分布。此前的《全民科学素质行动规划纲要（2021—2035 年）》曾提出到 2025 年达到 15%的目标，此次 22%的新目标延续了这一提升路径。AI 教育在部委层面也在推进：教育部于 2024 年 12 月发文加强中小学人工智能教育，提出小学低年级侧重感知与体验、高年级和初中侧重理解与应用；北京则率先出台 2025—2027 年推进方案，并上线首批 160 套人工智能通识教育数字课程资源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cast.org.cn/xw/BWTJ/art/2025/art_be9f2f0ae6e74b3584bcd7f079c10825.html">5·30｜新发现：我国基本 具 备 科 学 素 质 的 公 民 比 例 达到44.07%</a></li>
<li><a href="https://m.21jingji.com/article/20241206/6a6e8e5800fe6706ed992cee1f71103e.html">会不会纳入 中 高考？ 教 育 部发文加强 中 小 学 人 工 智 能 教 育 - 21财经</a></li>
<li><a href="https://peking.bjd.com.cn/content/s691696f3e4b02424b0c2f891.html">拥抱 智 能 时代｜北京 中 小 学 人 工 智 能 教 育 进行时</a></li>

</ul>
</details>

**标签**: `#AI教育`, `#政策法规`, `#科学素质`, `#科技人才培养`, `#中国`

---

<a id="item-9"></a>
## [工行、农行、建行计划 2027 年网络安全预算增长约 10% 至 15%](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

路透社 12 月 28 日援引三名知情人士称，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10% 至 15%，其中一家银行计划增幅约 15%，而今年的增幅不到 5%。新增预算将投向系统升级、安全管控和抗量子密码（PQC）试点。 作为最大的国有银行，它们的预算决策为中国整个金融安全供应链确立了支出基准，预示着密码迁移服务与 AI 时代防御工具的需求将持续存在。这也标志着处理国家关键支付基础设施的机构正从理论层面的后量子规划转向有资金支持的试点。 一家国有大行改用抗量子密码每年可能花费逾 5000 万元人民币，自 10 月以来至少已有四家银行发布相关采购信息，包括民生银行和苏州银行。该报道基于匿名消息人士描述的商业规划，而非技术突破或披露的具体合同金额。

telegram · zaihuapd · 12月28日 12:09

**背景**: 后量子密码是指为抵御未来量子计算机攻击而设计的算法，量子计算机可能破解当今的 RSA、椭圆曲线密码等公钥体系。NIST 已于 2024 年 8 月批准首批三项后量子密码标准，主要经济体普遍将 2030—2035 年视为大致的迁移窗口，这促使银行现在就开始盘点密码资产并测试混合部署。另一方面，自 2026 年 9 月末以来，中国金融机构遭遇了一波 AI 辅助攻击，其中一起案例中黑客借助 AI 攻破银企直联支付账户并盗划数百万元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑 客 借 助 AI 攻 击 多家 银 企直联支付账户 有企业被盗划数百万元(含视频)</a></li>
<li><a href="https://www.sohu.com/a/971988260_121752158">全球金融银行业后量子安全迁移白皮书（2025）-PQC-X实验室</a></li>
<li><a href="https://vuncloud.com/zh/blog/articles/nist-pqc-migration-cost-estimation/nist-pqc-migration-cost-estimation.html">2026 年 NIST PQC 迁 移 成 本 怎么估算？ 先算哪些工作项</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#post-quantum-cryptography`, `#china-banking`, `#ai-threats`, `#security-spending`

---

<a id="item-10"></a>
## [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 6.0/10

12 月 28 日，宇树在 X 上宣布已完全开源其 Dex5-S 灵巧手的两项技能——转笔和基于摄像头的视觉遥操作，相关代码分别托管在两个 GitHub 仓库中。根据演示画面，该视觉管线可通过摄像头捕捉人手骨架并实时映射到灵巧手的 22 个自由度上，官方称设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。 转笔是典型的高速、富接触手内操作难题，感知或控制的微小误差就会让物体掉落，因此公开可用的代码对灵巧操作研究者具有很高的参考价值。与此同时开源一套低延迟的视觉遥操作方案，降低了实验室和开发者采集人类示教数据用于具身智能训练的门槛——这类方案通常需要深度相机、动作捕捉手套或专有中间件。 Dex5-S 是 1:1 人手尺寸的灵巧手，具备 22 个直驱自由度，重量约 620 克，单手掌峰值负载可达 2 公斤，提供以太网、USB 或 RS-485 接口（Pro 版本额外增加触觉传感）。关于转笔仓库的报道指出，其使用强化学习训练这只 22 关节的右手转一支 250 毫米的笔，方法建立在 Hybrid Robotics 实验室的 SuperMimic 世界模型之上；而 2 至 3 毫秒的延迟是宇树在演示中的自述数据，尚未经过独立基准测试。

telegram · zaihuapd · 12月28日 13:37

**背景**: 像 Dex5-S 这样的灵巧手是多指末端执行器，拥有大量可独立驱动的关节，控制难度远高于简单的夹爪，但能实现转笔、翻转物体、抓取异形物体等精细的手内操作。视觉遥操作是一个成熟的研究方向：摄像头观测操作者的手，重定向算法再把检测到的手部姿态或骨架转换为机器手的关节角，从而无需手套或标记点；此前的 AnyTeleop、TeachNet 等学术系统探索过类似思路，但通常绑定特定机器人型号。转笔本身已成为强化学习与 sim-to-real 迁移的基准任务，因为它要求在接触状态下进行持续、高速的动态控制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex5-S Humanoid Robot Hand Pen Spinning Code</a></li>
<li><a href="https://reliablerobotics.ai/products/dexterous-hands/unitree-dex5-s/">Unitree Dex 5 - S Dexterous Hand | Dubai, UAE</a></li>
<li><a href="https://arxiv.org/abs/2307.04577">[2307.04577] AnyTeleop: A General Vision-Based Dexterous ... A Dexterous Hand-Arm Teleoperation System Based on Hand Pose ... A Mobile Robot Hand-Arm Teleoperation System by Vision and ... Interactive Teleoperation of an Articulated Robotic Arm Using ... Skeleton-Aware Hand-Arm Retargeting for Contact-Rich ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#embodied AI`

---