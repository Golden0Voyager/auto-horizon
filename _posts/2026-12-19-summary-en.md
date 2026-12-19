---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

{% raw %}
> From 456 items, 30 important content pieces were selected

---

**Technology News**
1. [Redis confirms GitHub breach compromised package signing key](#item-tech-news-1) ⭐️ 8.0/10
2. [GPT-Live-1.2 adds full-duplex video for real-time AI](#item-tech-news-2) ⭐️ 8.0/10
3. [Why AI Benchmarks Mislead Practitioners](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic releases Rattle, a research language with formal verification](#item-tech-news-4) ⭐️ 8.0/10
5. [Huawei targets 2 million AI chips in 2027, HBM shortage threatens plan](#item-tech-news-5) ⭐️ 8.0/10
6. [Three bugs in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-6) ⭐️ 7.0/10
7. [Meta releases Muse Glimmer 1.5, a 30B open-weights multimodal model](#item-tech-news-7) ⭐️ 7.0/10
8. [chonk.cpp v1.1 claims 107.9 tok/s on RTX 3090 for 95B MoE](#item-tech-news-8) ⭐️ 7.0/10

**World News**
1. [Unprecedented global cyber-attack surge linked to AI tool Artex](#item-world-news-1) ⭐️ 8.0/10
2. [Landslide kills 21 in Peru as El Niño devastates Latin America](#item-world-news-2) ⭐️ 8.0/10
3. [Philippine Senate convicts Vice President Sara Duterte, removes her from office](#item-world-news-3) ⭐️ 8.0/10
4. [UN approves phased UNIFIL withdrawal from Lebanon after 50 years](#item-world-news-4) ⭐️ 8.0/10
5. [Japan approves security strategy overhaul, boosts defence spending to 3% of GDP](#item-world-news-5) ⭐️ 8.0/10
6. [US Congress passes bill banning Chinese vehicles until 2042](#item-world-news-6) ⭐️ 8.0/10

**China Domestic News**
1. [China protests Japan&\#x27;s new security documents, defense budget increase](#item-china-news-1) ⭐️ 8.0/10
2. [Beijing, Tianjin, Hebei implement Yongding River Protection Regulations](#item-china-news-2) ⭐️ 8.0/10
3. [Anhui Jianghuai recalls 25,321 Zunjie vehicles over brake pedal defect](#item-china-news-3) ⭐️ 7.0/10
4. [Joint investigation attributes Zunjie V800 brake fractures to design flaw](#item-china-news-4) ⭐️ 7.0/10

**Science and Health News**
1. [Climate change shifts harmful algal blooms across Northern Hemisphere coasts](#item-science-news-1) ⭐️ 7.0/10
2. [November 2026 first month 2°C above preindustrial, El Niño partial cause](#item-science-news-2) ⭐️ 7.0/10
3. [FDA approves Novo&\#x27;s Glemway, first amylin-targeting obesity drug](#item-science-news-3) ⭐️ 7.0/10

**Financial News**
1. [Bank of Japan raises rate to 1.5%, fastest tightening since 1989](#item-finance-news-1) ⭐️ 9.0/10
2. [SEC Scraps Equities Trade-Through Rule](#item-finance-news-2) ⭐️ 8.0/10
3. [Anthropic co-founders named FT People of the Year](#item-finance-news-3) ⭐️ 8.0/10
4. [Bank of Japan raises rates to 1.5%, fastest tightening since 1989](#item-finance-news-4) ⭐️ 8.0/10
5. [CBO sees US rates peaking at 4.5% in 2027 as inflation forecast rises](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Andrew Balding wins British Flat trainers&\#x27; championship](#item-culture-news-1) ⭐️ 8.0/10
2. [Netflix keeps World Cup behind paywall, rejects sub-licensing to US free-to-air](#item-culture-news-2) ⭐️ 8.0/10
3. [Guardian names Zvyagintsev&\#x27;s Minotaur best US film of 2026](#item-culture-news-3) ⭐️ 7.0/10
4. [Apple TV+&\#x27;s Widow&\#x27;s Bay wins 14 Emmys, ranks No. 2](#item-culture-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Redis confirms GitHub breach compromised package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed a GitHub breach where hijacked accounts compromised a package signing key, raising supply-chain security concerns for users of Redis packages. The breach involved unauthorized access to accounts with access to the signing key, potentially allowing attackers to sign malicious packages.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Redis confirmed on December 16 that two engineers&\#x27; GitHub accounts were hijacked; the attacker pushed secret-stealing CI workflows to nine repositories, two of which reached the environment holding the APT signing key used for Linux packages. No malicious release has been found, but the attacker did obtain secrets.

**「Impact on Redis package users」** Redis replaced its Linux package signing keys after the December 14 incident in which attackers accessed development systems, so users of Redis packages must update their package signing keys to avoid trusting compromised keys. If the APT signing key was copied, an attacker could serve validly signed malicious packages to hosts that trust the key, provided they also control the path to those hosts—for example, a compromised mirror, proxy, or internal repository.

**「Community Discussion」** Commenters highlighted CI/CD secret management as a recurring weak point, with one user reporting that their build script broke because the public key URL changed after the incident. Another argued that a second factor for secrets should become standard practice for sensitive operations.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://linuxsecurity.com/features/redis-supply-chain-attack-linux-package-signing">Redis Supply Chain Attack: New Linux Package Signing Keys ...</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-redis-ci-signing-key-exposure-20261216-csa/">Redis CI Compromise: Signing Keys Within Reach of Benchmark ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply chain`, `#Redis`, `#GitHub`, `#CI/CD`

---

<a id="item-tech-news-2"></a>
### [GPT-Live-1.2 adds full-duplex video for real-time AI](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI has announced GPT-Live-1.2, a real-time multimodal model that adds full-duplex video, enabling simultaneous video input and output for live interaction. The update is a vendor claim rather than an independently measured capability, and the announcement does not specify availability or compatibility details. A concrete integration example reported by a developer uses the model as a PS5 gaming companion that receives the full H.264 video stream and can be summoned during gameplay, with control via a Raspberry Pi Zero. Some commenters question whether &\#x27;full-duplex video&\#x27; accurately describes the behavior, noting that the model does not send and receive video at the same time.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** GPT-Live-1 introduced a full-duplex audio architecture, allowing the model to listen and speak at the same time. GPT-Live-1.2 extends this architecture to live video, enabling the model to listen, speak, and see all at once.

**「Impact」** For developers building real-time AI companions, GPT-Live-1.2 enables a PS5 MCP gaming companion to receive the full H.264 video stream and be summoned during gameplay, with the model able to take control through a Raspberry Pi Zero, as reported by one commenter. This is a concrete use case, but the lack of official documentation on availability and compatibility means developers must verify the model&\#x27;s behavior themselves.

**「Community discussion」** Commenters disagree on the meaning and value of &\#x27;full-duplex video&\#x27;: one argues the term is misleading because the model does not send and receive video simultaneously, while another expected an avatar video stream. A third says OpenAI&\#x27;s product strategy is unclear about who the model is for, and another reports performance regressions in recent OpenAI audio models.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT - Live - 1 . 2 with full - duplex video | OpenAI</a></li>

</ul>
</details>

**Tags**: `#real-time AI`, `#multimodal`, `#OpenAI`, `#video streaming`, `#AI agents`

---

<a id="item-tech-news-3"></a>
### [Why AI Benchmarks Mislead Practitioners](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

A technical blog post argues that current AI benchmarks are misleading for evaluating frontier models, citing jaggedness, lack of experimental rigor, and the difficulty of constructing meaningful coding benchmarks. For AI practitioners and software engineers, this means benchmark scores alone are insufficient for model selection; hands-on, task-specific evaluation is necessary. The critique is aimed at improving how frontier models are assessed.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** Public AI benchmarks are widely used to compare frontier models and have an outsized influence on AI spending and public perception of who leads the AI race, but they are not designed to substitute for product-specific evaluations. The article argues that benchmarks are indispensable for advancing AI research, yet using them in lieu of product evals for business decisions creates perverse incentives.

**「Impact」** For AI practitioners, the practical consequence is that benchmark leaderboards should not be the primary basis for model selection; instead, they should run their own task-specific evaluations, as one commenter reported that frontier models are so &\#x27;jagged&\#x27; that benchmarks are useless and you have to use them to figure out how to use them.

**「Community Discussion」** Commenters largely agree that benchmarks are flawed but differ on the fix: one argues AI evaluation lacks experimental rigor and needs careful controls, another notes that constructing coding benchmarks is harder than it sounds because AI can trivially pass tests or guess what&\#x27;s being tested, and a third suggests using signal-to-noise ratio to identify junk benchmarks. A practitioner reports that different frontier models excel at different tasks, so hands-on use is necessary.

<details><summary>References</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50948647">Lies , Damned Lies , and AI Benchmarks | Hacker News</a></li>

</ul>
</details>

**Tags**: `#ai-benchmarks`, `#model-evaluation`, `#ai-engineering`, `#hacker-news`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic releases Rattle, a research language with formal verification](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has released Rattle, a new programming language created by Ben Driscoll, Rohan Yadav, and Sujayakar, as an early research artifact for formal verification. The language includes a refinement theorem and draws comparisons to CompCert, but the creators describe it as a research artifact seeking feedback rather than a production release. The repository is available on GitHub at anthropics/rattle.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Formal software verification has historically required years of expert effort, making it impractical for most real-world projects, but Anthropic&\#x27;s research suggests LLMs are making it feasible \(tool-1-1\). Rattle is a Rust-like, dependently-typed language designed for end-to-end verification of general-purpose programs down to the executable&\#x27;s bytes on the target processor \(tool-1-2\).

**「Impact」** Developers evaluating Rattle&\#x27;s formal verification may find it difficult to assess applicability, as commenters note the refinement theorem documentation lacks a clear description of assumptions such as fairness and instead lists unsupported cases.

**「Community discussion」** Commenters disagreed about the language&\#x27;s documentation: johnbender argued the refinement theorem lacks a clear statement of assumptions like fairness, while the creators said they are sharing it early to seek feedback. Separately, iand675 announced Cinch, a prerelease language aiming to solve similar problems with a heavier functional programming leaning.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#formal verification`, `#Anthropic`, `#compiler`, `#AI`

---

<a id="item-tech-news-5"></a>
### [Huawei targets 2 million AI chips in 2027, HBM shortage threatens plan](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 8.0/10

Huawei has sent suppliers a planning target to ship more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume, according to Reuters citing three people familiar with the matter. The figure is a planning target, not a confirmed delivery forecast; Huawei&\#x27;s rotating chairman Xu Zhijun has said Ascend chip shipments exceeded 1 million in 2026. The plan faces a key risk from high-bandwidth memory \(HBM\) shortages, with Huawei asking some customers to supply their own HBM and warning that some products may use older HBM2, HBM2E, or LPDDR5 memory.

telegram · zaihuapd · Dec 18, 10:37

**「Huawei&\#x27;s Ascend shipments and HBM constraint」** Huawei&\#x27;s Ascend AI chip shipments exceeded 1 million units in 2026, according to rotating chairman Xu Zhijun. The new 2027 target of over 2 million units would roughly double that volume, but the plan depends on securing enough high-bandwidth memory \(HBM\), a component already in short supply.

**「Impact」** For Huawei&\#x27;s AI chip customers, the HBM shortage means some Ascend-based systems may ship with older or lower-bandwidth memory, potentially affecting performance, and customers may need to source HBM themselves.

**Tags**: `#Huawei`, `#AI chips`, `#HBM memory`, `#semiconductor supply chain`, `#China tech`

---

<a id="item-tech-news-6"></a>
### [Three bugs in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A detailed analysis reports three bugs in Anthropic&\#x27;s Rattle parser, a component presented as formally verified. The bugs highlight that the parser&\#x27;s frontend is trusted rather than verified: Rattle&\#x27;s README states that because the surface language lacks defined semantics, compilation of Rattle source to MIR is trusted, and the project lists known frontend bugs. For software engineers, the finding shows that formal verification can still leave correctness gaps when specifications are incomplete or the verified boundary excludes the parser.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Rattle is Anthropic&\#x27;s formally verified parser for a Rust-like language, with its parser verified against a grammar that rejects three kinds of programs it was probably meant to accept. The verification covers the parser, but the frontend&\#x27;s compilation of Rattle source to MIR is trusted because the surface language does not yet have defined semantics, so the parser itself is not fully verified. This distinction between the verified parser and the trusted frontend is the context for the reported bugs.

**「Impact on Rattle users」** The three bugs show that Rattle&\#x27;s formally verified parser does not guarantee correct parsing for all inputs, because the frontend that includes the parser is explicitly trusted rather than verified, as the Rattle README acknowledges. Developers relying on Rattle&\#x27;s verification claims should treat the frontend as unverified and supplement it with testing, since the bugs demonstrate that formal verification can miss errors in the correctness specification itself.

**「Community Discussion」** Commenters argue the bugs illustrate a broader limitation: correctness specifications for programs are long, subjective, and can themselves contain bugs, unlike mathematical theorems, and generating specs from code or prompts is validation, not verification. One commenter points to Rattle&\#x27;s README, which already acknowledges the frontend \(including the parser\) is trusted, not verified, because the surface language lacks defined semantics.

<details><summary>References</summary>
<ul>
<li><a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">Three bugs in Anthropic&#x27;s verified Rattle parser | modulovalue</a></li>
<li><a href="https://news.ycombinator.com/item?id=50958822">Three bugs in Anthropic&#x27;s verified Rattle parser | Hacker News</a></li>
<li><a href="https://www.researchgate.net/publication/220102466_Limits_of_Formal_Methods">(PDF) Limits of Formal Methods - ResearchGate LLMs are making formal software verification feasible at a ... Formal Verification Software Limitations · Formal ... The strengths and limits of formal verification - pereq Can Formally Verified Code Still Have Bugs? | Certora Formal verification - Wikipedia Formal methods - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#parser`, `#Rust`, `#compiler`, `#Anthropic`

---

<a id="item-tech-news-7"></a>
### [Meta releases Muse Glimmer 1.5, a 30B open-weights multimodal model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, a 30B dense open-weights multimodal model, available on Hugging Face. Community evaluations report a large improvement over version 1.0 in vision-language tasks, particularly reading screens and documents, though one image-to-HTML evaluation still rates it &quot;barely usable&quot; for that work. The model is slower than Qwen 4 35B on an M1 Max, according to one commenter.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is a 30-billion-parameter dense multimodal language model, the latest in Meta&\#x27;s Muse Glimmer line of open-weights models. Meta describes it as its strongest local open model yet, with best-in-class agentic and coding performance for its size, designed to run on a Mac or PC with a single consumer GPU.

**「Impact」** Developers using Muse Glimmer 1.5 for image-to-HTML conversion should expect it to capture basic page structure but lack finesse, and on consumer hardware like an M1 Max it runs much slower than Qwen 4 35B.

**「Community Discussion」** Commenters praised the model&\#x27;s reasoning and vision improvements, with one noting it produced a Swift solution that Qwen 4 35B needed more prompting to generate. However, an independent evaluation found it &quot;barely usable&quot; for image-to-HTML work, capturing structure without finesse, and another commenter noted it may be slower than Mistral 5 Nano on the same hardware because it is a dense 30B model.

<details><summary>References</summary>
<ul>
<li><a href="https://research.meta.ai/blog/muse-glimmer-1-5">Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models</a></li>

</ul>
</details>

**Tags**: `#open-weights`, `#Meta`, `#multimodal`, `#LLM`, `#model release`

---

<a id="item-tech-news-8"></a>
### [chonk.cpp v1.1 claims 107.9 tok/s on RTX 3090 for 95B MoE](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

V3sr released chonk.cpp v1.1, a custom LLM inference engine that claims 107.9 tok/s on a single RTX 3090 for the 95B-parameter Mistral 5 Nano MoE model. The update reports prefill improving from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s at 32K context using Q8\_0 quantization with MTP-2 speculative decoding, and 1,605 tok/s on Q6\_K for 4K of mixed prose. The model name and headline throughput are not independently verified, and one user measured 70 tok/s on an RTX 4090, so the peak figure may not generalize across hardware.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is an open-weight 95B-parameter Mixture-of-Experts model with only 6.7B active parameters, jointly pretrained with NVIDIA and post-trained by Mistral \(tool-1-2\). It was released as an open-weight preview on December 17, and llama.cpp merged support within a day, with owners posting speeds \(tool-2-1\). This MoE structure—few active parameters per token—is what makes high throughput on a single consumer GPU plausible.

**「Impact」** A user running chonk.cpp on an RTX 4090 measured 70 tok/s, well below the 107.9 tok/s claimed on a 3090, indicating the headline throughput is configuration-dependent and may not generalize across consumer GPUs.

**「Community Discussion」** Commenters reported mixed real-world results: one user measured 70 tok/s on an RTX 4090 after getting the engine running on Linux, while another questioned whether the 95B model fits in a 32GB VRAM setup \(dual RTX 5060 Ti 16GB\) and would need system RAM offloading. The author&\#x27;s v1.1 benchmarks show substantial prefill gains at 32K context, but the headline 107.9 tok/s figure was not reproduced on the 4090.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>
<li><a href="https://www.youtube.com/watch?v=mLGKwCQFrkg">Mistral 5 Nano : Can Your Card Run It? (12GB to 128GB...) - YouTube</a></li>

</ul>
</details>

**Tags**: `#llm-inference`, `#performance-optimization`, `#open-source`, `#gpu-computing`, `#quantization`

---

## World News

<a id="item-world-news-1"></a>
### [Unprecedented global cyber-attack surge linked to AI tool Artex](https://www.bbc.co.uk/news/articles/cm879zv1v791o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

A BBC report describes an unprecedented global surge in cyber-attacks since the start of November, affecting the UK&\#x27;s Department for Work and Pensions, the European Commission, and organisations across travel, finance, health and cyber-security. The UK Information Commissioner&\#x27;s Office said it received 3,270 cyber incident reports in the months to September, just 49 short of the record full-year total set in 2023. Experts attribute the surge largely to Artex, an AI hacking tool that allows low-skilled users to automate attacks; one cyber-security podcaster said he had never seen such volume in 25 years of reporting.

rss · BBC World · Dec 18, 16:25

**「Context」** Artex was first shared online in July 2026 by a developer using the username Autumn-27, who designed it to help security experts but criminals quickly adopted it. It was taken offline in October after attacks on South Korean banks, but working versions and copycat programs, now called Agentic Offensive Frameworks, remain freely available.

**「Consequences」** The ICO&\#x27;s group director of cyber, Ian Hulme, called the figures &\#x27;a wake-up call for organisations&\#x27;, saying no organisation can assume it won&\#x27;t fall victim to an attack. The BBC reports the wave of breaches is feeding stolen data into criminal networks, increasing the public&\#x27;s risk of targeted scams and fraud in the months and years ahead.

**Tags**: `#cyber-security`, `#artificial intelligence`, `#global`, `#United Kingdom`, `#Artex`

---

<a id="item-world-news-2"></a>
### [Landslide kills 21 in Peru as El Niño devastates Latin America](https://www.theguardian.com/environment/2026/dec/18/landslide-kills-20-in-peru-as-el-nino-continues-to-devastate-latin-america) ⭐️ 8.0/10

A landslide in Peru has killed at least 21 people, while flooding in Paraguay has displaced more than 30,000 households, as a historic El Niño event devastates Latin America, according to The Guardian. The climate phenomenon, in which the eastern Pacific warms every few years, is at its strongest in decades and possibly centuries, causing devastating floods in some areas and severe droughts, record heat, and wildfires in others. The figures are as reported by The Guardian and may be preliminary.

rss · The Guardian World · Dec 18, 19:23

**「Background」** El Niño is a natural climate phenomenon in which the eastern Pacific warms every few years; the current event is the strongest in decades and possibly centuries, according to The Guardian.

**Tags**: `#Peru`, `#Paraguay`, `#El Niño`, `#natural disaster`, `#Latin America`

---

<a id="item-world-news-3"></a>
### [Philippine Senate convicts Vice President Sara Duterte, removes her from office](https://www.aljazeera.com/opinions/2026/12/18/sara-dutertes-impeachment-is-no-victory-for-philippine-democracy?traffic_source=rss) ⭐️ 8.0/10

On December 17, the Philippine Senate, sitting as an impeachment court, convicted Vice President Sara Duterte on a charge of unexplained wealth, with 15 senators voting to convict, four to acquit and one abstaining, removing her from office and disqualifying her from holding public office in the future. This was the first conviction of a sitting vice president in Philippine history. The House of Representatives had impeached her twice; the Supreme Court declared the first impeachment unconstitutional in 2025. The Senate reduced the conviction threshold from 16 to 14 votes after several senator-judges were unable to participate, a change the Supreme Court upheld in December.

rss · Al Jazeera · Dec 18, 23:54

**「Background」** Sara Duterte, daughter of former President Rodrigo Duterte, was elected vice president in 2022 alongside President Ferdinand Marcos Jr., but their alliance later collapsed. Her father faces charges of crimes against humanity at the International Criminal Court. The House of Representatives impeached her twice, with the Supreme Court declaring the first impeachment unconstitutional in 2025.

**「Impact」** The impeachment has coincided with economic deterioration: economic growth slowed to 2.1 percent in the third quarter of 2026, inflation reached 7.8 percent in October, and the peso fell to a historic low against the US dollar, according to economist Jonathan Ravelas. Credit rating agency Moody&\#x27;s identified domestic political instability as the biggest threat to the Philippines&\#x27; credit standing. The removal also reshapes the 2028 presidential race, in which Sara Duterte had been the frontrunner.

**Tags**: `#Philippines`, `#impeachment`, `#Sara Duterte`, `#political crisis`, `#democracy`

---

<a id="item-world-news-4"></a>
### [UN approves phased UNIFIL withdrawal from Lebanon after 50 years](https://www.aljazeera.com/video/newsfeed/2026/12/18/18-12-clip-unifil-withdrawal-lebanon?traffic_source=rss) ⭐️ 8.0/10

The UN Security Council on 18 December approved a French-drafted resolution setting out a phased withdrawal of UNIFIL peacekeepers from Lebanon, with the mission&\#x27;s mandate expiring at the end of December and withdrawal continuing through 2027. The force, about 7,500 peacekeepers from 45 countries, has been deployed in southern Lebanon since 1978 and will continue some activities, including de-mining, during the phase-out. The vote followed Lebanese President Joseph Aoun&\#x27;s defence of a multinational force to help the army deploy along the border, an idea opposed by the US and Israel.

rss · Al Jazeera · Dec 18, 21:34

**「Background」** UNIFIL was deployed in 1978 after Israel&\#x27;s invasion of southern Lebanon and has been renewed annually. In 2025 the Security Council voted to end the force on 31 December. The border area is again under Israeli occupation after a war against Hezbollah erupted in March, and negotiations for an Israeli withdrawal have stalled, with Israel conditioning a pullout on Hezbollah&\#x27;s disarmament.

**「Impact」** The phased withdrawal leaves southern Lebanon without a UN peacekeeping buffer as Israeli occupation continues; 60 villages have been destroyed and 200,000 people remain displaced. Israel has conditioned its own pullout on Hezbollah&\#x27;s disarmament, while Hezbollah and the Lebanese government are in their worst confrontation in almost two decades.

**Tags**: `#Lebanon`, `#UNIFIL`, `#United Nations`, `#peacekeeping`, `#Middle East security`

---

<a id="item-world-news-5"></a>
### [Japan approves security strategy overhaul, boosts defence spending to 3% of GDP](https://www.aljazeera.com/news-analysis/2026/12/18/drones-arms-exports-whats-in-japans-new-national-security-strategy?traffic_source=rss) ⭐️ 8.0/10

On Friday, Prime Minister Sanae Takaichi&\#x27;s cabinet approved revisions to Japan&\#x27;s three security strategy documents, including a record 66.3 trillion yen \($410bn\) five-year defence plan, a 54% increase from the previous plan. The government projects broader security-related spending will reach about 3% of GDP by fiscal 2031. The strategy sets a target of 80,000 commercial drones annually by 2030, aims for 75% domestic weapons production and 1 trillion yen \($6.2bn\) in weapons sales around 2035, and pledges to decide on nuclear-powered submarines by March 2028. China&\#x27;s foreign ministry condemned the revisions as a &quot;serious threat to regional peace and stability&quot;.

rss · Al Jazeera · Dec 18, 20:47

**「Background」** The revision updates the 2022 &quot;Three Strategic Documents&quot;, which first identified China as &quot;the greatest strategic challenge Japan has ever faced in securing its own peace and security&quot;; the government said it brought the review forward a year because of a &quot;strong sense of crisis&quot;. Takaichi&\#x27;s November 2025 remarks that Japan could deploy its military if a Chinese attack on Taiwan threatened Japan&\#x27;s survival drew Chinese condemnation, export restrictions on dual-use goods including rare earths, and a travel advisory. A year later, Xi Jinping and Takaichi shook hands at the APEC summit in Shenzhen but held no one-on-one talks.

**「Impact」** For China, the strategy&\#x27;s designation of Beijing as the greatest strategic challenge and its expanded military posture drew immediate official condemnation; Beijing accused Tokyo of &quot;rearming Japan in the name of security&quot; and violating its exclusively defence-oriented policy. For Japan, the plan commits to strengthening the Japan-US alliance, described as the cornerstone of its foreign and security policy, while falling short of US President Donald Trump&\#x27;s call for allies to spend 3.5% of GDP on core defence. The strategy also identifies growing China-Russia and Russia-North Korea military cooperation as security concerns and calls North Korea&\#x27;s nuclear and missile development an &quot;imminent threat&quot;. The pledge to discuss nuclear-powered submarines by March 2028 could provide a concealed platform for long-range strikes, according to Reuters.

**Tags**: `#Japan`, `#national security`, `#defense policy`, `#China-Japan relations`, `#Indo-Pacific security`

---

<a id="item-world-news-6"></a>
### [US Congress passes bill banning Chinese vehicles until 2042](https://www.bbc.com/zhongwen/articles/cm2kllw0702eo/trad?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

The US Congress passed the bipartisan Connected Vehicle Security Act, banning the import, manufacture, and sale of Chinese vehicles and related technology in the US until 2042, and sent it to President Trump for signature. The measure, which also covers companies from Russia, Iran, and North Korea, is described as one of the most significant US auto industry laws in decades, though it is largely symbolic because existing tariffs already exclude Chinese cars from the US market. The Chinese Embassy in Washington condemned the bill as &quot;typical protectionism and economic coercion&quot; that violates market economy and fair competition principles. The vote was delayed until after the US midterm elections, which Democrats won decisively, and comes days after Trump met Chinese President Xi Jinping at the G20 summit in Miami.

rss · BBC 中文 · Dec 18, 07:24

**「Background」** Congressional consideration of the Connected Vehicle Security Act was originally delayed until after the US midterm elections, which Democrats won decisively. In September, President Trump said he was open to Chinese companies manufacturing vehicles in the US as long as they employed American workers. Existing high tariffs had already effectively excluded Chinese cars from the US market before the bill&\#x27;s passage.

**「What it means」** The ban directly affects the global auto industry, as China is the largest manufacturing competitor to US automakers and Western brands face growing pressure from cheaper foreign rivals. The legislation also creates a policy conflict for Trump, who said in September he was open to Chinese companies manufacturing vehicles in the US if they employed Americans, and could raise tensions with Beijing just days after his G20 meeting with Xi Jinping in Miami.

**Tags**: `#US-China relations`, `#trade policy`, `#automotive industry`, `#legislation`, `#geopolitics`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [China protests Japan&\#x27;s new security documents, defense budget increase](https://www.chinanews.com.cn/gn/2026/12-18/10751434.shtml) ⭐️ 8.0/10

On December 18, Japan&\#x27;s government adopted revised &quot;security three documents&quot; — the National Security Strategy, National Defense Strategy, and Defense Force Development Plan — proposing a 54% increase in defense spending over the next five years and targeting defense-related spending at 3% of GDP by 2031. The documents also call for developing medium- and long-range offensive weapons, strengthening sustained combat capability, and seeking enhanced &quot;extended deterrence,&quot; while continuing to describe China as the &quot;greatest strategic challenge.&quot; China&\#x27;s Foreign Ministry spokesperson responded the same day, expressing strong dissatisfaction and firm opposition and stating that China has lodged solemn representations with Japan.

rss · 中新网国内 · Dec 18, 14:34

**「Background」** Japan&\#x27;s previous &\#x27;security three documents&\#x27; established the &\#x27;exclusive defense&\#x27; principle as a post-war commitment. The December 18, 2026 revision significantly increases defense spending and military capabilities, continuing to describe China as a &\#x27;maximum strategic challenge.&\#x27;

**「Impact」** The defense budget increases — 54% over five years and 3% of GDP by 2031 — mark the largest post-war expansion of Japan&\#x27;s military spending, with direct consequences for security dynamics in East Asia. The Foreign Ministry spokesperson said the changes &quot;seriously threaten regional peace and stability&quot; and urged all parties to &quot;resolutely curb Japan&\#x27;s remilitarization attempts.&quot;

**Tags**: `#Japan security policy`, `#China-Japan relations`, `#Chinese Foreign Ministry`, `#regional security`, `#defense budget`

---

<a id="item-china-news-2"></a>
### [Beijing, Tianjin, Hebei implement Yongding River Protection Regulations](https://www.chinanews.com.cn/gn/2026/12-18/10751322.shtml) ⭐️ 8.0/10

Beijing, Tianjin, and Hebei simultaneously implemented the Yongding River Protection Regulations on January 1, 2026, the first collaborative legislation on watershed governance among the three regions. The regulations took effect as the river, which had been dry for 26 years, has maintained full connectivity for five consecutive years and is set to achieve four consecutive years of year-round water flow. The coordinated law applies to the river&\#x27;s basin across the three jurisdictions.

rss · 中新网国内 · Dec 18, 13:44

**「Background」** Yongding River, known as Beijing&\#x27;s mother river, had been dry for 26 years before restoration efforts began. The river has now been fully connected for five consecutive years and is expected to achieve four consecutive years of year-round water flow, setting the stage for the three regions&\#x27; first collaborative legislation on watershed governance.

**「Yongding River protection rules take effect across three regions」** The Yongding River Protection Regulations took effect on January 1, 2026, and apply to the river basin across Beijing, Tianjin, and Hebei. For the first time, the three provincial-level governments now share a common legal basis for coordinated water management, pollution control, and ecological restoration in the watershed. The river has been fully connected for five consecutive years and is on track to have water year-round for four consecutive years.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20251207V04CFB00">news.qq.com/rain/a/20251207V04CFB00</a></li>

</ul>
</details>

**Tags**: `#永定河保护条例`, `#京津冀协同立法`, `#流域治理`, `#水利`, `#北京`

---

<a id="item-china-news-3"></a>
### [Anhui Jianghuai recalls 25,321 Zunjie vehicles over brake pedal defect](https://www.chinanews.com.cn/gn/2026/12-19/10751473.shtml) ⭐️ 7.0/10

Anhui Jianghuai Automobile Group Co., Ltd. filed a recall plan with the State Administration for Market Regulation \(SAMR\) under recall number S2026M0153I, effective immediately. The recall covers 21,161 Zunjie S800 vehicles produced from April 21, 2025 to September 27, 2026, 3,667 Zunjie V800 vehicles produced from July 3 to October 7, 2026, and 493 Zunjie V680 vehicles produced from July 22 to October 5, 2026, totaling 25,321 vehicles. The recall was initiated after SAMR launched a defect investigation, and the company will replace the brake pedal assembly with an optimized version free of charge to eliminate the safety hazard caused by a design defect that could lead to brake pedal failure under extreme conditions.

rss · 中新网国内 · Dec 19, 01:18

**「Background」** China&\#x27;s defective automobile product recall system, administered by the State Administration for Market Regulation \(SAMR\) under the Defective Automobile Product Recall Management Regulations and its implementation measures, requires manufacturers to file recall plans and remedy safety defects. The recall was initiated after SAMR launched a defect investigation into the affected vehicles.

**「Owner impact」** Owners of the affected Zunjie S800, V800, and V680 vehicles will receive free replacement of the optimized brake pedal assembly. Anhui Jianghuai will notify affected users via mobile app, SMS, and phone, and owners can contact the Zunjie brand customer service hotline at 4008916888 or visit the SAMR recall center website at www.samrdprc.org.cn for more information and to report defect clues.

**Tags**: `#车辆召回`, `#产品安全`, `#安徽江淮汽车`, `#市场监管总局`, `#制动缺陷`

---

<a id="item-china-news-4"></a>
### [Joint investigation attributes Zunjie V800 brake fractures to design flaw](https://www.chinanews.com.cn/gn/2026/12-19/10751472.shtml) ⭐️ 7.0/10

On December 19, 2026, a joint investigation group formed by the Ministry of Industry and Information Technology, the Cyberspace Administration of China, and the State Administration for Market Regulation released findings on the &quot;Zunjie V800 incident,&quot; concluding that a structural strength design flaw in the brake pedal bracket caused the fractures observed in three vehicles during emergency braking tests from 100 km/h to 0. The investigation excluded manufacturing process, environmental conditions, and aging as contributing factors, and was based on tests conducted by the National Passenger Car Quality Inspection and Testing Center in Tianjin and the National Automobile Quality Inspection and Testing Center in Xiangyang, which evaluated more than ten and 13 pedal assembly samples respectively across strength, destruction, impact, and durability tests, along with 241 vehicle braking parameters. The China Association of Automobile Manufacturers said the incident highlights consumer attention to safety and urged companies to address issues, learn lessons, and protect consumer rights, noting that recall procedures exist for design defects.

rss · 中新网国内 · Dec 19, 01:14

**「Background」** The investigation followed a video circulated on a domestic platform showing three 尊界V800 vehicles experiencing brake pedal bracket fractures during 100 km/h to 0 emergency braking tests, which prompted the Ministry of Industry and Information Technology, the Cyberspace Administration of China, and the State Administration for Market Regulation to form a joint investigation team. The findings released on December 19, 2026, identified a structural strength design flaw in the brake pedal bracket as the cause, while excluding manufacturing process, environmental, and aging factors.

**「Impact on 尊界V800 owners and recall framework」** The joint investigation by the Ministry of Industry and Information Technology, the Cyberspace Administration of China, and the State Administration for Market Regulation found that a structural strength design flaw in the brake pedal bracket caused fractures in three 尊界V800 vehicles during 100 km/h to 0 emergency braking tests, and excluded manufacturing, environmental, and aging factors. For owners of the model, this confirms a defect in a safety-critical component; the China Association of Automobile Manufacturers said the industry&\#x27;s defective product recall system provides for prompt recall procedures once a design defect is identified, but the report does not announce a recall as of its publication. Separate media reports showed at least one owner sought to cancel an order and a later video showed a newly delivered vehicle with a metal bracket, but these are not part of the official investigation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbeta.com.tw/articles/tech/1581216.htm">“车子我肯定不要了” 尊 界 V 800 ... - cnBeta.COM</a></li>
<li><a href="https://www.youtube.com/watch?v=81oFclIJDHs">youtube.com/watch?v=81oFclIJDHs</a></li>

</ul>
</details>

**Tags**: `#汽车安全`, `#尊界V800`, `#工业和信息化部`, `#市场监管总局`, `#制动踏板断裂调查`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Climate change shifts harmful algal blooms across Northern Hemisphere coasts](https://phys.org/news/2026-12-climate-reshape-algal-blooms-threaten.html) ⭐️ 7.0/10

Climate change is shifting harmful algal blooms across Northern Hemisphere coastlines, according to a peer-reviewed study published in Nature Ecology &amp; Evolution. The paper, with contributions from Iestyn Woolway, an NERC independent research fellow at Bangor University, reports that blooms are moving significant distances, though the available summary does not specify the dataset size, effect magnitude, or baseline. This is a peer-reviewed result rather than a preprint or observational association, and independent replication is not yet available.

rss · Phys.org · Dec 18, 21:40

**「Background」** Harmful algal blooms \(HABs\) are known to threaten coastal ecosystems, fisheries and public health worldwide, but their global trajectory under climate change has remained uncertain. The new study uses 20 years of satellite imagery to track how these blooms are being redistributed along Northern Hemisphere coastlines.

**「Coastal economic and health risks may shift with blooms」** The peer-reviewed finding that harmful algal blooms are redistributing along Northern Hemisphere coastlines has a direct material consequence: blooms already cost the U.S. economy millions of dollars each year and erode seafood competitiveness \(tool-2-1\), and they can produce toxins that kill marine life and threaten human health and coastal ecosystems \(tool-2-3\). If blooms move to new regions, these impacts could follow, though the study&\#x27;s summary does not quantify the shift or its economic scale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41559-026-03255-3">Poleward redistribution of coastal harmful algal blooms in ...</a></li>
<li><a href="https://www.nature.com/articles/s41559-026-03255-3.pdf">Poleward redistribution of coastal harmful algal blooms in ...</a></li>
<li><a href="https://www.fisheries.noaa.gov/west-coast/science-data/hitting-us-where-it-hurts-untold-story-harmful-algal-blooms">Hitting Us Where it Hurts: The Untold Story of Harmful Algal Blooms</a></li>
<li><a href="https://shapeoflife.org/climate/harmful-algal-blooms">Harmful Algal Blooms | Shape of Life</a></li>

</ul>
</details>

**Tags**: `#climate change`, `#harmful algal blooms`, `#coastal ecosystems`, `#marine biology`, `#Northern Hemisphere`

---

<a id="item-science-news-2"></a>
### [November 2026 first month 2°C above preindustrial, El Niño partial cause](https://phys.org/news/2026-12-drove-extraordinary-storms-el-nio.html) ⭐️ 7.0/10

In November 2026, the global average surface air temperature for an entire month exceeded 2 degrees Celsius \(3.6 degrees Fahrenheit\) above preindustrial levels for the first time in modern recordkeeping, according to climate monitoring data reported by Phys.org. The finding is a single-month observation from established monitoring records rather than a peer-reviewed study, and it does not by itself establish a sustained trend. El Niño contributed to the extreme heat and storms, but the article&\#x27;s analysis indicates it is only part of the explanation, with other factors still to be determined. The exact contribution of El Niño versus other drivers remains uncertain because the attribution is presented as analysis rather than a demonstrated result.

rss · Phys.org · Dec 18, 19:40

**「Prior context: the 2°C threshold」** Before November 2026, no full month had averaged more than 2°C above the preindustrial baseline; in the Copernicus record extending to 1940, only five individual days had reached that level, according to climate scientist Zeke Hausfather. The November record emerged as a strong El Niño developed on top of long-term warming from greenhouse-gas emissions, making the 2°C monthly milestone a combination of natural variability and human-driven climate change.

**「What the 2°C month does and does not mean」** The November 2026 measurement is a confirmed single-month record, but it does not by itself mean the Paris Agreement&\#x27;s 2°C goal has been breached: that goal is defined over long-term average temperatures, and the agreement does not specify an explicit methodology for determining when the limit is exceeded \(tool-3-2\). The 1.5°C goal is a strengthening of the 2°C goal \(tool-3-1\), so a single month above 2°C is a milestone in the trajectory but not a formal threshold crossing.

<details><summary>References</summary>
<ul>
<li><a href="https://weather.com/2026/12/09/news/climate/earth-record-warmest-november-2026-el-nino">Earth smashed its record warmest November, aided by El Niño</a></li>
<li><a href="https://www.theguardian.com/environment/2026/dec/02/average-world-temperature-hits-2c-above-preindustrial-era">November first month ever where average world temperature was ...</a></li>
<li><a href="https://climateactiontracker.org/methodology/paris-temperature-goal/">Paris temperature goal | Climate Action Tracker</a></li>
<li><a href="https://climate.copernicus.eu/why-do-we-keep-talking-about-15degc-and-2degc-above-pre-industrial-era">Why do we keep talking about 1.5 ° C and 2 ° C above the... | Copernicus</a></li>

</ul>
</details>

**Tags**: `#climate science`, `#global warming`, `#El Niño`, `#temperature records`, `#Earth system`

---

<a id="item-science-news-3"></a>
### [FDA approves Novo&\#x27;s Glemway, first amylin-targeting obesity drug](https://www.statnews.com/pharmalot/2026/12/18/novo-new-obesity-pill-approved-340b-program-changes/?utm_campaign=rss) ⭐️ 7.0/10

Novo Nordisk&\#x27;s Glemway \(cagrilintide/semaglutide\), a weekly injectable combining the GLP-1 drug semaglutide with the amylin-targeting cagrilintide, received FDA approval as the first obesity drug to target the amylin hormone. The company will launch it in early January at a cash price of $149 per month for the lowest doses and $299 per month for the higher dose. Separately, the Trump administration plans to tighten 340B eligibility for STD and TB clinics after HRSA audits found clinics purchasing large amounts of medicines unrelated to those conditions.

rss · STAT News · Dec 18, 14:47

**「Background」** Semaglutide, a GLP-1 receptor agonist sold as Ozempic and Wegovy, is already approved for diabetes and weight loss. Glemway combines semaglutide with cagrilintide, which targets the amylin hormone — a mechanism not used by any previously approved obesity drug.

**「Regulatory approval and launch details」** Novo Nordisk&\#x27;s Glemway, a once-weekly injectable combining the GLP-1 drug semaglutide with the amylin-targeting cagrilintide, received FDA approval and will launch in early January 2027 at a cash price of $149 per month for the lowest doses and $299 per month for the higher dose. In a late-stage trial, more than half of participants taking the highest dose for 68 weeks no longer met the criteria for obesity. The approval makes Glemway the first available obesity drug that targets amylin, and Novo plans immediate availability through retail pharmacies, telehealth providers, and its Novocare platform.

<details><summary>References</summary>
<ul>
<li><a href="https://au.investing.com/news/stock-market-news/novo-nordisk-wins-fda-approval-for-nextgeneration-obesity-shot-glemway-4842189">Novo Nordisk wins FDA approval for next-generation obesity shot...</a></li>
<li><a href="https://www.nbcnews.com/health/health-news/fda-new-weight-loss-glp-1-novo-nordisk-segmaglutide-cagrilintide-rcna615209">FDA approves new combination weight loss drug from Novo Nordisk</a></li>

</ul>
</details>

**Tags**: `#obesity`, `#GLP-1`, `#amylin`, `#FDA approval`, `#Novo Nordisk`, `#340B program`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank of Japan raises rate to 1.5%, fastest tightening since 1989](https://wallstreetcn.com/articles/3788405) ⭐️ 9.0/10

The Bank of Japan raised its policy rate by 25 basis points to 1.5% in a 7-2 vote, its third hike this year and the fastest tightening since 1989, after November core inflation rose to 2.6%.

rss · 华尔街见闻 · Dec 18, 03:23

**「Background」** The hike is the third this year and the fastest since the 1989 bubble era, as the central bank said it will continue raising rates to keep potential inflation near its 2% target.

**「Impact」** Higher borrowing costs could amplify bond market volatility and raise concerns about Japan&\#x27;s large debt service costs, a risk the central bank acknowledged.

**Tags**: `#Bank of Japan`, `#monetary policy`, `#interest rates`, `#inflation`, `#Japan economy`

---

<a id="item-finance-news-2"></a>
### [SEC Scraps Equities Trade-Through Rule](https://www.bloomberg.com/news/articles/2026-12-18/wall-street-regulator-scraps-equities-trade-through-rule) ⭐️ 8.0/10

The US Securities and Exchange Commission finalized a measure on Friday to eliminate the equities trade-through rule, a decades-old regulation that required brokers to route orders to venues offering the best price for investors.

rss · Bloomberg Markets · Dec 18, 23:14

**「Background」** The trade-through rule, part of Regulation NMS, required exchanges to route orders to the venue offering the best price. The SEC proposed eliminating it earlier this month as part of a broader effort to update market structure rules, including allowing tokenized stock trading.

**「Impact」** Retail investors could be most affected, as removing the rule may reduce protections for executions at the best displayed prices, according to law firm Skadden.

<details><summary>References</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2ltdjl5bkVSR2RtakJ5alpVRUZDZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - SEC plans to allow tokenized stock trading under new...</a></li>
<li><a href="https://www.skadden.com/insights/publications/2026/06/a-new-era-for-equity-market-structure">A New Era for Equity Market Structure: SEC Proposes ...</a></li>

</ul>
</details>

**Tags**: `#SEC`, `#regulation`, `#market structure`, `#equities`, `#trade-through rule`

---

<a id="item-finance-news-3"></a>
### [Anthropic co-founders named FT People of the Year](https://www.ft.com/content/879ec638-f7ff-43f3-9409-ca734c639a0a?syn-25a6b1a6=1) ⭐️ 8.0/10

Anthropic co-founders Dario and Daniela Amodei were named the Financial Times&\#x27; People of the Year, after the company&\#x27;s IPO became the largest on record.

rss · Financial Times · Dec 18, 13:00

**「Background」** Anthropic, the AI company behind the Claude model, was co-founded by Dario Amodei, who serves as CEO, and his sister Daniela; the company listed on Nasdaq on November 19 in what was described as the biggest IPO in history.

**「Impact」** The listing gives investors and rivals a recurring look at Anthropic&\#x27;s finances, while raising concerns about shareholder pressure and market concentration in AI.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://www.ft.com/content/879ec638-f7ff-43f3-9409-ca734c639a0a?syn-25a6b1a6=1">FT People of the Year : Dario and Daniela Amodei</a></li>
<li><a href="https://www.nytimes.com/2026/10/26/technology/anthropic-founders.html">Who Founded Anthropic ? Meet the People Its IPO Made...</a></li>
<li><a href="https://www.forbes.com/sites/ronschmelzer/2026/11/19/will-anthropics-ipo-and-public-markets-force-ai-token-prices-higher/">Will Anthropic’s $81 Billion IPO Make AI More Expensive?</a></li>
<li><a href="https://www.forbes.com/sites/johnwerner/2026/11/19/anthropic-ipo-impacts-the-sector-in-a-big-way/">Anthropic IPO Impacts The Sector In A Big Way - Forbes</a></li>

</ul>
</details>

**Tags**: `#IPO`, `#Anthropic`, `#AI`, `#Financial Markets`, `#Technology`

---

<a id="item-finance-news-4"></a>
### [Bank of Japan raises rates to 1.5%, fastest tightening since 1989](https://wallstreetcn.com/articles/3788478) ⭐️ 8.0/10

The Bank of Japan raised its policy rate by 25 basis points to 1.5% on Friday, its third hike this year and the fastest monetary tightening since the 1989 bubble era. Governor Kazuo Ueda signaled the bank will assess whether to adjust rates at every meeting, including the next one, citing exchange rates as a key consideration.

rss · 华尔街见闻 · Dec 18, 23:20

**「Background」** The hike follows two earlier increases this year as inflation has run above the bank&\#x27;s 2% target, while the yen has hovered near four-decade lows.

**「Impact」** Japanese households and businesses face higher borrowing costs, and the yen could weaken further if the Federal Reserve keeps raising rates, widening the interest-rate gap and adding to imported inflation.

**Tags**: `#日本央行加息`, `#美联储政策`, `#美股市场`, `#监管执法`, `#大宗商品`

---

<a id="item-finance-news-5"></a>
### [CBO sees US rates peaking at 4.5% in 2027 as inflation forecast rises](https://wallstreetcn.com/articles/3788471) ⭐️ 8.0/10

The Congressional Budget Office now forecasts the effective federal funds rate will rise to 4.5% by the second quarter of 2027, from 3.9% in late 2026, and stay above 4% through 2029. It also raised its inflation forecast, seeing the Fed&\#x27;s preferred PCE gauge at 3.7% in the fourth quarter of 2026, up from the 2.7% it projected in February.

rss · 华尔街见闻 · Dec 18, 23:03

**「Background」** In February, CBO had expected rate cuts in 2026; since then, the Iran war pushed up energy prices, while tariffs and AI-related demand for computers and semiconductors added to price pressures, leading the agency to reverse its policy path.

**「Impact」** Higher-for-longer rates mean US households and businesses face elevated borrowing costs: CBO sees the 10-year Treasury yield near 5% through 2027 and still at 4.7% by the end of 2029.

**Tags**: `#美国经济`, `#CBO预测`, `#美联储`, `#通胀`, `#利率`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Andrew Balding wins British Flat trainers&\#x27; championship](https://www.theguardian.com/sport/2026/dec/18/andrew-balding-trainer-horse-racing-interview) ⭐️ 8.0/10

Andrew Balding secured the British Flat trainers&\#x27; championship, taking the title from Aidan O&\#x27;Brien, who was chasing a third consecutive crown and ninth overall. Balding&\#x27;s unassailable lead came after a double at Kempton on 9 December 2026, with a record prize-money haul of nearly £9.5m. The result makes Kingsclere stables champions in three different centuries.

rss · The Guardian Sport · Dec 18, 13:54

**「Background」** Kingsclere&\#x27;s Park House Stables has been a racing yard since the 19th century, when John Porter trained there; Andrew Balding became the licensed trainer at the yard in January 2003. The title ends Aidan O&\#x27;Brien&\#x27;s run of three consecutive championships and his ninth overall.

**「Impact」** The title ends Aidan O&\#x27;Brien&\#x27;s bid for a third consecutive championship and ninth overall, and gives Kingsclere stables a championship in three different centuries, a historic achievement for the yard. The record prize-money haul of nearly £9.5m also sets a new benchmark for British Flat racing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/La_Roche_%28horse%29">La Roche ( horse ) - Wikipedia</a></li>
<li><a href="https://www.kingsclere.com/">Kingsclere - Park House Stables</a></li>

</ul>
</details>

**Tags**: `#horse racing`, `#Andrew Balding`, `#Flat trainers&\#x27; championship`, `#Kingsclere stables`, `#Aidan O&\#x27;Brien`

---

<a id="item-culture-news-2"></a>
### [Netflix keeps World Cup behind paywall, rejects sub-licensing to US free-to-air](https://www.theguardian.com/football/2026/dec/18/netflix-fifa-world-cup-paywall-sublicense-tv-rights) ⭐️ 8.0/10

Netflix confirmed it has no plans to sub-license World Cup games to a free-to-air US broadcaster, despite criticism from politicians including Mamdani. FIFA announced on Thursday that Netflix won exclusive English- and Spanish-language rights for the 2030 and 2034 tournaments in a deal worth about $3.7bn. Netflix said matches will air for free in parks and bars, but the decision keeps the tournaments behind its paywall.

rss · The Guardian Sport · Dec 18, 14:48

**「Background」** FIFA announced on 11 December 2026 that Netflix had won exclusive English- and Spanish-language US rights to the 2030 and 2034 men&\#x27;s World Cups in a deal worth about $3.7bn, adding to rights it already holds for the 2027 and 2031 Women&\#x27;s World Cups in the US and the 2030 men&\#x27;s tournament in Spain. The announcement drew criticism from US politicians, including Mamdani, over the decision to keep the matches behind a paywall.

**「Impact on US viewers」** Netflix&\#x27;s confirmation that it will not sub-license the 2030 and 2034 World Cups to free-to-air broadcasters leaves US viewers without a Netflix subscription with no free broadcast option for the tournaments, despite criticism from politicians including New York City Mayor Zohran Mamdani. The paywall model has been criticized for limiting accessibility and discovery of sports, a concern advocates have raised for women&\#x27;s football broadcasting.

<details><summary>References</summary>
<ul>
<li><a href="https://theriseofwomensfootball.com/womens-football-broadcasting-paywall">Women’s Football Broadcasting : Is the Paywall Hurting the...</a></li>

</ul>
</details>

**Tags**: `#Netflix`, `#FIFA World Cup`, `#sports media rights`, `#paywall`, `#US broadcasting`

---

<a id="item-culture-news-3"></a>
### [Guardian names Zvyagintsev&\#x27;s Minotaur best US film of 2026](https://www.theguardian.com/film/2026/dec/18/best-movies-of-2026-in-the-us-no-1-minotaur) ⭐️ 7.0/10

The Guardian named Andrey Zvyagintsev&\#x27;s Minotaur the best US film of 2026 in its year-end list, published Dec 18. The drama follows a provincial, white-collar Russian couple whose lives absorb the violence and bad faith of the war effort, and is a variation on Claude Chabrol&\#x27;s 1969 noir La Femme Infidèle. Peter Bradshaw&\#x27;s review calls it a superlative diagnosis of Russia&\#x27;s &\#x27;special military operation&\#x27; as the war enters its fifth year.

rss · The Guardian Culture · Dec 18, 12:00

**「Context」** Minotaur is a theme-variation on Chabrol&\#x27;s La Femme Infidèle, with hints of Gogol&\#x27;s Dead Souls and the myth of the Minotaur. The film arrives as Russia&\#x27;s war on Ukraine enters its fifth year, with around 460,000 Russian fatalities reported by the Guardian in November 2026.

**「Why it matters」** The No. 1 ranking gives the film a platform to reach audiences with its diagnosis of the war&\#x27;s effect on ordinary Russians, at a time when the conflict&\#x27;s domestic toll remains largely unacknowledged. The review frames Minotaur as a &\#x27;postmortem&\#x27; of the special military operation, positioning it as a cultural document of the war&\#x27;s fifth year.

**Tags**: `#film`, `#Andrey Zvyagintsev`, `#Russia-Ukraine war`, `#drama`, `#best-of list`

---

<a id="item-culture-news-4"></a>
### [Apple TV+&\#x27;s Widow&\#x27;s Bay wins 14 Emmys, ranks No. 2](https://www.theguardian.com/tv-and-radio/2026/dec/18/the-50-best-tv-shows-of-2026-no-2-widows-bay) ⭐️ 7.0/10

Widow&\#x27;s Bay, an Apple TV+ horror-comedy, is ranked No. 2 in The Guardian&\#x27;s best TV shows of 2026, after winning 14 Emmys. The series, set on an isolated North Atlantic island, combines supernatural horror with absurdist comedy, as the mayor prioritizes press coverage over the evident peril. Stuart Heritage&\#x27;s Guardian entry highlights the show&\#x27;s scariest and funniest moments of the year, along with its brilliant acting.

rss · The Guardian Culture · Dec 18, 10:00

**「Background」** Widow&\#x27;s Bay, an Apple TV+ horror-comedy starring and executive produced by Matthew Rhys, premiered its 10-episode first season on April 29, 2026, and was renewed for a second season in June 2026. The ensemble cast also includes Kate O&\#x27;Flynn, Kevin Carroll, Dale Dickey, Kingston Rumi Southwick, Stephen Root, and Jeff Hiller.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Widow&#x27;s_Bay">Widow&#x27;s Bay - Wikipedia</a></li>
<li><a href="https://www.apple.com/tv-pr/news/2025/12/apple-tv-unveils-a-first-look-at-widows-bay-new-series-starring-and-executive-produced-by-emmy-award-winner-matthew-rhys/">Apple TV unveils a first look at “Widow’s Bay”</a></li>
<li><a href="https://www.apple.com/tv-pr/news/2026/04/take-a-trip-to-widows-bay-in-first-teaser-for-the-new-apple-original-series-starring-and-executive-produced-by-emmy-award-winner-matthew-rhys/">Take a trip to “Widow’s Bay” in first teaser ... - Apple</a></li>

</ul>
</details>

**Tags**: `#TV`, `#Widow&\#x27;s Bay`, `#Apple TV+`, `#Emmys`, `#horror-comedy`

---
{% endraw %}
