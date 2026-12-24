---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 435 条内容中筛选出 26 条重要资讯。

---

**科技新闻**
1. [Rust 声称超越优化 CUDA，但基准优化程度受质疑](#item-tech-news-1) ⭐️ 7.0/10
2. [Paged Out 第 10 期：命名空间、PRNG 与命令行解析](#item-tech-news-2) ⭐️ 7.0/10
3. [Kimi 3.2 Flash 发布：增量更新与社区讨论](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI 筹备 ChatGPT Business 数据换积分计划，授权永久有效](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 不再保证 Claude 5.6 按模式输出 JSON，失败仍计费](#item-tech-news-5) ⭐️ 7.0/10

**国际时事**
1. [胡塞无人机袭利雅得，霍尔木兹海峡四艘油轮起火](#item-world-news-1) ⭐️ 9.0/10
2. [厄尔尼诺引发南美多国洪灾 已致数十人死亡](#item-world-news-2) ⭐️ 9.0/10
3. [俄军空袭乌克兰致至少 14 人死亡，圣诞停火前夕](#item-world-news-3) ⭐️ 8.0/10
4. [塞尔维亚学生运动推举绍什基奇为总理人选](#item-world-news-4) ⭐️ 8.0/10
5. [俄军空袭基辅致 14 死，停火前夕](#item-world-news-5) ⭐️ 8.0/10
6. [玻利维亚矿工被困，巴拉圭因厄尔尼诺洪水宣布灾难](#item-world-news-6) ⭐️ 8.0/10

**国内时政**
1. [2026 年重大工程盘点：平陆运河通航、三峡新通道开工](#item-china-news-1) ⭐️ 8.0/10
2. [美中同意延长釜山贸易停火六个月](#item-china-news-2) ⭐️ 8.0/10
3. [天津推进人工智能赋能基础教育课堂实践](#item-china-news-3) ⭐️ 7.0/10
4. [国家消防救援局披露太原“11·8”火灾多业态管理乱象](#item-china-news-4) ⭐️ 7.0/10
5. [大连市税务局原一级巡视员谷兆春接受审查调查](#item-china-news-5) ⭐️ 7.0/10
6. [刑诉法修正草案新增禁止有罪推定条款](#item-china-news-6) ⭐️ 7.0/10

**科学健康**
1. [意大利认定四药企雷珠单抗反垄断违规](#item-science-news-1) ⭐️ 7.0/10

**财经新闻**
1. [美中同意将贸易休战延长六个月](#item-finance-news-1) ⭐️ 9.0/10
2. [中美贸易休战延长 股市因通胀持续上涨](#item-finance-news-2) ⭐️ 8.0/10
3. [中美同意将贸易休战延长六个月](#item-finance-news-3) ⭐️ 8.0/10

**文化体育**
1. [罗宾逊：英格兰队无斯托克斯时更强](#item-culture-news-1) ⭐️ 9.0/10
2. [好莱坞悼念传奇影人克林特·伊斯特伍德](#item-culture-news-2) ⭐️ 9.0/10
3. [BBC 就伊朗‘军事目标’威胁向联合国申诉](#item-culture-news-3) ⭐️ 8.0/10
4. [曼联圣诞垫底，拉门斯称对森林之战最重要](#item-culture-news-4) ⭐️ 7.0/10
5. [加图索的拉齐奥逆转夺冠，从危机到超级杯荣耀](#item-culture-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust 声称超越优化 CUDA，但基准优化程度受质疑](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

一篇博客文章声称普通 Rust 实现能在性能上超越优化过的 CUDA 代码，但社区分析表明这一结论依赖未充分优化的基线。评论者 shihab 用 Fable 5.2 对基准 CUDA 代码优化 2-3 小时后，性能提升 30%，达到并超过 Rust 版本声称的优势；npalli 将实现移植到 C++26 std::simd 后，与 Rust 版本速度相当（约 5.0–5.2 秒对 5.2–5.8 秒），且校验和一致（66468411924）。因此，Rust 的领先并非普遍成立，而是与具体实现和基线优化程度相关。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** VectorWare 是一家开发工具、让普通 CPU 风格程序在 GPU 上运行的公司，此次是其首次公开的性能测试结果。测试使用序列搜索基准，将开源 Rust 库 hyalite 与手工调优的 CUDA 库 CUDASW++ 4.0 在五款 NVIDIA GPU 上对比。

**「影响」** 对开发者而言，Rust 版本依赖 nightly 编译器的 \#\!\[feature\(portable\_simd\)\]，而 C++26 已将 std::simd 纳入标准，这意味着稳定工具链下的 SIMD 路径目前更偏向 C++；同时，声称的 CUDA 基线经 Fable 5.2 优化后性能提升 30%，说明原对比并未反映 CUDA 的实际优化潜力。

**「社区讨论」** 社区讨论的核心分歧在于基线质量：shihab 指出，用 Fable 5.2 优化基准 CUDA 代码 2-3 小时后性能提升 30%，说明原对比未反映 CUDA 的优化潜力；npalli 则报告 C++26 std::simd 移植版与 Rust 版本速度相当且校验和一致，进一步削弱了 Rust 优势的普遍性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#GPU programming`, `#performance optimization`, `#SIMD`

---

<a id="item-tech-news-2"></a>
### [Paged Out 第 10 期：命名空间、PRNG 与命令行解析](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out 第 10 期已发布，这是一份免费的一页技术文章 zine，包含关于 Windows 命名空间、世嘉 Genesis 版《Monopoly》中损坏的 PRNG，以及跨语言命令行解析的文章。该期以 PDF 形式提供，读者可免费下载。社区反响强烈，有读者称从这些单页文章中学到的计算知识比过去一个月 HN 还多。

hackernews · todsacerdoti · 12月23日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=51028780)

**「背景」** Paged Out 是一本免费的技术杂志，每期由多篇单页技术文章组成，面向对底层系统、编程语言和逆向工程感兴趣的读者。第 10 期延续了该杂志以单页短文覆盖具体技术主题的形式，本期涉及 Windows 命名空间、Sega Genesis 版《Monopoly》中的随机数生成器缺陷，以及跨语言命令行解析。

**「影响」** 对于 Windows 开发者，该期关于命名空间和长路径前缀的文章揭示了 \`\\\\?\\\` 前缀在部分文件 API 中可用但并非全部，例如 \`MoveFile\` 可以移动带扩展长度前缀的 DLL，而 \`LoadLibrary\` 可能无法加载它，这提醒开发者注意 API 间的不一致。

**「社区讨论」** 社区评论普遍赞赏该期内容，有读者称从这些单页文章中学到的比过去一个月 HN 还多；另有读者指出《Monopoly》PRNG 文章中的一个有趣细节：虽然无法掷出 \(2,2\) 和 \(3,3\)，但双数的总体比例仍保持正确。

**标签**: `#zine`, `#computing`, `#Windows`, `#PRNG`, `#command-line`

---

<a id="item-tech-news-3"></a>
### [Kimi 3.2 Flash 发布：增量更新与社区讨论](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

Moonshot AI 发布了 Kimi 3.2 Flash，这是其 Kimi 系列的新大语言模型，定位为 Flash 变体；官方文档已上线，但具体架构、参数量和可用性尚未在现有材料中披露。对关注中国大模型进展的开发者而言，这是一次增量更新而非突破性发布，社区讨论集中在算力限制、蒸馏和模型能力上。

hackernews · ma2kx · 12月23日 06:27 · [社区讨论](https://news.ycombinator.com/item?id=51019176)

**「背景」** Moonshot AI 于 2026 年 7 月发布的 Kimi K3 是该系列此前最大的开源权重模型，拥有 2.8 万亿参数；此次发布的 Kimi 3.2 Flash 则是该系列的新变体，提供 100 万 token 上下文窗口，定价为每百万输入 token 0.30 美元、每百万输出 token 1.20 美元。

**「对开发者评估的影响」** 根据 Artificial Analysis 的评测，Kimi K3.2 Flash 在智能指数上得分为 43，与 Kimi K3.1 Pro 和 MiniMax-M4 持平，比 DeepSeek V4.1 Flash 1214 高 5 分，在智能体知识工作方面达到与 GPT-6.3 Astra 相当的水平。对于正在评估智能体知识工作模型的开发者，这意味着该模型可作为这一档位的可行替代选择，且 Moonshot 已发布 33 行基准数据，便于与 DeepSeek-V4.1-Flash-1214、MiniMax M4、GPT 6.2 Sol 和 Claude Opus 5.5 进行对比。

**「社区讨论」** minraws 认为中国实验室因算力短缺导致模型进步放缓，蒸馏在一定程度上弥补了这一差距，并预测 2027 年第二、三波模型可能重新达到 SOTA；codedokode 则以 Kimi 3.1 Pro 在基准测试中反汇编并热修补闭源键值服务器的表现作为反例，认为中国模型并非“不够好”。还有用户询问 Kimi 3.2 Flash 的架构、参数量和浏览器使用工具，但现有评论未给出答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kimi_%28AI%29">Kimi ( AI ) - Wikipedia</a></li>
<li><a href="https://aimarketcap.io/news/moonshot-ai-kimi-k3-2-flash/">Kimi K 3 . 2 Flash : Benchmarks and API Pricing | Aimarketcap.io</a></li>
<li><a href="https://artificialanalysis.ai/articles/kimi-k3-2-flash">Kimi K3.2 Flash scores 43 on the Artificial Analysis ...</a></li>
<li><a href="https://artificialanalysis.ai/models/kimi-k3-2-flash">Kimi K3.2 Flash: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://xerj.org/science/kimi-k3-2-flash">Kimi K3.2 Flash benchmarks and pricing 2026 - xerj.org</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#Kimi`, `#Moonshot AI`, `#model release`

---

<a id="item-tech-news-4"></a>
### [OpenAI 筹备 ChatGPT Business 数据换积分计划，授权永久有效](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

OpenAI 正筹备一项 ChatGPT Business 数据共享计划：工作区所有者可开启共享，以积分换取工作区内容用于模型训练等开发目的。积分按付费席位数、每席费率和参与周数计算，仅限 ChatGPT 使用，不可转让或兑现；只有工作区所有者能开启或退出，成员会收到通知。退出后 OpenAI 停止收集新内容，但对已共享内容的开发使用授权永久有效。敏感、机密及专有信息须先脱敏，受保护健康信息或儿童个人数据不得共享。该计划目前仍处于筹备阶段，尚未正式上线。

telegram · zaihuapd · 12月23日 04:09

**「背景」** OpenAI 训练大模型需要持续获取数据，而 ChatGPT Business 作为付费企业产品，其工作区内容可能包含敏感、机密及专有信息。此次计划以积分激励企业用户主动共享工作区内容用于模型训练，是 OpenAI 在获取企业级训练数据方式上的一次新尝试。

**「影响」** 对 ChatGPT Business 用户而言，参与意味着工作区内容可能被永久用于 OpenAI 的开发目的，即使退出后授权依然有效；企业需在开启前评估数据敏感度，并确保敏感信息脱敏、排除受保护健康信息和儿童个人数据。

**标签**: `#OpenAI`, `#ChatGPT Business`, `#data sharing`, `#AI training`, `#privacy`

---

<a id="item-tech-news-5"></a>
### [Anthropic 不再保证 Claude 5.6 按模式输出 JSON，失败仍计费](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

Anthropic 更新结构化输出文档，宣布版本号高于 Claude 5.5 的模型（含 Claude 5.6）不再保证按指定模式输出 JSON，失败响应照常计费。模式匹配失败时，直连 API 仍返回 HTTP 200，并通过 schema\_enforcement\_failed 标记失败，官方 SDK 不会自动重试。部分未返回给用户的输出 token 也会计费。Anthropic 建议将 max\_tokens 设为预期输出 token 数（含思考 token）的约两倍，以降低输出被截断的风险。

telegram · zaihuapd · 12月23日 06:15

**「背景」** 结构化输出是 Anthropic 为 Claude API 提供的一项功能，允许开发者通过 JSON Schema 指定模型输出的格式，此前 Anthropic 承诺模型会严格遵循该模式。此次文档更新表明，Claude 5.6 及更高版本不再保证模式匹配，而 Claude 5.5 及更早版本仍保留该保证。

**「影响」** 开发者集成 Claude 5.6 进行结构化输出时，需自行处理 schema\_enforcement\_failed 标志并调整 max\_tokens 设置，否则可能面临输出截断和额外计费。

**标签**: `#Anthropic`, `#Claude API`, `#structured output`, `#JSON`, `#API reliability`

---

## 国际时事

<a id="item-world-news-1"></a>
### [胡塞无人机袭利雅得，霍尔木兹海峡四艘油轮起火](https://www.aljazeera.com/news/liveblog/2026/12/24/iran-war-live-houthi-drones-target-riyadh-four-tankers-ablaze-in-hormuz?traffic_source=rss) ⭐️ 9.0/10

沙特主导的联军 12 月 24 日称，已拦截并摧毁四架飞向利雅得地区的胡塞武装无人机。伊朗方面称，当天至少四艘油轮在穿越霍尔木兹海峡时触雷起火。一名伊拉克安全官员对半岛电视台说，伊拉克南部巴士拉港附近有三艘油轮遭无人机袭击。上述损失数字为初步报告，可能发生变化。

rss · Al Jazeera · 12月24日 00:00

**「背景」** 霍尔木兹海峡是全球重要的石油运输通道，伊朗方面称油轮触雷起火；沙特领导的联军拦截胡塞无人机。此次事件发生在伊朗战争持续期间，地区航运安全受到直接影响。

**「能源市场承压」** 此前 12 月 17 日，伊朗对中东油轮的袭击已推动油价单日上涨约 4%（CNBC）；同日的无人机袭击还击中伊拉克巴士拉港附近两艘油轮，其中一艘起火，两船船员均被疏散（Euronews）。12 月 7 日的市场记录也显示，阿联酋海岸附近五艘油轮在转运时起火，油价随之上涨（Bothub）。24 日的最新事件——霍尔木兹海峡至少四艘油轮触雷起火、巴士拉附近三艘油轮遭无人机袭击——显示这一关键航道和港口的风险仍在持续，对全球能源供应和价格构成直接压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/17/oil-price-iran-war-strait-hormuz-tanker-attack.html">Oil prices jump as Iran sharply escalates attacks on tankers</a></li>
<li><a href="https://www.euronews.com/2026/12/17/oil-prices-climb-for-second-day-as-tanker-attacks-fuel-supply-fears">Oil prices climb for second day as tanker attacks fuel... | Euronews</a></li>
<li><a href="https://fire.bothub.chat/en/expectations/178-hormuz-tanker-attacks-oil-price-rise">Tanker attacks in the Strait of Hormuz will push oil prices higher...</a></li>

</ul>
</details>

**标签**: `#Iran`, `#Houthi`, `#Saudi Arabia`, `#Strait of Hormuz`, `#oil shipping`

---

<a id="item-world-news-2"></a>
### [厄尔尼诺引发南美多国洪灾 已致数十人死亡](https://www.aljazeera.com/news/2026/12/23/record-el-nino-unleashes-deadly-south-american-floods-ahead-of-holidays?traffic_source=rss) ⭐️ 9.0/10

本周，厄尔尼诺引发的暴雨和泥石流席卷南美多国。巴拉圭总统佩德罗·阿利亚纳周三宣布全国气候灾难，为期 120 天，允许政府部署军队进行疏散和救援；据巴拉圭国家紧急秘书处数据，全国超过 20 万人流离失所，首都亚松森约 7 万人，至少 25 人死亡。玻利维亚西部圣洛伦索德卢里亚卡尼金矿 34 名矿工被困超 30 小时，2 人死亡，180 名军人和直升机参与救援。秘鲁普诺地区泥石流死亡人数升至 54 人，60 人失踪；总统藤森庆子宣布自 1 月 1 日起对电网实施紧急状态，预计持续 4 至 5 个月。

rss · Al Jazeera · 12月23日 21:32

**「厄尔尼诺背景」** 厄尔尼诺是一种自然气候模式，通常在北半球冬季达到峰值。本次厄尔尼诺事件异常强烈，其引发的强降雨在海洋温度达到最高值之前就已到来，导致南美洲多国遭遇严重洪灾和山体滑坡。

**「直接影响」** 巴拉圭政府已部署军队负责疏散、应急响应和搜救；秘鲁自 1 月 1 日起对全国电网实施紧急状态，以防止强厄尔尼诺引发的局部电网故障，同时因极端高温导致登革热疫情，已发布健康警告。

**标签**: `#South America`, `#El Nino`, `#floods`, `#disaster`, `#humanitarian crisis`

---

<a id="item-world-news-3"></a>
### [俄军空袭乌克兰致至少 14 人死亡，圣诞停火前夕](https://www.bbc.co.uk/news/articles/cqgkk722013zo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

俄罗斯在 12 月 23 日夜间至 24 日对乌克兰首都基辅、扎波罗热和第聂伯罗发动空袭，据乌克兰当局称已造成至少 14 人死亡、约 24 人受伤。基辅市长克利奇科称，基辅至少 6 人死亡、18 人受伤，约 36 万个家庭断电；扎波罗热至少 7 人死亡，包括一名 34 岁母亲及其 11 岁和 13 岁的两个女儿；第聂伯罗一名 58 岁妇女死亡。乌克兰外长西比哈称，俄军还袭击了红十字国际委员会驻乌克兰代表处办公室，造成一人轻伤，并试图破坏基辅水电站大坝。此次袭击发生在首个 48 小时圣诞停火于 12 月 23 日 23 时（格林尼治时间 21 时）生效前夕。

rss · BBC World · 12月23日 18:43

**「背景」** 自 2022 年俄罗斯对乌克兰发动全面入侵以来，双方曾宣布过多次临时停火，但很少有停火能在没有违规报告的情况下维持。此次停火由美国斡旋，是三个 48 小时停火中的第一个，另外两个将在新年和东正教圣诞节期间实施。

**「影响」** 袭击导致基辅约 36 万个家庭和扎波罗热近 6 万户家庭断电，乌克兰主要电力供应商 DTEK 表示首都仍实施紧急停电。红十字国际委员会强烈谴责对其办公室的袭击，称该建筑有明确标识且位置已正式通报。欧盟外交政策负责人卡拉斯表示，莫斯科的“残暴行径暴露无遗”，“世界将关注”其如何遵守 48 小时停火。

**标签**: `#Ukraine`, `#Russia`, `#war`, `#civilian casualties`, `#ceasefire`

---

<a id="item-world-news-4"></a>
### [塞尔维亚学生运动推举绍什基奇为总理人选](https://www.bbc.co.uk/news/articles/cm4ggdqgv0e1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

塞尔维亚学生运动在推翻武契奇及其进步党八周后，推举 59 岁经济学家、前国家银行行长德扬·绍什基奇为总理人选。这一决定在总统选举前几天作出，绍什基奇需在 2 月 15 日前组建政府。此前 12 月 12 日巴里奇军工厂爆炸造成 20 人死亡、约 1800 人受伤，俄罗斯否认美国情报机构关于俄军事情报局参与其中的报道。

rss · BBC World · 12月23日 08:03

**「历史背景」** 塞尔维亚学生运动源于 2024 年 11 月诺维萨德火车站雨棚倒塌事故，该事故造成 16 人死亡，引发持续抗议并最终在 2026 年 10 月议会选举中推翻武契奇及其塞尔维亚进步党。2026 年 12 月 12 日，贝尔格莱德西南部巴里奇（Barič）的普尔瓦·伊斯克拉（Prva Iskra）炸药厂发生爆炸，造成 20 人死亡、约 1800 人受伤，该事件使新政府组建进程蒙上阴影。

**「影响」** 巴里奇爆炸案的全面透明调查将是新政府面临的最大挑战，若事件被证实为蓄意破坏，塞尔维亚新领导层将立即面临地缘政治不确定期。前军队总参谋长波诺什称，16 吨喷替炸药原定 12 月 14 日运往参与欧盟对乌供武计划的捷克公司 STV，而武契奇 2025 年 6 月已冻结大部分此类出口。周日总统选举中，学生运动候选人萨伊契奇将与看守政府内务部长达契奇等角逐。

**标签**: `#Serbia`, `#government formation`, `#student movement`, `#Barič explosion`, `#presidential election`

---

<a id="item-world-news-5"></a>
### [俄军空袭基辅致 14 死，停火前夕](https://www.bbc.co.uk/news/videos/cwlyylmzlme2o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

俄罗斯对乌克兰首都基辅发动空袭，造成至少 14 人死亡、约 24 人受伤，并损坏住宅和一所学校。乌克兰当局称，袭击先由无人机发起，随后至少 12 枚弹道导弹击中基辅；在扎波罗热，无人机击中一栋公寓楼，导致至少 7 人死亡，包括一名母亲和她的两个女儿。乌克兰总统泽连斯基称这是“又一起俄罗斯战争罪行”，发生在圣诞节前和停火协议生效前夕。伤亡数字由乌克兰当局报告，可能为初步统计。

rss · BBC World · 12月23日 14:08

**「背景」** 此次空袭发生在俄乌战争持续的背景下，正值首轮 48 小时停火原定于周三晚开始之前。

**「停火前空袭致基辅伤亡并破坏基础设施」** 俄军空袭在停火生效前数小时袭击基辅和扎波罗热，造成至少 14 人死亡、数十人受伤，并损坏住宅和学校；停火于周三晚生效，但袭击已导致基辅部分地区停电，使停火的持久性面临不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/24/ukraine-war-briefing-russian-strikes-condemned-as-christmas-truce-takes-effect">Ukraine war briefing: ‘Reprehensible’ Russian strikes ... | The Guardian</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/23/russia-pounds-ukraines-kyiv-zaporizhzhia-ahead-of-christmas-ceasefire">Russia pounds Ukraine ’s Kyiv , Zaporizhzhia ahead of... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/22/world/video/russia-strikes-kyiv-just-hours-before-ceasefire-expected-to-begin-digvid-vrtc">Russia strikes Kyiv just hours before temp ceasefire expected to begin</a></li>

</ul>
</details>

**标签**: `#Russia-Ukraine war`, `#Kyiv`, `#air strike`, `#ceasefire`, `#casualties`

---

<a id="item-world-news-6"></a>
### [玻利维亚矿工被困，巴拉圭因厄尔尼诺洪水宣布灾难](https://www.theguardian.com/world/2026/dec/23/bolivia-reports-35-miners-trapped-after-deadly-floods) ⭐️ 8.0/10

据《卫报》报道，玻利维亚拉巴斯以北约 150 公里的索拉塔一处金矿因山洪暴发，36 名矿工据信被困，其中两人据报死亡；索拉塔市长埃斯塔基奥·瓦伊塔提供了这一数字。与此同时，巴拉圭因厄尔尼诺引发的洪水正式宣布进入气候灾难状态，数万个家庭流离失所。

rss · The Guardian World · 12月23日 22:46

**「背景」** 报道称，拉丁美洲多国正遭受异常强烈的厄尔尼诺现象影响，此次洪灾与其有关。厄尔尼诺通常导致南美部分地区出现极端降水和洪涝，此次灾害波及玻利维亚和巴拉圭等多个国家。

**标签**: `#Bolivia`, `#Paraguay`, `#El Niño`, `#flooding`, `#natural disaster`

---

## 国内时政

<a id="item-china-news-1"></a>
### [2026 年重大工程盘点：平陆运河通航、三峡新通道开工](https://www.chinanews.com.cn/gn/2026/12-24/10753907.shtml) ⭐️ 8.0/10

2026 年作为“十五五”开局之年，中国多项重大工程密集落地。9 月 16 日，西部陆海新通道骨干工程平陆运河正式通航；6 月 8 日，总投资超 770 亿元的三峡水运新通道工程在湖北宜昌开工，据国家发展改革委 11 月消息，开工以来已完成投资超 110 亿元。此外，漳州核电一期工程于 1 月 1 日全面建成投产，全球首个 350 兆瓦压气储能电站“能储一号”于 12 月 10 日并网发电，世界第一高坝双江口水电站于 12 月 14 日全容量投产。

rss · 中新网国内 · 12月24日 01:19

**「背景」** 平陆运河是新中国成立以来第一条国家层面统筹建设的通江达海运河工程，此前广西及西南腹地货物出海需辗转绕行、长途转运。三峡水运新通道工程是继三峡工程之后长江干线上集水利、航运、生态等功能于一体的最大综合性工程，旨在提升三峡枢纽通过能力。

**「影响」** 平陆运河通航后，经其出海的航程缩短 560 公里以上，综合物流成本降低 18%至 30%，全年可节约运输费用超 50 亿元，截至 11 月底累计过货量超 330 万吨。漳州核电基地全面建成后预计每年提供约 600 亿度清洁电能，带动上下游近 6000 家企业。“十五五”时期全国将投资约 5 万亿元建设改造城市地下管网约 77 万公里，今年中央已安排 1600 亿元超长期特别国债资金用于城市地下管网建设改造。

**标签**: `#重大工程`, `#基础设施`, `#能源转型`, `#交通建设`, `#民生保障`

---

<a id="item-china-news-2"></a>
### [美中同意延长釜山贸易停火六个月](https://www.scmp.com/news/china/diplomacy/article/3379178/us-china-extend-busan-trade-truce-6-months-days-after-trump-xi-meeting) ⭐️ 8.0/10

美国总统特朗普 12 月 23 日宣布，美国与中国已同意将《釜山协议》贸易停火延长六个月。特朗普表示，此举旨在避免双方进一步升级关税措施，并称这将使两国继续推进关键产业回流。该决定是在特朗普与习近平迈阿密会晤后数日作出的。

rss · SCMP China · 12月23日 21:47

**「背景」** 此前，中美双方于 2026 年 12 月在迈阿密举行领导人会晤，特朗普与习近平就贸易问题进行了讨论。此次宣布的六个月延期是对既有《釜山协议》框架的延续，旨在避免双方进一步升级关税措施。

**「影响」** 该延期为期六个月，期间双方将避免进一步升级关税措施，为依赖中美贸易的企业提供供应链和投资决策的确定性。特朗普称，这将使双方继续推进关键产业回流。

**标签**: `#US-China trade`, `#trade policy`, `#tariffs`, `#Busan Agreement`, `#diplomacy`

---

<a id="item-china-news-3"></a>
### [天津推进人工智能赋能基础教育课堂实践](https://www.chinanews.com.cn/gn/2026/12-24/10753990.shtml) ⭐️ 7.0/10

天津在中小学推进人工智能赋能基础教育的课堂实践，这是对 2026 年教育部等五部门印发的《“人工智能+教育”行动计划》的落地实施。自 2025 年秋季学期起，天津在全市推出中小学“人工智能基础”课程，覆盖小学到高中多个年级，并配套开发覆盖全学段的智能化教学资源包。天津市教委中小学教育处处长龙祖胜介绍，课程构建了“小学启蒙、初中应用、高中创新”的贯通式培养链条。教育部办公厅近日印发的《中小学生人工智能素养框架\(2026 年版\)》明确，人工智能素养涵盖价值观、知识、技能、思维四个维度共 12 项指标。

rss · 中新网国内 · 12月24日 02:47

**「背景」** 天津自 2025 年秋季学期起在全市范围推出中小学“人工智能基础”课程，此次报道是该课程实施一年多来的阶段性展示。教育部等五部门 2026 年印发的《“人工智能+教育”行动计划》为各地推进人工智能与教育教学融合提供了政策框架。

**「影响」** 在天津市双菱中学，智能阅卷机将批阅一个班试卷的时间从约 45 分钟缩短至 10 分钟，并自动生成学情分析和个性化错题本。天津市第二南开学校通过 AI 课堂分析系统记录师生表现数据，为教师提供课堂优化建议。天津市和平区构建了基于 AI 赋能教与学的“双螺旋”行动模型，推动教师从“单向输出”转向“循证点拨”。

**标签**: `#AI education`, `#basic education`, `#Tianjin`, `#Ministry of Education`, `#education policy`

---

<a id="item-china-news-4"></a>
### [国家消防救援局披露太原“11·8”火灾多业态管理乱象](https://www.chinanews.com.cn/gn/2026/12-24/10753998.shtml) ⭐️ 7.0/10

国家消防救援局 12 月 24 日举行新闻发布会，披露正在调查的山西太原“11·8”豪生国际公寓重大火灾暴露出的多业态管理乱象。通报显示，起火建筑产权人达 470 多人、有几十家经营场所，存在随意装修改造、随意停用消防设施、楼梯间随意占用、闲置楼层无人管理等问题，浓烟蔓延至房间后楼上宾馆客人才得知火灾，逃生已为时过晚。发布会还通报了秦皇岛市海港区一酒吧 8 月 20 日火灾造成 8 人遇难、肇事员工不会使用灭火器，以及福建晋江“7·9”鞋厂火灾占堵“生命通道”等教训。消防部门表示将从严从重查处五类严重火灾隐患和违法行为，并呼吁全社会监督举报身边火灾隐患。

rss · 中新网国内 · 12月24日 02:36

**「背景」** 山西太原“11·8”豪生国际公寓重大火灾目前仍在调查中，起火建筑产权人达 470 多人、内有几十家经营场所。此前，秦皇岛市海港区一酒吧于今年 8 月 20 日发生火灾造成 8 人遇难，福建晋江“7·9”鞋厂火灾暴露占堵“生命通道”问题，两起事故教训均被此次发布会提及。

**「多业态建筑业主和经营者面临从严从重消防查处」** 国家消防救援局 11 月 15 日发布通告，要求相关社会单位（场所）于 11 月 30 日前完成占堵“生命通道”等五类严重火灾隐患和违法行为的自查自改；截至 12 月 24 日，消防救援部门已发现并处理相关隐患 8.6 万处。对多业态建筑中的产权人、经营者和租户而言，这意味着占堵消防通道、停用消防设施、违规动火作业等行为将面临从严从重查处，构成犯罪的将被移送司法机关追究刑事责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/11/15/ARTIsXafexfqVA94epV7uWNk261115.shtml">国家消防救援局：从严从重查处严重火灾隐患和消防安全违法行为_新闻频...</a></li>
<li><a href="https://fj.119.gov.cn/gok/tzgg/202611/t20261123_120818.htm">国家消防救援局关于从严从重查处严重火灾隐患和消防安全违法行为的通...</a></li>
<li><a href="https://news.qq.com/rain/a/20261224A071HH00">国家消防救援局通报五类严重火灾隐患整治进展：发现并处理隐患8.6万处</a></li>

</ul>
</details>

**标签**: `#fire safety`, `#multi-business management`, `#National Fire and Rescue Bureau`, `#Taiyuan`, `#enforcement`

---

<a id="item-china-news-5"></a>
### [大连市税务局原一级巡视员谷兆春接受审查调查](https://www.chinanews.com.cn/gn/2026/12-24/10753903.shtml) ⭐️ 7.0/10

中央纪委国家监委驻国家税务总局纪检监察组和辽宁省纪委监委 12 月 24 日发布消息，国家税务总局大连市税务局原一级巡视员谷兆春涉嫌严重违纪违法，目前正接受中央纪委国家监委驻国家税务总局纪检监察组纪律审查和辽宁省监察委员会监察调查。这是官方宣布的审查调查，涉及一名已退休的税务系统高级官员。

rss · 中新网国内 · 12月24日 01:35

**「背景」** 谷兆春此前担任国家税务总局大连市税务局一级巡视员，系税务系统高级别职级干部。中央纪委国家监委驻国家税务总局纪检监察组负责对税务系统党员干部进行纪律监督，辽宁省监察委员会负责对辽宁省公职人员实施监察调查。

**标签**: `#anti-corruption`, `#tax administration`, `#Dalian`, `#discipline inspection`, `#official investigation`

---

<a id="item-china-news-6"></a>
### [刑诉法修正草案新增禁止有罪推定条款](https://www.chinanews.com.cn/gn/2026/12-24/10753904.shtml) ⭐️ 7.0/10

2026 年 11 月 2 日，《中华人民共和国刑事诉讼法》修正草案提请十四届全国人大常委会第二十五次会议初次审议，草案在现行第 12 条后增加“禁止有罪推定”六字。中国政法大学一级教授樊崇义在修法征求意见中建议，将第 12 条改为“未经人民法院裁判，对任何人不得视为有罪”，认为“禁止有罪推定”将权利保障变成了对办案人员的要求，主体颠倒。樊崇义自 1979 年首部刑诉法制定以来参与了历次修改。

rss · 中新网国内 · 12月24日 01:15

**「背景」** 刑诉法于 1979 年通过后，先后于 1996 年、2012 年和 2018 年三次修改，今年为第四次。1996 年修改时，无罪推定是否入法引发激烈争论，最终表述为现行第 12 条“未经人民法院依法判决，对任何人都不得确定有罪”。樊崇义曾推动讯问录音录像制度入法，该制度经 2002 年起在多地试点的“三项制度”改革后，被吸纳进 2012 年修改。

**标签**: `#criminal procedure law`, `#legislative amendment`, `#China`, `#NPC Standing Committee`, `#legal reform`

---

## 科学健康

<a id="item-science-news-1"></a>
### [意大利认定四药企雷珠单抗反垄断违规](https://www.statnews.com/pharmalot/2026/12/23/italian-regulator-finds-novartis-genentech-samsung-biogen-violated-antitrust-rules/?utm_campaign=rss) ⭐️ 7.0/10

意大利竞争管理局（AGCM）认定三星、渤健、诺华和基因泰克四家药企通过“付费延迟”（pay-to-delay）协议，非法分割了雷珠单抗（ranibizumab）在美国和欧洲的市场。雷珠单抗是 Lucentis 和 Susvimo 的活性成分，并涉及多种生物类似药，用于治疗年龄相关性黄斑变性等眼病。该裁定是 AGCM 发布的正式监管执法决定，而非同行评议研究或观察性关联；公开摘要未披露具体罚款金额。

rss · STAT News · 12月23日 15:28

**「背景」** 所谓“付费延迟”（pay-to-delay）协议，是指原研药企在专利诉讼和解中向仿制药企支付补偿，以换取对方推迟推出低价仿制药的约定。批评者认为，这类安排会延长高价原研药的市场垄断，从而损害支付方利益。

**「监管决定的影响」** 意大利竞争管理局（AGCM）12 月 23 日认定三星、渤健、基因泰克和诺华通过延迟支付协议划分美国和欧洲的雷珠单抗（ranibizumab）药品市场，违反欧盟竞争规则。该决定要求相关公司停止这一市场划分行为，意味着这些公司必须结束其协议安排，从而可能为生物类似药进入市场扫清障碍，并可能影响雷珠单抗产品的定价。具体罚款金额尚未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.agcm.it/en/media/press-releases/2026/12/I868">AGCM - Italian Competition Authority finds anti-competitive ...</a></li>
<li><a href="https://www.reuters.com/legal/litigation/italy-antitrust-finds-samsung-bioepis-biogen-genentech-novartis-breached-eu-2026-12-23/">Italy antitrust finds Samsung Bioepis, Biogen, Genentech ...</a></li>

</ul>
</details>

**标签**: `#antitrust`, `#pharmaceuticals`, `#ranibizumab`, `#age-related macular degeneration`, `#regulatory decision`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美中同意将贸易休战延长六个月](https://www.ft.com/content/07d20f82-4e8e-45da-98a8-cd3a722f23c5?syn-25a6b1a6=1) ⭐️ 9.0/10

美国财政部长斯科特·贝森特表示，美中两国已同意将贸易休战延长六个月，使釜山协议的到期时间推迟至 7 月。

rss · Financial Times · 12月23日 23:07

**「背景」** 该停战协议源于 2025 年初美国对华发起的关税战，对华关税一度高达 145%；原为一年期协议，2026 年 9 月已延长至 2027 年 1 月到期，此次再延长六个月至 2027 年 7 月 10 日。

**「影响」** 此次延期意味着美国对华关税上调、港口费用及中国稀土出口管制等暂停措施将延续至 7 月，为依赖中美贸易的企业和投资者缓解了短期不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-23/us-china-to-extend-trade-truce-by-six-months-bessent-says">US , China to Extend Trade Truce by Six Months... - Bloomberg</a></li>
<li>US, China Extend Trade Truce To July 10... Which Means Nothing If The Chip Bill Becomes Law | ZeroHedge</li>
<li>Trump administration says the US and China have agreed to extend their trade truce for 6 months</li>

</ul>
</details>

**标签**: `#US-China trade`, `#trade policy`, `#tariffs`, `#global economy`, `#Scott Bessent`

---

<a id="item-finance-news-2"></a>
### [中美贸易休战延长 股市因通胀持续上涨](https://www.bloomberg.com/news/videos/2026-12-24/bloomberg-news-now-video) ⭐️ 8.0/10

据彭博报道，美国与中国延长贸易休战，避免新一轮关税立即生效；与此同时，美国股市在通胀持续的情况下上涨。

rss · Bloomberg Markets · 12月24日 01:27

**「背景」** 中美双方周三同意将现行贸易休战延长六个月，特朗普政府同时正在权衡是否签署一项涉及 AI 芯片出口的法案。

<details><summary>参考链接</summary>
<ul>
<li>U.S., China extend trade truce by six months as Trump weighs AI chip export bill</li>
<li>US, China agree to extend trade truce for another 6 months, Trump says</li>
<li>Trump administration says the U.S. and China agree to extend their trade truce for 6 months</li>

</ul>
</details>

**标签**: `#US-China trade`, `#inflation`, `#stock market`, `#trade policy`, `#geopolitics`

---

<a id="item-finance-news-3"></a>
### [中美同意将贸易休战延长六个月](https://www.bloomberg.com/news/videos/2026-12-24/us-and-china-agree-to-extend-trade-truce-video) ⭐️ 8.0/10

据彭博社报道，美国和中国同意将贸易休战延长六个月，为关税谈判争取更多时间，但围绕英伟达和新的出口管制仍存在紧张。

rss · Bloomberg Markets · 12月24日 00:49

**「背景」** 此前美中双方在《釜山协议》中达成的贸易休战将延长至 2027 年 7 月 10 日，为关税谈判争取更多时间。当前英伟达相关争议及美国国会推动的新出口管制措施可能再度加剧紧张。

<details><summary>参考链接</summary>
<ul>
<li>US, China agree to extend trade truce 6 more months - POLITICO</li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#trade policy`, `#export controls`, `#Nvidia`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [罗宾逊：英格兰队无斯托克斯时更强](https://www.theguardian.com/sport/2026/dec/23/ollie-robinson-england-stronger-team-without-ben-stokes-cricket) ⭐️ 9.0/10

英格兰投手奥利·罗宾逊在首场测试赛战胜南非后，于周三升至测试投球排名第一，他在约翰内斯堡的比赛中拿下五个三柱门。乔·鲁特的百分使他在击球排名中超越哈里·布鲁克，这是自 1959 年以来首次英格兰球员同时占据击球和投球两项榜首。罗宾逊表示，没有本·斯托克斯的英格兰队更强，他回忆说，当球队只有三名专业投手时，“我们早早把自己累垮”，“作为球队受到了伤害”。这一观点属于罗宾逊的个人看法，与排名事实区分开。

rss · The Guardian Sport · 12月23日 15:00

**「背景」** 罗宾逊回忆说，在斯托克斯担任全能选手时，英格兰队只有三名专职快速投球手，这种配置让投球组在比赛早期就过度消耗，并导致球队受伤。此前英格兰队上一次同时拥有世界排名第一的击球手和投球手是在 1959 年。

**「英格兰双榜首与第二场测试赛」** 英格兰队将于 12 月 26 日至 30 日在森图里昂进行的第二场测试赛中，以罗宾逊为世界头号投手的阵容出战。罗宾逊在首场测试赛中的五 wicket 表现使他登上投手排名榜首，而鲁特的世纪使他成为击球手排名第一，这是英格兰自 1959 年以来首次同时拥有两项排名第一。罗宾逊表示，球队在首场测试赛中采用四名专职投手的阵容，而不是依赖斯托克斯作为第四名投手，这一策略使球队更强大。

<details><summary>参考链接</summary>
<ul>
<li>England tour of South Africa 2026/27 - Fixtures &amp; Results</li>
<li>England tour of South Africa, 2026-27 schedule, live scores and results | Cricbuzz.com</li>

</ul>
</details>

**标签**: `#cricket`, `#Test rankings`, `#England cricket`, `#Ollie Robinson`, `#Joe Root`

---

<a id="item-culture-news-2"></a>
### [好莱坞悼念传奇影人克林特·伊斯特伍德](https://www.bbc.co.uk/news/articles/cmeww1742pv7o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

演员兼导演克林特·伊斯特伍德于周二在加州卡梅尔牧场因自然原因去世，享年 96 岁。他的发言人苏西·阿伦斯宣布了这一消息。好莱坞同行纷纷悼念，阿诺德·施瓦辛格称他为自己的偶像和朋友，史蒂文·斯皮尔伯格称他&\#x27;过去 55 年最伟大的电影人之一&\#x27;。

rss · BBC Entertainment &amp; Arts · 12月23日 16:02

**「背景」** 伊斯特伍德在七十年职业生涯中出演了 60 多部电影，因塞尔吉奥·莱昂内&\#x27;镖客三部曲&\#x27;中的&\#x27;无名客&\#x27;和《肮脏哈里》中的警探而闻名，后转型为导演，凭借《不可饶恕》和《百万美元宝贝》四次获得奥斯卡奖。

**「影响」** 他的去世标志着好莱坞一个时代的结束。美国电影艺术与科学学院称&\#x27;很少有艺术家像他一样塑造了电影语言&\#x27;，演员工会称他&\#x27;帮助定义了美国电影&\#x27;。他的影片仍可通过流媒体和电视观看，其影响将继续通过他启发的电影人延续。

**标签**: `#Clint Eastwood`, `#Hollywood`, `#American cinema`, `#film`, `#obituary`

---

<a id="item-culture-news-3"></a>
### [BBC 就伊朗‘军事目标’威胁向联合国申诉](https://www.bbc.co.uk/news/articles/cm5yy3yleev6o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

英国广播公司（BBC）12 月 23 日宣布，已就伊朗将其列为‘敌对媒体网络’、且一名伊朗军方官员称其可被列入‘军事目标清单’一事，向联合国特别报告员提出申诉，并向联合国伊朗问题独立国际实况调查团（FFMI）提交了更新材料。BBC 称，其波斯语新闻部每周约有 2400 万受众，是伊朗境内最大的国际波斯语媒体；伊朗 2025 年 9 月实施的新间谍法下，被控间谍罪者可面临包括死刑在内的更重刑罚。BBC 全球新闻总监乔纳森·芒罗表示，这种语言和威胁必须停止，伊朗必须停止迫害记者。

rss · BBC Entertainment &amp; Arts · 12月23日 20:17

**「背景」** BBC 波斯语新闻部自 2006 年起网站被伊朗当局封锁，卫星电视信号频繁被干扰，且因‘持续且不断升级的危险’员工不在伊朗境内工作。联合国 FFMI 此前在 2022 年认定伊朗国家当局曾威胁和恐吓在境外工作的记者，包括 BBC 波斯语员工，并冻结其资产；同年晚些时候，伊朗外交部将该部门列为‘恐怖组织’。

**「影响」** 对 BBC 波斯语新闻部记者及其在伊朗的家属而言，这一事态意味着直接的人身安全与法律风险：家属在伊朗遭骚扰，流亡记者资产被没收；BBC 还报告了 2026 年针对伦敦员工的物理安全威胁、疑似诱骗回国或第三国的绑架/暗杀行动，以及黑客和钓鱼攻击。联合国特别报告员和 FFMI 将评估这些指控，但伊朗外交部尚未回应置评请求。

**标签**: `#Press freedom`, `#Iran`, `#BBC News Persian`, `#United Nations`, `#Journalist safety`

---

<a id="item-culture-news-4"></a>
### [曼联圣诞垫底，拉门斯称对森林之战最重要](https://www.theguardian.com/football/2026/dec/23/manchester-united-nottingham-forest-game-most-important-of-our-lives-senne-lammens-pochettino) ⭐️ 7.0/10

曼联在圣诞节当天排名英超垫底，这是自 1936 年以来首次。波切蒂诺的球队在前 16 轮仅拿到 11 分，塞内·拉门斯称周日对阵诺丁汉森林的比赛是“我们生命中最重要的一场比赛”。队长布鲁诺·费尔南德斯在周日客场 2-3 负于卫冕冠军阿森纳后坚称球队会保级成功。

rss · The Guardian Sport · 12月23日 12:13

**「历史背景」** 曼联上一次在圣诞节当天排名联赛垫底是在 1936 年。球队在 12 月 20 日客场 3-2 负于卫冕冠军阿森纳后，16 轮仅积 11 分，目前排名英超末位。

**「保级关键战：曼联主场迎战诺丁汉森林」** 曼联目前 16 轮仅积 11 分，排名英超垫底，这是他们自 1936 年以来首次在圣诞节时排名垫底。12 月 27 日 16:30（UTC），球队将在老特拉福德迎战诺丁汉森林，若再失利，保级形势将更加严峻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fotmob.com/en-GB/matches/nottingham-forest-vs-manchester-united/3gnwkc">Man United vs Nottm Forest - live score, predicted lineups and...</a></li>
<li><a href="https://www.sofascore.com/football/match/manchester-united-nottingham-forest/osK">Manchester United vs Nottingham Forest live score... | Sofascore</a></li>

</ul>
</details>

**标签**: `#Premier League`, `#Manchester United`, `#relegation battle`, `#Senne Lammens`, `#Mauricio Pochettino`

---

<a id="item-culture-news-5"></a>
### [加图索的拉齐奥逆转夺冠，从危机到超级杯荣耀](https://www.theguardian.com/football/2026/dec/23/lazio-revival-gennaro-gattuso-supercoppa-italiana-inter) ⭐️ 7.0/10

拉齐奥在 12 月 23 日举行的意大利超级杯决赛中击败国际米兰，赢得冠军，这是主教练詹纳罗·加图索执教球队四个月来的重大转折。此前，加图索在 8 月的首场正式比赛中率队于意大利杯主场负于意乙球队曼托瓦，当时官方观众人数仅为 5528 人，球迷因与俱乐部主席克劳迪奥·洛蒂托的长期矛盾而抵制比赛。这场胜利标志着拉齐奥从赛季初的危机中复苏，目前他们位居意甲积分榜首位。

rss · The Guardian Sport · 12月23日 13:00

**「背景」** 拉齐奥在 2026 年 5 月曾闯入意大利杯决赛，但 8 月加图索执教后的首场正式比赛即主场负于意乙球队曼托瓦，遭淘汰。当时奥林匹克球场官方上座仅 5528 人，球迷因与主席洛蒂托的长期矛盾而抵制比赛。

**「影响」** 这场胜利对拉齐奥俱乐部、球迷和加图索本人都有直接且具体的影响。它验证了加图索在接手一支士气低落、球迷关系紧张的球队后所进行的重建工作，为球队在赛季剩余时间提供了信心和凝聚力。对于球迷而言，这个奖杯有助于缓解他们与俱乐部管理层之间的紧张关系，并重新建立对球队的认同感。

**标签**: `#Italian football`, `#Lazio`, `#Gennaro Gattuso`, `#Supercoppa Italiana`, `#Serie A`

---
{% endraw %}
