---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 395 条内容中筛选出 31 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册表遭重大供应链入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：空前安全修复与后量子密码学初步回应](#item-tech-news-2) ⭐️ 8.0/10
3. [SpaceX 同日修复 Starlink 终端漏洞并支付 10 万美元赏金](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-5) ⭐️ 8.0/10
6. [莫里斯蠕虫原始源代码时隔 38 年被找回并公开](#item-tech-news-6) ⭐️ 7.0/10

**国际时事**
1. [特朗普称美军空袭哈瓦那军事设施 古巴宣布与美国断交](#item-world-news-1) ⭐️ 10.0/10
2. [美国为何袭击古巴哈瓦那港？](#item-world-news-2) ⭐️ 9.0/10
3. [美国对古巴军事基地发动精确打击，古巴谴责违反国际法](#item-world-news-3) ⭐️ 9.0/10
4. [美军对哈瓦那港军事设施发动精确打击](#item-world-news-4) ⭐️ 9.0/10
5. [美国空袭哈瓦那军事设施 古巴宣布断交](#item-world-news-5) ⭐️ 9.0/10
6. [美国空袭古巴 特朗普称可能“走到底”](#item-world-news-6) ⭐️ 9.0/10

**国内时政**
1. [全国人大常委会开始审议首部综合性人工智能法](#item-china-news-1) ⭐️ 9.0/10
2. [美国袭击古巴哈瓦那海军基地](#item-china-news-2) ⭐️ 8.0/10
3. [黄金大外环已建成约 2.6 万公里 剩余不足 1000 公里](#item-china-news-3) ⭐️ 7.0/10
4. [天津印发积分落户管理办法 2027 年 1 月 1 日施行](#item-china-news-4) ⭐️ 7.0/10
5. [中国电信集团云网运营部原副总经理许洪接受审查调查](#item-china-news-5) ⭐️ 7.0/10
6. [河南南阳原市长路红卫被双开](#item-china-news-6) ⭐️ 7.0/10

**科学健康**
1. [全镍位点普鲁士蓝类似物问世，质子电导率创纪录](#item-science-news-1) ⭐️ 7.0/10
2. [首次高分辨率重建 RNA 聚合酶 III 停滞后的恢复过程](#item-science-news-2) ⭐️ 7.0/10
3. [14 万年前丹尼索瓦人前臂骨首次发现](#item-science-news-3) ⭐️ 7.0/10
4. [加州新法禁止寿险等使用基因数据](#item-science-news-4) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [2026 年市场回顾：AI 回调、油价冲击与美联储加息](#item-finance-news-1) ⭐️ 9.0/10
2. [中国科技股遭遇疫情以来最严重年度下跌](#item-finance-news-2) ⭐️ 9.0/10
3. [特朗普不否决芯片出口限制，美股承压](#item-finance-news-3) ⭐️ 8.0/10
4. [Anthropic 算力成本飙升：每 1 美元收入需花 1.17 美元，巴克莱警告烧钱加剧](#item-finance-news-4) ⭐️ 8.0/10

**文化体育**
1. [德·拉·富恩特：从失业到世界杯冠军](#item-culture-news-1) ⭐️ 7.0/10
2. [49 人负于酋长，沙纳汉的宿敌阴影再现](#item-culture-news-2) ⭐️ 7.0/10
3. [波波维奇离任澳大利亚男足主帅，足协面临继任难题](#item-culture-news-3) ⭐️ 7.0/10
4. [世界杯余波：美国新球迷影响难见](#item-culture-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表遭重大供应链入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy，Ansible 的官方集合注册表，遭到重大供应链安全入侵。攻击发生于 12 月 7 日，自该日起直接或通过镜像、缓存下载过集合（collections）的组织应紧急校验其完整性。此次入侵的具体技术细节尚未完全披露，但影响范围覆盖所有通过官方渠道获取组件的用户。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方集合分发仓库，用户通过 ansible-galaxy 命令安装集合。Lava 于 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵其生产基础设施，这意味着通过受信任集合分发的更新可能被篡改。

**「影响」** 受影响组织应核查系统中已安装的 Ansible 集合与角色，记录其版本、路径、来源与安装日期，以确认是否包含 12 月 7 日之后下载的组件；若通过镜像或缓存获取，同样需要校验。

**「社区讨论」** 社区用户 andreashaerter 提供了核查已安装集合与角色的具体方法（版本、路径、来源、安装日期），并已将其转发至 Ansible 论坛；frostbyte64 则认为包管理器仓库目前面临最高风险。另有用户将此次事件类比为 AI 带来的新攻击维度，认为传统防护手段可能被绕过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#security`, `#supply chain`, `#ansible`, `#devops`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：空前安全修复与后量子密码学初步回应](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 正式发布，包含数量空前的安全相关缺陷修复：在 10.6 到 10.7 之间约 2.5 个月内提交的变更数量超过了 2025 年全年。该版本也是 OpenSSH 项目对后量子密码学不确定性的首次回应，重点涉及有限域密码学和 256 位素域椭圆曲线密码学，并移除了压缩支持、引入新的加密方向。对于依赖 SSH 进行远程管理的系统管理员和开发者而言，升级到 10.7 将获得这些安全修复，但需注意该版本仍处于对经典密码学向抗量子方案过渡的早期阶段。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 是继 10.6 之后约 2.5 个月发布的版本；根据发布说明，这两个月内的提交量超过 2025 年全年。此次发布也是项目对后量子密码学不确定性的初步回应，尤其涉及有限域密码和 256 位素域椭圆曲线密码，并开始移除压缩支持。

**「影响与兼容性注意」** OpenSSH 10.7 将默认的 ssh-keygen 密钥类型切换为 ECDSA P-384，并新增复合型 ssh-mldsa87-p384 后量子签名算法；同时该版本标记了 SSH 压缩功能的移除，并修复了 274 个以上由 AI 发现的缺陷。升级到 10.7 的管理员在生成新密钥时应注意到默认密钥类型的变化，并需评估压缩移除对依赖压缩的配置或脚本的影响。

**「社区讨论」** 用户 OneManHorde 对移除压缩表示欢迎，认为压缩层一直违反关注点分离原则，且后来被证实存在加密隐患；另有用户 throw0101c 指出 Ubuntu 24.04 LTS 已提供后量子密码学早期预览 PPA，其中包含 openssh-pq 包（当前为 10.6p2），可供提前测试抗量子方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://privatebyte.com/blog/openssh-10-7-ecdsa-p384-ml-dsa-87-security-guide">OpenSSH 10.7: ECDSA P-384 Default, ML-DSA-87 &amp; Fixes</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#software release`

---

<a id="item-tech-news-3"></a>
### [SpaceX 同日修复 Starlink 终端漏洞并支付 10 万美元赏金](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

对 Starlink 用户和嵌入式安全研究者而言，CCC 大会上的演讲公开了针对 Starlink 用户终端的漏洞利用；据演讲者报告，SpaceX 在报告提交当天修复了 TFTP 守护进程，并支付 10 万美元赏金。随后 SpaceX 邀请两名学生前往雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈。该修复在公开演示前已完成，但演讲已公开攻击细节，可能被用于复现。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是 SpaceX 卫星互联网服务的客户侧设备，运行嵌入式 Linux 固件，其中包含 TFTP 守护进程。本次 CCC 演讲展示了针对该终端的研究，并报告了 TFTP 守护进程中的漏洞。

**「影响」** 对 Starlink 用户而言，公开演示意味着攻击细节已公开，但 SpaceX 已在同一天修复并加固，因此实际风险取决于用户终端是否已更新。由于演讲公开了攻击细节，未更新的终端可能面临复现风险；用户应确认固件已包含该修复。

**「社区讨论」** george\_max 称赞 SpaceX 的响应速度，指出多数 IoT 和路由器厂商通常九个月后才回复；walrus01 则补充视频约 34:30 处显示报告提交当天 SpaceX 就修复了 TFTP 守护进程。另有评论者 solyin 质疑为何向 SpaceX 而非乌克兰方面报告，但该观点未获证据支持。

**标签**: `#security`, `#Starlink`, `#SpaceX`, `#vulnerability research`, `#embedded systems`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系，同时对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。该草案尚处于初次审议阶段，具体条款和最终生效时间仍有待后续立法程序确定。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 这是中国首部人工智能法草案。此前，中国尚未制定专门的人工智能法律，相关治理主要依靠行政法规和部门规章。草案提请全国人大常委会初次审议，是立法程序的第一步，后续还需经过多次审议和修改才能正式通过。

**「对 AI 开发者的合规影响」** 对人工智能开发者和运营者而言，草案一旦通过，将要求其建立覆盖全生命周期的安全风险防治体系，并遵循分级分类治理和动态适应的监管要求；未履行安全义务并导致安全风险或严重后果的，将承担法律责任。当前草案尚处于初次审议阶段，具体条款和生效时间仍可能调整，企业宜提前评估合规差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612283965427194.html">人 工 智 能 法 草 案 提请全 国 人 大常委会会议初次审议 _ 东方财富网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#policy`, `#governance`, `#artificial intelligence`

---

<a id="item-tech-news-5"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被曝出严重漏洞（CVSS 评分 9.8），在 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。公告列出 1.2.0 至 1.2.31 版本受影响，目前尚无修复版本，概念验证代码已公开，漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，尚未分配 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一个用 PHP 编写的开源网络监控工具，通常以 nginx 与 PHP-FPM 的方式部署。该漏洞的利用依赖一种特定的 nginx 配置：nginx 未先检查请求的文件是否存在，就直接将请求交给 PHP-FPM 处理，使攻击者能够访问本不应暴露的 PHP 处理路径。

**「影响与应对」** 对于使用受影响版本且采用上述 nginx 配置的部署，系统管理员应立即采取缓解措施，因为尚无官方补丁。研究人员在实验室复现了攻击，并确认三种配置可阻止攻击：限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0。同时建议审查现有账户与 SNMP 字符串，以排查潜在入侵迹象。

**标签**: `#security`, `#vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-6"></a>
### [莫里斯蠕虫原始源代码时隔 38 年被找回并公开](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

1988 年莫里斯蠕虫（Morris worm）的原始源代码在时隔 38 年后被找回并公开，现可在互联网档案馆（archive.org）获取。这一历史文物为恶意软件与互联网安全研究提供了罕见的原始资料。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫（Morris worm）是 1988 年 11 月 2 日出现的一种自我复制程序，感染了运行 4.2/4.3 版伯克利 UNIX 的 VAX 计算机和 SUN-3 工作站，在约 24 小时内导致约 6000 台联网机器瘫痪。其原始源代码长期被认为已失传或仅存于极少数人手中；康奈尔大学校友资料显示，计算机历史博物馆曾展出过一份包含 99 行代码的版本。此次找回并公开完整原始源代码，为理解这一早期互联网安全事件提供了直接史料。

**「影响」** 该源代码的公开使安全研究人员能够直接分析 1988 年蠕虫的原始实现，为理解早期互联网攻击技术提供了第一手资料。

**「社区讨论」** 评论者 bentley 指出文章存在 AI 生成内容，并质疑作者是否联系了蠕虫作者罗伯特·莫里斯；评论者 sgnelson 则追问档案来源及作者为何“无权”透露。这些是评论者的观点与疑问，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet’s Infancy...</a></li>

</ul>
</details>

**标签**: `#computer security`, `#malware analysis`, `#internet history`, `#source code`, `#vulnerability research`

---

## 国际时事

<a id="item-world-news-1"></a>
### [特朗普称美军空袭哈瓦那军事设施 古巴宣布与美国断交](https://www.rfi.fr/cn/%E7%BE%8E%E6%B4%B2/20261228-%E7%89%B9%E6%9C%97%E6%99%AE%E7%A9%BA%E8%A2%AD%E5%8F%A4%E5%B7%B4%E5%90%8E%E5%A8%81%E8%83%81%E9%87%87%E5%8F%96%E8%BF%9B%E4%B8%80%E6%AD%A5%E5%86%9B%E4%BA%8B%E8%A1%8C%E5%8A%A8-%E5%93%88%E7%93%A6%E9%82%A3%E5%AE%A3%E5%B8%83%E4%B8%8E%E7%BE%8E%E5%9B%BD%E6%96%AD%E4%BA%A4) ⭐️ 10.0/10

美国总统特朗普 12 月 28 日表示，美军当天凌晨轰炸了古巴首都哈瓦那的军事设施，称目标是摧毁无人机及其他武器，并称古巴对美国构成“直接威胁”，不排除采取进一步军事行动。古巴总统迪亚斯-卡内尔驳斥美方指控，古巴政府随后宣布与美国断绝外交关系，并要求美国外交人员限期离境。上述说法分别来自特朗普和古巴官方，目前尚无独立核实。

rss · 法广中文 · 12月28日 21:23

**「背景」** 古巴是共产党执政、长期与美国敌对的国家，美国此前已对古巴实施长期经济封锁，两国关系在空袭前已持续紧张。

**「直接影响」** 古巴政府宣布与美国断交，要求美国外交人员限期离境，并暂停遣返航班；古巴总统迪亚斯-卡内尔称美方空袭“完全无端”，表示古巴将采取一切合法措施自卫，同时希望避免军事升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/28/cuba-us-airstrikes-havana-president-response">Cuba&#x27;s president condemns U.S. strikes, warns of military ...</a></li>
<li><a href="https://www.upi.com/Top_News/World-News/2026/12/28/latam-cuba-us-attack-reactions/6491798471991/">Cuba severs diplomatic ties with U.S. after military attack - UPI</a></li>
<li><a href="https://english.elpais.com/international/2026-12-28/cuba-severs-ties-with-the-us-after-military-strike-on-havana.html">Cuba severs ties with the US after military strike on Havana</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military conflict`, `#diplomatic relations`, `#Trump`

---

<a id="item-world-news-2"></a>
### [美国为何袭击古巴哈瓦那港？](https://www.bbc.co.uk/news/videos/ckr553070prvo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

周一凌晨，美军对古巴哈瓦那港的军事设施和海军船坞发动精确打击。美国总统特朗普称，此次行动“摧毁了哈瓦那港的军事设施和海军船坞”，并称这发生在他将古巴列为“失败国家”数日之后。古巴政府表示，此次袭击违反国际法；古巴总统称袭击“有限”但“完全无正当理由”。BBC 安全事务记者弗兰克·加德纳分析认为，这是美国对主权国家的重大军事升级。

rss · BBC World · 12月28日 14:19

**「背景」** 特朗普在袭击发生前数日将古巴称为&quot;失败国家&quot;，这一表态为理解此次军事行动提供了直接背景。

**标签**: `#United States`, `#Cuba`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [美国对古巴军事基地发动精确打击，古巴谴责违反国际法](https://www.bbc.co.uk/news/videos/c6evvem420gro?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国总统特朗普称，美国对古巴一处军事基地实施了“精确打击”。两名哈瓦那居民向法新社表示，他们看到无人机并听到爆炸声，其中一人称“第一声冲击”把所有人惊醒。古巴政府表示，此次袭击违反国际法，且“完全不合理”。

rss · BBC World · 12月28日 12:07

**「背景」** 美国总统唐纳德·特朗普宣布对古巴军事基地实施“精确打击”，古巴政府谴责此举“完全不合理”并称其违反国际法。

**「美国对古巴空袭引发国际谴责并加剧人道危机」** 此次空袭是自 1961 年猪湾事件以来美国对古巴最直接的军事行动，且发生在美国对古巴实施一年燃料封锁、已引发广泛经济与人道主义危机之后。多国政府与国际机构谴责袭击侵犯主权、违反国际法，使美国在古巴问题上进一步陷入外交孤立，同时加剧古巴本已严峻的燃料短缺与民生困境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>
<li><a href="https://www.cbsnews.com/miami/news/us-cuba-strike-official-responses-12-28-2026/">U.S. strike on Cuba: How leaders, government, institutions ...</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-4"></a>
### [美军对哈瓦那港军事设施发动精确打击](https://www.bbc.co.uk/news/videos/cm0llzyw4p6wo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国总统特朗普周一凌晨在 Truth Social 上宣布，美军对古巴哈瓦那港的一处军事设施和海军船坞实施了“精确打击”，并称“所有进攻性武器”已被摧毁。此前，古巴指责美国“危险地”将该国视为军事威胁。BBC 安全事务记者弗兰克·加德纳表示，特朗普政府对此已酝酿一段时间，此次行动并非突然。目前尚无独立消息来源证实此次打击的具体损失。

rss · BBC World · 12月28日 09:35

**「背景」** 此次空袭并非突发事件。此前古巴政府已指责美国“危险地”将该国视为军事威胁，而特朗普政府也已在公开场合多次释放针对古巴军事设施采取行动的信号。美国与古巴关系长期紧张，此次对哈瓦那港军事设施和海军船坞的打击是这一系列对抗的最新升级。

**「国际反应与法律争议」** 美国对哈瓦那港军事设施和海军船厂的袭击已引发国际社会广泛谴责，多国政府和政要批评美方侵犯古巴主权、违反国际法（tool-2-1）。古巴常驻联合国代表亦谴责此次袭击违反国际法（tool-2-3），美方行动已招致国际法层面的质疑（tool-2-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>
<li><a href="https://www.npr.org/2026/12/28/g-s1-161324/photos-see-aftermath-reaction-us-strikes-cuba">Photos: See the aftermath and reaction to U.S. strikes on Cuba</a></li>
<li><a href="https://apnews.com/article/cuba-us-attack-international-law-self-defense-66c0a0a5470fffeb65057ccc18973f9d">The US strike on Cuba was almost certainly a violation of ...</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#US-Cuba relations`

---

<a id="item-world-news-5"></a>
### [美国空袭哈瓦那军事设施 古巴宣布断交](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

美国东部时间 12 月 28 日凌晨 2 时（格林尼治标准时间 7 时），美军从古巴领空外对哈瓦那港一处军事设施发动精确打击，摧毁了海军船坞和无人机项目。特朗普总统称 F-35 战斗机投下 32 枚炸弹并全部命中目标，称该设施用于“进攻性无人机和导弹计划”；古巴总统迪亚斯-卡内尔表示袭击造成 1 人受伤，称美方“完全无正当理由”。美方称行动由南方司令部领导，但 BBC 尚未独立核实特朗普关于武器项目的说法，伤亡数字可能随调查更新。

rss · BBC World · 12月29日 02:58

**「背景」** 特朗普政府此前数月持续指责古巴威胁美国国家安全，并于 1 月签署行政令指控哈瓦那支持俄罗斯、伊朗等美国敌对国家，同时与中国共享防务和情报能力。自今年年初以来，华盛顿对古巴实施石油封锁，威胁对向古巴供应燃料的国家加征关税，并对古巴官员和企业追加制裁。特朗普此前多次暗示可能采取军事行动推翻古巴共产党政府。

**「影响」** 古巴外长罗德里格斯随后宣布断绝与美国的外交关系，并呼吁海外古巴人动员捍卫和平与国家。美国自今年年初起对古巴实施石油封锁，威胁对向古巴供应燃料的国家加征关税，已使数百万古巴人的日常生活复杂化。英国、法国、德国、墨西哥、伊朗、俄罗斯和中国等国家或谴责袭击或表示关切，其中法国总统马克龙称袭击违反国际法。

**标签**: `#US-Cuba relations`, `#military strike`, `#Havana`, `#geopolitical escalation`, `#Cuba`

---

<a id="item-world-news-6"></a>
### [美国空袭古巴 特朗普称可能“走到底”](https://www.theguardian.com/world/2026/dec/28/cuba-president-miguel-diaz-canel-accuses-us-unjustified-attack-world-leaders-condemn-strike) ⭐️ 9.0/10

据《卫报》报道，美军于 12 月 28 日凌晨对古巴发动空袭，特朗普称这是针对古巴“重大”进攻性无人机和导弹计划的“精确打击”。特朗普拒绝排除进一步行动，警告美国“可能走到底”，暗示可能推动推翻古巴共产党政府。古巴总统米格尔·迪亚斯-卡内尔指责美国发动“无端攻击”，多国领导人对此次单边军事行动表示谴责。特朗普关于打击目标的说法是美方单方面声明，尚未得到独立证实。

rss · The Guardian World · 12月29日 00:42

**「历史背景」** 美国与古巴长期处于敌对状态，美国对古巴实施经济封锁已持续数十年。特朗普政府此次空袭针对古巴的无人机和导弹项目，是两国关系紧张的最新升级。

**「国际社会谴责美国对古巴军事打击」** 美国对古巴的军事打击引发国际社会迅速反应。多国领导人发表声明谴责此次行动，认为其违反国际法和主权原则（tool-2-1）；欧盟呼吁“迅速降级”，中国则谴责美国“赤裸裸的帝国主义”（tool-2-2）。这些反应显示美国此次单边军事行动正面临广泛的外交谴责（tool-2-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/28/nx-s1-6093984/world-react-us-attack-cuba">World leaders react to U . S . attack on Cuba , predominantly with... : NPR</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pmak43V0VoRk1DMExwdEtqaG5TZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - International reaction to US military strikes on Cuba ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba | Donald... | Al Jazeera</a></li>

</ul>
</details>

**标签**: `#Cuba`, `#United States`, `#military strikes`, `#geopolitics`, `#international condemnation`

---

## 国内时政

<a id="item-china-news-1"></a>
### [全国人大常委会开始审议首部综合性人工智能法](https://www.scmp.com/news/china/politics/article/3379549/chinas-top-legislature-begins-reviewing-first-comprehensive-ai-law) ⭐️ 9.0/10

全国人大常委会开始审议中国首部综合性人工智能法草案。该草案由全国人大常委会收到并进入审议程序，旨在平衡人工智能快速发展与安全、伦理及国际合作之间的关系，同时为技术在各行业的增长和应用留出空间。草案目前处于审议阶段，尚未成为正式法律。

rss · SCMP China · 12月28日 09:55

**「背景」** 中国此前对人工智能的治理主要依靠行政法规和政策文件，尚未制定综合性法律。此次提交全国人大常委会审议的草案旨在建立中国首部全国性人工智能综合法律框架，涵盖发展、治理与国际合作等条款。

**标签**: `#AI legislation`, `#National People&\#x27;s Congress`, `#technology governance`, `#China`, `#regulation`

---

<a id="item-china-news-2"></a>
### [美国袭击古巴哈瓦那海军基地](https://www.scmp.com/news/china/military/article/3379579/us-attack-cuba-what-where-and-why-it-was-carried-out) ⭐️ 8.0/10

美国总统特朗普 12 月 28 日在社交媒体上宣布，美军当天对古巴哈瓦那港的军事设施和海军船厂实施“精确打击”，以“消除古巴的进攻性无人机和导弹计划”。古巴总统米格尔·迪亚斯-卡内尔表示，袭击造成一人受伤，但损失程度尚不清楚。此次行动发生在美国近一年前在加拉加斯突袭抓捕委内瑞拉领导人尼古拉斯·马杜罗之后，标志着美古紧张关系显著升级。

rss · SCMP China · 12月28日 12:07

**「背景」** 近一年前，美国在加拉加斯发动军事突袭并抓获委内瑞拉领导人尼古拉斯·马杜罗，美古关系此后持续紧张；此次对哈瓦那海军基地的打击是这一紧张关系的最新升级。

**「直接影响」** 此次袭击直接摧毁了哈瓦那港的无人机设施和海军船坞，造成至少一人受伤；此前美国对古巴实施的一年燃料封锁已引发广泛经济和人道主义危机，袭击进一步加剧了古巴的困境。国际社会普遍谴责此举侵犯主权和违反国际法，这是自 1961 年猪湾事件以来美国对古巴最直接的军事行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.npr.org/2026/12/28/g-s1-161324/photos-see-aftermath-reaction-us-strikes-cuba">Photos: See the aftermath and reaction to U.S. strikes on Cuba</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>

</ul>
</details>

**标签**: `#US-Cuba relations`, `#military strike`, `#geopolitics`, `#international security`, `#Cuba`

---

<a id="item-china-news-3"></a>
### [黄金大外环已建成约 2.6 万公里 剩余不足 1000 公里](https://www.chinanews.com.cn/gn/2026/12-29/10756499.shtml) ⭐️ 7.0/10

交通运输部 12 月 29 日通报，“十五五”期间我国将全面贯通沿边国道 G219、G331 和沿海国道 G228 三条陆路骨干通道，形成“黄金大外环”。截至目前已建成约 2.6 万公里，剩余待贯通路段不到 1000 公里，其中超 800 公里已开工建设。规划里程约 2.7 万公里，预计“十五五”期间建设改造里程超过 7000 公里，实现总体贯通。

rss · 中新网国内 · 12月29日 04:22

**「项目背景」** “黄金大外环”由三条国道组成：全长约 7400 公里的 G228 自辽宁丹东至广西东兴，串联 10 个沿海省区市；全长约 10000 公里的 G219 从广西东兴延伸至新疆喀纳斯，纵贯新疆、西藏、云南、广西；全长约 9200 公里的 G331 横跨东北三省及内蒙古、甘肃、新疆六省区。此次通报是继去年吉林段通车后，交通运输部对整体贯通进度的最新更新。

**「区域影响」** 部分控制性工程已取得进展：福建百崎大桥实现主塔封顶，通车后将畅通 G228 线泉州湾核心区堵点，并串联长三角与粤港澳产业资源；新疆西天山特长隧道正进行冬季施工，建成后将使 G219 昭温公路于 2027 年全线贯通，实现全年全天候通行；吉林段已贯穿 10 个县市区、216 个边境村落，带动沿线冰雪旅游消费升温。剩余待贯通路段主要分布在新疆、西藏、云南、广西、福建等地。

**标签**: `#transportation infrastructure`, `#national highways`, `#border and coastal development`, `#Ministry of Transport`, `#15th Five-Year Plan`

---

<a id="item-china-news-4"></a>
### [天津印发积分落户管理办法 2027 年 1 月 1 日施行](https://www.chinanews.com.cn/gn/2026/12-29/10756485.shtml) ⭐️ 7.0/10

天津市人民政府近日印发《天津市积分落户管理办法》，办法自 2027 年 1 月 1 日起施行，有效期 5 年，明确了积分落户的申请条件、办理流程等事项。持有有效天津市居住证、男性未满 55 周岁、女性未满 50 周岁且符合养老保险缴费条件的来津公民可申请；单位职工需在天津依法连续正常缴纳职工基本养老保险费满 1 年，或自 2014 年 1 月 1 日天津实施居住证管理制度以来累计正常缴费满 3 年，补缴年限、个人缴费年限和异地转入的外省市缴费年限不予计算。办法将新就业形态人员纳入申请范围，在国家和天津市职业伤害保障试点范围内的平台企业注册并接单、从事出行、即时配送、同城货运等工作的人员，满足相应养老保险缴费要求且近 2 年内在津累计缴纳职业伤害保障费不少于 180 天，也可申请。积分落户可通过线上或线下办理，单位职工由所在单位提交申请，新就业形态人员由本人提交申请，不收取任何费用，不受理中介机构代办；实行工作日常态化申请，每季度第一个月第一个工作日开始集中审核上季度申请，年度落户分值线由市发展改革委会同市人社局等相关部门确定并于每年 12 月底前公布。

rss · 中新网国内 · 12月29日 03:50

**「政策背景」** 天津市自 2014 年 1 月 1 日起实施居住证管理制度，积分落户申请条件中涉及养老保险缴费年限的计算以该制度实施时间为起点。此次印发的《天津市积分落户管理办法》自 2027 年 1 月 1 日起施行，有效期 5 年，并将新就业形态人员纳入申请范围。

**「直接影响」** 新规对两类群体产生直接影响。一是新就业形态人员首次被纳入积分落户申请范围，在国家和天津市职业伤害保障试点范围内的平台企业注册接单、从事出行、即时配送、同城货运等工作的人员，满足养老保险缴费要求且近 2 年内在津累计缴纳职业伤害保障费不少于 180 天即可申请，由本人直接提交申请；二是提供虚假信息和材料申请积分落户的，申请人及其所在单位将被取消 1 年内申请资格。此外，取得落户资格的申请人可在本人、配偶、父母、子女名下的天津市合法稳定住所落户，与其他亲属或非亲属共有产权的住房不予落户；无合法稳定住所的可申请单位集体户，或市、区人社部门指定的公共就业和人才服务机构集体户落户。

**标签**: `#积分落户`, `#天津`, `#户籍政策`, `#新就业形态`, `#天津市人民政府`

---

<a id="item-china-news-5"></a>
### [中国电信集团云网运营部原副总经理许洪接受审查调查](https://www.chinanews.com.cn/gn/2026/12-29/10756451.shtml) ⭐️ 7.0/10

中央纪委国家监委驻中国电信纪检监察组与内蒙古自治区纪委监委 12 月 29 日发布消息，中国电信集团云网运营部原副总经理许洪涉嫌严重违纪违法，目前正接受中央纪委国家监委驻中国电信纪检监察组纪律审查和内蒙古自治区呼伦贝尔市监察委员会监察调查。此次调查由中央纪委国家监委驻中国电信纪检监察组与地方监委联合开展，属于对国有企业高级管理人员的纪律审查和监察调查。

rss · 中新网国内 · 12月29日 02:45

**「背景」** 许洪此前担任中国电信集团云网运营部副总经理，该部门为中国电信集团负责云网运营的职能部门。

**标签**: `#反腐败`, `#中国电信`, `#国有企业`, `#纪律审查`, `#官方调查`

---

<a id="item-china-news-6"></a>
### [河南南阳原市长路红卫被双开](https://www.chinanews.com.cn/gn/2026/12-29/10756423.shtml) ⭐️ 7.0/10

河南省纪委监委 12 月 29 日通报，经中共河南省委批准，河南省纪委监委对南阳市委原副书记、市政府原市长路红卫严重违纪违法问题立案审查调查，决定给予其开除党籍、开除公职处分，收缴违纪违法所得，并将涉嫌受贿犯罪问题移送检察机关依法审查起诉。通报称，路红卫对抗组织审查、搞迷信活动，违规收受礼品礼金，通过民间借贷获取大额回报，利用职务便利为他人在项目承揽、施工协调等方面谋取利益，非法收受巨额财物，且在党的十八大后不收敛、不收手。

rss · 中新网国内 · 12月29日 02:30

**「背景」** 路红卫曾任河南省南阳市委副书记、市政府市长。经中共河南省委批准，河南省纪委监委此前对其严重违纪违法问题立案审查调查，此次“双开”决定为该调查的后续处理结果。

**标签**: `#anti-corruption`, `#Henan`, `#Nanyang`, `#disciplinary action`, `#official investigation`

---

## 科学健康

<a id="item-science-news-1"></a>
### [全镍位点普鲁士蓝类似物问世，质子电导率创纪录](https://phys.org/news/2026-12-scientists-nickel-based-prussian-blue.html) ⭐️ 7.0/10

日本九州大学团队首次合成了一种三维骨架中每个金属位点都由镍离子占据的普鲁士蓝类似物（PBA），这种结构此前被认为不可能存在。在实验室测试中，含钠样品对质子（带正电的氢离子）的传导能力超过所有已报道的 PBA。该研究于 2026 年 12 月 28 日发表在《Angewandte Chemie International Edition》上，属于同行评审的合成与性能测量结果，但尚未被独立重复验证。

rss · Phys.org · 12月28日 19:30

**「研究背景」** 普鲁士蓝类似物（PBA）是一类具有开放三维框架结构的材料，其框架通常由两种不同的过渡金属离子分别占据两类配位位点。此前，镍离子被认为无法同时占据所有金属位点，因为其配位几何与框架结构不匹配，这一限制使得镍基 PBA 长期无法合成。该材料在质子传导方面具有潜在优势，而质子传导性能是固体电解质用于燃料电池的关键指标。

**「影响」** 该结果确认了这种全镍位点 PBA 具有已报道 PBA 中最高的质子电导率，为固体电解质材料提供了一个可比较的性能基准；但实际应用前仍需验证其在燃料电池工作条件下的长期稳定性。

**标签**: `#materials science`, `#Prussian blue analog`, `#proton conductivity`, `#fuel cells`, `#nickel`

---

<a id="item-science-news-2"></a>
### [首次高分辨率重建 RNA 聚合酶 III 停滞后的恢复过程](https://phys.org/news/2026-12-visualize-essential-cellular-machinery-recovers.html) ⭐️ 7.0/10

研究人员首次以高分辨率逐步重建了 RNA 聚合酶 III 在转录过程中停滞后的恢复过程，该酶对细胞正常功能至关重要。这项同行评审研究发表在《自然·通讯》上，由 Margarita Salas 生物研究中心（CIB-CSIC）团队利用冷冻电子显微镜技术完成。该发现属于基础分子生物学机制研究，目前尚无直接临床或转化应用。

rss · Phys.org · 12月28日 17:40

**「研究背景」** RNA 聚合酶 III 是负责转录 tRNA、5S rRNA 等小 RNA 的必需酶，由 17 个亚基组成，并与转录因子 TFIIIB 等形成起始复合物。该酶在转录过程中可能发生停滞，而本次研究首次以高分辨率逐步重建了其从停滞状态恢复并继续转录的过程，为理解细胞如何维持基本转录功能提供了结构基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RNA_polymerase_III">RNA polymerase III - Wikipedia</a></li>

</ul>
</details>

**标签**: `#molecular biology`, `#RNA polymerase III`, `#transcription`, `#cryo-electron microscopy`, `#protein structure`

---

<a id="item-science-news-3"></a>
### [14 万年前丹尼索瓦人前臂骨首次发现](https://www.sciencedaily.com/releases/2026/12/261220235624.htm) ⭐️ 7.0/10

科学家在中国西南部一处洞穴中发现了已知第一根丹尼索瓦人前臂骨，同时还有四件其他化石。这根约 14 万年前的骨骼呈现出尼安德特人与现代人特征的意外混合，为理解这一神秘古人类的适应方式提供了新线索。该发现来自一项同行评审的古人类学研究。

rss · ScienceDaily · 12月28日 09:53

**「研究背景」** 丹尼索瓦人是已灭绝的古老人类物种，2010 年科学家首次通过西伯利亚丹尼索瓦洞穴中一枚指骨的 DNA 确认其存在。已知的丹尼索瓦人化石极为稀少，此前发现的标本大多来自该洞穴，而本次在西南中国洞穴中发现的前臂骨是首例已知的丹尼索瓦人前臂骨，为理解其解剖特征和适应能力提供了新的实物证据。

**标签**: `#paleoanthropology`, `#Denisovan`, `#human evolution`, `#fossil`, `#Southwest China`

---

<a id="item-science-news-4"></a>
### [加州新法禁止寿险等使用基因数据](https://www.statnews.com/2026/12/28/california-safeguarding-genetic-information-act-closes-federal-loophole/?utm_campaign=rss) ⭐️ 7.0/10

加利福尼亚州《基因信息保障法》将于 2027 年 1 月 1 日生效，禁止人寿保险、长期护理保险和非健康类伤残保险的承保人使用 DNA 数据做出承保决定。该法于 9 月由州议会通过并签署，使加州成为第二个填补联邦《基因信息反歧视法》重大空白的州。这是一项即将生效的州法律，而非科学研究结果；报道来自 STAT News。

rss · STAT News · 12月28日 09:30

**「背景」** 2008 年联邦《基因信息反歧视法》禁止健康保险和雇主基于基因信息进行歧视，但未覆盖人寿、长期护理和伤残保险，留下空白。加州这项新法正是针对这一空白。

**「影响」** 自 2027 年 1 月 1 日起，加州居民在申请人寿、长期护理或非健康类伤残保险时，保险公司不得将基因检测结果用于承保决定。该法直接改变了这些保险产品的承保规则。

**标签**: `#genetic privacy`, `#health policy`, `#insurance`, `#California`, `#genetic testing`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 开发的 482B 参数扩散 Transformer，可同时生成视频与立体声音频。其 36 层 MoE 层每层含 4,096 个路由专家，路由权重合计 864 GiB，且视频与音频 token 共享注意力，给推理服务带来巨大挑战。

**「方案」** vLLM-Omni 团队按路由头切分专家：八路 Ulysses 下每个 worker 持有两个头及其 512 个专家，用两次 all-to-all 交换激活与结果，使每 token 每头只传一个 512 维向量。在八块 B300 上，将 FlashInfer 路由专家从 BF16 降至 NVFP4，峰值显存从 173.42 GiB 降至 89.41 GiB（降 48.4%），生成时间仅从 113.36 秒变为 111.58 秒；MXFP8 居中。但 RGB 误差随量化加深从 1.44 升至 7.23，且音频质量未评分。针对密集注意力，Sol-Attn 用块摘要近似部分视频交互，在 93,795 token 时加速 3.55×（RTX PRO 6000）。层驻留测试显示 22 层驻留比 8 层每步少传 43.6% 字节，但初始拷贝多 608.7 ms。在华为 Ascend 950 上，MindIE-SD 的 EagleQBSA 稀疏注意力和融合 MoE 进一步降低计算与通信。

**「启示」** 通过专家分片、量化与稀疏注意力，vLLM-Omni 实现了 MAGI-2 的 day-0 支持，但单次计时、未测音频质量及 GPU 数对比不隔离，意味着这些权衡仍需更严格验证。

**标签**: `#MoE diffusion transformer`, `#expert routing`, `#quantization`, `#inference optimization`, `#vLLM-Omni`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 回调、油价冲击与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

2026 年，伊朗战争导致霍尔木兹海峡航运量骤降 96%，美国汽油价格从 2 月底的每加仑 2.98 美元飙升至 3 月底的 3.98 美元；同时，美联储在 9 月和 12 月两次加息，将基准利率区间上调至 4.00%-4.25%。此外，标普 500 指数在 10 月 6 日创下 7,818.93 点的历史收盘新高后，于 11 月陷入回调。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年市场动荡的根源在于多重因素交织：AI 领域资本支出激增引发估值担忧，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年合计资本支出预计达 8,000 亿美元（高盛共识预期）；伊朗战争自 2 月底爆发后扰乱了全球能源供应路线；美联储在新任主席凯文·沃什领导下，因通胀持续高于 2%目标而逆转了此前的宽松政策。

**「影响」** 油价上涨直接推高了美国消费者的燃油成本，而美联储加息则增加了企业和家庭的借贷成本；AI 板块的分化使英伟达年内下跌 24%，但 AMD 和美光股价翻倍，投资者需关注 2027 年 AI 生产力提升能否在不加剧通胀的情况下支撑经济增长。

**标签**: `#AI stocks`, `#Federal Reserve`, `#oil prices`, `#S&amp;P 500`, `#geopolitics`

---

<a id="item-finance-news-2"></a>
### [中国科技股遭遇疫情以来最严重年度下跌](https://www.ft.com/content/170875c3-557b-4b06-a8a9-0150c325d6c0?syn-25a6b1a6=1) ⭐️ 9.0/10

中国股市遭遇严重的科技股抛售，沪深 300 指数有望录得自疫情以来最大年度跌幅。

rss · Financial Times · 12月29日 01:00

**「背景」** 此次抛售由人工智能技术限制措施引发；此前，CSI 300 指数（中国股市基准指数）今年已累计下跌 14%，并在 9 月触及 13 个月低点。

**「影响」** 此次抛售加剧了中国家庭财富缩水和投资者信心下滑，而科技企业本就面临消费需求疲软、盈利困难的局面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/world-indices/articles/wall-street-bets-chinese-stock-021552674.html">Wall Street bets on Chinese stock market recovery after bruising...</a></li>
<li><a href="https://menafn.com/1111724700/Chinese-Stocks-Slide-As-Tech-Selloff-Deepens-On-AI-Restrictions">Chinese Stocks Slide As Tech Selloff Deepens On AI Restrictions</a></li>
<li><a href="https://www.scmp.com/business/china-business/article/3369040/mainland-chinese-stocks-hit-13-month-low-tech-sell-hong-kong-market-holds">Mainland Chinese stocks hit 13-month low on tech sell - off as Hong...</a></li>
<li><a href="https://www.theguardian.com/world/2026/oct/27/chinese-markets-lose-trillions-ai-race-beijing">Chinese markets lose trillions as race for AI supremacy with ...</a></li>
<li><a href="https://www.cnn.com/2026/10/30/markets/china-ai-stocks-selloff-intl-hnk">Why isn’t China’s AI and tech boom saving its stock markets?</a></li>

</ul>
</details>

**标签**: `#Chinese equities`, `#tech sell-off`, `#CSI 300`, `#market disruption`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [特朗普不否决芯片出口限制，美股承压](https://www.bloomberg.com/news/articles/2026-12-28/us-stock-futures-drop-as-china-curbs-cuba-strike-hit-sentiment) ⭐️ 8.0/10

美国总统特朗普表示不会否决限制中国获取人工智能芯片的新立法，美国股市周一因此下滑，同时美国对古巴一处海军船厂的袭击加剧了地缘政治担忧。

rss · Bloomberg Markets · 12月28日 09:37

**「背景」** 特朗普此前反对这项芯片出口管制法案，称其“荒谬”，但决定不否决，法案将于 2026 年 1 月 1 日生效；该法案（MATCH Act）将要求外国公司限制向中国销售用于制造 AI 芯片的设备，否则可能面临美国出口管制。与此同时，美国 12 月 28 日空袭哈瓦那海军船厂，古巴随后宣布与美国断交。

**「影响」** 这项立法将限制中国获取 AI 芯片，直接影响美国半导体企业及中国人工智能产业，并可能加剧中美科技摩擦。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/27/trump-chip-export-sales-china-legislation">Trump says he will not veto bill to toughen controls on AI ...</a></li>
<li><a href="https://finance.yahoo.com/markets/article/trump-wont-sign-chip-export-control-bill-saying-it-does-serious-damage-to-us-china-relations-221512574.html?fr=sycsrp_catchall">Trump won&#x27;t sign chip export control bill, saying it &#x27;does ...</a></li>
<li><a href="https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d">Trump won&#x27;t sign chips export control bill but it will become ...</a></li>
<li><a href="https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-trump-strike-intl-hnk">Cuba latest: US attacks Cuba with airstrikes on Havana shipyard</a></li>
<li><a href="https://www.theguardian.com/us-news/live/2026/dec/28/cuba-strike-attack-us-trump-administration-live-updates?page=with:block-6b2a941d8f08e8d30066ac93">US attack carried out under ‘false’ pretext and Cuba ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#US stocks`, `#semiconductors`, `#export controls`, `#geopolitics`, `#China`

---

<a id="item-finance-news-4"></a>
### [Anthropic 算力成本飙升：每 1 美元收入需花 1.17 美元，巴克莱警告烧钱加剧](https://wallstreetcn.com/articles/3789090) ⭐️ 8.0/10

巴克莱测算显示，Anthropic 每收入 1 美元对应的算力开支将从今年四季度的 0.99 美元升至明年一季度的 1.17 美元，意味着算力账单增速快于收入。公司预计 2027 年现金消耗达 611 亿美元，且 IPO 后资金 76%将在 2029 年底前耗尽。

rss · 华尔街见闻 · 12月29日 04:00

**「背景」** Anthropic 的收入以按量付费为主，前三季度 332 亿美元营收中 263 亿美元来自按量计费，客户可随时停用；而截至 9 月 30 日，公司承诺的算力与数据中心支出达 9009 亿美元，其中 707 亿美元将在未来 12 个月内到期，多数容量无论是否使用都需付费。与此同时，谷歌 Gemini 4 Neon 和 OpenAI 的 GPT-6.3 Astra 在性价比上已超过 Claude Opus 5.5，开发者使用占比明显下滑。

**「影响」** 对投资者而言，Anthropic 股价已计入乐观预期：12 月 21 日单日蒸发逾 2000 亿美元，但圣诞前夜收于 157.05 美元，已超过巴克莱 148 美元目标价。若 AI 需求放缓，公司可能面临产能过剩，而大客户用量收缩与竞争对手降价正在削弱其收入确定性。

**标签**: `#Anthropic`, `#AI industry`, `#cash burn`, `#competition`, `#Barclays`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [德·拉·富恩特：从失业到世界杯冠军](https://www.theguardian.com/football/2026/dec/28/spain-head-coach-luis-de-la-fuente-football-interview) ⭐️ 7.0/10

西班牙队主教练路易斯·德·拉·富恩特在 2026 年世界杯夺冠后接受《卫报》专访，回顾了自己从 2013 年失业、靠一则报纸小广告和一次早餐偶遇进入西班牙足协，到率队捧起世界杯的历程。采访中，他走过从美国带回的六公斤金牌，与老友桑蒂·德尼亚拥抱，并说：“我不相信运气——那是平庸者使用的词。”

rss · The Guardian Sport · 12月28日 21:00

**「背景」** 2013 年，德·拉·富恩特处于失业状态，一则报纸小广告和一次早餐偶遇让他进入西班牙足协工作，此后他一路执教，最终在 2026 年世界杯夺冠。

**标签**: `#football`, `#Spain national team`, `#Luis de la Fuente`, `#World Cup 2026`, `#Sid Lowe`

---

<a id="item-culture-news-2"></a>
### [49 人负于酋长，沙纳汉的宿敌阴影再现](https://www.theguardian.com/sport/2026/dec/28/kyle-shanahan-san-francisco-49ers-kansas-city-chiefs) ⭐️ 7.0/10

在周日对阵堪萨斯城酋长队的比赛中，13 胜 1 负的旧金山 49 人队失利。此前他们以总 DVOA 和进攻 DVOA 均列联盟第一，并创下 NFL 史上最长的连续 14 场净胜码数纪录，四分卫布罗克·珀迪和线卫弗雷德·华纳分别是 MVP 和最佳防守球员的热门人选。这场失利暴露了这支被视为联盟最佳球队的弱点，并延续了酋长队对主教练凯尔·沙纳汉的压制——此前沙纳汉已两次在超级碗中输给酋长队。

rss · The Guardian Sport · 12月28日 09:13

**「背景」** 旧金山 49 人此前以 13 胜 1 负领跑 NFL，总 DVOA 和进攻 DVOA 均列第一，并创下连续 14 场净胜码数领先对手的联盟历史纪录。堪萨斯城酋长是凯尔·沙纳汉执教 49 人期间的老对手，此前两次超级碗均击败旧金山，因此这场失利延续了酋长对沙纳汉球队的压制。

**「直接影响」** 这场失利使 49 人队战绩变为 13 胜 2 负，可能影响国联头号种子的竞争；同时，珀迪的 MVP 热门地位因败给直接竞争对手而受到削弱。

**标签**: `#NFL`, `#San Francisco 49ers`, `#Kansas City Chiefs`, `#Kyle Shanahan`, `#Brock Purdy`

---

<a id="item-culture-news-3"></a>
### [波波维奇离任澳大利亚男足主帅，足协面临继任难题](https://www.theguardian.com/football/blog/2026/dec/29/socceroos-tony-popovic-exit-football-australia-uncertainty) ⭐️ 7.0/10

托尼·波波维奇（Tony Popovic）已卸任澳大利亚男足主帅一职。他在 2026 年世界杯前获合同延期，但该协议定于 2027 年 3 月结束，早于被推迟至 2027 年 12 月的亚洲杯。波波维奇在 11 月国际比赛窗口后的最后一场新闻发布会上对去留态度模糊，如今他的离开使澳大利亚足协（Football Australia）面临在亚洲杯前果断任命本土继任者的任务。

rss · The Guardian Sport · 12月28日 14:00

**「波波维奇离任背景」** 波波维奇在 2026 年世界杯前获得续约，合同原定于 2026 年 3 月到期，而非延续到亚洲杯之后。由于亚洲杯已推迟至 2027 年 12 月，他的离任使澳大利亚足协在寻找本土继任者时面临时间空档。

**「对澳大利亚足协的影响」** 波波维奇离任后，澳大利亚足协需在 2027 年 12 月亚洲杯前确定本土继任者；由于他转投俱乐部执教，足协已表示将启动新帅遴选，球队备战和阵容磨合的时间窗口因此缩短。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/football/2026/dec/28/tony-popovic-socceroos-coach-successor-search-begins-football">Tony Popovic steps down to leave FA scrambling to... | The Guardian</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-28/socceroos-tony-popovic-departs-as-coach-australia-football/107540028">Tony Popovic departs as Socceroos coach to chase opportunity in...</a></li>

</ul>
</details>

**标签**: `#Socceroos`, `#Tony Popovic`, `#Football Australia`, `#Australian football`, `#coaching change`

---

<a id="item-culture-news-4"></a>
### [世界杯余波：美国新球迷影响难见](https://www.theguardian.com/football/2026/dec/28/in-the-us-the-2026-world-cup-already-feels-like-little-more-than-a-moment-in-time) ⭐️ 6.0/10

《卫报》记者亚历山大·阿布诺斯在 12 月 28 日发表反思文章，回顾 2026 年世界杯在美国的余波。他写道，自己珍藏着西雅图体育场、BC 广场和纽约/新泽西体育场的草皮碎块、记者证和给两岁孩子的迷你足球等纪念品，也记得在酒吧观看英格兰对墨西哥比赛的喧闹场景。他认为世界杯确实培养了一批新球迷，但他们对美国足球的影响目前还难以看清。文章属于个人反思，而非对赛事成果的确认。

rss · The Guardian Sport · 12月28日 18:00

**「背景」** 这篇随笔是作者的个人回顾，他在 2026 年世界杯期间进行写作和播客工作，文章发表于《卫报》足球版块。他反思这项赛事是否在美国创造了持久的足球迷群体。

**「赛事热度与后续影响」** 2026 年世界杯于 6 月 11 日至 7 月 19 日举行，西班牙最终夺冠，赛事累计观众超过 360 万人次，创下历史纪录。美国足协首席商务官戴维·赖特称这是美国足球史上“最重要的时刻”，但本文作者亚历山大·阿布诺斯认为，赛事是否真正培养出一批长期球迷，目前还难以看出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_FIFA_World_Cup">2026 FIFA World Cup - Wikipedia</a></li>
<li><a href="https://sports.yahoo.com/video/2026-world-cup-biggest-moment-181420147.html">2026 World Cup : This is the &#x27;biggest moment&#x27; in U . S . soccer history</a></li>
<li><a href="https://www.tiktok.com/discover/usa-has-the-third-fan-base-of-the-world-cup">Usa Has The Third Fan Base of The World Cup | TikTok</a></li>

</ul>
</details>

**标签**: `#soccer`, `#2026 World Cup`, `#US soccer`, `#cultural impact`, `#Alexander Abnos`

---
{% endraw %}
