---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 335 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：新增 FP8-KV 注意力、NVFP4 KV 缓存与 CAKE 后端](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌发现 Debian anacron 软件包藏有 root 后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布：Rust 重写的抗审查点对点网络](#item-tech-news-3) ⭐️ 7.0/10
4. [《Grug 脑开发者》：以原始人视角倡导代码简洁](#item-tech-news-4) ⭐️ 7.0/10

**国际时事**
1. [空袭也门拉斯伊萨港船只，霍尔木兹海峡油轮起火](#item-world-news-1) ⭐️ 9.0/10
2. [中国警告美国芯片法案将引发全球供应链混乱](#item-world-news-2) ⭐️ 8.0/10
3. [美国与古巴紧张关系为何升级：军事威胁与石油封锁](#item-world-news-3) ⭐️ 8.0/10
4. [特朗普再威胁伊朗，2027 年战争前景分析](#item-world-news-4) ⭐️ 8.0/10
5. [特朗普将签署限制中国芯片出口法案](#item-world-news-5) ⭐️ 8.0/10
6. [特朗普威胁动武 古巴宣布高度战备](#item-world-news-6) ⭐️ 8.0/10

**国内时政**
1. [子弹库战国帛书《四时令》回归祖国 三卷终合璧](#item-china-news-1) ⭐️ 7.0/10
2. [宁夏第四次全国农业普查现场登记 2027 年 1 月 1 日启动](#item-china-news-2) ⭐️ 7.0/10
3. [广东通报六起违反中央八项规定精神典型问题](#item-china-news-3) ⭐️ 7.0/10
4. [浙江发布“十五五”应急管理规划](#item-china-news-4) ⭐️ 7.0/10
5. [中缅泰警方在妙瓦底抓获 478 名涉诈嫌疑人](#item-china-news-5) ⭐️ 7.0/10
6. [中共中央批准张占礼任上海市委委员、常委](#item-china-news-6) ⭐️ 7.0/10

**科学健康**
1. [规律运动使房颤负担减少 45%](#item-science-news-1) ⭐️ 7.0/10

**财经新闻**
1. [中国央行警示债券市场风险，此前收益率跌至纪录低点](#item-finance-news-1) ⭐️ 8.0/10
2. [海湾冲突重塑全球航空版图](#item-finance-news-2) ⭐️ 8.0/10
3. [软银无限期暂停 SB Energy IPO，5000 亿美元数据中心项目资金链承压](#item-finance-news-3) ⭐️ 8.0/10
4. [杰富瑞：SpaceX 将成 2027 年北美电力板块最大买家](#item-finance-news-4) ⭐️ 8.0/10
5. [2026 年市场回顾：指数微涨，个股剧烈分化](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [威猛乐队《Last Christmas》创纪录三度登顶英国圣诞榜](#item-culture-news-1) ⭐️ 8.0/10
2. [比尔绝杀野马，熊队雄狮锁定季后赛](#item-culture-news-2) ⭐️ 7.0/10
3. [文班亚马 41 分助马刺险胜尼克斯](#item-culture-news-3) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：新增 FP8-KV 注意力、NVFP4 KV 缓存与 CAKE 后端](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交和 427 位贡献者（107 位新贡献者），新增 Qwen4 MoE、Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0、SigLIP2 等模型支持，覆盖 NVIDIA、AMD ROCm、Intel XPU 和 CPU。技术上，Hopper SM90 通过 FlashAttention 4 获得原生 FP8-KV 注意力，新增 NVFP4 KV 缓存（全注意力层）与 FP8 滑动窗口层组合，以及新的 CAKE 注意力后端。性能方面，GLM-5.3-Flash 在 Hopper 上全专用解码带来 11.8–12.0% 端到端吞吐提升，Humming WNA16 线性层替代逐前向反量化带来 1.1–3.4x 端到端吞吐提升，精确 Triton top-k/top-p 采样器提速约 3 倍。打包方面，默认 CUDA 13.2 镜像与 cp311-abi3 轮子已发布，ROCm 10.1 和 XPU 也有对应安装方式。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是一个开源的高吞吐量 LLM 推理与服务引擎，支持 NVIDIA、AMD ROCm、Intel XPU 和 CPU 后端。v0.36.0 版本延续了项目的开发周期，发布说明描述了相对前一版本的变化，包括替换旧版量化内核（如 \`gptq\_gemm\`）和整合 Rust 前端。

**「影响」** 对于在 Hopper SM90 上运行 GLM-5.3-Flash 的用户，升级后可通过全专用解码获得 11.8–12.0% 的端到端吞吐提升；使用 Humming WNA16 线性层的模型可获 1.1–3.4x 提升。新的 FP8-KV 注意力仅适用于 Hopper SM90，需配合 FlashAttention 4 使用。

**标签**: `#vLLM`, `#LLM inference`, `#GPU acceleration`, `#model serving`, `#performance optimization`

---

<a id="item-tech-news-2"></a>
### [谷歌发现 Debian anacron 软件包藏有 root 后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行特定的 4 KB 载荷。后门自 2025 年 12 月起存在，藏在一项错误修复代码中，载荷内容未知，推测用于加载更多代码。团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是面向非持续开机系统的周期性任务调度器，通常以 root 权限运行，因此软件包中的后门构成供应链攻击风险。受影响版本通过 Debian 的 unstable、testing 和 experimental 分支分发，而 Debian stable 与 Ubuntu LTS 不受影响；Ubuntu 26.10（Stonking）中的 2.3-50ubuntu1 也在受影响范围内。

**「影响与应对」** 受影响的 Debian、Ubuntu 和 Kali 用户应检查系统中是否存在 /tmp 触发文件，并升级或禁用 anacron 以消除风险；该后门已获编号 CVE-2026-159651，攻击者只需有限的系统访问权限即可借此提升至 root 权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>
<li><a href="https://sidtechno.com/blog/anacron-backdoor-debian-ubuntu-affected-versions">The anacron Backdoor: Which Debian and Ubuntu Versions…</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**标签**: `#security`, `#backdoor`, `#debian`, `#anacron`, `#supply-chain`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写的抗审查点对点网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 正式发布，这是由原作者 Ian Clarke 主导、以 Rust 重写的抗审查点对点网络版本，面向关注去中心化与隐私软件的用户。新版本与旧版 Java 实现（后更名为 Hyphanet）最终实现相同目标，但采用 WebAssembly 技术，并提供了 \`freenet service\` 命令和 Mac 应用等新的使用方式。社区讨论集中在匿名性权衡、安装卸载体验以及 Wasm ABI 碎片化等问题。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 是 Ian Clarke 于 2000 年代初创建的抗审查 P2P 网络，最初以 Java 实现，旨在提供去中心化的万维网替代方案。据社区用户观察，原 Java 实现数年前已更名为 Hyphanet，而本次发布的 Freenet 1.0 是同一作者主导的 Rust 重写版本，两者实现相同的核心协议。

**「影响」** 对希望停止服务或卸载 Freenet 的用户来说，当前版本的卸载流程存在实际障碍：有用户报告执行 \`freenet service uninstall\` 后服务仍在运行，关闭 Mac 应用后进程仍未退出，且安装过程创建了需要手动删除的 root 所有的符号链接。这意味着在系统集成和清理机制完善之前，用户可能难以干净地停止或彻底移除该软件。

**「社区讨论」** 在讨论中，hn\_submit 提出若 Freenet 不能提供强匿名性，则相对其运行其上的“真实互联网”缺乏独特卖点，并认为匿名性同时带来非法内容和真正言论自由；nperez 则报告了卸载时服务仍在运行、Mac 应用未退出以及需手动删除 root 所有的符号链接的体验。另有 spankalee 指出 WebAssembly 平台各自为政的 ABI 让工具链难以自动支持宿主平台，socalgal2 则请求用通俗语言解释白皮书。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#peer-to-peer`, `#censorship resistance`, `#Rust`, `#decentralized networks`

---

<a id="item-tech-news-4"></a>
### [《Grug 脑开发者》：以原始人视角倡导代码简洁](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug 脑开发者》是一篇以原始人口吻写成的编程随笔，主张用简单、显式的代码对抗软件复杂度，全文发布于 grugbrain.dev。文章的核心论点是“复杂度非常非常糟糕”，并建议开发者优先编写易于理解和维护的代码，而非追求抽象或微优化。该文自 2022 年发布以来持续被社区视为初级工程师的必读材料，本次 Hacker News 讨论再次将其推荐给新入行的开发者。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 这篇随笔由 Carson Gross 撰写，发布在 grugbrain.dev 上，其 GitHub 仓库由 bigskysoftware 维护。它以穴居人（grug brain）的口吻汇集作者多年编程的经验教训，主张复杂性是软件问题的根源，简单、显式的代码优于精巧的抽象。

**「实际影响」** 对初级开发者而言，文章提供了一个可操作的检查标准：写代码时想象五年后他人接手调试、维护和扩展的场景，并为此牺牲不必要的效率优化。社区评论者（如 sean\_the\_geek）明确表示会以此指导新人。

**「社区讨论」** 评论中既有强烈推荐也有反思：vanyle 称这是“唯一需要的编程文章”，建议每个初级工程师入职时首先阅读；vnorilo 则提出不同看法，认为多数意大利面条式代码并非源于过度抽象，而是简单增量改动层层叠加、缺乏架构的结果，因此“复杂度”的定义本身值得商榷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://github.com/bigskysoftware/grugbrain.dev">GitHub - bigskysoftware/ grugbrain . dev : The Grug Brained Developer</a></li>
<li><a href="https://www.lulu.com/shop/carson-gross/the-grug-brained-developer/paperback/product-2m47wqg.html">The Grug Brained Developer</a></li>

</ul>
</details>

**标签**: `#software complexity`, `#simplicity`, `#software engineering`, `#programming philosophy`, `#technical writing`

---

## 国际时事

<a id="item-world-news-1"></a>
### [空袭也门拉斯伊萨港船只，霍尔木兹海峡油轮起火](https://www.aljazeera.com/news/liveblog/2026/12/26/iran-war-live-air-strike-hits-vessel-at-yemens-houthi-run-ras-isa-port?traffic_source=rss) ⭐️ 9.0/10

12 月 26 日，也门胡塞武装控制的拉斯伊萨燃料港一艘船只遭空袭；伊朗海军称两艘油轮在霍尔木兹海峡以东触雷起火。伊拉克什叶派武装“真主党旅”声称对周四袭击科威特一处美军基地的无人机攻击负责。伤亡和损失数字尚未公布，伊朗海军说法与“真主党旅”声明均未经独立核实。

rss · Al Jazeera · 12月26日 00:00

**「背景」** 伊朗战争始于 2026 年 2 月 28 日。2026 年 3 月 1 日，一架伊朗单向攻击无人机袭击了科威特舒艾巴港的美军战术作战中心，该中心由从阿里夫詹营地转移的后勤单位使用。2026 年 12 月 25 日，伊拉克的卡塔伊卜真主党声称对科威特一处美军基地发动无人机袭击，称这是对近期从该基地发动的美军空袭伊拉克的报复。

**「市场与航运影响」** 霍尔木兹海峡航运自 2026 年 2 月 28 日以来基本中断（tool-3-1），本周第三起油轮触雷事件使油价逼近每桶 91 美元，10 年期美债收益率升破 5%（tool-3-2）。历史先例显示，油轮战争曾使商业航运下降 25%并推高油价（tool-3-3），显示当前事件对全球能源市场和金融市场的直接冲击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Port_Shuaiba_drone_attack">2026 Port Shuaiba drone attack - Wikipedia</a></li>
<li><a href="https://apnews.com/article/christmas-mideast-gaza-25-december-2026-3fca42eebe76f34017d905e028e1c84a">Iran-backed militia in Iraq says it targeted a US base in ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2l6N2NyTUVoRnlkVi1taXRoTm95Z0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - Shipping incidents in Strait of Hormuz - Overview</a></li>
<li><a href="https://www.strausscenter.org/strait-of-hormuz-tanker-war/">Strait of Hormuz - Tanker War - Strauss Center</a></li>

</ul>
</details>

**标签**: `#Iran`, `#Yemen`, `#Houthis`, `#Strait of Hormuz`, `#US military`

---

<a id="item-world-news-2"></a>
### [中国警告美国芯片法案将引发全球供应链混乱](https://www.bbc.co.uk/news/articles/c9x22ny8pjpno?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

美国国会本周通过新的芯片出口管制法案，总统特朗普于 12 月 24 日表示“我将签署它”，该法案将收紧芯片出口许可条件、要求追踪芯片位置并加强对芯片制造设备的管控。中国商务部在 12 月 25 日发表声明，称该立法“严重干涉他国主权”并“严重破坏国际经济贸易秩序”，警告若法案实施将“不可避免地引发国际供应链的大规模中断和混乱”，并誓言“中国将坚决采取反制措施”。这一强硬表态使本周早些时候中美两国宣布的贸易战休战延期前景受到质疑，该延期旨在消除关税和中国对美稀土出口的不确定性。

rss · BBC World · 12月25日 14:01

**「背景」** 美国国会近期加速推进对华芯片出口管制立法：参议院于约 5 天前一致通过相关法案，众议院于约 3 天前也以一致同意方式通过，旨在限制中国获取最先进美国芯片技术。这些法案随后提交至总统签署，构成当前中国商务部警告的直接前因。

**「影响分析」** 新法案可能直接冲击美国盟友的企业：欧盟和日本已批评该措施，荷兰的 ASML 公司警告称，新法律可能“进一步扰乱全球半导体供应链，加剧现有短缺”，因为其低端设备和服务可能受影响。中国控制着全球约 90%的稀土精炼能力，并曾将其作为贸易谈判筹码，这为北京提供了潜在的反制工具。美国公司也警告销售将受损，分析师丹·艾夫斯估计，在最坏情况下，英伟达 15%至 20%的芯片销售可能受到影响。

<details><summary>参考链接</summary>
<ul>
<li>Senate approves AI chip export control bills amid Nvidia scandal, sends to House</li>
<li>US House unanimously passes export-control bill in emphatic rebuke to Trump | House of Representatives | The Guardian</li>

</ul>
</details>

**标签**: `#US-China relations`, `#chip exports`, `#trade war`, `#supply chains`, `#AI technology`

---

<a id="item-world-news-3"></a>
### [美国与古巴紧张关系为何升级：军事威胁与石油封锁](https://www.bbc.co.uk/news/articles/c6vggln8l99do?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

美国总统特朗普多次暗示可能对古巴采取军事行动，以推翻其共产党政府；华盛顿自 1 月起对古巴实施石油封锁，并称古巴构成国家安全威胁。12 月 22 日，特朗普对 Politico 表示目前没有需要军事行动的“立即情况”，但 12 月 24 日对 NBC News 称将在“未来几周”内决定是否需要行动。美国南方司令部发言人 12 月下旬证实，美军在古巴水域附近举行训练演习，但规模与时长尚不明确。古巴总统迪亚斯-卡内尔誓言任何入侵者将遭遇“人间地狱”，古巴驻联合国大使则表示不相信美国会很快干预。

rss · BBC World · 12月25日 14:55

**「背景」** 美国自 1903 年起在古巴关塔那摩湾设有永久军事基地。特朗普政府 1 月发布行政令，指古巴支持俄罗斯、伊朗等“敌对政府”并与中国共享防务和情报能力；同月，华盛顿对古巴实施石油封锁。此前，美国于 1 月在委内瑞拉首都加拉加斯抓捕了总统马杜罗，被视为可能对古巴采取类似行动的参照。

**「影响」** 石油封锁已使古巴经济进一步陷入危机，美国还对古巴官员及涉政府企业追加制裁；BBC 报道指封锁正令古巴民众心理健康濒临崩溃。美国南方司令部证实美军在古巴水域附近举行训练演习，但 BBC Verify 未在公开追踪网站上发现美军舰机明显集结。

**标签**: `#US-Cuba relations`, `#geopolitics`, `#military threat`, `#sanctions`, `#Caribbean`

---

<a id="item-world-news-4"></a>
### [特朗普再威胁伊朗，2027 年战争前景分析](https://www.aljazeera.com/news/2026/12/25/as-trump-again-threatens-iran-what-are-the-wars-prospects-in-2027?traffic_source=rss) ⭐️ 8.0/10

美国总统特朗普在平安夜广播中警告伊朗，若不与华盛顿合作，伊朗将不会“存在太久”，并称美国已控制伊朗石油和霍尔木兹海峡。特朗普此前与以色列新总理埃森科特会面，重申不允许伊朗获得核武器，但表示没有“立即行动计划”。伊朗外长阿拉格齐称战争系“强加”于伊朗，伊方行动属“正当自卫”，并已提出结束冲突的条件；伊朗议会安全委员会负责人阿齐齐警告，对任何新的军事行动的反应将“痛苦、毁灭性且令人煎熬”。目前战争陷入僵持，美国对伊朗发动低级别攻击，伊朗本周袭击科威特美军基地，霍尔木兹海峡船只触雷事件频发。

rss · Al Jazeera · 12月25日 20:12

**「背景」** 这场战争始于 2026 年 2 月 28 日，美国对伊朗发动军事打击，伊朗随后对海湾地区的美军基地和资产进行报复性袭击。2026 年 7 月，以巴基斯坦首都命名的《伊斯兰堡备忘录》被废弃后，外交进程基本停滞，尽管 10 月有报道称卡塔尔试图斡旋和平。

**「能源影响」** 霍尔木兹海峡战前约占全球石油贸易的四分之一，航运中断及俄乌战争导致的俄罗斯供应减少已严重影响全球能源供应。布伦特原油从 2025 年 12 月的每桶约 60 美元飙升至 2026 年 3 月的 110 美元以上，本月回落至约 89 美元。国际能源署 12 月报告预测 2027 年日产量将增加 250 万桶，达到 1.069 亿桶；世界银行 10 月预测，若无重大升级，布伦特原油可能稳定在每桶 79 美元。

**标签**: `#US-Iran war`, `#Middle East`, `#Strait of Hormuz`, `#geopolitics`, `#energy security`

---

<a id="item-world-news-5"></a>
### [特朗普将签署限制中国芯片出口法案](https://www.npr.org/2026/12/25/g-s1-161111/trump-us-china-computing-chips) ⭐️ 8.0/10

美国总统特朗普 24 日表示，他将签署国会一致通过的立法，进一步限制中国获取美国先进计算芯片，但将利用法案赋予的总统裁量权决定哪些芯片可售。法案要求出口许可须经国会通报、增加反走私条款，并迫使荷兰等盟友停止向中国出售先进芯片制造设备。北京方面谴责该法案严重背离两国领导人共识，并威胁采取坚决反制措施。此前，美中同意将 2025 年底达成的脆弱贸易休战延长至 2027 年 7 月。

rss · NPR World · 12月25日 10:56

**「背景」** 美中贸易休战于 2025 年底首次达成，双方承诺维持低关税并放宽稀土等关键矿产出口限制，本周同意延长至 2027 年 7 月。法案在国会获得广泛支持，源于有报道称英伟达先进人工智能芯片流入中国。特朗普与习近平今年已四次会晤，最近一次在迈阿密地区二十国集团峰会期间。

**「影响」** 该法案将迫使荷兰等盟友限制对华芯片制造设备出口，可能冲击全球半导体供应链。北京已承诺采取坚决反制措施，特朗普则警告法案可能引发大规模贸易战。若签署生效，美国芯片行业及依赖科技公司的美国经济或受波及。

**标签**: `#US-China relations`, `#semiconductor export controls`, `#technology policy`, `#trade tensions`, `#China`

---

<a id="item-world-news-6"></a>
### [特朗普威胁动武 古巴宣布高度战备](https://www.dw.com/zh/%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E6%95%B0%E5%91%A8%E5%86%85%E5%86%B3%E5%AE%9A%E6%98%AF%E5%90%A6%E5%8A%A8%E6%AD%A6-%E5%8F%A4%E5%B7%B4%E7%A7%B0%E5%B7%B2%E9%AB%98%E5%BA%A6%E6%88%98%E5%A4%87/a-80295738?maca=chi-rss-chi-all-1127-rdf) ⭐️ 8.0/10

美国总统特朗普 12 月 24 日接受 NBC 电话采访时表示，将在“未来几周”内决定是否有必要对古巴采取军事行动，并称古巴不能拥有任何威胁美国的进攻性武器。古巴国家主席迪亚斯-卡内尔随后发布身穿军装听取安全汇报的照片，称战备已达“很高水平”。美军本周在关塔那摩湾海军基地附近演习，船舶追踪数据显示两艘美国军舰在古巴北部海岸外。外交层面，哥伦比亚本月与古巴断交，特立尼达和多巴哥 12 月 24 日宣布下调与古巴外交关系级别；中国外交部 12 月 25 日敦促美方停止武力威胁和封锁制裁。

rss · 德国之声中文 · 12月25日 12:52

**「背景」** 美国今年初推翻委内瑞拉总统马杜罗后，1 月切断委内瑞拉对古巴的燃料供应，称古巴对美国国家安全构成“非同寻常的威胁”，数月后又制裁与古巴政府的大部分交易。古巴因此轮番停电，药品、食品等基本物资奇缺。美国 11 月对古巴实施新一轮制裁，首次将中国企业列入名单，指控它们向古巴军方供应电子设备和安防设备。

**标签**: `#美国`, `#古巴`, `#军事冲突`, `#制裁`, `#外交关系`

---

## 国内时政

<a id="item-china-news-1"></a>
### [子弹库战国帛书《四时令》回归祖国 三卷终合璧](https://www.chinanews.com.cn/gn/2026/12-26/10755120.shtml) ⭐️ 7.0/10

国家文物局 12 月 26 日举行新闻发布会宣布，流失美国 80 年的子弹库战国帛书第一卷《四时令》已回归祖国，至此该帛书三卷全部回归。子弹库帛书 1942 年出土于湖南长沙子弹库楚墓，分《四时令》《五行令》《攻守占》三卷，是目前出土的唯一战国帛书，也是迄今发现的中国最早帛书和首部具有典籍意义的古书；第二卷《五行令》、第三卷《攻守占》已于 2025 年 5 月回归。

rss · 中新网国内 · 12月26日 02:11

**「回归背景」** 子弹库战国帛书 1942 年出土于湖南长沙子弹库楚墓，分《四时令》《五行令》《攻守占》三卷，是目前出土的唯一战国帛书。此前，第二卷《五行令》与第三卷《攻守占》已于 2025 年 5 月回归祖国，本次第一卷《四时令》的回归使三卷全部合璧。

**「影响」** 三卷帛书现已全部回归国内，为古文字、古文献及学术史、思想史研究者提供了首次将三卷合璧进行综合研究的实物基础。国家文物局在 12 月 26 日发布会上确认了这一进展。

**标签**: `#cultural heritage`, `#repatriation`, `#National Cultural Heritage Administration`, `#Zidanku silk manuscript`, `#Hunan`

---

<a id="item-china-news-2"></a>
### [宁夏第四次全国农业普查现场登记 2027 年 1 月 1 日启动](https://www.chinanews.com.cn/gn/2026/12-25/10754975.shtml) ⭐️ 7.0/10

宁夏第四次全国农业普查现场登记将于 2027 年 1 月 1 日正式开启，宁夏回族自治区已完成普查区划分、建筑物标绘、清查摸底和人员培训等全部前期准备。宁夏共划分普查区 2913 个、普查小区 1.2 万个，标绘建筑物 101.4 万个，选聘近 1.5 万名普查指导员和普查员，初步锁定登记对象农户 88.3 万户、农业生产经营单位 1.5 万个。作为全国 8 个遥感测量试点省份之一，宁夏将卫星遥感、无人机和人工智能应用于普查全过程，夏收粮食作物遥感测量实现全覆盖，模型识别精度超 85%。现场登记将持续至 2027 年 5 月，约 90%农户填报精简短表，仅抽取 10%规模经营户填报长表。

rss · 中新网国内 · 12月25日 14:17

**「普查背景」** 全国农业普查每十年开展一次，本次为第四次普查，距上一次普查约十年。与前三次相比，本次普查在内容、方法和成果共享方面均有调整，新增多元化食物供给、农业新质生产力、和美乡村建设等内容。

**「对农户和经营单位的影响」** 现场登记将直接涉及宁夏 88.3 万农户和 1.5 万个农业生产经营单位。为减轻群众负担，约 90%农户填报精简短表，仅 10%规模经营户填报长表；公安、农业农村、自然资源等部门共享行政记录，可核实的数据不再重复向群众采集。登记期间（2027 年 1 月至 5 月）横跨春节、春耕和务工返岗期，将采取预约上门、错峰入户模式，对常年在外的农户通过电话、亲属核实完成登记。普查个体资料仅用于统计，不作为考核处罚依据，普查公报经国家核准后对外发布，只公开脱敏汇总数据。

**标签**: `#agricultural census`, `#Ningxia`, `#national statistics`, `#rural development`, `#field registration`

---

<a id="item-china-news-3"></a>
### [广东通报六起违反中央八项规定精神典型问题](https://www.chinanews.com.cn/gn/2026/12-25/10755039.shtml) ⭐️ 7.0/10

广东省纪委监委于 12 月 25 日公开通报六起违反中央八项规定精神典型问题，涉及珠海、肇庆、汕头、阳江、茂名、揭阳等地六名官员。通报列举了各人违规收受礼品礼金、接受宴请、违规借用车辆住房、搞“形象工程”“政绩工程”等问题，时间跨度从 2011 年至 2026 年。六人均被开除党籍，其中五人被开除公职、一人被取消相应退休待遇，涉嫌犯罪问题均被移送检察机关依法审查起诉。通报称此举旨在元旦、春节将至之际加强警示教育。

rss · 中新网国内 · 12月25日 14:02

**「背景」** 中央八项规定于 2012 年 12 月由中共中央政治局审议通过，旨在改进工作作风、密切联系群众，其中明确要求厉行勤俭节约、反对铺张浪费。广东省纪委监委在元旦、春节等节假日前集中通报违反中央八项规定精神典型问题，是近年来持续开展的常态化警示教育做法。

**标签**: `#anti-corruption`, `#Guangdong`, `#discipline inspection`, `#eight-point regulations`, `#official misconduct`

---

<a id="item-china-news-4"></a>
### [浙江发布“十五五”应急管理规划](https://www.chinanews.com.cn/gn/2026/12-25/10755056.shtml) ⭐️ 7.0/10

12 月 25 日，浙江省政府办公厅印发《浙江省“十五五”应急管理体系和能力建设规划》，并在杭州举行新闻发布会。规划明确到 2030 年，较大及以上生产安全事故起数较“十四五”下降 30%，年均因自然灾害直接经济损失占 GDP 比例控制在 6‰以内。浙江省应急管理厅党委书记、厅长杨胜杰介绍，“十四五”期间全省生产安全事故起数、死亡人数较“十三五”大幅下降，较大事故起数于 2024 年首次降至个位数，2025 年保持个位数，创历史最低水平。

rss · 中新网国内 · 12月25日 13:48

**「前期基础」** “十四五”期间，浙江在安全生产领域实现“双下降、一最低”，年均因自然灾害直接经济损失占 GDP 比例低于 9‰。杨胜杰表示，当前安全生产和自然灾害风险挑战交织叠加，重点领域风险隐患仍然量大面广，新产业新业态涌现带来监管难题，极端天气特别是强对流天气多发频发，精准预警、有效应对的难度持续加大。

**「实施影响」** 规划实施将直接作用于浙江全省生产经营单位和基层应急体系：到 2030 年，较大及以上生产安全事故起数需较“十四五”下降 30%，年均因自然灾害直接经济损失占 GDP 比例控制在 6‰以内。“十五五”期间，浙江将加密气象、水文、海洋、地质等监测站点布局，基本建成陆海空天一体化综合观测系统，提升极端天气短临预警能力，实现未来 1 小时内分钟级、公里级预报预警，并持续深化基层应急消防“应消一体、站队一体、防消一体”机制，把“打早、灭小、救初期”落到民众身边。

**标签**: `#emergency management`, `#Zhejiang`, `#15th Five-Year Plan`, `#production safety`, `#natural disaster prevention`

---

<a id="item-china-news-5"></a>
### [中缅泰警方在妙瓦底抓获 478 名涉诈嫌疑人](https://www.chinanews.com.cn/gn/2026/12-25/10755024.shtml) ⭐️ 7.0/10

近日，在国际打击电信网络诈骗联盟框架下，中国与缅甸、泰国警方在缅甸妙瓦底地区开展联合清剿行动，成功抓获 478 名涉诈犯罪嫌疑人。公安部派出工作组赴缅泰开展执法合作，并于 12 月 8 日至 9 日组织江西、广西公安机关将相关犯罪嫌疑人押解回国。公安部有关负责人表示，联盟正加速推进实体化运行，各方将围绕重点区域、重点案件稳步推进常态化执法合作。

rss · 中新网国内 · 12月25日 12:49

**「背景」** 2025 年以来，中缅泰三国警方已对缅甸妙瓦底地区电诈园区开展多轮次集中打击行动，KK 园区、亚太新城数百栋涉诈建筑被拆除。但受不法利益驱动，近期该地区电诈犯罪有所抬头，促使三国执法部门进一步深化联合打击清剿工作，抓获一批犯罪嫌疑人并解救多名失联人员。

**标签**: `#电信网络诈骗`, `#跨国执法合作`, `#缅甸妙瓦底`, `#公安部`, `#中缅泰警方`

---

<a id="item-china-news-6"></a>
### [中共中央批准张占礼任上海市委委员、常委](https://www.chinanews.com.cn/gn/2026/12-25/10754944.shtml) ⭐️ 7.0/10

中共中央日前批准张占礼同志任上海市委委员、常委。中新网 2026 年 12 月 25 日发布上述消息，该任命由中共中央作出。张占礼由此进入上海市委常委会。

rss · 中新网国内 · 12月25日 11:08

**「背景」** 此次任命由中共中央批准，属于省部级干部任免事项。

**标签**: `#人事任命`, `#上海市委`, `#中共中央`, `#干部任免`

---

## 科学健康

<a id="item-science-news-1"></a>
### [规律运动使房颤负担减少 45%](https://www.sciencedaily.com/releases/2026/12/261219011215.htm) ⭐️ 7.0/10

一项发表于《英国医学杂志》的同行评审随机临床试验发现，为期一年的结构化运动计划使心房颤动（房颤）负担比仅接受标准治疗的患者减少 45%。该试验还报告了继发性获益，包括心血管健康改善、住院次数减少以及需要心脏节律干预的比例降低。这些结果来自单一试验，尚未有独立重复验证，且未提供样本量等细节。

rss · ScienceDaily · 12月25日 12:33

**「研究背景」** 心房颤动是最常见的持续性心律失常，会增加中风和心力衰竭风险，此前观察性研究提示规律运动可能减少其发生，但随机对照证据有限。挪威一项随机对照试验于 2026 年 12 月 2 日发表在《英国医学杂志》上，将心房颤动患者随机分为为期一年的结构化运动项目组和标准治疗组，结果显示运动组在监测期间有 3.9%的时间处于心房颤动状态，比标准治疗组低 45%。

**「影响」** 该试验提示，结构化运动可能作为房颤标准治疗的辅助手段，但需独立重复验证后才能考虑临床实践改变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://repegym.app/en/blog/news/exercise-atrial-fibrillation-burden-bmj-nexaf-trial-2026/">Exercise and Atrial Fibrillation : Norwegian BMJ Trial | Repe</a></li>
<li><a href="https://thehealthinsights.eu/news/supervised-exercise-atrial-fibrillation-trial">Atrial fibrillation trial finds exercise cut time in AF</a></li>

</ul>
</details>

**标签**: `#atrial fibrillation`, `#exercise`, `#clinical trial`, `#cardiology`, `#BMJ`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国央行警示债券市场风险，此前收益率跌至纪录低点](https://www.bloomberg.com/news/articles/2026-12-25/china-s-central-bank-flags-bond-market-risks-after-yields-slide) ⭐️ 8.0/10

中国央行表示将密切关注主要投资者的非理性交易，此前债市上涨推动收益率跌至纪录低点，暗示可能采取监管行动。

rss · Bloomberg Markets · 12月25日 11:06

**「背景」** 此前债市上涨推动中国 10 年期国债收益率跌至约 1.5%的纪录低点，部分市场预测 2027 年或进一步降至 1.2%。央行 12 月 19 日召开四季度货币政策委员会例会，12 月 25 日发布声明，重申适度宽松基调，并承诺完善资本市场稳定机制、提供充足流动性。

**「影响」** 中国央行对主要投资者“非理性交易”的监控，可能使持有大量国债的机构投资者面临更严格的监管审查，进而影响债券市场定价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/22/china-bonds-record-low-stagnation-japan.html">China&#x27;s record-low bond yields are stoking worries of a Japan ...</a></li>
<li><a href="https://financeintime.com/news/2026/12/25/china-s-central-bank-turns-its-bond-market-warning-on-big-investors">China&#x27;s central bank turns its bond-market warning on big ...</a></li>
<li>China’s central bank warns of bond-market risks after yields hit record lows: What is worrying Beijing? · Business Upturn</li>
<li>China Central Bank Warns of Bond Market Risks as Yields Hit Record Low</li>

</ul>
</details>

**标签**: `#China monetary policy`, `#Bond market`, `#Financial stability`, `#Central bank`, `#Fixed income`

---

<a id="item-finance-news-2"></a>
### [海湾冲突重塑全球航空版图](https://www.ft.com/content/c2af9c85-6309-4352-8c4b-81d9dcb165a7?syn-25a6b1a6=1) ⭐️ 8.0/10

海湾冲突导致空域关闭，航空公司被迫绕飞，累计增加数百万英里航程和数十亿美元成本。

rss · Financial Times · 12月25日 05:00

**「背景」** 海湾冲突导致多国关闭领空，航空公司被迫绕飞冲突区域。国际航空运输协会（IATA）数据显示，2026 年 3 月至 10 月间，受影响航线累计增加 68,605 飞行小时。

**「影响」** 据 Simple Flying 报道，海湾空域关闭迫使航空公司绕飞，海湾航空公司自 2 月底冲突升级以来已损失至少 10 亿美元收入，每飞行小时额外成本约 6000 至 7500 美元，欧洲—亚洲直飞航线及依赖海湾枢纽的旅客和货运均受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/economy/middle-east-airspace-closures-add-68-600-flying-hours-as-airlines-reroute-flights/4152646">Middle East airspace closures add 68,600 flying hours as airlines ...</a></li>
<li><a href="https://simpleflying.com/7500-per-hour-massive-cost-gulf-airlines-iranian-airspace/">$7,500 Per Hour: The Massive Cost For Gulf Airlines Avoiding ...</a></li>
<li><a href="https://simpleflying.com/1-billion-and-counting-cost-to-gulf-carriers-during-middle-east-meltdown/">$1 Billion &amp; Counting: The Cost To Gulf Carriers Of The ...</a></li>

</ul>
</details>

**标签**: `#Gulf conflict`, `#airlines`, `#airspace closures`, `#global aviation`, `#costs`

---

<a id="item-finance-news-3"></a>
### [软银无限期暂停 SB Energy IPO，5000 亿美元数据中心项目资金链承压](https://wallstreetcn.com/articles/3788964) ⭐️ 8.0/10

据彭博报道，软银已无限期暂停旗下 SB Energy 的 IPO，原计划募资 50 亿至 70 亿美元，导致其俄亥俄州 8 吉瓦数据中心项目（总投资 5000 亿美元）面临资金缺口，2028 年首期投运目标承压。

rss · 华尔街见闻 · 12月26日 02:35

**「背景」** 该项目是 2025 年 1 月宣布的“星际之门”计划核心，由软银、OpenAI 等合作，SB Energy 需在约六年内投入 1760 亿美元建设，但现金流错配明显，前两年支出 550 亿美元、收入仅 20 亿美元。

**「影响」** 英伟达承诺的 30 亿美元投资中一半须与 IPO 同步交割，花旗牵头的 30 亿美元信贷额度也以 IPO 完成为前提；软银债务违约保险成本已升至 2009 年以来最高，AI 基建融资市场整体承压。

**标签**: `#AI infrastructure`, `#data center`, `#IPO`, `#SoftBank`, `#financing risk`

---

<a id="item-finance-news-4"></a>
### [杰富瑞：SpaceX 将成 2027 年北美电力板块最大买家](https://wallstreetcn.com/articles/3788938) ⭐️ 8.0/10

杰富瑞 12 月 24 日报告称，SpaceX 计划 2027 年新增约 10 吉瓦算力设施负载，约占全美数据中心当年预计新增部署规模 27 吉瓦的 37%，将成为北美电力板块最重要的设备买家。

rss · 华尔街见闻 · 12月25日 13:34

**「背景」** AI 数据中心建设持续推高北美电力需求，SpaceX 目前拥有约 20 吉瓦的电力容量管线，其采购已推高部分燃气轮机和储能设备价格。

**「影响」** SpaceX 的采购规模将影响 GE Vernova、Bloom Energy 等电力设备商的订单与定价，若后续采购节奏放缓，设备价格可能面临回吐压力。

**标签**: `#SpaceX`, `#AI data centers`, `#power equipment`, `#Jefferies`, `#electricity demand`

---

<a id="item-finance-news-5"></a>
### [2026 年市场回顾：指数微涨，个股剧烈分化](https://wallstreetcn.com/articles/3788932) ⭐️ 8.0/10

2026 年标普 500 全年上涨 6.7%，但英伟达下半年市值蒸发 2.75 万亿美元，创个股最大市值损失纪录；白银自 1 月高点暴跌 69%，黄金跌 39%，比特币跌 47.6%。

rss · 华尔街见闻 · 12月25日 12:05

**「背景」** 这一年经历了美国对加拉加斯的突袭、与伊朗的战争及油价冲击（原油涨 41.4%）、AI 交易的史上最佳单季与最差半年，以及四家央行从降息转向加息。

**「影响」** 标普 500 成分股一年期已实现相关性降至 10%的二十年新低，指数几乎不动而个股剧烈分化；对冲基金上半年创历史最高 alpha 纪录后几乎全部回吐。

**标签**: `#market volatility`, `#Nvidia`, `#central bank policy`, `#bond market`, `#hedge funds`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [威猛乐队《Last Christmas》创纪录三度登顶英国圣诞榜](https://www.bbc.co.uk/news/articles/cqy778zkn448o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

威猛乐队（Wham\!）的《Last Christmas》成为英国圣诞冠军单曲史上首个以同一录音三度登顶的作品，在 2026 年圣诞周以 1980 万次流媒体播放量位居榜首，领先第二名艾尔顿·约翰（Elton John）与 CMAT 合作的《Step Into Christmas》近 30%。这首歌此前曾在 2023 年和 2024 年登顶，此次恰逢乔治·迈克尔（George Michael）逝世十周年，歌迷发起活动推动其重返榜首。该曲也是英国史上流媒体播放量最高的圣诞歌曲，累计达 6.627 亿次。

rss · BBC Entertainment &amp; Arts · 12月25日 15:19

**「背景」** 《Last Christmas》于 1984 年首次发行，当年在圣诞榜上不敌 Band Aid 的《Do They Know It&\#x27;s Christmas》。此前它与皇后乐队（Queen）的《Bohemian Rhapsody》并列，后者曾在 1975 年和 1991 年两度登顶。Band Aid 虽三度成为圣诞冠军，但每次录音阵容不同。今年恰逢英国圣诞榜创立 75 周年，首任冠军是阿尔·马蒂诺（Al Martino）1952 年的《Here In My Heart》。

**「影响」** 该曲销售收益通过乔治·迈克尔基金会（George Michael Fund）捐给慈善机构。流媒体和怀旧风潮正改变圣诞榜格局，今年 Top 40 中仅有 3 首新创作歌曲，新歌难以突围。下周非圣诞歌曲有望回归，如阿什（Ashe）的《Stop The Wedding》和 Justice 乐队的《Flowers In A Hurricane》。

**标签**: `#music`, `#UK charts`, `#Wham`, `#George Michael`, `#streaming`

---

<a id="item-culture-news-2"></a>
### [比尔绝杀野马，熊队雄狮锁定季后赛](https://www.theguardian.com/sport/2026/dec/25/nfl-christmas-day-games-2026-scores-results-roundup) ⭐️ 7.0/10

在圣诞日的比赛中，布法罗比尔队以 24 比 20 战胜丹佛野马队。乔什·艾伦在比赛还剩 1 分 10 秒时向 DJ 摩尔送出 46 码达阵传球，终结了野马队创 NFL 纪录的连续 18 场一分差胜利。比尔队战绩提升至 13 胜 2 负，在美联头号种子和首轮轮空的争夺中占据主动；野马队则跌至 11 胜 4 负。同一天，熊队和雄狮队锁定季后赛席位，包装工队落败。

rss · The Guardian Sport · 12月25日 21:34

**「背景」** 丹佛此前保持着 NFL 纪录的连续 18 场一分差比赛胜利。布法罗赛前 12 胜 2 负，丹佛赛前 11 胜 3 负。

**「直接影响」** 比尔队的胜利直接改变了美联季后赛格局：他们以 13 胜 2 负领先，有望获得美联头号种子和首轮轮空；野马队 11 胜 4 负，仍有机会但失去主动权。熊队和雄狮队因包装工队落败而锁定季后赛席位，这是两支球队本赛季的直接结果。

**标签**: `#NFL`, `#Buffalo Bills`, `#Denver Broncos`, `#Josh Allen`, `#playoff race`

---

<a id="item-culture-news-3"></a>
### [文班亚马 41 分助马刺险胜尼克斯](https://www.theguardian.com/sport/2026/dec/25/nba-christmas-day-games-2026-scores-results-roundup) ⭐️ 6.0/10

12 月 25 日，NBA 圣诞大战中，圣安东尼奥马刺以 93 比 91 险胜纽约尼克斯，这是两队自 6 月总决赛后的首次交手。维克托·文班亚马拿下 41 分和 13 个篮板，并在比赛最后 1 分 03 秒命中三分且造成卡尔-安东尼·唐斯第六次犯规，加罚命中后帮助马刺领先 5 分。同日，勒布朗·詹姆斯在费城 76 人大胜洛杉矶湖人的比赛中与儿子布朗尼同场竞技，波士顿凯尔特人则以 46 分大胜迈阿密热火，取得 11 连胜。

rss · The Guardian Sport · 12月25日 20:12

**「背景」** 尼克斯在 6 月的 NBA 总决赛中以五场比赛击败马刺，这是两队自那之后首次交手。

**标签**: `#NBA`, `#Victor Wembanyama`, `#LeBron James`, `#San Antonio Spurs`, `#Christmas Day games`

---
{% endraw %}
