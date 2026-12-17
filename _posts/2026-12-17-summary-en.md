---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17 23:02:24 +0000
lang: en
report: default
---

> From 83 items, 6 important content pieces were selected

---

1. [Dirty Wrap kTLS Flaw Lets Local Linux Users Gain Root](#item-1) ⭐️ 8.0/10
2. [Tencent Hunyuan launches Hy Image 3.5 for professional visual design](#item-2) ⭐️ 6.0/10
3. [Google Tests Forcing Sign-In Instead of CAPTCHA When Paging Search Results](#item-3) ⭐️ 6.0/10
4. [CICC: ByteDance&\#x27;s Hongguo hits 224M DAU, 173 minutes per user daily](#item-4) ⭐️ 6.0/10
5. [Apple Tightens Mainland China Apple Account Region-Switching Rules](#item-5) ⭐️ 6.0/10
6. [AMD Discloses Radeon vBIOS Flaws; RX 5000 and RX 6000 Get No Fix](#item-6) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Dirty Wrap kTLS Flaw Lets Local Linux Users Gain Root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has published working exploit code for CVE-2026-145930, nicknamed &quot;Dirty Wrap,&quot; a flaw in the Linux kernel&\#x27;s kTLS \(kernel TLS\) subsystem that lets an unprivileged local user overwrite read-only files in the page cache and escalate to root. The exploit has been confirmed to work against default configurations on six major Linux distribution families. The vulnerability spans unfixed kernels from v4.20 through v7.4-rc6 plus backports such as RHEL 8.10, so a very large share of current enterprise servers, cloud images and CI runners running RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10, Debian 12/13 or Ubuntu 24.04 are exposed. Because it yields a generic write primitive into the page cache, a host that has the tls module loaded also becomes a container-escape target from an otherwise default Docker container. The flaw cannot be triggered remotely: an attacker needs local code execution and the tls kernel module to be loaded, and Ubuntu 26.04 is generally impractical to exploit because module loading is restricted by default. RHEL/CentOS 6 and 7 are unaffected, while affected systems include RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10, Debian 12/13 and Ubuntu 24.04.

telegram · zaihuapd · Dec 17, 03:32

**Background**: kTLS \(kernel TLS\) is a TCP upper-layer protocol that moves the TLS record layer out of userspace libraries such as OpenSSL and into the Linux kernel, which enables hardware TLS offload on NICs and zero-copy sendfile paths. The page cache is the kernel&\#x27;s in-memory copy of file contents, so being able to write to the cached copy of a read-only file lets an attacker silently modify privileged binaries or configuration data without touching the file on disk. The &quot;Dirty&quot; moniker follows a naming convention popularized by earlier Linux page-cache overwrite bugs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kernel.org/doc/html/latest/networking/tls.html">Kernel TLS — The Linux Kernel documentation</a></li>
<li><a href="https://tproger.ru/news/uyazvimost-dirty-wrap-v-ktls-dayot-root-na-yadrah-linux-nachinaya-s">Уязвимость Dirty Wrap в kTLS даёт root на ядрах Linux начиная...</a></li>
<li><a href="https://delthas.fr/blog/2023/kernel-tls/">Using Kernel TLS ( kTLS ) and TLS NIC offloading with OpenSSL...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#CVE`, `#container escape`

---

<a id="item-2"></a>
## [Tencent Hunyuan launches Hy Image 3.5 for professional visual design](https://mp.weixin.qq.com/s/-QoneSVOidO5HAzHU0A8yg) ⭐️ 6.0/10

On December 17, Tencent Hunyuan released Hy Image 3.5, the full version of the earlier preview model, supporting text-to-image, image-to-image, up to 2K resolution and multi-turn continuous editing based on conversation history. The release adds three new capabilities — transparent generation, series/set generation, and visual referring — and accepts up to five reference images per request. With a published Tencent Cloud API price of ¥0.20 \(~US$0.03\) per 2K image and immediate availability in Yuanbao and WorkBuddy, Hy Image 3.5 pushes Tencent into the price- and controllability-driven competition among Chinese image generation models. Its emphasis on editability and character/brand consistency targets commercial design pipelines such as posters, storyboards, UI, e-commerce assets and game visuals rather than one-off artistic generation. Tencent reports that internal blind testing showed the official release beats the preview by over 30% overall, with Chinese text-to-image up 20%, Chinese image-to-image up 27% and multi-turn consistency up nearly 50%. These figures are self-reported with no disclosed evaluation methodology, and the announcement gives no architecture, training data or benchmark details.

telegram · zaihuapd · Dec 17, 08:59

**Background**: Hy Image 3.5 is positioned as a professional-grade model that can carry out precise edits, and follows an earlier preview version released by Tencent Hunyuan. The three new features address common production pain points: transparent generation produces images with alpha channels for direct compositing into layouts, series generation produces a consistent set of images from one prompt, and visual referring lets users point at a specific object or region to target edits. Multi-turn editing with reference images is what lets a designer keep a character or brand element stable across many iterations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cls.cn/detail/2565434">腾讯 混 元 发布 图 像 生成模型 Hy Image 3 . 5 大厂生 图 竞争再升级</a></li>
<li><a href="https://www.nodeloc.com/t/122722">Hy Image 3 . 5 - NodeLoc</a></li>
<li><a href="https://hk.investing.com/news/stock-market-news/article-1809372">騰訊 混 元 發佈 Hy Image 3 . 5 ：支持Agentic... | Investing.com 香港</a></li>

</ul>
</details>

**Tags**: `#image-generation`, `#text-to-image`, `#Tencent Hunyuan`, `#multimodal AI`, `#model-release`

---

<a id="item-3"></a>
## [Google Tests Forcing Sign-In Instead of CAPTCHA When Paging Search Results](https://searchengineland.com/google-search-testing-forcing-searchers-to-sign-in-to-get-more-search-results-484223) ⭐️ 6.0/10

As of December 2026, Google is running a limited test in which users who page past the first few pages of search results see a &quot;sign in to continue&quot; prompt instead of a CAPTCHA, requiring them to log in with a Google account to view more results. The message tells users to sign in to verify they are human and see additional results, and the gate only triggers after pagination, so the initial pages of results remain visible as before. If this experiment rolls out broadly, it would hit SEO rank-tracking tools and SERP-scraping services hardest, since deep-rank data collection typically requires paging through many result pages. It also marks a shift in Google&\#x27;s anti-bot strategy from anonymous challenge-response to identity-based gating, which could affect open web access for privacy-conscious users who browse logged out. The test is limited to a subset of users, and people have already encountered the prompt in Chrome&\#x27;s Incognito mode. The trigger is strictly post-pagination rather than on the first page load, which suggests Google is targeting sustained multi-page traversal — the exact pattern used by automated rank checkers — rather than casual single searches.

telegram · zaihuapd · Dec 17, 09:29

**Background**: Google has long used CAPTCHA and reCAPTCHA challenges — puzzles and behavioral checks aimed at distinguishing humans from bots — to block suspected automated traffic on search result pages. Meanwhile, a sizable industry of SERP APIs and rank-tracking tools exists precisely to scrape Google search results for ranking positions, featured snippets, People Also Ask boxes, and other SERP features, relying on proxies and anti-bot bypass to keep collecting data at scale. Requiring an actual Google account login raises the cost of that scraping, because identity-based gates are much harder to bypass than solving a challenge.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scraperapi.com/web-scraping/scrape-google-search-results/">How to Scrape Google Search Results with Python in 2026</a></li>
<li><a href="https://zenserp.com/">SERP API for Developers - Scrape Google Results in... | Zenserp</a></li>
<li><a href="https://datadome.co/guides/captcha/vs-recaptcha/">CAPTCHA vs . reCAPTCHA: What&#x27;s the Difference?</a></li>

</ul>
</details>

**Tags**: `#Google Search`, `#SEO`, `#web scraping`, `#anti-bot`, `#user authentication`

---

<a id="item-4"></a>
## [CICC: ByteDance&\#x27;s Hongguo hits 224M DAU, 173 minutes per user daily](https://weibo.com/1642634100/RwmRiDDh3) ⭐️ 6.0/10

CICC&\#x27;s report &quot;AI Applications Reference \(8\): AI Short Dramas&quot; states that ByteDance&\#x27;s Hongguo \(红果\) free short-drama platform reached 224 million daily active users in November with an average of 173 minutes of use per user per day, exceeding Douyin, Bilibili, WeChat and Xiaohongshu. The report argues ByteDance has assembled a closed loop in which Seedance and Jimeng supply production tools, Tomato Novel feeds IP, and Douyin plus Hongguo handle distribution and monetization. The figures suggest AI-generated short drama has moved from experiment to a mass-market consumption format with engagement levels above China&\#x27;s biggest general-purpose apps, making it a leading test case for AI content commercialization. If the closed loop holds, it gives ByteDance a repeatable pipeline from model to IP to distribution to ad revenue that rivals would need to replicate. The report notes that all top five titles on Hongguo&\#x27;s overall chart in October were AI short dramas, that ByteDance&\#x27;s overseas app PineDrama surpassed 45 million monthly active users, and that short-drama viewing time within the WeChat ecosystem is roughly one-tenth of Hongguo&\#x27;s. It also cites QuestMobile data showing Hongguo&\#x27;s free short-drama MAU reached 356 million as of May 2026, up 79.1% year over year; the figures come from a single brokerage report with no disclosed methodology.

telegram · zaihuapd · Dec 17, 10:04

**Background**: Hongguo \(红果免费短剧\) is ByteDance&\#x27;s free, ad-supported short-drama app, where episodes run a couple of minutes each and are consumed in long vertical-video sessions. Seedance is ByteDance&\#x27;s Seed video generation model family, capable of producing 1080p clips from text or images with multi-shot narrative ability, while Jimeng \(即梦\) is its one-stop AI creation platform that includes a dedicated short-drama studio for scripting and production. Tomato Novel \(番茄小说\) is ByteDance&\#x27;s free reading app and serves as the IP source for adaptations, with Douyin and Hongguo acting as the distribution and advertising-monetization surface.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/zh/seedance">Seedance</a></li>
<li><a href="https://jimeng.jianying.com/ai-tool/generate">即 梦 AI - 一站式 AI 创 作 平台</a></li>

</ul>
</details>

**Tags**: `#AI短剧`, `#字节跳动`, `#行业报告`, `#用户数据`, `#内容平台`

---

<a id="item-5"></a>
## [Apple Tightens Mainland China Apple Account Region-Switching Rules](https://support.apple.com/zh-cn/118283) ⭐️ 6.0/10

Apple has updated its official support page to add new restrictions on switching an Apple Account&\#x27;s region when mainland China is involved: users moving their account to mainland China must first link a +86 phone number and complete SMS verification, and after the switch they must wait 90 days before changing regions again, with Apple Support unable to shorten or waive the waiting period. Separately, starting January 21, 2027, accounts moved out of mainland China must also wait 90 days before switching back, and if the account holder is the Family Sharing organizer, that restriction applies to every member of the group. Account region determines which App Store storefront, payment options, subscriptions and available apps a user can access, so a mandatory +86 number binding plus a non-waivable 90-day lockout materially raises the cost of hopping between the China and overseas storefronts. It matters to ordinary users, to developers distributing apps in China, and to anyone tracking China&\#x27;s increasingly strict account and identity-verification requirements for online services. Apple explicitly states that the 90-day waiting period cannot be shortened or skipped even through official customer support, and the January 21, 2027 expansion covers both accounts leaving mainland China and all members of a Family Sharing group organized by such an account holder. The +86 phone number and SMS verification step effectively ties a mainland China storefront to a concrete Chinese mobile identity, which is harder to work around than the previous region-selection flow.

telegram · zaihuapd · Dec 17, 13:47

**Background**: An Apple Account — formerly called an Apple ID — carries a region setting that governs which App Store storefront you see, what payment methods you can use, and which apps, media and subscriptions are available to you. Users have long switched regions to reach apps or content not offered in their own store, or to take advantage of regional pricing, and historically this could be done fairly freely through account settings. Family Sharing lets up to six people share purchases, subscriptions and storage under one organizer, whose account settings therefore determine what the whole group can access. China requires real-name mobile phone registration for online services, which is the broader regulatory backdrop for requiring a +86 number here.

<details><summary>References</summary>
<ul>
<li><a href="https://account.apple.com/">Manage your Apple Account</a></li>
<li><a href="https://idpier.com/blog/apple-family-purchase-approval">idpier.com/blog/ apple -family-purchase-approval</a></li>
<li><a href="https://support.goodnotes.com/hc/zh-cn/articles/10233548824335-Share-your-premium-Goodnotes-with-your-family-%E4%B8%8E%E6%82%A8%E7%9A%84%E5%AE%B6%E4%BA%BA%E5%85%B1%E4%BA%AB%E6%82%A8%E7%9A%84%E9%AB%98%E7%BA%A7-Goodnotes">Share your premium Goodnotes with your family...</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#China`, `#account-policy`, `#App Store`, `#platform-regulation`

---

<a id="item-6"></a>
## [AMD Discloses Radeon vBIOS Flaws; RX 5000 and RX 6000 Get No Fix](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 6.0/10

On December 8, 2026, AMD published two security bulletins disclosing vulnerabilities in Radeon graphics card firmware, chiefly the vBIOS, and confirmed that RX 5000 and RX 6000 series cards will not receive fixes because of hardware limitations. The most severe issue, CVE-2023-20502, carries a CVSS 4.0 score of 8.5, while the RX 7000 series already has patched firmware and the RX 9000 series is unaffected. This is a vendor end-of-life decision that leaves a large installed base of RX 5000 and RX 6000 owners permanently exposed to a high-severity firmware flaw with no remediation path. It also highlights how GPU firmware sits outside the normal driver update pipeline, meaning users cannot rely on routine software updates for security fixes. AMD attributes the lack of fixes to post-production firmware update limitations and, in some cases, insufficient internal memory on the cards; the attack vector primarily requires local access. Because the fix lives at the firmware level, it cannot be delivered through Windows Update or the standard AMD control panel, so RX 7000 owners must apply the update manually. CVE-2023-20502 specifically concerns the video boot loader.

telegram · zaihuapd · Dec 17, 15:02

**Background**: The vBIOS is firmware embedded directly on the graphics card rather than part of the regular driver, and it initializes the hardware and handles low-level operations before the operating system takes over. Because it is baked into the board&\#x27;s flash memory, patching it requires a vendor-supplied firmware image plus the card&\#x27;s ability to store and reflash it. CVSS 4.0, published by FIRST in November 2023, is the current version of the Common Vulnerability Scoring System used to rate such flaws, with 8.5 indicating high severity.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/amd-reveals-serious-security-flaws-affecting-radeon-rx-5000-rx-6000-rx-7000-gpus-but-older-cards-wont-receive-fixes/">AMD Reveals Serious Security Flaws Affecting Radeon RX 5000, RX...</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000...</a></li>
<li><a href="https://pro-gamer.gg/amd-radeon-rx-7000-vbios-security-update/">Radeon RX 7000 Security Alert: Why Drivers Won&#x27;t Fix AMD VBIOS ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#AMD`, `#GPU firmware`, `#CVE`

---