---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

{% raw %}
> From 376 items, 26 important content pieces were selected

---

**Technology News**
1. [GPT-6.3 Astra creates animated video by writing custom C++ code](#item-tech-news-1) ⭐️ 8.0/10
2. [Gravity Linux brings Vulkan 1.4 to M4 Macs](#item-tech-news-2) ⭐️ 7.0/10
3. [Rust Needs to Decentralize](#item-tech-news-3) ⭐️ 7.0/10
4. [Microsoft Azure multi-region storage outage exceeds 8 hours, recovery ongoing](#item-tech-news-4) ⭐️ 7.0/10

**World News**
1. [Kuwait condemns Iranian drone and missile attack on US base as flagrant violation](#item-world-news-1) ⭐️ 9.0/10
2. [US-Israel war on Iran upends 2026 oil, inflation, rate forecasts](#item-world-news-2) ⭐️ 9.0/10
3. [Trump to host new Israeli PM Eisenkot in Florida next week](#item-world-news-3) ⭐️ 8.0/10
4. [UK accuses Russia of cyber-attack on energy sector, sanctions FSB unit](#item-world-news-4) ⭐️ 8.0/10
5. [Serbia tightens security after deadly arms factory blast](#item-world-news-5) ⭐️ 8.0/10
6. [G20 Miami summit opens with trade, energy, AI agenda amid exclusions](#item-world-news-6) ⭐️ 8.0/10

**China Domestic News**
1. [Central financial official details 2027 economic policy directions](#item-china-news-1) ⭐️ 9.0/10
2. [5.8-magnitude Gansu earthquake kills 62, response raised to Level II](#item-china-news-2) ⭐️ 8.0/10
3. [CCB Guangdong Deputy President Mai Wensheng Under Investigation](#item-china-news-3) ⭐️ 7.0/10
4. [China announces free flu vaccination policies for key populations](#item-china-news-4) ⭐️ 7.0/10
5. [G20 risks first summit without joint declaration as China, Brazil resist US trade language](#item-china-news-5) ⭐️ 7.0/10
6. [PLA Navy says Type 076 Sichuan drone carrier to enter service soon](#item-china-news-6) ⭐️ 7.0/10

**Science and Health News**
1. [Marine heat waves threatening coral reefs can be forecast years ahead](#item-science-news-1) ⭐️ 7.0/10

**Technology Blog**
1. [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [China to shift consumption tax collection to retail for cars, jewelry from 2027](#item-finance-news-1) ⭐️ 9.0/10
2. [BP Sells North Sea Business to Serica for $3.6 Billion](#item-finance-news-2) ⭐️ 8.0/10
3. [US stocks suffer broadest selloff in over a year as liquidity thins](#item-finance-news-3) ⭐️ 8.0/10
4. [Foreign selling cuts Korean memory giants&\#x27; KOSPI share to 44.59%](#item-finance-news-4) ⭐️ 8.0/10
5. [Japan&\#x27;s Business Sentiment at 30-Year High Bolsters BOJ Rate-Hike Case](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Aston Martin ends Ondas deal after staff protests](#item-culture-news-1) ⭐️ 8.0/10
2. [Harry Kane wins BBC Sports Personality of the Year 2026](#item-culture-news-2) ⭐️ 8.0/10
3. [Fred Vasseur resigns as Ferrari team principal](#item-culture-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra creates animated video by writing custom C++ code](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

OpenAI&\#x27;s GPT-6.3 Astra, generally available for about 48 hours, demonstrates strong 2D/3D animation and modeling capabilities in Simon Willison&\#x27;s hands-on test. Rather than using a video generation model—Sora was retired earlier this year—Astra generated six reference images via the image\_gen tool \(which Willison expects is ChatGPT Images 2.6\) and then wrote a custom animation engine in C++ to produce a 30-second video, totaling 1,635 lines of C++, 660 of Python, and 158 of JavaScript. The code included a fluid simulation for tears, code-generated rotating coins and banknotes, and image deformation to animate a pelican cycling. Willison also noted that ChatGPT&\#x27;s memory feature injected personal context \(his pelican-on-a-bicycle benchmark\) into the conversation without being asked, which he continues to dislike.

rss · Simon Willison · Dec 13, 22:16

**「Background」** OpenAI retired its dedicated video generation model, Sora, earlier this year, leaving GPT-6.3 Astra to produce animated video by combining its \`image\_gen\` tool—likely backed by ChatGPT Images 2.6, released November 4th—with custom code that animates the generated stills. This approach explains why Astra&\#x27;s video output is built from six triptych images and a C++ animation engine rather than a native video model.

**「Code-driven video and 3D generation」** Developers and creators can now get custom 2D and 3D animations from GPT-6.3 Astra by having the model write and run code rather than by using a dedicated video model: in Simon Willison&\#x27;s test, Astra generated six reference images with its image\_gen tool, then wrote a 1,635-line C++ animation engine \(plus 660 lines of Python and 158 of JavaScript\) to animate them, including a fluid-simulation tears engine, code-generated coins and banknotes, and pelican leg deformation. A separate test shows the same code-driven approach for 3D, with Astra writing Python code for a Blender animation. Because OpenAI retired Sora earlier this year, this code path is the current way to produce such custom animations, but it requires a code execution environment and image generation access; users should also review ChatGPT memory settings, since the model invisibly injected personal context \(including the author&\#x27;s pelican-on-a-bicycle benchmark\) into the conversation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=n1bG-WtBODw">GPT - 6 . 3 Astra for 3 D Animation and AI Video | Blender... - YouTube</a></li>

</ul>
</details>

**Tags**: `#GPT-6.3 Astra`, `#OpenAI`, `#video generation`, `#3D modeling`, `#AI model evaluation`

---

<a id="item-tech-news-2"></a>
### [Gravity Linux brings Vulkan 1.4 to M4 Macs](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux has released a distribution that brings Linux with Vulkan 1.4 support to Apple M4 Macs, providing a new option for running a fully open-source system on Apple Silicon hardware. The release targets users who want to avoid macOS and proprietary software, though it does not fully remove macOS from the device. The release has sparked technical discussion on audio and open-source hardware.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Gravity Linux is a Fedora remix for Apple Silicon Macs, joining other Linux-on-Apple-Silicon projects. The M4 release is an alpha for the 2024 Mac mini with the base M4 chip, and its Vulkan 1.4, OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.1, Direct3D 12 \(via Proton\), and ray tracing support are planned rather than shipped. The release also includes a completely overhauled audio stack and a new GUI installer, with M5 support for the MacBook Air in alpha imminent.

**「Impact」** The release has sparked community discussion about the audio DSP path and open-source hardware, with some users expressing interest in using the distribution as an everyday system.

**「Community Discussion」** Commenter amluto argues that Gravity&\#x27;s audio path is superior to Asahi&\#x27;s, because Gravity&\#x27;s beatdropd is an inline DSP that processes output samples and monitors sense data, whereas Asahi&\#x27;s speakersafetyd is an out-of-bounds monitor that shuts off audio when the speaker is at risk. Several commenters express interest in running fully open-source systems on Apple hardware, with some hoping for upstreaming and broader distribution support.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M 4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://news.ycombinator.com/item?id=50880229">Linux for M 4 Macs with Vulkan 1 . 4 ; M5 Launch Imminent; Gravity ...</a></li>
<li><a href="https://modelfit.io/blog/gravity-linux-m4-mac-mini-local-llm/">Linux With GPU Acceleration Now Boots on the M 4 Mac Mini: Can...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware`, `#Vulkan`

---

<a id="item-tech-news-3"></a>
### [Rust Needs to Decentralize](https://jyn.dev/rust-needs-to-decentralize/) ⭐️ 7.0/10

A known Rust contributor argues that Rust&\#x27;s centralized governance and monoculture may be a liability, proposing decentralization as a remedy. The piece compares Rust&\#x27;s RFC decision-making to Swift, Go, and Python, finding Rust slower, and has drawn 151 comments. Commenters dispute the premise, arguing that Rust&\#x27;s monoculture is a strength and that stagnation may be acceptable.

hackernews · emschwartz · Dec 13, 15:46 · [Discussion](https://news.ycombinator.com/item?id=50877748)

**「Background」** Rust&\#x27;s language evolution is governed by the Rust Project through an RFC \(Request for Comments\) process, and the article&\#x27;s author, jyn, is a long-time contributor to the rust-lang/rust repository \(tool-1-2, tool-1-3\). The article argues that this process can take years—citing an 11-year timeline for some proposals \(tool-1-1\)—and that the language&\#x27;s single-compiler monoculture concentrates decision-making in one project.

**「Impact」** For Rust users and contributors, the debate highlights a tension between the language&\#x27;s stability and its pace of change, with no consensus on whether decentralization would improve decision-making. The argument is a proposal, not a plan, so no immediate changes to the RFC process are expected.

**「Community Discussion」** Commenters dispute the premise: dboon argues Rust&\#x27;s monoculture is its greatest strength and forking would erode what makes the language special, while staplung questions whether the faster RFC processes in Swift, Go, and Python actually stem from decentralization. Arch485 and weinzierl add that stagnation may be acceptable, citing C&\#x27;s stability and Python&\#x27;s slow, steady growth as counterexamples to the need for constant feature additions.

<details><summary>References</summary>
<ul>
<li><a href="https://jyn.dev/rust-needs-to-decentralize/">Rust needs to decentralize</a></li>
<li><a href="https://www.blogsareback.com/blogs/jyn.dev">the website of jyn — Systems &amp; Infrastructure | Blogs Are Back</a></li>
<li><a href="https://github.com/jyn514">minesweeper. jyn 514 has 263 repositories available. Follow their code...</a></li>

</ul>
</details>

**Tags**: `#rust`, `#governance`, `#open-source`, `#decentralization`, `#compiler`

---

<a id="item-tech-news-4"></a>
### [Microsoft Azure multi-region storage outage exceeds 8 hours, recovery ongoing](https://m.sohu.com/a/1114383788_313745) ⭐️ 7.0/10

Microsoft Azure experienced a multi-region storage infrastructure failure lasting more than 8 hours, leaving some storage resources inaccessible and disrupting dependent cloud services. Microsoft stated there is no evidence of a cyberattack and said the failure may be linked to recent software or configuration changes, with the root cause still under investigation. The company has paused routine deployment activities and started server recovery procedures, but no full recovery time has been announced.

telegram · zaihuapd · Dec 14, 00:59

**「Background」** Microsoft&\#x27;s service status page shows the outage began around 5:30 p.m. UTC on December 13, and preliminary investigations identified failures in the software responsible for managing storage servers, rather than a cyberattack. The affected Azure storage infrastructure spans multiple regions and has already disrupted dependent services, including flight cancellations by India&\#x27;s largest airline.

**「Impact on services」** The outage disrupted at least 12 cloud services worldwide, according to reports citing Microsoft&\#x27;s Azure status page. India&\#x27;s largest airline IndiGo cancelled flights after the Azure disruption affected its systems, India&\#x27;s Ministry of Civil Aviation confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://uz.kursiv.media/en/2026-12-14/microsoft-outage-indigo-flight-cancellations/">Microsoft outage grounds hundreds of flights across India</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html">India&#x27;s largest airline cancels flights amid global Microsoft outage</a></li>
<li><a href="https://interestingengineering.com/culture/microsoft-azure-outage-hits-cloud-services">Microsoft Azure outage affects cloud services , company starts fixes</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html">India&#x27;s largest airline cancels flights amid global Microsoft outage</a></li>

</ul>
</details>

**Tags**: `#Azure`, `#cloud infrastructure`, `#outage`, `#reliability`, `#Microsoft`

---

## World News

<a id="item-world-news-1"></a>
### [Kuwait condemns Iranian drone and missile attack on US base as flagrant violation](https://www.aljazeera.com/video/newsfeed/2026/12/14/kuwait-condemns-iranian-drone-and-missile-attacks-as-flagrant?traffic_source=rss) ⭐️ 9.0/10

Kuwait&\#x27;s Foreign Ministry condemned Iran&\#x27;s drone and missile attack on a US communications control centre at Ali al Salem air base as a &\#x27;flagrant violation&\#x27; of its sovereignty, saying the country reserves the right to self-defence. Iran&\#x27;s IRGC, via state news agency IRNA, said it targeted the centre, which is used to guide US military drones. Kuwait&\#x27;s army said its air defences intercepted &\#x27;hostile drone attacks&\#x27; and that explosion sounds came from interceptions. The strike is the first on Kuwait since a drone attack in late November that killed two Italians and was blamed on Iran, which denied involvement.

rss · Al Jazeera · Dec 14, 09:06

**「Background」** The attack follows a regional conflict that began on 28 February when the US and Israel launched attacks on Iran, and has since widened to Iranian strikes on Israel and Gulf Arab states hosting US military bases. In March, an Iranian drone strike on Shuaiba port in Kuwait killed six US soldiers and wounded dozens. Iran has also stepped up attacks on Kuwait and Bahrain since November as it continued to assert control over the Strait of Hormuz.

**「Impact」** The attack directly targets a US military facility in Kuwait, and Kuwait&\#x27;s army is actively intercepting hostile drones, indicating military engagement on Kuwaiti territory. Kuwait&\#x27;s foreign ministry said the attacks threaten regional security and undermine diplomatic de-escalation efforts.

**Tags**: `#Iran`, `#Kuwait`, `#United States`, `#military conflict`, `#missile attack`

---

<a id="item-world-news-2"></a>
### [US-Israel war on Iran upends 2026 oil, inflation, rate forecasts](https://www.aljazeera.com/news/2026/12/14/can-you-guess-how-oil-gold-and-the-dollar-moved-in-2026?traffic_source=rss) ⭐️ 9.0/10

The US-Israel war on Iran, which began on February 28, 2026, closed the Strait of Hormuz and triggered what the International Energy Agency called the largest oil supply disruption in history. Brent crude doubled to about $120 a barrel by late April, and US inflation hit 3.7 percent in September, its highest in three years. The Federal Reserve raised rates twice, to 4-4.25 percent, after having planned cuts, while the dollar index rose to about 105 and gold fell to about $3,729 an ounce, far below forecasts. As of December 11, Brent traded at $85-90, still about $30 above pre-war forecasts.

rss · Al Jazeera · Dec 14, 08:44

**「Background」** Entering 2026, major investment banks and international institutions expected an oil surplus, cooling inflation, and rate cuts. The US-Israel attack on Iran on February 28 upended those assumptions by disrupting the Strait of Hormuz, through which about one-fifth of the world&\#x27;s oil and gas supplies moved at the time.

**「Impact」** For US households, the 10-year Treasury yield&\#x27;s peak above 5.3 percent in October kept mortgage rates above 7 percent, making borrowing more expensive. In Asia, oil importers such as India, South Korea, and Indonesia saw inflation surge and central banks raise rates, while the Fed&\#x27;s rate hikes pushed up the dollar and bond yields, contributing to gold&\#x27;s slide to about $3,729 an ounce.

**Tags**: `#Iran`, `#US-Israel war`, `#oil market`, `#Strait of Hormuz`, `#global economy`

---

<a id="item-world-news-3"></a>
### [Trump to host new Israeli PM Eisenkot in Florida next week](https://www.bbc.co.uk/news/articles/cqn7046m1k77o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

US President Donald Trump is expected to host new Israeli Prime Minister Gadi Eisenkot in Florida next week, the BBC understands, in their first meeting since Eisenkot formed a government last week, ousting Benjamin Netanyahu, Israel&\#x27;s longest-serving prime minister. US media report the pair will meet at Trump&\#x27;s Mar-a-Lago resort, where the president is expected to spend the Christmas holidays. Eisenkot has vowed to strengthen the US-Israel relationship and confirmed his commitment to the US-led peace plan for Gaza, which Israel signed last year but which has stalled for months. Trump, who congratulated Eisenkot in a phone call, said Iran is &quot;in a very weakened condition&quot; and that resuming strikes on Iran is up to Israel.

rss · BBC World · Dec 14, 05:17

**「Background」** Eisenkot, a former military chief who led Israel&\#x27;s army from 2015 to 2019, served in Netanyahu&\#x27;s war cabinet after the 7 October 2023 Hamas-led attacks, which killed nearly 1,200 people and took 251 hostages and triggered the Gaza war. His son and two nephews were killed fighting with Israel&\#x27;s army in Gaza. The new minority coalition he leads includes secular, ultra-Orthodox, left-leaning, centrist and right-wing parties.

**「Impact」** The meeting is expected to mark a shift in US-Israel relations, with Eisenkot promising a state inquiry into the security failures around the 7 October attacks, which Netanyahu had long prevented, and his new foreign minister, Yair Lapid, describing the suffering of 1.4 million Gazans as a &quot;human tragedy&quot; in a marked change of tone from his predecessor. Lapid said Israel would continue to fight Hamas but that Gazans living in tents with no electricity, heating or sewage contributed nothing to Israel&\#x27;s security. The inquiry, to be launched on Monday, directly addresses the victims&\#x27; families&\#x27; long-standing demand for accountability.

**Tags**: `#Israel`, `#United States`, `#Gaza`, `#Middle East diplomacy`, `#leadership change`

---

<a id="item-world-news-4"></a>
### [UK accuses Russia of cyber-attack on energy sector, sanctions FSB unit](https://www.theguardian.com/technology/2026/dec/14/uk-accuses-russia-of-launching-major-cyber-attack-on-energy-sector) ⭐️ 8.0/10

The UK government accused Russia of carrying out a cyber-attack on British energy infrastructure in June, the first known state-sponsored attack of its kind against Britain, and announced sanctions on FSB Centre 16, a Russian intelligence unit, in response. The Prime Minister&\#x27;s Office said the FSB &quot;almost certainly&quot; conducted the offensive cyber-attack, which had limited impact and did not threaten the UK&\#x27;s energy supply. Prime Minister Andy Burnham promised a &quot;robust response&quot; and said the attack showed &quot;the lengths the Kremlin is willing to go to&quot; in hybrid warfare. The UK also said FSB Centre 16 was likely behind a December 2025 cyber-attack on Poland&\#x27;s energy system.

rss · The Guardian World · Dec 14, 08:05

**「Background」** FSB Centre 16, the Russian intelligence unit sanctioned by London on Monday, was likely also behind a December 2025 cyber-attack on Poland&\#x27;s energy system, which the UK and the European Union blamed on Russia earlier this year, according to the Downing Street statement. The UK has been a consistent critic of the Kremlin&\#x27;s invasion of Ukraine and a supporter of Kyiv, including by providing weapons.

**Tags**: `#UK`, `#Russia`, `#cyber-attack`, `#energy security`, `#sanctions`

---

<a id="item-world-news-5"></a>
### [Serbia tightens security after deadly arms factory blast](https://www.aljazeera.com/news/2026/12/14/serbia-bolsters-security-at-military-facilities-following-deadly-blast?traffic_source=rss) ⭐️ 8.0/10

Serbia has increased security at military and defence-industrial facilities after an explosion at the Prva Iskra arms factory near Belgrade killed at least 14 people and injured more than 1,700, acting President Aleksandar Cupic announced on Sunday. The blast, which registered as a magnitude 2.8 earthquake, displaced about 6,000 people from the nearby town of Baric, where emergency officials said life would no longer be possible because most houses were wiped out. Officials are investigating the cause and have not ruled out sabotage, with rescue operations continuing amid the risk of further detonations. The death toll may rise, according to rescuers.

rss · Al Jazeera · Dec 14, 09:02

**「Background」** Serbia&\#x27;s arms industry supplies weapons globally, and Moscow, a traditional ally, has criticized Belgrade after ammunition produced there was used by Ukrainian forces against Russia. Serbia formally suspended ammunition and military equipment exports in June 2025, though exports are believed to have resumed. The blast comes as Serbia undergoes a political transition after President Aleksandar Vucic&\#x27;s electoral defeat in October ended his 14-year rule.

**Tags**: `#Serbia`, `#explosion`, `#arms industry`, `#security`, `#sabotage`

---

<a id="item-world-news-6"></a>
### [G20 Miami summit opens with trade, energy, AI agenda amid exclusions](https://www.aljazeera.com/news/2026/12/14/g20-miami-summit-whos-attending-whos-not-and-whats-on-the-agenda?traffic_source=rss) ⭐️ 8.0/10

US President Donald Trump is hosting the two-day G20 summit in Miami, which began Monday at Trump National Doral Miami, with an agenda focused on economic growth, secure AI, and energy security, while omitting climate and global development. Leaders and senior officials from about 35 countries are expected to attend, but Ukrainian President Volodymyr Zelenskyy, South African President Cyril Ramaphosa, and UN, IMF, and World Bank officials were not invited. Russian President Vladimir Putin will participate remotely via videolink, with Foreign Minister Sergey Lavrov attending in person. Sideline events include a US-backed transit corridor signing with Armenia, Azerbaijan, Uzbekistan, and Kazakhstan, and a Trump dinner with Chinese President Xi Jinping.

rss · Al Jazeera · Dec 14, 05:31

**「Background」** The G20, created in 1999 and elevated to leaders&\#x27; level in 2008, groups 19 countries plus the EU and African Union, accounting for about 85 percent of global GDP. The US assumed the rotating presidency from South Africa in December 2025 and will hand it to the UK for 2027; this is the second G20 leaders&\#x27; summit held in the US.

**「Impact」** South Africa&\#x27;s exclusion, despite its founding G20 membership and status as the only African country with individual membership, prompted Foreign Minister Ronald Lamola to urge other members to challenge the decision and question whether the summit is properly constituted. The absence of UN, IMF, and World Bank officials departs from longstanding practice and reflects Washington&\#x27;s reduced engagement with multilateral institutions.

**Tags**: `#G20 summit`, `#United States`, `#international relations`, `#trade`, `#energy security`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Central financial official details 2027 economic policy directions](https://www.chinanews.com.cn/gn/2026/12-14/10748425.shtml) ⭐️ 9.0/10

The Central Financial and Economic Affairs Commission \(中央财办\) official, in a Dec. 14 interview, explained the Central Economic Work Conference held Dec. 9-10 in Beijing, which set 2027 economic policy. The official said 2026 growth is expected around 4.6%, with GDP per capita exceeding 100,000 yuan, and outlined 2027 plans for &quot;proactive and effective&quot; macro policy, including &quot;more proactive and effective&quot; fiscal policy and a third year of &quot;moderately loose&quot; monetary policy, plus measures to expand domestic demand, develop new quality productive forces, and stabilize the property market. The official also cited first-11-month trade growth of 20.8% and said the conference emphasized employment-first policy for the first time alongside fiscal and monetary policy.

rss · 中新网国内 · Dec 14, 09:34

**「Background」** The 2026 conference followed the 2025 Central Economic Work Conference, which set the macro policy tone for 2026. The 2026 conference adjusted the fiscal policy description from &quot;more proactive&quot; to &quot;more proactive and effective&quot; and kept monetary policy &quot;moderately loose&quot; for a third consecutive year, building on the prior stance. The conference also marked the first year of the 15th Five-Year Plan \(2026-2030\), with 2027 as the second year.

**「Impact」** The 2027 measures will directly affect households and businesses. The government plans to raise basic pensions for urban and rural residents and retirees, with a tilt toward lower-income groups, and to issue a one-time living allowance to several groups of disadvantaged people by the end of 2026. Employment-first policy will support key industries and groups, including graduates, migrant workers, and flexible workers, while addressing wage arrears and AI-related employment impacts. For businesses, the conference called for anti-involution measures, including a unified national market &quot;one regulation, three lists,&quot; and support for private enterprises in national major projects, with a study to reduce local matching ratios for central projects.

**Tags**: `#中央经济工作会议`, `#宏观政策`, `#财政货币政策`, `#扩大内需`, `#新质生产力`

---

<a id="item-china-news-2"></a>
### [5.8-magnitude Gansu earthquake kills 62, response raised to Level II](https://www.chinanews.com.cn/gn/2026/12-14/10748427.shtml) ⭐️ 8.0/10

A 5.8-magnitude earthquake struck Huining County in Baiyin, Gansu Province, at 5:13 a.m. on December 14, 2026, at a depth of 10 kilometers, killing 62 people as of 5:20 p.m. — 60 in Gansu and 2 in neighboring Ningxia, according to Gansu provincial authorities. The State Council&\#x27;s earthquake relief headquarters and the Ministry of Emergency Management raised the national earthquake disaster emergency response from Level III to Level II, and the National Disaster Prevention, Reduction and Relief Committee and the Ministry of Emergency Management raised the national natural disaster relief emergency response to Level II, dispatching a relief working group to the disaster area. President Xi Jinping ordered an all-out search and rescue effort, and the Central Organization Department allocated 70 million yuan from centrally managed party fees to support relief work in Gansu and Ningxia.

rss · 中新网国内 · Dec 14, 09:32

**「Background」** The earthquake occurred in Huining County, Baiyin, Gansu Province, a region in northwestern China, and was recorded by the China Earthquake Networks Centre at a depth of 10 kilometers. As of 10 a.m. on December 14, the death toll stood at 39 — 37 in Gansu and 2 in Ningxia — before rising to 62 by 5:20 p.m.

**「Impact」** The National Mine Emergency Rescue Jingyuan Team, with 11 vehicles, 59 personnel, and 411 sets of equipment including demolition support and life detection gear, was dispatched to the scene for search and rescue and victim resettlement, with 12 additional vehicles and 78 personnel from surrounding national work safety emergency rescue teams placed on standby. The 70 million yuan in party fees is to be allocated to grassroots levels for earthquake relief, with the Central Organization Department requiring that it be used exclusively for that purpose.

**Tags**: `#earthquake`, `#disaster`, `#Gansu`, `#Ningxia`, `#death toll`

---

<a id="item-china-news-3"></a>
### [CCB Guangdong Deputy President Mai Wensheng Under Investigation](https://www.chinanews.com.cn/gn/2026/12-14/10748447.shtml) ⭐️ 7.0/10

China Construction Bank Guangdong Branch Deputy President Mai Wensheng is under investigation for suspected serious disciplinary and legal violations, according to an announcement on December 14, 2026, by the Central Commission for Discipline Inspection discipline inspection group stationed at China Construction Bank and the Zhejiang Provincial Commission for Discipline Inspection and Supervision. Mai, who also served as deputy party secretary of the branch, voluntarily surrendered to authorities. The CCDI group is conducting disciplinary review and the Zhejiang Provincial Supervisory Commission is conducting supervisory investigation.

rss · 中新网国内 · Dec 14, 10:12

**「Background」** The investigation follows the standard procedure for financial sector officials in China, where the Central Commission for Discipline Inspection&\#x27;s stationed group at the bank and provincial supervisory authorities jointly handle cases of suspected disciplinary violations.

**Tags**: `#反腐败`, `#金融监管`, `#中国建设银行`, `#广东省`, `#纪律审查`

---

<a id="item-china-news-4"></a>
### [China announces free flu vaccination policies for key populations](https://www.chinanews.com.cn/gn/2026/12-14/10748379.shtml) ⭐️ 7.0/10

China&\#x27;s National Health Commission and China CDC announced a series of supportive policies for influenza vaccination of key populations at a Dec. 14 press conference. An Zhijie, a China CDC researcher, said the measures include free one-dose trivalent influenza virus split vaccines for rural compulsory-education students and people aged 65 and older, funded through fiscal funds, employee medical insurance personal accounts, and union funds. The policies also allow insured individuals to use personal medical insurance accounts to pay vaccination costs and injection service fees for themselves and insured close relatives at designated medical institutions, and support new employment form workers through union funds. The measures are implemented this year.

rss · 中新网国内 · Dec 14, 08:53

**「Prior context」** China&\#x27;s National Health Commission and China CDC have led seasonal influenza vaccination efforts, with CDC researcher An Zhijie noting that vaccination has become increasingly economical and convenient. The December 14, 2026 press conference announced new supportive measures for key populations, building on this ongoing public health effort.

**「Impact」** The measures, effective in 2026, directly lower cost barriers for rural students, people aged 65 and older, and new employment form workers, who can now receive free or union-funded vaccination. Insured individuals can use personal medical insurance accounts to cover vaccination costs for themselves and insured close relatives. Most community health service centers and township health centers now offer weekend vaccination services, which the China CDC says helps working people and students who cannot get vaccinated on weekdays.

**Tags**: `#流感疫苗`, `#公共卫生政策`, `#国家卫生健康委员会`, `#中国疾病预防控制中心`, `#重点人群`

---

<a id="item-china-news-5"></a>
### [G20 risks first summit without joint declaration as China, Brazil resist US trade language](https://www.scmp.com/news/china/diplomacy/article/3377924/g20-risks-first-summit-without-joint-declaration-china-developing-nations-defy-us) ⭐️ 7.0/10

The G20 summit is at risk of ending without a joint declaration for the first time since 2008, as China, Brazil and other developing nations resist US-drafted trade language that would loosen core World Trade Organization \(WTO\) rules, the South China Morning Post has learned. Negotiators were still haggling over the text on Sunday, a day before leaders meet at US President Donald Trump&\#x27;s Doral resort, and Brazil has already lodged a formal objection to the section on energy.

rss · SCMP China · Dec 14, 00:00

**「Background」** The G20 has issued a joint declaration at every leaders&\#x27; summit since 2008, making the current deadlock a potential break with that pattern. The dispute centers on US-drafted trade language that would loosen core WTO rules, which China, Brazil and other developing nations oppose.

**「Impact」** If negotiators fail to reach agreement at the leaders&\#x27; meeting, the summit would be the first since 2008 without a joint declaration, leaving no collective G20 statement on trade and energy policy.

**Tags**: `#G20`, `#trade policy`, `#WTO`, `#China foreign policy`, `#multilateral diplomacy`

---

<a id="item-china-news-6"></a>
### [PLA Navy says Type 076 Sichuan drone carrier to enter service soon](https://www.scmp.com/news/china/military/article/3377885/how-will-chinas-navy-balance-sichuans-role-drone-carrier-and-amphibious-landing-ship) ⭐️ 7.0/10

The PLA Navy announced that the Sichuan, China&\#x27;s first Type 076 amphibious assault ship and the world&\#x27;s first such vessel equipped with an electromagnetic catapult, will enter service soon. The announcement came hours before the Zhuhai air show opened, where a model of the ship with drones and helicopters on its deck was displayed. The vessel is designed to serve dual roles as a drone carrier and an amphibious landing ship.

rss · SCMP China · Dec 13, 14:00

**「Background」** The Sichuan is the first Type 076 amphibious assault ship, a new class of vessel for the PLA Navy. It is the world&\#x27;s first amphibious assault ship equipped with an electromagnetic catapult, distinguishing it from earlier Chinese amphibious assault ships.

**「Sichuan&\#x27;s dual role expands PLA Navy capabilities」** The PLA Navy announced that the Sichuan, the world&\#x27;s first Type 076 amphibious assault ship with an electromagnetic catapult, will enter service soon. For the PLA Navy, the vessel&\#x27;s entry into service will provide its first operational platform combining an electromagnetic catapult with amphibious assault capabilities, enabling it to launch fixed-wing drones from a full-length flight deck while retaining landing-ship functions. The dual-role configuration means the ship can support both drone operations and amphibious landings, expanding the navy&\#x27;s operational options.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Drone_carrier">Drone carrier - Wikipedia</a></li>
<li><a href="https://www.scmp.com/news/china/military/article/3377885/how-will-chinas-navy-balance-sichuans-role-drone-carrier-and-amphibious-landing-ship">How will China’s navy balance Sichuan ’s role as drone carrier and...</a></li>
<li><a href="https://nationalinterest.org/blog/chinas-massive-new-drone-carrier-almost-here-214359">China&#x27;s Massive New Drone Carrier Is Almost... - The National Interest</a></li>

</ul>
</details>

**Tags**: `#military`, `#navy`, `#Type 076`, `#Sichuan`, `#China`, `#PLA Navy`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Marine heat waves threatening coral reefs can be forecast years ahead](https://phys.org/news/2026-12-marine-threaten-coral-reefs-years.html) ⭐️ 7.0/10

A peer-reviewed study in Nature Communications reports that marine heat waves capable of threatening coral reefs can be forecast months to years in advance. The research was conducted by an international team from Pusan National University and the IBS Center for Climate Physics in South Korea. The report does not specify effect sizes or sample sizes, so the predictive skill&\#x27;s magnitude remains unquantified in the available summary.

rss · Phys.org · Dec 13, 18:40

**「Why forecasting marine heat waves matters」** Marine heat waves are prolonged periods of anomalously warm ocean temperatures that can trigger coral bleaching, a stress response in which corals expel their symbiotic algae and may die if the warmth persists. Forecasting these events far in advance has been difficult because ocean temperature anomalies arise from a mix of short-term weather and longer-term climate variability, but the new study demonstrates that such predictions are possible on seasonal to multi-year timescales.

**「Impact」** The months-to-years forecast horizon could give reef managers advance warning of heat stress, potentially allowing earlier deployment of monitoring or protective measures. The study does not specify a particular management protocol, so the practical application remains to be tested.

**Tags**: `#marine heat waves`, `#coral reefs`, `#climate prediction`, `#oceanography`, `#climate change`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** Serving a 384-routed-expert MoE model on 64 NPUs forces a tradeoff between expert placement and communication cost. The article measures how decode scales with expert parallelism on Atlas 950 SuperPoD and where the remaining step time goes.

**「Solution」** Wider EP spreads the 384 routed experts across more devices, cutting local expert count from 49 at EP8 to 7 at EP64 and target MegaMoE time from 18.16 ms to 5.06 ms per step. DEP64 reached 6,604.65 output tok/s/NPU at 32 requests per NPU, up 93.7% from DEP8, with mean step falling from 30.13 ms to 15.80 ms. Framework optimizations—batching attention metadata into two kernels, pinning CPU threads to dedicated pools, and fine-grained TP for attention output projection and the LM head—cut host-side stalls and submission jitter. The W4A4 MegaMoE path hands MXFP4 activations directly from MegaMHC to dispatch, fuses SwiGLU, routing-weight, and requantization between GMM1 and GMM2, and uses URMA with Data-as-Flag completion to return expert outputs, yielding 1.065× to 1.276× kernel speedup over W4A8 at equal batch sizes.

**「Takeaway」** The article&\#x27;s conclusion is that wider EP plus framework and W4A4 MegaMoE optimizations let vLLM Ascend approach DeepInfer&\#x27;s official decode points on Atlas 950 SuperPoD, with the remaining bottleneck shifting to the non-MoE portion of the model, which took 8.22 ms of the 15.80 ms step at EP64.

**Tags**: `#MoE serving`, `#vLLM Ascend`, `#expert parallelism`, `#MegaMoE optimization`, `#NPU hardware`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to shift consumption tax collection to retail for cars, jewelry from 2027](https://www.chinanews.com.cn/cj/2026/12-14/10748354.shtml) ⭐️ 9.0/10

China&\#x27;s Ministry of Finance, Customs, and Tax Administration announced on Dec 14 that from Jan 1, 2027, consumption tax on cars, motorcycles, yachts, and precious jewelry/jade will be collected at retail instead of production/import, and the rate on other precious jewelry/jade will be cut from 10% to 5%.

rss · 中新网财经 · Dec 14, 08:46

**「Background」** The change follows a government push to shift consumption tax collection to consumption points and eventually devolve revenue to local governments, after most of the 15 taxable items were taxed at production/import, concentrating revenue in producing regions.

**「Impact」** Car dealers, jewelry retailers, and yacht sellers will become the taxpayers responsible for remitting the tax, while officials say the overall tax burden on the supply chain is largely unchanged.

**Tags**: `#consumption tax`, `#fiscal policy`, `#China economy`, `#tax reform`, `#retail sector`

---

<a id="item-finance-news-2"></a>
### [BP Sells North Sea Business to Serica for $3.6 Billion](https://www.bloomberg.com/news/videos/2026-12-14/bp-sells-north-sea-business-to-serica-for-3-6-billion-video) ⭐️ 8.0/10

BP agreed to sell its UK North Sea business to Serica for up to $3.6 billion, making it the last major oil company to exit the aging basin.

rss · Bloomberg Markets · Dec 14, 08:42

**「Background」** BP has operated in the North Sea for more than 60 years; the sale, expected to close by the end of next year, ends that presence and makes London-listed Serica the largest publicly owned producer in UK waters.

**「Impact」** Serica&\#x27;s shareholders will take on about $1.3 billion in decommissioning provisions for the acquired assets, while BP retains $2.8 billion in provisions for North Sea assets excluded from the deal.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/92d091a1-c303-4506-a122-774a6aeb3b4c?syn-25a6b1a6=1">BP brings down curtain on six decades in North Sea with $ 3 . 6 bn asset...</a></li>
<li><a href="https://www.bbc.com/news/articles/c9zr5zyk16r5o">BP agrees $ 3 . 6 bn deal to exit North Sea after 60 years</a></li>
<li><a href="https://oilprice.com/Company-News/BP-to-Sell-North-Sea-Business-to-Serica-Energy-for-Up-to-36-Billion.html">BP to Sell North Sea Business to Serica Energy for Up... | OilPrice.com</a></li>

</ul>
</details>

**Tags**: `#BP`, `#Serica`, `#North Sea`, `#oil and gas`, `#M&amp;A`

---

<a id="item-finance-news-3"></a>
### [US stocks suffer broadest selloff in over a year as liquidity thins](https://wallstreetcn.com/articles/3788028) ⭐️ 8.0/10

US stocks suffered their broadest selloff in over a year last week, with the S&amp;P 500 down 3.2% and all 11 sectors falling more than 1% on Thursday, after the Fed raised rates and core CPI hit a 14-month high. Goldman Sachs said trading desks saw no pickup in volume, citing client fatigue.

rss · 华尔街见闻 · Dec 14, 06:36

**「Background」** The decline was the first day since April 2025&\#x27;s tariff shock in which all 11 S&amp;P 500 sectors fell more than 1%, and it was amplified by thin liquidity: futures order book depth was about 38% of its four-year daily average.

**「Impact」** The thin order books mean relatively modest orders can trigger sharp price moves, and options markets are pricing a 2.5% swing for the S&amp;P 500 next week.

**Tags**: `#US equities`, `#market liquidity`, `#deleveraging`, `#Federal Reserve`, `#market breadth`

---

<a id="item-finance-news-4"></a>
### [Foreign selling cuts Korean memory giants&\#x27; KOSPI share to 44.59%](https://wallstreetcn.com/articles/3788025) ⭐️ 8.0/10

Foreign investors sold a net 62.6 trillion won of Samsung Electronics and SK Hynix shares from July to Dec 11, driving their combined KOSPI market cap share to 44.59%, the lowest since May 6 and down from 57.10% on June 25.

rss · 华尔街见闻 · Dec 14, 05:49

**「Background」** The sell-off followed Nscale&\#x27;s Dec 11 decision to pause a US data center project over financing difficulties, which revived AI chip demand concerns, and a 25 bp Fed rate hike that pressured growth stocks.

**Tags**: `#韩国股市`, `#半导体`, `#外资抛售`, `#存储芯片`, `#AI需求`

---

<a id="item-finance-news-5"></a>
### [Japan&\#x27;s Business Sentiment at 30-Year High Bolsters BOJ Rate-Hike Case](https://wallstreetcn.com/articles/3788008) ⭐️ 8.0/10

Japan&\#x27;s large manufacturers&\#x27; sentiment index rose to 27 in December from 24 in September, the highest since 1991 and a seventh straight quarterly gain. The result strengthened market expectations that the Bank of Japan will raise its policy rate to 1.5% on Friday, which would be its third hike this year and the first such annual pace in nearly 40 years.

rss · 华尔街见闻 · Dec 14, 02:51

**「Background」** The Tankan is the BOJ&\#x27;s quarterly survey; its financing conditions index held at 11 and firms&\#x27; five-year inflation expectations stayed at 2.5%, while the yen traded near 161.40 per dollar, supporting a gradual tightening path.

**Tags**: `#日本经济`, `#日本央行`, `#货币政策`, `#制造业景气`, `#短观调查`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Aston Martin ends Ondas deal after staff protests](https://www.theguardian.com/sport/2026/dec/13/aston-martin-end-deal-isreali-drone-maker-ondas-backlash-formula-one) ⭐️ 8.0/10

Aston Martin terminated its commercial and engineering partnership with the Israeli drone maker Ondas on Sunday night, after the Guardian reported that several staff members had quit the Formula One team in protest at the deal. The Florida-based company also holds a multimillion-dollar contract to build attack drones for the Israeli Ministry of Defense. The termination followed the Guardian&\#x27;s revelations that staff had been asked to produce marketing material for Ondas.

rss · The Guardian Sport · Dec 13, 21:27

**「Background」** Aston Martin had partnered with Ondas, a Florida-based technology company that also holds a multimillion-dollar contract to build attack drones for the Israeli Ministry of Defense. The Guardian reported on 13 December 2026 that several staff members had resigned after being asked to produce marketing material for Ondas.

**Tags**: `#Formula One`, `#Aston Martin`, `#Ondas`, `#Israeli drone maker`, `#staff protest`

---

<a id="item-culture-news-2"></a>
### [Harry Kane wins BBC Sports Personality of the Year 2026](https://www.theguardian.com/sport/2026/dec/13/harry-kane-named-bbc-sports-personality-of-the-year-2026-spoty) ⭐️ 8.0/10

Harry Kane was named BBC Sports Personality of the Year 2026 on 13 December, becoming the first male footballer to win the award since 2009. Sprinter Amy Hunt finished as runner-up.

rss · The Guardian Sport · Dec 13, 19:33

**「Background」** The England captain, 33, led his country to the World Cup semi-finals, surpassed Peter Shilton&\#x27;s record of 125 international appearances, and won the Fifa Ballon d&\#x27;Or in the same year.

**Tags**: `#BBC Sports Personality of the Year`, `#Harry Kane`, `#football`, `#England national team`, `#Ballon d&\#x27;Or`

---

<a id="item-culture-news-3"></a>
### [Fred Vasseur resigns as Ferrari team principal](https://www.theguardian.com/sport/2026/dec/14/ferrari-team-principal-fred-vasseur-steps-down) ⭐️ 7.0/10

Fred Vasseur has resigned as Ferrari&\#x27;s team principal and general manager, a move reported on 14 December 2026. The 58-year-old Frenchman, who led the team since the start of 2023, cited personal reasons for his exit. His departure follows a season in which Ferrari finished second in the constructors&\#x27; championship but faced clashes between drivers Lewis Hamilton and Charles Leclerc. Ferrari&\#x27;s Elkann thanked Vasseur for his dedication.

rss · The Guardian Sport · Dec 14, 09:30

**「Background」** Vasseur, 58, had led Ferrari since the start of the 2023 season. The 2026 campaign ended with Ferrari second in the constructors&\#x27; championship but was marked by clashes between drivers Lewis Hamilton and Charles Leclerc.

**Tags**: `#Formula 1`, `#Ferrari`, `#Fred Vasseur`, `#team principal`, `#motorsport`

---
{% endraw %}
