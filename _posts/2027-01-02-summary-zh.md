---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

{% raw %}
> 从 302 条内容中筛选出 23 条重要资讯。

---

**科技新闻**
1. [Ask HN：如何避免 AI 编程工具锁定？](#item-tech-news-1) ⭐️ 7.0/10
2. [18 KiB C 启发式语音活动检测器](#item-tech-news-2) ⭐️ 7.0/10
3. [OoOpsie：乱序执行流水线交互模拟器](#item-tech-news-3) ⭐️ 7.0/10
4. [Travis CI 将于 2027 年 6 月底停止在线平台](#item-tech-news-4) ⭐️ 7.0/10
5. [Willison 年度回顾：2026 年是工具循环智能体之年](#item-tech-news-5) ⭐️ 7.0/10
6. [华为 Atlas 650E 单卡解码吞吐超 5,000 tokens/s](#item-tech-news-6) ⭐️ 7.0/10

**国际时事**
1. [古巴称遭美空袭设施所制无人机仅用于防御](#item-world-news-1) ⭐️ 9.0/10
2. [英国首相伯纳姆与特朗普通话 呼吁考虑对伊行动替代方案](#item-world-news-2) ⭐️ 9.0/10
3. [美以空袭伊朗，伊朗向以色列发射导弹](#item-world-news-3) ⭐️ 9.0/10
4. [美国情报评估称古巴依赖中国发展无人机](#item-world-news-4) ⭐️ 9.0/10
5. [BBC 探访遭美打击的哈瓦那船厂](#item-world-news-5) ⭐️ 8.0/10
6. [特朗普将加拿大汽车及核心零件关税上调至 35%](#item-world-news-6) ⭐️ 8.0/10

**国内时政**
1. [习近平警告腐败或危及党的执政，全国人大常委会免去多名被查官员职务](#item-china-news-1) ⭐️ 7.0/10

**科技博客**
1. [AI 时代软件工程师的乐观理由](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [美《2026 年网联汽车安全法案》成法 中国机电商会表示反对](#item-finance-news-1) ⭐️ 9.0/10
2. [中国法院裁定恒大主要境内地产子公司破产](#item-finance-news-2) ⭐️ 8.0/10
3. [美以对伊朗发动新一轮空袭，打击核设施与最高领袖地堡](#item-finance-news-3) ⭐️ 8.0/10
4. [AI 交易退潮，对冲基金 2026 年或创 2022 年以来最差表现](#item-finance-news-4) ⭐️ 8.0/10
5. [全球主权基金 2026 年减配美国、加码亚洲](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [女子世界超快棋赛：11 岁西瓦南丹进决赛，组织方承认错误](#item-culture-news-1) ⭐️ 7.0/10
2. [史蒂夫·斯泰西去世：英国首位非裔美国血统职业球员，享年 82 岁](#item-culture-news-2) ⭐️ 7.0/10
3. [Los Lobos 联合创始人 Louie Pérez 去世，享年 73 岁](#item-culture-news-3) ⭐️ 7.0/10
4. [佛得角门将沃齐尼亚获《卫报》年度足球先生](#item-culture-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ask HN：如何避免 AI 编程工具锁定？](https://news.ycombinator.com/item?id=51147014) ⭐️ 7.0/10

Hacker News 用户发起 Ask HN 讨论，询问开发者使用哪些工具和模型来避免被锁定到 AI 编程代理、模型供应商或 harness。发帖者以 Anthropic 近期受挫、模型快速迭代、开放权重模型可能被禁以及泡沫破裂风险为例，说明单一供应商依赖的担忧。评论者分享了自建 harness、使用 worktrees 并行运行多个 harness、让 AI 读取配置和文档以协助迁移，以及 NixOS 声明式配置等实践。

hackernews · newswangerd · 1月1日 14:12

**「背景」** AI 编程代理的锁定风险通常来自模型供应商、代理框架（harness）以及 MCP 等配置的耦合：一旦更换供应商，工作流、插件和集成往往需要重做。近期有第三方报道称 Anthropic 对 API 使用施加了更严格的限制并出现账号封禁，这促使开发者重新评估对单一供应商的依赖。

**「对开发者的影响」** 讨论中的可操作做法包括用 worktrees 同时运行多个 harness、让 AI 协助迁移配置，以及自建 harness 以降低切换成本；但评论者也提醒，专门依赖某种“防锁定”工具本身可能带来新的锁定。

**「社区观点」** 有评论者主张自建 harness 能揭示原始模型的真实能力、暴露幕后工作量并提升效率；另一观点认为切换模型、供应商和 harness 通常很快，做好 worktrees 等基本卫生比使用专用防锁定工具更重要。

<details><summary>参考链接</summary>
<ul>
<li>Why Developers Are Leaving Anthropic: Claude 5.6 Restrictions, Account Bans, and How to Protect Your API Stack</li>

</ul>
</details>

**标签**: `#AI vendor lock-in`, `#LLM tooling`, `#coding agents`, `#open source`, `#Hacker News discussion`

---

<a id="item-tech-news-2"></a>
### [18 KiB C 启发式语音活动检测器](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

一个用 18 KiB C 代码实现的启发式/DSP 语音活动检测器（VAD）被提出，作为神经网络 VAD 的低资源替代方案，面向嵌入式与边缘场景。它只判断音频中是否存在语音活动，并不执行语音转文字。

hackernews · freelaptops · 1月1日 20:54 · [社区讨论](https://news.ycombinator.com/item?id=51152038)

**「背景」** 语音活动检测（VAD）只判断音频片段中是否有人声，不负责把语音转成文字；常见的神经网络 VAD 通常需要 ONNX 等运行时和模型权重。code-vad 则用纯 C99 的经典 DSP 实现流式 VAD，不依赖神经网络或 ONNX 运行时，并提供 C 与 Python 绑定。

**「影响」** 对资源受限的嵌入式或边缘开发者，这提供了一个无需神经网络权重、仅 18 KiB C 代码的 VAD 选项；若应用需要语音转文字，仍需另接 ASR 组件。

**「社区讨论」** 多名评论者澄清该项目是语音活动检测而非语音转文字；有开发者报告在本地语音聊天应用中使用 2.2 MiB 的 ONNX 权重未遇问题，因此质疑 18 KiB 版本主要面向大规模云端部署等对体积敏感的场景。另有评论注意到论文采用迭代式启发式学习流程，并预计类似工作会增多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/code-vad-streaming-voice-activity-detection-18-kib-c99-january-2027">code-vad: 18 KiB C VAD vs Silero — No AI Runtime (2027 ...</a></li>

</ul>
</details>

**标签**: `#voice activity detection`, `#embedded C`, `#digital signal processing`, `#heuristic learning`, `#edge computing`

---

<a id="item-tech-news-3"></a>
### [OoOpsie：乱序执行流水线交互模拟器](https://ooopsie.dev/) ⭐️ 7.0/10

开发者 Matt Godbolt 发布了 OoOpsie，一个面向 CPU 微架构学习的交互式乱序执行流水线模拟器与 CPU 探索器，提供多种 CPU 类型供实验。网站以可视化方式展示 CPU 行为，作者说明站点在大量 AI 辅助下完成。它定位为教育模拟器，而非新的硬件或性能突破。

hackernews · mattgodbolt · 1月1日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**「背景」** 乱序执行（out-of-order execution）指处理器在操作数就绪时提前发射后续独立指令，以掩盖访存和运算延迟；其调度、重排序缓冲和端口竞争使实际执行顺序难以从源码直观判断。此类流水线模拟器通过可视化指令在各阶段的流动，帮助开发者把微架构行为与代码对应起来。

**「影响」** 对想理解乱序执行流水线的开发者，OoOpsie 提供可交互的多 CPU 实验环境；有评论者提醒其界面在手机屏幕上信息密度偏高，更适合桌面端使用。

**「社区讨论」** 有评论者推荐命令行工具 llvm-mca 作为获取类似流水线时间线信息的替代方案，也有人认为 OoOpsie 的 3D 界面没有必要、建议改为 2D，并希望作者推出讲解视频。

**标签**: `#CPU architecture`, `#out-of-order execution`, `#simulation`, `#developer tools`, `#education`

---

<a id="item-tech-news-4"></a>
### [Travis CI 将于 2027 年 6 月底停止在线平台](https://news.ycombinator.com/item?id=51150413) ⭐️ 7.0/10

Travis CI 已通知客户，其在线 CI/CD 平台将在 2027 年 6 月 30 日后停止服务，现有服务在此之前照常运行。公司称竞争格局已发生显著变化，因此作出停运决定。该通知未说明迁移安排或替代方案。

hackernews · smsm42 · 1月1日 18:48

**「背景」** Travis CI 是一项托管式 CI/CD 服务，长期为 GitHub 仓库自动运行构建与测试。评论区多位开发者回忆，它在 2015 年前后是托管 CI 领域的主要玩家，也是许多人接触的第一个 CI 服务，尤其常见于开源项目。

**「影响」** 使用 Travis CI 的开发者、开源维护者和组织需要在 2027 年 6 月 30 日前迁移构建与测试流程；通知未提供迁移工具或替代服务信息。

**「社区讨论」** 有评论者称 Travis CI 是 2015 年前后的主要 CI 服务，并对其退场表示怀念；也有人质疑在 CI 需求旺盛、市场拥挤的情况下为何仍会停运，并认为免费增值模式正变得更难维持。

**标签**: `#CI/CD`, `#Travis CI`, `#software engineering`, `#open source`, `#developer tools`

---

<a id="item-tech-news-5"></a>
### [Willison 年度回顾：2026 年是工具循环智能体之年](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐️ 7.0/10

Simon Willison 在 2026 年度 LLM 回顾中认为，能够围绕目标在多轮对话中循环调用工具的智能体，已成为 2026 年 LLM 最重要的能力，并改变了软件开发实践。他把 2025 年 11 月的 GPT-5.1 和 Claude Opus 4.5 称为首批 agent-class 模型，把 2026 年 6 月的 Claude Fable（及 Mythos）5 以及后续 Claude Opus 5.5、GPT-6 Astra 称为 goal-class 模型，并将 2026 年 11 月至 12 月发布的 Claude Opus 5.6、GPT-6.3 Astra、Gemini 4 Neon 归为 imagination-class 模型。文章还称，AI 实验室找到了以代码为核心的商业模式，95% 的代码由 AI 编写已不令人惊讶，开放权重模型仅落后 3 至 6 个月；这些是作者在年度回顾中的判断，部分细节因原文摘录截断未展开。

rss · Simon Willison · 1月1日 23:58

**「背景」** 2025 年 9 月，Simon Willison 曾将 AI agent 描述为 LLM 在循环中操作环境，并指出 Claude Code 等编码代理默认会对几乎每条命令请求用户批准。到 2026 年，这一“在循环中调用工具”的模式被用于更长的多轮目标执行，成为其年度回顾讨论 agent 能力演进的基础。

**「影响」** 对开发者而言，这篇回顾给出的实用信号是：评估模型时应更看重其在长程任务中维持目标并可靠调用工具的能力，而不只是单轮生成质量；Willison 称 agent-class 模型已能可靠驱动 Codex 和 Claude Code，成为软件工程师的日常工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2025/Sep/30/designing-agentic-loops/">Designing agentic loops | Simon Willison ’s Weblog</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#AI agents`, `#software development`, `#AI industry`, `#annual review`

---

<a id="item-tech-news-6"></a>
### [华为 Atlas 650E 单卡解码吞吐超 5,000 tokens/s](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

华为计算 12 月 31 日披露，Atlas 650E 基于 vLLM-Ascend v0.35.0rc 的 POC 完成 DeepSeek-V4.1-Flash 部署与优化。在双机 16 卡、128K 上下文的测试中，单卡纯解码输出突破 5,000 tokens/s，平均单字时延低至 8.1 ms。与 vLLM-Ascend v0.34.0rc 相比，纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%，测试采用预填充与解码分离的 1P1D 架构。上述数据为厂商披露的 POC 结果，尚无独立验证或完整基准测试方法说明。

telegram · zaihuapd · 1月1日 04:25

**「背景」** 此次测试基于 vLLM-Ascend 的候选版本 v0.35.0rc，并与上一候选版本 v0.34.0rc 进行对比。测试采用预填充与解码分离的 1P1D 架构，即将提示处理与逐 token 生成分置在不同实例上。

**「对部署与容量规划的影响」** 对计划在升腾上部署 DeepSeek-V4.1-Flash 的团队而言，这一结果意味着需要采用 vLLM-Ascend v0.35.0rc 并配合预填充与解码分离的 1P1D 架构，才能复现华为公布的吞吐水平；但该数据来自厂商披露的 POC 测试，缺少完整基准方法与独立验证，因此不宜直接作为生产环境的容量规划依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/050/668.htm">华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 50...</a></li>
<li><a href="https://pandaily.com/huawei-ascend-atlas-650e-deepseek-v4-1-flash-inference-optimization">Huawei Says Atlas 650E Pushes DeepSeek-V4.1-Flash Decode ...</a></li>
<li><a href="https://news.lavx.hu/article/huawei-ascend-atlas-650e-pushes-deepseek-v4-1-flash-decode-past-5-000-tokens-s">Huawei Ascend Atlas 650E Pushes DeepSeek-V4.1-Flash Decode ...</a></li>

</ul>
</details>

**标签**: `#AI inference`, `#Huawei Ascend`, `#vLLM`, `#LLM serving`, `#performance benchmark`

---

## 国际时事

<a id="item-world-news-1"></a>
### [古巴称遭美空袭设施所制无人机仅用于防御](https://www.bbc.co.uk/news/articles/c94ggked2rzjo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

古巴军方官员周五在哈瓦那格拉玛军事工业综合体对媒体称，该设施曾存放最多 30 架空中无人机和 50 架无人艇，均用于“防御”，不可能具有进攻性。美国总统特朗普称，他下令本周一对该设施发动空袭，因为该处被用于研发“进攻性武器”；古巴总统迪亚斯-卡内尔否认这一说法，称其“完全是诽谤和不实之词”。美国情报官员在致国会情报委员会两党高层的信函中公布新解密评估，称古巴至少自 2019 年起发展无人系统、至少自 2024 年起测试和生产无人水下航行器，并警告若古巴政府稳定受威胁，可能采取危及“美国人员、利益和财产”的措施。法国总统马克龙称此次打击违反国际法，英国首相安迪·伯纳姆称未看到支持美方行动的证据；美国媒体 CNN 和 CBS 报道，美国中央情报局评估古巴武器无法抵达美国本土，该局则批评相关泄露并称已向国会提交多份情报产品。

rss · BBC World · 1月1日 18:18

**「背景」** 美古关系自菲德尔·卡斯特罗领导的社会主义革命成功以来已对立六十余年，美国长期对古巴实施制裁与封锁。据 BBC 报道，此次空袭是美国自 1961 年以来首次对古巴本土发动袭击。

**标签**: `#Cuba`, `#US-Cuba relations`, `#military strikes`, `#drones`, `#international law`

---

<a id="item-world-news-2"></a>
### [英国首相伯纳姆与特朗普通话 呼吁考虑对伊行动替代方案](https://www.bbc.co.uk/news/articles/cv4gg681zw37o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

唐宁街表示，英国首相安迪·伯纳姆在周五晚间与美国总统唐纳德·特朗普通话时，敦促考虑中东军事行动的所有替代方案，并强调各方需要克制。特朗普周五晚称美国已对伊朗发动“导弹、空中和无人机袭击”，伊朗各地据报发生爆炸；BBC 获悉英国基地未被用于此次打击。英国外交部表示，出于安全原因，英国驻伊朗使馆工作人员已被临时撤出，并将远程办公。伊朗外长阿拉格齐周四警告其武装部队已“锁定目标，准备应对任何新的侵略”；报道称特朗普周三与国家安全团队讨论恢复对伊重大作战行动，但未提供伤亡或损失细节。

rss · BBC World · 1月1日 23:42

**「背景」** 英国驻德黑兰大使馆人员此前曾在 2 月美国与以色列对伊朗发动袭击前不久、以及 7 月敌对行动重启时被临时撤离。英国政府此前表示，英国基地仅可供美国用于“特定的防御性行动”。特朗普在周四曾表示，没有针对伊朗的“迫在眉睫”的计划。

**标签**: `#Iran`, `#United States`, `#United Kingdom`, `#Military conflict`, `#Middle East security`

---

<a id="item-world-news-3"></a>
### [美以空袭伊朗，伊朗向以色列发射导弹](https://www.theguardian.com/world/live/2027/jan/01/explosions-iran-tehran-cities-us-israel-military-operations) ⭐️ 9.0/10

2027 年 1 月 2 日凌晨，美国和以色列对伊朗发动新一轮空袭，重启已持续 10 个月的军事冲突；美国总统特朗普在社交媒体上确认美方实施“导弹、空中和无人机攻击”，并称“漫长的等待已经结束”。以色列军方称此次与美方的联合行动为“真实联盟行动”（Operation True Alliance），伊朗国家电视台称伊朗武装部队已向以色列发射导弹，德黑兰、马什哈德以及特拉维夫、耶路撒冷等地均报告爆炸。据 Axios 和福克斯新闻报道，以色列空袭试图在东北部城市马什哈德刺杀伊朗最高领袖穆杰塔巴·哈梅内伊；伊朗国家电视台 Press TV 称最高领袖高级顾问赛义德·贾利利及其家人身亡，法尔斯通讯社称一名两岁儿童在住宅区遇袭身亡，这些伤亡数字为伊朗方面初步报告。伊朗民航组织称领空关闭至当地时间上午 8 时，叙利亚和伊拉克关闭领空，约旦称其武装部队拦截了进入其领空的导弹；即将就任的美国参议院多数党领袖舒默表示已与国务卿鲁比奥通话，称在伊朗的军事行动“必须立即结束”。

rss · The Guardian World · 1月2日 02:43

**「背景」** 据《卫报》报道，美以此次空袭是在一场已持续约十个月的冲突中恢复大规模军事行动；美国参议院多数党领袖舒默称，特朗普“花了十个月”让美国更深地卷入这场战争。多家媒体报道称，此次行动是在数月施压未能迫使伊朗结束敌对行动之后展开的，其态势更像是重启广泛打击，而非一次性行动。

**「领空关闭与航运风险」** 伊朗民航组织宣布领空关闭至当地时间上午 8 时，以色列交通部长表示以方领空已关闭，叙利亚和伊拉克也关闭领空并呼吁公众避难，约旦称其武装部队拦截了进入其领空的导弹，这些措施直接影响相关国家的民航与过境航班。特朗普警告称，若伊朗袭击地区能源基础设施，伊朗的能源部门、基础设施和经济将被“同时摧毁”；相关报道将此次行动与围绕伊朗核计划及霍尔木兹海峡航运通道的僵局联系起来。在美国国内，即将就任的参议院多数党领袖舒默表示已与国务卿鲁比奥通话，称对伊军事行动“必须立即结束”，并称新一届民主党多数将动用宪法工具加以制约。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.euronews.com/2027/01/02/us-and-israel-launch-massive-strikes-across-iran-trump-warns-tehran-against-retaliation">US and Israel launch joint military operation against Iran | Euronews</a></li>
<li><a href="https://www.thenationalnews.com/news/mena/2027/01/02/iran-war-resumes-as-us-and-israel-launch-new-bombing-campaign/">Iran war resumes as US and Israel launch new bombing campaign</a></li>
<li><a href="https://theaviationist.com/2027/01/02/u-s-and-israel-launch-new-strikes-on-iran/">U . S . and Israel Launch New Strikes on Iran - The Aviationist</a></li>
<li><a href="https://www.onmanorama.com/news/world/2027/01/02/us-israel-strikes-target-iran-nuclear-programme-live.html">US, Israel launch fresh airstrikes on Iran; Trump says attack ...</a></li>

</ul>
</details>

**标签**: `#Iran`, `#United States`, `#Israel`, `#Military strikes`, `#Middle East crisis`

---

<a id="item-world-news-4"></a>
### [美国情报评估称古巴依赖中国发展无人机](https://www.aljazeera.com/news/2027/1/1/cuba-relying-on-china-to-develop-drones-us-intel-assessment-claims-report?traffic_source=rss) ⭐️ 9.0/10

一份解密的情报评估于周五递交美国国会，据路透社报道，该评估称古巴在无人系统研发上严重依赖中国，尼加拉瓜也在向包括“可能是俄罗斯”在内的伙伴寻求专用部件、培训和技术支持；评估认为北京可能将向古巴和尼加拉瓜运送无人机部件视为支持这些伙伴的低风险方式。评估还称，古巴可能已测试无人水面艇和水下航行器一年以上，但据美联社援引的简报信函，美国情报机构在特朗普下令军事行动前并未认定古巴构成迫在眉睫的威胁。此前周一，美军打击了哈瓦那的一处海军船坞和军事设施，特朗普称行动针对的是对美国本土构成直接威胁的古巴无人机与导弹项目；古巴否认拥有可威胁美国领土的武器，并因此断绝与华盛顿的剩余外交关系、驱逐美国外交官，指责特朗普政府违反国际法。被打击的军工设施负责人拉萨罗·埃尔南德斯向路透社确认，被毁建筑中有一处是无人机生产设施，并称所产无人机仅用于防御，他还确认了美方公布的相关无人机照片的真实性。

rss · Al Jazeera · 1月1日 17:42

**「背景」** 据该报道，此次军事打击发生在美国对古巴政府持续数月的威胁和经济施压之后，双方关系在此前已处于紧张状态。

**标签**: `#Cuba`, `#United States`, `#China`, `#military drones`, `#US-Cuba tensions`

---

<a id="item-world-news-5"></a>
### [BBC 探访遭美打击的哈瓦那船厂](https://www.bbc.co.uk/news/videos/c6pww7z5782ko?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

据 BBC 报道，美国对古巴哈瓦那一处军事设施及海军船厂发动了其称为“精确打击”的行动，该设施已被摧毁。BBC 记者威尔·格兰特在袭击发生数日后进入现场进行报道。美国总统特朗普称，此次打击针对的是威胁美国的武器，古巴方面否认这一说法。报道未提供伤亡数字，美古双方对打击目标的说法存在分歧。

rss · BBC World · 1月1日 17:12

**「背景」** 据《福布斯》和《卫报》报道，特朗普于 2026 年 12 月 28 日宣布美国对古巴发动“精确打击”，目标包括哈瓦那港的一处军事设施和海军造船厂。特朗普称古巴政权一直在建造、组装和测试可能直接威胁美国的攻击型无人机，澳大利亚广播公司也报道称他指该船厂藏有古巴的“进攻性无人机和导弹项目”。古巴方面否认这一说法。

**「直接影响」** 古巴政府宣布与美国断绝外交关系，这是此次袭击后双边关系最直接的变化。据美联社报道，美方在黎明前对哈瓦那一处海军船厂发动空袭，哈瓦那随后出现军事存在增加的情况。联合国秘书长古特雷斯表示，这些打击违反了国际法；古巴方面称其“完全没有正当理由”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/conormurray/2026/12/28/trump-claims-cuba-attacks-were-very-popular-as-he-defends-strikes-on-havana-military-facilities/">U . S . Strikes On Cuba Military Facilities Were ‘Very Popular,’ Trump ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/28/cuba-attack-trump-administration">US launches ‘ precision strike ’ against Cuba , Trump ... | The Guardian</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-29/did-cubas-weapons-pose-threat-to-us-drone-missile-capabilities/107542212">Cuba &#x27;s weapons look like a &#x27;garage experiment&#x27; in US -circulated.....</a></li>
<li>What reasons are US leaders giving for Cuba strikes?</li>
<li>Live updates: Trump says Phase 1 of military strikes on Cuba ‘is not the end’</li>
<li>Cuba signals potential for dialogue after US strikes, Havana sees increased military presence | AP News</li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military strikes`, `#Havana shipyard`, `#US-Cuba relations`

---

<a id="item-world-news-6"></a>
### [特朗普将加拿大汽车及核心零件关税上调至 35%](https://www.bbc.co.uk/news/articles/cxr556j571y1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

美国总统特朗普周四签署公告，将加拿大制造的汽车及核心汽车零部件关税从 25%上调至 35%。据 BBC 报道，该措施将在一周内生效；RSS 摘要则称白宫未给出具体日期，须待商务部在《联邦公报》刊登通知后一周内实施。特朗普在佛罗里达称加拿大“占美国便宜”多年，但表示双方“可能会达成协议”；白宫称此举旨在保护国家安全并回应加拿大针对美国汽车业的报复性关税。加拿大总理卡尼在 X 上称新关税“完全没有道理”，直接违反《加拿大—美国—墨西哥协定》义务，并称若实施将损害北美汽车业，该行业在加拿大、墨西哥和美国分别直接雇用 12.5 万、80 万和 100 万人。白宫发言人 Matthew Middleton 称加拿大曾获美国贸易伙伴中最慷慨的协议，却选择“无谓报复”；美加此前称协议接近达成，但关键问题未解。

rss · BBC World · 1月1日 04:10

**「背景」** 美国、加拿大和墨西哥在特朗普第一任期签署了自由贸易协定，美国称其为 USMCA，加拿大称其为 CUSMA。特朗普重返白宫后对多数贸易伙伴加征关税，美加贸易战持续；此前 8 月双方贸易谈判破裂后，特朗普曾威胁将加拿大汽车关税提高至 50%，目前三国仍在就协定前途进行谈判。

**「影响」** 据加拿大 TD 银行报告，2025 年加拿大汽车产量在关税实施第一年后下降 5.4%，报道还称美国汽车销量下降 2%。关税压力已促使 Stellantis 自 1 月起暂停加拿大、美国和墨西哥工厂生产，并闲置安大略省 Brampton 工厂、将生产转移至美国；加拿大政府向该公司提供每年 1.59 亿加元、为期三年的协议，覆盖约 2200 名被暂时下岗工人的福利，另加 6000 万加元关税减免。

**标签**: `#US-Canada trade war`, `#auto tariffs`, `#North American automotive industry`, `#trade policy`, `#Canada`

---

## 国内时政

<a id="item-china-news-1"></a>
### [习近平警告腐败或危及党的执政，全国人大常委会免去多名被查官员职务](https://www.scmp.com/news/china/politics/article/3380086/corruption-could-lead-downfall-party-chinese-leader-xi-jinping-warns) ⭐️ 7.0/10

据《南华早报》报道，中国国家主席习近平的一篇讲话于 2027 年 1 月 1 日首次公开，他在讲话中警告，若不能解决腐败问题，可能拖累经济、引发社会混乱，甚至危及共产党的执政地位。报道称，在此前一天，全国人民代表大会常务委员会免去了前上海市委书记陈吉宁的职务，同时被免职的还有正在接受调查的前北京市副市长夏林茂等人。报道原文在此处被截断，未完整列出其余被免职官员的姓名与职务。

rss · SCMP China · 1月1日 12:19

**「背景」** 陈吉宁此前已因接受调查而成为舆论关注焦点，有分析指出，对他的调查发生在 2027 年中共二十一大召开之前，被视为一次重要的政治变动（tool-2-2）。据路透社报道，全国人大常委会在 12 月 31 日的会议后发布公告，终止了陈吉宁的全国人大代表资格（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/china-strips-politburo-member-under-investigation-parliamentary-post-2026-12-31/">China strips Politburo member under investigation of ...</a></li>
<li><a href="https://orcasia.org/article/1940/why-chen-jining-fell">WHY CHEN JINING FELL - orcasia.org</a></li>

</ul>
</details>

**标签**: `#China`, `#anti-corruption`, `#CCP governance`, `#NPC Standing Committee`, `#official investigations`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [AI 时代软件工程师的乐观理由](https://seangoedecke.com/reasons-to-be-optimistic/) ⭐️ 4.0/10

rss · Sean Goedecke · 1月2日 00:00

**「背景」** 面对 AI 编码能力快速提升，作者从自身经历出发——2018 年还在手写代码，到 2026 年几乎不再手写——提出一个反直觉的问题：软件工程师是否仍值得乐观。

**「方案」** 他给出十条理由，核心是：国际象棋等领域的超人类 AI 出现后，人机协作仍可能持续数十年，软件工程或经历类似的“半人马时代”；LLM 会放大而非抹平专业能力，懂代码的人更善于驾驭代理。作者还强调，工程师的工作不只是产出“最好的代码”，而是让代码符合公司价值，并判断何为 bug、bug 多严重，这类组织与社会语境仍是人类的强项。当前代理擅长演示和特定问题，却在品味、长期维护上存在明显缺口，日常仍需大量照看。需求侧也可能扩张：若 AI 让单位代码所需人力下降，软件总量激增可能通过杰文斯悖论维持工程师需求；AI 网络攻击则可能迫使原本不重视工程的公司建立常备团队。作者也承认训练可能撞上能力、安全或监管壁垒，但认为历史表明巨变结果难以预测。

**「启示」** 因此，作者的结论不是 AI 不会改变软件工程，而是变化的方向和幅度仍高度不确定；在可预见的人机协作阶段，工程经验、组织判断和对代理的驾驭能力仍可能是工程师的价值所在。

**标签**: `#AI and software engineering`, `#future of work`, `#LLM limitations`, `#speculative analysis`, `#engineering expertise`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美《2026 年网联汽车安全法案》成法 中国机电商会表示反对](https://www.chinanews.com.cn/cj/2027/01-01/10758732.shtml) ⭐️ 9.0/10

美国于 12 月 30 日签署《2026 年网联汽车安全法案》，禁止与中国存在特定关联的整车、软件及网联系统硬件进入美国市场，禁令至少延续至 2042 年。中国机电产品进出口商会对此表示严重关切和坚决反对，称该法是以“国家安全”为名的歧视性贸易措施。

rss · 中新网财经 · 1月1日 12:43

**「背景」** 该法案于 2026 年 7 月 22 日获美国参议院商务、科学和交通委员会一致通过并推进，随后众议院于 12 月 9 日、参议院于 12 月 16 日先后表决通过，最终于 12 月 30 日签署成法。

**「影响」** 中国整车及网联软硬件出口企业将失去美国市场准入；美国车企和零部件供应商则需追溯多层供应链、更换被禁供应商，参议院报告称这将带来显著的合规与过渡成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Connected_Vehicle_Security_Act">Connected Vehicle Security Act - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/connected-vehicle-security-act-china-cars.html">House passes bill to ban Chinese vehicles in the U.S. - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until 2042</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/us-auto-industry-races-purge-chinese-connected-car-hardware-amid-federal-push-2026-07-21/">U.S. auto industry races to purge Chinese connected-car ...</a></li>

</ul>
</details>

**标签**: `#trade policy`, `#connected vehicles`, `#US-China relations`, `#automotive supply chain`, `#regulation`

---

<a id="item-finance-news-2"></a>
### [中国法院裁定恒大主要境内地产子公司破产](https://www.bloomberg.com/news/articles/2027-01-01/chinese-court-declares-evergrande-s-main-onshore-unit-bankrupt) ⭐️ 8.0/10

中国一家法院裁定中国恒大集团的主要境内地产子公司破产，这是这家曾为中国最大房地产开发商之一的企业被逐步拆解的又一步。

rss · Bloomberg Markets · 1月1日 04:35

**「背景」** 恒大集团曾是中国销售额第二大的房地产开发商，于 2024 年解散。此次被裁定破产的境内主体是恒大地产集团，法院在清算组调查后认定其无力偿还到期债务。

**「影响」** 该境内地产主体被法院宣告破产后，其债权人（包括供应商、购房者与债券持有人）的债权将转入破产清算程序处理，而非通过庭外重组协商解决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Evergrande_Group">Evergrande Group - Wikipedia</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2027/01/01/china-court-declares-main-evergrande-property-unit-bankrupt">China court declares Evergrande ’s main property unit bankrupt | FMT</a></li>

</ul>
</details>

**标签**: `#Evergrande`, `#bankruptcy`, `#China property`, `#real estate`, `#corporate restructuring`

---

<a id="item-finance-news-3"></a>
### [美以对伊朗发动新一轮空袭，打击核设施与最高领袖地堡](https://wallstreetcn.com/articles/3789384) ⭐️ 8.0/10

当地时间 1 月 2 日凌晨，美国和以色列对伊朗发动新一轮空袭，打击了伊朗最高领袖穆杰塔巴位于马什哈德的地堡以及伊斯法罕省纳坦兹核设施附近的镐山地下核设施。据美国有线电视新闻网报道，此次联合军事行动预计将持续数日，一名熟悉行动计划的以色列消息人士称预计持续 3 至 7 天；伊朗伊斯兰革命卫队已启动代号为“明确胜利”的行动进行反击，并警告将展开跨境作战。

rss · 华尔街见闻 · 1月1日 22:56

**「背景」** 此次空袭被美方官员称为“史诗之怒”行动的重启；该行动由美以于 2026 年 2 月 28 日联合发起，当时打击了伊朗高层目标（tool-1-1）。镐山位于纳坦兹核设施以南约 1.5 公里，山体由坚硬花岗岩构成，伊朗自 2020 年起在山体内部开挖设施，据称用于生产组装离心机（tool-2-1）。

**「影响」** 伊朗警告将展开跨境作战并打击美以资产，美方则威胁若伊朗袭击中东能源设施将摧毁其能源设施；在美军封锁伊朗港口、德黑兰已加强对霍尔木兹海峡商船袭击的背景下，这可能进一步扰乱这条承担全球约 30%海运石油贸易的水道，推高能源供应与航运风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.toutiao.com/article/7612945044177240585/">AI主导战争新时代：美以“史诗之怒”行动全解析 - 今日头条</a></li>
<li><a href="https://zh.wikipedia.org/zh-hans/%E9%95%90%E5%B1%B1">镐山 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.qq.com/rain/a/20261215A0BE2C00">霍尔木兹海峡商船遇袭事件频发，160起袭击事件重创中东航运通道安全</a></li>
<li><a href="https://news.qq.com/rain/a/20260505A06R6V00">霍尔木兹海峡爆发激战，伊朗贸然袭击商船，7艘快艇被美军当场击沉</a></li>

</ul>
</details>

**标签**: `#地缘政治`, `#伊朗冲突`, `#能源市场`, `#石油供应风险`, `#霍尔木兹海峡`

---

<a id="item-finance-news-4"></a>
### [AI 交易退潮，对冲基金 2026 年或创 2022 年以来最差表现](https://wallstreetcn.com/articles/3789372) ⭐️ 8.0/10

研究机构 PivotalPath 数据显示，2026 年前 11 个月对冲基金平均收益率为 4.7%；随着 AI 交易退潮，对冲基金正走向 2022 年科技股重挫以来表现最差的一年。

rss · 华尔街见闻 · 1月1日 08:29

**「背景」** 2026 年上半年对冲基金平均上涨 7.2%，创 2009 年以来最佳上半年表现，但 7 月底聚焦 AI 的 Situational Awareness 基金濒临爆仓，10 月和 11 月抛售进一步加剧。

**「影响」** 高盛主经纪业务数据显示，2026 年 6 月对冲基金净敞口中芯片股占 24%，PivotalPath 称基金收益与 AI 股票指数的相关性已达历史最高，AI 板块波动因此更直接传导至基金业绩。

**标签**: `#hedge funds`, `#AI trade`, `#market selloff`, `#deleveraging`, `#financial markets`

---

<a id="item-finance-news-5"></a>
### [全球主权基金 2026 年减配美国、加码亚洲](https://wallstreetcn.com/articles/3789373) ⭐️ 8.0/10

据 Global SWF 年度报告，2026 年主权财富基金及国有投资者对美投资降至 1070 亿美元、占全部投资的 35%，低于 2025 年的 1320 亿美元和 48%；对中国内地及香港的投资增至 200 亿美元，为上年四倍。

rss · 华尔街见闻 · 1月1日 08:25

**「背景」** 2025 年美国吸引的主权资本曾创下 1320 亿美元、占全部投资 48%的纪录，2026 年的回落是在这一高基数上的调整。

**标签**: `#主权财富基金`, `#资产配置`, `#对华投资`, `#AI科技投资`, `#美国市场`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [女子世界超快棋赛：11 岁西瓦南丹进决赛，组织方承认错误](https://www.theguardian.com/sport/2027/jan/01/womens-world-blitz-chess-organisers-admit-mistake-11-year-old-bodhana-sivanandan-groundbreaking-final) ⭐️ 7.0/10

11 岁的英格兰头号女棋手、哈罗公学学生博达娜·西瓦南丹在伊斯坦布尔举行的女子世界超快棋锦标赛中闯入决赛，创下新的纪录。超快棋赛制为每方 3 分钟包干、每步加 2 秒。她在周二连续击败三届女子世界超快棋冠军比比萨拉·阿萨乌巴耶娃、前古典棋后玛丽亚·穆兹丘克和两届快棋冠军科内鲁·胡姆比。赛事最终在争议情形下结束，组织方承认决赛中出现错误。

rss · The Guardian Sport · 1月1日 07:50

**「背景」** 11 岁的西瓦南丹是英格兰女子头号棋手，此前在伊斯坦布尔举行的女子世界快棋锦标赛中击败阿萨乌巴耶娃、穆兹丘克和科内鲁·亨比等名将，闯入决赛。决赛中，最终冠军朱锦尔提出了一次错误的和棋申请，首席裁判伊万·西罗维承认裁判团队出现失误；西瓦南丹一方得知此事时，申诉期限已过约 10 分钟。

<details><summary>参考链接</summary>
<ul>
<li>‘Gross incompetence’: Arbiters for World Blitz under fire after allowing incorrect draw claim against Bodhana | Chess News - The Indian Express</li>
<li>World Blitz final: Was 11-year-old Indian-origin Bodhana Sivanandan robbed of a chess title after arbiters&#x27; mistake? - India Today</li>
<li>Bodhana&#x27;s Family Learned About the Mistake at Dinner. The Deadline to Appeal Had Passed 10 Minutes Earlier. / News / World Chess - Official FIDE Online Chess Gaming Platform</li>

</ul>
</details>

**标签**: `#Chess`, `#Women&\#x27;s World Blitz Championship`, `#Bodhana Sivanandan`, `#Istanbul`, `#officiating controversy`

---

<a id="item-culture-news-2"></a>
### [史蒂夫·斯泰西去世：英国首位非裔美国血统职业球员，享年 82 岁](https://www.theguardian.com/football/2027/jan/01/steve-stacey-first-african-american-heritage-footballer-to-play-in-england-dies) ⭐️ 7.0/10

据《卫报》报道，史蒂夫·斯泰西去世，享年 82 岁。他是英国首位有非裔美国血统的职业足球运动员，曾效力于雷克瑟姆等俱乐部。斯泰西是黑人美军士兵之子，出生于布里斯托尔，1966 年 2 月首次代表雷克瑟姆出场，共为该队出场 119 次。他还曾效力于布里斯托尔城和伊普斯维奇。

rss · The Guardian Sport · 1月1日 11:33

**「背景」** 斯泰西是黑人士兵之子，出生于布里斯托尔，职业生涯中曾效力于布里斯托尔城、雷克瑟姆和伊普斯维奇等俱乐部。1966 年 2 月，他首次代表雷克瑟姆出场，此后共为这家俱乐部出场 119 次。

**标签**: `#Football`, `#Steve Stacey`, `#Wrexham`, `#Race and sport`, `#Obituary`

---

<a id="item-culture-news-3"></a>
### [Los Lobos 联合创始人 Louie Pérez 去世，享年 73 岁](https://www.bbc.co.uk/news/articles/ckpdd4v6xzx8o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Los Lobos 联合创始人、词曲作者兼打击乐手和吉他手 Louie Pérez 于周四去世，享年 73 岁；乐队在社交媒体发布声明并致哀。Pérez 生于 1953 年洛杉矶，1973 年与高中同学 David Hidalgo 共同组建乐队，乐队 1987 年翻唱的墨西哥民歌《La Bamba》登上美国 Billboard Hot 100 榜首，并在英国、澳大利亚、西班牙、法国和瑞士等国夺冠。乐队共发行 17 张录音室专辑，最近一张为 2021 年的《Native Sons》，并四次获得格莱美奖，其中《Native Sons》获最佳美国根源音乐专辑奖。

rss · BBC Entertainment &amp; Arts · 1月1日 13:48

**「背景」** Los Lobos 于 1973 年成立，1978 年发行首张西班牙语专辑《Los Lobos del Este de Los Angeles》。乐队为 1987 年讲述音乐人 Ritchie Valens 的同名电影录制《La Bamba》，这首歌原为 Valens 在 1958 年的热门单曲。

**标签**: `#Louie Pérez`, `#Los Lobos`, `#obituary`, `#Mexican-American music`, `#La Bamba`

---

<a id="item-culture-news-4"></a>
### [佛得角门将沃齐尼亚获《卫报》年度足球先生](https://www.theguardian.com/football/2027/jan/01/guardian-footballer-of-the-year-vozinha-cape-verde-colo-colo-interview) ⭐️ 6.0/10

《卫报》将年度足球先生奖授予佛得角门将沃齐尼亚，并于 1 月 1 日刊出对他的专访。该奖表彰球员在克服逆境、帮助他人或展现体育精神方面的非凡表现。报道称，在 2026 年世界杯佛得角对阵西班牙的首场比赛中，上半场临近第 47 分钟时，40 岁的沃齐尼亚用指尖扑出了拉波尔特直奔远角的头球。沃齐尼亚在采访中回顾了自己历经 20 多年努力后成名的经历。

rss · The Guardian Sport · 1月1日 12:00

**「背景」** 《卫报》年度足球先生奖旨在表彰做出非凡之举的球员，包括克服逆境、帮助他人或以非凡诚实树立体育榜样。沃齐尼亚在 2026 年世界杯前已踢了 20 多年球，当时 40 岁；他在世界杯首战对阵西班牙时完成关键扑救，随后获得该奖。

**标签**: `#football`, `#Guardian Footballer of the Year`, `#Vozinha`, `#Cape Verde`, `#2026 World Cup`

---
{% endraw %}
