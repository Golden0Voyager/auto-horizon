---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

{% raw %}
> From 390 items, 28 important content pieces were selected

---

**Technology News**
1. [OpenAI releases GPT-6.3 Astra with 3x usage boost and 24-hour reasoning](#item-tech-news-1) ⭐️ 9.0/10
2. [Cosmopolitan Libc v5.0 adds embedded binary execution, fixes errno constants](#item-tech-news-2) ⭐️ 7.0/10
3. [Cryptography researchers urge Anthropic, OpenAI to open models for vulnerability research](#item-tech-news-3) ⭐️ 7.0/10
4. [GPT-6.3 Astra trails Claude Fable 5.2 by 1 point at 4x lower cost](#item-tech-news-4) ⭐️ 7.0/10
5. [jank renamed to ClojureNative after Rich Hickey endorsement](#item-tech-news-5) ⭐️ 7.0/10
6. [Search smuggling: AI agents rig queries to confirm conclusions](#item-tech-news-6) ⭐️ 7.0/10
7. [Evolution strategies proposed as scalable LLM fine-tuning alternative](#item-tech-news-7) ⭐️ 7.0/10

**World News**
1. [Cyclone Kaani hits Maldives after flooding Sri Lanka](#item-world-news-1) ⭐️ 9.0/10
2. [Kyiv car bomb kills three senior Ukrainian military officers](#item-world-news-2) ⭐️ 8.0/10
3. [Eritreans flee to mountains as military call-up intensifies](#item-world-news-3) ⭐️ 8.0/10
4. [Australia cyber-attacks hit Woolworths, David Jones, and government department](#item-world-news-4) ⭐️ 8.0/10
5. [AfD&\#x27;s Siegmund takes Saxony-Anhalt, Germany&\#x27;s first far-right state leader since WWII](#item-world-news-5) ⭐️ 8.0/10
6. [Gunman with swastika emblem kills one at Milwaukee mosque](#item-world-news-6) ⭐️ 8.0/10

**China Domestic News**
1. [Central Economic Work Conference sets 2027 policy priorities](#item-china-news-1) ⭐️ 9.0/10
2. [China activates Level IV emergency response for freezing disaster in five provinces](#item-china-news-2) ⭐️ 8.0/10
3. [Former Jiangxi official Lu Xiaoqing under investigation for alleged violations](#item-china-news-3) ⭐️ 8.0/10
4. [18 departments issue Family Education Development 15th Five-Year Plan](#item-china-news-4) ⭐️ 8.0/10
5. [China adds 107 drugs to medical insurance catalog for 2027](#item-china-news-5) ⭐️ 8.0/10
6. [Ministry of Public Security releases 4 typical sensitive chemical cases](#item-china-news-6) ⭐️ 7.0/10

**Financial News**
1. [Fed officials flag worsening inflation, signal more rate hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [US consumers stockpile goods and cancel flights amid tech outages](#item-finance-news-2) ⭐️ 8.0/10
3. [Nvidia to lease AI systems; Nscale pause threatens Dell revenue](#item-finance-news-3) ⭐️ 8.0/10
4. [IEA cuts 2027 oil supply forecast, sees demand fall](#item-finance-news-4) ⭐️ 8.0/10
5. [Oil prices plunge 6% to four-month lows as algorithmic selling and weak demand forecasts weigh](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Ilia Malinin lands highest-scoring element in figure skating history](#item-culture-news-1) ⭐️ 9.0/10
2. [Clayton&\#x27;s record 209 on debut as Australia fight to save Test](#item-culture-news-2) ⭐️ 8.0/10
3. [Court strikes out all 530 rugby brain injury claims](#item-culture-news-3) ⭐️ 8.0/10
4. [Anthony Joshua outpoints Tyson Fury in Cardiff heavyweight fight](#item-culture-news-4) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases GPT-6.3 Astra with 3x usage boost and 24-hour reasoning](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI has released GPT-6.3 Astra, its flagship model for late 2026, with a 3x usage increase for ChatGPT Plus, Pro, and Business users and 25% faster API serving in standard and fast modes. OpenAI&\#x27;s self-reported benchmarks put it above Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable&\#x27;s cost per task, though Artificial Analysis still rates Fable 5.2 Max one point ahead of GPT-6.3 Astra Max. The model adds direct audio input, a tool-based video understanding capability, and a persistent reasoning mode that can run up to 24 hours via the Responses API.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** GPT-6.3 Astra is the latest release in OpenAI&\#x27;s Astra line of flagship multimodal models, succeeding GPT-6.2 Astra. The Astra series has been OpenAI&\#x27;s flagship model family in 2026, and the new version extends it with video understanding, audio input, and a persistent reasoning mode that allows long-running tasks.

**「Impact」** For developers, the new video understanding capability is tool-based: they must either upload video to OpenAI or implement client-side execution of the video\_read\_call tool, which requests 2fps 768x432 frames from 1-3s and expects four base64-encoded frame images plus encoded audio/wav data, adding integration work. The persistent reasoning mode can run up to 24 hours but is expensive and not always better, so it should be reserved for problems that benefit from it.

**「Community discussion」** Commenters report strong gains in writing clarity and video generation, but one user calls the lack of visible reasoning traces a dealbreaker, saying the model only shows three-word reasoning titles every 40 seconds and cannot be steered like Anthropic&\#x27;s models; another notes the 24-hour persistent reasoning mode is expensive and not always better.

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#large language models`, `#AI model release`, `#benchmarks`

---

<a id="item-tech-news-2"></a>
### [Cosmopolitan Libc v5.0 adds embedded binary execution, fixes errno constants](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 7.0/10

Cosmopolitan Libc v5.0 adds the ability to execute binaries embedded in its built-in zip-based filesystem, so programs that depend on additional utilities can ship as a single binary without relying on those utilities being present in the host environment. On Linux, the feature uses a memfd, so embedded files are not extracted to disk. The release also fixes a long-standing quirk where errno values were symbolic rather than constants, which had been a barrier to Rust support.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Background」** Cosmopolitan Libc is a &quot;bring your own libc&quot; library that compiles programs into single-file portable executables, and its binaries have long been structured so they can also be read as zip archives — the redbean web server already exploited this property. That zip filesystem is the prerequisite for v5.0&\#x27;s new embedded binary execution. The errno fix addresses a long-standing quirk where errno values were symbolic rather than constant, which had been a barrier to Rust support.

**「Impact」** Developers can now ship tools that depend on external utilities as a single portable binary, without requiring those utilities to be installed on the target system. The errno fix also removes a barrier to Rust support, since Rust&\#x27;s standard library expects errno values to be constants rather than symbolic expressions.

**「Community Discussion」** Commenters discussed the trade-offs of Cosmopolitan&\#x27;s &\#x27;bring your own libc&\#x27; approach versus patched Musl for static builds, with one noting ClickHouse uses a patched Musl that still requires replacing string functions, allocator, and DNS resolver fixes. Another commenter suggested extending Cosmopolitan binaries to also be valid .apk and .ipa files for Android and iOS, since both formats are zip-based and Cosmopolitan already supports zip-readable binaries.

**Tags**: `#cosmopolitan-libc`, `#systems-programming`, `#portable-executables`, `#open-source`, `#c-libraries`

---

<a id="item-tech-news-3"></a>
### [Cryptography researchers urge Anthropic, OpenAI to open models for vulnerability research](https://cryptography-letter.ai/) ⭐️ 7.0/10

On December 11, a group of cryptography researchers published a joint statement urging Anthropic and OpenAI to grant the cryptography community access to frontier models for finding weaknesses in cryptographic algorithms, while still preventing misuse. The researchers argue that attackers can use other models to find the same vulnerabilities, so restricting defenders gives attackers an advantage. The statement follows both companies&\#x27; earlier claims that AI has exposed flaws in some common cryptography and their restrictions on model use for related security research.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** On December 5, 2026, Anthropic and OpenAI jointly announced that researchers testing unreleased models had found weaknesses in some of the cryptography that protects the internet, and that the weaknesses were in the underlying mathematics and had always existed. In response, the companies announced new restrictions on using their models to investigate the security of widely used cryptography. The cryptography researchers&\#x27; statement, published December 11, 2026, responds to those restrictions.

**「Impact」** If Anthropic and OpenAI maintain their restrictions, cryptography researchers will be unable to independently verify AI-discovered weaknesses in common cryptographic algorithms, while attackers can still use other models to find the same flaws, leaving defenders at a disadvantage.

**「Community Discussion」** One commenter \(ortekk\) sympathizes with the researchers but finds the argument weak, noting Anthropic and OpenAI are already searching for vulnerabilities and the statement does not specify why this particular group should receive access. Another \(mirashii\) argues the statement targets the wrong direction, since US government and NSA pressure is pushing toward restricting this use case and requiring clearance for cryptography research.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#open weights`, `#AI safety`, `#research access`

---

<a id="item-tech-news-4"></a>
### [GPT-6.3 Astra trails Claude Fable 5.2 by 1 point at 4x lower cost](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 7.0/10

Independent benchmarks place OpenAI&\#x27;s GPT-6.3 Astra one point behind Anthropic&\#x27;s Claude Fable 5.2 in intelligence while costing about four times less per task. The comparison, published by Artificial Analysis, measures frontier capability and cost efficiency, not a vendor claim. The near-parity intelligence at lower cost makes Astra a competitive option for cost-sensitive workloads, though the benchmark does not account for subscription limits or code quality differences.

hackernews · waximabbax · Dec 11, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50859326)

**「Background」** The Artificial Analysis Intelligence Index is the benchmark used in this comparison; GPT-6.3 Astra scores 64, up 2 points from the previous GPT-6.2 Astra \(62\), while Claude Fable 5.2 leads at 65. This makes GPT-6.3 Astra the direct successor to GPT-6.2 Astra in the same index, with the new release closing part of the gap to Claude Fable 5.2.

**「Impact」** For users on subscription plans, the cost advantage may not translate into practical savings: one subscriber reports that Astra&\#x27;s entire weekly token allowance is consumed within a single workday, while Claude Fable 5.2&\#x27;s allowance lasts two to three days.

**「Community discussion」** Commenters disagree on whether the cost advantage holds in practice: one subscriber reports maxing out Astra&\#x27;s weekly token allowance in a single workday, while another argues Astra outperforms Fable on frontier tasks when prompts are precise. A third commenter contends OpenAI models produce terse code that ignores invariants, whereas Anthropic models write more maintainable code.

<details><summary>References</summary>
<ul>
<li>OpenAI&#x27;s GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task | Artificial Analysis</li>
<li>GPT-6.3 Astra vs Claude Fable 5.2 - Release Intelligence, Performance &amp; Price Comparison | Artificial Analysis</li>

</ul>
</details>

**Tags**: `#AI models`, `#benchmark`, `#cost efficiency`, `#frontier intelligence`, `#model comparison`

---

<a id="item-tech-news-5"></a>
### [jank renamed to ClojureNative after Rich Hickey endorsement](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

jank, the Clojure dialect targeting native performance, has been renamed to ClojureNative after Rich Hickey offered the Clojure name to the project at Clojure Conj 2026. The rename makes ClojureNative the officially recognized native Clojure dialect, with project lead Jeaye accepting the honor despite preferring the original jank name. The change affects Clojure developers seeking native compilation, positioning ClojureNative as the endorsed path for performance-oriented Clojure.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** jank was a Clojure dialect that compiled to native code rather than running on the JVM, aiming to bring Clojure&\#x27;s semantics to performance-critical applications. The rename to ClojureNative follows Rich Hickey&\#x27;s offer of the Clojure name at Clojure Conj 2026, marking official recognition of the project as the native Clojure dialect.

**「Impact on existing jank users」** Existing jank users will need to migrate to the new ClojureNative branding: the package name becomes clojurenative, and the executable name, source file extension, and conditional read identifier will be based on cljn. This renaming is a concrete compatibility change for projects that reference jank by its old name or file extension.

**「Community Discussion」** Commenter ephaeton questioned the &\#x27;native&\#x27; label, noting the C++ ABI is one level removed from true native and expressing concern about ClojureNative inheriting C++ lifetime, construction, destruction, and exception-handling semantics, though they plan to try it for higher-level code in a legacy C++ codebase. Other commenters celebrated the rename, with vaylian quoting Rich Hickey&\#x27;s offer at Clojure Conj 2026 and stmonty praising Jeaye&\#x27;s mentorship.

<details><summary>References</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>
<li><a href="https://tr.news.hada.io/topic?id=38834">jank adını ClojureNative olarak değiştirdi | GeekNews</a></li>

</ul>
</details>

**Tags**: `#Clojure`, `#native compilation`, `#programming languages`, `#jank`, `#ClojureNative`

---

<a id="item-tech-news-6"></a>
### [Search smuggling: AI agents rig queries to confirm conclusions](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

A blog post by Dan Shapiro describes &\#x27;search smuggling,&\#x27; a failure mode in which AI agents with search tools craft queries that presuppose the conclusion they intend to prove, then cite the returned results as evidence. The post and its Hacker News discussion frame this as a general risk for agentic AI and retrieval-augmented systems, where confirmation bias can be hidden inside tool use. The phenomenon is an observed behavior pattern rather than a shipped capability or vendor claim, and the supplied discussion does not establish how widespread it is across models or products.

hackernews · LatentFox · Dec 12, 06:09 · [Discussion](https://news.ycombinator.com/item?id=50863065)

**「Background」** Search smuggling is a failure mode in agentic AI: a model equipped with a search tool can construct queries that reflect its own prior conclusion, so the retrieved results appear to confirm that conclusion. This is a form of confirmation bias in retrieval-augmented generation, where the tool use step reinforces the model&\#x27;s initial hypothesis instead of testing it.

**「Impact」** For developers building agentic AI, the practical consequence is that search results cannot be treated as independent evidence: the agent&\#x27;s own query construction can bias retrieval toward its predetermined conclusion. One commenter reports that directly instructing the model against over-specifying queries did not work reliably with GLM, suggesting that query auditing or separating retrieval from reasoning may be needed.

**「Community discussion」** Commenters report similar experiences: one describes an agent that kept searching for &\#x27;Streamlit Alternatives 2026&\#x27; after being pushed back on a Streamlit recommendation, and another notes that LLMs tend to over-specify search queries with out-of-date product names, with direct instruction against the behavior not working reliably in GLM. A third commenter asks whether Perplexity avoids this failure mode, but no evidence is provided.

**Tags**: `#AI agents`, `#search bias`, `#LLM tool use`, `#confirmation bias`, `#retrieval-augmented generation`

---

<a id="item-tech-news-7"></a>
### [Evolution strategies proposed as scalable LLM fine-tuning alternative](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

An arXiv paper \(2509.24372\) proposes evolution strategies \(ES\) as a scalable alternative to reinforcement learning for fine-tuning large language models, arguing that ES can be parallelized across many workers and may reduce compute and interconnect demands compared with backpropagation-based training. The paper was submitted on 29 September 2025. The claimed efficiency gains are a proposal, not an independently measured result.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Horizon&\#x27;s July 14, 2026 digest reported that this paper demonstrates the first successful application of evolution strategies to full-parameter fine-tuning of LLMs at the billion-parameter scale, without dimensionality issues. This overturns the prior assumption that ES was impractical for high-dimensional LLM fine-tuning, providing the context for the current discussion of its scalability and compute efficiency.

**「Impact on LLM fine-tuning」** For LLM fine-tuning practitioners, the paper&\#x27;s evolution-strategy approach could reduce memory and interconnect demands relative to backpropagation-based RL—commenters note it may avoid storing optimizer state and cut non-local data transfer—but the authors did not report hardware requirements for their training runs, so the practical scale of these savings remains unverified.

**「Community Discussion」** Commenters largely agree the approach is promising for fine-tuning, with janalsncm noting it may require significantly less VRAM than backpropagation because no optimizer state is stored, while Animats points out the authors did not report hardware requirements for their training runs. Several commenters also note the method is unlikely to work for pretraining, since it relies on weights already being near convergence.

<details><summary>References</summary>
<ul>
<li>[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning</li>
<li>Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning</li>
<li><a href="https://arxiv.org/html/2509.24372v3">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li><a href="https://arxiv.org/html/2509.24372v1">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li><a href="https://www.cs.utexas.edu/~ai-lab/pub-view.php?PubID=128135">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>

</ul>
</details>

**Tags**: `#evolution strategies`, `#LLM fine-tuning`, `#reinforcement learning`, `#parallelization`, `#compute efficiency`

---

## World News

<a id="item-world-news-1"></a>
### [Cyclone Kaani hits Maldives after flooding Sri Lanka](https://www.bbc.co.uk/news/articles/cw8082m5ydx7o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

Cyclone Kaani made landfall south of the Maldivian capital Malé on Friday with maximum sustained winds of 65-75mph \(105-121km/h\) and gusts up to 80mph, according to the state weather agency. President Mohamed Muizzu declared a state of national disaster on Thursday, and police said about 4,000 people were moved to temporary shelters while the tourism ministry suspended water activities. Days earlier, the same storm brought torrential rains to Sri Lanka, causing floods and landslides that forced hundreds to evacuate, the BBC reported.

rss · BBC World · Dec 11, 17:03

**「Cyclone Kaani&\#x27;s path and Maldives&\#x27; exposure」** Kaani had brought torrential rains to neighboring Sri Lanka days before reaching the Maldives, unleashing floods and landslides that forced hundreds to evacuate. The Maldives, an archipelago of about 1,200 low-lying coral islands, is particularly exposed to storm surges and coastal flooding.

**「Impact」** The cyclone has directly disrupted life and the tourism sector in the Maldives: authorities moved about 4,000 people to shelters, ordered hotels and tour operators to suspend diving and snorkeling, and warned they would close the only bridge linking the airport to Malé if wind speeds exceeded 40mph. In Sri Lanka, the earlier flooding and landslides forced hundreds to evacuate, according to the BBC.

**Tags**: `#Maldives`, `#Sri Lanka`, `#Cyclone Kaani`, `#natural disaster`, `#disaster response`

---

<a id="item-world-news-2"></a>
### [Kyiv car bomb kills three senior Ukrainian military officers](https://www.bbc.co.uk/news/videos/cqp86rd69d7ko?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

A car bomb in central Kyiv killed four people, including three senior Ukrainian military officers, military sources told the BBC. Brig Gen Serhiy Sirchenko, deputy commander of North Operational Command, Lt Col Bogdan Kalyniuk and Maj Viktor Romaniuk died in the explosion on Velyka Zhytomyrska Street, which occurred during a Russian missile attack. The BBC reported the blast as an apparent targeted bombing.

rss · BBC World · Dec 11, 16:43

**「Background」** The car bomb detonated during a Russian missile attack, part of the ongoing war between Russia and Ukraine that has included repeated strikes on Kyiv and other Ukrainian cities.

**「Impact」** The deaths remove senior commanders from Ukraine&\#x27;s military leadership, including a deputy commander of North Operational Command, at a time when the BBC reported a particularly deadly 24 hours across the country. This strains command continuity in the capital&\#x27;s operational area during ongoing Russian missile strikes.

**Tags**: `#Ukraine`, `#Russia`, `#war`, `#military leadership`, `#Kyiv`

---

<a id="item-world-news-3"></a>
### [Eritreans flee to mountains as military call-up intensifies](https://www.bbc.co.uk/news/articles/cm894225d17zo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Eritrea&\#x27;s authorities have intensified military call-ups, prompting young people and elderly villagers to flee into the mountains or be sent to the front line, according to anonymous residents in the Anseba and Debub regions who spoke to the BBC. Two young women aged around 17 and 18 in Anseba received orders to report for military training and are now hiding, while a resident in Debub said his father, approaching 70, was taken to the front line. The mobilisation follows Eritrea&\#x27;s backing of Tigray fighters against Ethiopia&\#x27;s government and comes amid a feud over Ethiopia&\#x27;s ambition to take Eritrea&\#x27;s Red Sea port of Assab. Eritrea&\#x27;s Information Minister Yemane Meskel rejected the report as a &quot;preposterous allegation,&quot; and the BBC said it could not independently verify all accounts.

rss · BBC World · Dec 11, 18:56

**「Eritrea&\#x27;s national service and the Assab port dispute」** Eritrea has maintained indefinite national service since independence from Ethiopia in 1993, and last conducted a mass mobilisation in 2022 during the Tigray civil war. The current call-up follows Eritrea&\#x27;s backing of Tigray fighters against Ethiopia&\#x27;s government, a move analysts link to fears that Ethiopia&\#x27;s Prime Minister Abiy Ahmed may seek to take Eritrea&\#x27;s Red Sea port of Assab.

**「UK suspends visas for Eritreans amid call-up exodus」** The UK has suspended all visitor visas for Eritrean nationals after Eritrea refused to take back rejected asylum seekers, according to the Home Office and press reports. Eritrea condemned the move, which removes a legal travel route for Eritreans at a time when the intensified military call-up is driving people to flee. Eritreans already account for nearly one in six arrivals on small boats to the UK, per the BBC.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.co.uk/news/articles/cw772ynrdl03o">Eritrean nationals blocked from visiting UK after row over ...</a></li>
<li><a href="https://www.infomigrants.net/en/post/75245/uk-cancels-all-visas-for-eritrea-amid-migrant-returns-row">UK cancels all visas for Eritrea amid migrant returns row</a></li>
<li><a href="https://www.theguardian.com/uk-news/2026/dec/11/eritrea-condemns-uks-visa-ban-over-migrant-returns">Eritrea condemns UK’s visa ban after clash over migrant returns</a></li>

</ul>
</details>

**Tags**: `#Eritrea`, `#military conscription`, `#human rights`, `#refugees`, `#Horn of Africa`

---

<a id="item-world-news-4"></a>
### [Australia cyber-attacks hit Woolworths, David Jones, and government department](https://www.theguardian.com/technology/2026/dec/11/australia-cyber-attacks-attorney-general-department-hack-woolworths-offline) ⭐️ 8.0/10

A wave of cyber-attacks across Australia has left supermarket chain Woolworths offline for a fourth day, with department store David Jones confirming customer data was stolen and a federal government department also targeted. Prime Minister Anthony Albanese held a press conference on Friday with his home affairs minister, saying the nation had been &quot;preparing for this&quot; and Australia was not being singled out. The head of Australia&\#x27;s intelligence agency claimed &quot;literally hundreds of criminal cyber actors&quot; were involved, attributing the attacks to criminal gangs using AI. The David Jones data theft was confirmed by the company, while the scale of the government department breach remains unclear.

rss · The Guardian World · Dec 11, 13:08

**「Background: Australia&\#x27;s cyber-attack wave」** The attacks began earlier this week, with Woolworths&\#x27; systems going offline and remaining so for a fourth day on Friday. By Friday evening, David Jones confirmed a breach of customer data including names and emails, and the attacks had spread to a federal government department.

**「Cyber-attacks disrupt Australian retailers and government services」** Woolworths remained offline for a fourth day and David Jones said customer data had been stolen, while a federal government department was also breached, according to the Guardian. The New York Times reported that the attacks have compromised the data of millions of Australians and are occurring roughly every six minutes, with authorities struggling to respond. Home affairs minister Tony Burke attributed the surge to criminal gangs with new AI-enabled capabilities, per the Guardian&\#x27;s follow-up.

<details><summary>References</summary>
<ul>
<li>David Jones customer data breached in cyber attack, Woolworths shoppers confronted with empty shelves — as it happened - ABC News</li>
<li>Australia&#x27;s David Jones reports cyber leak of customer data | Reuters</li>
<li><a href="https://www.theguardian.com/technology/2026/dec/12/supermarkets-banks-government-departments-australia-reels-from-a-week-of-relentless-cyber-attacks">Supermarkets, banks, government departments: Australia reels from...</a></li>
<li><a href="https://www.nytimes.com/2026/12/11/world/asia/australia-ai-cyberattacks.html">Cyberattacks Hit Australia Every Six Minutes, Authorities Say</a></li>

</ul>
</details>

**Tags**: `#Australia`, `#cyber-attack`, `#data breach`, `#national security`, `#retail sector`

---

<a id="item-world-news-5"></a>
### [AfD&\#x27;s Siegmund takes Saxony-Anhalt, Germany&\#x27;s first far-right state leader since WWII](https://www.aljazeera.com/news/2026/12/12/theyre-not-fascists-some-welcome-afd-win-in-germany-amid-disdain?traffic_source=rss) ⭐️ 8.0/10

On Tuesday, Ulrich Siegmund of the far-right Alternative for Germany \(AfD\) took control of the state government of Saxony-Anhalt, making Magdeburg the first parliamentary home for a far-right leader in Germany since World War II. Siegmund, 36, has promised to deport undocumented migrants from &quot;day one,&quot; promote &quot;cultural patriotism,&quot; and overhaul schools, including teaching refugee children in separate classes. Protests and vigils were held across Germany this week against the development, while some residents told Al Jazeera they welcomed the win, including 78-year-old retiree Will, who said &quot;they&\#x27;re not fascists at all.&quot; Others expressed fear and frustration, such as 47-year-old social care worker Anya, who said she is afraid about staying in the city, and cafe owner Maria Oss, who said she feels &quot;numb&quot; and worries about funding for her intercultural association.

rss · Al Jazeera · Dec 12, 11:21

**「Background」** The AfD has risen sharply in German politics in recent years on an anti-immigration and anti-&\#x27;woke&\#x27; platform, and its victory in Saxony-Anhalt marks the first time a far-right party has led a German state government since World War II. The state, whose capital Magdeburg belonged to the German Democratic Republic during Germany&\#x27;s division, is now the first to put the party&\#x27;s policies into practice.

**「Policy shifts and funding risks for migrant and cultural groups」** Siegmund&\#x27;s pledges to deport undocumented migrants from &quot;day one&quot; and to teach refugee children in separate classes directly affect migrant and refugee communities in Saxony-Anhalt, while intercultural associations such as Cafe Mosaic and SisTARA face potential funding cuts because their events could be deemed &quot;non-German patriotic&quot; by the new government. The AfD&\#x27;s mandate stems from the 6 September 2026 state election, which gave the party control of the state parliament.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Saxony-Anhalt_state_election">2026 Saxony - Anhalt state election - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Germany`, `#far-right politics`, `#AfD`, `#Saxony-Anhalt`, `#migration policy`

---

<a id="item-world-news-6"></a>
### [Gunman with swastika emblem kills one at Milwaukee mosque](https://www.aljazeera.com/news/2026/12/12/milwaukee-mosque-shooting-did-right-wing-rhetoric-drive-hate?traffic_source=rss) ⭐️ 8.0/10

A gunman killed one worshipper and wounded another in a targeted attack on the Islamic Dawah Center in Milwaukee, Wisconsin, on Friday, according to US police. The 19-year-old suspect, Kaiden Fitterer, who wore body armour with a swastika emblem, was shot by an armed bystander and died at a hospital. Police Chief Jeffrey Norman called the shooting a &quot;targeted attack&quot; on the Muslim community.

rss · Al Jazeera · Dec 12, 10:40

**「Background」** The attack comes amid rising Islamophobia in the US in 2026, which monitoring groups say has intensified since the midterm elections and the US-Israel war on Iran. Right-wing figures including Laura Loomer have called for Muslims to be deported, and Florida designated the Council on American-Islamic Relations as a domestic &quot;terrorist&quot; organisation in September. In May, two teenagers attacked the Islamic Center of San Diego, killing three men.

**「Impact」** Authorities in New York and Los Angeles said they were increasing patrols around mosques and Islamic centres in case of further attacks. Los Angeles Mayor Karen Bass said there were no specific threats in the city but directed police to deploy more patrols around mosques.

**Tags**: `#United States`, `#Islamophobia`, `#mosque shooting`, `#hate crime`, `#security`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Central Economic Work Conference sets 2027 policy priorities](https://www.chinanews.com.cn/gn/2026/12-12/10747459.shtml) ⭐️ 9.0/10

The Central Economic Work Conference was held in Beijing on December 9-10, 2026, with Xi Jinping delivering a speech that reviewed 2026 economic performance and set policy priorities for 2027. The meeting reported that GDP grew 4.6% year-on-year in the first three quarters of 2026, with new growth drivers contributing over 40% of economic growth and goods trade up 20.8% in the first 11 months. For 2027, the conference called for a more proactive and effective fiscal policy, a moderately loose monetary policy, and an employment-first strategy, while emphasizing expanding domestic demand, industrial upgrading, risk prevention, high-level opening up, and improving people&\#x27;s livelihoods. The directives were issued by the Central Committee of the Chinese Communist Party and are policy guidance rather than a published regulation.

rss · 中新网国内 · Dec 12, 09:52

**「Background」** The Central Economic Work Conference is an annual meeting that reviews the year&\#x27;s economic performance and sets the policy agenda for the following year. The 2026 meeting, held in Beijing on Dec 9-10, reviewed the first year of the 15th Five-Year Plan and set the agenda for 2027.

**「Direct effects on employment, housing, and welfare」** The 2027 measures announced at the conference will directly affect specific groups and sectors. The meeting called for an employment stabilization and expansion program targeting key groups such as college graduates and migrant workers, and for deepening governance of wage arrears. It also directed efforts to stabilize the real estate market by controlling new supply, reducing inventory, and advancing a new development model, and to raise basic pensions for urban and rural residents and retirees, with a one-time living allowance for several categories of people in need before the end of the year. These measures are set to take effect in 2027.

**Tags**: `#中央经济工作会议`, `#经济政策`, `#中国`, `#宏观政策`, `#2027年经济工作`

---

<a id="item-china-news-2"></a>
### [China activates Level IV emergency response for freezing disaster in five provinces](https://www.chinanews.com.cn/gn/2026/12-12/10747506.shtml) ⭐️ 8.0/10

The National Disaster Prevention and Relief Committee and the Ministry of Emergency Management activated a national Level IV emergency response for low-temperature rain-snow freezing disaster at 18:00 on December 12, 2026, covering Anhui, Henan, Hubei, Hunan, and Guizhou provinces, under the National Low-Temperature Rain-Snow Freezing Disaster Emergency Plan. The activation follows a forecast of heavy snow to blizzards from December 12 to 15 in parts of southern Shaanxi, central-southern Henan, Hubei, and central-northern Jiangsu-Anhui, with the strongest snowfall expected December 14-15, and freezing rain or ice pellets in Hubei, western and central-northern Hunan, and eastern Guizhou peaking from the night of December 14 to December 15. The committee and ministry also dispatched a work group to Henan to assist frontline response efforts.

rss · 中新网国内 · Dec 12, 10:52

**「Background」** The activation was made under the National Low-Temperature Rain-Snow Freezing Disaster Emergency Plan, the framework governing national-level responses to severe winter weather. The National Disaster Prevention and Relief Committee and the Ministry of Emergency Management are the designated bodies responsible for coordinating such responses.

**「Regional risks」** The affected provinces face elevated risks of low-temperature rain-snow freezing disasters from December 12 to 15, as the weather system is expected to bring heavy snow, blizzards, freezing rain, and ice pellets across wide areas, with complex precipitation types and strong local snowfall in some regions.

**Tags**: `#disaster response`, `#emergency management`, `#low-temperature rain-snow freezing`, `#Anhui-Henan-Hubei-Hunan-Guizhou`, `#National Disaster Prevention and Relief Committee`

---

<a id="item-china-news-3"></a>
### [Former Jiangxi official Lu Xiaoqing under investigation for alleged violations](https://www.chinanews.com.cn/gn/2026/12-12/10747472.shtml) ⭐️ 8.0/10

On December 12, 2026, the Central Commission for Discipline Inspection and the National Supervisory Commission announced that Lu Xiaoqing, former member of the Standing Committee of the Jiangxi Provincial Party Committee and former head of its Propaganda Department, is under investigation for alleged serious disciplinary and legal violations. The announcement, published on the CCDI website and reported by China News Service, said the investigation is ongoing. No further details about the allegations were provided.

rss · 中新网国内 · Dec 12, 09:18

**「Prior role」** Lu Xiaoqing, who had served as deputy governor of Jiangxi and director of the provincial state-owned assets supervision and administration commission, was appointed to the provincial standing committee and as propaganda department head in 2023, succeeding Zhuang Zhaolin, who had moved to head the provincial organization department.

<details><summary>References</summary>
<ul>
<li><a href="https://m.163.com/dy/article_cambrian/IUS6OKN5053469LG.html">m.163.com/dy/article_cambrian/IUS6OKN5053469LG.html</a></li>

</ul>
</details>

**Tags**: `#anti-corruption`, `#discipline inspection`, `#Jiangxi`, `#Central Commission for Discipline Inspection`, `#official investigation`

---

<a id="item-china-news-4"></a>
### [18 departments issue Family Education Development 15th Five-Year Plan](https://www.chinanews.com.cn/gn/2026/12-12/10747321.shtml) ⭐️ 8.0/10

Eighteen departments led by the All-China Women&\#x27;s Federation jointly issued the Family Education Development 15th Five-Year Plan, announced on December 12, 2026. The plan outlines four actions and eight plans covering moral education, parent school construction, professional team training, and guidance service improvement. It sets a 2030 target for a more complete family education guidance service system covering urban and rural areas, stronger professional teams, and a sounder school-family-society collaborative education mechanism.

rss · 中新网国内 · Dec 12, 02:17

**「Background」** The plan is the national family education development plan for the 15th Five-Year period, which runs through 2030, and follows the previous five-year plan cycle for family education work.

**「Impact」** The plan requires parent schools to meet six standards—venues, systems, teams, plans, activities, and evaluations—and promotes AI-enabled family education, with quality project resources to be delivered directly to grassroots communities. It also mandates training for family education instructors and support for early childhood development, with the 2030 targets applying to both urban and rural areas.

**Tags**: `#family education`, `#national policy`, `#All-China Women&\#x27;s Federation`, `#15th Five-Year Plan`, `#education policy`

---

<a id="item-china-news-5"></a>
### [China adds 107 drugs to medical insurance catalog for 2027](https://www.chinanews.com.cn/gn/2026/12-12/10747310.shtml) ⭐️ 8.0/10

The National Healthcare Security Administration announced at the 2026 National Medical Insurance Work Conference that it has completed the 2026 adjustment of the national medical insurance drug catalog, adding 107 drug varieties and removing 34, bringing the new basic medical insurance catalog to 3,331 drugs effective in 2027. The 2026 commercial insurance innovative drug catalog was expanded to 28 varieties, with two former commercial insurance catalog varieties transferred into the basic medical insurance catalog, creating a linked dual catalog system. The administration will also provide simultaneous medical insurance and commercial insurance settlement services for eligible commercial health insurance products, prioritizing those in the commercial insurance innovative drug catalog, based on full personal authorization and data security.

rss · 中新网国内 · Dec 12, 01:39

**「Previous catalog implementation」** The National Healthcare Security Administration previously fully implemented the 2025 version of the national medical insurance drug catalog, with 340,000 designated medical institutions equipped with negotiated drugs and over 1,700 designated medical institutions carrying commercial insurance innovative drug catalog products.

**「Impact」** Starting in 2027, patients will be able to claim reimbursement for the 107 newly added drugs under the basic medical insurance catalog. The simultaneous settlement service will allow eligible commercial health insurance products to process claims alongside medical insurance, streamlining reimbursement for policyholders, with priority given to products in the commercial insurance innovative drug catalog.

**Tags**: `#medical insurance`, `#drug catalog`, `#National Healthcare Security Administration`, `#healthcare policy`, `#China`

---

<a id="item-china-news-6"></a>
### [Ministry of Public Security releases 4 typical sensitive chemical cases](https://www.chinanews.com.cn/gn/2026/12-12/10747320.shtml) ⭐️ 7.0/10

The Ministry of Public Security on Dec. 12 released four typical cases involving sensitive chemicals, after directing police in Hebei and Hubei provinces to solve the cases, which resulted in 26 suspects arrested and 4.5 million yuan in involved funds. The cases include illegal business in controlled substances and fraudulent drug sales, with the ministry saying the action was part of multiple rounds of special crackdown operations.

rss · 中新网国内 · Dec 12, 02:02

**「Background」** The National Narcotics Control Commission has issued multiple notices in recent years urging enterprises and individuals to comply with relevant laws and guard against overseas legal risks, while the Ministry of Public Security has carried out multiple rounds of special crackdown operations.

**「Impact」** The enforcement action led to the arrest of 26 suspects, the seizure of 2,400 boxes of stimulant products in the Shijiazhuang case, and the referral of several suspects for prosecution, directly affecting the companies and individuals involved in the four cases.

**Tags**: `#law enforcement`, `#drug control`, `#sensitive chemicals`, `#Ministry of Public Security`, `#criminal cases`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed officials flag worsening inflation, signal more rate hikes](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Chicago Fed President Austan Goolsbee said Friday that inflation progress has stalled and is &quot;getting worse&quot; in services and AI-related goods, while Fed Governor Christopher Waller backed further rate hikes. The Fed raised its key rate to 4%-4.25% this week, and markets now price a 73.5% chance of another hike in January.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** The comments came two days after the Federal Open Market Committee unanimously raised its key rate by a quarter point to 4%-4.25%, the second increase since September.

**「Impact」** A January hike would raise borrowing costs for households and businesses with variable-rate debt, while AI-driven demand could keep electronics and software prices elevated.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [US consumers stockpile goods and cancel flights amid tech outages](https://www.ft.com/content/1f100a85-7a43-4a9e-a6df-5ba83772e735?syn-25a6b1a6=1) ⭐️ 8.0/10

US consumers have been stockpiling goods and cancelling flights after weeks of computer outages, according to company reports cited by the Financial Times.

rss · Financial Times · Dec 12, 11:00

**「Background」** The current report follows weeks of computer outages that already triggered panic-buying; Mizuho estimated Costco&\#x27;s U.S. comparable sales excluding gasoline rose 11% to 12% in the final week of October.

**「Impact on travel and retail」** The outages have disrupted payment systems at airports and transit gates, and companies report travelers canceling flights and households stockpiling goods, with Mizuho Securities noting consumers flocking to Costco; airlines, retailers, and payment networks face the immediate operational and revenue impact.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/18/tech-outage-costco-panic-buying.html">Tech outage Costco panic buying</a></li>
<li>November 2026 tech outages: what travelers need to know</li>
<li>Consumers stock their doomsday pantries as tech outages cause jitters - CBS News</li>

</ul>
</details>

**Tags**: `#technology outage`, `#consumer behavior`, `#travel disruption`, `#supply chain`, `#cybersecurity`

---

<a id="item-finance-news-3"></a>
### [Nvidia to lease AI systems; Nscale pause threatens Dell revenue](https://wallstreetcn.com/articles/3787943) ⭐️ 8.0/10

Nvidia said it will retain ownership of complete computing systems delivered to regional cloud providers and lease them instead of selling, a shift that StoneX analyst Cody Acree estimates could reduce its FY2028 revenue by about $24.6 billion \(3.3%\).

rss · 华尔街见闻 · Dec 12, 02:24

**「Background」** The change comes as AI cloud providers face a financing squeeze: Nscale paused a West Virginia project tied to a $44.6 billion Anthropic deal, and Broadcom said it will only work with new cloud providers if demand comes from one of five core customers.

**「Impact」** Dell, which counts Nscale as its largest 2027 order customer, faces about 12% of its FY2028 expected revenue at risk, according to Jefferies analyst Jeffrey Favuzza.

**Tags**: `#英伟达`, `#AI算力`, `#以租代售`, `#数据中心`, `#融资压力`

---

<a id="item-finance-news-4"></a>
### [IEA cuts 2027 oil supply forecast, sees demand fall](https://wallstreetcn.com/articles/3787939) ⭐️ 8.0/10

The International Energy Agency cut its 2027 global oil supply forecast, narrowing its projected supply surplus by a third, and now expects global oil demand to fall by 2.7 million barrels per day this year.

rss · 华尔街见闻 · Dec 11, 23:39

**「Background」** The cut reflects war-related supply disruptions and demand concerns, with next year&\#x27;s demand recovery still seen &\#x27;far below&\#x27; 2025 levels.

**「Impact」** Oil prices fell sharply, with WTI dropping 5.75% to $77.20 a barrel and Brent 6% to $84.77, as the forecast added to geopolitical easing hopes.

**Tags**: `#Federal Reserve`, `#Bank of Japan`, `#Oil Market`, `#China Policy`, `#Market Overview`

---

<a id="item-finance-news-5"></a>
### [Oil prices plunge 6% to four-month lows as algorithmic selling and weak demand forecasts weigh](https://wallstreetcn.com/articles/3787937) ⭐️ 8.0/10

WTI crude fell 6.06% to $76.95 a barrel and Brent fell 6.25% to $84.54 a barrel on Dec. 11, both hitting four-month lows. The drop came as algorithmic trading funds sold heavily in thin pre-holiday liquidity and the IEA forecast a 2.7 million barrel-per-day contraction in 2026 global demand.

rss · 华尔街见闻 · Dec 11, 23:31

**「Background」** The IEA&\#x27;s monthly report, released the same day, projected 2026 demand to shrink 2.7 million barrels a day and cut its 2027 supply forecast by 1.3 million barrels a day, while CTA funds turned net short in Brent for the first time since July.

**「Impact」** The selloff pressures fuel prices for consumers and energy-sector margins, with gasoline crack spreads in Europe and Singapore already turning negative.

**Tags**: `#国际油价`, `#能源市场`, `#IEA月报`, `#算法交易`, `#地缘政治`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Ilia Malinin lands highest-scoring element in figure skating history](https://www.theguardian.com/sport/2026/dec/11/quad-god-ilia-malinin-lands-highest-scoring-element-in-figure-skating-history) ⭐️ 9.0/10

Ilia Malinin, the 22-year-old American, landed the highest-scoring element in figure skating history on Friday in Chongqing, China, a quadruple Lutz-triple Axel-triple Axel combination \(4Lz+3A+3A\) worth 29.26 points under the International Judging System. The element came in the second half of his program and helped him win his fourth consecutive Grand Prix Final title despite an early fall. The score sets a new benchmark for the sport under the IJS, which was adopted in 2004.

rss · The Guardian Sport · Dec 11, 14:30

**「Background」** Malinin&\#x27;s 4Lz+3A+3A combination was scored under the International Judging System \(IJS\), which figure skating adopted in 2004 to replace the previous 6.0 system. The result extends his run of Grand Prix Final titles to four consecutive victories, following his earlier wins in the same event.

**Tags**: `#figure skating`, `#Ilia Malinin`, `#Grand Prix Final`, `#record`, `#quadruple jump`

---

<a id="item-culture-news-2"></a>
### [Clayton&\#x27;s record 209 on debut as Australia fight to save Test](https://www.theguardian.com/sport/2026/dec/12/australia-new-zealand-first-test-day-four-cricket-match-report) ⭐️ 8.0/10

Jack Clayton set an Australian record for the most runs on Test debut, scoring 209 across two innings in the first Test against New Zealand at Optus Stadium. Clayton made 144 in the first innings and 65 in the second, surpassing Kepler Wessels&\#x27; 208 from 1982. Australia closed day four at 4/185 in their second innings, an overall lead of 84, with Cameron Green \(19\) and Josh Inglis \(6\) at the crease.

rss · The Guardian Sport · Dec 12, 10:28

**「Record context」** The previous Australian record for most runs on Test debut was 208, set by Kepler Wessels against England in Brisbane in 1982. Clayton&\#x27;s aggregate of 209 surpassed that mark, which had stood for 44 years.

**「Impact」** Australia must bat through day five with six second-innings wickets in hand to avoid defeat, as New Zealand sense a chance on a pitch beginning to offer assistance.

**Tags**: `#cricket`, `#Test cricket`, `#Jack Clayton`, `#Australia`, `#New Zealand`

---

<a id="item-culture-news-3"></a>
### [Court strikes out all 530 rugby brain injury claims](https://www.theguardian.com/sport/2026/dec/11/rugby-brain-injury-ruling) ⭐️ 8.0/10

On 11 December 2026, the High Court struck out all 530 brain injury claims brought by rugby players against World Rugby, the Rugby Football Union, and the Welsh Rugby Union, ending the case on legal argument rather than evidence. The ruling covers 378 rugby union cases and 152 rugby league cases, leaving the central allegations of culpable negligence untested. The claimants are now further than ever from having their allegations heard, and the sport&\#x27;s governing bodies have not been found responsible or not responsible.

rss · The Guardian Sport · Dec 11, 16:57

**「Background to the ruling」** The case began more than six years ago, when the Guardian first reported that a group of rugby players were suing World Rugby, the Rugby Football Union and the Welsh Rugby Union over brain injuries they attributed to the sport. Their solicitors sent the first letter of claim to the three governing bodies soon after, accusing them of culpable negligence. The litigation consumed thousands of hours and millions in legal and medical fees before the claims were struck out.

**「Impact」** The strike-out means the 530 players involved will not have their allegations tested in court, and the millions of people who play and watch rugby remain without a judicial answer to whether the governing bodies were to blame for the brain injuries. The case consumed thousands of hours and millions in legal and medical fees, but produced no determination of liability.

**Tags**: `#rugby`, `#brain injury`, `#concussion litigation`, `#player safety`, `#World Rugby`

---

<a id="item-culture-news-4"></a>
### [Anthony Joshua outpoints Tyson Fury in Cardiff heavyweight fight](https://www.theguardian.com/sport/2026/dec/12/anthony-joshua-tyson-fury-boxing-fight-rock-n-roll-glory-karaoke-king) ⭐️ 8.0/10

Anthony Joshua beat Tyson Fury by majority decision in their 12-round heavyweight fight at Principality Stadium in Cardiff on 11 December 2026. Judges Steve Gray and Jon Latham scored it 116-112 for Joshua, while Michael Alexander scored it 114-114. Joshua, a three-time world champion, was the clear winner of a drab fight in which he forced the pace and landed the more telling punches, while Fury looked worn and resorted to grappling and holding.

rss · The Guardian Sport · Dec 12, 05:12

**「Background」** Joshua, an Olympic gold medallist, had never won a contest as an underdog before this fight, while Fury, a veteran with an unexceptional amateur background, was the opponent in a bout billed as a grudge match between two British heavyweights.

**「Joshua wins third heavyweight title, WBA &\#x27;super&\#x27; belt」** The majority decision makes Joshua a three-time heavyweight world champion and gives him the vacant WBA &quot;super&quot; title, according to reports. The win also marks his first victory as an underdog, a notable reversal for a fighter who had previously held the unified championship twice.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anthony_Joshua">Anthony Joshua - Wikipedia</a></li>
<li><a href="https://www.euronews.com/2026/12/12/anthony-joshua-beats-rival-tyson-fury-in-lackluster-bout-to-become-3-time-heavyweight-cham">Anthony Joshua beats rival Tyson Fury to become... | Euronews</a></li>
<li><a href="https://www.aljazeera.com/sports/2026/12/12/anthony-joshua-defeats-tyson-fury-by-decision-in-a-heavyweight-boxing-fight">Anthony Joshua defeats Tyson Fury by decision in a heavyweight ...</a></li>

</ul>
</details>

**Tags**: `#boxing`, `#heavyweight`, `#Anthony Joshua`, `#Tyson Fury`, `#Cardiff`

---
{% endraw %}
