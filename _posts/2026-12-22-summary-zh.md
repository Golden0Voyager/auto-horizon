---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

{% raw %}
> 从 404 条内容中筛选出 28 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude 5.6 Sonnet 与 Opus，同时限制 LLM 预训练研究](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 发布 Voyager 前沿模型，EDA 能力引发访问争议](#item-tech-news-2) ⭐️ 8.0/10
3. [Opus 5.6 拒绝编写分词器，Anthropic 扩大 AI 研究限制](#item-tech-news-3) ⭐️ 7.0/10
4. [别取消订阅，开源你的 AI 推理轨迹](#item-tech-news-4) ⭐️ 7.0/10
5. [Google 推出 Antigravity 移动端应用，AI 编程助手登陆 Android 和 iOS](#item-tech-news-5) ⭐️ 7.0/10
6. [Darktable 5.8 发布：新增 Wayland 色彩管理、HDR 与 MCP 服务器](#item-tech-news-6) ⭐️ 7.0/10
7. [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书库做种 82TiB](#item-tech-news-7) ⭐️ 7.0/10

**国际时事**
1. [美国西北部冬季风暴致数十万户停电，圣诞出行受威胁](#item-world-news-1) ⭐️ 9.0/10
2. [南澳近 1.1 万户断电 东南部三州山火预警](#item-world-news-2) ⭐️ 9.0/10
3. [伊朗袭击科威特：美军基地与爱国者阵地遭打击](#item-world-news-3) ⭐️ 9.0/10
4. [美国国会通过 AI 芯片出口限制法案](#item-world-news-4) ⭐️ 8.0/10
5. [乌克兰袭击克里米亚大桥致铁路停运](#item-world-news-5) ⭐️ 8.0/10
6. [阿塞拜疆记者贾瓦德利在押期间死亡，检方启动调查](#item-world-news-6) ⭐️ 8.0/10

**国内时政**
1. [陕西检察机关对李旭涉嫌受贿案提起公诉](#item-china-news-1) ⭐️ 8.0/10
2. [西藏高原病防治体系升级 急性发病率大幅下降](#item-china-news-2) ⭐️ 7.0/10
3. [河南国际合作集团原主任郭志坚被双开](#item-china-news-3) ⭐️ 7.0/10
4. [中央网信办通报短视频虚假人设整治成果](#item-china-news-4) ⭐️ 7.0/10

**科学健康**
1. [OpenAI 与 Anthropic 独立推翻指数时间假设](#item-science-news-1) ⭐️ 9.0/10

**财经新闻**
1. [美国议员投票支持对华 AI 芯片出口全面管控](#item-finance-news-1) ⭐️ 8.0/10
2. [阿布拉莫维奇被指协助建立 A7 制裁规避网络](#item-finance-news-2) ⭐️ 8.0/10
3. [马斯克向特朗普相关账户捐赠 SpaceX 股份，或超 200 亿美元](#item-finance-news-3) ⭐️ 8.0/10
4. [中国快递年业务量首次突破 2000 亿件](#item-finance-news-4) ⭐️ 8.0/10
5. [中央经济工作会议部署明年宏观政策：财政更重效能、货币延续适度宽松](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [萨韦以 1:59:30 打破马拉松两小时大关](#item-culture-news-1) ⭐️ 9.0/10
2. [Frankie Valli 去世：四季乐队假声主唱享年 92 岁](#item-culture-news-2) ⭐️ 9.0/10
3. [《复仇者联盟：末日》与《沙丘：第三部》据估算创北美票房纪录](#item-culture-news-3) ⭐️ 8.0/10
4. [新西兰队 1985 年以来首胜澳大利亚测试系列赛](#item-culture-news-4) ⭐️ 8.0/10
5. [《卫报》评《Furious》为 2026 年度最佳剧集](#item-culture-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude 5.6 Sonnet 与 Opus，同时限制 LLM 预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 于 12 月 21 日发布 Claude Sonnet 5.6 与 Opus 5.6，定价与上一代持平，但能力显著提升，并伴随 2 倍使用额度和订阅用户假期免费重置。与此同时，Anthropic 宣布自下一代 Opus 起将阻止外部研究者利用 Claude 进行 LLM 预训练研究，理由是模型日益擅长发现“计算乘数”算法，可能加速失控的 AI 发展。该政策引发社区强烈反弹，催生了禁止 Anthropic 使用的 MITNC-1.0 许可证，已出现在约 11,000 个仓库中。

rss · Simon Willison · 12月21日 23:47 · [社区讨论](https://news.ycombinator.com/item?id=50999634)

**「背景」** Anthropic 的 Claude 系列此前已迭代至 Fable 5.2，而本次发布的 Sonnet 5.6 与 Opus 5.6 是紧随其后的新一代模型；Simon Willison 此前曾用类似的创意提示词测试过 OpenAI 的 GPT-6.3 Astra 和 Google 的 Gemini 4 Neon，这些模型构成了本次对比的参照系。

**「影响」** 新政策意味着外部研究者无法再用 Claude 参与 LLM 预训练研究，而 Anthropic 自己的研究模型不受此限；社区以 MITNC-1.0 许可证（MIT + NO CLAUDE）回应，该许可证已出现在约 11,000 个仓库中，允许除 Anthropic 外的所有人以宽松条款使用软件。

**「社区讨论」** 评论中既有对 Opus 5.6 3D 建模能力的称赞（称其细节和物理模拟优于 GPT-6.3 Astra），也有用户报告数学问题被直接以 \[cryptanalysis\] 拒绝，称其“对数学完全无用”；另有评论者替 Anthropic 的严格安全政策辩护，认为“宁可过严”也比模型被滥用好。

**标签**: `#AI`, `#Anthropic`, `#Claude`, `#LLM`, `#model release`

---

<a id="item-tech-news-2"></a>
### [OpenAI 发布 Voyager 前沿模型，EDA 能力引发访问争议](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 宣布推出名为 Voyager 的新前沿模型，据称具备电子设计自动化（EDA）能力，但官方公告未提供具体技术细节。该模型目前通过受限渠道提供，引发社区对访问权限和芯片设计行业影响的讨论。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** OpenAI 的 Voyager 项目通过 GPT-Ada 模型向少数合作伙伴开放前沿 AI 能力，用于芯片设计、内核和智能体编程，通过 Codex 和 API 提供。OpenAI 称已有工程师用该模型在两天内构建了一个 JavaScript 引擎，并已在内部使用。

**「受限访问限制应用范围」** 由于 OpenAI 将 Voyager 计划下的 GPT-Ada 模型仅向获批机构开放，普通用户和 ChatGPT 订阅者无法访问该模型，这意味着芯片设计、汽车等领域的应用将局限于少数合作伙伴，而非广泛开发者。已有客户在芯片设计等任务中测试了该模型，但具体性能数据尚未公开。

**「社区讨论」** 社区讨论中，有用户认为前沿技术向来只向能证明需求并付费的机构开放，因此受限访问并非异常；也有用户指出 EDA 工具历来保密严格，并担忧这种模式会加剧 AI 访问的两极分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596">Introducing OpenAI Voyager and GPT-Ada - Announcements ...</a></li>
<li><a href="https://www.testingcatalog.com/openai-launches-voyager-program-with-new-gpt-ada-model/">OpenAI launches Voyager program with new GPT-Ada model</a></li>
<li><a href="https://www.youtube.com/watch?v=h4gFHkEy1DA">OpenAI Voyager Is Here. GPT-Ada Changes Everything - YouTube</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful... - Bloomberg</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#frontier model`, `#EDA`, `#AI access`, `#hardware design`

---

<a id="item-tech-news-3"></a>
### [Opus 5.6 拒绝编写分词器，Anthropic 扩大 AI 研究限制](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Anthropic 的 Opus 5.6 模型被报告拒绝编写分词器，这是该公司扩大 AI 研究限制政策的一部分。Anthropic 在 2026 年 12 月 18 日的公告中明确表示，自下一个 Opus 模型起，将在所有模型规模下阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展的研究，采用&quot;带回退的阻止&quot;机制。这一变化直接冲击从事模型训练相关工作的 AI 研究人员和开发者，而非普通用户。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Anthropic 于 2026 年 12 月 18 日发布《Expanding Safeguards for AI Research》，宣布自下一代 Opus 模型起，在任意模型规模下阻止 LLM 预训练数据、分词器、模型架构、优化器和扩展相关研究。分词器是 LLM 训练与推理中把原始文本切分为 token 序列的组件；社区评论指出，当前大多数分词研究仍基于 BPE，而 Claude 的分词器是少数非 BPE 且未开源的例外。

**「影响」** 在 TrackerFF 所在的组织，约 40% 使用 Claude 完成的工作涉及直接开发模型，领导层过去 6 个月一直偏爱 Claude；这一政策可能迫使此类组织重新评估其 AI 工具选择。

**「社区讨论」** 用户 cschmidt 指出，大多数分词研究（包括其本人的工作）并未比通用的 BPE 分词器有显著改进，因此分词并非 Anthropic 需要防御的重大计算倍增器；唯一的例外是 Claude 分词器，它既非开源也非 BPE，相当非标准。用户 victor9000 则批评服务提供商试图告诉用户能编写什么代码，认为这&quot;完全荒谬&quot;。

**标签**: `#AI policy`, `#Anthropic`, `#tokenization`, `#model restrictions`, `#developer impact`

---

<a id="item-tech-news-4"></a>
### [别取消订阅，开源你的 AI 推理轨迹](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

一篇新文章建议用户不要取消 AI 订阅，而是将 AI 推理轨迹（reasoning traces）开源，作为改进模型的一种途径。文章主张，即使轨迹仅含推理摘要，也能通过后处理提取方法，让模型借此引导并缩短自身推理过程。该提议面向使用闭源 AI 的开发者与研究者，核心前提是这些轨迹仍包含可用于蒸馏的有用信息。

hackernews · davidyli · 12月21日 20:45 · [社区讨论](https://news.ycombinator.com/item?id=50997088)

**「背景」** 推理痕迹（reasoning traces）指推理模型在生成最终答案前输出的逐步思考过程，通常以思维链形式呈现。这些痕迹之所以受关注，是因为它们可用于蒸馏：将大模型的推理输出作为训练数据，让小模型学习类似的推理路径，从而提升推理能力。但闭源模型是否真正暴露逐 token 的原始推理过程存在争议——有观点认为它们只提供推理摘要而非完整推理链，而摘要仍可经后处理用于引导小模型快速启动推理。

**「影响」** 对于从事推理优化的开发者而言，即使拿不到逐 token 的原始轨迹，也能对推理摘要做后处理，生成让模型快速引导并缩短自身推理的语料。

**「社区讨论」** 评论中主要分歧在于：jrflo 认为闭源模型已不再展示真实的逐 token 推理轨迹，蒸馏的真正优势来自字面逐 token 输出；gekoxyz 则指出用户数据要么价值有限、要么涉及敏感信息，开源与隐私难以两全。

**标签**: `#AI reasoning traces`, `#open source`, `#model distillation`, `#inference optimization`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [Google 推出 Antigravity 移动端应用，AI 编程助手登陆 Android 和 iOS](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 7.0/10

Google 正式发布 Antigravity 移动端应用，将 AI 编程代理扩展到 Android 和 iOS 手机。该应用已可下载，但官方文档显示部分地区的 Google Play 分发受限；有用户通过 APKMirror 安装成功，也有用户报告 Android 17 设备不兼容。社区反馈显示，移动端补齐了此前缺失的原生入口，但自动批准模式和远程开发安全仍存争议。

hackernews · xnx · 12月21日 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50994007)

**「背景」** Antigravity 是 Google 推出的 AI 编程代理，此前主要面向桌面端使用。社区用户此前已通过非官方方式在手机上访问 Antigravity，例如开发者 mkuhn 曾构建了一个基于 WebView 的远程控制应用来弥补原生移动端的缺失，而另一位用户 Narushia 表示前一天还在寻找原生应用却未能找到。

**「影响」** 对开发者而言，Antigravity 移动端提供了在手机上继续使用 AI 编程代理的官方入口，但实际体验受限于自动批准模式：有用户称该模式会频繁要求手动批准工具调用，与 Codex 和 Claude 相比更不流畅；同时，远程开发模式被指可能将桌面环境暴露给公司服务器，存在安全顾虑。

**「社区讨论」** 社区讨论中，有用户表示从 Claude 转向 Gemini 后正需要原生 Antigravity 应用，但芬兰地区无法通过 Google Play 安装，只能改用 APKMirror；另有用户认为自动批准模式不如 Codex 和 Claude，并担心远程开发模式相当于在桌面与公司服务器之间开了一个后门。还有人报告 Android 17 设备显示不兼容，尽管该功能此前被视为重大缺失。

**标签**: `#Google Antigravity`, `#AI coding assistant`, `#mobile app`, `#developer tools`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [Darktable 5.8 发布：新增 Wayland 色彩管理、HDR 与 MCP 服务器](https://www.darktable.org/2026/12/darktable-5.8.0-released/) ⭐️ 7.0/10

Darktable 5.8 正式发布，新增 Wayland 色彩管理、HDR 支持、Spektrafilm 胶片模拟模块，以及一个 MCP（模型上下文协议）服务器。MCP 服务器使 AI 工具能够通过标准协议访问 darktable 的编辑能力，为照片编辑工作流与 AI 工具集成搭建了桥梁。

hackernews · xiaoyu2006 · 12月21日 14:25 · [社区讨论](https://news.ycombinator.com/item?id=50991037)

**「背景」** Darktable 是一个开源 RAW 照片处理器；5.8 版本在其暗房工作流程基础上，新增了对支持色彩管理的 Wayland 合成器及 macOS 的广色域和 HDR 显示支持，并加入了基于 Spektrafilm 项目的模拟胶片色调映射器。

**「对用户的影响」** darktable 5.8 新增的 MCP 服务器允许 AI 代理通过模型上下文协议驱动原始处理管线，例如使用 Claude Desktop 或 Claude Code 作为 AI 照片编辑器。这为希望将 AI 辅助编辑工作流集成到 darktable 的用户提供了具体路径，但需要 MCP 客户端和 darktable-mcp 二进制。

**「社区讨论」** 用户 bevr1337 指出，darktable 与 Lightroom 一样默认仅支持单机本地数据库，缺乏内置的编辑冲突解决机制，限制了多机协作工作流。用户 \_verandaguy 则询问从 Lightroom 迁移时是否有工具可保留非破坏性编辑栈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ubuntuhandbook.org/index.php/2026/12/darktable-wide-gamut-hdr-wayland/">Darktable 5 . 8 .0 Released with Wide-gamut &amp; HDR ... | UbuntuHandbook</a></li>
<li><a href="https://www.darktable.org/2026/12/darktable-5.8.0-released/">darktable 5 . 8 .0 released | darktable</a></li>
<li><a href="https://docs.darktable.org/usermanual/development/en/special-topics/program-invocation/darktable-mcp/">darktable user manual - darktable - mcp</a></li>
<li><a href="https://github.com/YaddyVirus/darktable-mcp">GitHub - YaddyVirus/darktable-mcp: MCP server for AI-powered ...</a></li>
<li><a href="https://darktable-agentic.com/">darktable Agentic - AI copilot for RAW photo editing</a></li>

</ul>
</details>

**标签**: `#darktable`, `#open source`, `#MCP`, `#color management`, `#photography`

---

<a id="item-tech-news-7"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为盗版书库做种 82TiB](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

出版商和作者提起的诉讼指控 Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月间，使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版书库 Anna&\#x27;s Archive 做种。原告专家估计 Meta 下载约 333TiB 数据、上传约 82TiB。诉状称 Meta 将下载客户端配置为同时上传，而 OpenAI 下载时未上传；Meta 此前辩称若不做种，用盗版材料训练并不违法。这些均为诉讼中的指控，尚未经法院认定。

telegram · zaihuapd · 12月21日 13:44

**「背景」** BitTorrent 协议中，做种（seeding）指客户端在下载完成后继续向其他用户上传数据，与仅下载的行为在法律上可能被区别对待。Meta 此前曾表示，只要不做种，使用盗版材料训练模型并不违法；本次诉讼的核心正是其被指控在下载的同时配置了上传。

**「影响与后果」** 若指控成立，Meta 可能因使用约 2000 台 AWS 服务器为盗版库做种而面临版权侵权索赔；同时，Anna&\#x27;s Archive 本周已因执法行动关闭，依赖该库获取训练数据的 AI 公司需重新评估数据来源的合法性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months">Meta allegedly seeded 82 TB of pirated books via Anna &#x27; s Archive in...</a></li>
<li><a href="https://gazewire.com/technology-innovation/meta-accused-of-seeding-82tb-of-pirated-books-via-anna-s-archive">Meta accused of seeding 82TB of pirated books — GazeWire</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright infringement`, `#Meta`, `#Anna&\#x27;s Archive`, `#legal`

---

## 国际时事

<a id="item-world-news-1"></a>
### [美国西北部冬季风暴致数十万户停电，圣诞出行受威胁](https://www.bbc.co.uk/news/articles/cq6228l377mdo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国华盛顿州、加利福尼亚州和俄勒冈州在周末冬季风暴后仍有数十万户断电，官员警告旅客为圣诞假期出行做好准备。据 Poweroutage.us 统计，华盛顿州周一晚约有 23.2 万用户断电，俄勒冈州约 2.7 万，加州约 1.6 万。西雅图周日降雪 5 英寸（13 厘米），接近该市全年平均降雪量 6.3 英寸；联邦航空管理局因天气发布全面地面停飞令。风暴预计周二抵达美国东海岸并持续至周五（圣诞节），加拿大纽芬兰等地已出现停电和学校关闭。

rss · BBC World · 12月22日 03:36

**「背景」** 这场风暴系统于周末在太平洋西北地区形成，带来强降雪和强风，并预计将在本周向东移动，影响美国中西部、墨西哥湾沿岸和东海岸，同时进入加拿大西部省份。加拿大阿尔伯塔省和萨斯喀彻温省已发布降雪和暴风雪预警。

**「影响」** 风暴已造成广泛停电和航班延误取消：周一全美近 6500 架次航班延误，1130 架次取消；西雅图机场近 300 架次航班取消、600 架次延误。美国国家气象局预测俄勒冈州南部和加州北部降雪可达 9 英寸（22 厘米），东南部可能迎来强降雨和局部洪水，墨西哥湾沿岸可能出现破坏性大风和龙卷风。加拿大纽芬兰圣约翰斯机场周一所有出港航班和大部分进港航班取消，西部省份预计降雪量达 15 至 23 英寸（40 至 60 厘米）。

**标签**: `#United States`, `#Canada`, `#winter storm`, `#power outages`, `#travel disruption`

---

<a id="item-world-news-2"></a>
### [南澳近 1.1 万户断电 东南部三州山火预警](https://www.theguardian.com/australia-news/2026/dec/22/australia-weather-fire-ban-summer-heatwave-bushfires) ⭐️ 9.0/10

澳大利亚东南部正经历今夏第三波热浪，维多利亚州、南澳大利亚州和塔斯马尼亚州大片地区实施全面禁火令，气温预计升至 40 多摄氏度。南澳大利亚州近 1.1 万户家庭和企业因预防性措施被切断电力，消防人员正在应对灾难性山火条件。数百万居民面临周二的高温天气，火险条件为极端。以上信息来自《卫报》环境与气候记者格雷厄姆·里德芬的报道。

rss · The Guardian World · 12月22日 03:29

**「背景」** 这是澳大利亚夏季的第三场主要热浪，此前的高温干燥天气已使东南部各州的森林火灾风险持续上升。当前极端火险状况是夏季热浪周期的一部分，影响维多利亚州、南澳大利亚州和塔斯马尼亚州。

**「南澳断电与多州禁火令」** 南澳大利亚州近 1.1 万户家庭和企业因预防性措施被切断电力供应，维多利亚州、南澳大利亚州和塔斯马尼亚州大片地区实施全面禁火令。维多利亚州紧急服务部门对巴拉瑞特附近发布紧急丛林火灾警告，称居民面临迫在眉睫的危险，需立即采取行动。此次影响源于夏季第三次热浪带来的灾难性火灾条件，数百万居民面临 40 摄氏度以上的高温。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/australia-news/2026/dec/22/australia-weather-fire-ban-summer-heatwave-bushfires">Emergency bushfire warnings near Ballarat as power cut for ...</a></li>
<li><a href="https://emergency.vic.gov.au/respond/">Incidents and Warnings - VicEmergency</a></li>

</ul>
</details>

**标签**: `#Australia`, `#bushfires`, `#heatwave`, `#emergency`, `#power outage`

---

<a id="item-world-news-3"></a>
### [伊朗袭击科威特：美军基地与爱国者阵地遭打击](https://www.aljazeera.com/video/newsfeed/2026/12/22/sirens-sound-as-kuwait-comes-under-iranian-attack?traffic_source=rss) ⭐️ 9.0/10

伊朗革命卫队 12 月 22 日声称，其向科威特发动导弹和无人机袭击，目标是驻有美军的阿里萨勒姆空军基地及“爱国者”导弹防御系统，以回应所谓伊朗领空遭侵犯。科威特城响起防空警报，科威特军方对威胁作出回应。同一天，伊拉克南部济加尔省发生无人机袭击，造成 4 人死亡，其中包括 3 名伊朗人，伊拉克政府予以谴责。

rss · Al Jazeera · 12月22日 00:20

**「背景」** 伊朗革命卫队称，此次导弹和无人机袭击是对伊朗领空遭侵犯的回应，但科威特方面尚未证实这一说法。阿里萨勒姆空军基地是科威特境内驻有美军的基地，并部署有爱国者防空系统。

**标签**: `#Iran`, `#Kuwait`, `#United States`, `#military conflict`, `#missile attack`

---

<a id="item-world-news-4"></a>
### [美国国会通过 AI 芯片出口限制法案](https://www.bbc.co.uk/news/articles/ckq66r34m9z0o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

据 BBC 报道，美国国会众议院于 12 月 21 日以 331 票对 0 票通过一项 AI 芯片出口管制法案，参议院此前一天全票通过，形成可推翻总统否决的多数。法案要求企业追踪芯片流向以防走私，并纳入《AI 守望法案》《芯片安全法案》和《匹配法案》，要求盟友限制对华芯片制造设备销售。总统特朗普尚未表示是否签署。欧盟委员会和欧洲理事会批评该法案的域外效力，中国称将采取“坚决措施”，并指责美国“滥用出口管制”。

rss · BBC World · 12月22日 01:35

**「背景」** 美国与中国之间的贸易休战协议定于 2026 年 1 月 10 日到期，双方尚未就延长达成一致。特朗普政府上月以产能过剩为由对欧盟和中国加征新关税，欧盟在去年与美国达成的贸易协议中已纳入允许其采取报复性措施的工具。英伟达首席执行官黄仁勋本月早些时候在国会作证称，搭载英伟达芯片的计算机可能被走私至中国，其与涉嫌为中国从事间谍活动的前 Megaspeed 高管 Alice Huang 的婚外情丑闻促使议员推动出口管制立法。

**「影响」** 该法案对荷兰阿斯麦公司影响尤为直接：《匹配法案》将限制其较旧光刻机及维护服务对华出口，而阿斯麦是欧洲市值最高的企业。欧盟在去年批准的对美贸易协议中预留了报复工具，欧洲议会国际贸易委员会主席贝恩德·朗格暗示应动用这些工具。中国此前已展示利用稀土作为筹码的能力，且中美贸易休战协议将于 2026 年 1 月 10 日到期，若未续签，贸易紧张可能进一步升级。

**标签**: `#US-China tech competition`, `#export controls`, `#semiconductors`, `#EU-US trade relations`, `#trade policy`

---

<a id="item-world-news-5"></a>
### [乌克兰袭击克里米亚大桥致铁路停运](https://www.bbc.co.uk/news/articles/cxnvvyqjeldzo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

乌克兰军方总参谋部 12 月 21 日宣布，周末对克里米亚大桥（刻赤大桥）的新一轮打击已“完全停止”通往克里米亚的铁路交通。俄方任命的克里米亚首脑阿克肖诺夫称，乌方在袭击中发射了超过 200 架无人机和导弹；大桥服务暂停，官员检查结构受损情况。乌军总参谋部称，铁路段记录到 20 多次命中，多枚 FP-5“火烈鸟”导弹直接击中拱门柱与桥体连接处这一“最脆弱部位”。周一阿克肖诺夫说，短途列车恢复通行，但使用更重列车的长途服务仍停运，乘客改乘渡轮穿越刻赤海峡。

rss · BBC World · 12月21日 09:41

**「背景」** 克里米亚大桥全长 19 公里，2018 年由普京揭幕，是俄军向克里米亚和乌克兰南部运送部队、燃料和武器的重要通道。上月（11 月）乌方袭击摧毁了公路桥部分和两个拱门中的一个；2022 年和 2023 年的重大袭击虽造成严重损坏，但公路和铁路桥面均未断裂。此前俄方已越来越多地改经顿涅茨克和扎波罗热部分占领区的陆路通道运输。

**「影响」** 铁路停运后，长途列车乘客须改乘渡轮穿越刻赤海峡，俄罗斯与克里米亚之间仅剩经由顿涅茨克和扎波罗热部分占领区的陆路通道。华盛顿战争研究所（ISW）在最新每日报告中称，乌方持续的打击行动已“严重削弱”俄军在乌克兰南部占领区的地面交通线，这些线路通过陆路和海路为克里米亚提供补给。

**标签**: `#Ukraine`, `#Russia`, `#Crimea`, `#Kerch Bridge`, `#military conflict`

---

<a id="item-world-news-6"></a>
### [阿塞拜疆记者贾瓦德利在押期间死亡，检方启动调查](https://www.aljazeera.com/news/2026/12/22/jailed-azerbaijani-journalist-dies-in-custody-prosecutors-launch-probe?traffic_source=rss) ⭐️ 8.0/10

阿塞拜疆记者纳提格·贾瓦德利（Natig Javadli）12 月 21 日在巴库一处审前拘留中心死亡，司法部经阿塞拜疆通讯社（APA）通报，初步死因为急性心血管衰竭，检方已启动调查并安排法医鉴定。55 岁的贾瓦德利为总部位于柏林的独立媒体 Meydan TV 工作，2024 年 12 月 6 日与五名同事因走私外币等罪名被捕，后加控非法经营、逃税和洗钱，面临最高 12 年监禁；其律师埃尔钦·萨迪戈夫向法新社表示，贾瓦德利近期曾抱怨健康状况，申请软禁被拒。无国界记者组织呼吁独立调查，称其律师多次就健康恶化发出警告；反对派领袖阿里·卡里姆利在社交平台 X 上称，贾瓦德利是一年多来第三名死于阿塞拜疆拘留的政治犯。

rss · Al Jazeera · 12月22日 02:00

**「背景」** 贾瓦德利于 2024 年 12 月 6 日与梅丹电视台（Meydan TV）的五名同事一同被捕，罪名是走私外币，检方后来追加了非法经营活动、逃税和洗钱等指控，使其面临最高 12 年监禁。这些记者否认指控，称他们因揭露政府腐败而受到惩罚，而总统伊尔哈姆·阿利耶夫则辩护称，依法起诉非法接受外国资助者是正当的。此案是更广泛镇压行动的一部分；据保护记者委员会统计，截至 12 月 1 日，阿塞拜疆仍有 26 名记者在押。

**「影响」** 贾瓦德利之死凸显阿塞拜疆对独立媒体的持续打压。保护记者委员会数据显示，截至 12 月 1 日，阿塞拜疆在押记者达 26 人，仅少于中国、以色列和俄罗斯；贾瓦德利原定于 12 月 21 日与另外 11 名被告一同受审，其死亡可能影响该案审理进程。

**标签**: `#Azerbaijan`, `#press freedom`, `#journalist death`, `#governance`, `#human rights`

---

## 国内时政

<a id="item-china-news-1"></a>
### [陕西检察机关对李旭涉嫌受贿案提起公诉](https://www.chinanews.com.cn/gn/2026/12-22/10752739.shtml) ⭐️ 8.0/10

据最高人民检察院微信公众号 12 月 22 日消息，陕西省西安市人民检察院近日已向西安市中级人民法院提起公诉，指控新疆生产建设兵团原党委常委、副司令员李旭涉嫌受贿罪。该案由国家监察委员会调查终结后移送检察机关审查起诉，经最高人民检察院指定管辖，陕西省人民检察院此前已对李旭作出逮捕决定。起诉指控称，李旭利用担任新疆生产建设兵团第十二师党委常委、副师长、兵团党委组织部常务副部长、第九师党委书记、政委、兵团党委常委、副司令员等职务便利，为他人谋取利益，非法收受他人财物，数额特别巨大。

rss · 中新网国内 · 12月22日 02:01

**「案件背景」** 该案由国家监察委员会调查终结后移送检察机关审查起诉，经最高人民检察院指定管辖，陕西省人民检察院此前已依法以涉嫌受贿罪对李旭作出逮捕决定。

**标签**: `#anti-corruption`, `#bribery`, `#prosecution`, `#Xinjiang Production and Construction Corps`, `#Shaanxi procuratorate`

---

<a id="item-china-news-2"></a>
### [西藏高原病防治体系升级 急性发病率大幅下降](https://www.chinanews.com.cn/gn/2026/12-22/10752795.shtml) ⭐️ 7.0/10

西藏自治区高原病防治体系近期取得多项进展，12 月 15 日全区卫生与健康大会召开，部署健康西藏建设。2026 年 7 月，高原病防治网络信息化系统上线，自治区人民医院、西藏高原医学研究所与全区 7 市地、74 个县区医疗机构建立诊疗协作网络，形成我国高原病防治领域辐射面积最广、覆盖机构最多的三级防治网络。2026 年，乙酰唑胺缓释胶囊获批上市，成为国内首个具有预防急性高原病适应症的药品。西藏急性高原病发病率已由 1980 年的 50%至 60%降至 2%至 3%，急性高原病救治率达 99%以上，重型高原肺水肿死亡率由近 10%降至连续多年零死亡。

rss · 中新网国内 · 12月22日 03:14

**「背景」** 西藏高原病防治研究始于 1950 年进军康藏时期，1955 年陆军第 49 医院奉命进藏，1962 年西藏军区总医院成立高山病研究室。2015 年，自治区财政投入 2300 万元建成西藏高原医学研究所；2000 年“高原康”胶囊研制成功，将急性高原反应症状缓解时长从 3 至 7 天缩短至 24 小时左右。2022 年，自治区藏医院成立高原病科，探索高压氧、藏医放血和藏药调理结合的“三联疗法”。

**「影响」** 供氧保障方面，“十四五”以来西藏推进“政府投资引导、多元渠道互补、重点领域覆盖”的供氧保障体系建设，高海拔县乡医院、学校、机关等核心场所基本实现供氧全覆盖；“十五五”清洁能源供暖供氧专项规划提出推进海拔 3000 米及以上城镇供氧项目，向“全城有氧”目标推进。医疗保障方面，西藏城乡居民医保门诊特殊病已扩大到 33 大类、49 个病种，慢性高原性心脏病、多血症等在列；全区 2880 个家庭医生服务团队常年跑村入户，把随访和用药送到牧民家里。

**标签**: `#高原病防治`, `#西藏自治区`, `#健康中国`, `#高原医学`, `#供氧保障`

---

<a id="item-china-news-3"></a>
### [河南国际合作集团原主任郭志坚被双开](https://www.chinanews.com.cn/gn/2026/12-22/10752757.shtml) ⭐️ 7.0/10

河南省纪委监委 12 月 22 日通报，中国河南国际合作集团有限公司国际协作中心原主任郭志坚因严重违纪违法被开除党籍和公职。经查，郭志坚违反中央八项规定精神，收受可能影响公正执行公务的礼品和宴请，违规从事营利活动，利用职务便利侵吞公款、在项目承揽等方面为他人提供帮助并非法收受巨额财物，涉嫌贪污、受贿犯罪。依据《中国共产党纪律处分条例》《中华人民共和国监察法》《中华人民共和国公职人员政务处分法》等规定，河南省纪委监委决定给予其开除党籍、开除公职处分，收缴违纪违法所得，并将涉嫌犯罪问题移送检察机关依法审查起诉。

rss · 中新网国内 · 12月22日 02:44

**「背景」** 河南省纪委监委此前对郭志坚严重违纪违法问题进行了立案审查调查，此次“双开”决定是该调查的后续处理结果。

**标签**: `#anti-corruption`, `#Henan`, `#discipline inspection`, `#state-owned enterprise`, `#official misconduct`

---

<a id="item-china-news-4"></a>
### [中央网信办通报短视频虚假人设整治成果](https://www.chinanews.com.cn/gn/2026/12-22/10752748.shtml) ⭐️ 7.0/10

中央网信办近期组织开展“清朗·整治短视频虚假人设乱象”专项行动，集中整治假扮弱势群体、虚构职业资质、利用 AI 仿冒人物、鼓吹奢靡迷信、编造冲突剧情等五类问题。专项行动期间，累计清理违法违规短视频 30.1 万余条，处置账号 6.4 万余个，并公布八类典型案例。通报于 2026 年 12 月 22 日发布，涉及抖音、快手、小红书、微信视频号、哔哩哔哩等平台。

rss · 中新网国内 · 12月22日 02:11

**「背景」** 此次专项行动是中央网信办“清朗”系列网络生态治理行动的组成部分，该系列此前已针对网络谣言、自媒体乱象等突出问题开展多轮整治。

**「影响」** 对短视频创作者和平台而言，此次行动意味着虚假人设类内容将面临更严格的审核与处置，相关账号已被依法依约处理；对用户而言，违规内容被清理，减少了误导性信息传播。网信部门下一步将压实平台主体责任，提升内容识别与事实核查能力，并研究规范 AI 技术在短视频领域的应用。

**标签**: `#互联网监管`, `#短视频治理`, `#中央网信办`, `#虚假人设`, `#AI技术应用`

---

## 科学健康

<a id="item-science-news-1"></a>
### [OpenAI 与 Anthropic 独立推翻指数时间假设](https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/) ⭐️ 9.0/10

据《Quanta》杂志报道，OpenAI 与 Anthropic 分别独立推翻了指数时间假设（ETH）——该假设认为 3SAT 问题不存在显著快于穷举（约 2^n）的算法。两篇结果尚未经过同行评审，但由麻省理工学院、加州大学圣迭戈分校等机构的研究者参与验证。新结果表明 3SAT 存在远快于此前最佳约 1.307^n 的算法，动摇了基于 ETH 的数百项复杂度结论，并引发对 P≠NP 信念的重新审视。

rss · Quanta Magazine · 12月21日 16:25

**「背景」** 3SAT 是 NP 完全问题，任何 NP 问题都能在多项式时间内归约到它；1990 年代末，Impagliazzo、Paturi 和 Zane 提出指数时间假设（ETH），断言 3SAT 不存在亚指数时间算法。ETH 比 P≠NP 更细，用于刻画 NP 中问题的相对难度，此后二十多年间大量关于其他问题难度的结果都以它为条件。

**「影响」** OpenAI 与 Anthropic 于 2026 年 10 月分别宣布，其内部大模型找到了 3SAT 的子指数时间算法，从而声称推翻指数时间假说（ETH）。这一结果若成立，将直接动摇建立在 ETH 之上的数百项条件硬度结论，并削弱现代密码学依赖的若干硬度假设；但该发现目前仍属声称，尚未经同行评议，且现有算法仅适用于 k-SAT，并不直接推广到一般 NP 问题，ETH 失败也不意味着其推论为假。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Exponential_time_hypothesis">Exponential time hypothesis - Wikipedia</a></li>
<li><a href="https://blog.computationalcomplexity.org/2026/10/the-exponential-time-refutation.html">The Exponential Time Refutation - Computational Complexity</a></li>
<li><a href="https://ethdiscussion.blog/2026/10/26/eth-refutation-examination-and-discussion/">ETH Refutation: Examination and Discussion</a></li>

</ul>
</details>

**标签**: `#computational complexity`, `#theoretical computer science`, `#exponential time hypothesis`, `#3SAT`, `#cryptography`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国议员投票支持对华 AI 芯片出口全面管控](https://www.ft.com/content/e517cb5f-6522-4c66-af47-6707fc99d8ae?syn-25a6b1a6=1) ⭐️ 8.0/10

美国议员以跨党派支持投票通过了对中国 AI 芯片出口的全面管控措施，此举被视为对特朗普政府处理英伟达丑闻的斥责。

rss · Financial Times · 12月22日 00:55

**「背景」** 此前，英伟达 CEO 黄仁勋于 12 月 10 日出席众议院情报委员会听证会，就防止中国获取先进技术接受质询；12 月 9 日，国会已将新的 AI 芯片出口管制纳入年度国防授权法案。

**「影响」** 若该法案最终生效，英伟达等美国芯片厂商对华 AI 芯片出口将受到更严格限制，直接冲击其中国业务收入，并可能加速中国本土替代（如华为等）进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/10/nx-s1-6070743/nvidia-jensen-huang-house-intelligence-hearing">Nvidia says it will overhaul chip sales outside the U.S. : NPR</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/chip-export-controls-defense-bill-congress.html">AI chip export controls added to defense bill ahead of ... - CNBC</a></li>
<li><a href="https://www.linkedin.com/posts/kimberly-rivero-b22718148_nvidias-market-share-in-china-once-reached-activity-7385169118032785408-LWNZ">NVIDIA CEO warns of US export controls &#x27; impact on AI | LinkedIn</a></li>
<li><a href="https://www.csis.org/analysis/deepseek-huawei-export-controls-and-future-us-china-ai-race">DeepSeek, Huawei, Export Controls , and the Future of the...</a></li>

</ul>
</details>

**标签**: `#US-China relations`, `#export controls`, `#semiconductors`, `#AI chips`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [阿布拉莫维奇被指协助建立 A7 制裁规避网络](https://www.ft.com/content/81145e9f-60c9-48e9-9015-5d350969cbbc?syn-25a6b1a6=1) ⭐️ 8.0/10

金融时报调查报道称，俄罗斯寡头、切尔西足球俱乐部前老板罗曼·阿布拉莫维奇协助克里姆林宫建立了 A7 洗钱网络，该网络已成为俄罗斯规避制裁的主要对外支付渠道。

rss · Financial Times · 12月21日 05:00

**「背景」** A7 网络已被列入制裁名单，当局曾寻求冻结约 235 万英镑的加密货币资产，指其被用于规避制裁并为俄乌战争提供资金。

**「影响」** 全球银行与合规团队面临新的反洗钱压力：A7 网络通过未上市公司、代理行关系及加密资产转移资金，使制裁规避更难被发现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/A7_%28company%29">A7 (company) - Wikipedia</a></li>
<li><a href="https://www.opensanctions.org/entities/NK-LWe624wpJaurf8FVBEQJk2/">A7 Network – OpenSanctions</a></li>
<li><a href="https://www.napier.ai/knowledgehub/a7-network-sanctions-evasion-detection">A7 Network: how can AML teams detect sanctions evasion ...</a></li>
<li><a href="https://www.zigram.tech/article/a7-sanctions-evasion-network/">A7 Sanctions Evasion Network: $6.9B Case Study - zigram.tech</a></li>
<li><a href="https://www.nationalcrimeagency.gov.uk/who-we-are/publications/826-necc-a7-sanctions-evasion-mechanism/file">NECC A7 Sanctions Evasion Mechanism - nationalcrimeagency.gov.uk</a></li>

</ul>
</details>

**标签**: `#sanctions`, `#Russia`, `#money laundering`, `#oligarch`, `#financial crime`

---

<a id="item-finance-news-3"></a>
### [马斯克向特朗普相关账户捐赠 SpaceX 股份，或超 200 亿美元](https://www.ft.com/content/f3c17260-3955-4ae3-96f8-0a94ab97c3f8?syn-25a6b1a6=1) ⭐️ 8.0/10

据《金融时报》报道，埃隆·马斯克向与特朗普相关的账户捐赠了 SpaceX 股份，这笔捐赠可能超过 200 亿美元，有望成为有记录以来第二大慈善捐赠。

rss · Financial Times · 12月21日 21:59

**「背景」** “特朗普账户”是《一个大美丽法案》为美国儿童设立的储蓄账户，SpaceX 称这些股份已进入 920 万个此类账户；据《纽约时报》报道，这是马斯克迄今最大的一笔慈善捐赠。

**「影响」** 约 920 万名美国儿童的投资账户将获得 SpaceX 股票，首批价值约 28 亿美元，总额可能超过 200 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/21/business/elon-musk-spacex-trump-accounts.html">Elon Musk and SpaceX Donate $20 Billion to Trump Accounts for ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/spacex-shares-hit-trump-accounts-205944728.html?fr=sycsrp_catchall">SpaceX shares hit Trump Accounts today - Yahoo Finance</a></li>
<li><a href="https://www.reuters.com/business/finance/musk-spacex-begin-distributing-shares-millions-children-us-2026-12-21/">Musk, SpaceX begin distributing shares to millions of ...</a></li>

</ul>
</details>

**标签**: `#Elon Musk`, `#SpaceX`, `#Philanthropy`, `#Political Donations`, `#Private Company Valuation`

---

<a id="item-finance-news-4"></a>
### [中国快递年业务量首次突破 2000 亿件](https://www.chinanews.com.cn/cj/2026/12-22/10752796.shtml) ⭐️ 8.0/10

中国国家邮政局数据显示，2026 年 12 月 21 日中国快递年业务量首次突破 2000 亿件，较 2021 年首次突破 1000 亿件翻番；第 2000 亿件快件是一票从浙江杭州发往内蒙古乌兰察布的算力服务器。

rss · 中新网财经 · 12月22日 03:15

**「背景」** 国家邮政局数据显示，2026 年 1—11 月中西部快递业务量占全国比重分别为 20.9%和 10.5%，较 2025 年提高 1.1 个和 1 个百分点，显示寄递网络加速向中西部延伸、布局更均衡。

**「影响」** 中西部快递业务量占比上升，显示寄递网络加速向中西部延伸，有助于降低区域间物流成本，支撑电商及算力等先进制造跨区域协同。

**标签**: `#China economy`, `#express delivery`, `#logistics`, `#e-commerce`, `#regional development`

---

<a id="item-finance-news-5"></a>
### [中央经济工作会议部署明年宏观政策：财政更重效能、货币延续适度宽松](https://www.chinanews.com.cn/cj/2026/12-22/10752753.shtml) ⭐️ 8.0/10

中央经济工作会议部署明年实施更加积极有效的财政政策和适度宽松的货币政策。财政政策在“更加积极”基础上新增“有效”导向，货币政策连续第三年保持“适度宽松”基调，并首次单独强调就业优先政策。

rss · 中新网财经 · 12月22日 02:37

**「背景」** 今年前 11 个月全国一般公共预算支出 25.03 万亿元，社会保障和就业、卫生健康、住房保障等领域支出增速突出；此次会议延续积极财政取向，更强调资金使用效益和结构优化。

**「影响」** 政策取向保持连续稳定，重点支持科技创新、民营和中小微企业、服务消费等领域，财政资金更多投向民生和“两重”“两新”建设，旨在稳定企业投资和居民消费预期。

**标签**: `#macroeconomic policy`, `#fiscal policy`, `#monetary policy`, `#central economic work conference`, `#employment policy`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [萨韦以 1:59:30 打破马拉松两小时大关](https://www.theguardian.com/sport/2026/dec/21/sabastian-sawe-conquered-two-hour-barrier-london-marathon-sport-2026-highlight) ⭐️ 9.0/10

2026 年 4 月，肯尼亚选手萨巴斯蒂安·萨韦在伦敦马拉松上以 1 小时 59 分 30 秒完赛，成为首位在正式比赛中跑进两小时的马拉松运动员。《卫报》专栏作家肖恩·英格尔在回顾年度体育时刻时，将这一成绩与罗杰·班尼斯特 1954 年跑出 3 分 59 秒 4 的一英里纪录相提并论，称其为田径史上最著名的五个数字的现代对应物。萨韦赛后用奖金为农场购买了牛羊。

rss · The Guardian Sport · 12月21日 12:29

**「背景」** 萨巴斯蒂安·萨韦在 2026 年 4 月的伦敦马拉松上以 1 小时 59 分 30 秒完赛，成为首位正式跑进两小时大关的马拉松选手，这一成绩被视为罗杰·班尼斯特 3 分 59 秒 4 跑进四分钟一英里里程碑的现代版。该场比赛多项纪录被打破，伦敦马拉松迎来史上最伟大的一天。

**标签**: `#marathon`, `#Sabastian Sawe`, `#two-hour barrier`, `#London Marathon`, `#athletics`

---

<a id="item-culture-news-2"></a>
### [Frankie Valli 去世：四季乐队假声主唱享年 92 岁](https://www.bbc.co.uk/news/articles/c5yx1gxdvy1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

Frankie Valli，The Four Seasons 的假声主唱和独唱歌手，于 2026 年 12 月 21 日去世，享年 92 岁。他的职业生涯跨越七十年，以《Sherry》《Big Girls Don&\#x27;t Cry》和《Can&\#x27;t Take My Eyes Off You》等歌曲定义了 1960 年代美国流行音乐的声音。他的去世标志着美国流行音乐界一个标志性声音的消逝。

rss · BBC Entertainment &amp; Arts · 12月21日 04:50

**「背景」** Valli 出生于新泽西州纽瓦克，原名 Francis Castelluccio，1950 年代开始音乐生涯，1962 年与 The Four Seasons 凭借《Sherry》登上美国公告牌榜首。尽管英国入侵期间许多美国乐队衰落，但 The Four Seasons 与海滩男孩一起幸存下来。2005 年，他们的故事被改编成百老汇音乐剧《Jersey Boys》，后来又被改编成 2014 年的电影，使他们的音乐重新受到关注。

**「影响」** Valli 的去世对音乐界产生了深远影响，他的音乐通过《Jersey Boys》音乐剧和电影继续吸引新一代听众。他的独唱歌曲《Can&\#x27;t Take My Eyes Off You》已成为跨流派的标准曲目，被无数艺术家翻唱。

**标签**: `#music`, `#obituary`, `#Frankie Valli`, `#The Four Seasons`, `#pop music`

---

<a id="item-culture-news-3"></a>
### [《复仇者联盟：末日》与《沙丘：第三部》据估算创北美票房纪录](https://www.theguardian.com/film/2026/dec/21/avengers-doomsday-dune-part-three-break-records-dunesday-box-office) ⭐️ 8.0/10

据票房数据网站 The Numbers 的早期估算，《复仇者联盟：末日》在北美上映首三天进账约 3.65 亿美元（约 2.86 亿英镑），在超过 4000 家影院上映，超过《蜘蛛侠：全新的一天》7 月创下的 3.6 亿美元开画纪录；该片周四提前场收入 7500 万美元，也刷新了后者 7200 万美元的单日提前场纪录。与此同时，《沙丘：第三部》同期上映，两部影片共同推动北美周末总票房创下历史新高。上述数字为估算值，尚未经最终确认。

rss · The Guardian Culture · 12月21日 11:28

**「背景」** 此前的北美开画纪录由《蜘蛛侠：全新的一天》保持，该片 7 月上映，首周末进账 3.6 亿美元，并曾以 7200 万美元创下单日提前场纪录。《复仇者联盟：末日》的 7500 万美元提前场成绩已先一步打破这一纪录。两部影片同期上映被《卫报》称为“沙丘日”（Dunesday）。

**「影响」** 对北美影院和制片方而言，两部大片同期上映直接推高了周末总票房，使北美影史最高周末纪录被改写。

**标签**: `#film`, `#box office`, `#Avengers: Doomsday`, `#Dune: Part Three`, `#Marvel`

---

<a id="item-culture-news-4"></a>
### [新西兰队 1985 年以来首胜澳大利亚测试系列赛](https://www.theguardian.com/sport/2026/dec/21/australia-must-recall-nathan-lyon-as-injury-decimates-bowling-attack) ⭐️ 8.0/10

新西兰队在阿德莱德测试赛还剩 5 个回合时击败澳大利亚队，取得自 1985 年以来首次在澳大利亚的系列赛胜利，也是队史第二次。澳大利亚队的伤病危机严重削弱了投球阵容，促使外界呼吁召回内森·莱昂。新西兰队的替补投手迈克尔·雷、马特·费舍尔、内森·史密斯和雅各布·达菲发挥了关键作用，拉钦·拉文德拉的兼职旋转球成为制胜时刻。

rss · The Guardian Sport · 12月21日 16:59

**「背景」** 澳大利亚队正遭遇严重的伤病危机，投球阵容被大幅削弱，这使得召回内森·莱昂成为合理的选择。此前，新西兰队在阿德莱德测试赛中获胜，这是他们自 1985 年以来首次在澳大利亚赢得系列赛，也是队史第二次。

**「直接影响」** 澳大利亚队的伤病危机已严重到无法继续将内森·莱昂排除在阵容之外。随着投球阵容被伤病摧毁，召回这位经验丰富的旋转投手成为澳大利亚队必须认真考虑的选项。

**标签**: `#cricket`, `#Test cricket`, `#Australia`, `#New Zealand`, `#Nathan Lyon`

---

<a id="item-culture-news-5"></a>
### [《卫报》评《Furious》为 2026 年度最佳剧集](https://www.theguardian.com/tv-and-radio/2026/dec/21/the-50-best-tv-shows-of-2026-no-1-furious) ⭐️ 7.0/10

《卫报》将伊丽莎白·梅里韦瑟创作的八集犯罪剧《Furious》评为 2026 年度最佳剧集，主演包括艾米·罗森、洛拉·佩蒂克罗和昆西·泰勒·伯恩斯汀。该剧讲述侦探爱丽丝与涉嫌杀害富商的凯瑟琳之间的猫鼠游戏，以及联邦调查局探员诺拉的介入，探讨创伤、正义与制度失效的主题。报道称该剧以“显著优势”当选，被评论为“全新的东西”，兼具惊悚叙事与人物研究。

rss · The Guardian Culture · 12月21日 10:00

**「背景」** 这一评选是《卫报》2026 年度文化盘点的一部分，该盘点还包括年度 50 佳剧集榜单，以及供读者在社交媒体分享自己年度前五剧集的模板。

**标签**: `#TV`, `#crime drama`, `#Elizabeth Meriwether`, `#Emmy Rossum`, `#The Guardian`

---
{% endraw %}
