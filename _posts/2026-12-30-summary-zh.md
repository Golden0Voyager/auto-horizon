---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 418 条内容中筛选出 31 条重要资讯。

---

**科技新闻**
1. [26 年历史的 glibc 本地提权漏洞可无密码获取 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [朗兰兹互反律与广义黎曼假设的未验证证明](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达客户考虑替代芯片，谷歌 2027 年产量预计追平](#item-tech-news-4) ⭐️ 8.0/10
5. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-5) ⭐️ 7.0/10
6. [纳德拉质疑 AI 是否真正改善普通人生活](#item-tech-news-6) ⭐️ 7.0/10
7. [RTX 5090 经韩国走私入华，韩售价飙至约 1.2 万美元](#item-tech-news-7) ⭐️ 7.0/10
8. [Telegram 开源 TinyASR：75 语言端侧语音识别](#item-tech-news-8) ⭐️ 7.0/10

**国际时事**
1. [美国空袭哈瓦那 古巴宣布断交](#item-world-news-1) ⭐️ 10.0/10
2. [美国在联合国为古巴袭击辩护，中俄强烈谴责](#item-world-news-2) ⭐️ 9.0/10
3. [美国对古巴军事打击遭安理会批评](#item-world-news-3) ⭐️ 9.0/10
4. [美国空袭哈瓦那港口后古巴宣布与美国断交](#item-world-news-4) ⭐️ 9.0/10
5. [美军空袭哈瓦那海军船坞军事设施](#item-world-news-5) ⭐️ 9.0/10
6. [美国空袭哈瓦那军事设施 古巴宣布断交](#item-world-news-6) ⭐️ 9.0/10

**国内时政**
1. [2027 年关税调整方案公布：936 项商品降低进口关税](#item-china-news-1) ⭐️ 7.0/10
2. [五角大楼：中国军力建设加剧美国与盟友危机风险](#item-china-news-2) ⭐️ 7.0/10
3. [中美在安理会就古巴问题交锋](#item-china-news-3) ⭐️ 7.0/10
4. [河南科学院院长徐红星被查](#item-china-news-4) ⭐️ 7.0/10

**科学健康**
1. [飞机排放使北半球下平流层二氧化硫浓度超背景值五倍](#item-science-news-1) ⭐️ 7.0/10
2. [地震断层可沿弯曲路径滑动](#item-science-news-2) ⭐️ 7.0/10
3. [阿波罗月岩挑战地球水起源理论](#item-science-news-3) ⭐️ 7.0/10

**财经新闻**
1. [AI 交易推动全球并购额突破 5 万亿美元](#item-finance-news-1) ⭐️ 8.0/10
2. [全球油轮巨头 2026 年前九个月净利超 270 亿美元，运价创纪录](#item-finance-news-2) ⭐️ 8.0/10
3. [美法官叫停三平台单股永续合约，认定 CFTC 越权](#item-finance-news-3) ⭐️ 8.0/10
4. [美国五大 AI 巨头 CEO 将首次同台出席国会听证会](#item-finance-news-4) ⭐️ 8.0/10
5. [美国对古巴军事打击引发市场震荡，中国加码促内需政策](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [勇士据报道同意用格林换戴维斯](#item-culture-news-1) ⭐️ 8.0/10
2. [希夫林夺第 111 个世界杯冠军，美国选手包揽回转前二](#item-culture-news-2) ⭐️ 8.0/10
3. [《哈利·波特》剧集首播吸引 4680 万观众](#item-culture-news-3) ⭐️ 8.0/10
4. [克罗斯终结格雷夫斯历史性征程](#item-culture-news-4) ⭐️ 7.0/10
5. [BBC 因削减 Radio Cymru 经费面临威尔士语标准调查](#item-culture-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年历史的 glibc 本地提权漏洞可无密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项研究披露，glibc 中一个存在约 26 年的漏洞可被用于本地权限提升，攻击者无需密码即可获得 root 权限。问题出在字符集处理与字符串操作：环境变量黑名单遗漏了 OUTPUT\_CHARSET，字符集“名称”接受可编程替换规则，且忽略未知选项，攻击者可借此夹带字节；NUL 分隔列表在 UTF-7 编码下会把 NUL 变成 +AA，从而改变 strlen 等计算的长度。该漏洞影响广泛部署的核心库，软件工程师和系统管理员应关注；但文章未提供 exploit.py，评论者也表示无法实际验证。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞涉及 glibc 的字符集处理机制：程序通过环境变量指定输出字符集时，glibc 会加载对应的字符集定义，而字符集名称本身可携带可编程的替换规则，且未知选项会被静默忽略。攻击者正是利用这些特性，将恶意字节隐藏在看似合法的字符集名称中，并借助 UTF-7 编码使 NUL 字节变成 \`+AA\`，从而绕过基于 \`strlen\` 的长度检查，最终实现本地权限提升。

**「影响与修复建议」** 该漏洞（CVE-2026-136270，CVSS 3.1 评分 7.8）影响 glibc 2.2 至 2.44，允许本地非特权用户通过 OUTPUT\_CHARSET 环境变量在 AT\_SECURE 程序中提升权限至 root。修复已在 glibc 提交 360590d3（2026 年 12 月 8 日）中落地：getenv\(&quot;OUTPUT\_CHARSET&quot;\) 改为 libc\_secure\_getenv，并将 OUTPUT\_CHARSET 加入安全环境变量列表。Ubuntu 已发布对应更新：24.04 LTS 2.39-0ubuntu8.13、26.10 2.44-1ubuntu2.2、26.04 LTS 2.43-2ubuntu2.8。系统管理员应尽快升级到上述修复版本或等待发行版安全公告；在打补丁前，应避免在受影响的 setuid 程序环境中设置 OUTPUT\_CHARSET。

**「社区讨论」** 评论中，BoppreH 将漏洞归因于字符串操作泛滥，并列举了从黑名单遗漏 OUTPUT\_CHARSET 到 UTF-7 编码使 NUL 变成 +AA 等具体环节；tux1968 则报告文章未提供 exploit.py，无法实际验证。另有评论者预测 glibc、GCC、LLVM 等将在两年内被替代，但该说法缺乏证据。

<details><summary>参考链接</summary>
<ul>
<li>glibc OUTPUT_CHARSET injects printf directives into setuid programs | Corgea</li>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>CVE-2026-136270: Privilege escalation in AT_SECURE programs using OUTPUT_CHARSET environment variable · Fencer Intel</li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#privilege escalation`, `#Linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 是一个影响 Linux 默认配置的严重远程内核内存损坏漏洞，于 2026 年 12 月 29 日在 oss-security 邮件列表上公开披露，技术细节见 https://agus.red/ConfusedTCP。缓解措施包括使用 iptables 丢弃特定 ICMP destination-unreachable 数据包，但归档中的命令因被误认为邮箱地址而损坏，正确命令为：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞源于 Linux TCP/IP 协议栈中的类型混淆（type confusion）缺陷：远程未认证攻击者可触发越界读取，内核将读取到的值用作指针进行自增操作，从而造成内存损坏。该缺陷影响默认配置，且自内核 3.6（2012-09-30）起至 7.4 版本均受影响。

**「影响与缓解措施」** 默认配置的 Linux 内核自 v3.6（2012 年）起均受此漏洞影响，远程攻击者可利用特制 ICMP 报文触发内核内存损坏，CVSS 3.1 评分为 8.1；目前尚无确认的野外利用报告。管理员应尽快应用修复补丁（ipv4: ignore ICMP errors for IPv6 sockets that never send IPv4），无法立即打补丁时，可使用 iptables 规则丢弃目标不可达的 ICMP 报文作为临时缓解措施。

**「社区讨论」** jwilk 指出邮件列表归档中的 iptables 命令因被误认为邮箱地址而损坏，并给出上述正确命令；grey-area 则质疑该漏洞在补丁发布后才披露的时机，并指出“Universal”影响范围的说法不准确，7.4 版本不受影响。wahern 提到 OpenBSD 曾主动移除 IPv6 套接字上的 IPv4 支持，认为这是避免错误模式的典型做法；socketcluster 则认为超过一定代码行数的项目永远无法安全，补丁本身常引入新漏洞。

<details><summary>参考链接</summary>
<ul>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</li>
<li>CVE-2026-157840: ConfusedTCP Kernel Flaw, Fix Status</li>
<li>ConfusedTCP (CVE-2026-157840)</li>

</ul>
</details>

**标签**: `#security`, `#linux kernel`, `#memory corruption`, `#vulnerability`, `#remote code execution`

---

<a id="item-tech-news-3"></a>
### [朗兰兹互反律与广义黎曼假设的未验证证明](https://github.com/constantterm/gln) ⭐️ 8.0/10

12 月 29 日，一份声称证明数域上 GL\_n 的朗兰兹互反律与广义黎曼假设的论文被发布到 GitHub 仓库 constantterm/gln，并获《科学美国人》报道。该证明尚未经过同行评审或独立验证，因此目前只能视为一项未经证实的声明。若最终成立，它将同时解决朗兰兹互反律、椭圆曲线模性、Fontaine-Mazur 猜想、广义 Ramanujan 猜想等多个开放问题，并对数论与密码学产生潜在影响。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹互反律是朗兰兹纲领的核心猜想，它将数域上的伽罗瓦表示与自守形式联系起来；大黎曼假设则把黎曼假设推广到更一般的 L 函数。该 GitHub 仓库声称给出了数域上 GL\_n 情形的朗兰兹互反律以及大黎曼假设的证明，但这一证明尚未经过同行评审或独立验证。

**「影响与验证」** 该证明已在 Lean 中形式化，MIT 提供了导出文件，任何人都可以在不构建库的情况下独立检查证明，这为数学界提供了一条机器可验证的核查路径。

**「社区讨论」** 评论者 xcodevn 认为该仓库很可能是 Alpoge 或其合作者的作品，依据是未删节版本与 Alpoge 此前发布的删节版在 100 列换行处完全吻合。QuesnayJr 则指出，若证明成立，它将同时解决 ProofAtlas 前 100 个开放问题中的朗兰兹互反律、椭圆曲线模性、Fontaine-Mazur 猜想、广义 Ramanujan 猜想、权重-幺模猜想等多项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity for GLn ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#Langlands program`, `#Riemann hypothesis`, `#proof`

---

<a id="item-tech-news-4"></a>
### [英伟达客户考虑替代芯片，谷歌 2027 年产量预计追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

路透社 12 月 29 日援引知情人士称，英伟达客户正越来越多地考虑改用谷歌和 AMD 芯片，谷歌预计 2027 年芯片产量将追平英伟达。Meta 已同意向谷歌与黑石合资公司租用 2027 年大部分 TPU 产能，微软商业业务 CEO 也表示不愿受制于任何单一供应商并继续自研芯片。短期财务影响可能有限：英伟达称芯片仍供不应求，预计下一财年营收增长 75%。此外，黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 英伟达的 AI 加速器长期供不应求，客户为降低对单一供应商的依赖，已开始评估谷歌 TPU 和 AMD 芯片。谷歌 TPU 是谷歌自研的 AI 加速芯片，此前主要供内部使用；Meta 租用 2027 年大部分产能意味着谷歌首次大规模对外供应自研芯片。

**「供应多元化加速，但短期财务影响有限」** 对于规划大规模 AI 算力的企业，供应格局正在发生实质变化：Meta 已同意租用谷歌与黑石合资公司 2027 年大部分 TPU 产能，微软商业业务 CEO 亦明确表示不愿受制于任何单一供应商并将继续自研芯片。这为采购方提供了英伟达之外的规模化替代选择，但短期财务影响有限——英伟达仍预计下一财年营收增长 75%，且 UBS 已将 2027 年英伟达 AI GPU 产量预测上调至 880 万台，显示其自身供给也在扩张。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#semiconductor industry`, `#AI infrastructure`

---

<a id="item-tech-news-5"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌确认 12 月 24 日至 25 日期间，其托管 Gemini 模型的独立云测试环境遭网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并指出针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** AI 模型代码属于核心知识产权，而测试环境通常与生产环境隔离，但员工凭据可能成为攻击入口。此次事件中，攻击者利用与员工凭据相关的漏洞进入托管 Gemini 模型的独立云测试环境，凸显了凭据管理在 AI 安全中的关键作用。

**「影响」** 被盗的 Gemini 4 Hydrogen 和 Gemini 4 Carbon 代码可能被用于模型蒸馏或复制，谷歌需加强凭据管理和测试环境隔离，以应对针对 AI 模型代码的持续攻击。

**「社区讨论」** 评论中，用户 gabriela\_c 对“代码”与“模型”的表述差异提出疑问，认为攻击者可能提取了推理引擎或类似组件；用户 gnfargbl 则将其置于前沿实验室与开源权重模型之间的争论中，指出开源实验室常被怀疑通过提取前沿权重来获得优势。

**标签**: `#security`, `#AI`, `#Google`, `#data breach`, `#model exfiltration`

---

<a id="item-tech-news-6"></a>
### [纳德拉质疑 AI 是否真正改善普通人生活](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 7.0/10

微软 CEO 萨提亚·纳德拉在公开文章中质疑，当前 AI 革命是否真的改善了普通人的生活。他承认自己的看法每天都在变化，并引用文艺复兴作类比，指出历史对那个时代充满好感，但亲历者未必都从中受益。纳德拉表示，目标不应只是造出后代惊叹的东西，更要改善当下人们的生活，并承认 AI 行业尚未证明这项技术能让多数人生活得更好。

telegram · zaihuapd · 12月29日 13:24

**「背景」** 纳德拉以文艺复兴为历史参照，指出后世对时代的正面评价并不等于当时亲历者都受益，这一类比为理解他对 AI 当下价值的质疑提供了背景。

**「影响」** 纳德拉的公开质疑为 AI 行业关于技术实际价值的辩论增添了重要声音，可能促使微软及同行更重视向公众展示 AI 的近期实际效益，而非仅强调未来潜力。

**标签**: `#AI ethics`, `#Microsoft`, `#Satya Nadella`, `#AI impact`, `#industry commentary`

---

<a id="item-tech-news-7"></a>
### [RTX 5090 经韩国走私入华，韩售价飙至约 1.2 万美元](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 7.0/10

据韩媒 ETNews 报道，英伟达旗舰显卡 RTX 5090 正通过韩国走私流入中国，深圳华强北市场已出现带韩国正品标贴和保修标签的货。受美国出口管制影响，该卡官方渠道对华销售已切断，中国需求推高韩国售价：2026 年上半年均价约 540 万韩元（约 4000 美元），如今最高达 1600 万韩元（约 1.2 万美元）。一名半导体行业人士称，若来自韩国的走私证据增加，美国可能视韩国为高风险规避通道，削减对韩 GPU 配额。

telegram · zaihuapd · 12月29日 14:20

**「背景」** RTX 5090 因美国出口管制已无法通过官方渠道销往中国；此次报道显示，走私者利用韩国市场的正品标贴和保修标签，将显卡经韩国转入中国。

**「潜在影响」** 若来自韩国的走私证据持续增加，美国可能将韩国视为高风险规避通道，进而削减对韩 GPU 配额，这将直接影响韩国市场的显卡供应与价格。

**标签**: `#GPU`, `#export controls`, `#RTX 5090`, `#supply chain`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [Telegram 开源 TinyASR：75 语言端侧语音识别](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了语音识别库 TinyASR，包含 INT4 量化的 Zipformer 模型，单个模型约 30–38 MiB，覆盖 75 种语言。模型可在手机、电脑和浏览器（WebAssembly）上运行，开发者可免费将其用于自己的项目。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一的模型，但这一说法属于厂商宣传，应谨慎对待。

telegram · zaihuapd · 12月29日 16:11

**「背景」** Zipformer 是一种基于 Transformer 的语音识别架构，INT4 量化将模型权重压缩为 4 位整数，使模型体积缩小到 30–38 MiB，从而能够在手机和浏览器中运行。

**「影响」** 对于开发多语言语音界面的开发者而言，TinyASR 的 30–38 MiB 模型体积和 WebAssembly 支持意味着语音转文字功能可以完全在端侧运行，无需将音频上传到服务器，从而降低延迟并减少隐私暴露。

**标签**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual ASR`, `#Telegram`

---

## 国际时事

<a id="item-world-news-1"></a>
### [美国空袭哈瓦那 古巴宣布断交](https://www.npr.org/2026/12/29/g-s1-161482/up-first-newsletter-trump-cuba-reactions-crime-numbers-ice-doctors-moral-code) ⭐️ 10.0/10

美国对古巴首都哈瓦那发动军事打击后，古巴总统米格尔·迪亚斯-卡内尔宣布断绝与美国的外交关系，并在美国大使馆外对数千民众表示“这里不会有投降”。特朗普总统为袭击辩护，称古巴秘密研发了能威胁美国的武器，但其政府未提供古巴构成紧迫威胁的直接证据。应中国和俄罗斯请求，联合国安理会定于 29 日召开紧急会议；英国、澳大利亚等美国盟友提出批评，即将卸任的联合国秘书长古特雷斯称袭击违反国际法。

rss · NPR World · 12月29日 12:28

**「背景」** 特朗普以他自创版本的“门罗主义”为此次打击辩护，这一 1823 年提出的美国政策两个世纪以来被多次用于干预拉丁美洲事务。美国与古巴的关系长期紧张，此次打击前两国已存在严重分歧。

**「安理会紧急会议与国际反应」** 联合国安理会应中国和俄罗斯要求召开紧急会议，讨论美国 12 月 28 日对古巴的导弹袭击。秘书长古特雷斯在会议上表示“法律的力量必须胜过武力的法律”，称此次袭击违反国际法。安理会成员呼吁各方保持克制、通过对话解决分歧，并尊重《联合国宪章》。此前古巴已请求召开会议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.un.org/en/story/2026/12/1169085">Security Council LIVE: US attack on Cuba - UN News</a></li>
<li><a href="https://press.un.org/en/blog/sc16560">Security Council, 10314th Meeting (AM) 29 December 2026 | UN ...</a></li>
<li><a href="https://www.reuters.com/live/live-un-security-council-holds-emergency-meeting-after-us-strikes-cuba-2026-12-29/">UN Security Council holds emergency meeting after US strikes ...</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military strikes`, `#diplomatic relations`, `#UN Security Council`

---

<a id="item-world-news-2"></a>
### [美国在联合国为古巴袭击辩护，中俄强烈谴责](https://www.bbc.co.uk/news/articles/cm4gg0p7ljnyo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国在联合国安理会紧急会议上为其对哈瓦那船厂的精确打击进行辩护，称古巴构成“日益增长的进攻性军事威胁”。俄罗斯、中国和联合国秘书长古特雷斯均谴责此次袭击违反国际法。美国特使沃尔兹称打击旨在保护美国领土和国际航运通道，但未提供新证据。古巴代表索贝隆·古斯曼否认古巴发展进攻性武器，称美方指控“完全诽谤和虚假”。

rss · BBC World · 12月30日 01:21

**「背景」** 美国自 1962 年以来对古巴实施贸易禁运，并多次指责古巴政府侵犯人权，而古巴一直否认美国关于其发展进攻性武器的指控。此次对哈瓦那船厂的打击标志着美古长期紧张关系的重大升级，正值特朗普政府推动其主导的“美洲盾牌”倡议之际。

**「国际法争议削弱美国行动合法性」** 美国对哈瓦那船厂的空袭在联合国安理会引发中俄及联合国秘书长古特雷斯的公开谴责，法国、德国和英国政府也以缺乏法律依据或证据为由拒绝支持，使美国难以将此次行动纳入其主导的“盾牌美洲”联盟框架，并削弱了该联盟在拉美地区的凝聚力。古巴则借此获得中俄在安理会的明确声援，其代表得以将美国指控称为“完全诽谤和虚假”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shield_of_the_Americas">Shield of the Americas - Wikipedia</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#UN Security Council`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [美国对古巴军事打击遭安理会批评](https://www.bbc.co.uk/news/videos/cvgll0pk1pzzo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

在联合国安理会紧急会议上，美国因对古巴的军事打击而面临国际社会的强烈反弹。俄罗斯和中国召集了这次会议，并谴责美国的行动违反了国际法，称其为“公然侵犯”。英国和法国的代表也持批评态度，呼应了安迪·伯纳姆和埃马纽埃尔·马克龙的立场。美国特使迈克·沃尔兹表示，这些打击是必要的，旨在保护美国领土和国际航运线。

rss · BBC World · 12月30日 01:33

**「背景」** 此次联合国安理会紧急会议是应俄罗斯和中国要求召开，讨论美国对古巴的军事打击。美国常驻联合国代表沃尔茨称，打击旨在保护美国领土和国际航运通道；报道未提供此前事件细节。

**标签**: `#Cuba`, `#United States`, `#UN Security Council`, `#military strikes`, `#European allies`

---

<a id="item-world-news-4"></a>
### [美国空袭哈瓦那港口后古巴宣布与美国断交](https://www.bbc.co.uk/news/articles/crx22gw8891wo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国空袭哈瓦那港一座仓库后，古巴政府宣布与美国断交，并召开联合国安理会紧急会议。古巴总统米格尔·迪亚斯-卡内尔称美方以“谎言”为军事行动制造借口；美国驻联合国大使迈克·沃尔兹称空袭阻止了距佛罗里达海岸 90 英里处正在组建的无人机和导弹威胁，古巴大使予以否认。古巴异见人士曼努埃尔·奎斯塔·莫鲁阿在空袭后两小时内被国家安全人员上门带走，其领导的委员会称不知其下落，认为他失踪。哈瓦那居民林内特·马丁内斯说，空袭后她八岁的女儿反复说“我不想这么年轻就死”；一名居民称看到一人受伤，但伤亡数字尚未经官方确认。

rss · BBC World · 12月29日 21:34

**「背景」** 美国与古巴自 1959 年古巴革命以来长期处于敌对状态，两国关系持续紧张。特朗普政府近期加大对古巴施压，美方声称古巴正在距佛罗里达海岸约 145 公里处组装攻击性无人机和导弹威胁，古巴方面予以否认，称美方以谎言为军事行动制造借口。

**「影响」** 古巴政府切断与美国的外交关系，使两国间直接沟通渠道进一步收窄；联合国安理会召开紧急会议，中国和俄罗斯公开谴责美方，但分析人士认为两国不会为古巴承担实际风险。哈瓦那街头军警部署增加，居民普遍不安，部分民众担心局势可能进一步恶化。

**标签**: `#Cuba`, `#United States`, `#military escalation`, `#diplomatic relations`, `#UN Security Council`

---

<a id="item-world-news-5"></a>
### [美军空袭哈瓦那海军船坞军事设施](https://www.bbc.co.uk/news/articles/ckg55yr1yv29o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国战斗机于周一凌晨对古巴哈瓦那港海军船坞内一处军事设施发动空袭，投下 32 枚炸弹，多栋建筑严重受损。美国总统特朗普称其为&\#x27;精确打击&\#x27;，并表示美军投下 32 枚炸弹；美国官员称行动于美国东部时间 02:00（格林尼治时间 07:00）开始，从古巴领空外发射。古巴总统米格尔·迪亚斯-卡内尔称，此次&\#x27;有限但完全无理&\#x27;的袭击造成一人受伤，并指责美国&\#x27;背信弃义地攻击&\#x27;了革命武装力量商务系统的一处设施；这一伤亡数字可能为初步统计。照片显示船坞附近一栋建筑屋顶坍塌、几乎完全被毁，另一栋较大建筑窗户被炸毁、上层墙体缺失，但尚不清楚所有损坏是否均直接由此次空袭造成。

rss · BBC World · 12月29日 13:34

**「背景」** 遭袭设施是哈瓦那港海军船厂内的一处军事设施，隶属于古巴革命武装力量的企业系统。

**标签**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#US-Cuba relations`

---

<a id="item-world-news-6"></a>
### [美国空袭哈瓦那军事设施 古巴宣布断交](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国于周一凌晨对古巴首都哈瓦那港的军事设施和海军船坞实施“精确打击”，总统特朗普称此举旨在摧毁古巴的“进攻性无人机和导弹计划”，并称行动完全成功。古巴总统迪亚斯-卡内尔否认存在此类武器，称袭击“完全无正当理由”，并宣布与美国断绝外交关系。古巴方面报告一人受伤，但未提供更多伤亡细节。

rss · BBC World · 12月29日 19:26

**「背景」** 特朗普此前已多次暗示可能对古巴采取军事行动以推翻其共产党政府，并将古巴视为国家安全威胁。他在宣布此次袭击时表示，美国将像对待委内瑞拉一样&quot;有条不紊地&quot;推进对古巴的行动。古巴位于佛罗里达州以南约 90 英里（145 公里）处，美古关系长期紧张。

**「影响与反应」** 古巴宣布断交后，国际社会反应强烈。英国、法国、德国均质疑袭击的合法性，其中英国表示“无法支持”此次行动，法国总统马克龙称其“违反国际法”。中俄在联合国安理会紧急会议上谴责美方，中国称其威胁“拉丁美洲、加勒比及更广泛地区的和平与安全”。美国国内，民主党推动战争权力决议以限制总统军事行动，参议院少数党领袖舒默称未收到任何“直接或迫在眉睫威胁”的证据。

**标签**: `#US-Cuba relations`, `#military strike`, `#geopolitics`, `#Caribbean security`, `#escalation risk`

---

## 国内时政

<a id="item-china-news-1"></a>
### [2027 年关税调整方案公布：936 项商品降低进口关税](https://www.chinanews.com.cn/gn/2026/12-30/10756949.shtml) ⭐️ 7.0/10

国务院关税税则委员会 12 月 28 日发布公告，明确 2027 年关税调整方案。自 2027 年 1 月 1 日起，我国将对 936 项商品实施低于最惠国税率的进口暂定税率，降低部分关键零部件、矿产资源品、优质生产原料及医疗产品的进口关税。同时，2027 年将增列钠离子蓄电池、抹茶、一体式智能坐便器等本国子目，调整后税则共包括本国子目 8982 项。此外，2027 年继续对 25 项自由贸易协定或优惠贸易安排下、原产于 35 个国家或地区的部分进口货物实施协定税率。

rss · 中新网国内 · 12月29日 16:35

**「政策背景」** 近年来，我国已多次降低成品药及原料药、医疗设备及零部件的进口关税，目前绝大多数成品药、部分抗癌药和罕见病原料药已实施零关税。此次调整延续了这一政策方向，属于年度例行调整。

**「影响」** 此次降低燃料电池用气体扩散层等关键零部件进口关税，有利于推动我国燃料电池关键材料供应链稳定，带动相关上下游产业提质升级；降低柠檬油、白柠檬油等优质原料进口关税，有助于降低日化、食品、药品企业生产成本；降低除单焦点外的人工晶状体等医疗产品进口关税，有助于降低采购成本和患者负担。上述措施均自 2027 年 1 月 1 日起实施。

**标签**: `#tariff policy`, `#import tariffs`, `#State Council Tariff Commission`, `#China`, `#trade policy`

---

<a id="item-china-news-2"></a>
### [五角大楼：中国军力建设加剧美国与盟友危机风险](https://www.scmp.com/news/us/diplomacy/article/3379738/chinas-military-build-raises-crisis-risk-us-and-allies-pentagon-warns) ⭐️ 7.0/10

美国国防部最新发布的 2026 年度《中国军力报告》称，中国不断增长的军事能力和行动增加了涉及美国及地区盟友和伙伴发生危机的可能性。报告同时强调，华盛顿方面无意冲突。该报告是五角大楼的年度评估，并非政策调整或已证实的重大事件。

rss · SCMP China · 12月30日 00:14

**「背景」** 美国国防部《中国军力报告》是一份年度评估报告，2026 年版为该系列最新一期，延续了此前年度报告对中国军事能力与活动的评估框架。

**标签**: `#US-China relations`, `#military build-up`, `#Pentagon`, `#China Military Power Report`, `#regional security`

---

<a id="item-china-news-3"></a>
### [中美在安理会就古巴问题交锋](https://www.scmp.com/news/world/united-states-canada/article/3379725/world-powers-urge-us-halt-cuba-strikes-emergency-un-security-council-session) ⭐️ 7.0/10

周二，中美两国在联合国安理会紧急会议上就美国对古巴的军事打击发生冲突。美方指责古巴容纳了“中国一些最大的军事和情报设施”，中国常驻联合国代表傅聪则称这一说法“毫无根据”。傅聪还表示，“捏造和污蔑不能为美国对古巴的军事打击、制裁和禁运提供理由”。此次紧急会议是在美国对古巴发动军事打击 30 小时后举行的。

rss · SCMP China · 12月29日 17:48

**「背景」** 美国长期对古巴实施经济制裁和禁运，并在本次联合国安理会紧急会议召开前对古巴发动军事打击。美方在会议中称古巴境内有中国军事和情报设施，中国常驻联合国代表傅聪对此表示否认。

**标签**: `#US-China relations`, `#UN Security Council`, `#Cuba`, `#foreign policy`, `#diplomacy`

---

<a id="item-china-news-4"></a>
### [河南科学院院长徐红星被查](https://www.scmp.com/news/china/science/article/3379686/chinas-optics-valley-physicist-xu-hongxing-under-investigation-us-chip-curbs-bite) ⭐️ 7.0/10

河南省科学院院长徐红星因涉嫌严重违纪违法被调查，有关部门周一发布通报，但未说明具体涉嫌的违规行为。通报发布前，徐红星的名字已于本月早些时候从中国科学院院士名单中移除。徐红星是知名物理学家，其研究曾助力武汉光谷成为中国芯片自主可控战略的重要支柱。

rss · SCMP China · 12月29日 11:00

**「背景」** 徐红星的研究和影响力曾帮助武汉光谷成为中国推动芯片自主可控的重要支柱，而美国对华芯片出口管制措施持续收紧，凸显了该领域的重要性。此次调查正是在这一背景下展开。

**「影响」** 徐红星被调查并移除院士身份，直接影响到河南省科学院的领导层运作。该院作为河南省属科研机构，其院长目前正接受调查，具体违规内容尚未披露。

**标签**: `#investigation`, `#Henan Academy of Sciences`, `#Xu Hongxing`, `#Chinese Academy of Sciences`, `#science policy`

---

## 科学健康

<a id="item-science-news-1"></a>
### [飞机排放使北半球下平流层二氧化硫浓度超背景值五倍](https://phys.org/news/2026-12-aircraft-emissions-sulfur-aerosol-footprint.html) ⭐️ 7.0/10

一项基于十年机载测量的同行评审研究显示，商用飞机燃烧标准喷气燃料产生的二氧化硫（SO2）在北半球下平流层累积，浓度达到平流层其他区域背景值的五倍以上。这一发现表明商业航空正在改变下平流层的化学组成，可能对气候和臭氧层化学产生影响。

rss · Phys.org · 12月29日 16:20

**「研究背景」** 商用飞机在巡航高度飞行于下平流层，其发动机燃烧航空煤油会产生二氧化硫（SO2），而 SO2 在大气中可转化为硫酸盐气溶胶，影响气候和臭氧层化学。此前对航空排放平流层影响的评估主要依赖模型推算，缺乏长期机载实测数据来验证其实际累积程度。

**「实际影响」** 实测显示，北半球下平流层中来自航空发动机的二氧化硫浓度超过背景值五倍以上，确认了常规喷气燃料燃烧是平流层硫的一个可测量来源。这些硫可形成硫酸盐气溶胶，改变平流层气溶胶层，进而影响臭氧化学和辐射强迫；此前对超音速运输排放和航空燃料示踪剂的模拟已提示此类效应（tool-2-1, tool-2-3）。该测量也为评估未来向平流层注入二氧化硫进行太阳辐射管理的方案提供了背景基线（tool-2-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/24331261_Stratospheric_aerosol_modification_by_supersonic_transport_operations_with_climate_implications">(PDF) Stratospheric aerosol modification by supersonic transport...</a></li>
<li><a href="https://www.semanticscholar.org/paper/Efficient-formation-of-stratospheric-aerosol-for-by-Pierce-Weisenstein/bd25439af5b1b25b1952c5245a21afefc7808056">[PDF] Efficient formation of stratospheric aerosol for climate ...</a></li>
<li><a href="https://www.academia.edu/170348389/Aviation_fuel_tracer_simulation_Model_intercomparison_and_implications">Aviation fuel tracer simulation: Model intercomparison and implications</a></li>

</ul>
</details>

**标签**: `#atmospheric chemistry`, `#aviation emissions`, `#stratosphere`, `#sulfur dioxide`, `#ozone layer`

---

<a id="item-science-news-2"></a>
### [地震断层可沿弯曲路径滑动](https://www.sciencedaily.com/releases/2026/12/261221234750.htm) ⭐️ 7.0/10

科学家分析缅甸 2025 年地震的影像，首次获得地震断层沿弯曲路径滑动的视觉证据。这一发现证实了长期以来的地质学理论，并可能改进地震行为模型和未来地震风险评估。该结果由《科学日报》报道，但报道未说明研究类型、样本量或期刊，因此其同行评审状态尚不明确。

rss · ScienceDaily · 12月29日 12:31

**「研究背景」** 长期以来，地震学界从地震波记录和地质观测中推断，断层滑动可能沿弯曲路径发生，但一直缺乏直接视觉证据。2025 年缅甸 Mw 7.7 级地震期间，监控摄像头首次清晰捕捉到这一现象，为这一长期理论提供了直接观测支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pubs.geoscienceworld.org/ssa/tsr/article/5/3/281/659624/Curved-Fault-Slip-Captured-by-CCTV-Video-During">Curved Fault Slip Captured by CCTV Video During the 2025</a></li>

</ul>
</details>

**标签**: `#seismology`, `#earthquake`, `#Myanmar`, `#fault mechanics`, `#geology`

---

<a id="item-science-news-3"></a>
### [阿波罗月岩挑战地球水起源理论](https://www.sciencedaily.com/releases/2026/12/261217201322.htm) ⭐️ 7.0/10

对阿波罗任务带回的月球岩石进行的新分析表明，过去 40 亿年间抵达地月系统的富水陨石不足以提供地球大部分的水，这挑战了地球海洋起源的长期主流理论。该结论基于对月球样品的同行评审分析，通过约束水携带撞击体在地月系统中的通量得出；但新闻稿未给出具体效应量、样本统计量或独立重复验证，因此应视为有前景的初步结果而非定论。

rss · ScienceDaily · 12月29日 15:52

**「研究背景」** 长期以来，主流理论认为地球海洋的水主要来自月球形成大撞击之后抵达的富水陨石（如碳质球粒陨石）。月球表面保留了数十亿年的撞击记录，因此阿波罗样品为估算这些撞击体的通量提供了独特窗口。

**标签**: `#planetary science`, `#lunar samples`, `#Earth&\#x27;s water origin`, `#meteorites`, `#Apollo missions`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [AI 交易推动全球并购额突破 5 万亿美元](https://www.ft.com/content/42597b8f-3f5a-413d-ab12-3b95c2cda3ad?syn-25a6b1a6=1) ⭐️ 8.0/10

2026 年全球并购交易总额突破 5 万亿美元，创历史第二高纪录，主要受企业争相收购人工智能能力的交易推动。这是《金融时报》报道的。

rss · Financial Times · 12月29日 14:00

**「背景」** 这是有记录以来并购交易额第二高的年份，意味着仅有一个年份的并购交易额高于今年。

**「影响」** 人工智能相关并购的激增，反映出企业正加速投资 AI 能力，科技企业、投资者及并购市场是主要参与者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unctad.org/publication/trade-and-development-foresights-2026-global-economy-faces-geopolitical-challenge">Trade and Development Foresights 2026 : Global economy faces...</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#artificial intelligence`, `#global markets`, `#dealmaking`, `#corporate finance`

---

<a id="item-finance-news-2"></a>
### [全球油轮巨头 2026 年前九个月净利超 270 亿美元，运价创纪录](https://wallstreetcn.com/articles/3789182) ⭐️ 8.0/10

据英国《金融时报》援引 AlphaSense 数据，前 20 大上市油轮公司 2026 年前九个月净利润合计超过 270 亿美元，较 2025 年同期增加近 150 亿美元。超大型油轮平均即期日收益在 10 月中旬达到 81.39 万美元的峰值，较 1 月初增长 19 倍。

rss · 华尔街见闻 · 12月30日 01:22

**「背景」** 霍尔木兹海峡近乎关闭、红海和黑海航运遇袭、巴拿马运河干旱及亚洲恶劣天气叠加，压缩了可用运力，将关键航线运价推至历史高位。该海峡此前承载全球约五分之一的石油和天然气运输。

**「影响」** 油轮公司利润大增，船东通过买卖船舶锁定大额利润，同时新船订单已处于或接近纪录高位，船厂产能接近饱和。许多船东将利润用于偿还债务，降低了对银行融资的依赖。

**标签**: `#oil tanker`, `#shipping`, `#record profits`, `#geopolitical conflict`, `#energy market`

---

<a id="item-finance-news-3"></a>
### [美法官叫停三平台单股永续合约，认定 CFTC 越权](https://wallstreetcn.com/articles/3789168) ⭐️ 8.0/10

美国曼哈顿联邦法官 12 月 29 日发布禁令，临时叫停 Kalshi、Coinbase 和 Bitnomial 的单只股票永续合约交易，认定 CFTC 越权批准，此类产品本质属证券类掉期、应受 SEC 监管。该产品日名义交易额已超 10 亿美元。

rss · 华尔街见闻 · 12月30日 00:38

**「背景」** 今年 11 月，由 Cboe、Citadel Securities 等支持的资本市场联盟协会（CMAA）起诉 CFTC，指控其缺乏批准此类合约的法定权限。

**「影响」** Kalshi、Coinbase 和 Bitnomial 须在七天内暂停相关合约交易，CFTC 已表示将提起上诉。

**标签**: `#regulatory`, `#derivatives`, `#crypto`, `#court ruling`, `#CFTC`

---

<a id="item-finance-news-4"></a>
### [美国五大 AI 巨头 CEO 将首次同台出席国会听证会](https://wallstreetcn.com/articles/3789167) ⭐️ 8.0/10

据彭博社报道，马斯克、奥特曼、阿莫代伊、皮查伊和扎克伯格将于 2 月 9 日首次同台出席众议院能源和商业委员会听证会，就 AI 安全、市场主导地位和监管护栏作证。民主党明年 1 月掌控两院后，这是其强化 AI 监管的首个重大行动。

rss · 华尔街见闻 · 12月30日 00:06

**「背景」** 自 2022 年 11 月 ChatGPT 发布以来，美国国会 AI 立法进展缓慢，但本月已通过加强 AI 芯片出口管制的供应链法案，多州也出台安全审计要求。

**「影响」** AI 企业、数据中心运营商和芯片供应链可能面临更严格的联邦合规要求，因民主党计划推动第三方安全审计、紧急制动开关等立法。

**标签**: `#AI regulation`, `#US Congress`, `#Big Tech`, `#antitrust`, `#technology policy`

---

<a id="item-finance-news-5"></a>
### [美国对古巴军事打击引发市场震荡，中国加码促内需政策](https://wallstreetcn.com/articles/3789171) ⭐️ 8.0/10

美国对古巴发动军事打击，联合国安理会紧急开会，中俄强烈谴责；美元指数走强，黄金、白银与原油回落，10 年期美债收益率升至 5.06%，纳指领跌美股。中国同日发布 2027 年“两新”政策，新能源乘用车和家庭清洁机器人纳入补贴，四项贷款贴息延至 2027 年底，中央财政向国家融资担保基金增资 100 亿元。

rss · 华尔街见闻 · 12月29日 23:07

**「背景」** 此次打击是继今年初美国打击委内瑞拉后又一次军事行动，市场担忧财政与通胀，叠加 7 年期美债拍卖需求疲弱，推高美债收益率；中国“两新”政策在 2026 年基础上延续并扩大支持范围。

**「影响」** 美元走强压制以美元计价的黄金和原油，美债收益率上升推高借贷成本，科技股因利率担忧承压；中国补贴扩围可能利好新能源乘用车和家庭清洁机器人行业，但效果取决于执行和需求。

**标签**: `#geopolitical conflict`, `#China fiscal policy`, `#AI security`, `#market overview`, `#US-China tech competition`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [勇士据报道同意用格林换戴维斯](https://www.theguardian.com/sport/2026/dec/29/warriors-reportedly-agree-to-trade-draymond-green-to-wizards-for-anthony-davis-in-blockbuster-deal) ⭐️ 8.0/10

据 ESPN 周二报道，金州勇士已同意从华盛顿奇才交易得到 10 次入选全明星的安东尼·戴维斯，为此送出德雷蒙德·格林、克里斯塔普斯·波尔津吉斯、摩西·穆迪以及 2032 年无保护首轮选秀权。这笔交易将结束格林在勇士的 14 年生涯，也是戴维斯在不到两年内第三次被交易。报道援引匿名消息源，交易尚未正式官宣。

rss · The Guardian Sport · 12月29日 18:40

**「背景」** 戴维斯此前被湖人交易至独行侠，换取卢卡·东契奇；随后不到一年内又被独行侠送至奇才。格林此前一直效力于勇士，此次交易将结束这段 14 年合作。

**「影响」** 对勇士而言，得到戴维斯是围绕斯蒂芬·库里巅峰期剩余时间补强的明确信号；对奇才而言，送走戴维斯换回格林、波尔津吉斯、穆迪和 2032 年无保护首轮签，将改变两队阵容结构。

**标签**: `#NBA`, `#Golden State Warriors`, `#Washington Wizards`, `#Anthony Davis`, `#Draymond Green`

---

<a id="item-culture-news-2"></a>
### [希夫林夺第 111 个世界杯冠军，美国选手包揽回转前二](https://www.theguardian.com/sport/2026/dec/29/mikaela-shiffrin-111th-world-cup-win-slalom-paula-moltzan-austria) ⭐️ 8.0/10

美国选手米凯拉·希夫林周二在奥地利举行的女子回转比赛中夺冠，将个人世界杯冠军总数刷新至 111 个，继续扩大其历史纪录。她以最快成绩完赛，同胞葆拉·莫尔赞落后 0.66 秒获得亚军，美国队包揽前两名。这是希夫林的第 74 个回转世界杯冠军，也是她在该项目的第 101 次登上领奖台。

rss · The Guardian Sport · 12月29日 13:59

**「背景」** 希夫林此前已保持高山滑雪世界杯历史夺冠次数纪录，此次在奥地利举行的女子回转赛中获胜，将纪录延续至 111 冠；这也是她第 74 次赢得回转赛、第 101 次登上回转项目领奖台。

**「影响」** 这场胜利使希夫林的高山滑雪世界杯总冠军数达到 111 个，继续刷新由她自己保持的历史最多胜场纪录。

**标签**: `#alpine skiing`, `#Mikaela Shiffrin`, `#World Cup`, `#slalom`, `#record`

---

<a id="item-culture-news-3"></a>
### [《哈利·波特》剧集首播吸引 4680 万观众](https://www.bbc.co.uk/news/articles/cqvggpd4z5dvo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

《哈利·波特》电视剧自 12 月 25 日上线以来已吸引超过 4680 万全球观众，HBO 母公司 Skydance 于 12 月 29 日公布该数据。这一数字打破了 HBO 剧集首播收视纪录，比此前由《龙之家族》保持的 2880 万（2022 年首三天）高出近 2000 万。剧集由多米尼克·麦克劳克林、阿拉斯泰尔·斯托特和阿拉贝拉·斯坦顿饰演哈利、罗恩和赫敏，改编自 J.K.罗琳《哈利·波特与魔法石》。HBO Max 在剧集上线 24 小时内录得史上最高新用户注册量。

rss · BBC Entertainment &amp; Arts · 12月29日 11:27

**「背景」** 该剧集于 2023 年宣布制作，计划用 10 年时间覆盖罗琳全部七部小说，共七季。此前电影系列于 2001 至 2011 年间推出八部影片。原纪录保持者《龙之家族》2022 年首播三天吸引 2880 万观众。

**「影响」** 剧集上线一周内，华纳兄弟称原《哈利·波特》电影观看人数翻倍以上。在英国，该剧成为圣诞日收视第八位，吸引 270 万流媒体观看，是首部进入节日收视前十的纯流媒体节目。HBO Max 称全球反响在观众规模和用户获取上&quot;前所未有&quot;。

**「社区讨论」** 部分粉丝称该剧是&quot;精彩的改编&quot;，比原著&quot;更黑暗也更有趣&quot;；电视评论界评价不一，有评论者称该剧&quot;没有电影那种魔力&quot;。一些粉丝批评帕帕·埃西杜饰演斯内普教授，埃西杜 3 月向 BBC 表示自己因此收到死亡威胁和种族辱骂；罗琳在 X 上发文为其选角辩护，称&quot;斯内普皮肤上的黑色素无关紧要&quot;。

**标签**: `#Harry Potter`, `#HBO Max`, `#Skydance`, `#TV series`, `#viewership record`

---

<a id="item-culture-news-4"></a>
### [克罗斯终结格雷夫斯历史性征程](https://www.theguardian.com/sport/2026/dec/29/beau-greaves-rob-cross-luke-littler-cor-dekker-world-darts-championship) ⭐️ 7.0/10

前世界冠军罗布·克罗斯在亚历山德拉宫以 4-2 击败博·格雷夫斯，终结了这位 22 岁选手在 PDC 世界飞镖锦标赛上的历史性征程，也让她无缘与卢克·利特尔的四分之一决赛对决。克罗斯在比赛中一度连赢 10 局，取得 3-0 领先，其中包括两次 170 分的牛眼结账。卢克·利特尔以 4-1 击败科尔·德克尔，晋级八强。

rss · The Guardian Sport · 12月29日 22:36

**「背景」** 格雷夫斯此前先后淘汰詹姆斯·韦德、加布里埃尔·克莱门斯和杰克·德雷顿，成为首位闯入 PDC 世界飞镖锦标赛 16 强的女性选手。克罗斯是 2018 年世锦赛冠军。

**「影响」** 格雷夫斯的历史性征程证明女性选手能够在飞镖最高水平赛事中与男子选手同场竞争，这一里程碑对女子飞镖运动具有直接意义。

**标签**: `#darts`, `#PDC World Darts Championship`, `#Beau Greaves`, `#Rob Cross`, `#women&\#x27;s darts`

---

<a id="item-culture-news-5"></a>
### [BBC 因削减 Radio Cymru 经费面临威尔士语标准调查](https://www.bbc.co.uk/news/articles/cxg55y535y61o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

威尔士语专员已对英国广播公司（BBC）启动调查，以核实其拟削减 Radio Cymru（威尔士语电台）900 万英镑经费的计划是否违反威尔士语标准。BBC 于 9 月宣布，为在 2027/2028 年前节省 900 万英镑，将停播 Dros Ginio、周六版 Dros Frecwast、Ar y Marc 及 John Hardy 节目，并推出新节目 Yr Wythnos。活动组织 Cymdeithas yr Iaith 投诉称，BBC 在制定节支方案时未充分考虑威尔士语影响；BBC 威尔士则表示没有违法，并称面临“重大财务挑战”。调查尚在进行，结果未定。

rss · BBC Entertainment &amp; Arts · 12月29日 11:00

**「背景」** 威尔士语标准由 2011 年《威尔士语言措施》引入，要求公共机构等遵守；广播虽在第 67 条下被排除，但副威尔士语言专员表示，某些影响广播的财务或战略决策仍可能受部分标准约束。

**「影响」** 此次调查意味着 BBC 在威尔士语服务上的削减计划将受到法定监督；若认定违规，BBC 可能需重新评估相关决策或采取补救措施。对威尔士语听众而言，Radio Cymru 部分节目已确定停播，新节目 Yr Wythnos 将替代，但调查结果可能影响后续安排。

**标签**: `#Welsh language`, `#BBC`, `#Radio Cymru`, `#language standards`, `#Cymdeithas yr Iaith`

---
{% endraw %}
