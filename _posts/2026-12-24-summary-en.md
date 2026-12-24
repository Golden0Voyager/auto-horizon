---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

{% raw %}
> From 435 items, 26 important content pieces were selected

---

**Technology News**
1. [Rust vs CUDA performance claim contested by community benchmarks](#item-tech-news-1) ⭐️ 7.0/10
2. [Paged Out Issue \#10: Windows namespaces, Monopoly PRNG, CLI parsing](#item-tech-news-2) ⭐️ 7.0/10
3. [Moonshot AI releases Kimi 3.2 Flash LLM](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI to offer ChatGPT Business credits for workspace data sharing](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic removes guaranteed JSON output for Claude 5.6, bills failures](#item-tech-news-5) ⭐️ 7.0/10

**World News**
1. [Houthi drones target Riyadh; tankers ablaze in Strait of Hormuz](#item-world-news-1) ⭐️ 9.0/10
2. [Record El Nino floods kill dozens, displace thousands across South America](#item-world-news-2) ⭐️ 9.0/10
3. [Russian strikes kill at least 14 in Ukraine ahead of Christmas ceasefire](#item-world-news-3) ⭐️ 8.0/10
4. [Serbia&\#x27;s student movement picks economist Dejan Šoškić as PM-designate](#item-world-news-4) ⭐️ 8.0/10
5. [Deadly Russian strikes on Kyiv and Zaporizhzhia ahead of ceasefire](#item-world-news-5) ⭐️ 8.0/10
6. [El Niño floods trap 36 Bolivian miners; Paraguay declares disaster](#item-world-news-6) ⭐️ 8.0/10

**China Domestic News**
1. [China&\#x27;s 2026 major infrastructure projects reach key milestones](#item-china-news-1) ⭐️ 8.0/10
2. [US, China extend Busan trade truce for six months](#item-china-news-2) ⭐️ 8.0/10
3. [Tianjin schools deploy AI tools under national education plan](#item-china-news-3) ⭐️ 7.0/10
4. [Fire bureau details Taiyuan &\#x27;11·8&\#x27; fire management failures](#item-china-news-4) ⭐️ 7.0/10
5. [Former Dalian Tax Official Gu Zhaochun Under Investigation](#item-china-news-5) ⭐️ 7.0/10
6. [Fourth criminal procedure law amendment adds prohibition of presumption of guilt](#item-china-news-6) ⭐️ 7.0/10

**Science and Health News**
1. [Italian regulator finds pay-to-delay deals for ranibizumab violated antitrust](#item-science-news-1) ⭐️ 7.0/10

**Financial News**
1. [US and China extend trade truce by six months](#item-finance-news-1) ⭐️ 9.0/10
2. [US-China Trade Truce Extended, Stocks Rally as Inflation Persists](#item-finance-news-2) ⭐️ 8.0/10
3. [US and China Extend Trade Truce by Six Months](#item-finance-news-3) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Ollie Robinson says England stronger without Stokes as rankings milestone](#item-culture-news-1) ⭐️ 9.0/10
2. [Clint Eastwood dies at 96; Hollywood pays tribute](#item-culture-news-2) ⭐️ 9.0/10
3. [BBC appeals to UN over Iran&\#x27;s &\#x27;military target&\#x27; threat](#item-culture-news-3) ⭐️ 8.0/10
4. [Manchester United bottom at Christmas for first time since 1936](#item-culture-news-4) ⭐️ 7.0/10
5. [Lazio&\#x27;s Supercoppa win caps Gattuso&\#x27;s turnaround](#item-culture-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Rust vs CUDA performance claim contested by community benchmarks](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 7.0/10

A blog post claims an ordinary Rust implementation outperforms optimized CUDA, but community benchmarks contest the result. A commenter reports that Fable 5.2 improved the CUDA baseline by 30%, matching or surpassing the Rust advantage, and another found C++26 std::simd matched Rust&\#x27;s speed \(5.0–5.2 s vs 5.2–5.8 s\) with the same checksum. The Rust version relies on nightly-only portable\_simd, so the advantage is implementation-specific rather than a general Rust-vs-CUDA win.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**「Background」** VectorWare builds tools for running ordinary CPU-style programs on graphics processors, and its open-source Rust library hyalite is written as if for a CPU—no unsafe code, no GPU intrinsics. The benchmark compares hyalite against CUDASW++ 4.0, a hand-tuned CUDA library for sequence search \(Smith-Waterman\), across five NVIDIA GPU models.

**「Impact」** Developers considering Rust for SIMD-heavy GPU work should note that the claimed advantage depends on a nightly-only feature \(\#\!\[feature\(portable\_simd\)\]\) and may not hold against a fully optimized CUDA baseline; C++26 std::simd offers a standardized alternative with comparable performance.

**「Community Discussion」** Commenters dispute the result: shihab reports that Fable 5.2 improved the CUDA baseline by 30%, matching or surpassing the Rust advantage, while npalli found C++26 std::simd matched Rust&\#x27;s speed and checksum, noting Rust&\#x27;s portable\_simd is nightly-only. JonChesterfield adds that the key insight is treating a GPU warp as a CPU vector unit, which makes the programming model clearer.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-24-rust-beating-cuda/">Ordinary Rust Beating Optimized CUDA? Inside VectorWare&#x27;s ...</a></li>
<li><a href="https://ogamei.com/vectorware-rust-beats-cuda/">VectorWare says ordinary Rust code beat hand-tuned CUDA on ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#CUDA`, `#GPU programming`, `#performance optimization`, `#SIMD`

---

<a id="item-tech-news-2"></a>
### [Paged Out Issue \#10: Windows namespaces, Monopoly PRNG, CLI parsing](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out Issue \#10 is now available as a free PDF, containing one-page technical articles on Windows namespaces, a broken PRNG in Monopoly for the Sega Genesis, and cross-language command line parsing. The zine is published by the Paged Out collective and is aimed at software engineers, with each article designed to be read in a single page.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**「Background」** Paged Out is a free community zine built around one-page technical articles, with each issue collecting short, self-contained writeups aimed at software engineers. Issue \#10 continues that format with practical deep dives into Windows namespaces, a broken PRNG in Monopoly for Sega Genesis, and cross-language command line parsing.

**「Community Discussion」** Readers praised the issue&\#x27;s density, with one commenter claiming to have learned more from a few one-page articles than from a month of Hacker News, and another calling the command-line parsing article &quot;a gem.&quot; A third reader noted an amusing quirk in the Monopoly PRNG article: while \(2,2\) and \(3,3\) are impossible to roll, the overall proportion of doubles remains correct.

**Tags**: `#zine`, `#computing`, `#Windows`, `#PRNG`, `#command-line`

---

<a id="item-tech-news-3"></a>
### [Moonshot AI releases Kimi 3.2 Flash LLM](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 7.0/10

Moonshot AI has released Kimi 3.2 Flash, a new large language model positioned as a Flash variant of its Kimi 3.x line. The release has drawn attention from AI practitioners, with discussion focusing on compute constraints, distillation, and browser-use capabilities. The model is an incremental update rather than a breakthrough, and no official architecture details \(e.g., MoE active parameters\) have been confirmed in the available material.

hackernews · ma2kx · Dec 23, 06:27 · [Discussion](https://news.ycombinator.com/item?id=51019176)

**「Background」** Moonshot AI&\#x27;s Kimi K3, released in July 2026, was the company&\#x27;s largest open-weights model at 2.8 trillion parameters, establishing the K3 family that Kimi 3.2 Flash now extends as a lighter, faster variant.

**「Agentic performance parity with frontier models」** For developers evaluating agentic workloads, Kimi K3.2 Flash scores 43 on the Artificial Analysis Intelligence Index, matching GPT-6.3 Astra on agentic knowledge work and level with Kimi K3.1 Pro and MiniMax-M4, while running 5 points ahead of DeepSeek V4.1 Flash 1214. Moonshot published 33 benchmark rows comparing it against DeepSeek-V4.1-Flash-1214, MiniMax M4, GPT 6.2 Sol, and Claude Opus 5.5, placing it in the same benchmark set as frontier models.

**「Community Discussion」** Commenters debated whether Chinese labs&\#x27; compute constraints limit model quality: one argued distillation has compensated but predicted a 2027 SOTA wave, while another cited a benchmark where Kimi 3.1 Pro live-patched a closed-source server as evidence of capability. Others asked for architecture details \(MoE, active parameters\) and noted browser-use limitations such as &\#x27;over-exploring&\#x27;.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kimi_%28AI%29">Kimi ( AI ) - Wikipedia</a></li>
<li><a href="https://artificialanalysis.ai/articles/kimi-k3-2-flash">Kimi K3.2 Flash scores 43 on the Artificial Analysis ...</a></li>
<li><a href="https://artificialanalysis.ai/models/kimi-k3-2-flash">Kimi K3.2 Flash: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://xerj.org/science/kimi-k3-2-flash">Kimi K3.2 Flash benchmarks and pricing 2026 - xerj.org</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#Kimi`, `#Moonshot AI`, `#model release`

---

<a id="item-tech-news-4"></a>
### [OpenAI to offer ChatGPT Business credits for workspace data sharing](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

OpenAI is preparing a ChatGPT Business data-sharing program that grants credits in exchange for workspace content used for model training and development. Credits are calculated from paid seats, per-seat rate, and participation weeks, and are usable only within ChatGPT, non-transferable, and non-cashable. Workspace owners alone can enable or exit the program, and members are notified when it is enabled. Sharing continues after credit rewards end until an owner exits, and OpenAI&\#x27;s license to use already-shared content remains permanent; sensitive or confidential data must be de-identified, while protected health information and children&\#x27;s personal data are excluded.

telegram · zaihuapd · Dec 23, 04:09

**「Background」** ChatGPT Business is OpenAI&\#x27;s paid enterprise workspace tier, where organizations pay per seat for access. The new data-sharing program extends this product by offering an opt-in exchange: workspace content is traded for ChatGPT credits, calculated from paid seats, per-seat rate, and participation weeks. This adds a data-for-credits option to the existing paid model, with a permanent license on shared content as the key contractual condition.

**「Impact」** For ChatGPT Business customers, the permanent license on already-shared content means that exiting the program does not revoke OpenAI&\#x27;s right to use data collected during participation, so workspace owners should weigh this before opting in. The exclusion of protected health information and children&\#x27;s personal data, and the de-identification requirement for sensitive data, also impose compliance obligations on participating organizations.

**Tags**: `#OpenAI`, `#ChatGPT Business`, `#data sharing`, `#AI training`, `#privacy`

---

<a id="item-tech-news-5"></a>
### [Anthropic removes guaranteed JSON output for Claude 5.6, bills failures](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 7.0/10

Anthropic&\#x27;s updated structured output documentation removes the guarantee that Claude 5.6 will return JSON matching a specified schema. When schema enforcement fails, the direct API still returns HTTP 200 with a schema\_enforcement\_failed flag, and the official SDK does not automatically retry. Failed responses are still billed, including some output tokens not returned to the user. Anthropic recommends setting max\_tokens to about twice the expected output token count \(including thinking tokens\) to reduce truncation risk; Claude 5.5 and earlier models are unaffected.

telegram · zaihuapd · Dec 23, 06:15

**「Background」** Anthropic&\#x27;s structured output feature previously allowed developers to specify a JSON schema and expect Claude to return output conforming to it. The updated documentation now limits that guarantee to Claude 5.5 and earlier, while models with a version number above 5.5—including Claude 5.6—are no longer covered by it.

**「Impact」** Developers using Claude 5.6 for structured outputs must handle schema\_enforcement\_failed responses and budget for billing of failed attempts; setting max\_tokens to about twice the expected output token count is recommended to avoid truncation.

**Tags**: `#Anthropic`, `#Claude API`, `#structured output`, `#JSON`, `#API reliability`

---

## World News

<a id="item-world-news-1"></a>
### [Houthi drones target Riyadh; tankers ablaze in Strait of Hormuz](https://www.aljazeera.com/news/liveblog/2026/12/24/iran-war-live-houthi-drones-target-riyadh-four-tankers-ablaze-in-hormuz?traffic_source=rss) ⭐️ 9.0/10

The Saudi-led coalition said it intercepted and destroyed four Houthi drones launched toward the Riyadh region on Wednesday. Iran reported that at least four oil tankers struck sea mines and caught fire while crossing the Strait of Hormuz, a claim not independently confirmed. An Iraqi security official told Al Jazeera that three oil tankers were attacked by drones near Basra port in southern Iraq.

rss · Al Jazeera · Dec 24, 00:00

**「Background」** The attacks are part of the ongoing Iran conflict, which has included Houthi drone strikes on Saudi Arabia and disruptions to shipping in the Strait of Hormuz.

**「Energy supply at risk as tanker attacks continue」** The attacks on tankers in the Strait of Hormuz and near Basra threaten global energy supply. Oil prices have already surged 4% on similar attacks a week earlier \(tool-2-1\), and drone attacks near Basra have set tankers ablaze and forced crew evacuations \(tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/17/oil-price-iran-war-strait-hormuz-tanker-attack.html">Oil prices jump as Iran sharply escalates attacks on tankers</a></li>
<li><a href="https://www.euronews.com/2026/12/17/oil-prices-climb-for-second-day-as-tanker-attacks-fuel-supply-fears">Oil prices climb for second day as tanker attacks fuel... | Euronews</a></li>

</ul>
</details>

**Tags**: `#Iran`, `#Houthi`, `#Saudi Arabia`, `#Strait of Hormuz`, `#oil shipping`

---

<a id="item-world-news-2"></a>
### [Record El Nino floods kill dozens, displace thousands across South America](https://www.aljazeera.com/news/2026/12/23/record-el-nino-unleashes-deadly-south-american-floods-ahead-of-holidays?traffic_source=rss) ⭐️ 9.0/10

Record El Nino-driven floods and mudslides across South America have killed dozens and displaced hundreds of thousands this week, according to Al Jazeera. In Paraguay, President Pedro Alliana declared a nationwide climate catastrophe on Wednesday in a 120-day decree, with more than 200,000 people displaced or facing evacuation, including about 70,000 in Asuncion, according to Paraguay&\#x27;s National Emergency Secretariat \(SEN\); at least 25 deaths have been reported by Al Jazeera, a preliminary figure. In Peru, the death toll from a Monday landslide in Puno rose to at least 54, according to Al Jazeera, a preliminary figure, with 60 missing, and President Keiko Fujimori announced a supreme decree placing the electrical grid under a state of emergency from January 1. In Bolivia, 34 gold miners remained trapped for over 30 hours in the San Lorenzo de Luriacani mine, with 180 military personnel deployed to assist; local officials report two miners died in the initial surge.

rss · Al Jazeera · Dec 23, 21:32

**「El Nino&\#x27;s peak season and prior landslides」** El Nino, a natural weather pattern that typically peaks during the Northern Hemisphere winter, has brought extreme rainfall to South America before ocean temperatures reach maximum warmth, with the most severe flooding usually occurring at or after that peak. The Puno landslide came five days after another landslide buried dozens of homes in Peru&\#x27;s south-central Huancavelica region, killing at least 25 people, indicating a sequence of El Nino-driven ground failures across the Andes.

**「Impact」** Peru&\#x27;s health authorities have issued warnings this month as extreme heat fuels an outbreak of dengue, a mosquito-borne virus, compounding the humanitarian strain from the floods.

**Tags**: `#South America`, `#El Nino`, `#floods`, `#disaster`, `#humanitarian crisis`

---

<a id="item-world-news-3"></a>
### [Russian strikes kill at least 14 in Ukraine ahead of Christmas ceasefire](https://www.bbc.co.uk/news/articles/cqgkk722013zo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Russian air strikes killed at least 14 people in Kyiv, Zaporizhzhia, and Dnipro, according to Ukrainian authorities, one day before a 48-hour US-brokered Christmas ceasefire was due to begin at 23:00 on 23 December. The overnight barrage hit residential buildings, a school, and infrastructure sites, including the offices of the International Committee of the Red Cross \(ICRC\) delegation in Ukraine, which left one person lightly injured. Ukrainian officials said 360,000 families in Kyiv and nearly 60,000 households in Zaporizhzhia were left without power, and Foreign Minister Andrii Sybiha said Russia had &quot;tried to damage&quot; the Kyiv Hydroelectric Power Plant dam.

rss · BBC World · Dec 23, 18:43

**「Background」** Russia launched its full-scale invasion of Ukraine in 2022, and several temporary ceasefires have been announced since then, though few have held without violations reported from either side. The first of three US-brokered ceasefires is due to come into force at 23:00 on 23 December, with two more planned over New Year and Orthodox Christmas in early January.

**「Impact」** Russian strikes damaged civilian infrastructure across Ukraine, leaving 360,000 families in Kyiv and nearly 60,000 households in Zaporizhzhia without power, according to Ukrainian authorities and DTEK. The targeting of the Kyiv Hydroelectric Power Plant dam and an ICRC office creates direct humanitarian risk for civilians and international aid operations, while the International Monetary Fund warned on Tuesday that Ukraine&\#x27;s debt was &quot;unsustainable&quot; without further restructuring, even as it approved $1.6bn in new funding.

**Tags**: `#Ukraine`, `#Russia`, `#war`, `#civilian casualties`, `#ceasefire`

---

<a id="item-world-news-4"></a>
### [Serbia&\#x27;s student movement picks economist Dejan Šoškić as PM-designate](https://www.bbc.co.uk/news/articles/cm4ggdqgv0e1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Serbia&\#x27;s student-led movement has chosen Dejan Šoškić, a 59-year-old economist and former governor of the National Bank of Serbia, as prime minister-designate, eight weeks after the movement ousted President Aleksandar Vučić and his Serbian Progressive Party in parliamentary elections. The decision, announced days before Sunday&\#x27;s presidential election, followed weeks of internal wrangling among the 140 Student List MPs. Šoškić&\#x27;s nomination will now go to Serbia&\#x27;s National Assembly, and he has until 15 February to form a government. The selection comes amid public impatience over the political vacuum and the unresolved investigation into the 12 December blast at the Prva Iskra explosives factory in Barič, which killed 20 people and injured about 1,800; Russia has denied involvement, contradicting a US media report that alleged GRU responsibility.

rss · BBC World · Dec 23, 08:03

**「Background」** The student movement that toppled Vučić grew out of protests demanding accountability for the Novi Sad railway station canopy collapse in November 2024, which killed 16 people; after two years of investigations, 13 people have been accused of criminal responsibility but no trial date has been set. The Barič factory was one of the few in Europe still producing TNT, and Vučić had frozen most Serbian arms exports in June 2025 after Russian President Vladimir Putin complained that Serbian armaments were being heavily used by Ukraine.

**Tags**: `#Serbia`, `#government formation`, `#student movement`, `#Barič explosion`, `#presidential election`

---

<a id="item-world-news-5"></a>
### [Deadly Russian strikes on Kyiv and Zaporizhzhia ahead of ceasefire](https://www.bbc.co.uk/news/videos/cwlyylmzlme2o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Russian air attacks on Ukraine killed at least 14 people and injured two dozen others, Ukrainian authorities said, in a barrage of drones and ballistic missiles that struck Kyiv and Zaporizhzhia ahead of a ceasefire set to begin Wednesday night. At least a dozen ballistic missiles hit Kyiv, damaging homes and a school, while a drone strike on an apartment building in Zaporizhzhia killed at least seven people, including a mother and her two daughters. President Volodymyr Zelensky called the strikes &quot;another Russian war crime&quot; and urged the world not to remain silent. The casualty figures, reported by Ukrainian authorities, may be preliminary.

rss · BBC World · Dec 23, 14:08

**「Ceasefire context」** The attack came hours before the first of three 48-hour ceasefires was due to begin on Wednesday night, a temporary pause in the Russia-Ukraine war. The ceasefire was set to take effect after weeks of Russian air strikes on Ukrainian cities, including repeated attacks on Kyiv.

**「Ceasefire begins as Kyiv faces power outages」** The first of three 48-hour ceasefires began as scheduled at 21:01 GMT on Wednesday, with further truces planned for New Year and Orthodox Christmas, according to Al Jazeera. The Guardian reported the fragile truce took hold late Wednesday after nearly 24 hours of deadly Russian attacks. Russian ballistic strikes left parts of Kyiv without power late Tuesday night, local officials told CNN.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/24/ukraine-war-briefing-russian-strikes-condemned-as-christmas-truce-takes-effect">Ukraine war briefing: ‘Reprehensible’ Russian strikes ... | The Guardian</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/23/russia-pounds-ukraines-kyiv-zaporizhzhia-ahead-of-christmas-ceasefire">Russia pounds Ukraine ’s Kyiv , Zaporizhzhia ahead of... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/22/world/video/russia-strikes-kyiv-just-hours-before-ceasefire-expected-to-begin-digvid-vrtc">Russia strikes Kyiv just hours before temp ceasefire expected to begin</a></li>

</ul>
</details>

**Tags**: `#Russia-Ukraine war`, `#Kyiv`, `#air strike`, `#ceasefire`, `#casualties`

---

<a id="item-world-news-6"></a>
### [El Niño floods trap 36 Bolivian miners; Paraguay declares disaster](https://www.theguardian.com/world/2026/dec/23/bolivia-reports-35-miners-trapped-after-deadly-floods) ⭐️ 8.0/10

Flash floods linked to an unusually powerful El Niño have trapped 36 miners in a goldmine near Sorata, Bolivia, with two reported dead, according to the town&\#x27;s mayor, Eustaquio Huayta. In Paraguay, the government has declared a climate disaster, and tens of thousands of families have been displaced. The figures for the trapped miners and deaths are preliminary and were provided by a local official.

rss · The Guardian World · Dec 23, 22:46

**「Background」** The floods coincide with an unusually powerful El Niño, a climate pattern that periodically disrupts weather across the Pacific and South America.

**Tags**: `#Bolivia`, `#Paraguay`, `#El Niño`, `#flooding`, `#natural disaster`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [China&\#x27;s 2026 major infrastructure projects reach key milestones](https://www.chinanews.com.cn/gn/2026/12-24/10753907.shtml) ⭐️ 8.0/10

China&\#x27;s 2026 &\#x27;15th Five-Year Plan&\#x27; opening year delivered a series of major infrastructure milestones, according to a China News Service roundup published Dec 24. The Pinglu Canal opened to navigation on Sept 16, cutting shipping distance by over 560 km and logistics costs by 18-30%; the Three Gorges water transport new channel project began construction on June 8 with over 77 billion yuan in investment; and Zhangzhou Nuclear Power Phase 1 was fully commissioned on Jan 1 as the world&\#x27;s largest Hualong One base. The year also saw the world&\#x27;s first 350 MW compressed air energy storage station grid-connected on Dec 10, the 315-meter Shuangjiangkou dam reaching full capacity on Dec 14, and China&\#x27;s first Pre6G test network launched in April.

rss · 中新网国内 · Dec 24, 01:19

**「Prior context for the new projects」** Pinglu Canal is the first canal built under national-level planning since the founding of the People&\#x27;s Republic of China, forming part of the Western Land-Sea New Corridor. The Three Gorges water transport new channel is the first major national landmark project of the 15th Five-Year Plan period and the largest comprehensive project on the Yangtze mainline since the Three Gorges Dam. Zhangzhou Nuclear Power is the starting point for batch construction of China&\#x27;s self-developed Hualong One third-generation reactor design.

**「Direct consequences for shipping, power, and urban residents」** The Pinglu Canal enables 5,000-ton vessels to sail directly from Nanning to Beibu Gulf Port, cutting shipping distance by over 560 km and reducing comprehensive logistics costs by 18-30%, with over 3.3 million tons of cargo transiting by end-November. The Three Gorges water transport new channel will raise the Three Gorges hub&\#x27;s two-way capacity to 336 million tons and Gezhouba&\#x27;s to 360 million tons once complete. Zhangzhou Nuclear Power Phase 1 is expected to supply about 60 billion kWh of clean electricity annually, while the 350 MW compressed air storage station will generate 464 million kWh per year, meeting the annual electricity needs of 200,000 households. The urban underground pipeline program will build or renovate about 770,000 km of pipelines with roughly 5 trillion yuan in investment during the 15th Five-Year Plan period.

**Tags**: `#重大工程`, `#基础设施`, `#能源转型`, `#交通建设`, `#民生保障`

---

<a id="item-china-news-2"></a>
### [US, China extend Busan trade truce for six months](https://www.scmp.com/news/china/diplomacy/article/3379178/us-china-extend-busan-trade-truce-6-months-days-after-trump-xi-meeting) ⭐️ 8.0/10

US President Donald Trump announced on Wednesday that the United States and China agreed to extend their Busan Agreement trade truce by six months, days after his meeting with Chinese leader Xi Jinping in Miami. Trump said both sides will avoid further escalation, meaning tariffs, and that the extension will allow continued progress on reshoring critical businesses. The extension was announced as an agreement, not a draft or implemented measure, and follows the original Busan framework.

rss · SCMP China · Dec 23, 21:47

**「Prior trade truce」** The Busan Agreement was an earlier US-China trade truce that paused tariff escalation. The six-month extension announced on Wednesday continues that framework, with both sides pledging to avoid further escalation.

**「Impact」** The six-month extension prevents further tariff escalation between the world&\#x27;s two largest economies, providing a window for businesses and supply chains to operate without new tariff measures. The mechanism is the agreement&\#x27;s commitment to avoid further escalation, effective from Wednesday&\#x27;s announcement.

**Tags**: `#US-China trade`, `#trade policy`, `#tariffs`, `#Busan Agreement`, `#diplomacy`

---

<a id="item-china-news-3"></a>
### [Tianjin schools deploy AI tools under national education plan](https://www.chinanews.com.cn/gn/2026/12-24/10753990.shtml) ⭐️ 7.0/10

Tianjin&\#x27;s primary and secondary schools are implementing AI-enabled teaching under the national &\#x27;AI+Education&\#x27; Action Plan, which the Ministry of Education and four other departments issued in 2026. The city launched a citywide &\#x27;AI Fundamentals&\#x27; course for grades spanning primary through high school in fall 2025, and schools including Tianjin No. 55 Middle School, Yueyangdao Primary School, and Tianjin Shuangling Middle School are using tools such as smart grading machines, AI classroom analysis systems, and AI-assisted reading assessment. The Ministry of Education&\#x27;s General Office separately issued the &\#x27;AI Literacy Framework for Primary and Secondary School Students \(2026 Edition\),&\#x27; defining AI literacy across 12 indicators in four dimensions: values, knowledge, skills, and thinking.

rss · 中新网国内 · Dec 24, 02:47

**「Prior policy context」** Tianjin began offering the &\#x27;AI Fundamentals&\#x27; course citywide in fall 2025, before the five-department &\#x27;AI+Education&\#x27; Action Plan was issued in 2026. The course follows a &\#x27;primary school introduction, middle school application, high school innovation&\#x27; progression, with the Tianjin Education Commission developing teaching resource packages covering all grade levels and a teacher AI literacy framework that sets capability paths for different experience levels.

**「Direct consequences for schools」** Teachers at Tianjin Shuangling Middle School report that smart grading cut the time to mark a class&\#x27;s papers from about 45 minutes to 10 minutes, with the system generating per-student error books and knowledge-point analysis. At Tianjin No. 2 Nankai School, an AI classroom analysis system records teaching time, question-and-answer dialogue, student head-up rate, and response duration, providing teachers with optimization suggestions. The Heping District Education Bureau has adopted a &\#x27;double helix&\#x27; model in which AI links teacher instruction and student learning, with student interaction data flowing back to teachers in real time.

**Tags**: `#AI education`, `#basic education`, `#Tianjin`, `#Ministry of Education`, `#education policy`

---

<a id="item-china-news-4"></a>
### [Fire bureau details Taiyuan &\#x27;11·8&\#x27; fire management failures](https://www.chinanews.com.cn/gn/2026/12-24/10753998.shtml) ⭐️ 7.0/10

At a December 24 press conference, the National Fire and Rescue Bureau disclosed that the Taiyuan &\#x27;11·8&\#x27; major fire at Haosheng International Apartment, still under investigation, involved a building with more than 470 property owners and dozens of business premises, where unauthorized renovation, disabled fire facilities, occupied stairwells, and unmanaged vacant floors allowed smoke to reach guest rooms before occupants learned of the fire. The bureau also cited the August 20 Qinhuangdao bar fire that killed eight people and the Fujian Jinjiang &\#x27;7·9&\#x27; shoe factory fire as lessons on fire-safety failures, and announced strict punishment of five categories of serious fire hazards and violations, urging the public to report nearby fire risks.

rss · 中新网国内 · Dec 24, 02:36

**「Background」** The Taiyuan &quot;11·8&quot; fire at the Haosheng International Apartment, which occurred on November 8 and remains under investigation by the National Fire and Rescue Bureau, is the incident behind this disclosure. The building involved more than 470 property owners and dozens of commercial operators.

**「Stricter fire-safety enforcement targets multi-business buildings」** The National Fire and Rescue Bureau&\#x27;s campaign against five categories of serious fire hazards, announced on November 15, 2026, required all relevant social units and venues to complete self-inspection and rectification by November 30, 2026. As of December 24, 2026, the bureau reported that 86,000 hazards had been identified and handled. The Taiyuan &\#x27;11·8&\#x27; fire, which involved a building with more than 470 property owners and dozens of operating venues, illustrates the enforcement focus on multi-business buildings where owners and operators have disabled fire equipment, occupied stairwells, and left floors unmanaged. Owners and managers of such buildings face inspection and penalties, while the public is encouraged to report hazards.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/11/15/ARTIsXafexfqVA94epV7uWNk261115.shtml">国家消防救援局：从严从重查处严重火灾隐患和消防安全违法行为_新闻频...</a></li>
<li><a href="https://news.qq.com/rain/a/20261224A071HH00">国家消防救援局通报五类严重火灾隐患整治进展：发现并处理隐患8.6万处</a></li>

</ul>
</details>

**Tags**: `#fire safety`, `#multi-business management`, `#National Fire and Rescue Bureau`, `#Taiyuan`, `#enforcement`

---

<a id="item-china-news-5"></a>
### [Former Dalian Tax Official Gu Zhaochun Under Investigation](https://www.chinanews.com.cn/gn/2026/12-24/10753903.shtml) ⭐️ 7.0/10

On December 24, 2026, the Central Commission for Discipline Inspection&\#x27;s discipline inspection group stationed at the State Taxation Administration and the Liaoning Provincial Supervisory Commission announced that Gu Zhaochun, former first-level inspector of the Dalian Municipal Tax Service of the State Taxation Administration, is under investigation for suspected serious disciplinary and legal violations. According to the announcement, Gu is undergoing disciplinary review by the discipline inspection group and supervisory investigation by the Liaoning Provincial Supervisory Commission.

rss · 中新网国内 · Dec 24, 01:35

**「Background」** Gu Zhaochun previously served as a first-level inspector at the Dalian tax bureau, a senior position in the tax administration, before the investigation was announced.

**Tags**: `#anti-corruption`, `#tax administration`, `#Dalian`, `#discipline inspection`, `#official investigation`

---

<a id="item-china-news-6"></a>
### [Fourth criminal procedure law amendment adds prohibition of presumption of guilt](https://www.chinanews.com.cn/gn/2026/12-24/10753904.shtml) ⭐️ 7.0/10

On November 2, 2026, the draft amendment to the Criminal Procedure Law was submitted for first review to the 25th session of the 14th NPC Standing Committee, marking the fourth revision since the law&\#x27;s enactment in 1979. The draft adds &quot;prohibition of presumption of guilt&quot; \(禁止有罪推定\) after Article 12, which currently states that no one shall be determined guilty without a court judgment. Legal scholar Fan Chongyi, who has participated in every revision of the law, advised lawmakers to instead amend Article 12 to read &quot;no one shall be deemed guilty without a court judgment,&quot; arguing the draft&\#x27;s wording reverses the protective intent by imposing obligations on investigators rather than safeguarding defendants&\#x27; rights.

rss · 中新网国内 · Dec 24, 01:15

**「Background」** The 1996 amendment first established the presumption of innocence principle in Article 12, and the 2012 amendment added &quot;respect and protect human rights&quot; to the law. Fan Chongyi, a professor at China University of Political Science and Law, has been involved in the law&\#x27;s drafting and all subsequent revisions since 1979.

**Tags**: `#criminal procedure law`, `#legislative amendment`, `#China`, `#NPC Standing Committee`, `#legal reform`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Italian regulator finds pay-to-delay deals for ranibizumab violated antitrust](https://www.statnews.com/pharmalot/2026/12/23/italian-regulator-finds-novartis-genentech-samsung-biogen-violated-antitrust-rules/?utm_campaign=rss) ⭐️ 7.0/10

The Italian Competition Authority found that Novartis, Genentech, Samsung, and Biogen reached illegal pay-to-delay agreements to divide U.S. and European markets for ranibizumab eye medications, the active ingredient in Lucentis and Susvimo and several biosimilar versions. The regulator&\#x27;s finding, reported December 23, 2026, concluded the companies used patent-litigation settlements in which brand-name makers compensated rivals to delay launching lower-cost biosimilars, extending monopolies on higher-cost treatments for age-related macular degeneration and other conditions.

rss · STAT News · Dec 23, 15:28

**「Background」** Ranibizumab, the active ingredient in Lucentis and Susvimo, treats age-related macular degeneration and other eye conditions. In a pay-to-delay agreement, a brand-name drugmaker settles patent litigation by paying a generic rival to delay launching a lower-cost version, which critics say extends the brand&\#x27;s market monopoly and keeps prices high.

**「Antitrust ruling on ranibizumab market split」** The Italian Competition Authority&\#x27;s Dec. 23, 2026 decision formally finds that Samsung Bioepis, Biogen, Genentech, and Novartis violated EU competition rules by using pay-to-delay agreements to divide U.S. and European markets for ranibizumab-containing eye drugs. The finding covers the active ingredient in Lucentis and Susvimo and several biosimilars, and it identifies a concrete market allocation that delayed lower-cost biosimilar entry; under EU law, such a finding can trigger fines and orders to stop the conduct.

<details><summary>References</summary>
<ul>
<li><a href="https://en.agcm.it/en/media/press-releases/2026/12/I868">AGCM - Italian Competition Authority finds anti-competitive ...</a></li>
<li><a href="https://www.reuters.com/legal/litigation/italy-antitrust-finds-samsung-bioepis-biogen-genentech-novartis-breached-eu-2026-12-23/">Italy antitrust finds Samsung Bioepis, Biogen, Genentech ...</a></li>
<li><a href="https://www.statnews.com/pharmalot/2026/12/23/italian-regulator-finds-novartis-genentech-samsung-biogen-violated-antitrust-rules/">Italian regulator finds Novartis, Genentech, Samsung, and ...</a></li>

</ul>
</details>

**Tags**: `#antitrust`, `#pharmaceuticals`, `#ranibizumab`, `#age-related macular degeneration`, `#regulatory decision`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US and China extend trade truce by six months](https://www.ft.com/content/07d20f82-4e8e-45da-98a8-cd3a722f23c5?syn-25a6b1a6=1) ⭐️ 9.0/10

US Treasury Secretary Scott Bessent said the US and China agreed to extend their trade truce by six months, moving the Busan Agreement&\#x27;s expiration to July.

rss · Financial Times · Dec 23, 23:07

**「Background」** The Busan Agreement is the US-China trade truce that paused a tariff war in which US duties on Chinese imports reached 145%; it had been extended in September to run to January 2027, and the new six-month extension moves its expiry to July 10, 2027.

**「Impact」** The extension keeps tariff snapbacks, port fees, and China&\#x27;s rare earth export controls paused until July, giving importers and exporters of affected goods continued relief from higher costs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-23/us-china-to-extend-trade-truce-by-six-months-bessent-says">US , China to Extend Trade Truce by Six Months... - Bloomberg</a></li>
<li>US, China Extend Trade Truce To July 10... Which Means Nothing If The Chip Bill Becomes Law | ZeroHedge</li>
<li>Trump administration says the US and China have agreed to extend their trade truce for 6 months</li>

</ul>
</details>

**Tags**: `#US-China trade`, `#trade policy`, `#tariffs`, `#global economy`, `#Scott Bessent`

---

<a id="item-finance-news-2"></a>
### [US-China Trade Truce Extended, Stocks Rally as Inflation Persists](https://www.bloomberg.com/news/videos/2026-12-24/bloomberg-news-now-video) ⭐️ 8.0/10

The US and China extended their trade truce, and US stocks rallied while inflation remained elevated, Bloomberg reported.

rss · Bloomberg Markets · Dec 24, 01:27

**「Background」** The US and China agreed Wednesday to extend their existing trade truce by six months, continuing a pause in trade tensions.

<details><summary>References</summary>
<ul>
<li>U.S., China extend trade truce by six months as Trump weighs AI chip export bill</li>
<li>US, China agree to extend trade truce for another 6 months, Trump says</li>

</ul>
</details>

**Tags**: `#US-China trade`, `#inflation`, `#stock market`, `#trade policy`, `#geopolitics`

---

<a id="item-finance-news-3"></a>
### [US and China Extend Trade Truce by Six Months](https://www.bloomberg.com/news/videos/2026-12-24/us-and-china-agree-to-extend-trade-truce-video) ⭐️ 8.0/10

The US and China agreed to extend their trade truce by six months, giving both sides more time to negotiate tariff disagreements, according to Bloomberg. The extension comes as an ongoing dispute over Nvidia and a congressional move to impose new export controls threaten to reignite tensions.

rss · Bloomberg Markets · Dec 24, 00:49

**「Background」** The truce is an extension of the Busan Agreement, which was set to expire; the new deadline is July 10, 2027. The extension comes amid an ongoing Nvidia scandal and a congressional push for new export controls that could reignite tensions.

**「Impact」** The extension reduces near-term tariff escalation risk for businesses and investors exposed to US-China trade, though the Nvidia dispute and proposed export controls remain unresolved.

<details><summary>References</summary>
<ul>
<li>U.S., China extend trade truce by six months as Trump weighs AI chip export bill</li>
<li>US, China agree to extend trade truce 6 more months - POLITICO</li>

</ul>
</details>

**Tags**: `#US-China trade`, `#tariffs`, `#trade policy`, `#export controls`, `#Nvidia`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Ollie Robinson says England stronger without Stokes as rankings milestone](https://www.theguardian.com/sport/2026/dec/23/ollie-robinson-england-stronger-team-without-ben-stokes-cricket) ⭐️ 9.0/10

England bowler Ollie Robinson became the No 1 in the Test bowling rankings on Wednesday after taking five wickets in the first Test win over South Africa in Johannesburg, while Joe Root&\#x27;s century made him the top-ranked Test batsman, the first time since 1959 that England have held both top spots. Robinson said England are a stronger team without Ben Stokes, recalling that a three-seamer attack with Stokes &quot;flogged ourselves early on&quot; and &quot;got hurt as a team.&quot; The rankings are confirmed by the ICC; Robinson&\#x27;s assessment of the team balance is his own opinion.

rss · The Guardian Sport · Dec 23, 15:00

**「Background」** England beat South Africa in the first Test in Johannesburg last week, with Robinson taking five wickets and Root scoring a century. Robinson&\#x27;s comments refer to England&\#x27;s previous setup, in which Stokes served as a fourth bowling option and left only three specialist seamers, a configuration he says overworked the attack.

**「Second Test to test England&\#x27;s new balance」** England&\#x27;s four-seamer attack, which Ollie Robinson credits for the first Test win in Johannesburg, will be tested again in the second Test against South Africa at Centurion, starting 26 December, with the Basil D&\#x27;Oliveira Trophy and World Test Championship points at stake. The match is the first opportunity to see whether the balance that propelled Robinson to No. 1 in the bowling rankings can be sustained without Stokes in the bowling lineup.

<details><summary>References</summary>
<ul>
<li>England tour of South Africa 2026/27 - Fixtures &amp; Results</li>
<li>Matches | ICC World Test Championship | ICC</li>

</ul>
</details>

**Tags**: `#cricket`, `#Test rankings`, `#England cricket`, `#Ollie Robinson`, `#Joe Root`

---

<a id="item-culture-news-2"></a>
### [Clint Eastwood dies at 96; Hollywood pays tribute](https://www.bbc.co.uk/news/articles/cmeww1742pv7o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

Actor and director Clint Eastwood died of natural causes at age 96 on Tuesday at his ranch in Carmel, California, his spokesperson said. Tributes poured in from Hollywood figures including Arnold Schwarzenegger, Steven Spielberg, and Barbra Streisand, who praised his seven-decade career and his impact on American cinema.

rss · BBC Entertainment &amp; Arts · Dec 23, 16:02

**「Background」** Eastwood appeared in more than 60 films over a seven-decade career, gaining fame as the Man With No Name in Sergio Leone&\#x27;s Dollars trilogy and as Dirty Harry. He won four competitive Oscars, including best director and best picture for Unforgiven \(1992\) and Million Dollar Baby \(2004\).

**Tags**: `#Clint Eastwood`, `#Hollywood`, `#American cinema`, `#film`, `#obituary`

---

<a id="item-culture-news-3"></a>
### [BBC appeals to UN over Iran&\#x27;s &\#x27;military target&\#x27; threat](https://www.bbc.co.uk/news/articles/cm5yy3yleev6o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

The BBC has appealed to the United Nations after Iran declared it a &\#x27;hostile media network&\#x27; and an Iranian military official said the broadcaster could be a &\#x27;military target.&\#x27; In a filing with UN Special Rapporteurs and the UN fact-finding mission on Iran, the corporation detailed threats against BBC News Persian journalists and their families, including death threats online and harassment of relatives in Iran. The broadcaster, which reaches about 24 million people weekly in Iran, said the designation under Iran&\#x27;s September 2025 espionage laws carries penalties including the death penalty.

rss · BBC Entertainment &amp; Arts · Dec 23, 20:17

**「Background」** BBC News Persian&\#x27;s website has been blocked in Iran since 2006 and its satellite signals are frequently jammed under an official ban on foreign TV channels. The UN fact-finding mission previously found that Iranian authorities threatened and intimidated BBC Persian journalists working abroad in 2022, and Iran&\#x27;s foreign ministry designated the outlet a &\#x27;terrorist&\#x27; organisation that same year.

**「Impact」** The appeal comes as BBC News Persian staff face concrete security risks: the corporation says staff are not based in Iran because of &\#x27;constant and often escalating jeopardy,&\#x27; and that authorities have ordered the confiscation of assets of Iranian journalists in exile. The BBC&\#x27;s counsel, Jennifer Robinson, said declaring the BBC a legitimate military target &\#x27;represents a dangerous escalation&\#x27; and that deliberate targeting of journalists is a war crime.

**Tags**: `#Press freedom`, `#Iran`, `#BBC News Persian`, `#United Nations`, `#Journalist safety`

---

<a id="item-culture-news-4"></a>
### [Manchester United bottom at Christmas for first time since 1936](https://www.theguardian.com/football/2026/dec/23/manchester-united-nottingham-forest-game-most-important-of-our-lives-senne-lammens-pochettino) ⭐️ 7.0/10

Manchester United are bottom of the Premier League at Christmas for the first time since 1936, having taken 11 points from their opening 16 matches under Mauricio Pochettino. Goalkeeper Senne Lammens said the team must treat Sunday&\#x27;s home game against Nottingham Forest as the &quot;most important game of our lives.&quot; Captain Bruno Fernandes insisted the club will stay up after a 3-2 loss at reigning champions Arsenal on 20 December.

rss · The Guardian Sport · Dec 23, 12:13

**「Background」** Manchester United have not been bottom of the top flight on Christmas Day since 1936, and this season they have taken only 11 points from 16 matches under Mauricio Pochettino. The club&\#x27;s previous Christmas bottom came in the pre-Premier League era, making the current position a historic low for the modern club.

**「Relegation stakes at Old Trafford」** Manchester United&\#x27;s bottom-place position at Christmas makes their home match against Nottingham Forest on 27 December at Old Trafford a decisive fixture in their relegation battle, with the result directly affecting whether they remain in the drop zone. The club have two home games coming up, and a win would be their first step toward escaping the bottom three.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fotmob.com/en-GB/matches/nottingham-forest-vs-manchester-united/3gnwkc">Man United vs Nottm Forest - live score, predicted lineups and...</a></li>
<li><a href="https://www.sofascore.com/football/match/manchester-united-nottingham-forest/osK">Manchester United vs Nottingham Forest live score... | Sofascore</a></li>

</ul>
</details>

**Tags**: `#Premier League`, `#Manchester United`, `#relegation battle`, `#Senne Lammens`, `#Mauricio Pochettino`

---

<a id="item-culture-news-5"></a>
### [Lazio&\#x27;s Supercoppa win caps Gattuso&\#x27;s turnaround](https://www.theguardian.com/football/2026/dec/23/lazio-revival-gennaro-gattuso-supercoppa-italiana-inter) ⭐️ 7.0/10

Lazio won the Supercoppa Italiana, beating Inter, in a result that caps a remarkable turnaround under manager Gennaro Gattuso. The victory comes four months after Lazio&\#x27;s humiliating Coppa Italia exit to Serie B side Mantova in Gattuso&\#x27;s first official game in charge, a match played before an attendance of just 5,528 amid a fan boycott. The win confirms Lazio&\#x27;s status as Serie A leaders and marks a major trophy for the club under Gattuso.

rss · The Guardian Sport · Dec 23, 13:00

**「Background」** Lazio had reached the Coppa Italia final in May but were eliminated by Serie B side Mantova in Gattuso&\#x27;s first official game in August, with only 5,528 fans attending. The low turnout reflected a boycott by supporters in a long-running feud with owner Claudio Lotito.

**「Impact」** The Supercoppa Italiana gives Lazio their first major trophy under Gattuso and strengthens their position at the top of Serie A, validating the manager&\#x27;s overhaul after the August defeat. For the club&\#x27;s supporters, the result offers a direct counter to the apathy and anger that defined the start of the season, though the long-running feud with owner Claudio Lotito remains unresolved.

**Tags**: `#Italian football`, `#Lazio`, `#Gennaro Gattuso`, `#Supercoppa Italiana`, `#Serie A`

---
{% endraw %}
