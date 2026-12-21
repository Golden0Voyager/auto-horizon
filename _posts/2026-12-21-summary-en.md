---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

{% raw %}
> From 313 items, 31 important content pieces were selected

---

**Technology News**
1. [Gemini chat title exposure fixed after 70 days, $31,337 bounty](#item-tech-news-1) ⭐️ 8.0/10
2. [Inner Mongolia datacenter commitments hit ~34GW, far above prior estimates](#item-tech-news-2) ⭐️ 8.0/10
3. [Emby subtitle conversion flaw allows unauthenticated remote code execution](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepSeek&\#x27;s 3FS: Open-Source High-Performance Distributed Filesystem](#item-tech-news-4) ⭐️ 7.0/10
5. [TypeScript&\#x27;s Content Mapper API promises type-safe data access](#item-tech-news-5) ⭐️ 7.0/10
6. [17-year-old macOS HFS compression flag bug analyzed](#item-tech-news-6) ⭐️ 7.0/10
7. [China&\#x27;s MSS discloses Optimizely supply-chain attack on 178 sites](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI study: Codex users often can&\#x27;t tell what the agent did](#item-tech-news-8) ⭐️ 7.0/10

**World News**
1. [Ukrainian strikes halt rail traffic on Kerch Bridge to Crimea](#item-world-news-1) ⭐️ 8.0/10
2. [Niger expels Mahamid Arabs; thousands flee to Nigeria](#item-world-news-2) ⭐️ 8.0/10
3. [Cuba&\#x27;s UN envoy says ready for dialogue with US amid military threats](#item-world-news-3) ⭐️ 8.0/10
4. [Russian drone attacks on Black Sea shipping surge near NATO coast](#item-world-news-4) ⭐️ 8.0/10
5. [Japan approves record defense budget, citing regional threats](#item-world-news-5) ⭐️ 8.0/10
6. [Hezbollah mass protest in Beirut turns deadly amid disarmament standoff](#item-world-news-6) ⭐️ 7.0/10

**China Domestic News**
1. [Former National Cultural Heritage Administration Deputy Director Hu Bing Under Investigation](#item-china-news-1) ⭐️ 8.0/10
2. [Former Agricultural Development Bank official Du Xiaoli expelled from party and public office](#item-china-news-2) ⭐️ 7.0/10
3. [Former Inner Mongolia Bank chairman Hong Shaoping expelled from party, public office](#item-china-news-3) ⭐️ 7.0/10
4. [Former Southwest Securities executive Peng Shibin expelled for corruption](#item-china-news-4) ⭐️ 7.0/10
5. [Former Anhui Inspection Commissioner Liu Yun Under Investigation](#item-china-news-5) ⭐️ 7.0/10
6. [Sichuan recovers 4.16 billion yuan in medical insurance fund crackdown](#item-china-news-6) ⭐️ 7.0/10

**Science and Health News**
1. [Senate passes health package, confirms surgeon general](#item-science-news-1) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s 2027 GDP Growth Forecast at 4.5%-4.8% at Annual Economic Conference](#item-finance-news-1) ⭐️ 8.0/10
2. [China issues new rules to classify elderly care institutions and improve price transparency](#item-finance-news-2) ⭐️ 8.0/10
3. [China sets deadlines to clear local hidden debt by 2028, exit financing platforms by 2027](#item-finance-news-3) ⭐️ 8.0/10
4. [China approves 700 national standards across high-tech, safety, and consumer sectors](#item-finance-news-4) ⭐️ 8.0/10
5. [Brad Jacobs, CKX Lands Near $1.5 Billion Private Placement](#item-finance-news-5) ⭐️ 7.0/10

**Culture, Society and Sports**
1. [Ellyse Perry becomes Australia&\#x27;s all-time leading run-scorer](#item-culture-news-1) ⭐️ 9.0/10
2. [Dunesday weekend sets US box office record with $465m](#item-culture-news-2) ⭐️ 9.0/10
3. [Manchester United bottom at Christmas after Arsenal defeat](#item-culture-news-3) ⭐️ 7.0/10
4. [Root urges England to build on 218-run Test win](#item-culture-news-4) ⭐️ 7.0/10
5. [Haney unifies welterweight titles, calls out Garcia](#item-culture-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gemini chat title exposure fixed after 70 days, $31,337 bounty](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

A researcher documented an authorization flaw in Google Gemini that exposed every user&\#x27;s chat titles through a live feed; Google fixed it after 70 days and paid a $31,337 bug bounty. The flaw affected all Gemini users, and the fix was shipped after the 70-day window.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** Earlier Horizon coverage reported that Google marked the Gemini chat-title exposure bug as fixed on November 19, and that researcher Paul Koeck&\#x27;s write-up identified Gemini&\#x27;s task-update stream as the mechanism exposing chat titles and identifiers.

**「Impact on organizations」** Organizations using Gemini should verify with their Google account representatives whether corporate or VPC-hosted accounts were included in the exposed live feed, since the write-up does not clarify the scope. The 70-day window before the fix means any chat titles exposed during that period should be treated as potentially compromised.

**「Community Discussion」** Commenters questioned whether the exposure affected only consumer Gemini accounts or also corporate/VPC deployments, and argued the $31,337 bounty was low for a vulnerability that could have caused a PR crisis.

<details><summary>References</summary>
<ul>
<li>How I Got a Live Feed of Everyone’s Gemini Chat Titles | Paul Koeck</li>
<li>Gemini chat titles leaked across accounts through Punctual task updates | LavX News</li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#Google Gemini`, `#vulnerability`, `#AI`

---

<a id="item-tech-news-2"></a>
### [Inner Mongolia datacenter commitments hit ~34GW, far above prior estimates](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis on-the-ground reporting and its China Datacenter Model show Inner Mongolia&\#x27;s committed datacenter capacity reached ~34GW as of November, far above the 12.5GW figure previously cited for Ulanqab alone in June. Of the 34GW commitment, ~4GW is delivered, ~4GW is under construction, and ~7GW has an announced construction timeline, with live capacity expected to triple between 2026 and 2028. Ulanqab&\#x27;s datacenter power use has grown about 6x since 2024, consuming ~9% of the city&\#x27;s electricity, with rack utilization above 65% and the implied load ratio rising from ~60% in 2025 to ~80% in August 2026. Power delivery, not generation, is the binding constraint: dedicated infrastructure paired with renewables is planned to support 7.6GW of load at full buildout, and 2027 is expected to be a tight year.

rss · Semianalysis · Dec 20, 05:34

**「Earlier reporting」** SemiAnalysis previously reported on Envision&\#x27;s 800MW campus, one of the largest single datacenter sites in China, and the most widely cited capacity figure for Ulanqab was 12.5GW as of June.

**「Power delivery is the bottleneck」** Power delivery, not generation, is the binding constraint for Inner Mongolia&\#x27;s datacenter buildout: the dedicated infrastructure being built to serve each cluster&\#x27;s core is designed to support 7.6GW of datacenter load at full buildout, while committed capacity stands at ~34GW, so 2027 is expected to be a tight year and further expansion is needed to serve the full commitment. This matters for operators and AI developers planning capacity there, including reported plans such as DeepSeek&\#x27;s Huawei chip order for a new Inner Mongolia data centre \(Bloomberg, unconfirmed\), because the practical limit is getting power to campuses, not the availability of power itself.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/deepseek-huawei-ai-chip-order-data-centre">DeepSeek plans large Huawei chip order for new Inner Mongolia data ...</a></li>

</ul>
</details>

**Tags**: `#datacenter`, `#AI infrastructure`, `#China`, `#power capacity`, `#GPU demand`

---

<a id="item-tech-news-3"></a>
### [Emby subtitle conversion flaw allows unauthenticated remote code execution](http://4.10.2.0/) ⭐️ 8.0/10

GitHub&\#x27;s security advisory discloses that Emby Server&\#x27;s unauthorized subtitle conversion interface lets attackers inject parameters into ffmpeg. On Emby Server 4.10.2.0, a verified credential-free exploit chain abuses the built-in AC-4 decoder to cause a heap out-of-bounds write, enabling arbitrary file creation or truncation and control-flow hijack. The chain resets configuration to enter the setup wizard, grants administrator access, and executes code as the service user. Any deployment reachable over HTTP is affected.

telegram · zaihuapd · Dec 20, 11:18

**「Background」** Emby Server uses ffmpeg to convert and stream media on the fly, including subtitle processing; the advisory&\#x27;s tested affected release is 4.10.2.0, and later builds 4.10.3.0 and 4.11.0.26 Beta are listed as available.

**「Impact」** Operators of any HTTP-accessible Emby Server should treat the instance as potentially compromised because the exploit requires no credentials and can execute code as the service user; restrict network exposure until a patched release is confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.videohelp.com/software/Emby">Emby Server 4 . 10 .3.0 / 4.11.0.26 Beta Download Free - VideoHelp</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#remote code execution`, `#Emby`, `#ffmpeg`

---

<a id="item-tech-news-4"></a>
### [DeepSeek&\#x27;s 3FS: Open-Source High-Performance Distributed Filesystem](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek&\#x27;s 3FS is an open-source high-performance distributed filesystem for AI workloads, available on GitHub. It uses FoundationDB extensively for distributed metadata storage. The repository was first published two years ago, and this Hacker News submission highlights its continued relevance for AI infrastructure and software engineering.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background」** DeepSeek&\#x27;s 3FS is a high-performance distributed filesystem designed for AI training workloads, and it uses FoundationDB for distributed metadata storage.

**「Impact」** For teams considering 3FS, operating a distributed filesystem at scale can require dedicated expertise and significant cost, as one commenter notes by comparing it to IBM GPFS.

**「Community Discussion」** Commenters debate the project&\#x27;s performance, with one noting that the throughput appears low relative to the theoretical underlying storage capacity, while another points out the repository was published two years ago and questions the cleared commit history.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50979897">3 FS : High Performance Distributed Filesystem | Hacker News</a></li>
<li><a href="https://www.foundationdb.org/">FoundationDB | Home</a></li>

</ul>
</details>

**Tags**: `#distributed filesystem`, `#AI infrastructure`, `#storage`, `#open source`, `#performance`

---

<a id="item-tech-news-5"></a>
### [TypeScript&\#x27;s Content Mapper API promises type-safe data access](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

TypeScript&\#x27;s new Content Mapper API, announced in a recent essay, promises type-safe data access across SQL, GraphQL, JSON, and other formats. The proposal could reduce reliance on ORMs and give AI tools a stronger verification loop, but the implementation details and availability are not yet specified.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** Horizon&\#x27;s earlier digest reported Content Mappers as a first-party plugin system built directly into tsc for typing non-TS files such as SQL, CSS Modules, Vue, and GraphQL \(tool-1-1\). A subsequent summary noted that TypeScript 7.1&\#x27;s Content Mapper plugins let the compiler and editors type-check imported SQL, Vue, TOML, GraphQL and other non-TS files via external JSON-RPC processes \(tool-1-3\).

**「Developer impact」** Commenters on Hacker News suggest the SQL mapper could make much of the ORM layer unnecessary, and the strict type system gives AI coding assistants a verification loop for type changes across the codebase. Developers evaluating the API should check whether its type-safe SQL, GraphQL, and JSON mappers cover their existing data-access patterns before replacing ORMs.

**「Community discussion」** Commenters note that a similar API already exists for Java via Manifold, and some argue the SQL mapper could make many ORMs unnecessary. Others caution that global shared typing is an anti-pattern when contexts differ, and one commenter suggests the real value may be in enabling AI tools rather than human developers.

<details><summary>References</summary>
<ul>
<li>TypeScript&#x27;s new Content Mapper API is a big deal</li>
<li>TypeScript 7.1&#x27;s Content Mapper plugins let… · Deniz Genc</li>
<li><a href="https://vibefather.ai/learn/typescript">TypeScript Explained: Static Types for AI Coding · VibeFather</a></li>
<li><a href="https://www.matthewswong.com/en/blog/go-typescript-ai-assisted-coding/index.md">matthewswong.com/en/blog/go- typescript - ai -assisted-coding/index.md</a></li>

</ul>
</details>

**Tags**: `#TypeScript`, `#API`, `#type-safety`, `#SQL`, `#ORM`

---

<a id="item-tech-news-6"></a>
### [17-year-old macOS HFS compression flag bug analyzed](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A 17-year-old macOS filesystem bug related to HFS compression flags and transparency issues has been analyzed. The analysis examines how the &\#x27;compressed&\#x27; flag interacts with file transparency, and the bug has persisted for 17 years.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** HFS+ compression relies on the UF\_COMPRESSED flag, and install\(1\) was never updated to accommodate that flag when it was introduced, so the bug has existed for about 17 years. When install -C compares a source and destination that are identical, it can clear UF\_COMPRESSED from an HFS-compressed file, leaving the file appearing empty.

**「Impact」** Developers using certain POSIX file APIs may find HFS compressed file flag manipulation is not transparent; jonhohle reports being told that flag changes must be done in a compatible way.

**「Community Discussion」** Commenters disagree about the root cause: lysium argues the bug lies in the filesystem allowing the &\#x27;compressed&\#x27; flag to be cleared without decompressing, while dutchvanderlind criticizes Apple for keeping the resource-fork style HFS compression method intact during the APFS transition. jonhohle reports being told that flag manipulation must be done in a compatible way.

<details><summary>References</summary>
<ul>
<li>A 17 year old macOS bug</li>
<li>17-year-old macOS install -C bug can make HFS-compressed files appear empty | LavX News</li>

</ul>
</details>

**Tags**: `#macOS`, `#filesystem`, `#HFS`, `#APFS`, `#bug`

---

<a id="item-tech-news-7"></a>
### [China&\#x27;s MSS discloses Optimizely supply-chain attack on 178 sites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

China&\#x27;s Ministry of State Security disclosed a supply-chain attack in which attackers exploited an Optimizely vulnerability to inject malicious code into the official websites of 178 institutions, including BBC, CNN, HSBC, Zoom, and IKEA. The ministry said the victims&\#x27; servers were not breached; the malicious script was distributed through Optimizely&\#x27;s official CDN alongside normal resources, and the payload was rewritten 26 times on the day of the incident. On-chain records show the attacker&\#x27;s wallet received multiple cryptocurrency payments, but the number of bank card numbers and login credentials that reached attacker servers remains unclear.

telegram · zaihuapd · Dec 20, 03:02

**「Background」** Optimizely is a website optimization platform that injects JavaScript into client sites to run A/B tests and personalization campaigns. In a CDN-based supply-chain attack, the compromise occurs at the platform&\#x27;s content delivery layer rather than on the victim&\#x27;s own servers, so malicious scripts are served alongside legitimate resources from the platform&\#x27;s official CDN, making the injection harder for individual sites to detect.

**「Impact on affected organizations and visitors」** On 16 November 2026, visitors to 178 organizations&\#x27; websites—including BBC, CNN, Zoom, HSBC, Salesforce, and IKEA—loaded malicious JavaScript delivered through Optimizely&\#x27;s official CDN, even though none of the victim servers were breached. The attack turned Optimizely&\#x27;s Web Experimentation snippets into a malware channel, and because the payload was rewritten 26 times that day, the number of stolen credentials remains unknown. Organizations using Optimizely should audit their snippets for malicious JavaScript; the vulnerability class, CWE, and OWASP mapping can help identify exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://synctric.io/blog/optimizely-supply-chain-attack">Optimizely Supply Chain Attack : Is Your Website Next? | Synctric</a></li>
<li><a href="https://ebuildersecurity.se/en/cyber-news/optimizely-supply-chain-attack-malware-178-websites/">Optimizely Supply Chain Attack Serves Malware on 178 Websites</a></li>
<li><a href="https://derscanner.com/blog/optimizely-attack-third-party-javascript">Optimizely Attack : How a Trusted Script Hit 178 Websites | DerScanner</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#supply-chain attack`, `#Optimizely`, `#CDN`, `#malware injection`

---

<a id="item-tech-news-8"></a>
### [OpenAI study: Codex users often can&\#x27;t tell what the agent did](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI&\#x27;s study &quot;Staying in the loop&quot; quizzed 94 researchers with 540 multiple-choice questions about their recent Codex sessions, and they answered correctly only 45% of the time while saying they did not know what the agent did in 43% of cases. The research analyzed 150,000 internal context windows from April to November and found that Codex&\#x27;s final answers mentioned fewer than half of the design decisions made during the sessions. OpenAI says many of the experimental risks were low and that important results receive extra checks, but the low quiz accuracy highlights a concrete transparency gap for developers relying on the agent&\#x27;s output.

telegram · zaihuapd · Dec 20, 16:56

**「Codex and the oversight challenge」** Codex is OpenAI&\#x27;s AI coding agent that autonomously edits codebases. The research &quot;Staying in the loop&quot; addresses whether human developers can effectively supervise such agents, a central concern as AI agents take on more autonomous software engineering work.

**「Impact」** For developers using Codex, the study suggests that reading the agent&\#x27;s final answer may not be enough to verify what it actually did, so they may need to inspect the full session context or add their own checks before trusting the result. OpenAI&\#x27;s statement that important results receive extra checks does not remove the need for human oversight in routine cases.

**Tags**: `#AI Agent`, `#OpenAI`, `#Codex`, `#AI 安全`, `#人机协作`

---

## World News

<a id="item-world-news-1"></a>
### [Ukrainian strikes halt rail traffic on Kerch Bridge to Crimea](https://www.bbc.co.uk/news/articles/cxnvvyqjeldzo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Ukraine&\#x27;s military said a multi-stage overnight strike on the Kerch Bridge, which links Russia to occupied Crimea, has completely halted rail traffic to the peninsula. The Ukrainian General Staff reported more than 20 hits on the bridge&\#x27;s railway section, including several FP-5 Flamingo missiles striking the arch column&\#x27;s junction, while the Russian-installed head of Crimea, Sergey Aksyonov, said more than 200 drones and missiles were launched in the raid. Services across the bridge have been suspended pending inspections. The attack follows a drone strike that temporarily stopped rail crossings on Friday and last month&\#x27;s destruction of a road section and one arch of the 19km bridge.

rss · BBC World · Dec 20, 22:19

**「Background」** Russia annexed Crimea in 2014 and President Vladimir Putin opened the 19km Kerch Bridge in 2018, making it a key artery for moving troops, fuel and weapons between Crimea and southern Ukraine. Last month&\#x27;s Ukrainian attack, on 16-17 November, destroyed a road section and one of the bridge&\#x27;s two arches, and Friday&\#x27;s drone strike temporarily halted rail crossings. Since then, Russia has increasingly relied on a land route through partially occupied Donetsk and Zaporizhzhia, despite Ukrainian attacks on truck convoys.

**「Impact」** The Washington-based Institute for the Study of War said Ukraine&\#x27;s ongoing strike campaign has severely degraded Russia&\#x27;s ground lines of communication in southern occupied Ukraine that supply Crimea via land and sea routes. With rail traffic halted, Russia&\#x27;s ability to move troops, fuel and weapons to Crimea depends more on the land route through Donetsk and Zaporizhzhia, which Ukraine has also targeted, and on shipping in the Sea of Azov, which has faced sustained raids since the summer.

**Tags**: `#Ukraine`, `#Russia`, `#Crimea`, `#military conflict`, `#infrastructure`

---

<a id="item-world-news-2"></a>
### [Niger expels Mahamid Arabs; thousands flee to Nigeria](https://www.aljazeera.com/news/2026/12/21/why-mahamid-arabs-are-fleeing-niger-for-nigeria?traffic_source=rss) ⭐️ 8.0/10

Niger has ordered members of the Mahamid Arab ethnic minority to leave the country by December 31, prompting nearly 13,000 people to cross into Yobe State, Nigeria, according to the Yobe State government. The UN refugee agency warned on December 17 that the expulsion and withdrawal of passports and identity cards could leave thousands stateless, with preliminary UNHCR figures showing at least 14,759 Mahamid Arabs have fled to Nigeria and Chad. Nigerien authorities say the expulsions target individuals accused of arms trafficking and threats to peace, allegations the community denies.

rss · Al Jazeera · Dec 21, 00:10

**「Background」** The Mahamid Arabs are a traditionally nomadic herding community with historical ties to Chad and Sudan; many settled in Niger&\#x27;s Diffa region in the 1970s and 1980s, fleeing drought and conflict in Chad. In October 2006, then-President Mamadou Tandja announced plans to deport thousands to Chad but suspended the operation after intervention by neighbouring countries. The current expulsion order follows Niger&\#x27;s military rule since July 2023 and years of armed-group violence in the region.

**「Impact」** The expulsion risks leaving thousands stateless, as Niger has withdrawn passports and identity cards, which can block access to education, healthcare and employment. In Nigeria, a preliminary Yobe State assessment found most arrivals in informal settlements or open spaces with limited water and shelter, while the Nigeria Immigration Service said the families entered seeking asylum and that Nigeria has obligations under international and domestic law to assist them. Nigerian security agencies said on December 15 they had identified no &\#x27;terrorists&\#x27; among the arrivals, though border communities have voiced security concerns.

**Tags**: `#Niger`, `#Nigeria`, `#forced displacement`, `#statelessness`, `#humanitarian crisis`

---

<a id="item-world-news-3"></a>
### [Cuba&\#x27;s UN envoy says ready for dialogue with US amid military threats](https://www.aljazeera.com/news/2026/12/20/cuba-ready-for-dialogue-ambassador-to-un-says?traffic_source=rss) ⭐️ 8.0/10

Cuba&\#x27;s UN ambassador, Ernesto Soberon Guzman, said on Sunday that Havana is ready for dialogue with Washington on equal footing and without interference, to avoid a military confrontation. His remarks came as the Pentagon declined to deny reports of a US troop buildup at Guantanamo Bay and as President Donald Trump said &quot;something very dramatic and positive&quot; would happen in Cuba within two years. Cuban President Miguel Diaz-Canel warned parliament on Saturday that an invasion would bring &quot;hell on earth,&quot; while Secretary of State Marco Rubio said the US would do &quot;everything we can&quot; to accelerate change in Cuba. The US has escalated pressure since January, when its forces abducted Venezuelan President Nicolas Maduro and killed 32 Cuban soldiers assigned to Caracas.

rss · Al Jazeera · Dec 20, 17:46

**「Prior US pressure and January operation」** The Trump administration has long threatened military action against Cuba, which hosts a US naval base at Guantanamo Bay. Pressure has escalated since January, when US forces killed 32 Cuban soldiers during an operation that abducted then-Venezuelan President Nicolas Maduro, a close Cuban ally, and brought him to New York to face charges.

**Tags**: `#Cuba`, `#United States`, `#geopolitics`, `#military conflict`, `#diplomacy`

---

<a id="item-world-news-4"></a>
### [Russian drone attacks on Black Sea shipping surge near NATO coast](https://www.aljazeera.com/news/2026/12/20/russia-ukraine-war-spillover-why-ship-attacks-are-surging-in-the-black-sea?traffic_source=rss) ⭐️ 8.0/10

Romanian President Nicusor Dan accused Russia of carrying out drone attacks on three commercial vessels near the port of Sulina on Friday, including the Panama-flagged tanker Oris Sofi, which caught fire. The International Maritime Organization reported more than 170 attacks on commercial shipping in the Black Sea and Sea of Azov between July and December, killing at least 53 seafarers and leaving 23 missing. Romania said its F-16 jets shot down a drone that entered its airspace on Saturday. Russia denied targeting NATO states and blamed Ukraine for the escalation.

rss · Al Jazeera · Dec 20, 16:46

**「Background」** The Black Sea is a major international trade route for agricultural products and energy, and both Russia and Ukraine have attacked ships there, saying they carried cargo for military purposes. The attacks off Romania and Bulgaria have raised concerns that the war is spilling into NATO territory.

**「Impact」** The attacks threaten a key export route for grain and energy, on which countries in Africa and the Middle East depend, and have prompted Romania to declare waters near the Sulina Canal unsafe for navigation. The incidents also bring the war closer to NATO territory, with Romania and Bulgaria both NATO members.

**Tags**: `#Russia-Ukraine war`, `#Black Sea`, `#maritime security`, `#NATO`, `#Romania`

---

<a id="item-world-news-5"></a>
### [Japan approves record defense budget, citing regional threats](https://www.bbc.com/zhongwen/articles/c69vv88dxwj9o/trad?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Japan&\#x27;s government approved a record five-year defense plan on Friday \(December 18\), allocating 66.3 trillion yen \(about $411 billion\) in military spending, a 54% increase over the 2022 budget. Prime Minister Takaichi Sanae said the plan stems from a &quot;strong sense of crisis&quot; and that the current strategy &quot;can no longer protect Japan&\#x27;s national interests in a rapidly changing world.&quot; The plan identifies China as Japan&\#x27;s &quot;biggest strategic challenge&quot; and aims to raise total security spending to 3% of GDP by 2031, up from the current 2%. China&\#x27;s foreign ministry condemned the move, accusing Tokyo of threatening regional peace and stability and violating its post-war pacifist constitution.

rss · BBC 中文 · Dec 20, 08:30

**「Background」** Japan&\#x27;s new plan is part of a broader overhaul of its national security strategy, following reforms initiated under former Prime Minister Shinzo Abe in 2015 that expanded the interpretation of the constitution to allow limited collective self-defense. The country has been undertaking its largest military expansion since World War II amid growing threats from Russia, North Korea, and China, as well as their deepening military cooperation. Japan and China have also clashed over territorial disputes and Chinese military or coast guard activities in Japanese and disputed waters.

**「Impact」** The plan carries direct consequences beyond Japan&\#x27;s borders. North Korean state media responded by calling Japan a &quot;war state and aggressor state&quot; and threatening that its weapons could target Japanese military facilities, according to The Guardian. Domestically, the plan sets a goal of making 75% of weapons domestically produced and prioritizing combat drones and AI, while warning that Japan could face shortages of daily necessities and fuel in the event of war. The government will also discuss purchasing nuclear-powered submarines, though Prime Minister Takaichi said Japan&\#x27;s &quot;basic position&quot; on its three non-nuclear principles remains unchanged.

**Tags**: `#日本`, `#国防开支`, `#安全政策`, `#中国`, `#地区安全`

---

<a id="item-world-news-6"></a>
### [Hezbollah mass protest in Beirut turns deadly amid disarmament standoff](https://www.bbc.co.uk/news/articles/cq3dd9xlz8x9o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Tens of thousands of Hezbollah supporters protested in central Beirut on Sunday against the Lebanese government&\#x27;s disarmament push, with at least one person killed after shots were fired as the crowd dispersed. Hezbollah leader Naim Qassem called for the expulsion of US Ambassador Michel Issa, accusing him of wanting the Lebanese army to fight its own people. The protest followed the government&\#x27;s decision to refer the seizure of half a tonne of explosives to Lebanon&\#x27;s top exceptional criminal court, which has charged 13 people including Hezbollah members. AFP reported more than 150,000 participants, citing an unnamed security source, while the prime minister said over 150 security forces and soldiers have been wounded during nearly three weeks of protests.

rss · BBC World · Dec 20, 17:57

**「Lebanon&\#x27;s disarmament push follows US-brokered deal」** The protest follows the Lebanese government&\#x27;s March decision to ban Hezbollah&\#x27;s military activities and demand it surrender its weapons, a move that came after the group fired rockets into Israel at the start of the US-Israel war against Iran. The disarmament push is part of a US-brokered Lebanon-Israel deal reached earlier this year, which Hezbollah condemned as capitulation. Hezbollah, created in the 1980s during Israel&\#x27;s occupation of Lebanon in the civil war, is designated a terrorist organization by the UK and US and has been weakened after two devastating conflicts with Israel.

**「Impact」** The government&\#x27;s disarmament decision and the explosives case referral have triggered a direct confrontation with Hezbollah, which has organized protests for nearly three weeks and now faces charges against its members. Qassem&\#x27;s call for the US ambassador&\#x27;s expulsion directly affects US-Lebanon relations, while the one death and wounded security forces underscore the material risk to Lebanon&\#x27;s internal stability.

**Tags**: `#Lebanon`, `#Hezbollah`, `#political crisis`, `#disarmament`, `#security`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Former National Cultural Heritage Administration Deputy Director Hu Bing Under Investigation](https://www.chinanews.com.cn/gn/2026/12-20/10751987.shtml) ⭐️ 8.0/10

On December 20, 2026, the Central Commission for Discipline Inspection and the National Supervisory Commission announced that Hu Bing, former member of the Party Leadership Group and deputy director of the National Cultural Heritage Administration, is under disciplinary review and supervisory investigation for suspected serious violations of discipline and law. Hu Bing, born in January 1962 in Yongji, Shanxi, served as deputy director of the National Cultural Heritage Administration from June 2018 to May 2022. The announcement is an investigation notice, not a finding of guilt.

rss · 中新网国内 · Dec 20, 08:01

**「Prior career」** Before joining the National Cultural Heritage Administration, Hu Bing served at the National Bureau of Letters and Calls, including as director of the personnel department and deputy secretary of the Party committee, and later as head of the discipline inspection group and member of the Party Leadership Group. The investigation follows his departure from the cultural heritage agency in May 2022.

**Tags**: `#反腐败`, `#官员调查`, `#国家文物局`, `#中央纪委国家监委`, `#中国`

---

<a id="item-china-news-2"></a>
### [Former Agricultural Development Bank official Du Xiaoli expelled from party and public office](https://www.chinanews.com.cn/gn/2026/12-21/10752181.shtml) ⭐️ 7.0/10

Du Xiaoli, a former member of the expert committee at the head office of the Agricultural Development Bank of China, has been expelled from the Communist Party and dismissed from public office, the Central Commission for Discipline Inspection \(CCDI\) group stationed at the bank and the Zunyi Municipal Supervisory Commission in Guizhou announced. An investigation found he accepted gifts and money, helped others in loan approvals, project contracting, and staff recruitment, and illegally issued loans of an especially large amount. The bank&\#x27;s party committee expelled him from the party, the CCDI group dismissed him from public office, and the Zunyi Municipal Supervisory Commission referred his suspected crimes of bribery and illegal loan issuance to prosecutors.

rss · 中新网国内 · Dec 21, 01:07

**「Prior context」** Du Xiaoli previously served as a member of the expert committee at the Agricultural Development Bank of China&\#x27;s headquarters. The disciplinary review was conducted by the Central Commission for Discipline Inspection&\#x27;s stationed group at the bank and the Zunyi Municipal Supervisory Commission in Guizhou Province, following approval by the Central Commission for Discipline Inspection.

**Tags**: `#anti-corruption`, `#banking`, `#China Agricultural Development Bank`, `#disciplinary action`, `#official investigation`

---

<a id="item-china-news-3"></a>
### [Former Inner Mongolia Bank chairman Hong Shaoping expelled from party, public office](https://www.chinanews.com.cn/gn/2026/12-21/10752162.shtml) ⭐️ 7.0/10

On December 21, 2026, the Inner Mongolia Autonomous Region Commission for Discipline Inspection and Supervision announced that Hong Shaoping, former party secretary and chairman of Inner Mongolia Bank Co., Ltd., had been expelled from the Communist Party and dismissed from public office. The decision, approved by the Inner Mongolia Autonomous Region Party Committee, followed an investigation that found Hong violated the Central Eight Provisions, accepted gifts and money, used his position to benefit others in loan approvals and personnel arrangements, and illegally accepted substantial property. The commission also found he embezzled public funds, misappropriated funds for profit-making activities, and issued loans in violation of state regulations, causing losses to state funds. His illicit gains were confiscated, and his case was referred to procuratorial organs for criminal prosecution.

rss · 中新网国内 · Dec 21, 00:33

**「Background」** Hong Shaoping previously served as party secretary and chairman of Inner Mongolia Bank. The disciplinary review was conducted by the Inner Mongolia Autonomous Region Commission for Discipline Inspection and Supervision.

**Tags**: `#anti-corruption`, `#discipline inspection`, `#Inner Mongolia Bank`, `#financial sector`, `#Inner Mongolia`

---

<a id="item-china-news-4"></a>
### [Former Southwest Securities executive Peng Shibin expelled for corruption](https://www.chinanews.com.cn/gn/2026/12-21/10752161.shtml) ⭐️ 7.0/10

The Chongqing Municipal Commission for Discipline Inspection and Supervision announced on Dec. 21 that Peng Shibin, former second-level specialist at Southwest Securities, was expelled from the Communist Party and public office for serious violations of discipline and suspected bribery. The investigation, approved by the Chongqing Municipal Party Committee, found he accepted gifts and money, used his position to help relatives and others, and illegally accepted huge amounts of property. His case has been referred to procuratorial organs for prosecution, with related property transferred.

rss · 中新网国内 · Dec 21, 00:32

**「Background」** Peng Shibin served as a second-level special officer at Southwest Securities, a Chongqing-based brokerage. The disciplinary review was conducted by the Chongqing Municipal Commission for Discipline Inspection and Supervision following approval by the Chongqing Municipal Party Committee.

**Tags**: `#anti-corruption`, `#Chongqing`, `#securities company`, `#discipline inspection`, `#official misconduct`

---

<a id="item-china-news-5"></a>
### [Former Anhui Inspection Commissioner Liu Yun Under Investigation](https://www.chinanews.com.cn/gn/2026/12-21/10752160.shtml) ⭐️ 7.0/10

Liu Yun, former deputy-level inspection commissioner of the Anhui Provincial Committee Inspection Group, is under investigation for suspected serious violations of discipline and law, the Anhui Provincial Commission for Discipline Inspection and Supervision announced on December 21, 2026. The announcement, reported by China News Service, said Liu is currently undergoing disciplinary review and supervisory investigation by the provincial commission. No further details on the allegations were provided.

rss · 中新网国内 · Dec 21, 00:31

**「Background」** The investigation is being conducted by the Anhui Provincial Commission for Discipline Inspection and Supervision, the provincial body responsible for anti-corruption oversight. No prior policy or incident is needed to understand this development.

**Tags**: `#anti-corruption`, `#Anhui`, `#discipline inspection`, `#official investigation`, `#Liu Yun`

---

<a id="item-china-news-6"></a>
### [Sichuan recovers 4.16 billion yuan in medical insurance fund crackdown](https://www.chinanews.com.cn/gn/2026/12-21/10752154.shtml) ⭐️ 7.0/10

The Sichuan Provincial Commission for Discipline Inspection and Supervision has recovered 4.159 billion yuan in medical insurance funds, disciplined 7,255 people, and transferred 259 to prosecutors as of November 2026, in a centralized anti-corruption campaign targeting medical insurance fund fraud. The campaign used the &\#x27;Tianfu One-Network Supervision&\#x27; big data platform to build over 60 supervision models, identifying more than 500 abnormal issues and prompting the rectification of 266,500 problems. A former medical insurance bureau director in Dazhou was sentenced to three and a half years in prison and fined 250,000 yuan for accepting bribes to tolerate fraudulent medical claims.

rss · 中新网国内 · Dec 20, 23:35

**「Background」** The campaign is part of a national centralized rectification effort against corruption and misconduct affecting the public, in which medical insurance fund management was identified as a key area for investigation. In Sichuan, the provincial discipline inspection commission joined with political-legal, medical insurance, and health departments to analyze problems in the sector, finding that fraud methods had become increasingly concealed and that some officials colluded with medical institutions.

**「Impact」** The campaign has directly benefited patients: 301 inspection and testing items are now mutually recognized across hospitals in Sichuan, saving patients 1.089 billion yuan in medical costs. The pre-warning system connected to 97.9% of designated medical institutions reduced irregular medical insurance expenditures by 220 million yuan, and 325 million yuan in property was returned to the public.

**Tags**: `#medical insurance fund`, `#anti-corruption`, `#Sichuan`, `#big data supervision`, `#healthcare governance`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Senate passes health package, confirms surgeon general](https://www.statnews.com/2026/12/20/congress-passes-health-package-confirms-surgeon-general-nicole-saphier/?utm_campaign=rss) ⭐️ 7.0/10

The Senate passed a health care package that includes drug price controls, Medicare physician pay increases, and additional funding for community health centers, and confirmed Nicole Saphier as surgeon general along with other top HHS officials. The decisive evidence is the Senate&\#x27;s early-morning vote and a confirmation list of more than 100 Trump nominees, reported by STAT News on Dec. 20, 2026. This is a policy decision reported by a news outlet, not a peer-reviewed scientific result.

rss · STAT News · Dec 20, 19:56

**「Background」** The health package had been languishing in the Senate as of December 16, with healthcare lobbyists urging lawmakers to pass it before the session ended, according to KFF Health News.

**「Impact」** The package now goes to President Trump for signature; if signed, it would change drug pricing, Medicare physician reimbursement, and community health center funding. The confirmations place Saphier as surgeon general and fill several HHS leadership roles, including Chris Klomp as number two at the department and Ge Bai as assistant HHS Secretary.

<details><summary>References</summary>
<ul>
<li><a href="https://kffhealthnews.org/morning-breakout/capitol-watch-121726/">Healthcare Package Languishes In Senate As... - KFF Health News</a></li>

</ul>
</details>

**Tags**: `#health policy`, `#Congress`, `#drug pricing`, `#Medicare`, `#public health`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s 2027 GDP Growth Forecast at 4.5%-4.8% at Annual Economic Conference](https://www.chinanews.com.cn/cj/2026/12-21/10752146.shtml) ⭐️ 8.0/10

At the 18th China Economic Annual Conference on December 20, 2026, Chinese Academy of Social Sciences Vice President Li Xuesong forecast that China&\#x27;s GDP growth in 2027 would be around 4.5%-4.6% in a baseline scenario and 4.7%-4.8% in an optimistic scenario, assuming export resilience and policy support.

rss · 中新网财经 · Dec 20, 22:38

**「Background」** The conference focused on implementing the Central Economic Work Conference&\#x27;s policy directions for 2027, following a stable 2026 that laid the foundation for the coming year.

**「Impact」** The conference outlined specific policy timelines, including clearing hidden local government debt by end-2028 and exiting local financing platforms by June 2027, which will affect local governments and related industries.

**Tags**: `#中国经济`, `#GDP预测`, `#财政政策`, `#产业升级`, `#就业政策`

---

<a id="item-finance-news-2"></a>
### [China issues new rules to classify elderly care institutions and improve price transparency](https://www.chinanews.com.cn/cj/2026/12-21/10752143.shtml) ⭐️ 8.0/10

China&\#x27;s National Development and Reform Commission, Ministry of Civil Affairs, and National Health Commission issued guidelines in October 2026 that classify elderly care institutions into safety-net, inclusive support, and fully market-oriented types, with government-guided prices for basic service fees in safety-net and public inclusive facilities and mandatory public fee lists for all institutions.

rss · 中新网财经 · Dec 20, 22:22

**「Background」** The guidelines aim to address a structural mismatch in which elderly care prices are high while many older adults have limited purchasing power, and shift support from subsidizing providers toward making prices transparent and affordable.

**「Impact」** The rules affect elderly care providers and older adults by requiring fee transparency and setting price limits for basic services in safety-net and public inclusive facilities, while fully market-oriented institutions continue to set their own prices.

**Tags**: `#elderly care`, `#price regulation`, `#China policy`, `#healthcare`, `#social welfare`

---

<a id="item-finance-news-3"></a>
### [China sets deadlines to clear local hidden debt by 2028, exit financing platforms by 2027](https://www.chinanews.com.cn/cj/2026/12-20/10752108.shtml) ⭐️ 8.0/10

Han Wenxiu, a senior Chinese economic official, said at the 18th China Economic Annual Conference that local government hidden debt will be cleared by end-2028 and local government financing platforms will exit by end-June 2027.

rss · 中新网财经 · Dec 20, 13:00

**「Background」** The deadline extends China&\#x27;s existing debt-resolution push: under a 2024 package, local governments were to issue 10 trillion yuan of bonds through 2028 to swap out hidden debt, which had fallen to 10.5 trillion yuan by end-2024, down about 3.8 trillion yuan from a year earlier.

**「Impact」** The deadlines will constrain borrowing by local governments and financing platforms, and the government plans to adjust financial support policies for platform transition.

<details><summary>References</summary>
<ul>
<li>国务院对化解地方政府债务风险有新部署，如何解读？|隐性债务_新浪财经_新浪网</li>
<li>“十五五”地方政府隐性债务治理将有大突破｜解读“十五五”</li>

</ul>
</details>

**Tags**: `#local government debt`, `#fiscal policy`, `#debt resolution`, `#China economy`, `#policy announcement`

---

<a id="item-finance-news-4"></a>
### [China approves 700 national standards across high-tech, safety, and consumer sectors](https://www.chinanews.com.cn/cj/2026/12-20/10752032.shtml) ⭐️ 8.0/10

China&\#x27;s market regulator approved 700 national standards, including 21 mandatory ones, covering high-tech, industrial, safety, and consumer sectors. The release aims to improve product quality and safety across aviation, semiconductors, chemicals, and home appliances.

rss · 中新网财经 · Dec 20, 10:07

**「Background」** The standards set technical requirements for products and processes; mandatory ones are legally binding, while recommended ones are voluntary. The regulator issues them to align domestic production with safety and quality goals.

**「Impact」** Manufacturers in the covered sectors, including aviation, semiconductors, chemicals, and home appliances, will need to meet the new technical requirements, affecting product design and compliance processes.

**Tags**: `#national standards`, `#regulatory policy`, `#industrial policy`, `#safety standards`, `#consumer goods`

---

<a id="item-finance-news-5"></a>
### [Brad Jacobs, CKX Lands Near $1.5 Billion Private Placement](https://www.bloomberg.com/news/articles/2026-12-21/brad-jacobs-ckx-said-to-near-1-5-billion-private-placement) ⭐️ 7.0/10

Billionaire Brad Jacobs and CKX Lands Inc., a Louisiana land and mineral rights company he has agreed to take control of, are nearing a $1.5 billion private placement, according to people familiar with the matter.

rss · Bloomberg Markets · Dec 21, 00:05

**「Background」** Jacobs agreed in November to invest $1 billion in CKX Lands through Jacobs Private Equity II, taking a majority stake and control; the new $1.5 billion placement would add to that investment.

<details><summary>References</summary>
<ul>
<li>Brad Jacobs leads $1 billion investment in CKX Lands - TT</li>
<li>Brad Jacobs Launches New $1B Acquisition Venture, Gives Update on QXO Performance | National Association of Wholesaler-Distributors</li>

</ul>
</details>

**Tags**: `#private placement`, `#financing`, `#CKX Lands`, `#Brad Jacobs`, `#M&amp;A`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Ellyse Perry becomes Australia&\#x27;s all-time leading run-scorer](https://www.theguardian.com/sport/2026/dec/21/sri-lanka-australia-third-odi-womens-one-day-international-report) ⭐️ 9.0/10

Ellyse Perry scored 115 in the third ODI against Sri Lanka, becoming Australia&\#x27;s all-time leading run-scorer across all formats of women&\#x27;s international cricket. Australia clinched the series with the win, with Phoebe Litchfield contributing 110 and Tahlia McGrath taking five wickets. Perry downplayed the milestone, saying such records come from longevity.

rss · The Guardian Sport · Dec 20, 21:28

**「Background」** Perry&\#x27;s latest milestone follows a career in which she has already set records, including the highest career batting average \(59.17\) in women&\#x27;s Test cricket.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cricinfo.com/cricketers/ellyse-perry-275487">Ellyse Perry Profile - Cricket Player Australia | Stats, Records , Video</a></li>

</ul>
</details>

**Tags**: `#cricket`, `#women&\#x27;s cricket`, `#Ellyse Perry`, `#Australia women&\#x27;s cricket team`, `#sporting record`

---

<a id="item-culture-news-2"></a>
### [Dunesday weekend sets US box office record with $465m](https://www.bbc.co.uk/news/articles/cr3eejvq1z2jo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

Avengers: Doomsday and Dune: Part Three drove the biggest total box office weekend in North American history, with $465m \(£364m\) in ticket sales across all movies. The two films accounted for $443m of the US and Canadian total, and Doomsday alone beat the record for a single film opening, passing Spider-Man: Brand New Day, which set it in July. Globally, the pair took almost $1.2bn, according to Reuters. The event, dubbed Dunesday by fans, was compared to 2023&\#x27;s Barbenheimer.

rss · BBC Entertainment &amp; Arts · Dec 20, 20:05

**「Context」** The record follows two previous weekends above $400m: Avengers: Endgame&\#x27;s opening in 2019 \($402m\) and Spider-Man: Brand New Day&\#x27;s $437.4m weekend in July. The Dunesday clash was compared to 2023&\#x27;s Barbenheimer, when Barbie and Oppenheimer pulled in almost $225m in the US on their opening weekend. Doomsday is the sequel to Endgame, the highest-grossing movie of all time, while Dune concludes Denis Villeneuve&\#x27;s trilogy.

**「Impact」** The record points to a concrete recovery in cinema attendance: the North American box office is on track to pass $10bn for the first time since 2019, helped by hits including Toy Story 5, Michael, and The Super Mario Galaxy Movie, each above $1bn. The weekend also shows the continued draw of event films, though Doomsday&\#x27;s poor reviews—a 41% audience score on Rotten Tomatoes and two-star reviews from the Guardian and Times—may temper the quality debate.

**Tags**: `#box office record`, `#Avengers: Doomsday`, `#Dune: Part Three`, `#Dunesday phenomenon`, `#cinema attendance recovery`

---

<a id="item-culture-news-3"></a>
### [Manchester United bottom at Christmas after Arsenal defeat](https://www.theguardian.com/football/2026/dec/20/arsenal-manchester-united-premier-league-match-report) ⭐️ 7.0/10

Manchester United will be bottom of the Premier League on Christmas Day after a 3-1 defeat to Arsenal at the Emirates Stadium on 20 December 2026. Kai Havertz scored four minutes after the restart to expose United&\#x27;s defensive frailties, and Arsenal&\#x27;s victory restored their six-point lead over Manchester City at the top of the table. Only four teams in Premier League history have avoided relegation from bottom at Christmas, a record that underscores the scale of United&\#x27;s predicament.

rss · The Guardian Sport · Dec 20, 18:46

**「Background」** The result leaves United in a historically precarious position: only four teams during the Premier League era have avoided relegation after being bottom at Christmas, a record that highlights the difficulty of survival from that position.

**「Impact」** The defeat gives United a direct stake in the relegation battle, as the historical record shows that only four teams have escaped from bottom at Christmas, making survival statistically unlikely. Arsenal&\#x27;s win also strengthens their title challenge by restoring a six-point cushion over Manchester City.

**Tags**: `#Premier League`, `#Manchester United`, `#Arsenal`, `#relegation`, `#title race`

---

<a id="item-culture-news-4"></a>
### [Root urges England to build on 218-run Test win](https://www.theguardian.com/sport/2026/dec/20/joe-root-england-south-africa-first-test-victory-wanderers-cricket) ⭐️ 7.0/10

England beat South Africa by 218 runs in the first Test at the Wanderers, taking a 1-0 lead in the series. Joe Root, the England captain, said the victory is &quot;all it is is a start&quot; and that the team&\#x27;s goal of becoming world number one is &quot;miles off.&quot; The result gives England a decisive advantage in the three-match series, with two Tests remaining.

rss · The Guardian Sport · Dec 20, 17:36

**「Background」** South Africa entered the series as the world&\#x27;s top-ranked Test team, with England seeking to overtake them. The Wanderers match was the opening Test of the series, and England&\#x27;s victory gives them a 1-0 lead.

**「Impact」** The 218-run win gives England a 1-0 lead in the three-Test series, with two matches left. A series victory would put them in position to challenge South Africa&\#x27;s world number one ranking.

**Tags**: `#Test cricket`, `#England cricket team`, `#South Africa cricket team`, `#Joe Root`, `#Wanderers Stadium`

---

<a id="item-culture-news-5"></a>
### [Haney unifies welterweight titles, calls out Garcia](https://www.theguardian.com/sport/2026/dec/20/devin-haney-liam-paro-fight-report-welterweight-unification-ryan-garcia) ⭐️ 7.0/10

Devin Haney unified the WBO and IBF welterweight titles on 19 December 2026 in San Francisco, beating Australia&\#x27;s Liam Paro by unanimous decision with scores of 119-108, 118-109 and 117-110. Haney dropped Paro with a right uppercut in the fifth round and improved to 34-0 with 15 knockouts and one no-contest before 10,732 spectators at Chase Center. After the fight, Haney called out Ryan Garcia for a rematch.

rss · The Guardian Sport · Dec 20, 06:05

**「Background」** Haney entered the fight unbeaten at 34-0 with 15 knockouts and one no-contest, and was making his first appearance in nearly 13 months. He had previously fought Ryan Garcia.

**Tags**: `#boxing`, `#Devin Haney`, `#Liam Paro`, `#welterweight unification`, `#Ryan Garcia`

---
{% endraw %}
