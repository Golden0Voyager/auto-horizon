---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [Chrome 将于 2027 年 3 月停用 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [千问开源 Qwen4-35B-A3B 混合专家模型](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4：2.74 万亿参数原生多模态 MoE，官方称升腾 950DT 效率超 GB300](#item-tech-news-3) ⭐️ 8.0/10
4. [Trainium3 性价比超越 GB300，亚马逊计划对外销售自研芯片](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-5) ⭐️ 7.5/10
6. [黄仁勋参议院作证表现遭社区批评](#item-tech-news-6) ⭐️ 7.0/10
7. [生成式 AI 或致“知识债务”：从业者需保持认知所有权](#item-tech-news-7) ⭐️ 7.0/10
8. [以太坊量子紧急硬分叉提案：保护用户资金](#item-tech-news-8) ⭐️ 7.0/10
9. [Flux 3.1 发布：修复前代问题并推出快速变体](#item-tech-news-9) ⭐️ 7.0/10
10. [开源模型落后前沿模型数月，分析显示](#item-tech-news-10) ⭐️ 7.0/10
11. [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [vLLM 对 Qwen4-35B-A3B 的 Day-0 支持：内存与开销优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并非依赖暴力搜索](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案放宽电力设施监管](#item-finance-news-1) ⭐️ 9.0/10
2. [美国 CFTC 拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 8.0/10
3. [特朗普媒体公司获加密企业 4.5 亿美元贷款以偿还到期债务](#item-finance-news-3) ⭐️ 7.0/10
4. [苹果第三季度三类产品全球出货份额上升，笔记本电脑份额升至 20%](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 将于 2027 年 3 月停用 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队 12 月 3 日宣布，自 2027 年 3 月 15 日起将停止信任使用 ECDSA P-256（secp256r1）密钥的 CA，证书链挂在这些 CA 下的网站需更换证书，否则将显示全屏警告页。同日 Mozilla 表示，因美国国安局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先采用 P-384 而非 P-256。这是浏览器厂商对后量子混合密码迁移的加速安排，属于已公布的政策时间表，而非已落地的能力变更。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是当前 Web PKI 中 CA 证书常用的椭圆曲线签名算法。Chrome 此次宣布停止信任使用该算法的 CA 密钥，是浏览器厂商在后量子密码迁移背景下逐步淘汰传统椭圆曲线密码的一部分；Mozilla 同日也调整了 Firefox 的密钥共享配置，在无法使用混合后量子方案时优先选择 P-384 而非 P-256。

**「对网站运营者的影响」** 自 2027 年 3 月 15 日起，Chrome 将停止信任使用 ECDSA P-256（secp256r1）密钥的 CA，证书链依赖此类 CA 的网站届时会显示全屏信任警告，网站运营者需在此之前完成 PKI 清点并迁移到受信任的证书链。该日期是 Google 公布的意向时间表，而非当前已生效的行为；Firefox 也在同步调整密钥共享配置，在无法使用混合后量子方案时优先 P-384。

**「社区讨论」** 评论中，有用户引用 Bruce Schneier 的更新称 ECC P-256 已被破解（按密码学家的定义），并认为这与 Chrome 的决定相符，但该说法来自未公开细节的二手消息，并非已证实的事实。另有用户质疑为何浏览器普遍收敛于混合 X25519MLKEM768 而非 SecP384r1MLKEM1024，并询问是否受 MTU 等实际限制，这一技术问题在讨论中未获解答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityarsenal.com/blog/chrome-to-distrust-ecdsa-p-256-ca-keys-in-march-2027-pki-inventory-and-migration-guide-for-defenders">Chrome to Distrust ECDSA P-256 CA Keys in March 2027: PKI ...</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://crypto.news/google-chrome-p256-certificate-trust-march-2027/">Google Chrome sets March 15 deadline for major cryptographic ...</a></li>

</ul>
</details>

**标签**: `#security`, `#cryptography`, `#chrome`, `#post-quantum`, `#https`

---

<a id="item-tech-news-2"></a>
### [千问开源 Qwen4-35B-A3B 混合专家模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

千问团队于 12 月 4 日开源 Qwen4-35B-A3B 模型权重，采用混合专家架构，总参数 350 亿、每次推理激活 30 亿参数，支持百万词元上下文和视觉/视频输入，按 Apache 2.0 协议可免费商用。该模型在 Artificial Analysis 智能指数 v5.0.2 上得 25 分，量化版本可在单张显卡上运行。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** 混合专家（MoE）架构通过每次推理只激活部分参数，在保持大模型容量的同时降低计算成本，使本地部署更可行。该模型为原生多模态模型，支持图像和视频输入，并支持百万词元上下文。

**「影响」** 开发者可在 Apache 2.0 协议下免费下载、部署和商用该模型；量化版本可在单张显卡上运行，社区实测在 RTX 6000 上以 NVFP4 量化达到约 438 词元/秒，使本地运行接近前沿编码模型成为可能。

**「社区讨论」** 社区评测显示，NVFP4 量化的精度损失在测量误差内，但复杂任务的提示遵循能力不及 Qwen3.8-Flash-Next；有用户认为这是首个能较好还原页面 S 曲线的本地模型，但工具使用仍不理想。

**标签**: `#Qwen4`, `#LLM`, `#Mixture-of-Experts`, `#Open Source`, `#Benchmarks`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4：2.74 万亿参数原生多模态 MoE，官方称升腾 950DT 效率超 GB300](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token，但模型权重尚未公布。官方称其在长周期编程和智能体任务上居开源模型前列，并宣称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，且吞吐量是部署在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。这些性能数字是厂商声明，尚未经独立验证，且权重未发布，因此目前属于技术报告和规划，而非可直接部署的已交付能力。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已发布 M2、M3 等开源模型，M4 是其新一代原生多模态 MoE 模型。MoE 架构让模型在拥有 2.74 万亿总参数的同时，每个 token 仅激活 660 亿参数，从而降低推理成本；原生多模态则意味着模型可直接处理文本、图像、音频、视频等输入，无需为每种模态单独配备编码器。

**「对开发者的影响」** 开发者现可通过 OpenRouter 访问 M4（66B 激活 / 2.74T 总参数，100 万上下文），但社区用户 ianlevesque 指出 M2 和 M3 在基准测试中严重过拟合，实际编码能力不及 Kimi K2.7/K3，因此 M4 的实际表现仍需独立验证。

**「社区讨论」** 有用户提醒，MiniMax 的 M2 和 M3 曾严重过拟合基准测试，实际使用中表现不如 Kimi K2.7 和 K3.1，因此对 M4 应保持谨慎；Simon Willison 通过 OpenRouter 测试了不同推理强度档位，认为各档位表现都不错，但注意到 high 档消耗的推理 token 反而比 xhigh 多，且 OpenRouter 在未指定推理强度时默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#multimodal`, `#mixture-of-experts`, `#open-weight`, `#LLM`, `#hardware-efficiency`

---

<a id="item-tech-news-4"></a>
### [Trainium3 性价比超越 GB300，亚马逊计划对外销售自研芯片](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

亚马逊在 Re:Invent 2026 上公布 Trainium3 在 InferenceX 上的微基准测试结果，其单位美元性能优于英伟达 GB300，验证了 Annapurna 从零为机器学习负载设计的芯片架构。亚马逊 CEO Andy Jassy 在 Q3 2026 财报电话会上确认，Trainium3 将于 2027 年开始对外销售，而 Annapurna 已于 2025 年 12 月重组为独立组织，由 Peter DeSantis 领导并直接向 Jassy 汇报，拥有独立损益表。此外，亚马逊还发布了 1.1 万亿参数的开放权重模型 Amazon Ergo，并推出基于 SRAM 的低延迟解码芯片 Trainium3SR。

rss · Semianalysis · 12月4日 04:01

**「背景」** 此前 SemiAnalysis 在 Trainium2 深度评测中指出，亚马逊正走在提供具有竞争力的训练与推理定制芯片的道路上；一年后，Trainium3 被称作“亚马逊基础款 TPU”。如今 Trainium3 登上 InferenceX 平台，其单位美元性能优于英伟达 GB300，验证了 Annapurna 从底层为机器学习负载设计的芯片架构理念。

**「影响」** 对 AI 基础设施采购方而言，Trainium3 在推理负载上提供了优于 GB300 的单位美元性能，且亚马逊计划以商户模式对外销售 Trainium 和 Graviton 芯片，而当前自研芯片竞争对手收取高额加价，这可能为市场带来更低成本的替代选择。

**标签**: `#AI hardware`, `#custom silicon`, `#AWS`, `#performance benchmarking`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.5/10

Tailscale v1.106 在其基于 WireGuard 的协议中引入了后量子密钥交换，为临时密钥交换提供抗量子安全性。该版本已正式发布，用户升级后即可获得这一能力。需要注意的是，这一升级并未覆盖 WireGuard Noise 握手提供的所有安全属性，仅限临时密钥交换；理论上仍存在中间人攻击风险，但中间人攻击不在 HNDL 攻击的范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「技术背景」** Tailscale 的 VPN 基于 WireGuard 协议，其握手采用 Noise 协议框架。v1.106 引入的后量子密钥交换为这一握手增加了抗量子计算的临时密钥交换，但正如社区讨论所指出的，它并未覆盖 Noise 握手提供的全部安全属性，例如中间人攻击仍不在其保护范围内。这为理解本次更新的实际安全边界提供了必要背景。

**「影响」** 对用户而言，升级到 v1.106 后，可通过 Tailscale 隧道为尚未支持后量子密码的应用提供“先收集、后解密”攻击的防护，但隧道外的数据段和静态数据仍需另行保护。

**「社区讨论」** 社区讨论中，tptacek 指出该升级仅提供抗量子临时密钥交换，并未覆盖 WireGuard Noise 握手的所有安全属性，且理论上仍存在中间人攻击风险，但中间人攻击不在 HNDL 攻击范围内；gz5 则建议用户利用 Tailscale 隧道为未支持后量子密码的应用提供“先收集、后解密”防护，同时注意隧道外数据段和静态数据。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#VPN`, `#WireGuard`, `#security`

---

<a id="item-tech-news-6"></a>
### [黄仁勋参议院作证表现遭社区批评](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

黄仁勋在参议院就芯片出口和英伟达商业行为作证，其表现被多位观看听证会的评论者批评为准备不足，与标题所称的“挑衅”态度不符。听证会凸显了 AI 硬件供应链的监管风险，社区评论指出黄仁勋似乎处于“计算性克制”状态，并存在关于芯片走私和总统干预其复职的指控。

hackernews · JumpCrisscross · 12月3日 23:09 · [社区讨论](https://news.ycombinator.com/item?id=50753804)

**「背景」** 美国对华芯片出口管制政策是本次听证会的核心背景。此前，美国已限制英伟达向中国出售其最先进的 AI 芯片（如 H100、Blackwell 系列），但据参议员质询及媒体报道，部分含有英伟达先进 AI 芯片的计算机仍被走私至中国，黄仁勋在听证会上承认了这一情况，但坚称公司并未故意向中国出售受限技术。

**「法律与监管风险」** 听证会上对芯片出口管制的质疑，加上相关报道提及的约 25 亿美元和 10 亿美元走私指控，为英伟达及其合作伙伴带来具体的法律和监管风险，可能影响出口管制的执行和投资者信心。

**「社区讨论」** 多位评论者表示，“挑衅”并非对黄仁勋听证会表现的准确描述。joshellington 称其“完全准备不足”，Bluestein 则认为他“似乎在认真倾听”并处于“计算性克制”状态。internet\_points 引述的帖子指控英伟达业务中“相当一部分似乎是芯片走私行动”，并称黄仁勋复职得益于总统的直接干预。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html">Nvidia CEO Jensen Huang Senate testimony recap</a></li>
<li><a href="https://www.cnn.com/2026/12/03/politics/live-news/nvidia-jensen-huang-congress-testimony">Senators blast Jensen Huang over chip smuggling... | CNN Politics</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://au.finance.yahoo.com/news/nvidia-smuggling-allegations-put-export-100845510.html">Nvidia Smuggling Allegations Put Export Controls And Investor...</a></li>
<li><a href="https://www.msn.com/en-us/money/other/china-cracks-a-1-billion-nvidia-chip-smuggling-ring/ar-AA1QKcmO">China cracks a $1 billion Nvidia chip smuggling ring</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Jensen Huang`, `#chip exports`, `#AI hardware`, `#regulatory policy`

---

<a id="item-tech-news-7"></a>
### [生成式 AI 或致“知识债务”：从业者需保持认知所有权](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志刊文提出，过度依赖生成式 AI 可能造成“知识债务”（intellectual debt），即对工作深层理解的丧失，并呼吁从业者保持对工作的认知所有权。文章强调，即使 AI 能生成代码，从业者仍需保留对工作的认知所有权和决策权；否则，长期依赖可能削弱深度理解能力。这一观点对软件工程师和 AI 用户具有直接警示意义。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** 此前已有研究提出并检验“认知债务”概念：arXiv 预印本《Your Brain on ChatGPT: Accumulation of Cognitive Debt...》将参与者分为 LLM 辅助、搜索引擎辅助和纯脑力三组，在相同条件下完成多场论文写作，以考察 LLM 辅助写作对神经和行为后果的影响。该研究为“依赖生成式 AI 可能削弱深度理解”提供了实证背景，而本文则把这一风险从写作场景延伸到软件工程等专业实践中的技术决策权与认知所有权问题。

**「影响」** 在实践层面，有开发者已开始采取行动：一位评论者表示，他拒绝了首个由 AI 编写的合并请求，因为作者必须理解代码并能在 PR 中概括，否则团队无法维护。

**「社区讨论」** 在 Hacker News 讨论中，用户 Overdrivr 认为可以委托编码但不能委托技术决策；vanelsas 警告不要外包大脑；kaon\_2 则提出“技术红利”作为“技术债务”的反面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2506.08872">[2506.08872] Your Brain on ChatGPT: Accumulation of Cognitive Debt ...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#critical thinking`, `#AI adoption`

---

<a id="item-tech-news-8"></a>
### [以太坊量子紧急硬分叉提案：保护用户资金](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

以太坊研究论坛（ethresear.ch）发布了一项技术提案，提出在量子计算紧急情况下通过硬分叉保护用户资金，面向以太坊用户和开发者。该提案仍处于讨论阶段，尚未部署，也未提供可验证的实测结果；其可行性取决于社区对回滚、依赖以太坊的资产和公钥暴露等问题的共识。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 以太坊依赖 ECDSA 签名保护账户，但每笔交易都会公开签名者的公钥；一旦量子计算机能破解 ECDSA，攻击者可从链上公钥推导私钥，无需钱包访问即可盗取资产。Vitalik Buterin 在 2024 年 3 月提出一项硬分叉方案，旨在量子紧急情况下保护用户资金，并称相关基础设施理论上可立即开始建设，使以太坊生态在量子紧急情况到来前做好准备。该方案认为，通过硬分叉可恢复资金，只有少数用户会损失资产。

**「量子威胁已促使早期地址资金迁移」** 量子威胁已开始促使持有早期地址格式的用户采取行动：在 NSA 发布量子警告后，四个沉寂约 17 年的比特币钱包于 2026 年 12 月 3 日各转移 50 BTC，将资金从易受量子攻击的地址迁出（tool-2-1, tool-2-2）。

**「社区讨论」** 评论者 Animats 认为，以太坊早期曾因 DAO 事件进行过追溯性交易取消，但如今资金可能已转移到链外，且依赖以太坊的其他加密货币也会被回滚并可能引发诉讼；AnotherGoodName 则指出，交易后公钥已公开，一旦量子攻击实现，私钥可被推导，因此风险可能波及所有已暴露公钥的账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum ...</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum ...</a></li>
<li><a href="https://daily.dev/posts/vitalik-buterin-how-to-hard-fork-to-save-most-funds-in-a-quantum-emergency-2024--x0lwed9kw">Vitalik Buterin: How to hard-fork to save most funds in...</a></li>
<li><a href="https://www.cointribune.com/en/bitcoin-4-dormant-wallets-move-after-nsa-quantum-alert/">Bitcoin: 4 Dormant Wallets Move After NSA Quantum Alert</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years">Four wallets dormant for 17 years move 50 BTC each after NSA ...</a></li>

</ul>
</details>

**标签**: `#blockchain`, `#cryptography`, `#quantum computing`, `#Ethereum`, `#hard fork`

---

<a id="item-tech-news-9"></a>
### [Flux 3.1 发布：修复前代问题并推出快速变体](https://bfl.ai/blog/flux-3-1) ⭐️ 7.0/10

Black Forest Labs 发布开源图像生成模型 Flux 3.1，包含对前代问题的修复，并推出一个更快的变体。该版本面向使用 Flux 系列进行图像生成的开发者与创作者，但具体修复内容和性能提升幅度尚未在现有材料中给出。评论者对样本质量评价不一，实际改进效果仍需实测确认。

hackernews · leumon · 12月3日 18:30 · [社区讨论](https://news.ycombinator.com/item?id=50750293)

**「背景」** FLUX 3.1 Image 是 Black Forest Labs 于 2026 年 12 月 3 日发布的图像生成与编辑模型，属于 FLUX 系列的新版本。它支持快速模式约 3 秒生成 1MP 图像、掩码编辑、边界框布局，以及最多 10 张参考图，输出最高 4K。

**「影响」** 对于依赖 Flux 系列进行图像生成的用户，3.1 提供了修复和快速变体作为升级选项；有 3D 建模用户表示会尝试该模型，以替代其流水线中的 Nano Banana。不过，另一评论者认为样本平淡，甚至不如早期 Stable Diffusion，因此实际收益需以实测为准。

**「社区讨论」** 评论者对 Flux 3.1 的评价存在分歧：有用户期待它修复前代模型（评论中称为 Klien 3）的解剖畸形和幻觉问题，也有用户认为样本平淡、较早期成功有所退步；另有用户注意到快速版仅快约 15%，并计划在 3D 建模流水线中试用。关于用 AI 生成产品图（尤其是食品）是否构成虚假宣传，也有评论者提出反对意见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bfl.ai/blog/flux-3-1">Introducing FLUX 3.1 Image | Black Forest Labs - bfl.ai</a></li>
<li><a href="https://explainx.ai/blog/black-forest-labs-flux-3-1-image-fast-editing-december-2026">FLUX 3.1 Image: $0.015 Fast Mode, 4K Edits | explainx.ai Blog</a></li>
<li><a href="https://docs.bfl.ai/flux_3_1/flux31_image_overview">FLUX 3.1 Image - Black Forest Labs - docs.bfl.ai</a></li>

</ul>
</details>

**标签**: `#image generation`, `#AI model`, `#Flux`, `#Black Forest Labs`, `#machine learning`

---

<a id="item-tech-news-10"></a>
### [开源模型落后前沿模型数月，分析显示](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 的数据驱动分析量化了开源权重模型与闭源 AI 模型之间的性能差距。社区估计开源模型落后前沿系统约 6-7 个月，中国顶级开源模型几乎与 Fable 5 等护栏版前沿系统持平。成本优势显著，Deepseek Flash 1017 在美国提供商上每美元可提供 1 亿个 token。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指公开模型权重、可自行部署与微调的模型，与仅提供 API 的闭源模型相对。此前三年间，中国开放权重模型持续缩小与闭源前沿模型的差距，而美国开放权重模型进展较慢；Raschka 的这项分析以“落后多少天”为单位，量化了 2024 年 5 月至 2026 年 12 月间各旗舰开放权重模型追赶闭源前沿的时间滞后。

**「实际影响」** 对开发者而言，实际后果是成本效益：Deepseek Flash 1017 在美国提供商上配合缓存命中可提供每美元 1 亿个 token，持续使用每月约需 7 美元。这表明尽管存在基准差距，开源权重模型对许多生产工作负载仍然可行，尽管基准分数本身作为实际能力的衡量标准受到质疑。

**「社区讨论」** 评论者就基准比较的有效性展开辩论，DCKing 认为基准&\#x27;几乎无用&\#x27;，因为模型在不同程度上&\#x27;刷分&\#x27;。gpt5 根据具体模型比较估计差距为 6-7 个月，而 syntaxing 报告了使开源模型对日常使用具有吸引力的实际成本优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471">Chinese open-weight models now about six months behind the ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model comparison`, `#machine learning`, `#AI research`

---

<a id="item-tech-news-11"></a>
### [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

文章演示了在单张 RTX 4090 上运行未修改的 748B 参数 DeepSeek-v4.1-Flash 模型，方法是将大量权重卸载到系统内存。这为希望以单卡运行超大模型的个人或小团队提供了一条可行路径，但实际部署需要极大的系统内存容量，并受内存带宽限制。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景」** DeepSeek-V4.1-Flash 是 DeepSeek 于 2026 年 10 月 17 日发布的 748B 参数模型，官方权重采用 FP8+MXFP4 量化且未重新量化。该模型通常需要多卡或大显存才能运行，而单张 RTX 4090 的 24GB 显存远不足以容纳全部权重，因此需要将权重卸载到系统内存。

**「单卡运行 748B 模型的代价与性能权衡」** 在单张 RTX 4090 上运行未修改的 748B DeepSeek-v4.1-Flash 需要约 500GB 系统内存进行卸载，社区实测显示量化版本在多 GPU 配置下解码速度仅约 40 tok/s，而更传统的多卡设置可达约 300 tok/s；因此该方案对拥有大内存的团队可行，但普通用户更现实的路径是 NVMe 卸载优化或更小的量化模型。

**「社区讨论」** 评论中 proxysna 认为 NVMe 卸载优化比纯 RAM 卸载更现实，并称其传统 4 卡配置可达约 300 tok/s；PcChip 则报告在 512GB RAM 加双 3090/双 4090 的量化配置下仅约 40 tok/s 解码，并表示有兴趣尝试该推理引擎。另有评论指出，单张 4090 方案需要约 2 万美元的内存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017">DeepSeek V 4 . 1 Flash 1017 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek -ai/ DeepSeek - V 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://www.spheron.network/blog/rtx-4090-for-ai-ml/">RTX 4090 for AI: 24GB VRAM, TFLOPS, Specs and Benchmarks ...</a></li>
<li><a href="https://intuitionlabs.ai/pdfs/local-llm-deployment-on-24gb-gpus-models-optimizations.pdf">Local LLM Deployment on 24GB GPUs: Models &amp; Optimizations</a></li>

</ul>
</details>

**标签**: `#AI inference`, `#model offloading`, `#DeepSeek`, `#GPU memory`, `#performance`

---

<a id="item-tech-news-12"></a>
### [Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic 的 Terraform provider 进入公开测试（beta），开发者可将 \`anthropics/anthropic\` 设为 provider，用一份配置代码创建和管理 Claude 托管智能体、工作区和成员。配置可与其他基础设施一起纳入版本管理，改动生效前可先预览审查；演示中执行一次命令即建好工作区、成员和智能体。该能力目前仍处于公测阶段，面向使用基础设施即代码（IaC）工作流的开发者。

telegram · zaihuapd · 12月4日 04:35

**「背景」** Terraform 是一种基础设施即代码（IaC）工具，允许开发者用声明式配置文件定义云资源，并将配置纳入版本控制，在变更生效前进行审查。Anthropic 此次推出的 provider 将这一模式扩展到 Claude 托管智能体、工作区和成员，使这些 AI 资源可以像其他基础设施一样被代码化管理。

**「对开发者的影响」** 开发者现在可以把 Claude 托管智能体、工作区和成员写成 Terraform 配置，与现有基础设施一起做版本管理，并通过 terraform plan 在变更生效前预览审查。该 provider 目前处于公开测试阶段，管理范围包括工作区、服务账户以及智能体、环境和保险库等资源，正式发布前 API 或资源结构可能调整，生产环境使用需留意版本变动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://registry.terraform.io/providers/anthropics/anthropic/latest/docs">Docs overview | anthropics/anthropic | Terraform | Terraform ...</a></li>
<li><a href="https://x.com/claudedevs/status/2128621163396088106">The Anthropic Terraform provider is now in public beta ...</a></li>
<li><a href="https://github.com/anthropics/terraform-provider-anthropic">GitHub - anthropics/terraform-provider-anthropic</a></li>

</ul>
</details>

**标签**: `#Terraform`, `#Infrastructure as Code`, `#Anthropic`, `#Claude`, `#AI Agents`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 对 Qwen4-35B-A3B 的 Day-0 支持：内存与开销优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开源模型，35B 总参、3B 激活的多模态 MoE，含 20B N-gram 嵌入表和 2B MTP 模块，原生 1M 上下文。vLLM 在发布当天即支持 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 及 T-Head Zhenwu PPU。其挑战在于：1M 上下文需巨大 KV 缓存，而 3B 激活参数使解码步极短，CPU 与内核启动开销占比高。

**「方案」** vLLM 将 20B N-gram 表放在主机固定内存（FP8 下 20.5GB），通过侧流在 N-gram 层前一层运行时收集所需行，使模型与完整 1M 上下文可单卡容纳。KV 缓存仅保留在 10 个 Qwen Sparse Attention 层，以 NVFP4 存储（每 1M 上下文 8GiB，对比 BF16 全注意力 80GiB），30 个 Gated DeltaNet 层用固定大小状态。针对小模型开销，vLLM 将 MTP 草稿步骤 2-3 的元数据在 GPU 上原地更新，使两步重放为单个 CUDA 图；采样内核将每个 token 的词表拆分到多个 SM，保持 top-k/top-p 精确；并用程序化依赖启动重叠门控残差与 DeltaNet 链。B300 上 FP8 检查点单请求 514 tok/s（P50 TPOT 1.91ms），4 并发 336 tok/s。零失配 RL：在 GB200 上启用 VLLM\_BATCH\_INVARIANT=1，10 步 DAPO 中 0/682,536 位不匹配（关闭时为 97.8% 发散），吞吐为基线的 92.7%（c=32）和 89.2%（c=64）。

**「启示」** 该文表明，为小激活、长上下文模型提供 day-0 支持需同时解决内存（主机 N-gram、NVFP4 稀疏注意力）与每步开销（CUDA 图、并行采样、PDL），且批量不变 RL 可在适度吞吐代价下实现逐位一致。这些关于小模型开销与内核调度的经验可迁移到其他模型。

**标签**: `#vLLM`, `#Qwen4`, `#sparse attention`, `#CUDA graphs`, `#RL training`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 常见观点认为 AI 的“创造力”靠暴力搜索：生成海量候选证明，再用 Lean 等验证器筛选。作者认为这不符合 AI 数学的实际过程。

**「方案」** 作者列举证据：OpenAI 的 8 月成果先以自然语言发现、再整理成稿并形式化；10 月 ETH 反例 10 月 16 日以自然语言发现、次日才形式化；Kevin Buzzard 称 OpenAI 5 月反例未在 Lean 中形式化，由另一组一周后完成；Akhil Mathew 用 Sol 生成反例后另用 Fable 形式化；Anthropic 的黎曼下界先非正式得出，再形式化，其子代理记录全是自然语言推理，无 Lean 代码。虽然 DeepMind AlphaProof 和 Harmonic Aristotle 尝试形式化搜索，但并非主流。作者承认 LLM 确实尝试大量类人推理路径，但更像人类数学家组合既有思想，而非暴力求解器。他诊断：人们偏爱暴力解释，是为了维持“AI 不可能有创造性洞见”的信念。

**「启示」** 作者结论：AI 数学证明靠自然语言推理发现、事后形式化验证，而非暴力搜索。这挑战了“AI 创造力只是碰运气”的说法，表明 LLM 像人类数学家一样组合思想。

**标签**: `#AI mathematics`, `#LLM reasoning`, `#proof formalization`, `#Lean`, `#creativity`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案放宽电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 9.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道等基础设施的建设和维护监管，缩短环境审查与许可时间，并原则上禁止后续政府干预已获批项目。特朗普称美国将赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 该法案即「两党减负与就业法案」，于 9 月 30 日公布，要求新建和现有数据中心承担为其供电的电网基础设施的全部增量成本。

**「影响」** 数据中心运营商须承担全部输电费用，这将直接增加其电力接入成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “Affordability” in the Bipartisan American ...</a></li>

</ul>
</details>

**标签**: `#US energy policy`, `#regulation`, `#infrastructure`, `#data centers`, `#environmental review`

---

<a id="item-finance-news-2"></a>
### [美国 CFTC 拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 8.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规，拟要求监管机构事先审查预测市场平台的激励计划，并禁止误导性营销，以保护散户交易者。新规进入公众意见征询期。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 此前《华尔街日报》6 月调查发现 Polymarket 存在误导性营销，CFTC 上月也已叫停与特朗普言论相关的&quot;提及市场&quot;合约。

**「影响」** 新规若生效，将直接影响 Polymarket 和 Kalshi 等平台的激励与营销策略，可能改变其吸引用户的方式，同时为散户交易者提供更多保护。

**标签**: `#CFTC regulation`, `#prediction markets`, `#retail investor protection`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [特朗普媒体公司获加密企业 4.5 亿美元贷款以偿还到期债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

特朗普媒体与技术集团（Truth Social 母公司）从 Coinbase 子公司借款 2.5 亿美元、从 Blockchain.com 关联公司借款 2 亿美元，以比特币为抵押，用于偿还 11 月 30 日到期的 8.835 亿美元可转换债务。两家公司均为 2026 年中期选举的主要政治捐赠者，Coinbase 在贷款前 24 天刚获联邦批准设立国家信托银行。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 2025 年 5 月，该公司通过约 50 家机构投资者筹集约 24 亿美元用于比特币投资，其中 10 亿美元为可转换债务；到期时所有投资者均选择要求还款。Coinbase 在 2026 年中期选举周期向候选人捐赠约 5780 万美元，Blockchain.com 在 2025 年向特朗普的超级政治行动委员会捐赠 500 万美元。

**「影响」** 新贷款使特朗普媒体需定期支付利息（Blockchain.com 年利率 8.15%，Coinbase 利率随美联储基准利率浮动），并使其部分比特币持仓面临被处置风险；公司计划出售未抵押比特币以补充运营资金。

**标签**: `#Trump Media`, `#Cryptocurrency`, `#Debt Financing`, `#Political Donations`, `#Regulation`

---

<a id="item-finance-news-4"></a>
### [苹果第三季度三类产品全球出货份额上升，笔记本电脑份额升至 20%](https://9to5mac.com/2026/12/03/report-apples-global-shipment-share-grew-across-three-major-product-categories-in-q3/) ⭐️ 7.0/10

Counterpoint Research 数据显示，2026 年第三季度苹果全球笔记本电脑出货份额从上年同期的 11%升至 20%，智能手机从 18%升至 21%，平板电脑从 34%升至 37%；按收入计算，iPhone 占全球智能手机市场的 50%，高于上年同期的 44%。

telegram · zaihuapd · 12月4日 04:50

**「背景」** 这是 Counterpoint Research 发布的季度实际出货和收入份额数据，用于衡量厂商竞争地位；同期苹果在智能手表市场的出货份额维持在 23%，在无线耳机市场则从 21%降至 20%。

**标签**: `#Apple`, `#market share`, `#Counterpoint Research`, `#smartphones`, `#consumer electronics`

---