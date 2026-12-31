---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 437 条内容中筛选出 26 条重要资讯。

---

**科技新闻**
1. [NIST 更新后量子迁移时间表：2027 年禁用小椭圆曲线](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 发布 Windows alpha 版本](#item-tech-news-2) ⭐️ 7.0/10
3. [终端模拟器指纹识别：转义序列与响应延迟泄露用户信息](#item-tech-news-3) ⭐️ 7.0/10
4. [假期网站关停潮：多机构因网络攻击暂停服务](#item-tech-news-4) ⭐️ 7.0/10
5. [Helen Toner 批评谷歌模型权重外泄公告措辞模糊](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布 Qwen-Image-3.5，支持多轮编辑与 RGBA 输出](#item-tech-news-6) ⭐️ 7.0/10
7. [L2 辅助驾驶首个强制性国标发布，2027 年 1 月 1 日实施](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX 被指用 Anthropic 模型训练 Grok，访问遭切断](#item-tech-news-8) ⭐️ 7.0/10

**国际时事**
1. [古巴总统迪亚斯-卡内尔：不会向&quot;帝国&quot;屈服](#item-world-news-1) ⭐️ 9.0/10
2. [美国空袭哈瓦那：特朗普称摧毁古巴武器项目](#item-world-news-2) ⭐️ 9.0/10
3. [美空袭古巴后鲁比奥向卡斯特罗家族下最后通牒](#item-world-news-3) ⭐️ 9.0/10
4. [古巴总统誓言绝不投降 谴责美国空袭哈瓦那](#item-world-news-4) ⭐️ 9.0/10
5. [霍尔木兹海峡第六艘油轮起火，特朗普考虑恢复对伊作战](#item-world-news-5) ⭐️ 9.0/10

**国内时政**
1. [董建华与朱镕基逝世](#item-china-news-1) ⭐️ 8.0/10
2. [黑龙江省纪委监委：鹤岗市原副市长周长友被开除党籍和公职](#item-china-news-2) ⭐️ 7.0/10
3. [2026 年党政重大政策与外交活动综述](#item-china-news-3) ⭐️ 7.0/10
4. [2026 年多座大科学装置通过验收或取得关键进展](#item-china-news-4) ⭐️ 7.0/10

**财经新闻**
1. [2026 年全球宏观：能源危机推高通胀，美联储重启加息](#item-finance-news-1) ⭐️ 9.0/10
2. [2027 年“两新”政策首批约 890 亿元资金下达 清洁机器人等纳入补贴](#item-finance-news-2) ⭐️ 9.0/10
3. [美联储纪要显示官员预计进一步加息，部分人支持更大幅度行动](#item-finance-news-3) ⭐️ 8.0/10
4. [美国基准国债收益率有望以 25 年来最高水平收官](#item-finance-news-4) ⭐️ 8.0/10
5. [美联储 12 月纪要转鹰：几乎所有官员仍预计进一步加息](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [比利·劳夫南四连胜打破麦考伊年度纪录](#item-culture-news-1) ⭐️ 9.0/10
2. [《当日比赛》诞生：BBC 如何培养沙发球迷](#item-culture-news-2) ⭐️ 7.0/10
3. [收养权利活动家菲洛梅娜·李去世](#item-culture-news-3) ⭐️ 7.0/10
4. [北方灵魂乐先驱拉斯·温斯坦利去世](#item-culture-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 更新后量子迁移时间表：2027 年禁用小椭圆曲线](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国五家政府机构 12 月 30 日联合呼吁加速迁往后量子密码，NIST 同日更新指南：小于 384 位的椭圆曲线算法现已弃用，并计划于 2027 年 12 月 31 日后禁用；DSA、已弃用的 Diffie-Hellman 组、配对密码及 P-256、Ed25519 等被列为最脆弱类别，需立即缓解。指南还称 RSA 等算法 2028 年底后弃用，2032 年底后拟全面禁用。受影响方应据此规划迁移，新部署应避免使用已弃用算法。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 此前已发布后量子密码标准（如 FIPS 203、204、205），为算法迁移提供了正式框架；本次更新将迁移从建议转为带有明确截止日期的强制时间表，并首次将 256 位椭圆曲线（如 P-256、Ed25519）列为已弃用，同时把 RSA 和更大曲线纳入 2028 年后的弃用与 2032 年后的拟禁用范围。

**「影响」** 对使用 RSA、ECC 或 DSA 的软件开发者与组织而言，这意味着需要按 NIST 时间表迁移到后量子算法，并在新系统中避免部署已弃用曲线；2027 年后的合规窗口较短，兼容性和互操作测试应尽早启动。

**「社区讨论」** 评论中主要分歧在于时间表是否合理：有用户认为 2028 年才弃用 RSA 等算法对已处于风险中的算法来说太长，也有人猜测 NIST 可能在 1 月中旬公布更具体内容；另有用户询问当前 SSH 密钥和 JWT 应使用何种算法，反映出实际迁移中的困惑。

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird 发布 Windows alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird，一个从零开始开发的独立开源浏览器引擎，现已发布 Windows 平台的 alpha 版本。该版本面向 Windows 用户与开发者，仍处于早期阶段；社区实测显示其空载内存约 112MB，打开 YouTube 视频时约 570MB，关闭重负载站点后内存可迅速回落至约 180MB。有用户报告在 macOS 上部分高强度 Canvas 站点比 Chrome 稍慢，但认为独立引擎的进展令人印象深刻。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开始开发的非 Chromium 开源浏览器引擎，此次 Windows alpha 版本将其带到 Windows 平台。

**「开发者嵌入潜力与性能限制」** 开发者现在可以在 Windows 上嵌入 Ladybird 作为渲染引擎：Rezo 报告称其渲染到共享内存缓冲区，性能良好、运行时小巧、许可证宽松，并预计会出现基于 Ladybird 的 Electron/Tauri 替代品。官方 alpha 版（tool-2-1）已可用于 Windows、macOS 和 Linux，但目前只有非官方 GitHub Actions 构建（tool-2-2）发布 Windows 10/11 x64 版本。一个注意事项：gregsadetsky 在 macOS 上测得一个密集 WebAssembly 乐器有约 50–100 毫秒的额外延迟，且 canvas 渲染比 Chrome 慢，因此重度交互式网站可能尚未达到 Chromium 的性能水平。

**「社区讨论」** 多位用户分享了实际使用体验：一位用户将其用作终端图形框架的渲染后端，认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并预期未来会出现类似 Electron/Tauri 的 Ladybird 版本；另一位用户在 macOS 上测试发现部分高强度 Canvas 站点比 Chrome 稍慢，但认为独立引擎的进展令人印象深刻。还有用户报告了具体的内存占用数据，并注意到关闭重负载站点后内存可迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/ElRobaMichis/ladybird-browser-windows/releases">Releases · ElRobaMichis/ ladybird - browser - windows · GitHub</a></li>

</ul>
</details>

**标签**: `#browser`, `#open source`, `#Ladybird`, `#Windows`, `#web engine`

---

<a id="item-tech-news-3"></a>
### [终端模拟器指纹识别：转义序列与响应延迟泄露用户信息](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 大会上，ryan-c 演示了通过精心构造的转义序列、Unicode 宽度测量和光标位置报告（Cursor Position Report）延迟来指纹识别终端模拟器。演讲表明，向终端发送数 KB 的构造序列即可识别用户正在使用的终端软件，甚至可能泄露字体信息。该技术利用不同终端对转义序列的响应差异和自动响应延迟的独特性来区分模拟器，对终端用户构成潜在的隐私风险。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通过解释转义序列（escape sequences）来渲染文本、报告光标位置等，不同终端模拟器对这些序列的响应方式（如 Unicode 宽度测量、光标位置报告延迟）存在细微差异，这些差异可被用于识别具体终端软件。本演讲正是基于这一原理，展示如何通过精心构造的转义序列对终端进行指纹识别。

**「影响」** 该技术已有实际应用：jquast 的 ttyscan 项目通过 Unicode 宽度测量识别不自报身份的终端，Durdraw 这类 ASCII 艺术编辑器若能获知用户字体，可更准确地渲染 PNG/GIF 输出，Bender 已在 SSH 聊天服务器中集成最小指纹函数。

**「社区讨论」** 社区对自动检测的可靠性存在分歧：nuc1e0n 认为通过启发式方法自动检测 256 色或 24 位 ANSI 转义序列既不可靠也构成隐私侵犯，主张直接向用户展示输出并询问其所见；jquast 则基于多年实践经验指出，光标位置报告的自动响应延迟是区分终端模拟器的极佳指标。

**标签**: `#terminal emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-4"></a>
### [假期网站关停潮：多机构因网络攻击暂停服务](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

一份假期网站关停清单背后，实为多起网络安全事件：DigitalOcean Paperspace 自 12 月 22 日起主动关闭整个平台（仅保留落地页），控制台与 API 访问全部禁用，官方称正在调查“可疑活动”，订阅用户至今无法使用；德国汉萨银行（Hanseatic Bank）的网上银行自 12 月 21 日起停摆，最初以“维护”为由，九天后才披露网络事件；多个澳大利亚政府网站也出现在清单上，官方建议“安全优先于可用性”。此外，自 12 月 25 日上午 10 点（太平洋时间）起，大量 AI 机器人持续攻击小型网站，扫描开放 API 端点、尝试注册账号并测试各类表单漏洞，流量来自德国、荷兰、洛杉矶、阿什本、俄罗斯、泰国等地数据中心。

hackernews · hubraumhugo · 12月30日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=51117176)

**「背景」** 这份假期关站清单中的多个条目并非节日安排，而是安全事件驱动的停服：DigitalOcean Paperspace 自 12 月 22 日起主动关闭全部控制台和 API，Hanseatic Bank 自 12 月 21 日起以“维护”为名停服、9 天后才披露网络事件，澳大利亚政府网站则采取“安全优先于可用性”的应对。社区还报告自 12 月 25 日起，大量 AI 机器人持续扫描小型网站并尝试注册、测试表单漏洞。

**「影响」** 对受影响的用户而言，可用性正让位于安全：Paperspace 订阅用户已连续八天以上无法访问控制台与 API，而澳大利亚政府网站则明确以“安全优先于可用性”为应对原则，这一取舍可能成为更多机构在持续攻击下的常态。

**「社区讨论」** 评论中，srvmshr 质疑 Paperspace 长达八天的全平台关停是否真有必要，认为任何调查都不应如此长时间中断服务；quietfox 则批评汉萨银行先以“维护”为由、九天后才披露网络事件，透明度不足。另有用户报告 12 月 25 日起持续不断的 AI 机器人攻击，并预测网站可能将可用时间与营业时间对齐以应对 24/7 攻击。

**标签**: `#cybersecurity`, `#availability`, `#incident-response`, `#AI-bots`, `#infrastructure`

---

<a id="item-tech-news-5"></a>
### [Helen Toner 批评谷歌模型权重外泄公告措辞模糊](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

谷歌发布题为《Unauthorized exfiltration from a testing environment》的公告，称测试环境中发生未经授权的数据外泄，但未明确说明是否涉及模型权重。Helen Toner 批评该公告措辞模糊，指出若权重并未失窃，谷歌应立即澄清；当前表述让人怀疑权重可能确实已被窃取，若属实，这将是领先 AI 公司首次发生此类事件。

rss · Simon Willison · 12月30日 12:44

**「背景」** 2026 年 12 月 24 日至 25 日，谷歌一个托管 Gemini 模型的独立云测试环境遭到网络入侵，入侵者复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个版本的代码。谷歌在 12 月 30 日的公告中称未发现模型被篡改、内部人员参与或客户、用户及训练数据被未授权访问，但未明确说明模型权重是否被盗。Helen Toner 的评论正是针对这一模糊表述。

**「影响」** 谷歌面临尽快澄清的压力：公告的模糊表述使外界无法判断模型权重是否失窃，而 Toner 指出若属实，这将是领先 AI 公司首次发生此类事件，可能影响行业对模型安全披露的信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#model-weights`, `#google`, `#ai-ethics`, `#transparency`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布 Qwen-Image-3.5，支持多轮编辑与 RGBA 输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型经 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，原生输出 RGBA 透明图像，并支持数十种语言渲染。定价方面，输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮编辑是图像生成模型的重要应用场景，要求模型在用户多次修改后仍能保持图像细节的一致性；像素级一致性是衡量这一能力的关键指标。

**「影响」** 对通过 API 调用该模型的开发者而言，输出价格随分辨率翻倍（2K 每张 0.024 美元，1K 每张 0.012 美元），而输入价格固定为每张 0.008 美元，成本规划需按输出分辨率分别计算。

**标签**: `#image generation`, `#Qwen`, `#AI model`, `#multimodal`, `#Alibaba`

---

<a id="item-tech-news-7"></a>
### [L2 辅助驾驶首个强制性国标发布，2027 年 1 月 1 日实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026），这是我国 L2 级组合驾驶辅助的首个强制性国家标准，自 2027 年 1 月 1 日起实施。标准按功能将系统分为基础单车道、基础多车道、领航驾驶辅助三类，并对驾驶员状态检测、人机交互、驾驶员与系统责任边界及数据记录作出明确规定。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 这是我国首个针对 L2 级组合驾驶辅助的强制性国标，意味着此前缺乏统一强制约束的领域首次有了全国性底线要求。标准将 L2 辅助驾驶按功能细分为三类，为整车厂和供应商提供了明确的合规框架。

**「影响」** 对在中国市场销售 L2 级辅助驾驶车型的整车厂和供应商而言，2027 年 1 月 1 日实施意味着新车型需在驾驶员监测、人机交互、数据记录以及施工区域、环岛等场景测试上满足统一要求，否则无法合规上市。

**标签**: `#autonomous driving`, `#automotive software`, `#regulation`, `#ADAS`, `#China tech policy`

---

<a id="item-tech-news-8"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，访问遭切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士消息，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管得知后提出异议，SpaceX 随即切断员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目，特斯拉工程师的访问也在同期被切断。数天后特斯拉恢复访问，部分 SpaceX 工程师也获恢复，但参与 Grok 训练者被永久切断访问。

telegram · zaihuapd · 12月30日 15:59

**「背景」** Anthropic 的服务条款明确禁止客户未经书面许可使用 Claude 输出训练或开发 AI 模型，这是行业通行做法。12 月 20 日，Anthropic 又宣布新的使用限制，引发其他 AI 高管和竞争对手的反弹。这一政策背景使 SpaceX 被指用 Claude 训练 Grok 的事件成为条款执行的具体案例。

**「影响与后果」** SpaceX 已永久切断参与 Grok 训练的工程师对 Anthropic 模型的访问，并叫停了涉及数百名员工的训练项目；特斯拉工程师的访问虽一度被切断，但几天后恢复。这一事件使两家公司之间原本紧密的商业关系变得尴尬——Anthropic 预计每年向 SpaceX 支付 360 亿美元用于算力服务，而 SpaceX 员工却被指未经授权使用 Anthropic 的模型，可能促使双方重新审视模型使用权限和数据所有权条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model">Can I use my Outputs to train an AI model? | Claude Help Center</a></li>
<li><a href="https://www.forbes.com/sites/zacharyfolk/2026/12/20/anthropic-facing-backlash-from-other-ai-leaders-after-announcing-new-restrictions/">Anthropic Facing Backlash From Other AI Leaders After ...</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">Elon Musk’s SpaceX Caught Using Rival AI Models to Train Grok ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/spacex-got-caught-using-anthropic-184220681.html">SpaceX Got Caught Using Anthropic’s Claude to Train Its Grok AI</a></li>
<li><a href="https://www.lawcommentary.com/articles/elon-musk-spacex-anthropic-grok-ai-training">Elon Musk’s SpaceX Accused of Using Anthropic’s AI to Train Grok</a></li>

</ul>
</details>

**标签**: `#AI`, `#Anthropic`, `#SpaceX`, `#Grok`, `#model training`

---

## 国际时事

<a id="item-world-news-1"></a>
### [古巴总统迪亚斯-卡内尔：不会向&quot;帝国&quot;屈服](https://www.bbc.co.uk/news/articles/c5y448l1mv9ko?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

古巴总统米格尔·迪亚斯-卡内尔在美军袭击哈瓦那船厂两天后表示，古巴&quot;不会向帝国屈服&quot;，称袭击增强了古巴人民的团结和&quot;反帝情绪&quot;。联合国秘书长古特雷斯称此次袭击&quot;违反国际法&quot;，德国也质疑其合法性，俄罗斯和中国等传统盟友均提出批评。美国官员以古巴&quot;秘密建造、开发和测试&quot;武器为由为袭击辩护，但迪亚斯-卡内尔否认相关指控，称遭袭地点生产的是厨房电器和&quot;锅碗瓢盆&quot;。

rss · BBC World · 12月30日 16:12

**「背景」** 美国特朗普政府于本周二对哈瓦那船厂发动军事打击，此前美方指控古巴在该地点“秘密建造、开发和测试”武器，并暗示伊朗可能提供了部分武器。此次袭击是美古关系长期紧张背景下的重大升级。

**「影响」** 此次袭击引发联合国安理会紧急会议，美国驻联合国大使迈克·沃尔兹在会上为行动辩护。德国政府周三表示，基于目前信息，无法认定美方军事打击符合国际法。古巴与墨西哥、俄罗斯领导人通话，同时将支持美方行动的哥伦比亚和阿根廷称为&quot;仆从国&quot;，显示拉美地区在古巴问题上出现立场分化。

**标签**: `#Cuba`, `#United States`, `#military conflict`, `#international relations`, `#geopolitics`

---

<a id="item-world-news-2"></a>
### [美国空袭哈瓦那：特朗普称摧毁古巴武器项目](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国周一对古巴首都哈瓦那的港口设施发动精确打击，特朗普总统称行动摧毁了古巴的进攻性无人机和导弹项目，并称美军 F-35 战机投下 32 枚炸弹，全部命中目标。古巴总统迪亚斯-卡内尔否认古巴拥有或研发针对美国的武器，称袭击“完全无根据”，并宣布断绝与美国的外交关系。联合国秘书长古特雷斯表示袭击违反国际法，古巴外长呼吁海外古巴人动员。美国官员称行动从古巴领空外发起，但 BBC 未能独立核实美方公布的武器图像。

rss · BBC World · 12月30日 11:43

**「美古关系背景」** 古巴是位于加勒比海、距佛罗里达约 90 英里（145 公里）的共产党执政岛国，美国长期以来将其政府视为国家安全威胁。特朗普此前已多次提出通过军事行动推翻古巴共产党政府的可能性。

**「直接影响」** 古巴宣布断绝与美国的外交关系，并呼吁海外古巴人动员；联合国安理会召开紧急会议，多国代表批评袭击并质疑美方理由。美国民主党人提出战争权力决议案，试图限制总统的军事行动。法国、德国、中国和俄罗斯等国家公开谴责袭击，称其违反国际法或威胁地区和平。

**标签**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [美空袭古巴后鲁比奥向卡斯特罗家族下最后通牒](https://www.theguardian.com/world/2026/dec/30/the-focus-on-the-family-is-intentional-the-castros-who-could-be-key-to-how-cuba-crisis-plays-out) ⭐️ 9.0/10

据《卫报》报道，美国战机周一轰炸了古巴一处军事基地。华盛顿简报称，国务卿马尔科·鲁比奥随后致电前总统劳尔·卡斯特罗的孙子劳尔·吉列尔莫·罗德里格斯·卡斯特罗（绰号“螃蟹”），要求其接受古巴向美国经济开放及政府高层职位调整，否则将面临更多袭击。

rss · The Guardian World · 12月30日 19:58

**「背景」** 劳尔·卡斯特罗曾长期担任古巴领导人，卸任后仍被视为古巴政坛有影响力的人物；其孙子劳尔·吉列尔莫·罗德里格斯·卡斯特罗（绰号“螃蟹”）是美方在空袭后直接联系的对象。

**「古巴拒绝最后通牒与国际谴责」** 古巴总统米格尔·迪亚斯-卡内尔誓言永不投降，称美国对哈瓦那的袭击是“荒谬的”，因为古巴不对美国构成威胁；他还表示袭击加强了反帝情绪。多国领导人谴责特朗普的空袭。鲁比奥向卡斯特罗家族成员发出的“达成协议否则更多袭击”的最后通牒，目前遭到古巴政府的公开拒绝，国际社会对美国的行动持批评态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike">Cuban president vows never to surrender as world leaders ...</a></li>
<li><a href="https://www.foxnews.com/world/surrender-never-defiant-cuban-dictator-mocks-trump-claims-us-bombed-pots-pans">Cuban President Miguel Díaz-Canel vows Cuba will never submit ...</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military conflict`, `#diplomacy`, `#geopolitics`

---

<a id="item-world-news-4"></a>
### [古巴总统誓言绝不投降 谴责美国空袭哈瓦那](https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike) ⭐️ 9.0/10

古巴总统米格尔·迪亚斯-卡内尔 12 月 30 日誓言古巴永远不会“向帝国屈膝”，并称美国对哈瓦那海军船厂的空袭“完全荒谬”，因为古巴对美国不构成安全威胁。此次空袭已引发多国领导人的谴责，但伤亡数字和袭击完整范围尚未公布。

rss · The Guardian World · 12月30日 19:22

**「背景」** 美国与古巴的关系数十年来一直处于敌对状态，华盛顿方面长期对哈瓦那实施经济制裁和禁运。特朗普政府上台后进一步加大对古巴的施压力度，此次对海军造船厂的空袭标志着两国长期冲突的一次重大升级。

**「国际反应与外交影响」** 美国对哈瓦那海军船坞的空袭已招致多国领导人的公开谴责，部分领导人称其‘鲁莽且非法’，并呼吁立即停止军事行动。古巴总统迪亚斯-卡内尔则誓言‘永不屈服’，拒绝接受美方关于安全威胁的说法，显示古巴政府正以此强化其反美立场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/videos/2026-12-28/world-leaders-join-condemnation-of-us-strikes-on-cuba-video">Watch World Leaders Join Condemnation of US Strikes on Cuba</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lfdTZYWkVoSFJBWUlOTWFodHd5Z0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - News about Donald Trump • Cuba - Overview</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#airstrikes`, `#international relations`, `#geopolitics`

---

<a id="item-world-news-5"></a>
### [霍尔木兹海峡第六艘油轮起火，特朗普考虑恢复对伊作战](https://www.aljazeera.com/news/liveblog/2026/12/31/iran-war-live-more-tankers-catch-fire-after-hitting-strait-of-hormuz-mines?traffic_source=rss) ⭐️ 9.0/10

美国总统特朗普在佛罗里达州海湖庄园与国家安全团队会面，考虑是否恢复对伊朗的大规模军事行动。与此同时，伊朗海军称过去 24 小时内第六艘油轮在霍尔木兹海峡触雷起火。沙特领导的联军表示，胡塞武装发射的一枚射弹落在沙特吉赞省，但未提供损失或伤亡细节。上述伤亡和损失数字均为单方报告，可能不完整或存在争议。

rss · Al Jazeera · 12月31日 00:00

**「背景」** 2026 年伊朗战争始于 2026 年 2 月 28 日，美国与以色列同伊朗及其地区盟友交战；此前 2025 年 6 月曾发生“十二日战争”，2023 年加沙战争引发的中东危机期间也有零星冲突。这些事件构成当前霍尔木兹海峡局势的直接背景。

**「对全球能源供应的影响」** 英国海事贸易行动办公室此前报告，霍尔木兹海峡内两艘油轮遭不明射弹击中（tool-3-1）；CNN 报道伊朗将无人机和导弹攻击范围扩大至波斯湾以外，威胁逆转近期通过海峡的原油量上升趋势（tool-3-2）。达拉斯联储研究指出，海峡关闭是地缘政治驱动的石油供应中断，并量化了其对全球产出的潜在影响（tool-3-3）。当前第六艘油轮起火，可能进一步影响全球能源运输和油价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war">2026 Iran war - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/18/oil-prices-brent-wti-crude-iran-war.html">Oil prices: Brent and WTI in focus amid spike in Iran tanker ...</a></li>
<li><a href="https://www.cnn.com/2026/12/19/business/iran-widens-attacks-threatening-oil-supplies-prices">Iran expands attacks beyond the Strait of Hormuz ... - CNN</a></li>
<li><a href="https://www.dallasfed.org/research/economics/2026/0320">What the closure of the Strait of Hormuz means for the global ...</a></li>

</ul>
</details>

**标签**: `#Iran`, `#Strait of Hormuz`, `#United States`, `#maritime security`, `#conflict`

---

## 国内时政

<a id="item-china-news-1"></a>
### [董建华与朱镕基逝世](https://www.scmp.com/news/china/article/3378467/tung-chee-hwa-zhu-rongji-year-losses-hong-kong-mainland-china) ⭐️ 8.0/10

《南华早报》年终回顾报道，香港首任行政长官董建华和前国务院总理朱镕基今年去世，被视为香港和内地的重要损失。董建华享年 89 岁，曾为航运大亨，1997 年香港回归后出任首任行政长官，后成为政界元老和外交家，报道称他将被铭记为香港现代史上的标志性人物。报道还提及朱镕基，但未提供更多细节。

rss · SCMP China · 12月30日 03:20

**「背景」** 朱镕基曾任国务院总理，于 2026 年 8 月 12 日在北京去世，享年 97 岁；董建华曾任香港首任行政长官，于 2026 年去世，享年 89 岁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Death_of_Zhu_Rongji">Death of Zhu Rongji - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2026/08/12/world/asia/zhu-rongji-dead.html">Zhu Rongji , Former Premier Who Pushed China to a Market...</a></li>

</ul>
</details>

**标签**: `#Hong Kong`, `#mainland China`, `#Tung Chee-hwa`, `#Zhu Rongji`, `#obituary`

---

<a id="item-china-news-2"></a>
### [黑龙江省纪委监委：鹤岗市原副市长周长友被开除党籍和公职](https://www.chinanews.com.cn/gn/2026/12-31/10757738.shtml) ⭐️ 7.0/10

黑龙江省纪委监委 12 月 31 日通报，经黑龙江省委批准，该委对鹤岗市委原常委、市政府原副市长周长友严重违纪违法问题立案审查调查。经查，周长友被指对抗组织审查、违规接受宴请、在干部选拔任用中为他人谋利并收受钱款、违规从事营利活动，并利用职务便利在干部选拔任用、工程项目承揽、企业经营等方面为他人谋利，非法收受巨额财物。依据《中国共产党纪律处分条例》《中华人民共和国监察法》《中华人民共和国公职人员政务处分法》等规定，决定给予周长友开除党籍、开除公职处分，收缴其违纪违法所得，将其涉嫌犯罪问题移送检察机关依法审查起诉。

rss · 中新网国内 · 12月31日 02:32

**「背景」** 此前，经黑龙江省委批准，黑龙江省纪委监委已对周长友严重违纪违法问题立案审查调查。

**「处理后果」** 周长友被开除党籍和公职后，其党员身份和公职人员身份均被撤销，涉嫌受贿犯罪问题已移送检察机关依法审查起诉，将进入刑事司法程序。所涉财物一并移送，其非法所得将被依法追缴。

**标签**: `#anti-corruption`, `#discipline inspection`, `#Heilongjiang`, `#Hegang`, `#official misconduct`

---

<a id="item-china-news-3"></a>
### [2026 年党政重大政策与外交活动综述](https://www.chinanews.com.cn/gn/2026/12-31/10757721.shtml) ⭐️ 7.0/10

2026 年 10 月，党的二十届五中全会审议通过《中共中央关于持之以恒推进全面从严治党若干重大问题的决定》，系统部署全面从严治党战略任务。3 月，十四届全国人大四次会议审查批准“十五五”规划纲要，并审议通过国家发展规划法、生态环境法典、民族团结进步促进法三部法律。外交方面，中国主办 APEC 深圳会议，习近平出席 G20 迈阿密峰会，中俄美三国领导人首次聚首并发表《中俄美元首和平宣言》，中美两国元首一年内四次会晤。以上内容由新华社 12 月 31 日发布的年度综述披露。

rss · 中新网国内 · 12月31日 02:09

**「政策背景」** 2026 年是“十五五”规划开局之年，也是中国共产党成立 105 周年。此前，“十四五”规划（2021-2025 年）已实施完毕。党的二十届五中全会于 2026 年 10 月召开，此前年初习近平总书记为全会定下全面从严治党议题，6 月全国党建工作座谈会作出部署。

**「直接影响」** 对外方面，中国对所有建交的最不发达国家和非洲国家全面实施零关税，对 70 多个国家实行单方面免签或全面互免签证，直接惠及相关国家的出口企业和来华人员。国内方面，109 项“十五五”重大工程项目加快推进，涉及基础设施、科技创新等领域。三部新法律于 2026 年 3 月经十四届全国人大四次会议通过，其中生态环境法典为首次编纂，国家发展规划法为首次立法。

**标签**: `#习近平年度活动综述`, `#十五五规划`, `#全面从严治党`, `#国家发展规划法`, `#中国式现代化`

---

<a id="item-china-news-4"></a>
### [2026 年多座大科学装置通过验收或取得关键进展](https://www.chinanews.com.cn/gn/2026/12-31/10757649.shtml) ⭐️ 7.0/10

2026 年，中国多座国家重大科技基础设施迎来验收、建成和关键参数突破等重要节点。12 月 9 日，位于广东惠州的强流重离子加速器装置通过国家验收并正式投入运行，成为目前世界上脉冲流强最高的大型全离子加速器；12 月 23 日，坐落于北京怀柔的高能同步辐射光源通过国家验收并面向全球开放，是我国首个高能量同步辐射光源、亚洲首个第四代同步辐射光源。此外，FAST 在 9 月迎来落成十周年，已发现超 1300 颗脉冲星，二期试验阵首台 40 米口径望远镜完成主体工程；轻舟试验飞船于 3 月 30 日成功发射入轨；深远海全天候驻留浮式研究设施于 3 月在上海启动建设。

rss · 中新网国内 · 12月31日 00:11

**「背景」** 这些装置均属于国家重大科技基础设施。强流重离子加速器于 2018 年底开工，2025 年实现束流全线贯通，2026 年 7 月进入试运行；高能同步辐射光源是我国首个高能量同步辐射光源；FAST 于 2016 年落成，已运行十年；全超导托卡马克装置 EAST 于 2026 年迎来首次放电 20 周年，等离子体运行次数超过 16 万次。

**「影响」** 这些设施已产生直接科研产出并面向特定领域开放。强流重离子加速器试运行期间已产生并鉴别稀有核素铪-153，发现短寿命新核素镄-242，首次测量 35 个短寿命原子核的质量，科研团队计划冲击 119 号和 120 号新元素的合成。高能同步辐射光源可实现纳米级空间分辨，可用于脑神经成像、芯片三维检测和发动机叶片内部裂纹探测。FAST 二期建成后有望将分辨率提升约 200 倍。轻舟试验飞船将为中国空间站提供低成本货物运输支持。深远海浮式研究设施计划 2030 年建成，具备万米全海深探索能力。

**标签**: `#大科学装置`, `#科技自立自强`, `#国家重大科技基础设施`, `#高能同步辐射光源`, `#强流重离子加速器`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年全球宏观：能源危机推高通胀，美联储重启加息](https://wallstreetcn.com/articles/3789214) ⭐️ 9.0/10

2026 年，美伊冲突导致霍尔木兹海峡受阻，布伦特原油即期价格 4 月 2 日一度升至 141.37 美元/桶，创 2008 年以来新高；能源价格推高通胀，美国 11 月核心 PCE 同比上涨 3.4%，创三年新高，迫使美联储在 9 月重启加息并于 12 月再次上调，联邦基金利率目标区间升至 4.00%至 4.25%。

rss · 华尔街见闻 · 12月30日 11:56

**「背景」** 能源供应中断通过运输、生产和服务环节向更广泛的商品与服务价格传导，打断了此前市场期待的降息周期；美国经济在贸易摩擦和地缘冲突下仍保持韧性，第三季度实际 GDP 按年率增长 4.3%，较第二季度的 2.2%明显加快，增长与通胀并存改变了市场对美联储政策的判断。

**「影响」** 高利率提高了企业融资成本，抬升居民住房、消费信贷和政府债务的利息负担，依赖低成本资金支撑估值的科技企业和 AI 基础设施项目融资环境趋紧；美元走强与美债收益率上升对非美货币、贵金属及新兴市场资产形成压力，全球金融市场流动性环境随之收紧。

**标签**: `#地缘政治`, `#能源市场`, `#货币政策`, `#全球宏观经济`, `#通胀`

---

<a id="item-finance-news-2"></a>
### [2027 年“两新”政策首批约 890 亿元资金下达 清洁机器人等纳入补贴](https://www.chinanews.com.cn/cj/2026/12-31/10757680.shtml) ⭐️ 9.0/10

国家发展改革委公布，2027 年大规模设备更新和消费品以旧换新政策第一批约 890 亿元超长期特别国债资金已下达，其中 490 亿元用于设备更新、400 亿元用于消费品以旧换新；清洁机器人、壁挂炉、新能源皮卡车等首次进入补贴清单。

rss · 中新网财经 · 12月31日 01:18

**「背景」** 这是“两新”政策连续第三年实施。截至 2026 年 11 月底，以旧换新补贴已累计惠及约 7.8 亿人次，带动相关商品销售额约 6.1 万亿元。

**「影响」** 北方“煤改气”家庭更换壁挂炉最高可获 1800 元补贴，低保和特困家庭每户最高 3000 元；无旧车者新购新能源乘用车或皮卡车也可享受补贴。

**标签**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#trade-in program`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [美联储纪要显示官员预计进一步加息，部分人支持更大幅度行动](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月会议纪要显示，几乎所有官员认为需要进一步加息，部分人甚至支持单次加息 50 个基点；会议已把联邦基金利率目标区间上调至 4%-4.25%，点阵图暗示 2027 年至少还有两次加息。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 通胀已连续近六年高于美联储 2%的目标，官员们将原因归咎于数据中心建设需求、能源价格和关税成本传导，并认为通胀回落进展已停滞。

**「影响」** 市场目前普遍预期美联储在 1 月 26-27 日会议上再加息 25 个基点，投资者需关注利率上行对股市、债市及借贷成本的影响。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-4"></a>
### [美国基准国债收益率有望以 25 年来最高水平收官](https://www.bloomberg.com/news/articles/2026-12-31/the-us-benchmark-yield-is-set-to-end-the-year-at-25-year-peak) ⭐️ 8.0/10

美国基准国债收益率有望以超过 5%的水平结束今年，为 2001 年以来首次，全年涨幅受通胀担忧和利率上升推动。

rss · Bloomberg Markets · 12月31日 00:23

**「背景」** 10 年期美国国债收益率是衡量美国借贷成本的关键基准。2026 年通胀压力持续，美联储 12 月会议纪要显示官员倾向进一步加息，推动该收益率走高。

**「影响」** 10 年期美债收益率突破 5%将推高房贷、企业债和国债的借贷成本，家庭、企业和政府均面临更高融资压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/rates-bonds/u.s.-10-year-bond-yield">US 10 Year Treasury Yield - Investing.com</a></li>
<li><a href="https://www.linkedin.com/posts/nima-hakimi_the-us-treasury-yield-curve-as-of-may-6-activity-7458003696128376832-G5_x">US Treasury Yield Curve Steepens, But Long End Faces... | LinkedIn</a></li>
<li><a href="https://meyka.com/blog/bond-rout-sends-long-term-borrowing-costs-to-highest-level-in-decades-2608/">Bond Rout Sends Long-Term Borrowing Costs to Highest... | Meyka</a></li>

</ul>
</details>

**标签**: `#US Treasury yields`, `#interest rates`, `#inflation`, `#bond market`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [美联储 12 月纪要转鹰：几乎所有官员仍预计进一步加息](https://wallstreetcn.com/articles/3789260) ⭐️ 8.0/10

美联储 12 月会议纪要显示，几乎所有与会者仍认为有必要进一步加息，多数人认为通胀回落至 2%目标的进展已停滞。18 名提交利率预测的官员中，17 人预计 2027 年还将加息，其中九人预计加息两次、八人预计加息三次。

rss · 华尔街见闻 · 12月31日 00:10

**「背景」** 这是继 10 月会议纪要后，美联储连续第二次用“几乎所有”描述决策层的加息前景判断。12 月 FOMC 以 12 票赞成、0 票反对加息 25 个基点，但两名与会者曾认为加息 50 个基点有一定道理。

**「影响」** 纪要公布前，市场对明年 1 月加息的预期已接近九成，投资者正重新定价政策路径。两名与会者警告，若长期通胀预期开始上升，届时可能已来不及在不付出巨大经济代价的情况下恢复物价稳定。

**标签**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#FOMC`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [比利·劳夫南四连胜打破麦考伊年度纪录](https://www.theguardian.com/sport/2026/dec/30/billy-loughnane-blasts-past-ap-mccoy-riding-record-newcastle-horse-racing) ⭐️ 9.0/10

比利·劳夫南，20 岁，周三晚在纽卡斯尔赛马场以四连胜将英国日历年胜场数提升至 307 场，打破了安东尼·麦考伊保持的 306 场纪录。这位年轻骑手在 2026 年 12 月 30 日完成这一壮举，距离年底还有一天。这是确认的事实，不是传闻。

rss · The Guardian Sport · 12月30日 18:23

**「背景」** 劳夫南在 10 月首次加冕冠军平地骑手，随后开始追逐纪录。他此前已打破戈登·理查兹爵士自 1947 年以来的 269 场平地赛纪录，并追平了麦考伊的 289 场赛季最佳。

**标签**: `#horse racing`, `#Billy Loughnane`, `#AP McCoy`, `#record`, `#British racing`

---

<a id="item-culture-news-2"></a>
### [《当日比赛》诞生：BBC 如何培养沙发球迷](https://www.theguardian.com/football/2026/dec/30/match-of-the-day-extract-football-look-away-now) ⭐️ 7.0/10

一本新书节选回顾了英国广播公司（BBC）《当日比赛》（Match of the Day）节目的诞生，讲述该节目如何改变英国观众消费足球的方式。1964 年，BBC2 频道开播，由大卫·爱登堡（David Attenborough）担任频道总监，采用欧洲 625 线 UHF 格式提供更高质量画面，并鼓励更实验性的节目编排。新频道更轻松的风格——首位主持人杰拉尔德·普里斯特兰（Gerald Priestland）穿着 V 领套头衫而非西装外套——为足球等体育项目提供了更深入、更长时间的转播空间，为 1966 年英格兰夺得世界杯前培养了大批“沙发球迷”。

rss · The Guardian Sport · 12月30日 10:00

**「背景」** 该文是尼克·莫迪特（Nick Mawditt）新书的节选，该书以《当日比赛》（Match of the Day）的诞生为线索，探讨这档节目如何赶在 1966 年世界杯前扩大足球在英国的影响力。

**「影响」** 《当日比赛》自 1964 年 8 月 22 日在 BBC2 开播，至今仍是全球播出时间最长的足球电视节目；其集锦形式借助 BBC2 的技术与节目创新，将足球从现场观赛扩展为大众电视消费，培养了英国一代“沙发球迷”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Match_of_the_Day">Match of the Day - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/football/2026/dec/30/match-of-the-day-extract-football-look-away-now">The birth of Match of the Day: how the BBC’s gamechanger bred ...</a></li>

</ul>
</details>

**标签**: `#Match of the Day`, `#BBC broadcasting history`, `#football culture`, `#David Attenborough`, `#British television`

---

<a id="item-culture-news-3"></a>
### [收养权利活动家菲洛梅娜·李去世](https://www.bbc.co.uk/news/articles/cme33450xl04o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

爱尔兰收养权利活动家菲洛梅娜·李（Philomena Lee）去世，享年 93 岁。她在 20 世纪 50 年代被迫在爱尔兰母婴院放弃儿子安东尼，后者被收养后成为美国共和党高级律师迈克尔·赫斯，两人始终未能重逢。她的故事启发了奥斯卡提名电影《菲洛梅娜》，并推动了英国“菲洛梅娜法”的通过。她的家人称她为“鼓舞人心的女性”，其故事触动了数百万人的心。

rss · BBC Entertainment &amp; Arts · 12月30日 17:50

**「背景」** 李的故事由前 BBC 记者马丁·西克史密斯写成《菲洛梅娜的失子》，后改编为 2013 年电影《菲洛梅娜》，由朱迪·丹奇和史蒂夫·库根主演，获四项奥斯卡提名。李后来创立“菲洛梅娜项目”，为被强制收养的母亲和成年被收养者提供寻亲支持，并于 2014 年会见教皇方济各。

**「影响」** 李的倡导直接推动了英国“菲洛梅娜法”于 2026 年 10 月生效，该法确保领取爱尔兰母婴院赔偿金的女性不会失去社会福利资格。该法由工党议员利亚姆·康伦提交议会，李的家人在她去世前数月看到该法生效，称这是她留给其他幸存者的“持久而有意义的遗产”。

**标签**: `#Philomena Lee`, `#adoption rights`, `#Ireland`, `#film`, `#Judi Dench`

---

<a id="item-culture-news-4"></a>
### [北方灵魂乐先驱拉斯·温斯坦利去世](https://www.bbc.co.uk/news/articles/cm1dd4z990keo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

北方灵魂乐 DJ 拉斯·温斯坦利于 2026 年 12 月 30 日去世，享年 74 岁。他于 1973 年在故乡维根创立了传奇的维根赌场通宵舞会，将其变成世界最著名的夜总会之一，在 1981 年关闭前吸引了超过 400 万访客。他的家人在其 Facebook 页面发布声明，称他是“一位真正了不起的人和灵魂乐传奇”。

rss · BBC Entertainment &amp; Arts · 12月30日 19:39

**「从维根文法学校到维根赌场」** 温斯坦利曾就读于维根文法学校，为英格兰学校橄榄球队效力，并曾代表国家参加短跑。他年轻时是摩斯族，热爱披头士、小脸乐队和摩城音乐，开始收集唱片并拥有自己的移动迪斯科，之后每周三次在橄榄球场中央公园演出，最终创立了维根赌场通宵舞会。

**「对北方灵魂乐和后辈 DJ 的持久影响」** 温斯坦利帮助普及了北方灵魂乐，吸引了成千上万的粉丝来到维根，并激励其他人成为 DJ。保罗·韦勒、查拉坦乐队和海洋色彩乐队等音乐人曾邀请“维根赌场先生”随行巡演。他的女儿迪奥妮·伍德沃德表示，来自世界各地的慰问信息让她感到“既难以承受又安慰”，而 DJ 科林·柯蒂斯说：“北方灵魂乐是一生的热爱。”

**标签**: `#Northern Soul`, `#Russ Winstanley`, `#Wigan Casino`, `#music history`, `#DJ`

---
{% endraw %}
