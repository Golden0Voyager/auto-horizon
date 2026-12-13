---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

{% raw %}
> 从 326 条内容中筛选出 24 条重要资讯。

---

**科技新闻**
1. [OpenAI 用 Lean 形式化证明 abc 猜想等三项命题](#item-tech-news-1) ⭐️ 9.0/10
2. [GPU 图像匹配在阿尔茨海默病论文中发现重复图像](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 辅助验证扩展黎曼假设，证明含 5 处未完成标记](#item-tech-news-3) ⭐️ 8.0/10
4. [联发科 Wi-Fi 驱动曝多个漏洞：WPA2/WPA3 认证可被绕过](#item-tech-news-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 关键安全更新](#item-tech-news-5) ⭐️ 7.0/10
6. [SECOM 因时间种子生成可预测证书序列号，101 万张受影响](#item-tech-news-6) ⭐️ 7.0/10

**国际时事**
1. [塞尔维亚炸药厂爆炸致 11 死 1700 余伤](#item-world-news-1) ⭐️ 8.0/10
2. [中国汽车欧洲份额首超日本，美国拟禁中国车](#item-world-news-2) ⭐️ 8.0/10
3. [特朗普宣布普京同意乌克兰节日停火 泽连斯基支持](#item-world-news-3) ⭐️ 8.0/10
4. [美国对特定量子及半导体技术实施出口许可](#item-world-news-4) ⭐️ 8.0/10
5. [比利时首相德韦弗因预算僵局辞职](#item-world-news-5) ⭐️ 7.0/10
6. [密尔沃基清真寺遭新纳粹枪手袭击致一死一伤](#item-world-news-6) ⭐️ 7.0/10

**国内时政**
1. [中央经济工作会议定调 2027 年：就业优先与稳市机制](#item-china-news-1) ⭐️ 8.0/10

**科学健康**
1. [Beam 碱基编辑疗法消除镰状细胞病疼痛](#item-science-news-1) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [欧英日央行下周预计同步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [中央经济工作会议部署 2027 年经济工作 内需居六个重大问题之首](#item-finance-news-2) ⭐️ 9.0/10
3. [王国控股将以 38 亿美元从公共投资基金收购利雅得银行股份](#item-finance-news-3) ⭐️ 8.0/10
4. [澳大利亚拍卖房屋连续第五周多数流拍](#item-finance-news-4) ⭐️ 8.0/10
5. [俄方支持的金融科技计划被指利用 Tether 洗钱 100 亿美元](#item-finance-news-5) ⭐️ 8.0/10

**文化体育**
1. [格里夫斯 3-0 胜韦德，成 PDC 世锦赛第二位赢球女性](#item-culture-news-1) ⭐️ 9.0/10
2. [Mao Shimada wins Grand Prix Final with record quad](#item-culture-news-2) ⭐️ 8.0/10
3. [阿斯顿·马丁 F1 员工因以色列无人机合作辞职](#item-culture-news-3) ⭐️ 7.0/10
4. [约书亚胜富里，胜利献给亡友](#item-culture-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 用 Lean 形式化证明 abc 猜想等三项命题](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 于 12 月 12 日公开 12 篇由内部模型生成的数学文稿，声称已用 Lean 给出 abc 猜想、沙纽尔猜想和扩展黎曼假设的形式化证明。麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明均通过相关检查，但部分扩展结论及完整代码库仍有待进一步核验。该批文稿为预印本，机器检查提供了较强可信度，但尚不能视为最终确认。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想研究整数加法与质数乘法之间的关系，沙纽尔猜想涉及圆周率 π 和自然常数 e 等数之间的代数关系，扩展黎曼假设则有助于揭示质数的分布规律。12 月 7 日，Levent Alpöge 曾宣布与同事用 Claude 获得相关结果；本次 OpenAI 文稿提供了独立的形式化证明路径。

**「影响」** 对数学研究者而言，Lean 机器验证使核心证明可被独立复核，但部分扩展结论和完整代码库尚未核验，因此目前只能视为高可信预印本，而非最终确认。

**「社区讨论」** 有评论者指出，本次文稿包含扩展黎曼假设的证明，与 Alpöge 12 月 7 日宣布的 GRH 证明相互独立，三周内出现两个不同黎曼假设证明；另有评论者 bhouston 质疑 Alpöge 预告后未发布结果，Tiberium 则提到完整 Lean 证明约 10 万行代码，其中 abc 约 2.7 万行、超越性约 7 万行。

**标签**: `#abc conjecture`, `#Lean formalization`, `#OpenAI`, `#number theory`, `#AI for mathematics`

---

<a id="item-tech-news-2"></a>
### [GPU 图像匹配在阿尔茨海默病论文中发现重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

一项基于 GPU 的图像匹配分析在阿尔茨海默病研究论文中发现了重复使用的图像，为科研诚信审查提供了新工具。该方法将同一研究者的每个图像区域与其他所有图像区域进行比对，可识别经过裁剪、缩放、旋转、镜像、重新着色和对比度反转的重复图像，成本不到 100 美元，在一张 GPU 上运行数天即可完成。分析存在局限：被撤稿论文的图文件会丢失，许多 NIH 作者手稿也从未包含这些图。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 图像取证是科学诚信领域的重要工具，用于检测论文中重复或篡改的图片。GPU 加速的图像匹配技术能够在大规模语料中快速比对图像区域，但需要区分合法重复（如放大图、共享对照、通道拆分）与不当重复。

**「具体影响」** 按作者估算，约 700–1,100 篇阿尔茨海默病论文存在图像复用或篡改，其中仅 60–140 篇已被撤稿，意味着约 80–95% 的问题论文尚未被发现。由于该筛查方法可规模化执行，期刊和资助机构有低成本手段在投稿或资助评审中实施类似检查，但目前尚未普遍采用，导致大量问题论文仍留在文献中。

**「社区讨论」** 一位引用量较高的阿尔茨海默病研究者（h 指数 35）反驳了“伪造论文导致该领域误入淀粉样蛋白假说歧途”的常见误解，称淀粉样蛋白作为驱动因素和病因的证据是医学界重复验证最多的发现之一。另有评论者质疑：既然单人用一张 GPU 花几天、不到 100 美元就能完成此类筛查，为何期刊不在每篇投稿时都运行这一检查？

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>

</ul>
</details>

**标签**: `#scientific integrity`, `#image forensics`, `#Alzheimer&\#x27;s research`, `#GPU computing`, `#AI`

---

<a id="item-tech-news-3"></a>
### [AI 辅助验证扩展黎曼假设，证明含 5 处未完成标记](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

AI 辅助的扩展黎曼假设验证工作已在 MIT 数学系页面发布，但该证明并不完整：其中包含 5 处 &\#x27;sorry&\#x27; 标记，在 Lean 形式化系统中表示未完成的证明义务。该工作延续了此前 Anthropic 对黎曼假设的验证路线，使用 Lean 进行形式化验证。由于 &\#x27;sorry&\#x27; 的存在，该结果应被视为部分进展而非完整证明，但仍是 AI 用于数学形式化验证的重要尝试。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**「此前验证进展」** 该形式化验证工作并非首次出现。约三周前的报道称，已发布的 Lean 源码可无错编译，五个核心定理仅依赖三条标准公理，且每个模块都通过 Lean 内核重放；约五小时前的报道则称，独立重放已接受全部 2,008 个编译模块，零错误。这些进展构成了当前关于 AI 生成证明可靠性与价值的讨论背景。

**「黎曼猜想证明获形式化验证确认」** 2026 年 11 月 21 日，Lean FRO 与 Mathlib Initiative 宣布已形式化验证该证明，并确认命题与证明均正确；这意味着数学界现在拥有一个机器可检查的黎曼猜想证明，无需依赖人工逐行审查即可信赖其结论。对形式化验证社区而言，这一事件表明 Lean/Mathlib 已能承载重大开放问题的完整证明，为后续大规模数学形式化提供了可复用的基础设施。

**「社区讨论」** 社区讨论中，用户 Incipient 指出该证明包含 5 处 &\#x27;sorry&\#x27; 标记，质疑其是否算作有效证明；用户 verandaguy 则质疑 AI 生成的证明是否具有与传统数学证明相同的价值，而用户 icyfox 提到此前 Anthropic 的黎曼假设验证工作，认为一旦证明通过多个内核的验证，可信度将接近 100%。

<details><summary>参考链接</summary>
<ul>
<li>RH Lean proof: verification files</li>
<li>Lean Kernels Accept All 2,008 Modules of OpenAI Riemann Proof | AI Weekly</li>
<li>The AI Riemann hypothesis proof is true, independent mathematicians confirm | Scientific American</li>
<li>Anthropic mathematician claims AI-assisted proof of the Riemann hypothesis | New Scientist</li>
<li>Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#formal verification`, `#Lean`, `#Riemann hypothesis`, `#automated theorem proving`

---

<a id="item-tech-news-4"></a>
### [联发科 Wi-Fi 驱动曝多个漏洞：WPA2/WPA3 认证可被绕过](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究员 Mohammed al-Ramadany 于 12 月 12 日披露，联发科 mt\_wifi 驱动存在多个漏洞，在 GL.iNet GL-MT6000 路由器上实测可绕过 WPA2/WPA3 认证，攻击者无需密码即可接入网络。此外，攻击者还能恢复 WPA3 会话密钥，或在认证前触发路由器重启（预认证拒绝服务）。研究人员检查过的固件均未修复这些漏洞，影响范围覆盖广泛使用联发科芯片的消费级路由器。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「技术背景」** 联发科 mt\_wifi 驱动与常见的 mt76 不同，它不依赖用户态的 hostapd，而是在内核中直接处理 Wi-Fi 认证、WPA2/WPA3 四次握手、SAE 和 WPS 流程（tool-1-2）。WPA2 与 WPA3 是 Wi-Fi 联盟先后推出的无线安全标准，WPA3 以 SAE 取代了 WPA2 的 PSK 认证方式（tool-1-1）。因此，该驱动内核态实现中的缺陷可能绕过认证或恢复会话密钥，影响范围取决于路由器固件是否包含修复（tool-1-3）。

**「对用户的影响」** 在 GL.iNet GL-MT6000（固件 4.11.4，mt\_wifi 7.6.7.1）上，攻击者可在不知道 Wi-Fi 密码的情况下加入 WPA2 或 WPA3 网络并获得 DHCP 租约，还能恢复 WPA3 会话密钥或在认证前触发路由器重启；关闭 WPS 并不能阻止攻击。该漏洞位于联发科闭源 mt\_wifi 驱动中，除 GL.iNet 外，ASUS、TP-Link、小米和 Cudy 等品牌的部分家用或小型办公路由器也可能受影响。截至 12 月 12 日披露时，研究人员检查过的固件均未修复，用户应关注厂商固件更新，并在补丁发布前考虑暂时关闭受影响设备的无线功能或改用有线连接。

**「社区讨论」** 社区讨论中，有用户指出 WPS 漏洞在 WPS 被禁用时仍可被利用并非首次出现，15 年前就有类似认证绕过漏洞影响多品牌家用路由器；另有用户提到 Broadcom 家用路由器 Wi-Fi 栈也发现过类似缺陷，可导致未认证无线远程代码执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access">Wi - Fi Protected Access - Wikipedia</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://joho-todai.com/en/gl-mt6000-wifi-authentication-bypass-mediatek-driver-vulnerability/">MediaTek Driver Flaw Lets Devices Bypass Wi-Fi Authentication ...</a></li>
<li><a href="https://shattered.io/mediatek-mt-wifi-eight-flaws-wpa2-wpa3-password-bypass-routers-dec-13/">MediaTek Wi-Fi Flaws: 8 Bugs Bypass WPA2, WPA3 Passwords</a></li>

</ul>
</details>

**标签**: `#security`, `#MediaTek`, `#Wi-Fi`, `#WPA2/WPA3`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 2026.12.2 已发布，这是一个关键安全更新，用于修复一个严重的安全漏洞。官方公告未披露漏洞的具体技术细节，但社区讨论将其与 orjson 库的未修补漏洞联系起来。所有 Home Assistant 用户应尽快升级到该版本以降低风险。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 此前已就 orjson 库的严重安全漏洞发布警报，指出 2026.12.2 版本将替换该库；本次更新正是落实这一修复。

**「对用户的影响」** Home Assistant 2026.12.2 修复的漏洞源于 orjson 序列化库，涉及 CVE-2026-111182、CVE-2026-111186、CVE-2026-111189、CVE-2026-120505 和 CVE-2026-120506，攻击者可通过处理不可信数据实现任意代码执行或篡改数据。使用远程访问、暴露在公网或处理不可信输入的用户应尽快升级到 2026.12.2；仅通过 WireGuard 等内网方式访问的用户风险较低，但仍建议升级。

**「社区讨论」** 用户 wumms 报告升级到 2026.12.2 后丢失了所有设备名称，并怀疑其配置未覆盖迁移场景；而 calpaterson 则称赞 Home Assistant 升级流程简单可靠。另有用户 acidburnNSA 表示仅通过 WireGuard 访问，认为自身风险较低。

<details><summary>参考链接</summary>
<ul>
<li>Update Home Assistant Core to address orjson vulnerabilities | Home Assistant Alerts</li>
<li>Critical security update in Home Assistant 2026.12.2 - Home Assistant</li>
<li>Pinned orjson 3.13.0 is affected by five CVEs, as is every upstream release since 3.10.6 · Issue #197750 · home-assistant/core · GitHub</li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#orjson`, `#vulnerability`

---

<a id="item-tech-news-6"></a>
### [SECOM 因时间种子生成可预测证书序列号，101 万张受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 通报日本 CA 运营商 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器种子来生成证书序列号，导致 101 万张证书的序列号可预测、可复现。SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响；但截至 11 月 30 日仍有 143,179 张受影响证书有效。该问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日在 Bugzilla 通报，依赖这些证书的网站和用户应关注其信任状态。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号是 X.509 证书中用于唯一标识证书的字段，其随机性对于防止证书伪造和预测至关重要。SECOM 的部分签发环境以启动时间作为随机数生成器种子，导致序列号可被复现，削弱了证书的不可预测性。

**「证书撤销与替换要求」** 受影响的 TLS 和 S/MIME 用户证书将于 2026 年 12 月 19 日前被撤销；SECOM 已确认私钥未泄露，但证书持有者需在截止日期前更换证书，否则依赖这些证书的服务可能中断。Mozilla 的 Bug 评论同时指出，序列号可预测性目前尚未形成已知的实际攻击路径，因此风险主要来自合规撤销而非已证实的利用。

<details><summary>参考链接</summary>
<ul>
<li>2096366 - SECOM: Predictable subscriber certificate serial numbers due to time-dependent seeding of SHA1PRNG</li>
<li>2104473 - SECOM: Delayed revocation of TLS and S/MIME subscriber certificates with predictable serial numbers Bug #2096366</li>
<li>SECOM Certificates to Be Revoked by December 19, 2026: Affected CAs and Steps - SmartScope</li>

</ul>
</details>

**标签**: `#security`, `#certificate authority`, `#PKI`, `#vulnerability`, `#Mozilla`

---

## 国际时事

<a id="item-world-news-1"></a>
### [塞尔维亚炸药厂爆炸致 11 死 1700 余伤](https://www.theguardian.com/world/live/2026/dec/13/serbia-aftermath-deadly-blast-explosive-factory-prva-iskra-baric-belgrade-latest-updates) ⭐️ 8.0/10

截至 12 月 13 日，塞尔维亚巴里奇镇一家国有炸药厂发生强烈爆炸，已造成至少 11 人死亡、超过 1700 人受伤。爆炸发生在当地时间凌晨 3 时左右，工厂生产 TNT 等烈性炸药，冲击波损坏数千栋房屋，当地约 6000 名居民中多数已疏散。代理国防部长布拉蒂斯拉夫·加希奇表示不排除破坏行为，代理总统亚历山大·丘皮奇已召集国家安全委员会会议。伤亡数字由当地官员公布，可能随救援进展而变化。

rss · The Guardian World · 12月13日 09:33

**「背景」** 该厂建于 1938 年，曾是巴尔干地区最大的炸药厂之一，生产军用和民用炸药及国防材料。2006 年，巴里奇同一工厂发生爆炸，造成 3 名工人死亡、3 人受伤；1999 年北约轰炸南斯拉夫期间，该厂在空袭中严重受损。此次事件发生在塞尔维亚政治过渡期：学生名单在 10 月议会选举中获胜但尚未组阁，现任政府负责协调应对。

**「直接影响」** 爆炸的直接后果已显现：巴里奇及周边数千栋房屋受损，多数居民撤离；贝尔格莱德医院持续收治伤者，医护人员放弃休息返岗，红十字会发放毯子和瓶装水，市中心血站外有人排队献血。代理总统丘皮奇呼吁民众避免猜测，将现场处置交给应急和专业人员；政府宣布全国哀悼三天。由于涉事工厂生产军用炸药，且代理国防部长未排除破坏，事件对塞尔维亚国防工业安全及政治过渡期稳定构成直接考验。

**标签**: `#Serbia`, `#industrial disaster`, `#explosion`, `#defense industry`, `#national security`

---

<a id="item-world-news-2"></a>
### [中国汽车欧洲份额首超日本，美国拟禁中国车](https://www.bbc.com/zhongwen/articles/cvn0d7n64djwo/trad?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

市场研究机构 Dataforce 数据显示，2026 年第三季度中国品牌在欧洲的注册量同比增长约一倍，市场份额达 12.7%，首次在一个完整季度内超过日本品牌的 11.9%；五年前这一数字仅约 1%。美国众议院 12 月 9 日口头表决一致通过《2026 年联网车辆安全法》，拟禁止中国、俄罗斯、伊朗和朝鲜的汽车在美国进口、销售及生产，禁令至少持续至 2042 年，法案尚待参议院通过及总统签署。欧盟 12 月 7 日确认以“最低进口价格”机制替代对华电动车高额关税。上述市场数据来自 Dataforce，法案尚未生效，相关数字可能随最终统计调整。

rss · BBC 中文 · 12月13日 05:02

**「背景」** 上世纪七八十年代，日本车企曾以小型车大举进入美国市场，1981 年在美方压力下接受“自愿出口限制”，每年出口上限约 168 万辆，随后本田、丰田等相继在美建厂实现本土化生产。2024 年 10 月，欧盟在 10%基础关税上对中国电动车加征最高 35.3%的反补贴税，今年 1 月发布价格承诺指导文件，12 月 7 日中欧确认以“最低进口价格”机制替代高额关税。这些是理解当前中国车反超与欧美政策回应的直接背景。

**「影响」** 美国禁令若生效，将适用于任何中资持股逾两成的车企，2030 年起门槛收紧至 15%，连中资持股近两成的德国品牌都可能受波及；但中国品牌目前在美份额不足 1%，短期商业冲击有限。欧盟的“最低进口价格”机制则把竞争转向价格与本地化，中国车企已通过比亚迪在匈牙利、土耳其、泰国和巴西设厂、奇瑞落地西班牙等方式加速绕开壁垒。对日系品牌而言，中国本土零售份额 9 月跌至 10.7%、11 月进一步滑落至 9.2%，东南亚市场中日份额差距也在收窄，显示其传统优势区域正被侵蚀。

**标签**: `#China`, `#Japan`, `#automotive industry`, `#trade policy`, `#electric vehicles`

---

<a id="item-world-news-3"></a>
### [特朗普宣布普京同意乌克兰节日停火 泽连斯基支持](https://www.dw.com/zh/%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%99%AE%E4%BA%AC%E5%90%8C%E6%84%8F%E8%8A%82%E6%97%A5%E5%81%9C%E7%81%AB%E3%80%80%E6%B3%BD%E8%BF%9E%E6%96%AF%E5%9F%BA%E8%A1%A8%E7%A4%BA%E6%94%AF%E6%8C%81/a-80207832?maca=chi-rss-chi-all-1127-rdf) ⭐️ 8.0/10

美国总统特朗普 12 月 11 日表示，他与俄罗斯总统普京通话后，普京同意在乌克兰实施两段节日停火：12 月 31 日至 1 月 2 日（新年）和 1 月 6 日至 8 日（东正教圣诞节），双方还在考虑 12 月 24 日至 26 日停火。特朗普称，两国领导人确认落实此前在阿布扎比谈判中达成的换俘安排，将让 3404 名战俘回家，俄乌各占一半。乌克兰总统泽连斯基随后在 X 平台上表示支持停火提议，并再次邀请特朗普访问乌克兰，同时呼吁美国提供&quot;爱国者&quot;导弹。停火消息公布前，基辅发生汽车炸弹爆炸致 4 人死亡，扎波罗热遭袭致至少 25 人死亡，乌克兰指责俄罗斯策划了这些袭击。

rss · 德国之声中文 · 12月12日 11:25

**「背景」** 2022 年 2 月全面战争爆发以来，俄乌双方曾于 10 月下旬在俄占城市奥列什基实现为期数天的局部停火，据称在美国第一夫人梅拉尼娅协助下达成，是全面战争爆发以来最重要的一次停火。此次换俘安排则源于此前在阿布扎比举行的谈判。

**「影响」** 若换俘安排落实，3404 名战俘（俄乌各约 1702 人）将获释，这将是 2022 年全面战争爆发以来规模最大的换俘行动之一。节日停火若生效，将覆盖新年和东正教圣诞节期间，为乌克兰平民提供短暂喘息，但特朗普的宣布尚未得到俄方或战场上的独立证实。

**标签**: `#Russia-Ukraine war`, `#ceasefire`, `#diplomacy`, `#prisoner exchange`, `#Trump-Putin`

---

<a id="item-world-news-4"></a>
### [美国对特定量子及半导体技术实施出口许可](https://www.rfi.fr/cn/%E5%9B%BD%E9%99%85/20261212-%E7%BE%8E%E5%B0%86%E5%AF%B9%E7%89%B9%E5%AE%9A%E9%87%8F%E5%AD%90%E5%8F%8A%E5%8D%8A%E5%AF%BC%E4%BD%93%E5%95%86%E5%93%81-%E8%BD%AF%E4%BB%B6%E5%92%8C%E6%8A%80%E6%9C%AF%E5%AE%9E%E6%96%BD%E5%87%BA%E5%8F%A3%E8%AE%B8%E5%8F%AF%E8%A6%81%E6%B1%82) ⭐️ 8.0/10

据周五披露的《联邦公报》公告，美国政府将对特定关键的量子和半导体商品、软件和技术实施全球出口许可要求。该公告显示，特朗普政府担忧这些技术可能对常用加密技术的安全性构成威胁。此举意味着相关产品出口至全球任何目的地均需获得美国许可。

rss · 法广中文 · 12月12日 12:30

**「背景」** 美国商务部工业与安全局（BIS）此前已于 2026 年 11 月 19 日发布《联邦公报》规则，将先进半导体的出口许可要求扩展至印度尼西亚、马来西亚、新加坡、泰国和巴西等国；此次新规进一步将全球许可要求覆盖至特定量子与半导体商品、软件和技术，并新增一项基于国家安全（RS）的管制理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kpmg.com/us/en/taxnewsflash/news/2026/12/bis-quantum-semiconductor-export-controls.html">U.S. BIS implements worldwide export controls on critical ...</a></li>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Federal Register :: Addressing Remote Access to Advanced ...</a></li>
<li><a href="https://public-inspection.federalregister.gov/2026-25447.pdf">BILLING CODE 3510-33-P https://www.federalregister.gov/d/2026 ...</a></li>

</ul>
</details>

**标签**: `#United States`, `#export controls`, `#quantum technology`, `#semiconductors`, `#technology policy`

---

<a id="item-world-news-5"></a>
### [比利时首相德韦弗因预算僵局辞职](https://www.bbc.co.uk/news/articles/c9772g3v4ng6o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

比利时首相巴特·德韦弗于 12 月 12 日宣布辞职，此前其领导的五党执政联盟数月来未能就预算削减达成协议。国王菲利普已接受辞呈，并要求政府继续处理日常事务，德韦弗将以看守身份留任。德韦弗在声明中表示，公共债务的“历史性螺旋”已难以为继，但联盟内社会主义政党 Vooruit 拒绝支持削减方案，主张对富人增税并减少养老金和医疗领域的削减。

rss · BBC World · 12月12日 19:03

**「背景」** 德韦弗领导的五党联盟于 2025 年 2 月宣誓就职，此前新弗拉芒联盟（NVA）在 2024 年联邦选举中成为议会第一大党。数月来，联盟因 Vooruit 拒绝支持其他四党同意的预算计划而陷入僵局；国王曾在 11 月拒绝接受德韦弗的首次辞职，给予其更多谈判时间，但最终未果。比利时在 2010-11 年曾创下 541 天无民选政府的和平民主国家纪录。

**「影响」** 看守政府将按临时预算运作，直至继任者任命或提前选举；此前针对削减计划的罢工已导致数百航班取消和公共交通严重中断。

**标签**: `#Belgium`, `#government collapse`, `#budget crisis`, `#coalition politics`, `#European politics`

---

<a id="item-world-news-6"></a>
### [密尔沃基清真寺遭新纳粹枪手袭击致一死一伤](https://www.bbc.co.uk/news/articles/cq4gnd3v81dro?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

12 月 11 日（周五）下午约 13 时 15 分，19 岁的凯登·菲特雷（Kaiden Fitterer）身穿带有纳粹标志的防弹衣，在威斯康星州密尔沃基的伊斯兰达瓦中心（Islamic Dawah Center）外开枪，造成 21 岁的志愿保安大卫·奥斯顿（David Alston，又名达乌德）死亡，另有一人受伤。警方称，枪手在袭击前于 Telegram 上分享了直播链接并发布新纳粹主义言论，其动机为对穆斯林的敌意。枪手随后被一名武装旁观者击毙，密尔沃基警察局长杰弗里·诺曼称该行为“英勇”，防止了更多伤亡。诺曼将此次事件定性为“针对穆斯林社区的定向袭击”。

rss · BBC World · 12月12日 14:21

**「背景」** 此次袭击发生之际，美国穆斯林社区正面临日益增长的仇恨犯罪威胁。美国伊斯兰关系委员会（CAIR）称此次枪击“悲剧性地在意料之中”，并呼吁全国伊斯兰机构加强安保。此前，5 月 19 日圣地亚哥也曾发生清真寺袭击事件，警方当时公布了事件经过。

**「影响」** 袭击发生后，纽约和洛杉矶的执法部门加强了清真寺及宗教场所周边的巡逻。纽约市长佐赫兰·马姆达尼表示，当地警方已“出于预防目的”加强对清真寺及其他敏感地点的巡逻，并强调“每个人都应享有自由礼拜的权利”。洛杉矶县警署也表示，在密尔沃基事件后“出于充分谨慎”增加了对宗教场所的巡逻。

**标签**: `#United States`, `#hate crime`, `#Islamophobia`, `#domestic terrorism`, `#Wisconsin`

---

## 国内时政

<a id="item-china-news-1"></a>
### [中央经济工作会议定调 2027 年：就业优先与稳市机制](https://www.chinanews.com.cn/gn/2026/12-13/10747814.shtml) ⭐️ 8.0/10

中央经济工作会议部署 2027 年经济工作，强调把实施扩大内需战略和就业优先战略摆在突出位置，并首次将“完善资本市场稳市机制”写入会议部署。会议提出加强对人工智能就业影响的监测评估和有效应对，支持中小微企业和服务业吸纳就业，同时提高劳动报酬和居民收入“两个比重”。稳市机制被置于“统筹发展和安全”框架下，与化解地方政府债务风险、中小金融机构改革化险并列。

rss · 中新网国内 · 12月13日 07:15

**「政策背景」** 中央经济工作会议是每年 12 月举行的年度经济政策会议，为下一年度经济工作定调。此次会议是 2027 年经济工作的部署会议，延续了近年来稳就业、稳预期的政策主线，并将资本市场稳定提升到经济安全的高度。

**「直接影响」** 会议部署对中小微企业、服务业从业者、灵活就业人员和新就业群体具有直接影响。支持中小微企业和服务业吸纳就业将扩大就业容量；加强人工智能就业影响监测评估意味着技能培训和转岗帮扶配套手段将跟进；提高劳动报酬和居民收入“两个比重”及加强欠薪治理将增强就业稳定性。稳市机制的制度化建设将影响中长期资金入市、上市公司分红回购等安排。

**标签**: `#中央经济工作会议`, `#就业政策`, `#资本市场`, `#中国经济`, `#2027年`

---

## 科学健康

<a id="item-science-news-1"></a>
### [Beam 碱基编辑疗法消除镰状细胞病疼痛](https://www.statnews.com/2026/12/12/beam-therapeutics-crispr-therapy-sickle-cell-disease/?utm_campaign=rss) ⭐️ 7.0/10

一项名为 BEACON 的临床研究显示，Beam Therapeutics 的一次性碱基编辑疗法 risto-cel 消除了镰状细胞病患者的严重疼痛发作。该结果于 2026 年 12 月 12 日在美国血液学会年会上公布，属于会议报告而非同行评议论文；Beam 预计最早于 12 月底向美国食品药品监督管理局提交上市申请。若获批，它将成为继 Casgevy 和 Lyfgenia 之后第三种镰状细胞病基因疗法。研究未提供具体样本量或效应量，因此无法评估疗效大小。

rss · STAT News · 12月12日 15:00

**「背景」** 镰状细胞病是一种由血红蛋白基因突变引起的遗传性血液病，患者红细胞呈镰刀状，导致血管阻塞和剧烈疼痛发作。此前已有两种基因疗法获批上市——Vertex 公司的 Casgevy 和 Genetix Biotherapeutics 的 Lyfgenia。Risto-cel 则采用一种更精准、更温和的 CRISPR 基因编辑形式，即碱基编辑技术。

**「直接影响」** BEACON 试验为开放标签、单组、多中心的 1/2 期研究，纳入 31 名 12–35 岁、入组前两年内至少发生 4 次严重血管闭塞危象的镰状细胞病患者。2026 年美国血液学会年会上公布的结果显示，risto-cel（一种通过腺嘌呤碱基编辑 HBG1/HBG2 启动子以重新激活胎儿血红蛋白的疗法）消除了严重疼痛发作。Beam 公司预计最早于 2026 年 12 月底向 FDA 提交上市申请；若获批，它将成为继 Casgevy 和 Lyfgenia 之后第三种用于镰状细胞病的基因疗法。这些结果来自会议报告，尚未以完整同行评议论文形式发表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hemeoncbuddy.org/trials/beacon-risto-cel-in-scd/">BEACON (RISTO-CEL IN SCD) trial summary | HemeOncBuddy</a></li>

</ul>
</details>

**标签**: `#sickle cell disease`, `#CRISPR gene editing`, `#Beam Therapeutics`, `#hematology`, `#clinical trial`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者 Sean Goedecke 提出，软件缺陷并非程序自身的客观属性，而是程序与使用、维护它的人之间的关系。速度是程序的事实，缺陷却取决于人的判断。

**「方案」** 作者用亲身经历说明：他曾把无法交互的引导步骤隐藏，用户却报为“间歇性视觉缺陷”，最终回退改动才“修复”。缺失功能也可算缺陷，因为用户只关心“不工作”；专业软件中则存在“你拿错了”类缺陷，只有熟练用户才有资格判定。缺陷由谁定义随项目规模变化：小项目由开发者决定，稍大由用户决定，大公司由所有者决定，甚至决定哪些用户更重要。因此“明显缺陷”只是人人共识的结果，并非独立于人的事实。

**「启示」** 作者由此论证，无人能写出无缺陷代码——那要求开发者、上级和用户对程序应然状态完全一致，而人类无法完美一致。减少缺陷仍值得追求，但缺陷不会消失。

**标签**: `#software bugs`, `#social construction`, `#software engineering`, `#user expectations`, `#bug triage`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [欧英日央行下周预计同步加息](https://wallstreetcn.com/articles/3787974) ⭐️ 9.0/10

市场预期欧洲央行、英国央行和日本央行下周将同步加息，其中日本央行预计将利率上调 25 个基点至 1.5%，以应对通胀压力。

rss · 华尔街见闻 · 12月13日 03:02

**「背景」** 今年 2 月中东冲突导致能源价格飙升，促使各央行从年初的分化立场转向协同紧缩。

**标签**: `#货币政策`, `#央行利率决议`, `#通胀`, `#全球市场`, `#加息周期`

---

<a id="item-finance-news-2"></a>
### [中央经济工作会议部署 2027 年经济工作 内需居六个重大问题之首](https://www.chinanews.com.cn/cj/2026/12-13/10747715.shtml) ⭐️ 9.0/10

12 月 9 日至 10 日在北京举行的中央经济工作会议部署 2027 年经济工作，将培育和激发内需潜力列为六个重大问题之首。今年前三季度，内需对经济增长的贡献率达 74.8%。

rss · 中新网财经 · 12月13日 04:53

**「背景」** 2027 年是&quot;十五五&quot;规划实施的关键推进之年，也是党的二十一大召开之年。会议围绕内需、经济转型、统筹发展和安全、高水平对外开放、民生保障与共同富裕、统筹近中远期问题六个方面作出部署，其中扩大内需被放在优先位置，以应对外围环境变化带来的风险。

**「影响」** 会议提出&quot;十五五&quot;期间&quot;六张网&quot;（水网、新型电网、算力网、新一代通信网、城市地下管网、物流网）投资总规模约 26 万亿元，将带动基础设施投资和相关产业发展。

**标签**: `#central economic work conference`, `#economic policy`, `#domestic demand`, `#new quality productive forces`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [王国控股将以 38 亿美元从公共投资基金收购利雅得银行股份](https://www.bloomberg.com/news/articles/2026-12-13/kingdom-holding-in-pact-to-buy-riyad-bank-stake-from-wealth-fund) ⭐️ 8.0/10

沙特亿万富翁阿尔瓦利德·本·塔拉勒的王国控股公司同意以 143 亿里亚尔（38 亿美元）从沙特公共投资基金收购利雅得银行的股份。

rss · Bloomberg Markets · 12月13日 06:38

**「背景」** 利雅得银行是沙特最大银行之一，沙特公共投资基金正考虑以 143 亿里亚尔（38 亿美元）向阿尔瓦利德王子的王国控股出售其 17%股份，交易后公共投资基金在利雅得银行的持股将降至 4.7%。

**「影响」** 对 Kingdom Holding 股东而言，这项拟议交易若完成，将把公司投资组合进一步转向沙特国内银行业，并可能通过出售部分海外资产筹资，从而降低其国际敞口。

<details><summary>参考链接</summary>
<ul>
<li>Arab News | Kingdom Holding explores $3.81bn purchase of Riyad Bank stake from PIF</li>
<li>Kingdom Holding seeks $3.8 billion Riyad Bank stake from Saudi wealth fund By Investing.com</li>
<li><a href="https://www.forbesmiddleeast.com/money/banking-finance/kingdom-holding-to-acquire-17-stake-in-riyad-bank-from-pif-for-$38b">Kingdom Holding Eyes $3.81B Deal For 17% Stake In Riyad Bank ...</a></li>
<li><a href="https://saudistandard.com/2026/12/13/kingdom-holding-eyes-14-28b-sar-riyad-bank-stake/">Kingdom Holding Eyes 14.28B SAR Riyad Bank Stake - The Saudi ...</a></li>
<li><a href="https://thearabianpost.com/kingdom-holding-weighs-3-8bn-riyad-bank-share-purchase/">Kingdom Holding weighs $3.8bn Riyad Bank share purchase</a></li>

</ul>
</details>

**标签**: `#Saudi Arabia`, `#banking`, `#acquisition`, `#sovereign wealth fund`, `#Kingdom Holding`

---

<a id="item-finance-news-4"></a>
### [澳大利亚拍卖房屋连续第五周多数流拍](https://www.bloomberg.com/news/articles/2026-12-13/most-australian-homes-go-unsold-at-auction-for-fifth-week-in-row) ⭐️ 8.0/10

澳大利亚住房市场持续走弱，连续第五周多数拍卖房屋未能售出，市场正走向至少 40 年来最严重的低迷期。

rss · Bloomberg Markets · 12月13日 01:30

**「背景」** 此前数据显示，悉尼房价中位数 11 月环比下跌 2%，较峰值低近 12%，因利率处于 18 年高位、房贷还款成本上升；拍卖清空率自 2 月中旬以来约 40 周低于上年同期。

**「影响」** 持续流拍显示购房需求疲软，叠加利率上升、生活成本压力与失业率上升，澳大利亚房主和潜在购房者面临房价下跌与房贷负担加重的压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/australia-news/2026/dec/01/australia-housing-downturn-largest-and-fastest-price-fall-buyers-flee-market-interest-rates">Australia records ‘largest and fastest’ fall in house prices in 40 years ...</a></li>
<li><a href="https://www.macrobusiness.com.au/2026/11/australias-housing-downturn-worsens/">Australia &#x27;s housing downturn worsens - MacroBusiness</a></li>
<li><a href="https://www.domain.com.au/news/from-boom-to-bust-housings-horror-year-1589311/">Why Australia’s property boom was doomed to fail in 2026</a></li>
<li><a href="https://investorschoice.com.au/blog/australian-housing-market-downturn-2026/">Australian Housing Market Downturn 2026: What It Means</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-08/2026-australia-housing-market-wrap-mortgage-rental-pain/107442332">Mortgage pain, rent rises and falling prices define 2026 ...</a></li>

</ul>
</details>

**标签**: `#Australian housing market`, `#auction clearance`, `#housing downturn`, `#real estate`, `#economic indicators`

---

<a id="item-finance-news-5"></a>
### [俄方支持的金融科技计划被指利用 Tether 洗钱 100 亿美元](https://www.ft.com/content/524aa3d7-77c6-4ad4-b5ca-db953a6f5328?syn-25a6b1a6=1) ⭐️ 8.0/10

英国《金融时报》报道称，一个由克里姆林宫支持的金融科技计划（A7）被指利用稳定币 Tether（USDT）洗钱约 100 亿美元，以帮助俄罗斯企业绕过西方制裁支付进口货款。

rss · Financial Times · 12月13日 05:00

**「背景」** 据英国《金融时报》报道，A7 是一家受克里姆林宫支持的支付公司，通过从俄罗斯和香港的卖家处购买与美元挂钩的稳定币 USDT，帮助俄罗斯企业支付进口货款，从而绕过西方制裁。调查人员称，这一方式比他们见过的任何其他制裁规避计划都更快。

**「影响」** 美国财政部海外资产控制办公室（OFAC）已针对利用稳定币规避俄罗斯制裁的企业和个人采取行动，这可能进一步收紧对 USDT 跨境结算的监管，影响相关俄罗斯企业和加密货币交易所。

<details><summary>参考链接</summary>
<ul>
<li>Kremlin-backed payments firm A7 moved over $10bn of Tether&#x27;s USDT to help Russian firms get around sanctions, reports FT | Dealroom.co</li>
<li>Kremlin-backed fintech A7 moved more than $10bn in Tether - Traders Union</li>
<li><a href="https://www.elliptic.co/insights/ofac-targets-use-of-stablecoins-for-russian-sanctions-evasion/">OFAC targets use of stablecoins for Russian sanctions evasion</a></li>

</ul>
</details>

**标签**: `#sanctions evasion`, `#Tether`, `#Russia`, `#money laundering`, `#stablecoins`

---

## 文化体育

<a id="item-culture-news-1"></a>
### [格里夫斯 3-0 胜韦德，成 PDC 世锦赛第二位赢球女性](https://www.theguardian.com/sport/2026/dec/12/pdc-darts-world-championship-jack-drayton-cameron-menzies-james-wade-beau-graves) ⭐️ 9.0/10

22 岁的博·格里夫斯在亚历山德拉宫以 3-0 击败詹姆斯·韦德，成为继法伦·谢罗克之后第二位在 PDC 世界飞镖锦标赛上赢球的女性选手。她赢下九局，对手仅得三局，并打出全场全部六个 180 分，平均分高出对手 10 分以上。

rss · The Guardian Sport · 12月12日 22:21

**「背景」** 七年前，法伦·谢罗克曾历史性地闯入 PDC 世锦赛第三轮；格里夫斯此次在亚历山德拉宫以 3-0 击败詹姆斯·韦德，成为继谢罗克之后第二位在 PDC 世锦赛赢球的女性选手。

**标签**: `#darts`, `#PDC World Championship`, `#Beau Greaves`, `#women in darts`, `#James Wade`

---

<a id="item-culture-news-2"></a>
### [Mao Shimada wins Grand Prix Final with record quad](https://www.theguardian.com/sport/2026/dec/12/mao-shimada-grand-prix-final-japan-podium-sweep) ⭐️ 8.0/10

18 岁的 Mao Shimada 在周六的自由滑中完成一个干净的后外点冰四周跳和七个三周跳，以 162.31 分获得自由滑第一，并以总分 247.42 分赢得大奖赛总决赛女子冠军，创下日本女选手在该赛事的历史最高得分。Shimada 在短节目后排名第一，最终领先银牌得主 Nakai 和铜牌得主 Chiba，帮助日本包揽女子领奖台。Hase 和 Volodin 第三次赢得大奖赛总决赛双人滑冠军。

rss · The Guardian Sport · 12月12日 15:05

**「背景」** 岛田麻央在短节目后排名第一，此前她曾连续三次赢得青少年大奖赛总决赛冠军，成为 13 年来首位获此成就的日本女子选手。

**「影响」** 这一成绩使 Shimada 成为当前女子花样滑冰的技术标杆，四周跳的基础分值优势意味着竞争对手若想争夺主要冠军，必须掌握同等难度的跳跃。日本包揽领奖台也凸显了该国在该项目上的整体实力，三名选手在同一赛季顶级赛事中占据全部席位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mao_Shimada">Mao Shimada - Wikipedia</a></li>

</ul>
</details>

**标签**: `#figure skating`, `#Mao Shimada`, `#Grand Prix Final`, `#quad toe loop`, `#Japan sweep`

---

<a id="item-culture-news-3"></a>
### [阿斯顿·马丁 F1 员工因以色列无人机合作辞职](https://www.theguardian.com/sport/2026/dec/13/aston-martin-f1-staff-quit-israeli-military-drone-maker-ondas) ⭐️ 7.0/10

阿斯顿·马丁 F1 车队多名员工辞职，原因是车队要求他们推广新商业伙伴 Ondas——一家与以色列国防部签有数百万美元无人机合同的科技公司。Ondas 在拉斯维加斯大奖赛前宣布与阿斯顿·马丁达成三年半的营销合作，被称为“工程与技术交流”。其品牌标识已出现在费尔南多·阿隆索和兰斯·斯特罗尔的赛车上，参加拉斯维加斯、卡塔尔和阿布扎比的收官战，并将在未来三个赛季出现在车手赛车服上。

rss · The Guardian Sport · 12月13日 08:00

**「合作背景」** Ondas 是一家拥有为以色列国防部制造无人机数千万美元合同的科技公司，在拉斯维加斯大奖赛前与阿斯顿·马丁宣布了为期三年半的营销合作，并称之为“工程与技术交流”。该品牌随后出现在费尔南多·阿隆索和兰斯·斯特罗尔本赛季最后几场比赛的赛车上，并计划在未来三个赛季出现在车手赛车服上。

**「直接影响」** 多名员工辞职后，车队需要重新配置人员并面对内部对合作伦理的质疑。Ondas 标识将出现在未来三个赛季的车手赛车服上，这使阿斯顿·马丁在体育与军工关联的争议中持续受到关注。

**标签**: `#Formula One`, `#Aston Martin`, `#sponsorship ethics`, `#Israeli military drones`, `#Ondas`

---

<a id="item-culture-news-4"></a>
### [约书亚胜富里，胜利献给亡友](https://www.theguardian.com/sport/2026/dec/13/anthony-joshua-honours-late-friends-victory-over-tyson-fury-boxing) ⭐️ 7.0/10

英国拳手安东尼·约书亚于 2026 年 12 月 12 日在加的夫公国体育场以 12 回合点数判定击败泰森·富里，现场观众约 74075 人，比赛过程沉闷，观众多次发出嘘声。赛后约书亚将胜利献给去年 12 月在尼日利亚车祸中遇难的两名好友西纳·加米和拉蒂夫·阿约德莱，约书亚本人也在该起事故中受伤住院。

rss · The Guardian Sport · 12月13日 08:00

**「背景」** 约书亚与富里的对决酝酿多年。2025 年 12 月底，约书亚在尼日利亚遭遇车祸，同行的好友西纳·加米和拉蒂夫·阿约德莱身亡，约书亚被送医治疗。

**「影响」** 这场胜利让约书亚有机会像伦诺克斯·刘易斯那样，按自己的方式离开拳坛。

**标签**: `#Boxing`, `#Anthony Joshua`, `#Tyson Fury`, `#Heavyweight division`, `#Grief and dedication`

---
{% endraw %}
