---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

{% raw %}
> 从 456 条内容中筛选出 30 条重要资讯。

---

**科技新闻**
1. [Redis 确认 GitHub 遭入侵：被劫持账户危及签名密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [GPT-Live-1.2 新增全双工视频能力](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 基准测试为何误导：评估前沿模型的严谨方法](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 发布 Rattle：形式化验证研究工件](#item-tech-news-4) ⭐️ 8.0/10
5. [华为目标 2027 年出货超 200 万颗 AI 芯片，HBM 短缺成变数](#item-tech-news-5) ⭐️ 8.0/10
6. [Rattle 解析器三处缺陷暴露形式化验证局限](#item-tech-news-6) ⭐️ 7.0/10
7. [Meta 发布 Muse Glimmer 1.5，30B 开源多模态模型](#item-tech-news-7) ⭐️ 7.0/10
8. [chonk.cpp 在单张 RTX 3090 上以 107.9 tok/s 运行 95B MoE 模型](#item-tech-news-8) ⭐️ 7.0/10

**国际时事**
1. [AI 工具 Artex 引发全球网络攻击激增](#item-world-news-1) ⭐️ 8.0/10
2. [秘鲁山体滑坡致 21 人死亡，厄尔尼诺重创拉美](#item-world-news-2) ⭐️ 8.0/10
3. [萨拉·杜特尔特遭弹劾免职](#item-world-news-3) ⭐️ 8.0/10
4. [联黎部队获准分阶段撤出黎巴嫩](#item-world-news-4) ⭐️ 8.0/10
5. [日本批准新版安保三文件，防卫开支将达 GDP 的 3%](#item-world-news-5) ⭐️ 8.0/10
6. [美国国会通过《联网车辆安全法》禁售中国汽车至 2042 年](#item-world-news-6) ⭐️ 8.0/10

**国内时政**
1. [外交部就日本通过新版“安保三文件”提出严正交涉](#item-china-news-1) ⭐️ 8.0/10
2. [京津冀首次协同立法保护永定河](#item-china-news-2) ⭐️ 8.0/10
3. [江淮汽车召回逾 2.5 万辆尊界汽车](#item-china-news-3) ⭐️ 7.0/10
4. [尊界 V800 断裂调查：结构强度设计问题所致](#item-china-news-4) ⭐️ 7.0/10

**科学健康**
1. [气候变暖或重塑北半球海岸有害藻华分布](#item-science-news-1) ⭐️ 7.0/10
2. [2026 年 11 月全球均温首超工业化前 2°C](#item-science-news-2) ⭐️ 7.0/10
3. [FDA 批准诺和诺德新型减肥药 Glemway](#item-science-news-3) ⭐️ 7.0/10

**财经新闻**
1. [日本央行加息 25 个基点至 1.5%，创 1989 年以来最快紧缩步伐](#item-finance-news-1) ⭐️ 9.0/10
2. [美国 SEC 废除股票交易穿透规则](#item-finance-news-2) ⭐️ 8.0/10
3. [Anthropic 联合创始人当选 FT 年度人物，公司完成史上最大 IPO](#item-finance-news-3) ⭐️ 8.0/10
4. [日本央行年内第三次加息至 1.5%，创 1989 年以来最快收紧步伐](#item-finance-news-4) ⭐️ 8.0/10
5. [美国 CBO 上调增长与通胀预期，预计明年二季度加息至 4.5%](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [鲍尔丁首夺英国平地赛马练马师冠军](#item-culture-news-1) ⭐️ 8.0/10
2. [Netflix 确认不转授世界杯转播权](#item-culture-news-2) ⭐️ 8.0/10
3. [《米诺陶》获评 2026 年美国最佳电影](#item-culture-news-3) ⭐️ 7.0/10
4. [《寡妇湾》获《卫报》年度剧集榜第二名](#item-culture-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Redis 确认 GitHub 遭入侵：被劫持账户危及签名密钥](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis 确认其 GitHub 仓库遭遇入侵，被劫持的账户危及一个包签名密钥。该事件影响依赖 Redis 包签名验证的开发者，并引发对供应链安全的担忧。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**「背景」** Redis 于 12 月 16 日确认，两名工程师的 GitHub 账户遭劫持，攻击者借此向九个仓库推送了窃取秘密的 CI 工作流，其中两个工作流触及了用于签署 Redis Linux 软件包的 APT 签名密钥环境，并确实获取了秘密；目前尚未发现恶意发布。

**「影响」** Redis 已更换 Linux 软件包签名密钥，使用 APT 或 YUM 仓库的用户需更新密钥以继续安全地安装或更新软件包；若攻击者确实复制了 APT 签名密钥，则可能向信任该密钥的主机分发签名有效的恶意软件包，前提是攻击者还能控制镜像、代理或内部仓库等分发路径。

**「社区讨论」** 社区讨论聚焦于 CI/CD 秘密管理：有评论者认为敏感读写操作（如发布包）应强制使用第二因素认证，并指出 GitHub 上的工作流和测试是常见攻击向量。另一位开发者报告其服务器构建脚本因 Redis 公钥 URL 变更而失败，印证了签名密钥被篡改的实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach : hijacked engineer GitHub accounts ...</a></li>
<li><a href="https://linuxsecurity.com/features/redis-supply-chain-attack-linux-package-signing">Redis Supply Chain Attack: New Linux Package Signing Keys ...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-redis-ci-signing-key-exposure-20261216-csa/">Redis CI Compromise: Signing Keys Within Reach of Benchmark ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply chain`, `#Redis`, `#GitHub`, `#CI/CD`

---

<a id="item-tech-news-2"></a>
### [GPT-Live-1.2 新增全双工视频能力](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI 发布了 GPT-Live-1.2，新增全双工视频能力，支持实时双向视频交互，即同时进行视频输入和输出。该模型现已可用，社区示例包括通过 MCP 协议将 PS5 游戏画面以完整 H.264 视频流接入，并可通过树莓派 Zero 进行控制。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「技术背景」** GPT‑Live‑1 引入了全双工音频架构，使模型能够同时听和说。GPT‑Live‑1.2 将该架构扩展至实时视频，让模型可以同时听、说和看。

**「影响」** 对于开发者而言，GPT-Live-1.2 的全双工视频能力简化了实时视频交互应用的构建：此前需要从屏幕录制中提取帧并配合决策模型和 LLM 的流程，现在可以直接接入完整 H.264 视频流，例如通过 MCP 协议构建游戏伴侣应用。

**「社区讨论」** 有评论认为“全双工视频”的命名具有误导性，因为模型并非同时发送和接收视频；另有评论指出 OpenAI 的产品策略难以理解，不清楚该模型面向谁、解决什么问题。还有用户报告称 OpenAI 最新模型在性能上出现明显退步，但这一说法属于个人体验，并非独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT - Live - 1 . 2 with full - duplex video | OpenAI</a></li>

</ul>
</details>

**标签**: `#real-time AI`, `#multimodal`, `#OpenAI`, `#video streaming`, `#AI agents`

---

<a id="item-tech-news-3"></a>
### [AI 基准测试为何误导：评估前沿模型的严谨方法](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

这篇文章系统剖析了当前 AI 基准测试的误导性，指出前沿模型能力分布极不均衡（jaggedness），单一基准分数无法反映真实性能，且现有评估缺乏实验严谨性。作者提出更严格的评估方法：控制变量、测试核心概念的变化而非临时组合、以及利用信噪比（SNR）识别不可靠的基准。对于 AI 从业者而言，这意味着不能依赖基准分数做选型决策，而应通过实际任务测试来理解模型特性。

hackernews · matt\_d · 12月18日 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**「背景」** 公共 AI 基准测试长期被用于比较前沿模型，并影响企业采购与公众认知；但正如 Hamel 所指出的，它们更适合研究而非产品决策。基准测试在推动 AI 研究方面不可或缺，但其结果常被误用为产品评估的替代品。

**「实际影响」** 对 AI 工程师和开发者而言，基准分数不应作为模型选型的唯一依据。社区经验表明，不同前沿模型在特定任务上表现差异显著（如 Claude Fable 5.2/Opus 5.5 擅长编码和智能体工作，Astra 6.3 擅长多模态，Gemini Neon 擅长研究辅助），因此需要根据具体工作负载进行针对性测试。同时，信噪比（SNR）方法为识别低质量基准提供了可操作的量化工具，帮助从业者筛选可靠的评估数据。

**「社区讨论」** 社区讨论聚焦于基准测试的根本缺陷：有评论者指出前沿模型能力分布过于参差不齐，基准分数几乎失去参考价值，必须实际使用才能了解模型；另有评论者批评 AI 评估缺乏硬科学应有的实验严谨性，更像前工程时代的技艺；还有评论者详细说明了构建编码基准的困难——测试对 AI 可见时会被平凡通过，隐藏测试又变成猜测游戏；最后，有评论者提出用信噪比（SNR）作为识别劣质基准的简单方法，通过比较同一模型同一问题的分数差异来估计噪声。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50948647">Lies , Damned Lies , and AI Benchmarks | Hacker News</a></li>

</ul>
</details>

**标签**: `#ai-benchmarks`, `#model-evaluation`, `#ai-engineering`, `#hacker-news`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic 发布 Rattle：形式化验证研究工件](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic 发布了新编程语言 Rattle，由 Ben Driscoll、Rohan Yadav 和 Sujayakar 等人创建，目前作为早期研究工件公开，旨在通过形式化验证（包括精化定理）提升代码安全性。创作者表示，现阶段并非生产级发布，而是为了分享想法并寻求反馈；对形式化方法和编译器感兴趣的开发者可以在 GitHub 上查看。社区评论指出，其验证适用性尚难评估，因为文档中只有不支持示例，缺乏对假设（如公平性）的清晰描述。

hackernews · guybedo · 12月18日 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**「背景」** Rattle 是 Anthropic 发布的一种类似 Rust 的依赖类型语言，目标是从通用程序一直验证到目标处理器上可执行文件的字节。它延续了 Anthropic 此前关于让形式化软件验证变得可行的研究——该研究指出，形式化验证历来需要数年的专家努力，使其对大多数实际项目不切实际。

**「影响」** 对于想评估 Rattle 的开发者，目前文档中关于精化定理的假设描述不足，只有一堆不支持示例，因此难以判断其形式化验证的适用范围；创作者也明确表示这是早期研究工件，尚不适合作为生产依赖。

**「社区讨论」** 评论中，johnbender 认为 Rattle 的验证文档缺乏对假设（如公平性）的清晰描述，只有不支持示例，使适用性难以评估；iand675 则宣布了自己的 Cinch 预发布语言，称其目标相似但更偏函数式编程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#formal verification`, `#Anthropic`, `#compiler`, `#AI`

---

<a id="item-tech-news-5"></a>
### [华为目标 2027 年出货超 200 万颗 AI 芯片，HBM 短缺成变数](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 8.0/10

路透社 12 月 18 日援引三名知情人士报道，华为已向供应商发出规划指引，目标 2027 年出货 AI 芯片超过 200 万颗，约为今年的两倍。华为轮值董事长徐直军此前称，升腾芯片 2026 年出货量已超过 100 万颗。知情人士称，高带宽内存（HBM）短缺可能让目标落空，华为已要求部分客户自备 HBM，并警告部分产品可能改用较旧的 HBM2、HBM2E 或 LPDDR5 内存。该指引仅为规划，并非确定的交付预测。

telegram · zaihuapd · 12月18日 10:37

**「背景」** 华为升腾 AI 芯片 2026 年出货量已超过 100 万颗，轮值董事长徐直军此前披露了这一数字；此次 2027 年超过 200 万颗的目标约为今年出货量的两倍。AI 芯片需要配套高带宽内存（HBM），而 HBM 供应短缺是影响该规划能否实现的关键前提。

**「影响」** 对依赖升腾芯片的客户而言，HBM 短缺意味着部分产品可能改用较旧内存规格，性能或受影响；华为已要求部分客户自备 HBM，采购成本与供应链责任可能转移给客户。

**标签**: `#Huawei`, `#AI chips`, `#HBM memory`, `#semiconductor supply chain`, `#China tech`

---

<a id="item-tech-news-6"></a>
### [Rattle 解析器三处缺陷暴露形式化验证局限](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

一篇技术博客披露了 Anthropic 形式化验证的 Rattle 解析器存在三个缺陷，涉及解析器前端与规范之间的不一致。这些缺陷表明，即使经过形式化验证，软件正确性规范本身也可能包含错误或遗漏，验证并不能保证所有输入都被正确处理。Hacker News 讨论进一步指出，Rattle 的 README 明确承认前端将 Rattle 源码编译为 MIR 的过程是受信任的，因此解析器实际上并未被完全验证。

hackernews · modulovalue · 12月18日 23:17 · [社区讨论](https://news.ycombinator.com/item?id=50958822)

**「背景」** Rattle 是 Anthropic 开发的一个用 Rust 编写的解析器，其解析器部分针对语法进行了形式化验证，旨在证明解析器与语法规范的一致性。然而，形式化验证的正确性依赖于规范本身的正确性；本次发现的三个缺陷表明，该语法规范拒绝了本应被接受的程序，说明验证所依据的规范存在漏洞。

**「影响」** 对于使用或评估 Rattle 的开发者而言，这三个解析器 bug 与项目自身对前端“受信任而非已验证”的说明共同表明：形式化验证并不能保证解析阶段的正确性，用户应将前端视为未验证代码，并查阅其威胁模型文档中的“已知前端 bug”清单后再决定是否依赖该编译器。

**「社区讨论」** Hacker News 评论中，有用户指出 Rattle 的 README 已承认前端编译到 MIR 是受信任的，并设有“前端已知缺陷”章节，因此解析器并非完全验证；另有用户认为，从代码或提示本身生成规范再验证，只是冗余校验而非真正的形式化验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>
<li><a href="https://www.researchgate.net/publication/220102466_Limits_of_Formal_Methods">(PDF) Limits of Formal Methods - ResearchGate LLMs are making formal software verification feasible at a ... Formal Verification Software Limitations · Formal ... The strengths and limits of formal verification - pereq Can Formally Verified Code Still Have Bugs? | Certora Formal verification - Wikipedia Formal methods - Wikipedia</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#parser`, `#Rust`, `#compiler`, `#Anthropic`

---

<a id="item-tech-news-7"></a>
### [Meta 发布 Muse Glimmer 1.5，30B 开源多模态模型](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta 发布 Muse Glimmer 1.5，一个 30B 稠密开源权重多模态模型，重点改进视觉能力，尤其是读取屏幕和文档。社区评测显示相比 1.0 版本有显著提升，在图像转 HTML 等视觉-语言任务上表现更好，但仍有局限。模型可在 Hugging Face 上获取。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** Muse Glimmer 是 Meta 推出的开源权重多模态模型系列，旨在本地消费级硬件上运行。1.5 版本是一个 300 亿参数的稠密模型，Meta 称其为迄今最强的本地开源模型，在单张消费级 GPU 或兼容 Mac 上具有同级最佳的智能体与编码性能。

**「影响」** 对开发者而言，该模型在视觉-语言任务上比 1.0 有实质提升，但运行速度较慢（M1 Max 上不快），且图像转 HTML 等任务仍&quot;勉强可用&quot;。需要大量 VRAM。

**「社区讨论」** 社区讨论集中在性能对比上。有用户指出其基准性能与 Mistral 5 Nano 相当，但作为稠密 30B 模型在相同硬件上可能更慢；另一用户评测认为相比 1.0 有巨大改进，但图像转 HTML 仍缺乏精细度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.meta.ai/models/muse-glimmer">Muse Glimmer 1.5 | Meta</a></li>
<li><a href="https://research.meta.ai/blog/muse-glimmer-1-5">Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models</a></li>

</ul>
</details>

**标签**: `#open-weights`, `#Meta`, `#multimodal`, `#LLM`, `#model release`

---

<a id="item-tech-news-8"></a>
### [chonk.cpp 在单张 RTX 3090 上以 107.9 tok/s 运行 95B MoE 模型](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

开源推理引擎 chonk.cpp 的 v1.1 版本在单张 RTX 3090 上以 Q8\_0 量化配合 MTP-2 技术，将 32K 上下文的预填充速度从 412.51 提升至 1,625.37 tok/s，解码速度从 67.63 提升至 79.33 tok/s；在 Q6\_K 量化下，4K 混合散文的预填充达到 1,605 tok/s。作者声称峰值可达 107.9 tok/s，用于运行 95B 参数的 MoE 模型（名为 Mistral 5 Nano），但该模型名称及部分性能数据尚未经独立验证，且一位用户在 RTX 4090 上实测仅获得约 70 tok/s，说明标称数字可能是在特定条件下选取的结果。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「背景」** Mistral 5 Nano 是 Mistral 与 NVIDIA 通过 Nemotron Coalition 联合预训练的开源权重混合专家（MoE）模型，总参数约 95B，推理时仅激活约 6.7B 参数，并支持 1M 上下文窗口。该模型于 2026 年 12 月 17 日以开放权重预览形式发布，发布当天 llama.cpp 就在主分支合并了支持。正是这种稀疏激活特性，使该模型在消费级显卡上运行成为可能。

**「影响」** 对拥有 24GB 显存及以上的消费级显卡用户而言，chonk.cpp 提供了一条在本地运行 95B MoE 模型的实际路径，但实测性能因硬件而异：RTX 4090 用户仅获得约 70 tok/s，低于标称的 107.9 tok/s，因此不应将峰值数字视为普遍预期。对于 2×RTX 5060 Ti 16GB（共 32GB）加 64GB DDR5 的配置，95B 模型可能超出显存与内存带宽的承载能力。

**「社区讨论」** 社区讨论中，用户 matsz 在 RTX 4090 上实测仅获得约 70 tok/s，与作者在 3090 上宣称的 107.9 tok/s 形成明显差距，提示标称性能可能依赖特定条件；另一位用户则指出 Mistral 5 由英伟达赞助，质疑英伟达为何未推出类似方案，但这一观点属于个人推测而非事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://lmstudio.ai/models/mistral-5-nano">Mistral 5 Nano</a></li>
<li><a href="https://www.youtube.com/watch?v=mLGKwCQFrkg">Mistral 5 Nano : Can Your Card Run It? (12GB to 128GB...) - YouTube</a></li>

</ul>
</details>

**标签**: `#llm-inference`, `#performance-optimization`, `#open-source`, `#gpu-computing`, `#quantization`

---

## 国际时事

<a id="item-world-news-1"></a>
### [AI 工具 Artex 引发全球网络攻击激增](https://www.bbc.co.uk/news/articles/cm879zv1v791o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

自 11 月初以来，全球网络攻击出现前所未有的激增，英国就业与养老金部（DWP）、欧盟委员会以及多个行业的知名企业、旅行和运输公司、金融机构和医疗机构均遭到攻击。英国信息专员办公室（ICO）表示，2026 年收到的网络事件报告将创历史新高；在截至 9 月的几个月内，该机构已收到 3270 份报告，仅比 2023 年创下的全年最高纪录少 49 份。此次激增的主要原因是名为 Artex 的新型 AI 黑客工具，该工具于 2026 年 7 月由网名 Autumn-27 的开发者首次在网上发布，本意是帮助安全专家加强自身系统，但被犯罪分子大量下载用于发动真实攻击。开发者于 10 月将其下线，但可用的版本仍在网上流传，并出现了数十个类似的仿冒程序，统称为&\#x27;智能体攻击框架&\#x27;（AOFs）。

rss · BBC World · 12月18日 16:25

**「背景」** 今年早些时候，人们日益担心更强大的 AI 系统将大幅提升黑客攻击能力，而 Artex 似乎是首个将这一假设性风险变为现实的工具。它能让低技能用户将聊天机器人转变为具有持久性的黑客，在几乎没有人工监督的情况下执行自动化网络攻击。此外，部分攻击被描述为&\#x27;AI 辅助&\#x27;，但并非所有事件都涉及 AI，一些事件仍由人工黑客或勒索软件造成。

**「影响」** 大量数据泄露意味着被盗信息正涌入犯罪网络，公众在数月乃至数年内面临针对性攻击（如诈骗和欺诈）的风险升高。英国国家网络安全中心负责人表示，AI 最终可能对网络防御有利，但短期内将是一段&\#x27;颠簸的旅程&\#x27;。

**标签**: `#cyber-security`, `#artificial intelligence`, `#global`, `#United Kingdom`, `#Artex`

---

<a id="item-world-news-2"></a>
### [秘鲁山体滑坡致 21 人死亡，厄尔尼诺重创拉美](https://www.theguardian.com/environment/2026/dec/18/landslide-kills-20-in-peru-as-el-nino-continues-to-devastate-latin-america) ⭐️ 8.0/10

据《卫报》报道，秘鲁发生山体滑坡，已造成至少 21 人死亡；巴拉圭洪水已迫使超过 3 万户家庭撤离。报道称，此次厄尔尼诺现象为数十年来最强，可能为几个世纪以来最强，正给拉丁美洲多国带来洪灾、干旱、创纪录高温和野火。死亡和流离失所数字由《卫报》报道，可能为初步统计。

rss · The Guardian World · 12月18日 19:23

**「背景」** 厄尔尼诺是东太平洋每隔数年自然变暖的气候现象。今年该现象强度为数十年来最高，可能为几个世纪以来最高，导致部分地区发生毁灭性洪水，其他地区则出现严重干旱、创纪录高温和野火。

**标签**: `#Peru`, `#Paraguay`, `#El Niño`, `#natural disaster`, `#Latin America`

---

<a id="item-world-news-3"></a>
### [萨拉·杜特尔特遭弹劾免职](https://www.aljazeera.com/opinions/2026/12/18/sara-dutertes-impeachment-is-no-victory-for-philippine-democracy?traffic_source=rss) ⭐️ 8.0/10

12 月 17 日，菲律宾参议院以 15 票赞成、4 票反对、1 票弃权的表决结果，裁定副总统萨拉·杜特尔特在不明财富指控中罪名成立，将其免职并禁止其未来担任公职。这是菲律宾历史上首次有在任副总统遭弹劾免职；此前众议院曾两度弹劾她，最高法院于 2025 年裁定第一次弹劾违宪。投票前，多名杜特尔特阵营参议员因腐败或国际刑事法院相关案件被捕或缺席，参议院将定罪门槛由 16 票降至 14 票，最高法院 12 月驳回了对修改后门槛的质疑。

rss · Al Jazeera · 12月18日 23:54

**「背景」** 萨拉·杜特尔特是前总统罗德里戈·杜特尔特之女，后者正面临国际刑事法院的危害人类罪指控。她与总统马科斯 2022 年结盟执政，但联盟破裂后成为政治对手；免职前，她在 2028 年总统选举民调中领先。此次弹劾正值菲律宾政治经济动荡之际，马科斯政府否认利用司法程序影响投票。

**「影响」** 弹劾加深了菲律宾政治分裂，并伴随经济恶化：经济学家乔纳森·拉韦拉斯称菲律宾已出现滞胀，2026 年第三季度经济增长放缓至 2.1%，10 月通胀达 7.8%，比索对美元跌至历史低点；穆迪将国内政治不稳定列为菲律宾信用评级最大威胁。地区层面，马来西亚对菲律宾巴拉巴克岛军事建设可能引发的冲突外溢表示担忧，而 2028 年大选结果将影响菲律宾对美对华政策走向。

**标签**: `#Philippines`, `#impeachment`, `#Sara Duterte`, `#political crisis`, `#democracy`

---

<a id="item-world-news-4"></a>
### [联黎部队获准分阶段撤出黎巴嫩](https://www.aljazeera.com/video/newsfeed/2026/12/18/18-12-clip-unifil-withdrawal-lebanon?traffic_source=rss) ⭐️ 8.0/10

联合国安理会 12 月 18 日通过一项由法国起草的决议，批准联黎部队（UNIFIL）分阶段撤出黎巴嫩。该部队的任务授权将于 12 月底到期，撤离行动将持续至 2027 年底，期间联黎部队仍可执行排雷等部分任务。联黎部队自 1978 年以来一直在黎巴嫩南部执行任务，目前由来自 45 个国家的约 7500 名维和人员组成。

rss · Al Jazeera · 12月18日 21:34

**「背景」** 联黎部队于 1978 年以色列入侵黎巴嫩南部后部署，目前黎巴嫩与以色列边境地区再次处于以色列占领之下。今年 3 月以色列与真主党爆发新一轮战争后，黎巴嫩政府曾主张延长联黎部队任期，以防出现安全真空，但美国和以色列表示反对，法国随后提出折中决议。

**「影响」** 决议通过之际，黎巴嫩南部局势仍不稳定：以色列占领区内 60 个村庄被毁，约 20 万人流离失所，以黎撤军谈判因以色列要求真主党解除武装而陷入僵局。黎巴嫩政府与真主党正经历近二十年来最严重的对抗，真主党拒绝交出武器，而总统奥恩表示担心使用武力解除其武装可能引发暴力。

**标签**: `#Lebanon`, `#UNIFIL`, `#United Nations`, `#peacekeeping`, `#Middle East security`

---

<a id="item-world-news-5"></a>
### [日本批准新版安保三文件，防卫开支将达 GDP 的 3%](https://www.aljazeera.com/news-analysis/2026/12/18/drones-arms-exports-whats-in-japans-new-national-security-strategy?traffic_source=rss) ⭐️ 8.0/10

日本政府 12 月 18 日召开内阁会议，批准修订《国家安全保障战略》《国家防卫战略》和《防卫力量整备计划》三份安保文件。新计划将 2027 至 2031 财年防卫预算总额定为约 66.3 万亿日元（约 4100 亿美元），较上一份五年计划增加 54%，并设定到 2031 财年更广泛安全相关支出达到相当于 2026 财年 GDP 约 3%的目标。中国外交部谴责此举是&quot;对地区和平与稳定的严重威胁&quot;，称其&quot;歪曲事实、贩卖所谓中国威胁论&quot;。

rss · Al Jazeera · 12月18日 20:47

**「背景」** 此次修订较原计划提前一年，日本政府解释称国际形势&quot;不透明性和不确定性持续加剧&quot;。新版文件延续 2022 年版的表述，将中国定位为&quot;日本在维护自身和平与安全方面所面临的最大战略挑战&quot;。此前，首相高市早苗 2025 年 11 月关于台湾问题的言论已导致中日关系降至近年低点，北京方面要求其收回言论，并限制对日出口部分军民两用物资。

**「影响」** 新版文件提出到 2030 年实现年产 8 万架商用无人机的目标，以保障战时军用无人机的量产能力；同时设定到 2035 年前后实现 75%的武器装备国产化率和 1 万亿日元（约 62 亿美元）武器出口额。文件还承诺就引进核动力潜艇开展研究，力争在 2028 年 3 月底前做出决定，并探讨强化美国核保护伞。日本政府称将&quot;加强日美同盟&quot;，但按 2026 财年 GDP 计算，未来五年年度防卫开支平均占 GDP 的 1.9%，低于美国总统特朗普要求盟友达到的 3.5%目标。

**标签**: `#Japan`, `#national security`, `#defense policy`, `#China-Japan relations`, `#Indo-Pacific security`

---

<a id="item-world-news-6"></a>
### [美国国会通过《联网车辆安全法》禁售中国汽车至 2042 年](https://www.bbc.com/zhongwen/articles/cm2kllw0702eo/trad?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

美国国会通过《联网车辆安全法》，禁止进口、制造及销售中国汽车及相关技术至 2042 年，法案已送交总统特朗普决定是否签署。该法案获共和党与民主党跨党派支持，并同样适用于俄罗斯、伊朗与北韩企业。中国驻华盛顿大使馆发言人向 BBC 表示，中国反对这些措施，称其「违反市场经济与公平竞争原则，是典型的保护主义与经济胁迫」。由于现有高关税已使中国汽车实际上被排除在美国市场之外，此举在很大程度上仅具象征意义。

rss · BBC 中文 · 12月18日 07:24

**「背景」** 法案投票原本被延后至美国期中选举之后，民主党在选举中取得大胜。今年 9 月，特朗普曾表示对中国企业在美国制造车辆持开放态度，只要他们雇用美国人。法案送交特朗普之际，他刚与中国国家主席习近平在迈阿密 G20 峰会会面。

**「影响」** 若特朗普签署，该法案将使中国汽车在 2042 年前被排除在美国市场，超越现有关税的临时性排除措施，形成长期法定禁令。西方车厂正面临海外平价品牌日益加剧的竞争压力，而中国是美国目前最大的汽车制造对手。

**标签**: `#US-China relations`, `#trade policy`, `#automotive industry`, `#legislation`, `#geopolitics`

---

## 国内时政

<a id="item-china-news-1"></a>
### [外交部就日本通过新版“安保三文件”提出严正交涉](https://www.chinanews.com.cn/gn/2026/12-18/10751434.shtml) ⭐️ 8.0/10

12 月 18 日，日本政府通过新版“安保三文件”（《国家安全保障战略》《国家防卫战略》《防卫力整备计划》），提出未来 5 年防卫预算增加 54%、2031 年防卫相关经费占 GDP 的 3%，并继续将中国称作“最大战略挑战”。中国外交部发言人当日答记者问表示，中方对此强烈不满、坚决反对，已向日方提出严正交涉，批评日方以“安保”为幌子扩军备武，严重背离“专守防卫”原则，严重挑战战后国际秩序。

rss · 中新网国内 · 12月18日 14:34

**「此前政策背景」** 日本政府此前已通过“安保三文件”，上一版文件已将中国定位为“最大战略挑战”。日本长期奉行“专守防卫”原则，此次新版文件被中方认为严重背离该原则。

**「影响分析」** 新版“安保三文件”于 12 月 18 日通过后即生效，其提出的防卫预算增幅、发展中远程进攻性武器及强化“延伸威慑”等计划，将直接推高日本军事能力，对东海、南海及台海局势产生直接影响。文件将中国定位为“最大战略挑战”，并在台湾问题上干涉中国内政，可能加剧地区安全紧张态势。

**标签**: `#Japan security policy`, `#China-Japan relations`, `#Chinese Foreign Ministry`, `#regional security`, `#defense budget`

---

<a id="item-china-news-2"></a>
### [京津冀首次协同立法保护永定河](https://www.chinanews.com.cn/gn/2026/12-18/10751322.shtml) ⭐️ 8.0/10

京津冀三地于 2026 年 1 月 1 日同步施行《永定河保护条例》，这是三地首次就流域治理保护开展协同立法。永定河曾干涸断流 26 年，目前已连续 5 年保持全线贯通，并即将实现连续 4 年全年全线有水。该条例为已实施的地方性法规，覆盖永定河流域治理保护。

rss · 中新网国内 · 12月18日 13:44

**「背景」** 永定河曾断流干涸长达 26 年，河道长期缺水。经京津冀三地多年治理，该河已连续 5 年保持全线贯通，即将实现连续 4 年全年全线有水。此前三地尚无针对该流域的协同立法，此次条例同步施行填补了这一空白。

**「京津冀协同立法保护永定河」** 自 2026 年 1 月 1 日起，京津冀三地同步施行的《永定河保护条例》将流域治理保护纳入统一法律框架，这是三地首次就流域治理保护开展协同立法，直接关系沿线水务、生态环境等部门及流域内相关单位的保护责任。永定河已连续 5 年保持全线贯通，即将实现连续 4 年全年全线有水，治理成效为条例实施提供了基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251207V04CFB00">news.qq.com/rain/a/20251207V04CFB00</a></li>

</ul>
</details>

**标签**: `#永定河保护条例`, `#京津冀协同立法`, `#流域治理`, `#水利`, `#北京`

---

<a id="item-china-news-3"></a>
### [江淮汽车召回逾 2.5 万辆尊界汽车](https://www.chinanews.com.cn/gn/2026/12-19/10751473.shtml) ⭐️ 7.0/10

安徽江淮汽车集团股份有限公司依据《缺陷汽车产品召回管理条例》及其实施办法，向国家市场监督管理总局备案召回计划（编号 S2026M0153I），自即日起召回 2025 年 4 月 21 日至 2026 年 9 月 27 日生产的尊界 S800 汽车 21,161 辆、2026 年 7 月 3 日至 10 月 7 日生产的尊界 V800 汽车 3,667 辆、2026 年 7 月 22 日至 10 月 5 日生产的尊界 V680 汽车 493 辆，共计 25,321 辆。召回原因是制动踏板总成设计缺陷，极端情况下可能导致制动踏板功能失效。此次召回是在国家市场监督管理总局启动缺陷调查情况下开展的。

rss · 中新网国内 · 12月19日 01:18

**「召回背景」** 此次召回依据《缺陷汽车产品召回管理条例》及其实施办法向国家市场监督管理总局备案，并在该局启动缺陷调查的情况下开展。

**「影响」** 受影响车主为上述三款车型在相应生产日期范围内的用户。江淮汽车将通过手机 APP、短信、电话等方式通知用户，并免费更换优化后的制动踏板总成；用户可拨打江淮汽车尊界品牌客户服务热线 4008916888，或登录市场监管总局召回中心网站 www.samrdprc.org.cn、关注微信公众号\(SAMRDPRC\)了解详情并反映缺陷线索。

**标签**: `#车辆召回`, `#产品安全`, `#安徽江淮汽车`, `#市场监管总局`, `#制动缺陷`

---

<a id="item-china-news-4"></a>
### [尊界 V800 断裂调查：结构强度设计问题所致](https://www.chinanews.com.cn/gn/2026/12-19/10751472.shtml) ⭐️ 7.0/10

工业和信息化部、中央网信办、市场监管总局联合调查组 12 月 19 日公布尊界 V800 制动踏板支架断裂事件调查结果，认定断裂原因为制动踏板总成支架结构强度设计存在问题，并排除制造工艺、环境与老化等因素。此前网络视频显示，三台尊界 V800 在时速 100 公里紧急制动至 0 的测试中发生制动踏板支架断裂。调查由天津国家轿车质量检验检测中心和湖北襄阳国家汽车质量检验检测中心分别对十余套及 13 套踏板总成开展强度、破坏、冲击、耐久等试验，并核查 241 项条款与参数。中国汽车工业协会建议企业积极解决问题、吸取经验教训、做好消费者权益保障，并指出行业有缺陷产品召回制度，一旦出现设计缺陷企业应及时启动召回程序。

rss · 中新网国内 · 12月19日 01:14

**「事件背景」** 此前，国内某平台发布视频显示，三台尊界 V800 在每小时 100 公里到 0 的紧急制动测试中出现制动踏板支架断裂，引发广泛关注。随后，工业和信息化部、中央网信办、市场监管总局联合成立调查组，对事件展开调查。

**「对车主与行业的影响」** 12 月 19 日联合调查组公布结果后，尊界 V800 车主及预订者成为直接受影响群体：官方认定制动踏板支架结构强度设计存在缺陷，意味着紧急制动时支架断裂风险并非个案；已有车主公开表示退订。中国汽车工业协会表示，行业有缺陷产品召回制度，企业应及时启动召回程序并保障消费者权益；截至发稿尚无正式召回公告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbeta.com.tw/articles/tech/1581216.htm">“车子我肯定不要了” 尊 界 V 800 ... - cnBeta.COM</a></li>

</ul>
</details>

**标签**: `#汽车安全`, `#尊界V800`, `#工业和信息化部`, `#市场监管总局`, `#制动踏板断裂调查`

---

## 科学健康

<a id="item-science-news-1"></a>
### [气候变暖或重塑北半球海岸有害藻华分布](https://phys.org/news/2026-12-climate-reshape-algal-blooms-threaten.html) ⭐️ 7.0/10

一项发表于《自然·生态与进化》的同行评审研究指出，气候变暖正在使北半球海岸的有害藻华发生显著距离的重新分布。该研究由班戈大学 NERC 独立研究员 Iestyn Woolway 参与，属于同行评审的研究结果，而非预印本或单纯的观察性关联。不过，现有报道未提供具体的效应量、样本量或独立重复验证，因此目前还无法量化藻华移动的具体幅度。

rss · Phys.org · 12月18日 21:40

**「背景」** 有害藻华已知会威胁沿海生态系统、渔业和公共健康，但其在全球气候变化下的演变趋势此前尚不确定。

**「影响」** 《自然·生态与进化》上的同行评审研究显示，气候变暖正在重塑北半球海岸线有害藻华的分布。有害藻华可产生毒素，威胁海洋生物、人类健康与沿海经济，仅美国每年就造成数百万美元损失。研究未提供具体效应量，但这一重新分布可能改变未来藻华威胁出现的地点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41559-026-03255-3.pdf">Poleward redistribution of coastal harmful algal blooms in ...</a></li>
<li><a href="https://www.fisheries.noaa.gov/west-coast/science-data/hitting-us-where-it-hurts-untold-story-harmful-algal-blooms">Hitting Us Where it Hurts: The Untold Story of Harmful Algal Blooms</a></li>
<li><a href="https://shapeoflife.org/climate/harmful-algal-blooms">Harmful Algal Blooms | Shape of Life</a></li>

</ul>
</details>

**标签**: `#climate change`, `#harmful algal blooms`, `#coastal ecosystems`, `#marine biology`, `#Northern Hemisphere`

---

<a id="item-science-news-2"></a>
### [2026 年 11 月全球均温首超工业化前 2°C](https://phys.org/news/2026-12-drove-extraordinary-storms-el-nio.html) ⭐️ 7.0/10

2026 年 11 月成为现代仪器记录以来首个全球平均地表气温较工业化前水平高出 2°C 以上的完整月份。该结论来自气候监测机构的观测数据，而非同行评审研究；当月全球平均地表气温较工业化前基线高出逾 2°C，但单月观测值尚不足以证明气候系统已持续处于这一水平。厄尔尼诺事件是部分原因，但无法完全解释此次异常高温与同期风暴活动。

rss · Phys.org · 12月18日 19:40

**「背景」** 在 2026 年之前，哥白尼气候变化服务局自 1940 年以来的记录中，全球平均气温较工业化前水平高出至少 2°C 的仅有五天；2026 年 11 月成为首个整月突破这一阈值的月份。这一异常被归因于长期人为变暖与一次异常强劲的厄尔尼诺事件的叠加，而非单一因素所致。

**「单月全球升温首破 2°C」** 2026 年 11 月成为有现代记录以来首个全球平均地表气温较工业化前水平高出 2°C 以上的完整月份。这一单月观测虽不代表长期趋势，但已触及《巴黎协定》设定的 2°C 温控目标上限，而该协定同时追求将升温限制在 1.5°C 以内，凸显了当前减排路径与目标之间的差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://weather.com/2026/12/09/news/climate/earth-record-warmest-november-2026-el-nino">Earth smashed its record warmest November, aided by El Niño</a></li>
<li><a href="https://www.theguardian.com/environment/2026/dec/02/average-world-temperature-hits-2c-above-preindustrial-era">November first month ever where average world temperature was ...</a></li>
<li><a href="https://climateactiontracker.org/methodology/paris-temperature-goal/">Paris temperature goal | Climate Action Tracker</a></li>

</ul>
</details>

**标签**: `#climate science`, `#global warming`, `#El Niño`, `#temperature records`, `#Earth system`

---

<a id="item-science-news-3"></a>
### [FDA 批准诺和诺德新型减肥药 Glemway](https://www.statnews.com/pharmalot/2026/12/18/novo-new-obesity-pill-approved-340b-program-changes/?utm_campaign=rss) ⭐️ 7.0/10

美国食品药品监督管理局（FDA）批准了诺和诺德（Novo Nordisk）的 Glemway（cagrilintide/semaglutide），这是首个靶向淀粉样蛋白（amylin）激素的减肥药物。该药为每周注射一次，将于 1 月初上市，现金价格为每月 149 美元（低剂量）至 299 美元（高剂量）。此外，特朗普政府计划收紧 340B 药品折扣计划的资格，此前美国卫生资源与服务管理局（HRSA）的审计发现，一些性病和结核病诊所通过该计划购买了大量与这些疾病无关的药物。

rss · STAT News · 12月18日 14:47

**「背景」** 此前，诺和诺德的 GLP-1 药物司美格鲁肽已以 Ozempic 和 Wegovy 品牌上市，用于治疗 2 型糖尿病和减重；而卡格列肽（cagrilintide）是一种靶向胰淀素（amylin）激素的新成分。Glemway 是这两种成分的复方制剂，也是首个获批的靶向胰淀素的减重药物。

**「直接影响」** 美国 FDA 批准诺和诺德（Novo Nordisk）的 Glemway（cagrilintide/semaglutide）作为每周一次注射的减肥药，这是首个获批靶向胰淀素（amylin）激素的肥胖症药物。该药将于 2027 年 1 月初上市，现金价格为每月 149 美元（最低剂量）至 299 美元（较高剂量）。在后期试验中，接受最高剂量治疗 68 周后，超过一半的参与者不再符合肥胖标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://au.investing.com/news/stock-market-news/novo-nordisk-wins-fda-approval-for-nextgeneration-obesity-shot-glemway-4842189">Novo Nordisk wins FDA approval for next-generation obesity shot...</a></li>
<li><a href="https://www.nbcnews.com/health/health-news/fda-new-weight-loss-glp-1-novo-nordisk-segmaglutide-cagrilintide-rcna615209">FDA approves new combination weight loss drug from Novo Nordisk</a></li>

</ul>
</details>

**标签**: `#obesity`, `#GLP-1`, `#amylin`, `#FDA approval`, `#Novo Nordisk`, `#340B program`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [日本央行加息 25 个基点至 1.5%，创 1989 年以来最快紧缩步伐](https://wallstreetcn.com/articles/3788405) ⭐️ 9.0/10

日本央行将政策利率上调 25 个基点至 1.5%，为 1989 年以来最快加息步伐，以应对通胀风险。决议以 7 比 2 通过，11 月核心通胀升至 2.6%，为一年来最高。

rss · 华尔街见闻 · 12月18日 03:23

**「背景」** 这是日本央行自 1989 年以来首次在一年内三次加息，短期利率目标升至 1995 年以来最高；此前该行已结束负利率时代，转向更快加息路径。

**「影响」** 据彭博报道，更高的借贷成本可能放大日本债券市场波动，并引发对政府债务偿付成本的担忧。

**标签**: `#Bank of Japan`, `#monetary policy`, `#interest rates`, `#inflation`, `#Japan economy`

---

<a id="item-finance-news-2"></a>
### [美国 SEC 废除股票交易穿透规则](https://www.bloomberg.com/news/articles/2026-12-18/wall-street-regulator-scraps-equities-trade-through-rule) ⭐️ 8.0/10

美国证券交易委员会（SEC）周五最终确定了一项措施，废除实行数十年的股票交易穿透规则（trade-through rule），该规则旨在确保投资者获得最佳交易价格。

rss · Bloomberg Markets · 12月18日 23:14

**「背景」** 该规则属于美国证券交易委员会（SEC）的全国市场系统（Regulation NMS）的一部分，要求交易在各大交易所之间以最佳可得价格执行，以保护投资者；约一周前，SEC 已提议废除该规则，主席阿特金斯（Atkins）称其为“严重失误”。

**「影响」** 取消该规则后，依赖最佳显示价格成交的散户投资者可能受影响更大，因为经纪商将不再被强制要求优先执行更优报价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2ltdjl5bkVSR2RtakJ5alpVRUZDZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - SEC plans to allow tokenized stock trading under new...</a></li>
<li><a href="https://www.skadden.com/insights/publications/2026/06/a-new-era-for-equity-market-structure">A New Era for Equity Market Structure: SEC Proposes ...</a></li>

</ul>
</details>

**标签**: `#SEC`, `#regulation`, `#market structure`, `#equities`, `#trade-through rule`

---

<a id="item-finance-news-3"></a>
### [Anthropic 联合创始人当选 FT 年度人物，公司完成史上最大 IPO](https://www.ft.com/content/879ec638-f7ff-43f3-9409-ca734c639a0a?syn-25a6b1a6=1) ⭐️ 8.0/10

Anthropic 联合创始人达里奥·阿莫代伊和丹妮拉·阿莫代伊被《金融时报》评为年度人物，此前该公司完成了史上规模最大的首次公开募股（IPO），凸显了这对兄妹对人工智能行业的影响力。

rss · Financial Times · 12月18日 13:00

**「背景」** Anthropic 是开发 Claude 大语言模型的人工智能公司，由兄妹 Dario 和 Daniela Amodei 等人共同创立；据《金融时报》报道，该公司 2026 年 11 月的上市是史上规模最大的 IPO。

**「市场影响」** Anthropic 上市后，投资者和 AI 行业首次获得对其财务的定期披露，同时市场对股东压力、AI 安全和行业集中度的担忧上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://www.ft.com/content/879ec638-f7ff-43f3-9409-ca734c639a0a?syn-25a6b1a6=1">FT People of the Year : Dario and Daniela Amodei</a></li>
<li><a href="https://www.nytimes.com/2026/10/26/technology/anthropic-founders.html">Who Founded Anthropic ? Meet the People Its IPO Made...</a></li>
<li><a href="https://www.forbes.com/sites/ronschmelzer/2026/11/19/will-anthropics-ipo-and-public-markets-force-ai-token-prices-higher/">Will Anthropic’s $81 Billion IPO Make AI More Expensive?</a></li>
<li><a href="https://www.forbes.com/sites/johnwerner/2026/11/19/anthropic-ipo-impacts-the-sector-in-a-big-way/">Anthropic IPO Impacts The Sector In A Big Way - Forbes</a></li>

</ul>
</details>

**标签**: `#IPO`, `#Anthropic`, `#AI`, `#Financial Markets`, `#Technology`

---

<a id="item-finance-news-4"></a>
### [日本央行年内第三次加息至 1.5%，创 1989 年以来最快收紧步伐](https://wallstreetcn.com/articles/3788478) ⭐️ 8.0/10

日本央行将政策利率上调 25 个基点至 1.5%，为年内第三次加息，收紧步伐创 1989 年泡沫经济时期以来最快；行长植田和男暗示，包括下次会议在内的每次会议都可能评估是否调整利率。

rss · 华尔街见闻 · 12月18日 23:20

**「背景」** 日本央行此前年内已两次加息，但日元仍徘徊在四十年低点附近，输入性通胀压力持续，促使央行加快收紧。

**标签**: `#日本央行加息`, `#美联储政策`, `#美股市场`, `#监管执法`, `#大宗商品`

---

<a id="item-finance-news-5"></a>
### [美国 CBO 上调增长与通胀预期，预计明年二季度加息至 4.5%](https://wallstreetcn.com/articles/3788471) ⭐️ 8.0/10

美国国会预算办公室（CBO）12 月 18 日发布最新经济预测，预计有效联邦基金利率将在明年二季度升至 4.5%，较 2 月预测高出约 1 个百分点；同时预计今年四季度 PCE 通胀同比涨幅达 3.7%，高于此前预测的 2.7%。

rss · 华尔街见闻 · 12月18日 23:03

**「背景」** 今年 2 月 CBO 还预计美联储将在 2026 年降息，但此后伊朗战争推高油价、关税及 AI 基建需求加剧物价压力，美联储年内已两次加息，政策路径由此逆转。

**「影响」** 10 年期美债收益率预计明年维持在 5%附近、2029 年底仍达 4.7%，意味着美国企业和家庭将在更长时间内面临较高融资成本。

**标签**: `#美国经济`, `#CBO预测`, `#美联储`, `#通胀`, `#利率`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [鲍尔丁首夺英国平地赛马练马师冠军](https://www.theguardian.com/sport/2026/dec/18/andrew-balding-trainer-horse-racing-interview) ⭐️ 8.0/10

安德鲁·鲍尔丁上周确认首次赢得英国平地赛马练马师冠军，从艾丹·奥布莱恩手中接过这一头衔。奥布莱恩在 12 月 9 日肯普顿赛马场取得双冠后承认败局，鲍尔丁以近 950 万英镑的创纪录奖金收入取得不可逾越的领先优势。这一胜利使金斯克莱尔马房在三个不同世纪都成为冠军。

rss · The Guardian Sport · 12月18日 13:54

**「背景」** 金斯克莱尔公园马房有着悠久的赛马训练历史，安德鲁·鲍尔丁于 2003 年 1 月成为该马房的持牌练马师。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kingsclere.com/">Kingsclere - Park House Stables</a></li>

</ul>
</details>

**标签**: `#horse racing`, `#Andrew Balding`, `#Flat trainers&\#x27; championship`, `#Kingsclere stables`, `#Aidan O&\#x27;Brien`

---

<a id="item-culture-news-2"></a>
### [Netflix 确认不转授世界杯转播权](https://www.theguardian.com/football/2026/dec/18/netflix-fifa-world-cup-paywall-sublicense-tv-rights) ⭐️ 8.0/10

Netflix 确认不会将 2030 年和 2034 年世界杯的美国转播权转授给免费电视广播公司，尽管美国政界人士呼吁其这样做。FIFA 于 12 月 17 日（周四）宣布，Netflix 以约 37 亿美元获得这两届赛事在美国的独家英语和西班牙语转播权，加上此前已获得的 2027 年和 2031 年女足世界杯美国转播权及 2030 年男足世界杯西班牙转播权。Netflix 表示比赛将在公园和酒吧免费播出，但包括 Mamdani 在内的政界人士批评该转播权交易。

rss · The Guardian Sport · 12月18日 14:48

**「背景信息」** Netflix 于 2026 年 12 月 11 日获得 2030 年和 2034 年世界杯在美国的独家英语和西班牙语转播权，交易价值约 37 亿美元；此前已拥有 2027 年和 2031 年女足世界杯在美国的转播权以及 2030 年男足世界杯在西班牙的转播权。

**「对免费电视观众的影响」** Netflix 确认不会将 2030 年和 2034 年世界杯的美国转播权再授权给免费电视网，这意味着未订阅 Netflix 的观众将无法在家中通过传统电视观看比赛。Netflix 表示将在公园和酒吧提供免费放映，但这无法替代免费电视的覆盖范围，可能加剧低收入家庭和农村地区观众获取赛事的难度。有分析指出，免费电视不仅关乎可及性，也关乎让观众发现运动的机会，而付费墙可能限制这种发现。这一决定也延续了围绕付费墙的政治争议，纽约市长 Mamdani 等政界人士此前已批评该协议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theriseofwomensfootball.com/womens-football-broadcasting-paywall">Women’s Football Broadcasting : Is the Paywall Hurting the...</a></li>

</ul>
</details>

**标签**: `#Netflix`, `#FIFA World Cup`, `#sports media rights`, `#paywall`, `#US broadcasting`

---

<a id="item-culture-news-3"></a>
### [《米诺陶》获评 2026 年美国最佳电影](https://www.theguardian.com/film/2026/dec/18/best-movies-of-2026-in-the-us-no-1-minotaur) ⭐️ 7.0/10

《卫报》将安德烈·兹维亚金采夫执导的《米诺陶》评为 2026 年在美国上映影片中的第一名，该片于 12 月 18 日登顶《卫报》2026 年美国佳片榜单。影片讲述一对俄罗斯外省白领夫妇将战争的暴力与背信弃义吸收进自身生活的故事，影评人彼得·布拉德肖称其为对“特别军事行动”的即时诊断或事后剖析。

rss · The Guardian Culture · 12月18日 12:00

**「背景」** 俄乌战争已进入第五年，据《卫报》报道，俄方阵亡人数约 46 万，这场“秘密的大规模灾难”对国家精神的影响可能需数十年才能被正视。《米诺陶》被描述为对夏布罗尔 1969 年黑色电影《不忠的女人》的主题变奏，并带有果戈理《死魂灵》及弥诺陶洛斯献祭的痕迹。

**标签**: `#film`, `#Andrey Zvyagintsev`, `#Russia-Ukraine war`, `#drama`, `#best-of list`

---

<a id="item-culture-news-4"></a>
### [《寡妇湾》获《卫报》年度剧集榜第二名](https://www.theguardian.com/tv-and-radio/2026/dec/18/the-50-best-tv-shows-of-2026-no-2-widows-bay) ⭐️ 7.0/10

《寡妇湾》（Widow&\#x27;s Bay）被《卫报》评为 2026 年度最佳电视节目第二名，该榜单于 12 月 18 日发布。这部 Apple TV+恐怖喜剧获 14 项艾美奖，评论称其既呈现了年度最吓人的电视时刻，也贡献了最搞笑的片段，演员表现同样出色。故事设定在北大西洋一座孤岛，地震断电后超自然威胁逼近，镇长却更在意媒体曝光。

rss · The Guardian Culture · 12月18日 10:00

**「播出与续订背景」** 《寡妇湾》第一季共 10 集，于 2026 年 4 月 29 日在 Apple TV+首播，并于 2026 年 6 月宣布续订第二季。该剧由马修·瑞斯主演并担任执行制片人，演员阵容还包括凯特·奥弗林、斯蒂芬·鲁特等。

**「影响」** 对 Apple TV+而言，14 项艾美奖和《卫报》年度第二的排名使《寡妇湾》成为平台原创内容阵容中的核心作品，为平台在恐怖喜剧类型上提供了口碑支撑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Widow&#x27;s_Bay">Widow&#x27;s Bay - Wikipedia</a></li>
<li><a href="https://www.apple.com/tv-pr/news/2025/12/apple-tv-unveils-a-first-look-at-widows-bay-new-series-starring-and-executive-produced-by-emmy-award-winner-matthew-rhys/">Apple TV unveils a first look at “Widow’s Bay”</a></li>

</ul>
</details>

**标签**: `#TV`, `#Widow&\#x27;s Bay`, `#Apple TV+`, `#Emmys`, `#horror-comedy`

---
{% endraw %}
