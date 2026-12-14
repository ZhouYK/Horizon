---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14 23:02:12 +0000
lang: en
report: default
---

> From 81 items, 5 important content pieces were selected

---

1. [OpenAI launches Skydive, letting ChatGPT control your Mac at up to 17× speed](#item-1) ⭐️ 8.0/10
2. [Doubao Phone Assistant Pulls Its System-Level AI Agent Service Tonight](#item-2) ⭐️ 7.0/10
3. [DeepSeek Releases V4.1-Flash-1214 Trained Jointly on NVIDIA and Ascend 950DT](#item-3) ⭐️ 7.0/10
4. [ByteDance Seed3D 3.0 reaches 4K geometry and 8K textures](#item-4) ⭐️ 7.0/10
5. [Google Launches Free Proactive Gemini Agent in Gemini App](#item-5) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI launches Skydive, letting ChatGPT control your Mac at up to 17× speed](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use) ⭐️ 8.0/10

OpenAI is rolling out a feature called Skydive to the ChatGPT desktop app for macOS, which lets the assistant operate the computer on the user&\#x27;s behalf — clicking through apps, editing files and working in the browser — with the company claiming speeds up to 17× faster than its previous computer-use capability. The feature runs on the new GPT-6.1 Terra model, accepts live screen video plus voice input, and is said to complete tasks on the OSWorld 2.1 benchmark in about 2 minutes versus roughly 11 minutes for the old approach. This is one of the first broad consumer rollouts of an agentic computer-use interface, moving ChatGPT from answering questions to actually driving a desktop, which positions OpenAI against rival agent products and reshapes how everyday knowledge work gets done. If the performance claims hold up, it could make long-horizon desktop automation practical for mainstream users rather than a demo-only capability. OpenAI&\#x27;s own materials describe Skydive as running at speeds &quot;over 10× faster&quot; than existing computer-use capabilities, so the 17× figure is a specific internal measurement rather than a general guarantee. Skydive can draw annotations and text directly on the screen, asks for permission before consequential actions like sending messages or permanently deleting files, and OpenAI says captured screen images, video and audio are not stored — though interaction transcripts or action logs may be kept when safety systems flag a risk. It is available to all Pro users outside the EEA, Switzerland and the UK, plus Business Premium users, and is rolling out gradually.

telegram · zaihuapd · Dec 14, 19:11

**Background**: &quot;Computer use&quot; agents are AI systems that observe a screen and issue mouse and keyboard actions to complete tasks across ordinary apps rather than through dedicated APIs. OSWorld 2.0/2.1 is a benchmark from XLANG Lab that evaluates such agents on 108 long-horizon workflows across everyday and professional work, and it has become a common yardstick for measuring how reliably an agent can finish real multi-step tasks. GPT-6.1 Terra is OpenAI&\#x27;s fast, efficient model positioned for visual reasoning and precise computer use, succeeding GPT-5.6 Terra.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac">Using Skydive on your Mac - OpenAI Help Center</a></li>
<li><a href="https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/">OSWorld 2 . 1 : Evaluating computer - use agents on... | Snorkel AI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#computer-use agents`, `#AI agents`, `#macOS`

---

<a id="item-2"></a>
## [Doubao Phone Assistant Pulls Its System-Level AI Agent Service Tonight](https://o.doubao.com/NaviX-Ultra) ⭐️ 7.0/10

Doubao Phone Assistant announced it will shut down its system-level AI agent service at 22:00 tonight on the Nubia M153 and NaviX Ultra, disabling core screen-reading and simulated-click capabilities so users fall back to the regular Doubao app and voice assistant. The notice gives no reason for the shutdown and offers no refund or exchange plan, directing users only to Nubia customer support. It is a prominent test case of a major Chinese AI assistant rolling back OS-level agent automation in the face of app-ecosystem resistance, which likely signals a broader shift toward app-controlled Android APIs where account, data and transactions stay inside the original app. Other vendors planning phone-level agents will have to negotiate with dominant super-apps rather than automate them from the outside. The retired features rely on Android AccessibilityService-style screen reading and simulated clicks, which can drive any app without its consent — precisely the capability apps objected to. The new integration documentation pivots to Android system interfaces where each app opens its own functions, keeping login credentials, data and payment flows under the app&\#x27;s control.

telegram · zaihuapd · Dec 14, 06:22

**Background**: Android&\#x27;s AccessibilityService is the official API behind screen readers such as TalkBack and Switch Access, and because it can read screen content and inject gestures, it is widely repurposed by third-party AI agents to operate apps on the user&\#x27;s behalf. Doubao&\#x27;s system-level agent shipped on Nubia handsets as an OS-integrated assistant that could carry out multi-step tasks across apps. However, WeChat, Taobao, Alipay, Meituan and Pinduoduo had already refused to integrate, and many other apps blocked Doubao from acting in a user&\#x27;s place.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.android.com/guide/topics/ui/accessibility/service">Create an accessibility service | Android Developers</a></li>
<li><a href="https://github.com/tokenarc/open-jarvis">GitHub - tokenarc/open-jarvis: Open source Android AI agent .</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Android`, `#mobile OS`, `#app ecosystem`, `#product shutdown`

---

<a id="item-3"></a>
## [DeepSeek Releases V4.1-Flash-1214 Trained Jointly on NVIDIA and Ascend 950DT](https://api-docs.deepseek.com/zh-cn/updates/#deepseek-v41-flash-1214-%E6%9B%B4%E6%96%B0) ⭐️ 7.0/10

DeepSeek has iterated its V4.1 Flash model to a new version, DeepSeek-V4.1-Flash-1214, which the company says was trained jointly on NVIDIA and Huawei Ascend 950DT hardware. The release emphasizes autonomous long-horizon computer operation: through an Agent framework, users grant permissions and give an instruction, and the model then operates the computer in the background and reads screen information to complete a sequence of actions. The hardware claim is the more consequential signal, since it suggests China&\#x27;s domestic AI accelerators are becoming viable for frontier-scale LLM training rather than only inference. Combined with stronger agentic computer-use, it positions DeepSeek to compete in the fast-growing market for models that can drive a desktop or browser autonomously. The update is a small, date-stamped iteration rather than a new family: the -1214 suffix follows earlier V4.1 Flash releases, and third-party writeups describe the line as a 552B-parameter MoE model with native multimodal support whose API model name is deepseek-flash. No benchmarks, pricing, or details on how training was split between NVIDIA and Ascend hardware were disclosed, and the computer-use capability is bounded by the permissions the user grants.

telegram · zaihuapd · Dec 14, 11:45

**Background**: DeepSeek&\#x27;s V4.1 Flash is a lighter, faster tier of its model lineup positioned for high-throughput, cost-sensitive workloads with native multimodal input, and each iteration is released under the deepseek-flash API name and documented in the company&\#x27;s public update log. Huawei&\#x27;s Ascend 950DT is an AI processor in the Ascend 950 series aimed at both inference decode and training: it was first announced at Huawei Connect in September 2025 and has since been deployed on Huawei Cloud, using a chiplet design that packages multiple AI dies with high-speed on-chip memory and a unified memory architecture. Training a frontier-class LLM across two entirely different hardware stacks is technically demanding because it requires bridging different interconnect, memory, and kernel toolchains.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E6%98%87%E8%85%BE950DT%E8%8A%AF%E7%89%87/66772879">昇腾950DT芯片 - 百度百科</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2071600226377502981">昇腾 950DT 分析报告 - 知乎</a></li>
<li><a href="https://bigolab.com/guides/3112-deepseek-v41-flash-what-is">DeepSeek V4.1 Flash 是什么：0731、V4.1、1017 三个版本的区别、结构...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#DeepSeek`, `#AI Agents`, `#Computer Use`, `#AI Hardware`

---

<a id="item-4"></a>
## [ByteDance Seed3D 3.0 reaches 4K geometry and 8K textures](https://seed.bytedance.com/zh/seed3d_3_0) ⭐️ 7.0/10

On December 14, ByteDance released Seed3D 3.0, a 3D generation model that supports geometry resolution up to 4K and texture resolution up to 8K, with five geometry precision tiers where the Medium tier already matches the geometry quality of the previous Seed3D 2.0. The model accepts 1 to 6 reference images from different viewpoints and adds semantic-level part decomposition, occlusion-region completion, and independent refinement of selected parts while preserving their original spatial positions; it is now live on Jimeng \(即梦\) and an API is planned for Volcano Engine. The jump to 4K geometry and 8K textures, combined with multi-view conditioning and part-level editing, pushes AI-generated 3D assets closer to production-ready quality for games, film, e-commerce and XR pipelines that previously needed manual retopology and texturing. Immediate availability through Jimeng, with a Volcano Engine API coming, means the capability is accessible to creators and enterprise developers rather than being limited to a research demo. The model accepts anywhere from one to six reference views to improve structural and texture consistency, and its semantic part segmentation works at a semantic level rather than simple geometric clustering, allowing parts to be refined individually while staying registered in the same 3D space. Hidden or unseen regions left by occlusion are completed automatically, and the five precision tiers let users trade off fidelity against generation cost—though no benchmark numbers, licensing terms, or API pricing were disclosed.

telegram · zaihuapd · Dec 14, 12:34

**Background**: 3D generation models turn images or text into 3D assets, typically producing a mesh \(geometry\) plus textures; geometry resolution governs how fine the surface shape is, while texture resolution governs how detailed the surface appearance is. Multi-view conditioning—feeding several photos of the same object—is a common way to reduce the geometric ambiguity inherent in single-image reconstruction, and occlusion completion addresses the parts of an object that simply are not visible in the inputs. Semantic part segmentation splits an object into meaningful components \(a chair&\#x27;s legs and back, a car&\#x27;s wheels and doors\), a capability that has recently become a focus for part-aware 3D generation pipelines such as Tencent&\#x27;s Hunyuan3D-Part, because it makes downstream rigging, animation and editing far easier.

<details><summary>References</summary>
<ul>
<li><a href="https://ramdi.fr/github-stars/tencent-hunyuan3d-part-a-two-stage-pipeline-for-semantic-3d-mesh-part-segmentation-and-generation/">Tencent Hunyuan 3 D - Part : a two-stage pipeline for semantic 3 D mesh ...</a></li>
<li><a href="https://arxiv.org/abs/2506.21544">[2506.21544] DeOcc-1-to-3: 3D De-Occlusion from a Single ... DeOcc-1-to-3: 3D De-Occlusion from a Single Image via Self ... DeOcc-1-to-3: 3D De-Occlusion from a Single Image DeOcc-1-to-3: 3D De-Occlusion from a Single Image via Self ... From occlusion to 3D: amodal completion-assisted single-view ... 3D Reconstruction Of Occluded Objects From Multiple Views A-Occ-Plant: Plant occluded point cloud completion via amodal ...</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#ByteDance Seed`, `#generative AI`, `#texture synthesis`, `#multiview reconstruction`

---

<a id="item-5"></a>
## [Google Launches Free Proactive Gemini Agent in Gemini App](https://9to5google.com/2026/12/14/gemini-app-agent/) ⭐️ 7.0/10

Google introduced a new &quot;Gemini agent&quot; tab in the Gemini app that offers continuous, proactive conversations where users can ask follow-ups, assign tasks, and resume existing threads, alongside Gemini Live support. The rollout starts today in Australia, Canada, Korea, and the United States across web, Android, iOS, macOS, and Windows and is free for all users, with more countries planned for early next year. Shipping an agentic assistant that acts across Gmail, Calendar, and Drive to all users for free makes Google one of the first major consumer platforms to put proactive, action-taking AI in front of a mass audience. It also raises the competitive bar for rival assistants and sets an early template for how consumer permissions and approvals around agent-initiated actions will work. The agent can tap first-party Google apps such as Gmail, Calendar, and Drive, and in the US it additionally supports web browsing, placing phone calls, and purchases through Google Pay. Sensitive steps like sending a message or completing a purchase still require a one-tap or voice approval from the user, and availability and enrichment of features differ by market and platform.

telegram · zaihuapd · Dec 14, 17:26

**Background**: Gemini is Google&\#x27;s AI assistant app, and &quot;Gemini Live&quot; is its voice mode that lets you talk with the model in a natural back-and-forth conversation instead of typing prompts. &quot;Agentic&quot; AI refers to assistants that not only answer questions but also take multi-step actions on a user&\#x27;s behalf inside connected apps. Google has recently been prodding developers to connect third-party AI agents to Workspace data like Gmail and Drive through its Model Context Protocol \(MCP\) support, and this personal agent follows an enterprise agent announcement made the previous week.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/14/gemini-app-agent/">&#x27;Gemini agent&#x27; coming to Gemini app as continuous, proactive chat</a></li>
<li><a href="https://chromeunboxed.com/geminis-new-proactive-agent-remembers-your-day-and-runs-errands-for-free/">Gemini’s new proactive agent remembers your day and runs ...</a></li>
<li><a href="https://www.androidheadlines.com/2026/12/google-gemini-agent-proactive-assistant-gemini-live.html">Google Launches Free Proactive Gemini Agent - Android Headlines</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Google Gemini`, `#product-launch`, `#consumer-ai`, `#assistants`

---