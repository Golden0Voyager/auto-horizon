---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [MiniMax 内部模型复刻闭源反编译软件，还原率超 90%](#item-tech-news-1) ⭐️ 9.0/10
2. [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](#item-tech-news-2) ⭐️ 8.0/10
3. [近 20 亿条凭据暴露于公开数据库](#item-tech-news-3) ⭐️ 7.0/10
4. [TrojanMaxxing：通过权重空间编程为视觉语言模型植入后门](#item-tech-news-4) ⭐️ 7.0/10
5. [从二进制重建 Borland DOS 编译器](#item-tech-news-5) ⭐️ 7.0/10
6. [DNA CODEC：活细胞中加密存储数字数据](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [英国拟要求流媒体用户缴纳 BBC 牌照费，最早 2028 年生效](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax 内部模型复刻闭源反编译软件，还原率超 90%](https://mp.weixin.qq.com/s/qUleB85D-VEQx4RO_Wfjsw) ⭐️ 9.0/10

MiniMax 11 月 28 日公布内部评估：其内部模型在隔离环境中自主调度 2000 个子智能体会话，生成约 200 万行 Rust 代码，复刻了一款知名闭源二进制反编译软件的大部分功能，重编译出的核心共享库与原版程序实现二进制级接口兼容。在 100 个虚拟化与混淆测试样本上，单次自主还原成功率为 70%，经 8 次采样并结合验证器反馈后升至 94%，VMProtect 3.x 与 Themida 保护的样本组还原率超过 90%。该结果由公司自行报告且属实验性验证，目标软件未具名，生成代码距脱离原版宿主做出商业级产品仍有巨大差距。

telegram · zaihuapd · 11月29日 05:11

**「背景」** 在逆向工程领域，二进制反编译与软件保护长期处于攻防两端：反编译器负责把机器码还原为高级语言，而虚拟化与混淆（如 VMProtect、Themida）则旨在提高还原难度。MiniMax 此次评估把这一过程交给内部模型自主完成，在隔离环境中调度 2000 个子智能体会话，生成约 200 万行 Rust 代码和 1 万个测试用例，并借助验证器反馈迭代，使重编译出的核心共享库与原版程序达到二进制级接口兼容。

**「影响」** 该评估对依赖代码混淆与虚拟化保护的软件开发者构成直接警示：MiniMax 称软件行业需尽快研发新的保护技术，并正审慎考虑在正式发布版中限制或移除端到端软件克隆能力。由于测试使用内部版本且未获独立验证，实际商业影响仍取决于后续发布策略。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cocoloop.cn/en/2026/11/minimax-binary-clone-rust/">MiniMax Model Writes 2M Lines of Rust to Clone a Decompiler</a></li>
<li><a href="https://finance.biggo.com/news/a4ec5134-61e7-4e6b-86c2-4473db5c739a">MiniMax Model Autonomously Rewrites 2 Million Lines of Rust ...</a></li>
<li><a href="https://todayforai.com/en/items/art-2516ad72-e6a">MiniMax Model Rewrites 2M Lines of Rust to Clone Closed ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#reverse engineering`, `#software security`, `#binary decompilation`, `#MiniMax`

---

<a id="item-tech-news-2"></a>
### [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 8.0/10

蚂蚁集团旗下 inclusionAI 以 MIT 许可证开源了 60 亿参数的视觉设计模型 Ming-Image-0.2-Design。新版改进了复杂构图、光照和文字渲染，可生成电商主图、UI 设计稿和空间效果图。在 Artificial Analysis 文生图榜单的初步评测中，该模型以 1095 Elo 位列开放权重模型首位。配套的分层模型计划于下周开源，可将人物图像按部件拆分为独立图层。

telegram · zaihuapd · 11月29日 13:08

**「背景」** 文生图模型的可商用性通常取决于许可证；MIT 许可证允许商用、修改和再分发。Artificial Analysis 文生图榜单是衡量开放权重模型性能的基准，本次 1095 Elo 的初步评测结果即来自该榜单。

**「影响」** 对于电商、UI 设计和空间设计从业者，MIT 许可证允许商业使用和修改，意味着可将 Ming-Image-0.2-Design 直接用于生成主图、设计稿和效果图，无需依赖专有工具或支付授权费用。

**标签**: `#open-source`, `#text-to-image`, `#AI model`, `#Ant Group`, `#visual design`

---

<a id="item-tech-news-3"></a>
### [近 20 亿条凭据暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 研究称，一个公开可访问的数据库包含近 20 亿条凭据。目前尚不确定这是新的数据泄露还是以往泄露数据的汇总，因此其新颖性存疑。对于用户而言，若这些凭据被复用，可能面临账户被接管的风险；但研究未提供数据库所有者或泄露时间等细节。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** ExpressVPN 研究员 Jeremiah Fowler 发现了一个未受保护的数据库，其中包含近 20 亿条凭据，包括密码、会话令牌、Cookie 和电子邮件登录信息。该数据集可能由多种恶意软件菌株收集而来，并可能曾是非法市场或研究数据库的一部分；其中包含大量 Gmail 账户（6.08 亿条）及其他 Google 服务（1.143 亿条）记录。这一发现表明，该数据库更可能是以往泄露数据的汇总，而非一次全新的独立入侵事件。

**「对用户的影响」** 近 20 亿条凭据暴露在公开可访问的数据库中，且未加密或受密码保护，这意味着受影响用户应假定其凭据已泄露并立即更换密码。由于其中包含超过 6.08 亿条与 Gmail 相关的记录，即使用户启用了双因素认证也可能不足以防卫；用户可关注该数据集是否被纳入 Have I Been Pwned 以便查询和补救。

**「社区讨论」** 有评论者质疑这是否为以往泄露数据的汇总，并询问该数据集能否被 Have I Been Pwned 收录；另有评论者引用 Wired 报道称 30 亿用户名和密码泄露，但这是相关背景而非确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Have_I_Been_Pwned?">Have I Been Pwned ? - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=50690043">Nearly 2 B credentials exposed in a publicly accessible database</a></li>
<li><a href="https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/">Massive Password Leak Exposes Nearly 2 Billion Login Records...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#credentials`, `#privacy`, `#security research`

---

<a id="item-tech-news-4"></a>
### [TrojanMaxxing：通过权重空间编程为视觉语言模型植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇 arXiv 预印本论文提出 TrojanMaxxing 技术，通过权重空间编程在视觉语言模型（VLM）中一次性植入后门，使模型在特定输入下产生攻击者预设的输出。该技术针对模型权重本身而非训练数据，但论文尚未经过同行评审，且社区对其是否属于传统意义上的后门存在争议。对于部署开源 VLM 的组织而言，该研究提示需要将模型权重视为不可信输入。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** 权重空间编程（Weight-Space Programming）将神经网络的权重视为可读写的程序，而非仅由优化器调参的黑盒；此前已有研究显示大语言模型能直接检查并改写另一网络的参数，并出现“权重空间错折叠”这类可在模型权重间传播的恶意软件概念。TrojanMaxxing 正是把这一思路用于视觉-语言模型，通过直接编辑权重植入后门。

**「影响与应对」** 社区评论指出，AI 模型应被视为与程序二进制同等的不可信对象：如果用户不会在计算机上运行未经验证的二进制，也不应运行未经验证的模型。这为组织部署开源 VLM 提出了具体的信任边界要求，即需对模型权重进行来源验证和审计。

**「社区讨论」** 评论者 jameshart 认为该技术并非传统意义上的后门，因为 VLM 对攻击者可控输入的反应本就不应被信任；而 meindnoch 则主张将 AI 模型视为程序二进制，未经验证的模型不应运行。这一分歧反映了社区对模型信任边界的不同理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight - Space Programming : LLMs can natively read...</a></li>
<li><a href="https://www.alphaxiv.org/abs/2611.weight-space-misfolding">Weight Space Misfolding | alphaXiv</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoor attacks`, `#weight-space programming`, `#adversarial machine learning`

---

<a id="item-tech-news-5"></a>
### [从二进制重建 Borland DOS 编译器](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

该项目通过逆向工程从 Borland 的 DOS 编译器二进制文件重建源码，目标是深入理解编译器内部实现，并帮助反编译由这些编译器生成的旧 DOS 程序。项目已在 GitHub 上公开，面向编译器爱好者和逆向工程研究者。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Borland 的 DOS 编译器（如 Turbo C、Turbo Pascal 和 Borland C++）在 20 世纪 80 至 90 年代被广泛使用，但其源代码从未公开。这一项目通过逆向工程从已发布的二进制文件中恢复源代码，并实现了对原始二进制文件的逐字节重建，为理解这些经典编译器的内部工作原理提供了前所未有的途径。

**「影响」** 对于需要反编译由这些 Borland 编译器生成的旧 DOS 二进制文件的开发者，这个项目提供了可参考的编译器内部实现，有助于识别代码生成模式、数据结构布局和调用约定。

**「社区讨论」** 评论中 humblefly 质疑这类重建源码的实用价值，认为它比前 AI 时代的反编译器输出好不了多少；noahbp 则回应称这对反编译这些编译器生成的二进制很有帮助，并提到自己正在做类似的 Microsoft Visual C++ 逆向项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/ borland - reborn : Borland&#x27;s DOS compilers...</a></li>
<li><a href="https://arhivach.vc/thread/1462029/">35 лет спустя восстановили исходники легендарного Borland C++...</a></li>

</ul>
</details>

**标签**: `#reverse engineering`, `#compilers`, `#Borland`, `#DOS`, `#retrocomputing`

---

<a id="item-tech-news-6"></a>
### [DNA CODEC：活细胞中加密存储数字数据](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 7.0/10

得克萨斯大学达拉斯分校团队在《自然·通讯》发表 DNA CODEC 技术，将数字信息编码为 DNA 序列嵌入活体人体细胞基因组，实现存储与加密结合。团队将一首歌曲的 272 个字符写入人体肾细胞，细胞连续分裂 10 轮、历时约一个月，每轮分裂后都能准确读取；读取需配合单独保存的遮蔽序列作密钥，无密钥时信息可能存在超过 10^179 种还原结果。团队估算，不足一滴雨滴大小的细胞群体可存数百兆字节，多位点写入可达数吉字节。

telegram · zaihuapd · 11月30日 02:05

**「背景」** DNA 数据存储利用 DNA 分子作为信息载体，但将数据写入活细胞并保持可读性面临细胞分裂时 DNA 复制错误的挑战。DNA CODEC 通过压缩、混淆和加密将数据嵌入基因组，并利用遮蔽序列作为密钥，解决了活细胞中数据长期保存和读取的问题。

**「影响」** 该技术为基因工程细胞提供可追溯的遗传档案，使细胞系的身份和修改历史可被加密验证；但当前演示仅写入 272 个字符，容量估算尚未在多位点写入中实测，距离实际数据存储系统仍有距离。

**标签**: `#DNA storage`, `#biotechnology`, `#encryption`, `#data storage`, `#living cells`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英国拟要求流媒体用户缴纳 BBC 牌照费，最早 2028 年生效](https://www.thetimes.com/uk/media/article/netflix-viewers-pay-bbc-licence-fee-8jzj0ql68) ⭐️ 7.0/10

英国文化大臣丽莎·南迪计划在圣诞节前公布改革方案，要求 Netflix、亚马逊 Prime Video 和 Disney+等流媒体用户除订阅费外另缴每年 180 英镑的 BBC 牌照费，最早 2028 年生效。目前约 80%的家庭缴纳牌照费，公共政策机构 Reset Tech 预测到 2038 年将降至 40%。

telegram · zaihuapd · 11月29日 09:06

**「背景」** 这是 80 年来最大规模的牌照费改革，旨在保障 BBC 的长期财务；牌照费现为每年 180 英镑，而 Netflix 和亚马逊 Prime 的入门年费为 95 英镑。数字、文化、媒体和体育部表示尚未作出最终决定。

**「影响」** 流媒体高管警告此举可能引发用户退订并促使企业削减在英投资，保守党则批评这将给家庭增加额外账单。

**标签**: `#UK policy`, `#BBC license fee`, `#streaming services`, `#media regulation`, `#consumer costs`

---