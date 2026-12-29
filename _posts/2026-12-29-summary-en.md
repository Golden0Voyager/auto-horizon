---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 395 items, 31 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy breach: verify collections downloaded since December 7](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 ships record bug fixes and post-quantum response](#item-tech-news-2) ⭐️ 8.0/10
3. [SpaceX Patches Starlink Terminal Vulnerability Same Day, Pays $100k Bounty](#item-tech-news-3) ⭐️ 8.0/10
4. [China&\#x27;s first AI law draft submitted for initial review](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under nginx](#item-tech-news-5) ⭐️ 8.0/10
6. [Morris Worm source code recovered after 38 years](#item-tech-news-6) ⭐️ 7.0/10

**World News**
1. [Trump strikes Havana military sites; Cuba severs ties with US](#item-world-news-1) ⭐️ 10.0/10
2. [US strikes Havana port, Cuba calls attack unjustified](#item-world-news-2) ⭐️ 9.0/10
3. [US strike on Cuban military base confirmed; Havana witnesses report drones](#item-world-news-3) ⭐️ 9.0/10
4. [US strikes Cuban military facility in Havana port](#item-world-news-4) ⭐️ 9.0/10
5. [US precision strike on Havana military facility](#item-world-news-5) ⭐️ 9.0/10
6. [Trump warns US &\#x27;may go all the way&\#x27; after Cuba airstrikes](#item-world-news-6) ⭐️ 9.0/10

**China Domestic News**
1. [China&\#x27;s top legislature reviews first comprehensive AI law](#item-china-news-1) ⭐️ 9.0/10
2. [US strike on Cuban naval base wounds one, Trump says](#item-china-news-2) ⭐️ 8.0/10
3. [China&\#x27;s Golden Grand Outer Ring highway network reaches 26,000 km](#item-china-news-3) ⭐️ 7.0/10
4. [Tianjin issues new points-based household registration rules effective 2027](#item-china-news-4) ⭐️ 7.0/10
5. [Former China Telecom Cloud Network Deputy GM Xu Hong Under Investigation](#item-china-news-5) ⭐️ 7.0/10
6. [Former Nanyang Mayor Lu Hongwei Expelled from Party and Public Office](#item-china-news-6) ⭐️ 7.0/10

**Science and Health News**
1. [First nickel-based Prussian blue analog with nickel at every site](#item-science-news-1) ⭐️ 7.0/10
2. [First high-resolution view of RNA polymerase III recovery after stalling](#item-science-news-2) ⭐️ 7.0/10
3. [First Denisovan forearm bone found in Southwest China cave](#item-science-news-3) ⭐️ 7.0/10
4. [California bars insurers from using DNA data in underwriting](#item-science-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 Support for a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [2026 in six charts: AI correction, oil shock, Fed hikes](#item-finance-news-1) ⭐️ 9.0/10
2. [CSI 300 heads for worst year since pandemic as tech stocks sell off](#item-finance-news-2) ⭐️ 9.0/10
3. [US Stocks Slip as Trump Won&\#x27;t Veto Chip Export Curbs](#item-finance-news-3) ⭐️ 8.0/10
4. [Barclays: Anthropic&\#x27;s compute costs per revenue dollar to rise](#item-finance-news-4) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Luis de la Fuente: from 2013 advert to World Cup glory](#item-culture-news-1) ⭐️ 7.0/10
2. [Chiefs beat 13-1 49ers, reinforcing Shanahan&\#x27;s white whale](#item-culture-news-2) ⭐️ 7.0/10
3. [Tony Popovic exits Socceroos, leaving Football Australia in uncertainty](#item-culture-news-3) ⭐️ 7.0/10
4. [2026 World Cup legacy in US remains hard to measure, Abnos writes](#item-culture-news-4) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy breach: verify collections downloaded since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A supply-chain compromise of Ansible Galaxy, the official registry for Ansible collections, requires organizations to verify the integrity of any collections downloaded since December 7, when the attack occurred. The breach affects users who pulled collections directly or through a mirror or cache. Administrators should audit installed collections and roles, including their versions, paths, sources, and install dates, to identify potentially compromised artifacts.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry for Ansible collections, the packaged roles and modules that users install with the \`ansible-galaxy\` command. Lava&\#x27;s investigation, published December 26, 2026, found that an attacker exploited a zero-day vulnerability to compromise Galaxy&\#x27;s production infrastructure, raising the risk that malicious updates could be distributed through trusted collections.

**「Impact」** DevOps teams that rely on Ansible Galaxy must audit their installed collections and roles, including those fetched through mirrors or caches, to determine whether any artifacts were obtained after December 7 and may be compromised.

**「Community Discussion」** Commenters emphasized the need to audit installed collections and roles, with one noting that package manager repositories are currently at the highest risk of supply-chain compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply chain`, `#ansible`, `#devops`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 ships record bug fixes and post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is released for users and security practitioners with an unprecedented number of bug fixes, including some with security impact, and marks the project&\#x27;s initial response to post-quantum cryptography concerns. In the 2.5 months between openssh-10.6 and 10.7, more changes were committed than in the entirety of 2025. The release removes compression at this layer and begins addressing uncertainty about classical cryptography, especially Finite Field and Elliptic Curve cryptography in 256-bit prime fields.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is the standard open-source implementation of the SSH protocol for secure remote administration and file transfer. The previous release, OpenSSH 10.6, shipped roughly 2.5 months before 10.7, and the project describes the new version as containing an unprecedented number of changes—more than were committed in all of 2025. The release also marks the project&\#x27;s first concrete response to concerns about the long-term viability of classical cryptography, specifically Finite Field cryptography and Elliptic Curve cryptography over 256-bit prime fields, against future quantum computers.

**「Compatibility and security implications for upgraders」** Administrators upgrading to OpenSSH 10.7 should verify that their clients and servers support the new defaults before rollout: the release changes the default ssh-keygen key type to ECDSA P-384 and adds composite ML-DSA-87/P-384 post-quantum signatures, while flagging SSH compression for removal. Older peers that do not support these algorithms may fail to negotiate, and configurations relying on compression will need adjustment. The release also includes an unprecedented number of bug fixes, some with security impact, so upgrading is recommended.

**「Community discussion」** Commenters welcomed the removal of compression, with one noting it &quot;always felt like a violation of separation of concerns&quot; and had &quot;nasty cryptographic implications.&quot; Another asked whether ECDSA nonce reuse is a renewed concern and whether operational guidance such as ensuring VMs use virtio-rng remains relevant, while a third sought a minimal modern OpenSSH configuration to reduce attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://privatebyte.com/blog/openssh-10-7-ecdsa-p384-ml-dsa-87-security-guide">OpenSSH 10.7: ECDSA P-384 Default, ML-DSA-87 &amp; Fixes</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#software release`

---

<a id="item-tech-news-3"></a>
### [SpaceX Patches Starlink Terminal Vulnerability Same Day, Pays $100k Bounty](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

Security researchers presented a talk at the 38th Chaos Communication Congress \(CCC\) detailing a vulnerability in the Starlink user terminal. SpaceX patched the affected TFTP daemon on the same calendar day the report was submitted and paid a $100,000 bug bounty. SpaceX also subsequently hardened the terminal&\#x27;s software stack.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** Starlink user terminals are SpaceX&\#x27;s customer-premises satellite internet devices, and the talk at the Chaos Communication Congress examined a vulnerability in the terminal&\#x27;s firmware.

**「Impact」** Because SpaceX patched the TFTP daemon on the same day the report was submitted, the vulnerability was closed before the CCC talk made it public, so Starlink users were not exposed to a publicly known exploit.

**「Community Discussion」** Commenters highlighted the unusually rapid response: one noted SpaceX fixed the TFTP daemon on the same calendar day the report was submitted, and another reported that SpaceX flew two students to Redmond to harden the rest of the stack with PAC, MDWE, and seccomp. A third commenter questioned why the researchers disclosed to SpaceX rather than to Ukrainian authorities, given Starlink&\#x27;s use in the war.

**Tags**: `#security`, `#Starlink`, `#SpaceX`, `#vulnerability research`, `#embedded systems`

---

<a id="item-tech-news-4"></a>
### [China&\#x27;s first AI law draft submitted for initial review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first comprehensive artificial intelligence law draft, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), was submitted on December 28 to the 14th NPC Standing Committee&\#x27;s 26th session for initial review. The draft has 6 chapters and 81 articles, covering AI development, governance, and international cooperation, while reserving institutional space for industry-specific applications. It establishes an AI coordination mechanism, a full-lifecycle safety risk prevention and control system, tiered classification governance, and a dynamically adaptive regulatory system, and specifies legal liability for failing safety obligations that cause risks or serious consequences. The submission is an initial review, not final enactment, so specific provisions may change before passage.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** This is the first comprehensive AI law in China, and it comes as the country seeks to establish a legal framework for AI development and governance.

**「Compliance implications for AI developers in China」** If enacted, the draft would impose risk-based compliance obligations on AI developers and operators in China through its tiered classification and dynamic regulatory framework, with legal liability for failing to meet safety duties. The reserved institutional space for industry applications also suggests that sector-specific rules may follow, so organizations should monitor the legislative process and prepare for evolving requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草 案 提请全 国 人 大常委会会议初次审议 - 中 国 日报网</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965427194.html">人 工 智 能 法 草 案 提请全 国 人 大常委会会议初次审议 _ 东方财富网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#policy`, `#governance`, `#artificial intelligence`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti Flaw Allows Unauthenticated Admin Creation Under nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability \(CVSS 9.8\) in Cacti versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create a permanent administrator account when nginx passes requests to PHP-FPM without first checking whether the file exists. The issue is tracked as GHSA-qpc4-4j9q-wc9g and has no CVE number or fix release yet; a public proof-of-concept is available. Researchers reproduced the flaw in the lab, but no confirmed attacks have been reported.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** nginx normally hands PHP requests to PHP-FPM only after confirming the requested file exists; when that check is omitted, PHP-FPM&\#x27;s cgi.fix\_pathinfo behavior can let a request resolve to a different script path. Cacti is a widely used open-source network monitoring tool, and this advisory \(GHSA-qpc4-4j9q-wc9g\) describes how that misconfiguration allows an unauthenticated attacker to create a permanent admin account in versions 1.2.0 through 1.2.31.

**「Impact」** Administrators running affected Cacti versions behind such nginx configurations should restrict access, add a file-existence check for PHP locations, or set cgi.fix\_pathinfo=0, and review existing accounts and SNMP strings for signs of compromise. The three mitigations were shown to block the attack in lab reproduction.

**Tags**: `#security`, `#vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-6"></a>
### [Morris Worm source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

The original source code of the 1988 Morris worm has been recovered and released after 38 years, providing a rare historical artifact for malware and internet security research. The code is now available on the Internet Archive, allowing researchers and historians to study the worm&\#x27;s implementation directly. This is a shipped archival release, not a vendor claim or a new technical breakthrough.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris worm, released on November 2, 1988, was a self-replicating program that crashed roughly 6,000 VAX and SUN-3 workstations running Berkeley UNIX, becoming one of the first major internet security incidents. Its original 99-line source code was long considered unavailable to the public, with only a disk on display at the Computer History Museum.

**「Impact」** Researchers and historians can now access the original source code via the Internet Archive, enabling direct study of the worm&\#x27;s implementation and verification of historical accounts of the incident.

**「Community Discussion」** Commenters questioned the provenance of the recovered code, asking whether the author contacted Robert Morris and how the archives were obtained; one noted the article is &quot;AI-bloated&quot; and another asked about FOIA requests to intelligence agencies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://alumni.cornell.edu/cornellians/morris-worm/">The ‘ Morris Worm ’: A Notorious Chapter of the Internet’s Infancy...</a></li>

</ul>
</details>

**Tags**: `#computer security`, `#malware analysis`, `#internet history`, `#source code`, `#vulnerability research`

---

## World News

<a id="item-world-news-1"></a>
### [Trump strikes Havana military sites; Cuba severs ties with US](https://www.rfi.fr/cn/%E7%BE%8E%E6%B4%B2/20261228-%E7%89%B9%E6%9C%97%E6%99%AE%E7%A9%BA%E8%A2%AD%E5%8F%A4%E5%B7%B4%E5%90%8E%E5%A8%81%E8%83%81%E9%87%87%E5%8F%96%E8%BF%9B%E4%B8%80%E6%AD%A5%E5%86%9B%E4%BA%8B%E8%A1%8C%E5%8A%A8-%E5%93%88%E7%93%A6%E9%82%A3%E5%AE%A3%E5%B8%83%E4%B8%8E%E7%BE%8E%E5%9B%BD%E6%96%AD%E4%BA%A4) ⭐️ 10.0/10

US President Donald Trump said on Monday, December 28, that American forces bombed military facilities in Havana early that day to destroy drones and other weapons, calling Cuba a &quot;direct threat&quot; and warning that further military action was possible. Cuban President Miguel Díaz-Canel rejected the US accusations, and the Cuban government announced it is severing diplomatic relations with the United States and has given US diplomats a deadline to leave the country. The strikes and the severing of ties mark a sharp rupture between the two states, though the details of the attack and the deadline for departure have not been independently confirmed.

rss · 法广中文 · Dec 28, 21:23

**「Background」** Cuba, a communist-ruled state, has been a long-standing US adversary, and the two countries have a history of hostility.

**「Cuba severs ties and suspends deportation flights」** Cuba severed diplomatic relations with the United States, ordered U.S. diplomats to leave, and suspended deportation flights after the U.S. strike on Havana, according to UPI and El País. President Miguel Díaz-Canel called the attack &quot;completely unjustified&quot; and said Cuba would take all legitimate measures to protect itself while seeking to prevent a military escalation, Axios reported.

<details><summary>References</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/28/cuba-us-airstrikes-havana-president-response">Cuba&#x27;s president condemns U.S. strikes, warns of military ...</a></li>
<li><a href="https://www.upi.com/Top_News/World-News/2026/12/28/latam-cuba-us-attack-reactions/6491798471991/">Cuba severs diplomatic ties with U.S. after military attack - UPI</a></li>
<li><a href="https://english.elpais.com/international/2026-12-28/cuba-severs-ties-with-the-us-after-military-strike-on-havana.html">Cuba severs ties with the US after military strike on Havana</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military conflict`, `#diplomatic relations`, `#Trump`

---

<a id="item-world-news-2"></a>
### [US strikes Havana port, Cuba calls attack unjustified](https://www.bbc.co.uk/news/videos/ckr553070prvo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

The US military carried out a precision strike on Cuba&\#x27;s Port of Havana in the early hours of Monday, according to BBC World&\#x27;s security correspondent Frank Gardner. President Donald Trump said the strike destroyed a military facility and naval shipyard in the port. Cuba&\#x27;s government said the attack violates international law, and the Cuban president called it &quot;limited&quot; but &quot;completely unjustified.&quot;

rss · BBC World · Dec 28, 14:19

**「US-Cuba relations before the strike」** Days before the strike, President Trump publicly labeled Cuba a &\#x27;failed nation,&\#x27; a designation that preceded the military action and signaled a hardening of US policy toward the island.

**Tags**: `#United States`, `#Cuba`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [US strike on Cuban military base confirmed; Havana witnesses report drones](https://www.bbc.co.uk/news/videos/c6evvem420gro?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

President Donald Trump said the United States carried out a &quot;precision strike&quot; on a Cuban military base, and two witnesses in Havana told AFP they saw drones and heard explosions. One man sleeping in the street said the first impact woke everyone and they saw two drones pass overhead; a woman described drones diving before explosions. The Cuban government condemned the attack as a violation of international law and &quot;completely unjustified&quot;. The witnesses&\#x27; accounts and the Cuban statement are reports; the strike itself was confirmed only by Trump&\#x27;s announcement.

rss · BBC World · Dec 28, 12:07

**「US-Cuba relations context」** The strike comes amid long-standing US-Cuba tensions, including Washington&\#x27;s economic embargo on the island and decades of hostile relations between the two governments.

**「International condemnation and regional fallout」** The strike, the first direct US military action against Cuba since the 1961 Bay of Pigs invasion, drew swift international condemnation as a violation of sovereignty, according to Al Jazeera and CBS News. It followed a year-long US fuel blockade that had already caused a widespread economic and humanitarian crisis on the island, per Wikipedia. Reaction was also immediate across South Florida, where officials and scholars responded to the attack.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>
<li><a href="https://www.cbsnews.com/miami/news/us-cuba-strike-official-responses-12-28-2026/">U.S. strike on Cuba: How leaders, government, institutions ...</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-4"></a>
### [US strikes Cuban military facility in Havana port](https://www.bbc.co.uk/news/videos/cm0llzyw4p6wo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

US President Donald Trump announced that US forces carried out a military precision strike on a military facility and naval shipyard in the Port of Havana, Cuba, in the early hours of Monday, saying it destroyed the facility and all offensive weapons. Cuba had accused the US of &quot;dangerously&quot; presenting the country as a military threat before the attack. The BBC&\#x27;s Security Correspondent Frank Gardner said the strike &quot;hasn&\#x27;t come out of nowhere,&quot; noting the Trump administration had been signaling such action for a while. The strike marks a major escalation in US-Cuba relations, though the details are based on Trump&\#x27;s announcement and have not been independently confirmed.

rss · BBC World · Dec 28, 09:35

**「Background」** US-Cuba relations have been marked by decades of friction, including a long-standing US embargo and the presence of a US naval base at Guantanamo Bay. Ahead of the strike, Cuba accused Washington of &\#x27;dangerously&\#x27; framing the country as a military threat, and the Trump administration had signaled for some time that it was considering military action against Cuban facilities.

**「Global condemnation and legal questions」** Governments and international bodies condemned the US strike on Havana, with Cuba&\#x27;s UN ambassador calling it a violation of international law, according to Al Jazeera. AP analysis said the attack was almost certainly unlawful, though the US has not yet offered a detailed legal justification. The strike destroyed a Cuban drone facility and naval shipyard at the port of Havana, according to NPR.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>
<li><a href="https://www.npr.org/2026/12/28/g-s1-161324/photos-see-aftermath-reaction-us-strikes-cuba">Photos: See the aftermath and reaction to U.S. strikes on Cuba</a></li>
<li><a href="https://apnews.com/article/cuba-us-attack-international-law-self-defense-66c0a0a5470fffeb65057ccc18973f9d">The US strike on Cuba was almost certainly a violation of ...</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#US-Cuba relations`

---

<a id="item-world-news-5"></a>
### [US precision strike on Havana military facility](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

President Donald Trump said the US carried out a precision strike on a military facility in the Port of Havana, Cuba, on Monday, destroying a naval shipyard and what he called an offensive drone and missile program. US officials cited by CBS News said the operation began at 02:00 EST \(07:00 GMT\) and was launched from outside Cuban airspace, with Trump telling Fox News that F-35 fighter jets dropped 32 bombs. Cuba&\#x27;s President Miguel Díaz-Canel said one person was injured in the &quot;limited but completely unjustified&quot; strike, denied that Havana had developed weapons targeting the US, and announced the severance of diplomatic relations with Washington. The extent of the damage remains unclear, and the BBC has not independently verified US claims about the destroyed weapons.

rss · BBC World · Dec 29, 02:58

**「Background」** Washington has escalated pressure on Cuba since the start of the year, when Trump&\#x27;s executive order accused Havana of supporting US adversaries including Russia and Iran, and an oil blockade was imposed. Trump had repeatedly suggested military action to topple Cuba&\#x27;s Communist government before Monday&\#x27;s strike.

**Tags**: `#US-Cuba relations`, `#military strike`, `#Havana`, `#geopolitical escalation`, `#Cuba`

---

<a id="item-world-news-6"></a>
### [Trump warns US &\#x27;may go all the way&\#x27; after Cuba airstrikes](https://www.theguardian.com/world/2026/dec/28/cuba-president-miguel-diaz-canel-accuses-us-unjustified-attack-world-leaders-condemn-strike) ⭐️ 9.0/10

US President Donald Trump warned that the US &\#x27;may go all the way&\#x27; after Monday&\#x27;s airstrikes on Cuba, signalling a possible push to topple the island&\#x27;s communist government, according to The Guardian. Trump said the &\#x27;precision strike&\#x27; launched in the early hours of Monday targeted what he called Cuba&\#x27;s &\#x27;significant&\#x27; offensive drone and missile programme, but he refused to rule out further action if diplomatic solutions fail. Cuban President Miguel Díaz-Canel accused the US of an unjustified attack, and world leaders condemned the strike.

rss · The Guardian World · Dec 29, 00:42

**「US-Cuba relations context」** The United States has maintained a trade embargo against Cuba since 1962, following the 1959 Cuban Revolution that brought a communist government to power in Havana. Relations briefly thawed under President Barack Obama, who restored diplomatic ties in 2015, but were reversed under President Donald Trump, who re-imposed sanctions and re-designated Cuba as a state sponsor of terrorism. The airstrikes mark a dramatic escalation in the long-running US-Cuba confrontation.

**「Global condemnation follows US strikes on Cuba」** World leaders condemned the US airstrikes on Cuba as a violation of international law and sovereignty, with the EU urging rapid de-escalation and China denouncing the action, increasing diplomatic pressure on Washington.

<details><summary>References</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/28/nx-s1-6093984/world-react-us-attack-cuba">World leaders react to U . S . attack on Cuba , predominantly with... : NPR</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pmak43V0VoRk1DMExwdEtqaG5TZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - International reaction to US military strikes on Cuba ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba | Donald... | Al Jazeera</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military strikes`, `#geopolitics`, `#international condemnation`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [China&\#x27;s top legislature reviews first comprehensive AI law](https://www.scmp.com/news/china/politics/article/3379549/chinas-top-legislature-begins-reviewing-first-comprehensive-ai-law) ⭐️ 9.0/10

China&\#x27;s top legislature, the Standing Committee of the National People&\#x27;s Congress, has begun reviewing the country&\#x27;s first comprehensive national artificial intelligence law. The draft, submitted for review, sets out provisions for AI development, governance, and international cooperation while leaving room for the technology&\#x27;s growth and application across industries. The measure is a draft for review, not yet a published rule.

rss · SCMP China · Dec 28, 09:55

**「Background」** China has not previously enacted a comprehensive national law on artificial intelligence, making the draft now under review by the NPC Standing Committee the first such legislation at the national level.

**Tags**: `#AI legislation`, `#National People&\#x27;s Congress`, `#technology governance`, `#China`, `#regulation`

---

<a id="item-china-news-2"></a>
### [US strike on Cuban naval base wounds one, Trump says](https://www.scmp.com/news/china/military/article/3379579/us-attack-cuba-what-where-and-why-it-was-carried-out) ⭐️ 8.0/10

The United States carried out a precision strike on a Cuban naval base in Havana on Monday, wounding one person, US President Donald Trump said in a social media announcement. Trump said the strike destroyed the Military Facility and Naval Shipyard in the Port of Havana, targeting Cuba&\#x27;s &quot;offensive drone and missile programme.&quot; Cuban President Miguel Diaz-Canel confirmed one person was wounded and said the full extent of the damage remained unclear. The attack came nearly a year after a US raid in Caracas that seized Venezuelan leader Nicolas Maduro.

rss · SCMP China · Dec 28, 12:07

**「Prior US raid in Caracas」** The strike follows a US military raid in Caracas nearly a year earlier in which American forces seized Venezuelan leader Nicolas Maduro, a move that sharply raised tensions between Washington and Havana and set the stage for Monday&\#x27;s attack on the Cuban naval base.

**「Impact on Cuba and international relations」** The December 28 strike wounded one person and damaged the naval shipyard and drone facility in Havana, according to Cuban President Miguel Diaz-Canel and US President Donald Trump. The attack followed a year-long US fuel blockade that had already caused a widespread economic and humanitarian crisis in Cuba, and drew international condemnation as a violation of sovereignty and international law.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_United_States_attack_on_Cuba">2026 United States attack on Cuba - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/28/world-reacts-to-us-military-attack-on-cuba">World reacts to US military attack on Cuba - Al Jazeera</a></li>

</ul>
</details>

**Tags**: `#US-Cuba relations`, `#military strike`, `#geopolitics`, `#international security`, `#Cuba`

---

<a id="item-china-news-3"></a>
### [China&\#x27;s Golden Grand Outer Ring highway network reaches 26,000 km](https://www.chinanews.com.cn/gn/2026/12-29/10756499.shtml) ⭐️ 7.0/10

The Ministry of Transport said on December 29, 2026 that about 26,000 km of the &\#x27;Golden Grand Outer Ring&\#x27; highway network has been completed, with less than 1,000 km of the roughly 27,000 km planned route still to be connected. The network links border highways G219 and G331 with coastal highway G228, and the ministry expects overall connection during the 15th Five-Year Plan period \(2026-2030\), with more than 7,000 km of construction and renovation planned. Over 800 km of the remaining sections are under construction, and more than 2,500 km of existing low-standard or aging sections are being upgraded.

rss · 中新网国内 · Dec 29, 04:22

**「Three trunk corridors」** The &\#x27;Golden Grand Outer Ring&\#x27; comprises three national trunk corridors: G228, about 7,400 km from Dandong, Liaoning to Dongxing, Guangxi along the coast; G219, about 10,000 km from Dongxing to Kanas, Xinjiang; and G331, about 9,200 km from Altay, Xinjiang to Dandong. The G331 Jilin section opened in 2025, passing through 10 counties and 216 border villages.

**「Regional and sector effects」** The Baishi Bridge, a control project on the G228 Fujian section, reached main tower capping, and upon completion will remove a structural bottleneck in the Quanzhou Bay core area, linking the route north to the Yangtze River Delta and south to the Guangdong-Hong Kong-Macao Greater Bay Area. The Xitian Mountain extra-long tunnel on G219 is under winter construction and is expected to enable the route to open fully in 2027 as the second tourist corridor across northern and southern Xinjiang after the Duku Highway, with year-round all-weather passage. The G331 Jilin section has connected winter tourism, supporting snow-viewing and ski vacation demand.

**Tags**: `#transportation infrastructure`, `#national highways`, `#border and coastal development`, `#Ministry of Transport`, `#15th Five-Year Plan`

---

<a id="item-china-news-4"></a>
### [Tianjin issues new points-based household registration rules effective 2027](https://www.chinanews.com.cn/gn/2026/12-29/10756485.shtml) ⭐️ 7.0/10

The Tianjin Municipal People&\#x27;s Government has issued the Tianjin Points-Based Household Registration Management Measures, which take effect on January 1, 2027, and remain valid for five years. The measures set eligibility requirements for applicants holding a valid Tianjin residence permit, including an age limit of under 55 for men and under 50 for women, and require unit employees to have paid employee basic pension insurance continuously for one year in Tianjin or cumulatively for three years since the city&\#x27;s residence permit system began on January 1, 2014, with back-payment years, individual payment years, and years transferred from other provinces excluded. For the first time, the rules extend eligibility to workers in new employment forms, such as those registered with platform enterprises in the national and Tianjin occupational injury protection pilot scope who have paid occupational injury protection fees in Tianjin for at least 180 days over the past two years. Applications may be filed online or offline, with unit employees applying through their employers and platform workers applying personally, and the measures prohibit fees and agency handling.

rss · 中新网国内 · Dec 29, 03:50

**「Prior policy context」** Tianjin has operated a residence permit management system since January 1, 2014, which the new measures use as the reference point for counting cumulative social insurance contributions. The new regulation revises the city&\#x27;s points-based household registration framework, which has operated under that system.

**「Direct consequences」** The expansion takes direct effect for platform workers in delivery, ride-hailing, and same-city freight who are registered with pilot platform enterprises, provided they meet pension insurance requirements and have paid occupational injury protection fees in Tianjin for at least 180 days in the past two years. The measures also specify that applicants may settle in a legal stable residence owned by themselves, their spouse, parents, or children, but not in housing with shared ownership with relatives or non-relatives; those without such a residence may use a unit collective household or a designated public employment and talent service agency collective household. Applicants and employers who submit false information or materials will have their application qualification canceled for one year.

**Tags**: `#积分落户`, `#天津`, `#户籍政策`, `#新就业形态`, `#天津市人民政府`

---

<a id="item-china-news-5"></a>
### [Former China Telecom Cloud Network Deputy GM Xu Hong Under Investigation](https://www.chinanews.com.cn/gn/2026/12-29/10756451.shtml) ⭐️ 7.0/10

Xu Hong, former deputy general manager of China Telecom Group&\#x27;s Cloud Network Operations Department, is under disciplinary review and supervisory investigation for suspected serious violations of discipline and law, according to an announcement from the Central Commission for Discipline Inspection and National Supervisory Commission&\#x27;s stationed group at China Telecom and the Inner Mongolia Autonomous Region&\#x27;s discipline inspection commission. The disciplinary review is being conducted by the CCDI/NSC stationed group at China Telecom, while the supervisory investigation is being conducted by the Hulunbuir Municipal Supervisory Commission in Inner Mongolia. The announcement was published on December 29, 2026.

rss · 中新网国内 · Dec 29, 02:45

**「Background」** Xu Hong&\#x27;s case follows the standard anti-corruption oversight framework for central state-owned enterprises, under which the Central Commission for Discipline Inspection and National Supervisory Commission&\#x27;s stationed group at China Telecom conducts disciplinary review while a local supervisory commission, in this case Hulunbuir Municipal Supervisory Commission, handles the supervisory investigation.

**Tags**: `#反腐败`, `#中国电信`, `#国有企业`, `#纪律审查`, `#官方调查`

---

<a id="item-china-news-6"></a>
### [Former Nanyang Mayor Lu Hongwei Expelled from Party and Public Office](https://www.chinanews.com.cn/gn/2026/12-29/10756423.shtml) ⭐️ 7.0/10

The Henan Provincial Commission for Discipline Inspection and Supervision announced on December 29, 2026, that Lu Hongwei, former deputy secretary of the Nanyang Municipal Party Committee and former mayor of Nanyang, had been expelled from the Communist Party of China and dismissed from public office. The commission, acting with approval of the Henan Provincial Party Committee, found that Lu had violated political, organizational, and integrity discipline, engaged in bribery, and continued such conduct after the 18th National Congress of the CPC. His illicit gains were confiscated, and his suspected crimes were transferred to procuratorial organs for review and prosecution.

rss · 中新网国内 · Dec 29, 02:30

**「Background」** Lu Hongwei previously served as deputy secretary of the Nanyang Municipal Party Committee and mayor of the Nanyang Municipal Government. The Henan Provincial Commission for Discipline Inspection and Supervision conducted the investigation into his conduct.

**Tags**: `#anti-corruption`, `#Henan`, `#Nanyang`, `#disciplinary action`, `#official investigation`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [First nickel-based Prussian blue analog with nickel at every site](https://phys.org/news/2026-12-scientists-nickel-based-prussian-blue.html) ⭐️ 7.0/10

Researchers at Kyushu University have synthesized the first Prussian blue analog \(PBA\) whose three-dimensional framework contains nickel ions at every metal site, a structure long thought impossible. In a peer-reviewed study published Dec. 28 in Angewandte Chemie International Edition, the sodium-containing material showed the highest proton conductivity of any reported PBA, making it a candidate solid electrolyte for fuel cells. The result has not yet been independently replicated.

rss · Phys.org · Dec 28, 19:30

**「Background」** Prussian blue analogs are open, cyanide-bridged frameworks in which metal ions occupy lattice sites; chemists had long assumed that a framework with nickel at every site could not form because the resulting Ni-CN-Ni linkages were considered too unstable. The new synthesis challenges that assumption.

**「Impact」** The record proton conductivity, measured in lab tests, is a confirmed material property that could inform solid electrolyte design for fuel cells, though the finding awaits independent replication.

**Tags**: `#materials science`, `#Prussian blue analog`, `#proton conductivity`, `#fuel cells`, `#nickel`

---

<a id="item-science-news-2"></a>
### [First high-resolution view of RNA polymerase III recovery after stalling](https://phys.org/news/2026-12-visualize-essential-cellular-machinery-recovers.html) ⭐️ 7.0/10

Researchers have, for the first time, reconstructed at high resolution how RNA polymerase III — an enzyme essential for transcribing DNA into RNA — recovers after stalling during transcription. The peer-reviewed study, published in Nature Communications by the Margarita Salas Center for Biological Research \(CIB-CSIC\), used cryo-electron microscopy to capture the recovery process step by step. The finding is a mechanistic advance in molecular biology; it is not a clinical trial and does not establish any treatment or diagnostic application.

rss · Phys.org · Dec 28, 17:40

**「Background」** RNA polymerase III is a multi-subunit enzyme that transcribes transfer RNA and 5S ribosomal RNA genes; in yeast, the complex comprises 17 subunits. Stalling during transcription can occur when the enzyme encounters obstacles, and the new work shows how it recovers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RNA_polymerase_III">RNA polymerase III - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#molecular biology`, `#RNA polymerase III`, `#transcription`, `#cryo-electron microscopy`, `#protein structure`

---

<a id="item-science-news-3"></a>
### [First Denisovan forearm bone found in Southwest China cave](https://www.sciencedaily.com/releases/2026/12/261220235624.htm) ⭐️ 7.0/10

Scientists have discovered the first known Denisovan forearm bone in a cave in Southwest China, alongside four other fossils. The bone shows a surprising mix of Neanderthal-like and modern human features, according to a peer-reviewed paleoanthropological study. This is the first direct evidence of Denisovan upper-limb anatomy, providing new clues to how this ancient human lineage lived and adapted.

rss · ScienceDaily · Dec 28, 09:53

**「Background」** Denisovans are an extinct human lineage known from only a handful of fragmentary fossils—mostly teeth and jaw pieces—since their identification from DNA in a Siberian finger bone in 2010. Because no forearm bone had ever been recovered, their upper-limb anatomy remained unknown. This discovery provides the first direct evidence of Denisovan arm structure and extends their known range into Southwest China.

**Tags**: `#paleoanthropology`, `#Denisovan`, `#human evolution`, `#fossil`, `#Southwest China`

---

<a id="item-science-news-4"></a>
### [California bars insurers from using DNA data in underwriting](https://www.statnews.com/2026/12/28/california-safeguarding-genetic-information-act-closes-federal-loophole/?utm_campaign=rss) ⭐️ 7.0/10

California&\#x27;s Safeguarding Genetic Information Act takes effect Jan. 1, 2026, making it illegal for life, long-term care, and non-health disability insurers to use DNA data in underwriting decisions. The law, passed in September, makes California the second state to close major gaps left by federal rules against genetic discrimination.

rss · STAT News · Dec 28, 09:30

**「Background」** Federal rules against genetic discrimination bar health insurers and employers from using DNA data, but they do not cover life, long-term care, or non-health disability insurance. California&\#x27;s new law closes that gap for those products.

**「Impact」** Starting Jan. 1, California residents applying for life, long-term care, or non-health disability insurance cannot have their genetic test results used in underwriting decisions. Insurers selling these products in the state must stop using DNA data for those policies.

**Tags**: `#genetic privacy`, `#health policy`, `#insurance`, `#California`, `#genetic testing`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 Support for a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer from Sand.ai that generates video and stereo audio together; 463.86B of its parameters are routed experts, with 16 routing heads each selecting 8 of 256 experts per token.

**「Solution」** The vLLM-Omni team shards experts by routing head: with 8-way Ulysses, each worker owns two heads and all 512 of their experts, so it can select and combine them locally. An all-to-all exchange sends each token&\#x27;s 16 projected 512-wide vectors to the owning workers, and a second exchange returns the reduced results, keeping the payload to one vector per head per direction. FlashInfer groups token rows by expert and batches the matmuls; switching its routed experts from BF16 to NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB \(48.4%\) while generation time moved only from 113.36 to 111.58 seconds—though each configuration was timed once, so the 1.78s speedup isn&\#x27;t reliable. For attention, Sol-Attn approximates some video interactions with block summaries while keeping audio, text, and reference blocks dense, giving up to 3.55x single-GPU speedup on RTX PRO 6000 at 93,795 tokens; on eight H100s it cut server time from 62.16 to 39.81s for a 4s clip. On Ascend 950, MindIE-SD&\#x27;s EagleQBSA quantizes Q/K to INT8 and V to FP8 and fuses the multi-head MoE into four stages.

**「Takeaway」** The article&\#x27;s core point is that day-0 support for a model this large comes from matching the serving strategy to the model&\#x27;s routing structure—sharding experts by head, batching them in FlashInfer, and reducing expert precision—rather than from a single universal optimization. The authors are honest that the measurements are single-run, audio quality was not scored, and the GPU-count comparison doesn&\#x27;t isolate the speedup from doubling GPUs.

**Tags**: `#MoE diffusion transformer`, `#expert routing`, `#quantization`, `#inference optimization`, `#vLLM-Omni`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 in six charts: AI correction, oil shock, Fed hikes](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

Wall Street&\#x27;s 2026 was defined by an AI-sector correction, an oil shock from the Iran war, and a Federal Reserve rate reversal: the S&amp;P 500 hit a record closing high of 7,818.93 on Oct. 6 before correcting in November, Nvidia ended the year down 24% through Dec. 24, and the Fed lifted its benchmark rate to 4.00%-4.25% with hikes in September and December.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The S&amp;P 500 had rallied more than 20% from its March lows to that October record, while the Iran war that began in late February cut shipping traffic through the Strait of Hormuz by nearly 96% by Dec. 20, and the Fed under new Chair Kevin Warsh hiked rates after inflation stayed above its 2% target.

**「Impact」** U.S. drivers faced higher fuel costs as gasoline rose from $2.98 to $3.98 a gallon by late March, easing to $3.35 by Christmas Eve but still 50 cents above a year earlier, while AI capital-spending concerns weighed on Oracle and CoreWeave even as Anthropic&\#x27;s record IPO and gains in AMD and Micron showed investors still backed some AI names.

**Tags**: `#AI stocks`, `#Federal Reserve`, `#oil prices`, `#S&amp;P 500`, `#geopolitics`

---

<a id="item-finance-news-2"></a>
### [CSI 300 heads for worst year since pandemic as tech stocks sell off](https://www.ft.com/content/170875c3-557b-4b06-a8a9-0150c325d6c0?syn-25a6b1a6=1) ⭐️ 9.0/10

Chinese technology stocks led a broad sell-off, putting the CSI 300 index on track for its largest annual decline since the pandemic, the Financial Times reported.

rss · Financial Times · Dec 29, 01:00

**「Background」** The sell-off extends a broader 2026 slump in Chinese equities, with the CSI 300 down 14% and the MSCI China index down 23%, as tech shares have been pressured by AI restrictions and concerns over oil and rates.

**「Impact」** Investors in Chinese technology shares face steep losses as weak consumer spending keeps many tech companies from turning a profit, even as the global AI boom supports the broader economy.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/world-indices/articles/wall-street-bets-chinese-stock-021552674.html">Wall Street bets on Chinese stock market recovery after bruising...</a></li>
<li><a href="https://menafn.com/1111724700/Chinese-Stocks-Slide-As-Tech-Selloff-Deepens-On-AI-Restrictions">Chinese Stocks Slide As Tech Selloff Deepens On AI Restrictions</a></li>
<li><a href="https://www.scmp.com/business/china-business/article/3369040/mainland-chinese-stocks-hit-13-month-low-tech-sell-hong-kong-market-holds">Mainland Chinese stocks hit 13-month low on tech sell - off as Hong...</a></li>
<li><a href="https://www.theguardian.com/world/2026/oct/27/chinese-markets-lose-trillions-ai-race-beijing">Chinese markets lose trillions as race for AI supremacy with ...</a></li>
<li><a href="https://www.cnn.com/2026/10/30/markets/china-ai-stocks-selloff-intl-hnk">Why isn’t China’s AI and tech boom saving its stock markets?</a></li>

</ul>
</details>

**Tags**: `#Chinese equities`, `#tech sell-off`, `#CSI 300`, `#market disruption`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [US Stocks Slip as Trump Won&\#x27;t Veto Chip Export Curbs](https://www.bloomberg.com/news/articles/2026-12-28/us-stock-futures-drop-as-china-curbs-cuba-strike-hit-sentiment) ⭐️ 8.0/10

US stocks slipped on Monday after President Donald Trump said he would not veto new legislation restricting China&\#x27;s access to AI chips, while a US attack on a Cuban naval shipyard added to geopolitical concerns.

rss · Bloomberg Markets · Dec 28, 09:37

**「Background」** President Trump said he will not sign the MATCH Act, which would compel foreign companies to curb sales to China of machinery used to make AI chips, but will let it become law on Jan. 1, reversing his earlier opposition. Separately, the U.S. struck a naval shipyard in Havana, and Cuba severed diplomatic ties with Washington.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/article/trump-wont-sign-chip-export-control-bill-saying-it-does-serious-damage-to-us-china-relations-221512574.html?fr=sycsrp_catchall">Trump won&#x27;t sign chip export control bill, saying it &#x27;does ...</a></li>
<li><a href="https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d">Trump won&#x27;t sign chips export control bill but it will become ...</a></li>
<li><a href="https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-trump-strike-intl-hnk">Cuba latest: US attacks Cuba with airstrikes on Havana shipyard</a></li>

</ul>
</details>

**Tags**: `#US stocks`, `#semiconductors`, `#export controls`, `#geopolitics`, `#China`

---

<a id="item-finance-news-4"></a>
### [Barclays: Anthropic&\#x27;s compute costs per revenue dollar to rise](https://wallstreetcn.com/articles/3789090) ⭐️ 8.0/10

Barclays estimates Anthropic&\#x27;s compute cost per $1 of revenue will rise to $1.17 in Q1 2027 from $0.99 in Q4 2026, even as it forecasts revenue growing to $137.1B in 2027 from $52.6B in 2026.

rss · 华尔街见闻 · Dec 29, 04:00

**「Background」** Anthropic&\#x27;s revenue is mostly usage-based, and it has $900.9B in committed compute and data-center spending, with only $13.8B in locked-in customer revenue as of Sept 30.

**Tags**: `#Anthropic`, `#AI industry`, `#cash burn`, `#competition`, `#Barclays`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Luis de la Fuente: from 2013 advert to World Cup glory](https://www.theguardian.com/football/2026/dec/28/spain-head-coach-luis-de-la-fuente-football-interview) ⭐️ 7.0/10

In a Guardian interview published on 28 December 2026, Spain coach Luis de la Fuente reflected on his journey from unemployment in 2013, when a small newspaper advert and a chance breakfast encounter set him on the path to winning the 2026 World Cup. The piece, by Sid Lowe, opens with de la Fuente greeting former colleague Santi Denia at Spain&\#x27;s training base, past the six kilos of gold brought back from America.

rss · The Guardian Sport · Dec 28, 21:00

**「Context」** De la Fuente was unemployed in 2013 when a small newspaper advert and a chance breakfast encounter led to a role with Spain&\#x27;s federation, the start of a path that culminated in the 2026 World Cup title.

**Tags**: `#football`, `#Spain national team`, `#Luis de la Fuente`, `#World Cup 2026`, `#Sid Lowe`

---

<a id="item-culture-news-2"></a>
### [Chiefs beat 13-1 49ers, reinforcing Shanahan&\#x27;s white whale](https://www.theguardian.com/sport/2026/dec/28/kyle-shanahan-san-francisco-49ers-kansas-city-chiefs) ⭐️ 7.0/10

The 13-1 San Francisco 49ers, the NFL&\#x27;s best team by DVOA, lost to the Kansas City Chiefs at Arrowhead Stadium on Sunday. The 49ers had led the league in time with the scoring advantage \(584.9 of 840 clock minutes, 69.6%\) and had outgained opponents in all 14 games, the longest such streak in NFL history, with Brock Purdy the MVP favorite and Fred Warner the Defensive Player of the Year favorite. The defeat reinforces Kansas City&\#x27;s hold over coach Kyle Shanahan, who has lost two Super Bowls to the Chiefs.

rss · The Guardian Sport · Dec 28, 09:13

**「Background」** Kansas City has beaten Shanahan&\#x27;s 49ers in two Super Bowls — Super Bowl LIV after the 2019 season and Super Bowl LVIII after the 2023 season — establishing the Chiefs as the opponent that has repeatedly ended San Francisco&\#x27;s championship hopes. Sunday&\#x27;s loss at Arrowhead was the latest chapter in that rivalry.

**Tags**: `#NFL`, `#San Francisco 49ers`, `#Kansas City Chiefs`, `#Kyle Shanahan`, `#Brock Purdy`

---

<a id="item-culture-news-3"></a>
### [Tony Popovic exits Socceroos, leaving Football Australia in uncertainty](https://www.theguardian.com/football/blog/2026/dec/29/socceroos-tony-popovic-exit-football-australia-uncertainty) ⭐️ 7.0/10

Tony Popovic has left the Socceroos head coach role, with his contract expiring in March rather than after the postponed 2027 Asian Cup. Football Australia now faces uncertainty as it seeks a homegrown replacement, with Popovic&\#x27;s expected return to clubland leaving the federation needing to be decisive. The Asian Cup was postponed to December 2027, creating a leadership vacuum for the national team.

rss · The Guardian Sport · Dec 28, 14:00

**「Contract and tournament context」** Popovic&\#x27;s contract was extended on the eve of the World Cup to lead Australia&\#x27;s men into the tournament, but the agreement was set to end in March rather than after the continental showpiece, and the Asian Cup has been postponed to December 2027.

**「Leadership vacuum for Football Australia」** Tony Popovic&\#x27;s resignation to take a club role leaves Football Australia without a national team coach at a critical juncture, with the federation now searching for a replacement ahead of the Asian Cup in December 2027. The timing of the exit—after the 2026 World Cup and with the continental tournament postponed—means the next appointment will directly shape the Socceroos&\#x27; preparation for that event, and FA&\#x27;s stated pursuit of a homegrown candidate narrows the field.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/football/2026/dec/28/tony-popovic-socceroos-coach-successor-search-begins-football">Tony Popovic steps down to leave FA scrambling to... | The Guardian</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-28/socceroos-tony-popovic-departs-as-coach-australia-football/107540028">Tony Popovic departs as Socceroos coach to chase opportunity in...</a></li>

</ul>
</details>

**Tags**: `#Socceroos`, `#Tony Popovic`, `#Football Australia`, `#Australian football`, `#coaching change`

---

<a id="item-culture-news-4"></a>
### [2026 World Cup legacy in US remains hard to measure, Abnos writes](https://www.theguardian.com/football/2026/dec/28/in-the-us-the-2026-world-cup-already-feels-like-little-more-than-a-moment-in-time) ⭐️ 6.0/10

In a Guardian essay published on December 28, 2026, Alexander Abnos reflects on the 2026 World Cup&\#x27;s legacy in the United States, drawing on personal memories and mementos from the tournament. He describes watching England v Mexico in a crowded Seattle bar, collecting grass clippings from Seattle Stadium, BC Place, and New York/New Jersey Stadium, and fielding questions from previously uninterested friends. He writes that he believes a cadre of new soccer fans was created, but that their impact on the game in the country is hard to see just yet. The piece is an opinion and reflection, not a report of a new development or result.

rss · The Guardian Sport · Dec 28, 18:00

**「Background」** The 2026 World Cup was co-hosted by the United States, Canada, and Mexico, and took place in the summer of 2026. Alexander Abnos covered the tournament for The Guardian, including matches in Seattle, Vancouver, and the New York/New Jersey area. His essay, published on 28 December 2026, reflects on the event&\#x27;s legacy in the US.

**「World Cup&\#x27;s lasting US impact remains unproven」** The 2026 World Cup, which Spain won on July 19, drew a record 3.6 million attendees, according to a social media roundup, and US Soccer&\#x27;s chief commercial officer, David Wright, called it &quot;the biggest moment in the history of soccer in the United States.&quot; The essay&\#x27;s author, Alexander Abnos, however, says the lasting effect on American fandom is not yet measurable, writing that he believes a cadre of new fans was created but their impact &quot;is hard to see just yet.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_FIFA_World_Cup">2026 FIFA World Cup - Wikipedia</a></li>
<li><a href="https://sports.yahoo.com/video/2026-world-cup-biggest-moment-181420147.html">2026 World Cup : This is the &#x27;biggest moment&#x27; in U . S . soccer history</a></li>
<li><a href="https://www.tiktok.com/discover/usa-has-the-third-fan-base-of-the-world-cup">Usa Has The Third Fan Base of The World Cup | TikTok</a></li>

</ul>
</details>

**Tags**: `#soccer`, `#2026 World Cup`, `#US soccer`, `#cultural impact`, `#Alexander Abnos`

---
{% endraw %}
