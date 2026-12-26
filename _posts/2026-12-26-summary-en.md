---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 335 items, 25 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 adds FP8-KV attention, NVFP4 KV cache, and new models](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports backdoor in Debian&\#x27;s anacron package](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0: Rust rewrite of censorship-resistant P2P network](#item-tech-news-3) ⭐️ 7.0/10
4. [The Grug Brained Developer: A Case for Simplicity](#item-tech-news-4) ⭐️ 7.0/10

**World News**
1. [Air strike hits vessel at Houthi-run Ras Isa port; tankers ablaze near Hormuz](#item-world-news-1) ⭐️ 9.0/10
2. [China warns US chip law will disrupt global supply chains](#item-world-news-2) ⭐️ 8.0/10
3. [Trump weighs military action as US-Cuba tensions rise](#item-world-news-3) ⭐️ 8.0/10
4. [Trump warns Iran as 2027 war prospects assessed](#item-world-news-4) ⭐️ 8.0/10
5. [Trump to sign bill curbing China&\#x27;s access to advanced U.S. chips](#item-world-news-5) ⭐️ 8.0/10
6. [Trump says decision on Cuba military action within weeks; Cuba on high alert](#item-world-news-6) ⭐️ 8.0/10

**China Domestic News**
1. [Zidanku Warring States silk manuscript &\#x27;Sishiling&\#x27; returns to China after 80 years](#item-china-news-1) ⭐️ 7.0/10
2. [Ningxia&\#x27;s fourth national agricultural census field registration to start Jan 1, 2027](#item-china-news-2) ⭐️ 7.0/10
3. [Guangdong discipline body names six officials in eight-point regulation violations](#item-china-news-3) ⭐️ 7.0/10
4. [Zhejiang unveils 15th Five-Year emergency management plan](#item-china-news-4) ⭐️ 7.0/10
5. [China, Myanmar, Thai police arrest 478 telecom fraud suspects in Myawaddy](#item-china-news-5) ⭐️ 7.0/10
6. [CPC Central Committee approves Zhang Zhanli for Shanghai Municipal Committee](#item-china-news-6) ⭐️ 7.0/10

**Science and Health News**
1. [Structured exercise cuts atrial fibrillation burden by 45% in trial](#item-science-news-1) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Central Bank Flags Bond-Market Risks After Yields Slide](#item-finance-news-1) ⭐️ 8.0/10
2. [Gulf conflict reroutes global flights, adding billions in costs](#item-finance-news-2) ⭐️ 8.0/10
3. [SoftBank Pauses SB Energy IPO, Threatening $500B Stargate Data Center Funding](#item-finance-news-3) ⭐️ 8.0/10
4. [Jefferies: SpaceX to be key power buyer in 2027](#item-finance-news-4) ⭐️ 8.0/10
5. [2026 Market Review: Record Swings Beneath a Calm Index](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Wham&\#x27;s Last Christmas makes history as 75th UK Christmas number one](#item-culture-news-1) ⭐️ 8.0/10
2. [Bills edge Broncos 24-20; Bears, Lions clinch playoff berths](#item-culture-news-2) ⭐️ 7.0/10
3. [Wembanyama scores 41 as Spurs edge Knicks; LeBron faces son Bronny](#item-culture-news-3) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 adds FP8-KV attention, NVFP4 KV cache, and new models](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is a major release with 1,055 commits from 427 contributors, adding broad model support including Qwen4 MoE \(NVIDIA, ROCm, XPU\), Amazon-FMR Ergo, Molmo3, Cohere Transcribe 2.0, and SigLIP2. It introduces native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full attention layers, and a new \`--attention-backend CAKE\` \(FlashInfer Cake FMHA\) backend. Performance gains include +11.8–12.0% end-to-end throughput for GLM-5.3-Flash specialized decode on Hopper, 1.1–3.4x throughput from Humming WNA16 linear replacing per-forward dequantization, and ~3x faster exact Triton top-k/top-p sampling. Wheels and Docker images are available for CUDA 13.2, ROCm 10.1, XPU, and CPU, with \`cp311-abi3\` wheel tagging.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source LLM inference engine that serves large language models with high throughput. This release continues the project&\#x27;s development, adding support for new models and performance optimizations across NVIDIA, AMD, Intel, and CPU platforms.

**「Impact」** Users on Hopper \(SM90\) can enable native FP8-KV attention via FlashAttention 4 for lower KV cache memory and potentially higher throughput, while the new CAKE backend offers an alternative attention path. The release&\#x27;s default CUDA 13.2 and ROCm 10.1 images mean deployments on older driver/CUDA stacks should verify compatibility before upgrading.

**Tags**: `#vLLM`, `#LLM inference`, `#GPU acceleration`, `#model serving`, `#performance optimization`

---

<a id="item-tech-news-2"></a>
### [Google reports backdoor in Debian&\#x27;s anacron package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team reported a backdoor in Debian&\#x27;s anacron package, affecting versions 2.3-46 through 2.3-53. The backdoor, present since December 2025 and hidden in a bug-fix code path, lets an attacker run a specific 4 KB payload with root privileges. The payload&\#x27;s contents are unknown and suspected to load further code; Google says it verified the backdoor locally and notified Debian on December 23.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a cron-like scheduler that runs periodic jobs on systems that are not powered on continuously, and it is packaged in Debian, Ubuntu, and Kali Linux. The backdoor, tracked as CVE-2026-159651, was introduced in anacron 2.3-46 through 2.3-53 and shipped through Debian&\#x27;s unstable, testing, and experimental branches, as well as Ubuntu 26.10 \(Stonking\); Debian stable and Ubuntu LTS releases are not affected. Exploitation requires a local user who can create /tmp content matching a specific SHA-256 hash, which then allows the 4 KB payload to run with root privileges.

**「Action required for affected systems」** Administrators of Debian, Ubuntu, and Kali systems running anacron 2.3-46 through 2.3-53 \(CVE-2026-159651\) should treat the package as compromised: a local attacker with limited access can trigger the backdoor to run a 4 KB payload as root. The practical response is to check for the /tmp trigger file and then upgrade or disable anacron; the backdoor was disclosed on 23 December 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://computingforgeeks.com/anacron-backdoor-debian-check-fix/">Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and ...</a></li>
<li><a href="https://sidtechno.com/blog/anacron-backdoor-debian-ubuntu-affected-versions">The anacron Backdoor: Which Debian and Ubuntu Versions…</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#backdoor`, `#debian`, `#anacron`, `#supply-chain`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0: Rust rewrite of censorship-resistant P2P network](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0, a major release of the peer-to-peer censorship-resistant network, is now available as a Rust rewrite by original creator Ian Clarke. The new version is WebAssembly-based and is a distinct Rust implementation from the original Java codebase, which continues as the renamed Hyphanet project. The release targets users seeking censorship-resistant publishing, though community discussion highlights trade-offs around anonymity guarantees and installation intrusiveness.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet is a decentralized replacement for the World Wide Web, originally created by Ian Clarke as a Java-based peer-to-peer network. The 1.0 release is a complete rewrite in Rust, continuing the project&\#x27;s goal of censorship-resistant communication.

**「Impact」** Users who install Freenet 1.0 may find it difficult to fully remove: one reported experience describes root-owned symlinks left behind after uninstalling, requiring manual cleanup. Developers targeting the WebAssembly platform should also expect a bespoke ABI rather than a standard interface.

**「Community Discussion」** Commenters debated whether Freenet&\#x27;s anonymity guarantees justify its existence, with one arguing that without strong anonymity it offers no advantage over the existing internet, while another clarified that this Rust rewrite is a distinct project from the original Java Freenet, now renamed Hyphanet.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#peer-to-peer`, `#censorship resistance`, `#Rust`, `#decentralized networks`

---

<a id="item-tech-news-4"></a>
### [The Grug Brained Developer: A Case for Simplicity](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer, a 2022 essay by tosh, advocates for simplicity and explicit code to combat software complexity, and remains a high-value resource for software engineers. The essay uses a caveman persona to argue that complexity is &\#x27;very, very bad&\#x27; and that code should be written explicitly and simply. Hacker News commenters recommend it as essential reading for junior developers.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The Grug Brained Developer is a 2022 essay by Carson Gross, published on grugbrain.dev and open-sourced on GitHub under the Grug 1-Clause License; a paperback edition is also available. It predates the Hacker News discussion and provides the context for the community&\#x27;s praise of its advice on simplicity and explicit code.

**「Impact」** For developers, the essay&\#x27;s principles are applied in practice to guide junior developers, with one commenter reporting asking juniors to consider how code will be maintained five years later.

**「Community discussion」** Commenters debate the nature of complexity: vnorilo argues that spaghetti codebases often result from too little abstraction and architecture, not too much, while vanyle calls the essay essential reading for junior programmers.

<details><summary>References</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://github.com/bigskysoftware/grugbrain.dev">GitHub - bigskysoftware/ grugbrain . dev : The Grug Brained Developer</a></li>
<li><a href="https://www.lulu.com/shop/carson-gross/the-grug-brained-developer/paperback/product-2m47wqg.html">The Grug Brained Developer</a></li>

</ul>
</details>

**Tags**: `#software complexity`, `#simplicity`, `#software engineering`, `#programming philosophy`, `#technical writing`

---

## World News

<a id="item-world-news-1"></a>
### [Air strike hits vessel at Houthi-run Ras Isa port; tankers ablaze near Hormuz](https://www.aljazeera.com/news/liveblog/2026/12/26/iran-war-live-air-strike-hits-vessel-at-yemens-houthi-run-ras-isa-port?traffic_source=rss) ⭐️ 9.0/10

An air attack struck a vessel at Yemen&\#x27;s Houthi-run Ras Isa fuel port on 26 December 2026, according to Al Jazeera&\#x27;s live blog. Iran&\#x27;s navy said two oil tankers were ablaze after striking naval mines east of the Strait of Hormuz. Kataib Hezbollah, an Iran-aligned Iraqi armed group, claimed responsibility for a drone attack on a US base in Kuwait on Thursday. The live blog did not attribute the air strike to any specific party.

rss · Al Jazeera · Dec 26, 00:00

**「Background」** The Iran war began on 28 February 2026, and on 1 March 2026 an Iranian one-way attack drone struck a US tactical operations center at Port Shuaiba, Kuwait, a site to which logistical units had moved from Camp Arifjan \(tool-2-1\). Kataib Hezbollah, an Iran-aligned Iraqi militia, has claimed Thursday&\#x27;s drone attack on a US base in Kuwait as retaliation for recent US strikes against Iraq launched from there \(tool-2-2\).

**「Energy markets and shipping disrupted」** Shipping through the Strait of Hormuz has been largely blocked since 28 February 2026, when the United States and Israel launched an air war against Iran, according to a Wikipedia overview of the crisis. The mine strikes reported on 26 December add to that disruption: a Google News overview of shipping incidents says oil has risen to about $91 a barrel and the 10-year Treasury yield has moved above 5% after a third tanker mine strike in a week, a direct material consequence for energy markets and global financial conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Port_Shuaiba_drone_attack">2026 Port Shuaiba drone attack - Wikipedia</a></li>
<li><a href="https://apnews.com/article/christmas-mideast-gaza-25-december-2026-3fca42eebe76f34017d905e028e1c84a">Iran-backed militia in Iraq says it targeted a US base in ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2l6N2NyTUVoRnlkVi1taXRoTm95Z0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - Shipping incidents in Strait of Hormuz - Overview</a></li>

</ul>
</details>

**Tags**: `#Iran`, `#Yemen`, `#Houthis`, `#Strait of Hormuz`, `#US military`

---

<a id="item-world-news-2"></a>
### [China warns US chip law will disrupt global supply chains](https://www.bbc.co.uk/news/articles/c9x22ny8pjpno?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

China&\#x27;s Commerce Ministry warned on Thursday that new US chip export controls, which President Trump said he would sign after Congress passed them, would cause &quot;massive disruption and chaos in international supply chains&quot; and said Beijing would take &quot;resolute countermeasures.&quot; The unusually strong statement, posted on the ministry&\#x27;s website, threatens the six-month trade war truce extension the two countries announced earlier this week, which was meant to ease tariffs and rare earth flows. The legislation tightens licensing, tracking, and equipment controls on advanced chips, and Trump acknowledged it could &quot;likely cause a large-scale trade war, and worse.&quot;

rss · BBC World · Dec 25, 14:01

**「Background」** The US Senate unanimously passed chip export control bills aimed at choking off China&\#x27;s access to advanced American chips, and the House later unanimously passed the measure, following backlash over the Nvidia scandal.

**「Impact」** The controls would hit US allies: the EU and Japan have criticized them, and Netherlands-based ASML warned the law &quot;could further disrupt global semiconductor supply chains, exacerbating existing shortages&quot; for lower-level machines and maintenance. The EU Chamber of Commerce in China said members could face US penalties for failing to comply and Chinese retaliation for complying. US chipmakers also warned of lost sales, with analyst Dan Ives estimating 15%-20% of Nvidia&\#x27;s chip sales could be affected in a worst-case scenario.

<details><summary>References</summary>
<ul>
<li>Senate approves AI chip export control bills amid Nvidia scandal, sends to House</li>
<li>US House unanimously passes export-control bill in emphatic rebuke to Trump | House of Representatives | The Guardian</li>

</ul>
</details>

**Tags**: `#US-China relations`, `#chip exports`, `#trade war`, `#supply chains`, `#AI technology`

---

<a id="item-world-news-3"></a>
### [Trump weighs military action as US-Cuba tensions rise](https://www.bbc.co.uk/news/articles/c6vggln8l99do?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

US President Donald Trump has repeatedly suggested military action to topple Cuba&\#x27;s communist government, telling NBC News on 24 December that he would decide &quot;over the next couple of weeks&quot; whether action is needed. Washington has enforced an oil blockade against Cuba since January, and a US Southern Command spokesperson told the BBC in late December that US forces were conducting training exercises near Cuban waters. Cuba&\#x27;s President Miguel Díaz-Canel has promised &quot;hell on earth&quot; to any invader, while Cuba&\#x27;s UN ambassador said on 24 December that he doubted the US would intervene soon.

rss · BBC World · Dec 25, 14:55

**「Background」** The US has maintained a military base at Cuba&\#x27;s Guantanamo Bay since 1903, and in January the Trump administration seized Venezuelan President Nicolás Maduro, demonstrating its willingness to use force against regional adversaries. The oil blockade is part of Washington&\#x27;s &quot;maximum pressure&quot; campaign against Havana.

**「Impact」** The oil blockade has deepened Cuba&\#x27;s economic crisis, and the US military exercises near Cuban waters have led Cuba to prepare for a guerrilla-style response to any invasion.

**Tags**: `#US-Cuba relations`, `#geopolitics`, `#military threat`, `#sanctions`, `#Caribbean`

---

<a id="item-world-news-4"></a>
### [Trump warns Iran as 2027 war prospects assessed](https://www.aljazeera.com/news/2026/12/25/as-trump-again-threatens-iran-what-are-the-wars-prospects-in-2027?traffic_source=rss) ⭐️ 8.0/10

US President Donald Trump warned on Christmas Eve that Iran would not be &quot;around too long&quot; if it does not cooperate, saying the US controls the Strait of Hormuz and Iran&\#x27;s oil. The threat came days after his first meeting with new Israeli Prime Minister Gadi Eisenkot, where Trump said there was no &quot;immediate plan&quot; for further action. Iran has not responded directly, but Foreign Minister Abbas Araghchi said the war was &quot;imposed&quot; on Iran and that Tehran had already stated conditions to end it. Meanwhile, near-daily sea-mine explosions in the Strait of Hormuz continue, and Iraq reported drone attacks on three oil tankers in its territorial waters, which analysts blame on Iran.

rss · Al Jazeera · Dec 25, 20:12

**「Background」** The US-Iran war has continued through 2026, with Washington launching low-level attacks on Iranian territory and Tehran striking US bases in Gulf states. A diplomatic framework known as the Islamabad Memorandum was discarded in July, slowing negotiations, while the Strait of Hormuz — which carried about a quarter of global oil trade before the war — has remained a flashpoint with Iranian sea mines disrupting shipping.

**「Impact on global energy trade」** The Strait of Hormuz, which carried about a quarter of global oil trade before the war, remains a critical chokepoint. Disruptions to shipping there, combined with reduced Russian supplies amid the Ukraine war, have pushed Brent crude from about $60 per barrel in December 2025 to more than $110 by March 2026, before settling near $89 this month. The International Energy Agency forecasts global production reaching 106.9 million barrels per day in 2027, an additional 2.5 million bpd, and the World Bank projects Brent could settle at $79 per barrel if there are no major escalations.

**Tags**: `#US-Iran war`, `#Middle East`, `#Strait of Hormuz`, `#geopolitics`, `#energy security`

---

<a id="item-world-news-5"></a>
### [Trump to sign bill curbing China&\#x27;s access to advanced U.S. chips](https://www.npr.org/2026/12/25/g-s1-161111/trump-us-china-computing-chips) ⭐️ 8.0/10

President Donald Trump said Thursday he will sign sweeping legislation passed unanimously by Congress that further restricts China&\#x27;s access to advanced U.S. computing chips, while using presidential discretion under the bill to decide which chips to sell. Trump made the remarks at Mar-a-Lago, saying he would allow sales of more standard chips but guard the top performers. Beijing condemned the bill as a &quot;serious departure&quot; from the Trump-Xi understanding and promised &quot;resolute countermeasures,&quot; with Foreign Ministry spokesperson Guo Jiakun saying Friday that &quot;nobody, not even the U.S. itself, stands to gain.&quot; The signing is prospective; Trump told NBC News the bill &quot;can cause lots of problems&quot; and told The Wall Street Journal it could harm the U.S. chips industry and economy.

rss · NPR World · Dec 25, 10:56

**「Context」** The bill arrives the same week the Trump administration and China agreed to extend a fragile trade truce first struck in late 2025 through July 2027, under which both sides pledge to keep tariffs low and ease export restrictions on goods such as China&\#x27;s rare-earth minerals. Congressional support surged after revelations that Nvidia&\#x27;s advanced AI chips reached China, the U.S.&\#x27;s top rival in the AI race. Trump spoke with Chinese leader Xi Jinping around the G20 summit in the Miami area about a week before the extension, their fourth meeting of the year.

**「Direct consequences」** The legislation mandates congressional notification for export licenses, requires anti-smuggling features, and compels U.S. allies including the Netherlands not to sell advanced chipmaking equipment to China. Beijing&\#x27;s threat of countermeasures targets a trade relationship already under strain, with the Chinese Foreign Ministry warning the bill would destabilize global semiconductor supply chains and thwart AI cooperation. Trump dismissed concerns about retaliation, saying &quot;China and I have a good relationship,&quot; but his own comments to The Wall Street Journal that the legislation would &quot;likely cause a large-scale trade war&quot; underscore the material risk to the U.S. technology sector.

**Tags**: `#US-China relations`, `#semiconductor export controls`, `#technology policy`, `#trade tensions`, `#China`

---

<a id="item-world-news-6"></a>
### [Trump says decision on Cuba military action within weeks; Cuba on high alert](https://www.dw.com/zh/%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E6%95%B0%E5%91%A8%E5%86%85%E5%86%B3%E5%AE%9A%E6%98%AF%E5%90%A6%E5%8A%A8%E6%AD%A6-%E5%8F%A4%E5%B7%B4%E7%A7%B0%E5%B7%B2%E9%AB%98%E5%BA%A6%E6%88%98%E5%A4%87/a-80295738?maca=chi-rss-chi-all-1127-rdf) ⭐️ 8.0/10

US President Donald Trump said on Dec. 24 that he would decide within weeks whether to take military action against Cuba, saying the island must not possess any potentially offensive weapons. Cuba&\#x27;s President Miguel Diaz-Canel said the country&\#x27;s combat readiness was at a very high level, after the US military announced exercises near Guantanamo Bay and ship tracking data showed two US warships off Cuba&\#x27;s northern coast. The statements follow months of US pressure, including sanctions and the cutoff of Venezuelan fuel, and diplomatic downgrades by Colombia and Trinidad and Tobago.

rss · 德国之声中文 · Dec 25, 12:52

**「Context」** The US has escalated pressure on Cuba since Washington cut Venezuelan fuel supplies in January and later sanctioned most transactions with the Cuban government, citing a national security threat. The US imposed new sanctions in November, for the first time listing Chinese companies. Cuba has faced rolling blackouts and shortages of food and medicine.

**「Consequences」** The standoff has already produced material consequences: Cuba is experiencing rolling blackouts and shortages of food and medicine after the US cut Venezuelan fuel and sanctioned most government transactions. Colombia broke relations with Cuba this month, and Trinidad and Tobago downgraded ties and recalled diplomats on Dec. 24, a move Cuba&\#x27;s Foreign Ministry called a break in relations.

**Tags**: `#美国`, `#古巴`, `#军事冲突`, `#制裁`, `#外交关系`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Zidanku Warring States silk manuscript &\#x27;Sishiling&\#x27; returns to China after 80 years](https://www.chinanews.com.cn/gn/2026/12-26/10755120.shtml) ⭐️ 7.0/10

The National Cultural Heritage Administration announced at a press conference on Dec. 26 that the first volume of the Zidanku Warring States silk manuscript, &\#x27;Sishiling,&\#x27; has returned to China after 80 years in the United States, completing the repatriation of all three volumes. The manuscript was unearthed in 1942 from a Chu tomb in Changsha, Hunan, and consists of &\#x27;Sishiling,&\#x27; &\#x27;Wuxingling,&\#x27; and &\#x27;Gongshouzhan.&\#x27; The second and third volumes, &\#x27;Wuxingling&\#x27; and &\#x27;Gongshouzhan,&\#x27; returned to China in May 2025.

rss · 中新网国内 · Dec 26, 02:11

**「Prior returns」** The Zidanku silk manuscript was unearthed in 1942 from a Chu tomb at Zidanku in Changsha, Hunan, and comprises three volumes: Sishiling, Wuxingling, and Gongshou Zhan. The second and third volumes, Wuxingling and Gongshou Zhan, returned to China in May 2025, leaving the first volume as the final outstanding piece.

**Tags**: `#cultural heritage`, `#repatriation`, `#National Cultural Heritage Administration`, `#Zidanku silk manuscript`, `#Hunan`

---

<a id="item-china-news-2"></a>
### [Ningxia&\#x27;s fourth national agricultural census field registration to start Jan 1, 2027](https://www.chinanews.com.cn/gn/2026/12-25/10754975.shtml) ⭐️ 7.0/10

Ningxia&\#x27;s fourth national agricultural census field registration will begin on January 1, 2027, officials announced at a press conference in Yinchuan on December 25, 2026. The census, conducted every ten years, will cover 2,913 census areas and 12,000 census sub-districts, with nearly 15,000 enumerators and instructors deployed after training and assessment. Preparatory work is complete, including mapping 1.014 million buildings and identifying 1.586 million objects, with 883,000 rural households and 15,000 agricultural production units initially identified as registration targets. The announcement marks the upcoming field registration phase, not yet implemented, with data collection scheduled from January to May 2027.

rss · 中新网国内 · Dec 25, 14:17

**「Background」** The national agricultural census is a decennial survey conducted by China&\#x27;s statistical authorities, with the previous \(third\) census field registration having begun on January 1, 2017. The fourth census follows the same ten-year cycle, with Ningxia&\#x27;s field registration set to begin January 1, 2027.

**「Impact」** During the January-May 2027 field registration, approximately 90% of the 883,000 initially identified rural households will fill a short-form questionnaire, while about 10% of larger-scale operators will complete a long-form questionnaire, with enumerators using appointment-based and staggered visits to reduce burden. The census will also use satellite remote sensing, drones, and AI, with remote sensing covering summer grain crops and model recognition accuracy exceeding 85%, which may affect how agricultural statistics are verified for farmers and agricultural units in Ningxia.

**Tags**: `#agricultural census`, `#Ningxia`, `#national statistics`, `#rural development`, `#field registration`

---

<a id="item-china-news-3"></a>
### [Guangdong discipline body names six officials in eight-point regulation violations](https://www.chinanews.com.cn/gn/2026/12-25/10755039.shtml) ⭐️ 7.0/10

On December 25, 2026, the Guangdong Provincial Commission for Discipline Inspection publicly named six officials in a notification of typical violations of the Party&\#x27;s eight-point regulations, including accepting gifts, banquets, and travel arranged by private business owners, and misusing public funds. The commission said the officials—Guo Caiwu, Weng Zhuohui, Chen Zhenkun, Chen Huaqing, Peng Chunguang, and Yang Shaohui—were expelled from the Party and removed from public office, with their cases referred to prosecutors for suspected crimes. The notification, issued ahead of the New Year and Spring Festival holidays, cited violations spanning 2011 to 2026 and included two cases of &quot;image projects&quot; or &quot;achievement projects&quot; that wasted fiscal funds.

rss · 中新网国内 · Dec 25, 14:02

**「Background」** The Eight-Point Regulations were adopted by the CPC Central Committee in December 2012 to improve work conduct and strengthen ties with the public, targeting formalism, bureaucratism, hedonism, and extravagance. The Guangdong Provincial Commission for Discipline Inspection has made it routine practice to publish typical cases before major holidays as part of sustained enforcement of these rules.

**Tags**: `#anti-corruption`, `#Guangdong`, `#discipline inspection`, `#eight-point regulations`, `#official misconduct`

---

<a id="item-china-news-4"></a>
### [Zhejiang unveils 15th Five-Year emergency management plan](https://www.chinanews.com.cn/gn/2026/12-25/10755056.shtml) ⭐️ 7.0/10

On December 25, 2026, Zhejiang Province announced its 15th Five-Year Emergency Management System and Capacity Building Plan at a press conference in Hangzhou. The plan, issued by the provincial government office, sets targets for 2030, including a 30% reduction in major and above production safety accidents compared with the 14th Five-Year period and capping average annual direct economic losses from natural disasters at 6‰ of GDP. Officials from the provincial emergency management, fire and rescue, and water resources departments detailed measures to shift from post-incident response to pre-incident prevention.

rss · 中新网国内 · Dec 25, 13:48

**「Background」** During the 14th Five-Year period \(2021-2025\), Zhejiang reported significant declines in production safety accidents and deaths compared with the previous five years, with major accidents falling to single digits in 2024 and 2025 for the first time. Average annual direct economic losses from natural disasters remained below 9‰ of GDP. The new plan builds on these results.

**「Impact」** The plan, effective through 2030, will require enterprises in emerging industries to comply with clarified safety supervision responsibilities and new regulations on their primary responsibility for production safety, while local governments will deepen the grassroots emergency fire management system that already covers all townships and streets with 647 fire brigades and more than 20,000 professionals. Improved short-term warning capabilities aim to provide minute-level, kilometer-level forecasts within one hour to support evacuation decisions.

**Tags**: `#emergency management`, `#Zhejiang`, `#15th Five-Year Plan`, `#production safety`, `#natural disaster prevention`

---

<a id="item-china-news-5"></a>
### [China, Myanmar, Thai police arrest 478 telecom fraud suspects in Myawaddy](https://www.chinanews.com.cn/gn/2026/12-25/10755024.shtml) ⭐️ 7.0/10

Chinese, Myanmar, and Thai police arrested 478 telecom fraud suspects in Myanmar&\#x27;s Myawaddy area under the International Alliance for Combating Telecom and Online Fraud, the Ministry of Public Security \(MPS\) said on December 25, 2026. The MPS sent a working group to Myanmar and Thailand to deepen joint operations, and on December 8-9, Jiangxi and Guangxi public security organs escorted the suspects back to China. The operation also rescued several missing persons. The MPS attributed the arrests to intensified trilateral law enforcement cooperation.

rss · 中新网国内 · Dec 25, 12:49

**「Background」** Since 2025, Chinese, Myanmar, and Thai police have conducted multiple rounds of concentrated operations against telecom fraud compounds in Myawaddy, arresting many suspects and demolishing hundreds of fraud buildings at KK Park and Asia Pacific New City. The source says fraud activity in the area has recently rebounded due to illegal profit incentives, prompting the new operation.

**「Impact」** The arrests and repatriation of 478 suspects, along with the rescue of missing persons, directly disrupt telecom fraud operations in Myawaddy and bring suspects to China for prosecution. The MPS said the International Alliance is accelerating its operationalization, with parties to advance regular law enforcement cooperation around key regions and cases.

**Tags**: `#电信网络诈骗`, `#跨国执法合作`, `#缅甸妙瓦底`, `#公安部`, `#中缅泰警方`

---

<a id="item-china-news-6"></a>
### [CPC Central Committee approves Zhang Zhanli for Shanghai Municipal Committee](https://www.chinanews.com.cn/gn/2026/12-25/10754944.shtml) ⭐️ 7.0/10

The CPC Central Committee has approved Zhang Zhanli&\#x27;s appointment as a member and standing committee member of the Shanghai Municipal Committee. The decision was reported by China News Service on Dec. 25, 2026. The appointment places Zhang on the city&\#x27;s party leadership body.

rss · 中新网国内 · Dec 25, 11:08

**「Background」** Zhang Zhanli&\#x27;s appointment to the Shanghai Municipal Committee was approved by the CPC Central Committee, the body that oversees personnel changes in provincial-level party committees.

**Tags**: `#人事任命`, `#上海市委`, `#中共中央`, `#干部任免`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Structured exercise cuts atrial fibrillation burden by 45% in trial](https://www.sciencedaily.com/releases/2026/12/261219011215.htm) ⭐️ 7.0/10

A year-long structured exercise program reduced the time patients spent in atrial fibrillation by 45% compared with standard care alone, according to a randomized clinical trial published in The BMJ. The trial also reported improved cardiovascular fitness, fewer hospital admissions, and a reduced need for heart rhythm procedures. This is a peer-reviewed result, but it is a single trial without independent replication, and the press release did not state the number of participants.

rss · ScienceDaily · Dec 25, 12:33

**「Background」** Atrial fibrillation is the most common sustained heart rhythm disorder, and previous observational studies have linked regular physical activity to a lower risk of developing it, but randomized evidence on whether exercise can reduce the time spent in the arrhythmia has been limited. The new trial, called NEXAF, was a randomized controlled trial from Norway published in The BMJ on 2 December 2026.

**「Impact」** The finding supports structured exercise as a potential component of atrial fibrillation management, but it does not establish exercise as a replacement for standard care or rhythm-control procedures. The evidence comes from one trial, so replication is needed before clinical practice changes.

<details><summary>References</summary>
<ul>
<li><a href="https://repegym.app/en/blog/news/exercise-atrial-fibrillation-burden-bmj-nexaf-trial-2026/">Exercise and Atrial Fibrillation : Norwegian BMJ Trial | Repe</a></li>

</ul>
</details>

**Tags**: `#atrial fibrillation`, `#exercise`, `#clinical trial`, `#cardiology`, `#BMJ`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Central Bank Flags Bond-Market Risks After Yields Slide](https://www.bloomberg.com/news/articles/2026-12-25/china-s-central-bank-flags-bond-market-risks-after-yields-slide) ⭐️ 8.0/10

China&\#x27;s central bank said it will closely monitor &quot;irrational trading&quot; by major bond investors, warning of risks after a rally pushed yields to a record low.

rss · Bloomberg Markets · Dec 25, 11:06

**「Background」** China&\#x27;s benchmark 10-year government bond yield has fallen to record lows of around 1.5%, with some market forecasts pointing to a further decline to 1.2% in 2027, stoking comparisons with Japan&\#x27;s prolonged stagnation.

**「Impact」** Major investors in Chinese government bonds, including banks and insurers, face closer regulatory scrutiny after the central bank said it would monitor irrational trading; the warning follows the 10-year yield&\#x27;s first-ever drop below 1.5%.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/22/china-bonds-record-low-stagnation-japan.html">China&#x27;s record-low bond yields are stoking worries of a Japan ...</a></li>
<li>China’s central bank warns of bond-market risks after yields hit record lows: What is worrying Beijing? · Business Upturn</li>

</ul>
</details>

**Tags**: `#China monetary policy`, `#Bond market`, `#Financial stability`, `#Central bank`, `#Fixed income`

---

<a id="item-finance-news-2"></a>
### [Gulf conflict reroutes global flights, adding billions in costs](https://www.ft.com/content/c2af9c85-6309-4352-8c4b-81d9dcb165a7?syn-25a6b1a6=1) ⭐️ 8.0/10

Airspace closures caused by the Gulf conflict have forced airlines to reroute flights, adding millions of extra miles and billions of dollars in costs, according to the Financial Times.

rss · Financial Times · Dec 25, 05:00

**「Background」** The Gulf conflict has closed airspace over parts of the Middle East, forcing carriers to reroute flights around conflict zones; IATA recorded 68,605 additional flying hours between March and October 2026 as a result.

**「Impact on airlines」** Gulf carriers and airlines flying Europe–Asia routes face higher costs and lost revenue as reroutes around closed airspace add up to $7,500 per flight hour, with Gulf carriers alone losing about $1 billion since late February.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/economy/middle-east-airspace-closures-add-68-600-flying-hours-as-airlines-reroute-flights/4152646">Middle East airspace closures add 68,600 flying hours as airlines ...</a></li>
<li><a href="https://simpleflying.com/7500-per-hour-massive-cost-gulf-airlines-iranian-airspace/">$7,500 Per Hour: The Massive Cost For Gulf Airlines Avoiding ...</a></li>
<li><a href="https://simpleflying.com/1-billion-and-counting-cost-to-gulf-carriers-during-middle-east-meltdown/">$1 Billion &amp; Counting: The Cost To Gulf Carriers Of The ...</a></li>

</ul>
</details>

**Tags**: `#Gulf conflict`, `#airlines`, `#airspace closures`, `#global aviation`, `#costs`

---

<a id="item-finance-news-3"></a>
### [SoftBank Pauses SB Energy IPO, Threatening $500B Stargate Data Center Funding](https://wallstreetcn.com/articles/3788964) ⭐️ 8.0/10

SoftBank has indefinitely suspended the IPO of its SB Energy unit, which had targeted $5-7 billion at a $50 billion valuation, according to Bloomberg, exposing a funding gap in the $500 billion Stargate data center project in Ohio. The pause also ties up Nvidia&\#x27;s $3 billion investment and a $3 billion credit facility, both contingent on the IPO.

rss · 华尔街见闻 · Dec 26, 02:35

**「Background」** The Piketon, Ohio campus is the centerpiece of the Stargate project announced in January 2025 by SoftBank, OpenAI, Oracle, and MGX, with 17 buildings, 8 GW capacity, and a 20-year lease to OpenAI; SB Energy planned to fund the $176 billion six-year construction program with 90% debt and 10% equity.

**「Impact」** The suspension raises financing risk for AI infrastructure investors and credit markets, as SB Energy needs about $25 billion a year in debt financing over the next two years—roughly 11% of projected 2027 global data center shell financing—while its $997 million cash covers only a fraction of the equity needed per building.

**Tags**: `#AI infrastructure`, `#data center`, `#IPO`, `#SoftBank`, `#financing risk`

---

<a id="item-finance-news-4"></a>
### [Jefferies: SpaceX to be key power buyer in 2027](https://wallstreetcn.com/articles/3788938) ⭐️ 8.0/10

Jefferies says SpaceX will be the most important company in North America&\#x27;s power sector in 2027, planning about 10 GW of new compute load—roughly 37% of the ~27 GW of US data center capacity expected to be deployed that year—making it the largest buyer of power equipment. The bank&\#x27;s Dec. 24 report says SpaceX&\#x27;s purchases have already pushed up prices for some gas turbines and Tesla Megapack storage.

rss · 华尔街见闻 · Dec 25, 13:34

**「Background」** The report follows SpaceX&\#x27;s rapid buildout of its Colossus data centers in Texas, including a 1 GW connection to the TVA grid, and a recently approved 6 GW campus in Arizona, and is based on Texas environmental filings, channel checks, and company announcements.

**「Impact」** If SpaceX&\#x27;s procurement slows, equipment prices could retreat, affecting GE Vernova, Bloom Energy, and behind-the-meter power developers, Jefferies warns.

**Tags**: `#SpaceX`, `#AI data centers`, `#power equipment`, `#Jefferies`, `#electricity demand`

---

<a id="item-finance-news-5"></a>
### [2026 Market Review: Record Swings Beneath a Calm Index](https://wallstreetcn.com/articles/3788932) ⭐️ 8.0/10

The S&amp;P 500 rose 6.7% in 2026, but beneath that calm index, Nvidia lost $2.75 trillion in market value in the second half—a record for any stock—and silver fell 69% from its January peak, according to Morgan Stanley and Goldman Sachs year-end reviews. US 30-year Treasury yields hit 5.67% in October, the highest since 2002, and oil rose 41.4% amid the Hormuz Strait war.

rss · 华尔街见闻 · Dec 25, 12:05

**「Background」** The swings reflected an AI-driven earnings boom that later unwound, leaving the degree to which S&amp;P 500 stocks move together at a 20-year low of 10% as index gains masked extreme stock-level dispersion.

**「Impact」** Hedge funds that set a record alpha in the first half gave nearly all of it back in the second, and multi-strategy funds had three of their worst four months since 2010 in the past ten months, making stock selection unusually difficult for investors.

**Tags**: `#market volatility`, `#Nvidia`, `#central bank policy`, `#bond market`, `#hedge funds`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Wham&\#x27;s Last Christmas makes history as 75th UK Christmas number one](https://www.bbc.co.uk/news/articles/cqy778zkn448o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Wham\!&\#x27;s Last Christmas has become the first song to top the UK Christmas chart three times with the same recording, reaching number one in 2023, 2024, and 2026. The song was streamed 19.8 million times in the last seven days, nearly 30% ahead of its nearest competitor, Elton John&\#x27;s Step Into Christmas. The milestone came on the 10th anniversary of George Michael&\#x27;s death and the 75th anniversary of the UK Christmas chart. The Official Charts Company also confirmed Last Christmas is the UK&\#x27;s most-streamed Christmas song of all time, with 662.7 million streams to date.

rss · BBC Entertainment &amp; Arts · Dec 25, 15:19

**「Background」** Last Christmas was originally released in 1984, when it conceded the top spot to Band Aid&\#x27;s Do They Know It&\#x27;s Christmas. It was previously tied with Queen&\#x27;s Bohemian Rhapsody, which topped the Christmas chart in 1975 and 1991, as the only song to reach number one twice with the same recording. Band Aid&\#x27;s Do They Know It&\#x27;s Christmas has also been Christmas number one three times, but each recording featured a different line-up of artists.

**「Impact」** All proceeds from sales of the song are distributed to charitable causes through the George Michael Fund, and the campaign was encouraged by Sony Music&\#x27;s limited-edition snowflake sequin-filled 12-inch vinyl re-release.

**Tags**: `#music`, `#UK charts`, `#Wham`, `#George Michael`, `#streaming`

---

<a id="item-culture-news-2"></a>
### [Bills edge Broncos 24-20; Bears, Lions clinch playoff berths](https://www.theguardian.com/sport/2026/dec/25/nfl-christmas-day-games-2026-scores-results-roundup) ⭐️ 7.0/10

Josh Allen threw a 46-yard touchdown pass to DJ Moore with 1:10 remaining, giving the Buffalo Bills a 24-20 Christmas Day win over the Denver Broncos and ending Denver&\#x27;s NFL-record run of 18 consecutive victories in one-score games. The Bills improved to 13-2 and gained the inside track to the AFC&\#x27;s top playoff seed and first-round bye, while Denver fell to 11-4. In other games, the Chicago Bears and Detroit Lions clinched playoff berths as the Green Bay Packers lost.

rss · The Guardian Sport · Dec 25, 21:34

**「Broncos&\#x27; one-score win streak ends」** Denver entered the game having won an NFL-record 18 consecutive games decided by one score, a streak that ended with the 24-20 loss to Buffalo.

**「Impact」** The result reshapes the AFC playoff race: Buffalo&\#x27;s win strengthens its hold on the No. 1 seed and the accompanying first-round bye, while Denver&\#x27;s loss drops it to 11-4 and leaves it chasing a wild-card spot. The Bears&\#x27; and Lions&\#x27; clinching berths secure postseason appearances for both teams.

**Tags**: `#NFL`, `#Buffalo Bills`, `#Denver Broncos`, `#Josh Allen`, `#playoff race`

---

<a id="item-culture-news-3"></a>
### [Wembanyama scores 41 as Spurs edge Knicks; LeBron faces son Bronny](https://www.theguardian.com/sport/2026/dec/25/nba-christmas-day-games-2026-scores-results-roundup) ⭐️ 6.0/10

Victor Wembanyama scored 41 points and grabbed 13 rebounds to lead the San Antonio Spurs to a 93-91 win over the New York Knicks on Friday, the teams&\#x27; first meeting since the Knicks beat the Spurs in five games in June&\#x27;s NBA finals. Wembanyama made a three-pointer while drawing Karl-Anthony Towns&\#x27; sixth foul with 1:03 left, then added the free throw for an 85-80 lead. Elsewhere on Christmas Day, LeBron James faced his son Bronny in the Philadelphia 76ers&\#x27; rout of the Los Angeles Lakers, and the Boston Celtics beat the Miami Heat by 46 points for their 11th straight win.

rss · The Guardian Sport · Dec 25, 20:12

**「Context」** The Spurs and Knicks had not met since New York beat San Antonio in five games in June&\#x27;s NBA finals, making Friday&\#x27;s game their first rematch.

**Tags**: `#NBA`, `#Victor Wembanyama`, `#LeBron James`, `#San Antonio Spurs`, `#Christmas Day games`

---
{% endraw %}
