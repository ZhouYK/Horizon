---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14 23:02:12 +0000
lang: zh
report: default
---

> 从 81 条内容中筛选出 5 条重要资讯。

---

1. [OpenAI 推出 Skydive，宣称 ChatGPT 操控电脑速度提升至 17 倍](#item-1) ⭐️ 8.0/10
2. [豆包手机助手今晚下线系统级智能体服务](#item-2) ⭐️ 7.0/10
3. [DeepSeek-V4.1-Flash-1214 发布：强化电脑自主操作，英伟达与昇腾 950DT 联合训练](#item-3) ⭐️ 7.0/10
4. [字节跳动发布 Seed3D 3.0：几何最高 4K、纹理最高 8K](#item-4) ⭐️ 7.0/10
5. [谷歌 Gemini 应用上线智能体标签页，支持持续主动对话](#item-5) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 推出 Skydive，宣称 ChatGPT 操控电脑速度提升至 17 倍](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use) ⭐️ 8.0/10

OpenAI 正在向 ChatGPT 的 macOS 桌面应用推送名为 Skydive 的全新电脑操控界面，可代用户点击应用、编辑文件并在浏览器中操作，官方称其速度超过此前电脑操控能力的 10 倍（《The Verge》等媒体广泛引用的数字为 17 倍）。该功能基于 GPT-6.1 Terra 模型，可接收实时屏幕视频与语音输入，并将 OSWorld 2.1 评测中的任务耗时从约 11 分钟压缩至约 2 分钟。 这是智能体式电脑操控功能首次大规模推向付费消费者而非小范围研究预览，表明 OpenAI 将桌面自动化视为与 Anthropic、Google 及一众初创公司竞争的下一个主战场。若速度宣称得到验证，AI 助手将从“回答问题”转向“在用户机器上真正完成多步骤工作”，这可能重塑知识工作者与日常软件的交互方式。 Skydive 通过屏幕叠加的文字、绘图和标注提示其操作，在执行发送消息或永久删除文件等动作前会请求用户许可；OpenAI 称捕获的图像、视频和音频不会被存储或保留，但若安全机制标记风险，交互转录或操作记录可能被保存。该功能面向所有 ChatGPT Pro 用户（欧洲经济区、瑞士和英国除外）以及商业高级版用户，使用前需授予 macOS 屏幕录制与辅助功能权限；值得注意的是，OpenAI 官方材料称“超过 10 倍”，而部分媒体则报道为 26 倍，具体提速数字因来源而异。

telegram · zaihuapd · 12月14日 19:11

**背景**: 电脑操控型智能体（computer-use agent）是指不再只输出文字，而是能“看”屏幕并控制鼠标键盘来操作真实应用的 AI 系统——这一能力最早由 OpenAI 以 Operator 形式预览，后并入 ChatGPT。OSWorld 2.1 是由 xlang-ai 研究社区发布的评测基准，包含 108 个长周期电脑操作任务，覆盖从修整 PPT 到金融研究等日常生活与专业工作场景，被广泛用于比较智能体能力（Epoch AI 的一次审计发现其抽查的 50 个任务中有 36 个存在错误）。GPT-6.1 Terra 则是 OpenAI 主打视觉推理、精准电脑操控与更低部署成本的模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://learn.chatgpt.com/docs/features/skydive">Skydive | ChatGPT Learn</a></li>
<li><a href="https://arxiv.org/abs/2606.29537">[2606.29537] OSWorld 2.0: Benchmarking Computer Use Agents on ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT`, `#computer-use agents`, `#AI agents`, `#macOS`

---

<a id="item-2"></a>
## [豆包手机助手今晚下线系统级智能体服务](https://o.doubao.com/NaviX-Ultra) ⭐️ 7.0/10

豆包手机助手发布公告称，将于今晚 22 点下线系统级智能体服务，涉及努比亚 M153 和 NaviX Ultra 两款机型，核心的读屏与模拟点击功能将随之停用。受影响用户只能改用普通豆包 App 和语音助手。 这是一次少见的大型平台公开回退，释放出明确信号：接管第三方 App 界面的系统级智能体模式遭遇了应用生态的强烈抵制。转向由应用方各自开放能力的 Android 系统接口方案，也为“手机上的 AI 操作由谁授权”这一问题确立了先例。 公告既未说明停服原因，也未给出退换货方案，仅让用户联系努比亚客服。新的接入文档则转向 Android 系统接口，由应用方自行开放功能，账号、数据和交易都留在原 App 内，不再经由豆包经手。

telegram · zaihuapd · 12月14日 06:22

**背景**: 国内的系统级手机智能体通常依赖 Android 的无障碍服务 AccessibilityService，这一接口本是为帮助残障用户而设计的，能够读取屏幕上的视图树并发送模拟点击，正因如此助手才能在微信、支付宝不配合的情况下替用户操作。谷歌推出的 AppFunctions API 及配套 Jetpack 库则提供了官方认可的替代路径：应用把可调用的函数注册到 Android 系统内的注册表中，类似设备端的 MCP（Model Context Protocol）服务器，供 Gemini 等智能体调用。努比亚 M153 与 NaviX Ultra 正是主打这类系统级智能体自动化的 AI 机型，而此前微信、淘宝、支付宝、美团、拼多多等应用已拒绝接入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.android.com/ai/appfunctions">Overview of AppFunctions | AI | Android Developers</a></li>
<li><a href="https://developer.android.google.cn/guide/topics/ui/accessibility/service?hl=zh-cn">创建无障碍服务 | Android Developers</a></li>
<li><a href="https://blog.csdn.net/weimingjue/article/details/82744146">android 辅助功能（无障碍） AccessibilityService 实战入门详解</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Android`, `#mobile OS`, `#app ecosystem`, `#product shutdown`

---

<a id="item-3"></a>
## [DeepSeek-V4.1-Flash-1214 发布：强化电脑自主操作，英伟达与昇腾 950DT 联合训练](https://api-docs.deepseek.com/zh-cn/updates/#deepseek-v41-flash-1214-%E6%9B%B4%E6%96%B0) ⭐️ 7.0/10

DeepSeek 发布 DeepSeek-V4.1-Flash-1214，这是 V4.1 Flash 模型系列的最新迭代版本，官方称其通过英伟达与昇腾 950DT 联合训练完成。此次更新的重点是强化模型自主使用电脑执行长程复杂任务的能力：借助 Agent 框架，用户只需授予相应权限并给出明确指令，模型即可在后台操作电脑、读取屏幕信息并完成一系列操作以达成任务目标。 英伟达与昇腾联合训练是一个值得关注的信号，说明国产 AI 芯片在面向前沿规模的大模型训练（而不仅是推理）上开始具备可行性，这对受出口管制约束的中国 AI 团队意义重大。在能力层面，长程电脑操作智能体推动模型从对话式交互走向真正驱动桌面环境的软件，而这正是各大 AI 实验室激烈竞争的方向。 本次公告的技术细节较为有限，未披露参数量、基准测试成绩、上下文长度，也未给出昇腾训练路径的性能数据。文中还指出，电脑操作能力需用户主动授予权限并给出明确指令才会启用，且 DeepSeek 仅提供了更新日志与 Hugging Face 入口，而非完整技术报告。

telegram · zaihuapd · 12月14日 11:45

**背景**: 昇腾 950DT 是华为昇腾 950 系列的人工智能处理器，主要面向推理 Decode 阶段与训练场景；该芯片由华为副董事长徐直军于 2025 年 9 月 18 日华为全联接大会上首次公布，原计划 2026 年第四季度推出，后提前至 2026 年 8 月部署于华为云平台。它采用 Da Vinci v5 架构，配备 144GB 的 HiZQ 2.0 HBM、约 4TB/s 内存带宽、2TB/s 互联带宽以及约 1 PFLOPS 的 FP8 算力。有报道称，DeepSeek 团队投入数月时间重写底层代码，从英伟达主导的 CUDA 生态迁移到华为 CANN 异构计算架构，以在昇腾平台上获得较好性能。Computer-Use Agent（CUA）是一类通过感知屏幕画面、模拟人类操作图形界面来绕开 API 限制的智能体，而长程（long-horizon）智能体任务指的是需要大量串联步骤和较长时间跨度、而非单轮交互即可完成的任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E6%98%87%E8%85%BE950DT%E8%8A%AF%E7%89%87/66772879">昇腾950DT芯片_百度百科</a></li>
<li><a href="https://mirrorfrog.com/docs/cards/huawei/ascend-950dt/">Huawei Ascend 950DT (昇腾 950DT) | AI 算力卡百科 | 252 款 AI 芯片...</a></li>
<li><a href="https://www.cls.cn/detail/2552377">DeepSeek跑上 昇 腾 ，国产 算 力 替代还要闯几关</a></li>

</ul>
</details>

**标签**: `#LLM`, `#DeepSeek`, `#AI Agents`, `#Computer Use`, `#AI Hardware`

---

<a id="item-4"></a>
## [字节跳动发布 Seed3D 3.0：几何最高 4K、纹理最高 8K](https://seed.bytedance.com/zh/seed3d_3_0) ⭐️ 7.0/10

12 月 14 日，字节跳动发布 3D 生成大模型 Seed3D 3.0，几何分辨率最高达 4K、纹理分辨率最高达 8K，并提供五档几何生成精度，其中 Medium 档即可达到上一代 Seed3D 2.0 的几何生成水平。新模型支持输入 1 至 6 张不同视角参考图，新增语义级部件拆分、遮挡区域补全，以及在保持原有空间位置的前提下对指定部件独立精修的能力。 几何达到 4K、纹理达到 8K 并结合部件级精修，使图生 3D 从屏幕上的静态预览走向可用于物理仿真、机器人操作训练、工业设计与装配仿真的生产级资产；同时模型已在即梦上线、后续将通过火山引擎提供 API，意味着这是可直接使用的产品化能力，而非研究演示。 除分辨率之外，Seed3D 3.0 用端到端的部件化建模替代了传统“整体生成再人工拆件”的流程：从语义上规划拆分逻辑，到补全遮挡区域的几何，再到对选定部件单独精修并把该部件保留在原位坐标上，实现一键回装，同时未选中部分的几何严格保持不变。第三方工具文档还提到其可输出 PBR 贴图并导出 GLB、OBJ、FBX、USD、USDZ 等格式，不过官方发布说明的重点仍在几何精度档位与多视角输入能力上。

telegram · zaihuapd · 12月14日 12:34

**背景**: 图生 3D 生成模型会把一张或多张物体照片转成带纹理的三维网格。长期存在的难点是：被遮挡的表面在输入中并不可见，模型必须自行推测合理几何；而且生成结果通常是一个整体网格，后续编辑非常困难。Seed3D 是字节跳动自研的 3D 生成模型系列，从 Seed3D 1.0 起就公开发布，并在 ULIP-I、Uni3D-I 等几何对齐指标上做过评估；Seed3D 3.0 是该系列面向生产场景的新一代版本，更强调高精度与可编辑的部件级结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/seed3d_3_0">Seed3D 3.0 正式发布 - seed.bytedance.com</a></li>
<li><a href="https://www.smarthey.com/detail/459230003730.html">字节发布Seed3D 3.0：支持4K几何+8K纹理+部件级精修，全面适配工业级3...</a></li>
<li><a href="https://wavespeed.ai/zh-CN/seed-3d-studio">Seed3D 3.0 工作室 — 字节跳动 AI 图片转 3D | WaveSpeedAI</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#ByteDance Seed`, `#generative AI`, `#texture synthesis`, `#multiview reconstruction`

---

<a id="item-5"></a>
## [谷歌 Gemini 应用上线智能体标签页，支持持续主动对话](https://9to5google.com/2026/12/14/gemini-app-agent/) ⭐️ 7.0/10

谷歌在 Gemini 应用中新增了“Gemini 智能体”标签页，提供可持续、会主动发消息的对话助手，覆盖 Web、Android、iOS、macOS 和 Windows 平台。该智能体可调用 Gmail、日历、Drive 等第一方应用，在美国还支持网页浏览、拨打电话以及通过 Google Pay 代为购物。该功能今日起在澳大利亚、加拿大、韩国和美国免费上线，并计划于明年初扩展至更多国家。 将智能体形态的助手以免费方式、跨所有主流平台推送给全体用户，是消费级智能体 AI 的一个标志性节点，意味着智能体正从开发者演示走向大众日常流程。这也加大了对手的竞争压力，并率先为“用户愿意授予助手多少自主权（涉及邮件、日历与支付）”树立了参考范例。 用户可从侧边栏新增的 Agent 标签页进入，能连续提问、分配任务并接续已有对话线程，该功能同样支持 Gemini Live 语音交互。发送消息、完成购买等关键操作需要一键或语音批准，保留了人工确认环节；网页浏览、打电话和代购能力目前仅限美国地区。

telegram · zaihuapd · 12月14日 17:26

**背景**: Gemini Live 是谷歌的语音对话模式，最早于 2024 年 Google I/O 大会上展示，并随 Pixel 9 系列发布正式推出，用户可与助手自然对话，随时打断或中途切换话题。AI“智能体”通常指能够持续记住任务状态、自主在多个工具或应用之间执行动作、并且可以主动发起交互而不仅仅是被动回应单条提示的助手。Google Pay 是谷歌的支付服务，用于线上与线下购物，这也是智能体代为下单时所依赖的支付能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gemini.google/overview/gemini-live/">Gemini Live – Ask AI a question in any mode you choose</a></li>
<li><a href="https://pay.google.com/about/">Google Pay - Seamlessly Pay Online, Pay In Stores or Send Money</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Google Gemini`, `#product-launch`, `#consumer-ai`, `#assistants`

---