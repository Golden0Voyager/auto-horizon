---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 43 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [vLLM v0.35.0 发布：新增多款前沿模型与硬件支持](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenRouter 2026 报告：智能体驱动 token 激增](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp 披露 CI 系统入侵](#item-tech-news-3) ⭐️ 8.0/10
4. [Nano Banana 3 发布：图表与透明图像改进](#item-tech-news-4) ⭐️ 7.0/10
5. [Niantic 的 Vega 实现城市级无缝 3D 重建](#item-tech-news-5) ⭐️ 7.0/10
6. [反对限制 LLM 用于密码学研究的文章引发讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [欧盟第七轮 Chat Control 谈判无果，监控提案仍陷僵局](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare 官方 CLI cf 1.0 正式发布，实现仪表盘级命令行管理](#item-tech-news-8) ⭐️ 7.0/10
9. [Earshot：量化至约 290MB，浏览器端实时语音转文字](#item-tech-news-9) ⭐️ 7.0/10
10. [美中委员会警告中国黑客囤积加密文件待量子破解](#item-tech-news-10) ⭐️ 7.0/10
11. [ChatGPT 推出 dotmail，dot 可拥有独立邮箱地址](#item-tech-news-11) ⭐️ 7.0/10
12. [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月合规](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [中国产业政策支出五年超 5 万亿美元，为美国五倍以上](#item-finance-news-1) ⭐️ 7.0/10
2. [中国批准 2023 年以来首批对美镓出口，数量不足 1 吨](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 发布：新增多款前沿模型与硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM 发布 v0.35.0 主要版本，包含来自 571 位贡献者的 1709 个提交，新增对 DeepSeek-V4.1、Kimi K3.1 Pro、腾讯 HY4、Thinking Machines Inkling 2 等前沿模型的支持，并扩展至 NVIDIA Blackwell、AMD MI355X 和 Rubin 等硬件平台。默认构建环境升级至 Python 3.14、CUDA 13.2 和 ROCm 10.1，同时带来显著性能提升：GLM-5.3-Flash 在 GB300 上端到端吞吐量提升 27.0%，MiniMax-M3.1-Flash 解码步骤提速 32-33%，DeepSeek-V4.1-Flash 在 8x MI300X 上解码步骤提速 2.16 倍。该版本还移除了 Mamba1 模型、lm-format-enforcer 后端及 DBRX 等旧支持，并弃用若干旧接口，计划在 v0.37.0 中移除。

github · khluu · 12月8日 11:07

**「背景」** vLLM 是一个开源的高吞吐量大语言模型推理与服务引擎，广泛用于生产环境中的 LLM 部署。此次 v0.35.0 是其持续迭代中的一次主要版本发布。

**「影响」** 对于使用 vLLM 部署推理服务的团队，升级到 v0.35.0 需要关注破坏性变更：Mamba1 模型、lm-format-enforcer 结构化输出后端、DBRX 等已被移除，而 legacy grpc\_server、api\_server、run\_batch 和 TorchAO 量化后端已弃用并计划在 v0.37.0 移除，升级前需确认现有工作负载不依赖这些组件。

**标签**: `#vLLM`, `#LLM inference`, `#open source`, `#model support`, `#GPU optimization`

---

<a id="item-tech-news-2"></a>
### [OpenRouter 2026 报告：智能体驱动 token 激增](https://openrouter.ai/state-of-ai/2026) ⭐️ 8.0/10

OpenRouter 2026 年度报告显示，2026 年 11 月最后一个完整周平台处理 250 万亿 token，较 2025 年 12 月 1 日当周的 5.4 万亿增长约 46 倍；智能体 API 密钥发送的 token 占比从 2025 年 12 月的 19% 升至 11 月的 79%，开放权重模型 token 份额从 31% 升至 78%。报告还称 57% 的企业 11 月 token 用量高于 6 月，但近三分之一企业支出下降，表明单位成本下降和模型切换加快。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 是聚合多家模型提供商的 API 路由平台，其年度报告以 token 用量为指标追踪模型采用趋势。2025 年 12 月 1 日当周，平台处理 5.4 万亿 token，智能体密钥占 19%，开放权重模型占 31%，为本次增长提供了对比基线。

**「影响」** 对开发者而言，报告中的 token 增长主要来自智能体，且模型切换加快，意味着需要更关注 token 成本与模型路由策略；但 OpenRouter 仅覆盖部分市场，全球日 token 量约 490 万亿，多数流量仍经 Anthropic 和 OpenAI，不能直接外推为全行业趋势。

**「社区讨论」** 评论者指出，OpenRouter 只是整体市场的一小部分，全球日 token 量约 490 万亿，多数流量仍经 Anthropic 和 OpenAI，因此不能直接外推；另有评论认为开放权重模型 token 份额高企部分源于中文模型输出冗长且频繁往返工具调用。

**标签**: `#AI`, `#machine-learning`, `#industry-report`, `#open-source`, `#enterprise`

---

<a id="item-tech-news-3"></a>
### [HashiCorp 披露 CI 系统入侵](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 发布安全公告 HCSEC-2026-64，披露其 CI 系统遭入侵、发布密钥被盗。社区报告显示同一攻击者还攻击了多家公司，并提供了具体失陷指标（如域名 euploading\[.\]com 和 IP 147\[.\]161\[.\]246\[.\]254 等）。由于发布密钥被盗，使用 HashiCorp 产品的用户应检查相关失陷指标并评估密钥轮换需求。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** HashiCorp 于 2026 年 12 月 5 日发现其 CI 系统出现恶意活动，并于 12 月 7 日发布了初始安全公告（HCSEC-2026-64）。12 月 8 日的更新是对该公告的后续补充，提供了关于影响 HashiCorp 持续集成系统的未授权活动调查的更多细节。

**「影响与应对」** 由于 HashiCorp 的 CI/CD 环境被入侵，攻击者可能已获得发布密钥和 Signore 凭据，从而能够签名并发布伪造的 HashiCorp 版本；Artifactory 凭据可发布构建产物，注册表同步令牌可将提供商版本推送到 Terraform Registry。Aikido 因此建议用户暂时不要自动升级，直到 HashiCorp 确认修复。

**「社区讨论」** 用户 thegwg 报告其公司 Gigasheet 在感恩节期间遭同一攻击者入侵，观察到与 HashiCorp 事件相同的三个失陷指标，并列出攻击者用于创建登录账户的域名（如 northwind-traders\[.\]io、example\[.\]com 等）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://zeroday.mk/en/news/attacks/hashicorp-github-breach-stolen-secrets/">HashiCorp GitHub: Aikido on stolen secrets and keys</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#HashiCorp`, `#CI/CD`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [Nano Banana 3 发布：图表与透明图像改进](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google 发布 Nano Banana 3 图像生成模型，重点改进了示意图/图表生成准确性和透明图像能力。社区测试显示，新模型能正确生成“拉链式并线”示意图，而用户报告前代模型常出现车辆相撞等混乱场景；有开发者构建了新旧模型对比应用，并发现新模型仍保留一些前代怪癖。透明图像能力让用户无需背景移除即可获得干净隔离素材，对游戏/界面资产创作者尤为实用。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 是 Google Gemini 系列中的图像生成模型，Nano Banana 3 是该系列的后续更新，此前版本为 Nano Banana 2.1。该系列此前在生成示意图时存在明显缺陷，社区用户曾报告旧版本生成交通示意图时出现车辆相撞、旋转、驶入沟渠等错误。

**「对设计者和开发者的影响」** 对设计者和开发者而言，Nano Banana 3 的实用价值在于通过 API 输出带可编辑文本的分层 SVG 和透明 PNG，并支持十六进制颜色控制，使单个元素可独立编辑而无需重新生成整个场景；社区实测也显示，透明图像可直接用于网页视差滚动或游戏/界面素材，省去背景移除步骤。不过，有用户对比测试后指出新模型仍保留上一代的一些怪癖，实际效果需按具体提示词验证。

**「社区讨论」** 社区讨论中，有用户报告新模型生成的“拉链式并线”示意图终于合理，而前代模型常生成车辆相撞、车辆旋转等混乱场景；另一位用户构建了对比应用（hn-nano-banana-vote.vercel.app），并注意到新模型仍有与前代相似的怪癖。一位自称 Googler 的用户展示了同事将透明图像与视差滚动结合的网页效果，用户认为干净隔离图像对游戏/界面素材创作者比 8K 写实演示更有用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/google-nano-banana-3-turns-194333605.html">Google’s Nano Banana 3 Turns Generated Images Into Editable ...</a></li>

</ul>
</details>

**标签**: `#image generation`, `#Google Gemini`, `#Nano Banana`, `#AI models`, `#multimodal`

---

<a id="item-tech-news-5"></a>
### [Niantic 的 Vega 实现城市级无缝 3D 重建](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic 展示了名为 Vega 的系统，利用众包数据实现了旧金山全城的无缝 3D 重建。该演示表明，Vega 能够生成连续的城市级三维模型，为增强现实、机器人和游戏等应用提供基础。不过，评论也指出其数据来源和潜在的军事用途引发隐私与伦理担忧。

hackernews · lnivlac · 12月8日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50813095)

**「背景」** Niantic 此前已通过旗下 AR 游戏积累大量众包地理数据；Vega 将这些数据用于构建旧金山的城市级无缝 3D 重建。

**「实际影响」** Niantic 官方称，Vega 可将城市级 3D 重建速度提升 500 倍以上，一个包含 150 亿高斯点的旧金山模型在一个周末内即可完成，这使开发者能以更低成本获得城市级空间数据，用于 AR、机器人和游戏等场景。

**「社区讨论」** 有评论者称赞旧金山全城无缝重建是最酷的演示，并希望未来能持续更新、实时流式传输并集成街景与航拍影像；也有评论者担忧玩家在不知情中为可能用于军事目的的 AI 模型贡献了数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial, Inc.</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#spatial computing`, `#Niantic`, `#computer vision`, `#crowdsourced mapping`

---

<a id="item-tech-news-6"></a>
### [反对限制 LLM 用于密码学研究的文章引发讨论](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

一篇题为《Un cri de Cœur chiffré》的文章主张限制大语言模型用于密码学研究是糟糕的；该文由 Hacker News 用户 tptacek 提交，截至发布时获得 310 分和 118 条评论。由于未提供全文，文章的具体论证细节无法核实，但讨论中有人指出此类限制在实践上不可行，因为任何人都能租用 GPU 运行开源模型，且开源模型仅落后商业模型数月。

hackernews · tptacek · 12月8日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50813672)

**「背景」** 此前，美国国家安全局（NSA）曾就互联网密码学弱点发出警告，OpenAI 和 Anthropic 随后确认其研究人员发现了相关密码学弱点，但 NIST 的后量子标准未受影响。与此同时，ICML 开展的一项随机对照研究显示，在同行评审中限制 LLM 使用会遭遇大量不遵守情况，说明此类限制在实践中的可行性存疑。

**「影响」** 如果限制措施被采纳，密码学研究者可能无法使用最先进的商业模型，但仍可租用 GPU 运行开源模型，因此限制的实际效果可能有限；不过这一判断来自评论者观点，并非实测结果。

**「社区讨论」** 评论中主要分歧在于可行性：drnick1 认为限制不可行，因为任何人都能租用 GPU 运行开源模型，且开源模型仅落后商业模型数月；aktuel 则从原则出发，认为限制任何人类可合法从事的行为都不妥。另有评论者猜测这是临时措施，但缺乏证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>
<li><a href="https://www.lesswrong.com/posts/43yxfaejsrZi7cDff/ai-in-research-and-publishing-sep-2026">AI in research and publishing (Sep 2026) — LessWrong</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#LLM`, `#AI policy`, `#security research`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [欧盟第七轮 Chat Control 谈判无果，监控提案仍陷僵局](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

欧盟关于《Chat Control 2.0》的第七轮三方谈判（trilogue）无果而终，欧洲议会与理事会仍分歧巨大，议会各党团均坚持其红线立场。此前理事会法律事务处在 2023 年分析中认定，针对服务全体用户的检测令将构成无差别监控；而欧洲议会 2023 年授权立场仅允许在司法令状前提下对特定对象进行检测。这意味着大规模监控提案尚未通过，但谈判将进入第八轮，加密与隐私保护仍面临持续压力。

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**「背景」** 欧盟的“聊天控制”（Chat Control）提案已历经多轮三方会谈；第七轮三方会谈刚刚结束，未达成协议，欧洲议会各党团均坚持红线。此前，2023 年欧盟理事会法律服务处曾分析认为，针对服务所有用户的检测令将构成无差别监控；欧洲议会 2023 年授权仅允许在司法令状下针对特定对象进行检测。这些背景解释了当前僵局。

**「对欧盟公民与数字权利倡导者的影响」** 第七次三方会谈（trilogue）未能达成协议，意味着欧盟的 Chat Control 2.0 提案尚未成为法律，但谈判并未终止，第八次会谈将是下一个关键节点。对于欧盟公民和数字权利倡导者而言，当前最直接的行动是联系欧洲议会的三方会谈影子谈判代表（EP Trilogue Shadows），以维持议会在 2023 年授权中确立的红线——即仅在司法令状下针对特定主体进行检测，而非对所有用户进行大规模扫描。理事会法律服务处曾分析认为，针对所有用户的检测命令将构成无差别监控，这一立场与议会红线一致，凸显了提案的争议性。

**「社区讨论」** 有评论者引用前欧洲议会议员 Patrick Breyer 的话，称该提案是“以安全之名推销一台全面监控机器”，并指出 2023 年理事会法律意见与议会授权立场之间的冲突；另有评论者质疑此类提案反复出现，询问“哪一方正在获胜”，而最新谈判无果被视为反对者持续施压有效的信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fightchatcontrol.eu/">Fight Chat Control - Protect Digital Privacy in the EU</a></li>

</ul>
</details>

**标签**: `#EU policy`, `#surveillance`, `#privacy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-8"></a>
### [Cloudflare 官方 CLI cf 1.0 正式发布，实现仪表盘级命令行管理](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare 官方命令行工具 cf 1.0 于 12 月 8 日正式发布（GA），可执行此前需登录仪表盘才能完成的所有操作，使开发者能通过命令行管理全部 Cloudflare 功能。该工具主要封装公开 API，并支持创建只读令牌，便于 AI 编码代理（如 Claude Code）直接配置 Cloudflare 资源。

hackernews · qainsights · 12月8日 20:39 · [社区讨论](https://news.ycombinator.com/item?id=50814250)

**「背景」** Cloudflare 此前主要通过 Web 控制台和公开 API 管理配置；官方 CLI 1.0 将这些能力整合为命令行工具，使原本需要登录仪表盘完成的操作可以在终端中执行。

**「影响」** 对使用 AI 编码代理的开发者而言，cf 1.0 让 Cloudflare 配置可完全由代理完成，无需打开浏览器；但若需要基础设施即代码（IaC）能力，社区仍推荐使用 Terraform 模块或 alchemy.run 等替代方案。

**「社区讨论」** 有评论者质疑 cf 是否仅封装公开 API，认为其能力可通过 API 直接实现；另有评论指出，若需要 IaC 能力，应使用 alchemy.run 或 Terraform 模块，而非依赖 CLI。

**标签**: `#cloudflare`, `#cli`, `#devops`, `#ai-agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-9"></a>
### [Earshot：量化至约 290MB，浏览器端实时语音转文字](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams 使用 Opus 5.5 将 Cohere Transcript 2 Nano 模型移植到 ONNX 并量化至 4 位，体积从 933MB 降至约 290MB，随后在浏览器中通过 WebAssembly 成功运行实时语音转文字。其 Hugging Face Spaces 演示已在 iPhone 的 Mobile Safari 上加载并完成实时转录，表明该模型无需上传音频即可在设备端运行。此前 Simon Willison 于 12 月 7 日报告称该模型在 Mac 上可实时转录，但 933MB 的体积被认为过大，难以在浏览器 WebAssembly 中舒适运行。

rss · Simon Willison · 12月8日 22:38

**「背景」** Cohere Transcript 2 Nano 是一个约 933MB 的语音转文字模型，Simon Willison 此前已在 Mac 上实现其实时转写，但模型体积过大，难以在浏览器 WebAssembly 中运行。Earshot 通过 Opus 5.5 将模型转换为 ONNX 并量化到 4 位，使其缩小到约 290MB，从而让浏览器端实时转写成为可能。

**「影响」** 对移动端用户而言，这意味着语音转文字可在浏览器本地完成，音频无需上传至服务器，隐私性更强；但约 290MB 的模型仍需在首次加载时下载，且依赖支持 WebAssembly 的现代浏览器（演示在 Mobile Safari 上验证）。

**标签**: `#speech-to-text`, `#on-device AI`, `#model quantization`, `#WebAssembly`, `#browser`

---

<a id="item-tech-news-10"></a>
### [美中委员会警告中国黑客囤积加密文件待量子破解](https://www.bloomberg.com/news/features/2026-12-08/ai-quantum-computing-discoveries-presents-threats-to-world-s-secrets) ⭐️ 7.0/10

美中经济与安全审查委员会上月发布警告称，中国黑客组织正悄悄收集大量受加密保护的西方文件，内容可能涉及武器设计、生物识别数据和情报人员身份信息。彭博社报道指出，这些数据目前尚无法被读取，但黑客计划在量子计算机技术取得进展后于“不远的将来”进行解密。报道还称，AI 模型、量子计算和网络安全事件已大幅缩短各方加固加密的时间表。

telegram · zaihuapd · 12月8日 09:23

**「背景」** “先囤积、后解密”（harvest now, decrypt later）是一种网络攻击策略：攻击者先大量收集当前无法破解的加密数据，待未来量子计算机成熟后再行解密。这一概念是理解本次警告的关键背景——中国黑客组织目前收集的西方加密文件，正是等待量子计算能力突破后读取。

**「组织需加速迁移至抗量子密码标准」** 美中经济与安全审查委员会的警告与 NIST 于 2026 年 10 月 27 日发布的《向抗量子密码标准过渡》（IR 8547）直接相关：该报告明确了现有易受量子攻击的密码标准及对应的抗量子替代方案，并给出了过渡时间表。对依赖长期加密保护敏感数据的组织而言，这意味着应尽快启动向 NIST 抗量子标准的迁移，因为当前被截获的加密数据可能在量子计算机成熟后被批量解密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post-Quantum Cryptography Standards</a></li>

</ul>
</details>

**标签**: `#quantum computing`, `#cybersecurity`, `#encryption`, `#AI`, `#geopolitics`

---

<a id="item-tech-news-11"></a>
### [ChatGPT 推出 dotmail，dot 可拥有独立邮箱地址](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

OpenAI 的 ChatGPT 官方账号宣布推出 dotmail，其 dot 智能体现在可以拥有独立的邮箱地址。用户可向该地址发送任务、转发消息，或将 dot 抄送进邮件线程，由 dot 完成工作并从自己的邮箱回复。该功能面向 Pro 和 Business 用户推出，Enterprise 用户处于预览阶段。

telegram · zaihuapd · 12月9日 01:53

**「背景」** dot 是 ChatGPT 中的智能体（agent），此前已能执行任务；此次新增 dotmail 后，用户可为 dot 配置独立邮箱地址。根据 OpenAI 帮助中心，该功能面向 Pro 和 Business 用户开放，设置后 dot 会向账户所有者邮箱发送欢迎邮件，后续可在 dot 的 Customize 页面 Contact info 下找到该地址。

**「影响」** 对 Pro 和 Business 用户而言，dotmail 将 dot 接入日常邮件工作流，用户无需切换应用即可委派任务并接收来自 dot 邮箱的回复；Enterprise 用户目前仅能预览，尚不能正式使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#ChatGPT`, `#email integration`, `#OpenAI`, `#productivity tools`

---

<a id="item-tech-news-12"></a>
### [欧盟将 AWS 与 Azure 列为 DMA“守门人”，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

欧盟委员会 12 月 8 日正式将亚马逊 AWS 和微软 Azure 指定为《数字市场法》下的“守门人”，要求两家在六个月内完成合规。此前 6 月的初步认定已预示这一结果。亚马逊称该认定在事实和法律上均属错误，将向欧盟法院上诉；微软则指监管机构忽视了谷歌云和 Gemini 日益增强的实力。欧盟表示两家是欧洲最大的云服务商，企业客户依赖度高、难以转向其他供应商。

telegram · zaihuapd · 12月9日 02:53

**「背景」** 《数字市场法》是欧盟针对大型数字平台的事前监管框架，旨在防止“守门人”利用市场支配地位阻碍竞争。今年 6 月，欧盟委员会已初步认定 AWS 和 Azure 应受该法约束；自该法实施以来，已有 Alphabet、苹果、亚马逊、微软、Meta、字节跳动和 Booking 共 7 家企业被正式指定为“守门人”。

**「影响」** 亚马逊和微软均已表示反对并计划上诉，这可能推迟六个月的合规期限，使欧洲企业客户短期内难以看到云迁移壁垒和费用实质下降。

**标签**: `#欧盟`, `#数字市场法`, `#云计算`, `#监管`, `#AWS`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国产业政策支出五年超 5 万亿美元，为美国五倍以上](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

美国战略与国际研究中心（CSIS）12 月 8 日发布的报告显示，2019 年至 2024 年，中国在产业政策上的支出超过 5 万亿美元，是美国同期 9896 亿美元支出的五倍以上。

rss · CNBC Finance · 12月9日 02:19

**「背景」** 报告作者称，包括日本、德国在内的其他主要经济体也在增加产业政策支出，全球正出现&quot;产业政策支出军备竞赛&quot;；与此同时，美国收紧对华先进技术出口限制，中国则通过国家战略协调投资、高校和企业推动技术自研。

**「影响」** 德国商会数据显示，德国企业正寻求与中国企业建立技术合作以利用其高校研发能力，中国正从制造基地转变为全球创新枢纽。

**标签**: `#U.S.-China tech race`, `#industrial policy`, `#semiconductors`, `#economic policy`, `#China`

---

<a id="item-finance-news-2"></a>
### [中国批准 2023 年以来首批对美镓出口，数量不足 1 吨](https://www.reuters.com/world/china/china-approves-first-us-gallium-shipment-since-2023-sources-say-2026-12-08/) ⭐️ 7.0/10

据路透社援引三名知情人士称，中国已批准 2023 年实施出口管制以来首批对美镓出口，数量不足 1 公吨，约在上月特朗普与习近平深圳会晤前后获批。

telegram · zaihuapd · 12月8日 13:42

**「背景」** 中国 2024 年 12 月实际禁止对美出口镓，2025 年 11 月暂停禁令，但出口数据显示 2023 年 6 月以来没有镓金属运往美国。镓是制造半导体芯片的关键材料，此次批准被视为放松关键矿产出口管制的信号。

**「影响」** 此次批准虽数量有限，但释放了出口管制可能松动的信号，对依赖镓供应的美国半导体制造商及全球供应链具有直接意义。

**标签**: `#export controls`, `#gallium`, `#semiconductors`, `#US-China trade`, `#critical minerals`

---