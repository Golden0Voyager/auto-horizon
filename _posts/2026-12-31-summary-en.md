---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 437 items, 26 important content pieces were selected

---

**Technology News**
1. [NIST sets post-quantum crypto transition deadlines, deprecates RSA and ECC](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird browser engine releases Windows alpha build](#item-tech-news-2) ⭐️ 7.0/10
3. [Fingerprinting terminal emulators via escape sequences and timing](#item-tech-news-3) ⭐️ 7.0/10
4. [Holiday shutdowns reveal wave of cyber incidents](#item-tech-news-4) ⭐️ 7.0/10
5. [Helen Toner urges Google to clarify model weight theft](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen releases Qwen-Image-3.5 image generation and editing model](#item-tech-news-6) ⭐️ 7.0/10
7. [China&\#x27;s first mandatory L2 combined driving assistance standard effective 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX Allegedly Used Anthropic Models to Train Grok; Access Cut](#item-tech-news-8) ⭐️ 7.0/10

**World News**
1. [Cuba&\#x27;s president rejects US strike on Havana shipyard](#item-world-news-1) ⭐️ 9.0/10
2. [US strikes Havana military site, citing Cuban drone and missile threat](#item-world-news-2) ⭐️ 9.0/10
3. [US airstrike on Cuba prompts Rubio ultimatum to Castro family member](#item-world-news-3) ⭐️ 9.0/10
4. [Cuban president vows never to surrender after US airstrikes on Havana](#item-world-news-4) ⭐️ 9.0/10
5. [Iranian navy reports sixth tanker fire; Trump weighs resuming combat](#item-world-news-5) ⭐️ 9.0/10

**China Domestic News**
1. [Tung Chee-hwa and Zhu Rongji die, marking end of era](#item-china-news-1) ⭐️ 8.0/10
2. [Former Hegang Vice Mayor Zhou Changyou Expelled from Party and Public Office](#item-china-news-2) ⭐️ 7.0/10
3. [China&\#x27;s 2026: 15th Five-Year Plan approved, party governance decision adopted](#item-china-news-3) ⭐️ 7.0/10
4. [China&\#x27;s major science facilities reach 2026 milestones](#item-china-news-4) ⭐️ 7.0/10

**Financial News**
1. [2026 Year in Review: Energy Crisis and Fed Rate Hikes](#item-finance-news-1) ⭐️ 9.0/10
2. [China&\#x27;s 2027 &\#x27;two new&\#x27; program allocates 890 billion yuan, expands subsidies to cleaning robots](#item-finance-news-2) ⭐️ 9.0/10
3. [Fed minutes signal more rate hikes, with some open to bigger moves](#item-finance-news-3) ⭐️ 8.0/10
4. [US Benchmark Yield Set to End Year Above 5% for First Time Since 2001](#item-finance-news-4) ⭐️ 8.0/10
5. [Fed minutes show broad support for further rate hikes as inflation progress stalls](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Billy Loughnane breaks AP McCoy&\#x27;s British calendar-year record](#item-culture-news-1) ⭐️ 9.0/10
2. [Birth of Match of the Day: BBC2&\#x27;s role in football&\#x27;s TV revolution](#item-culture-news-2) ⭐️ 7.0/10
3. [Philomena Lee, adoption rights campaigner, dies aged 93](#item-culture-news-3) ⭐️ 7.0/10
4. [Russ Winstanley, Wigan Casino founder, dies at 74](#item-culture-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST sets post-quantum crypto transition deadlines, deprecates RSA and ECC](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST updated its cryptographic transition guidance on December 30, deprecating elliptic-curve algorithms under 384 bits immediately and setting a December 31, 2027 deadline to disable them. RSA and larger elliptic-curve algorithms are deprecated after December 31, 2028, with full disablement planned by 2032. Five U.S. agencies, including NSA, issued a joint statement urging accelerated migration to post-quantum cryptography.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** Post-quantum cryptography refers to algorithms designed to resist attacks from quantum computers, which threaten current public-key systems such as RSA and elliptic-curve cryptography. NIST has been standardizing these algorithms to replace legacy ones, and the new guidelines set specific deprecation and disallowance dates for the older schemes.

**「Impact」** Organizations using RSA or elliptic-curve cryptography must plan migration to post-quantum algorithms by these deadlines; curves under 384 bits are already deprecated, so new deployments should use post-quantum algorithms.

**「Community Discussion」** Commenters disagreed on the timeline: one argued the two-year RSA deprecation window is too long given the fast-moving threat landscape, while another speculated the 256-bit EC break may be a classical attack used to accelerate the post-quantum transition.

**Tags**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird browser engine releases Windows alpha build](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, the independent open-source browser engine, has released an alpha build for Windows, making the from-scratch, non-Chromium engine available to Windows users. The alpha is an early release, so performance and compatibility may vary, and the project frames it as a milestone for web engine diversity. This gives Windows developers and users a new option outside Chromium- and WebKit-based browsers.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent, from-scratch browser engine that does not derive from Chromium, WebKit, or Gecko. The project has been building its own rendering stack and was previously available on macOS, as commenters report testing it there; this Windows alpha extends the engine to a new platform, giving Windows users a non-Chromium alternative.

**「Windows alpha expands Ladybird&\#x27;s reach」** Windows 10/11 x64 users can now download Ladybird alpha builds from the official site or unofficial GitHub releases, but the project&\#x27;s own benchmarks and security caveats indicate it is not yet a daily driver.

**「Community Discussion」** Commenters praised Ladybird&\#x27;s embedding potential and privacy behavior, with one user reporting it as the first browser they launched that made no immediate outbound requests and another noting the project&\#x27;s lack of default search deals or user monetization. Performance reports were mixed: one macOS user saw some canvas-heavy sites and a WASM instrument run slightly slower than Chrome, while another measured memory use from 112 MB at startup to about 1.5 GB with several heavy sites open, with a quick drop after closing.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/ElRobaMichis/ladybird-browser-windows/releases">Releases · ElRobaMichis/ ladybird - browser - windows · GitHub</a></li>
<li><a href="https://codebumble.net/insights/ladybird-browser-alpha-2026-47-8-independent-engine">Ladybird Browser Alpha : Engine Benchmarks... | Codebumble</a></li>

</ul>
</details>

**Tags**: `#browser`, `#open source`, `#Ladybird`, `#Windows`, `#web engine`

---

<a id="item-tech-news-3"></a>
### [Fingerprinting terminal emulators via escape sequences and timing](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress demonstrated how terminal emulators can be fingerprinted by sending crafted escape sequences and measuring Unicode character widths and cursor position report latency. The techniques can identify specific terminal emulator software and the font in use, based on unique response characteristics. The talk highlighted privacy implications and potential applications for terminal-based tools that could adapt their output based on detected terminal identity.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「How terminal fingerprinting works」** Terminal emulators interpret escape sequences and can report cursor position; the latency and Unicode width measurements of these responses differ between implementations, providing a basis for identifying terminals that do not self-identify.

**「Impact」** For developers of terminal-based tools, the fingerprinting technique has a concrete application: the ASCII art editor Durdraw could use detected font information to render Unicode art exports as PNG and animated GIF more accurately instead of relying on a generic font.

**「Community Discussion」** Commenters disagreed on the desirability of terminal fingerprinting: nuc1e0n argued that auto-detection of 256-color or 24-bit ANSI escape sequences is neither reliable nor desirable, calling it &\#x27;a privacy invasion&\#x27; and suggesting users be asked what they see instead. In contrast, jquast, who has worked on terminal identification for years, noted that Unicode width measurements and cursor position report latency are unique indicators of terminal emulator software, and icecheese described a concrete use case in the Durdraw ASCII art editor.

**Tags**: `#terminal emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape sequences`

---

<a id="item-tech-news-4"></a>
### [Holiday shutdowns reveal wave of cyber incidents](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

A simple list of holiday website shutdowns actually reflects a wave of cyber incidents and security-driven availability decisions. DigitalOcean Paperspace has been offline since December 22 for a &quot;suspicious activity&quot; investigation, and Hanseatic Bank&\#x27;s online banking has been down since December 21 before disclosing a cyber incident nine days later. Commenters also report coordinated AI bot attacks on small websites starting December 25, and Australian government sites are favoring security over availability.

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**「Background」** Organizations facing suspected cyber compromise increasingly choose to take services offline entirely, prioritizing containment and investigation over continuous availability. Commenters frame this list of &\#x27;holiday shutdowns&\#x27; as a wave of security-driven availability decisions, citing AI bot attacks on small websites&\#x27; API endpoints and forms beginning December 25, DigitalOcean Paperspace&\#x27;s platform-wide shutdown since December 22, and Hanseatic Bank&\#x27;s nine-day delay in disclosing a cyber incident after taking online banking offline on December 21.

**「Impact」** For DigitalOcean Paperspace customers, the platform-wide shutdown means no console or API access since December 22, even for subscription customers, with only the landing page available.

**「Community discussion」** Commenters disagree on whether the shutdowns are justified: some see them as necessary security measures, while others question the duration and transparency, such as Hanseatic Bank&\#x27;s nine-day delay in disclosing a cyber incident. Several also report coordinated AI bot attacks on small websites since December 25, suggesting a broader threat landscape.

**Tags**: `#cybersecurity`, `#availability`, `#incident-response`, `#AI-bots`, `#infrastructure`

---

<a id="item-tech-news-5"></a>
### [Helen Toner urges Google to clarify model weight theft](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

Helen Toner publicly criticized Google&\#x27;s announcement about unauthorized exfiltration from a testing environment, saying the company should immediately clarify whether its model weights were actually stolen. She noted that the current wording makes it sound like the weights might have been taken, which would be the first known case for a leading AI company. The post does not confirm the theft; it highlights a transparency concern about Google&\#x27;s vague disclosure.

rss · Simon Willison · Dec 30, 12:44

**「Background」** Google&\#x27;s December 24-25, 2026 intrusion into a standalone cloud testing environment hosting Gemini models led to the company&\#x27;s announcement that Helen Toner criticizes as vague. Google said there were no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, while reports indicate code from Gemini 4 Hydrogen and Gemini 4 Carbon was copied.

**「Impact」** If the weights were indeed taken, this would be the first known case of model weight theft at a leading AI company, raising the stakes for AI safety and industry trust. Toner&\#x27;s call for immediate clarification suggests Google should either confirm the theft or state clearly that the weights were not taken, as the current announcement leaves the situation ambiguous.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>

</ul>
</details>

**Tags**: `#ai-security`, `#model-weights`, `#google`, `#ai-ethics`, `#transparency`

---

<a id="item-tech-news-6"></a>
### [Qwen releases Qwen-Image-3.5 image generation and editing model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen announced Qwen-Image-3.5, an image generation and editing model supporting text-to-image, image-to-image, and multi-round editing. According to the company, the model maintains pixel-level consistency after more than 100 rounds of editing, can reference up to 10 input images, natively outputs RGBA transparent images, and supports rendering in dozens of languages. Pricing is $0.008 per input image for both 1K and 2K resolutions, and $0.012 per 1K output image or $0.024 per 2K output image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Image generation and editing models are AI systems that create or modify images from text prompts or reference images. Qwen-Image-3.5 is a new release in this category, supporting text-to-image, image-to-image, and multi-round editing.

**「Impact」** For developers using the model, generating a 2K output image costs twice as much as a 1K output \($0.024 vs. $0.012\), while input images cost the same regardless of resolution.

**Tags**: `#image generation`, `#Qwen`, `#AI model`, `#multimodal`, `#Alibaba`

---

<a id="item-tech-news-7"></a>
### [China&\#x27;s first mandatory L2 combined driving assistance standard effective 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced on December 30 that the mandatory national standard GB 47955—2026, &quot;Safety Requirements for Combined Driving Assistance Systems of Intelligent Connected Vehicles,&quot; will take effect on January 1, 2027. It is China&\#x27;s first mandatory national standard for L2 combined driving assistance and classifies such systems into three functional categories: basic single-lane, basic multi-lane, and pilot driving assistance. The standard mandates driver state detection, human-machine interaction requirements, clarifies driver-system responsibility boundaries, and specifies data recording requirements. Test scenarios include construction zone identification and response and roundabout traffic.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** L2 combined driving assistance systems automate both lateral and longitudinal vehicle control while requiring the driver to remain engaged and supervise. The new standard applies to this class of system, where the driver retains responsibility for monitoring the driving environment.

**「Impact」** Automakers and ADAS suppliers selling in China must update their systems to include driver state detection, specified human-machine interaction, and data recording, and validate performance in construction-zone and roundabout scenarios before the January 1, 2027 deadline.

**Tags**: `#autonomous driving`, `#automotive software`, `#regulation`, `#ADAS`, `#China tech policy`

---

<a id="item-tech-news-8"></a>
### [SpaceX Allegedly Used Anthropic Models to Train Grok; Access Cut](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to people familiar with the matter, SpaceX engineers secretly used Anthropic&\#x27;s AI models to train the Grok chatbot, as reported by The New York Times. After Anthropic executives learned of the use and objected, SpaceX immediately cut off employee access to Anthropic&\#x27;s models and halted the project, which involved hundreds of employees training Grok; Tesla engineers&\#x27; access was also cut at the same time. Days later, Tesla restored access and some SpaceX engineers were reinstated, but those involved in Grok training were permanently cut off.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Anthropic&\#x27;s terms prohibit customers from using its services to train or develop AI models without written permission, a policy the company describes as standard across the AI industry. On December 20, 2026, Anthropic announced new restrictions on Claude users and faced backlash from other AI leaders, setting the policy context for the reported dispute over SpaceX&\#x27;s use of Anthropic models to train Grok.

**「Access cutoffs and a strained partnership」** The immediate consequence is that SpaceX engineers involved in the Grok training project have been permanently barred from Anthropic&\#x27;s models, while other SpaceX and Tesla staff saw access restored after a brief suspension. The dispute also strains a major commercial relationship: Anthropic is reportedly expected to pay SpaceX about $36 billion a year for computing power, making the unauthorized training a contractual and reputational risk for both companies.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model">Can I use my Outputs to train an AI model? | Claude Help Center</a></li>
<li><a href="https://www.forbes.com/sites/zacharyfolk/2026/12/20/anthropic-facing-backlash-from-other-ai-leaders-after-announcing-new-restrictions/">Anthropic Facing Backlash From Other AI Leaders After ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/spacex-got-caught-using-anthropic-184220681.html">SpaceX Got Caught Using Anthropic’s Claude to Train Its Grok AI</a></li>
<li><a href="https://www.lawcommentary.com/articles/elon-musk-spacex-anthropic-grok-ai-training">Elon Musk’s SpaceX Accused of Using Anthropic’s AI to Train Grok</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Anthropic`, `#SpaceX`, `#Grok`, `#model training`

---

## World News

<a id="item-world-news-1"></a>
### [Cuba&\#x27;s president rejects US strike on Havana shipyard](https://www.bbc.co.uk/news/articles/c5y448l1mv9ko?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

Cuban President Miguel Díaz-Canel said Cuba &quot;will not kneel before the empire&quot; in a state radio interview two days after a US military strike on a shipyard in Havana. The attack drew criticism from UN Secretary-General Antonio Guterres, who called it a violation of international law, and from Germany, which said it did not conclude the strike was carried out in accordance with international law. US officials said Cuba was covertly building, developing and testing weapons at the site; Díaz-Canel denied this, saying the site made kitchen appliances and that US evidence had been &quot;ridiculed by experts&quot;. President Donald Trump said the US was holding &quot;extremely good talks&quot; with Cuban figures.

rss · BBC World · Dec 30, 16:12

**「US strike on Havana shipyard」** The US military strike on a shipyard in Havana occurred two days before President Díaz-Canel&\#x27;s defiant interview, which was broadcast on 30 December 2026. US officials justified the attack by accusing Cuba of &\#x27;covertly building, developing and testing&\#x27; weapons at the site, and President Trump suggested without providing evidence that Iran may have supplied some of the targeted weaponry.

**「Diplomatic fallout」** The strike prompted a hastily convened UN Security Council meeting, where US ambassador Mike Waltz defended the action, and a German government statement questioning its legality, increasing diplomatic pressure on Washington. Díaz-Canel said the attack had increased unity and &quot;anti-imperialist feelings&quot; in Cuba and thanked leaders who called him, including Mexico&\#x27;s Claudia Sheinbaum and Russia&\#x27;s Vladimir Putin, while dismissing Colombia and Argentina, which backed the US, as &quot;lackey states&quot;.

**Tags**: `#Cuba`, `#United States`, `#military conflict`, `#international relations`, `#geopolitics`

---

<a id="item-world-news-2"></a>
### [US strikes Havana military site, citing Cuban drone and missile threat](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

The US carried out a precision strike on Havana on Monday, destroying a military facility and naval shipyard, according to President Donald Trump, who said the operation eliminated Cuba&\#x27;s &quot;offensive drone and missile program.&quot; US officials cited threats from Cuban aerial drones, missiles, and unmanned underwater attack systems, and Trump suggested without evidence that Iran may have supplied some targeted weaponry. Cuba&\#x27;s President Miguel Díaz-Canel called the strike &quot;completely unjustified&quot; and denied any Cuban weapons program aimed at the US, while UN Secretary General António Guterres said it violated international law.

rss · BBC World · Dec 30, 11:43

**「Background」** Cuba lies about 90 miles \(145km\) from Florida, placing it within immediate striking distance of US territory. The Trump administration had long portrayed Cuba&\#x27;s Communist government as a national security threat and repeatedly suggested military action to topple it before Monday&\#x27;s strike.

**「Impact」** Cuba&\#x27;s foreign minister announced the severance of diplomatic relations with the US, and UN Security Council members criticized the attack at an emergency meeting, with Russia calling it &quot;unprovoked aggression&quot; and China condemning it as threatening regional peace. European allies including France and Germany said the strike was not consistent with international law, while US Democrats vowed a war powers resolution to limit further military action.

**Tags**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [US airstrike on Cuba prompts Rubio ultimatum to Castro family member](https://www.theguardian.com/world/2026/dec/30/the-focus-on-the-family-is-intentional-the-castros-who-could-be-key-to-how-cuba-crisis-plays-out) ⭐️ 9.0/10

US fighter jets bombed a Cuban military base on Monday, according to The Guardian, and hours later Secretary of State Marco Rubio phoned Raúl Guillermo Rodríguez Castro, a grandson of the Castro family known as El Cangrejo, with an ultimatum: accept economic opening and leadership changes or face more attacks. Washington briefings suggested the call was short and the message sharp. The proposed deal would involve Cuba opening economically to the US and rearranging positions at the top of the Cuban government. The attack and the call are reported, not independently confirmed.

rss · The Guardian World · Dec 30, 19:58

**「Background」** Raúl Castro, who served as Cuba&\#x27;s president until 2018, remains a powerful figure in the country&\#x27;s politics, and his grandson Raúl Guillermo Rodríguez Castro, known as El Cangrejo, is now positioned as a key interlocutor in the crisis. The ultimatum from Secretary of State Marco Rubio links Cuba&\#x27;s economic opening to a rearrangement of positions at the top of the Cuban government, a proposal that directly implicates the Castro family&\#x27;s long-standing political role.

**「Impact」** The airstrike and Rubio&\#x27;s ultimatum have hardened Cuban leadership&\#x27;s stance. President Miguel Díaz-Canel vowed Cuba will never surrender, saying the attack strengthened anti-imperialist feelings, while world leaders condemned the strikes, indicating the ultimatum has been rejected and raising the prospect of further attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike">Cuban president vows never to surrender as world leaders ...</a></li>
<li><a href="https://www.foxnews.com/world/surrender-never-defiant-cuban-dictator-mocks-trump-claims-us-bombed-pots-pans">Cuban President Miguel Díaz-Canel vows Cuba will never submit ...</a></li>
<li><a href="https://punchng.com/cuba-defies-trump-vows-never-to-surrender/">Cuba defies Trump, vows never to surrender to US</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military conflict`, `#diplomacy`, `#geopolitics`

---

<a id="item-world-news-4"></a>
### [Cuban president vows never to surrender after US airstrikes on Havana](https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike) ⭐️ 9.0/10

Cuban President Miguel Díaz-Canel vowed on Wednesday that Cuba would never surrender after US airstrikes hit a naval shipyard in Havana, calling the attack &quot;totally ridiculous&quot; because his country poses no security threat to the United States. The Guardian reported that world leaders condemned the strikes, adding to criticism of the Trump administration. The report did not include casualty figures or the full scope of the attack.

rss · The Guardian World · Dec 30, 19:22

**「US-Cuba crisis context」** The airstrikes targeted a naval shipyard in Havana, part of an ongoing US-Cuba crisis. The Guardian&\#x27;s related coverage notes the Castro family could be key to how the crisis plays out.

**「International condemnation and Cuban defiance」** The airstrikes have drawn international condemnation, and Cuba&\#x27;s government has vowed never to surrender. Bloomberg reported that global leaders have condemned the strikes and called for an immediate end to military action, while a statement cited in a Google News overview condemned the strikes as &\#x27;reckless and illegal&\#x27; and said there is no credible evidence Cuba poses a threat to US security.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike">Cuban president vows never to surrender as world leaders condemn ...</a></li>
<li><a href="https://www.bloomberg.com/news/videos/2026-12-28/world-leaders-join-condemnation-of-us-strikes-on-cuba-video">Watch World Leaders Join Condemnation of US Strikes on Cuba</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lfdTZYWkVoSFJBWUlOTWFodHd5Z0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">Google News - News about Donald Trump • Cuba - Overview</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#airstrikes`, `#international relations`, `#geopolitics`

---

<a id="item-world-news-5"></a>
### [Iranian navy reports sixth tanker fire; Trump weighs resuming combat](https://www.aljazeera.com/news/liveblog/2026/12/31/iran-war-live-more-tankers-catch-fire-after-hitting-strait-of-hormuz-mines?traffic_source=rss) ⭐️ 9.0/10

US President Donald Trump met with his national security team at Mar-a-Lago on 31 December to weigh whether to resume major combat operations against Iran, according to Al Jazeera&\#x27;s live blog. The Iranian navy reported that a sixth tanker caught fire in the Strait of Hormuz within the past 24 hours after hitting mines. Separately, the Saudi-led coalition fighting the Houthis said a projectile fired by the group landed in Jazan, Saudi Arabia, without providing details on damage or casualties.

rss · Al Jazeera · Dec 31, 00:00

**「Background」** The United States and Israel have been at war with Iran and its regional allies since 28 February 2026, following the Twelve-Day War in June 2025 and sporadic fighting during the Middle Eastern crisis sparked by the Gaza war, which began in 2023.

**「Strait of Hormuz attacks threaten oil flows and global output」** Attacks on tankers in the Strait of Hormuz, including the sixth fire reported by the Iranian navy in 24 hours, threaten to reverse a recent rise in crude oil passing through the waterway, after the U.K. Maritime Trade Operations Centre reported two earlier strikes on Dec. 18 and Iran expanded drone and missile attacks beyond the Persian Gulf \(tool-3-1, tool-3-2\). Federal Reserve Bank of Dallas research quantifies the potential effects of a Hormuz closure on global output, following the conflict&\#x27;s outbreak on Feb. 28, 2026 \(tool-3-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war">2026 Iran war - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/18/oil-prices-brent-wti-crude-iran-war.html">Oil prices: Brent and WTI in focus amid spike in Iran tanker ...</a></li>
<li><a href="https://www.cnn.com/2026/12/19/business/iran-widens-attacks-threatening-oil-supplies-prices">Iran expands attacks beyond the Strait of Hormuz ... - CNN</a></li>
<li><a href="https://www.dallasfed.org/research/economics/2026/0320">What the closure of the Strait of Hormuz means for the global ...</a></li>

</ul>
</details>

**Tags**: `#Iran`, `#Strait of Hormuz`, `#United States`, `#maritime security`, `#conflict`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Tung Chee-hwa and Zhu Rongji die, marking end of era](https://www.scmp.com/news/china/article/3378467/tung-chee-hwa-zhu-rongji-year-losses-hong-kong-mainland-china) ⭐️ 8.0/10

SCMP reported the deaths of Tung Chee-hwa, Hong Kong&\#x27;s first chief executive, and Zhu Rongji, former Chinese premier, in a year-end roundup of notable figures who died in 2026. Tung, a shipping tycoon who became Hong Kong&\#x27;s first chief executive and later an elder statesman, died aged 89. The report described him as a defining figure of the city&\#x27;s modern history. Zhu Rongji&\#x27;s death was also reported as a significant loss for mainland China.

rss · SCMP China · Dec 30, 03:20

**「Background」** Tung Chee-hwa was Hong Kong&\#x27;s first chief executive, and Zhu Rongji was a former Chinese premier who guided the country&\#x27;s market reforms in the 1990s and its entry into the World Trade Organization.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/08/12/world/asia/zhu-rongji-dead.html">Zhu Rongji , Former Premier Who Pushed China to a Market...</a></li>

</ul>
</details>

**Tags**: `#Hong Kong`, `#mainland China`, `#Tung Chee-hwa`, `#Zhu Rongji`, `#obituary`

---

<a id="item-china-news-2"></a>
### [Former Hegang Vice Mayor Zhou Changyou Expelled from Party and Public Office](https://www.chinanews.com.cn/gn/2026/12-31/10757738.shtml) ⭐️ 7.0/10

The Heilongjiang Provincial Commission for Discipline Inspection announced on Dec. 31 that Zhou Changyou, former member of the Standing Committee of the Hegang Municipal Party Committee and former vice mayor of Hegang, has been expelled from the Communist Party and dismissed from public office. The investigation, approved by the Heilongjiang Provincial Party Committee, found Zhou violated political, organizational, and integrity discipline, including accepting banquets in breach of the Central Eight-point Regulations, helping others in cadre selection in exchange for money, and using his position to benefit others in engineering contracting and business operations while illegally accepting large sums of property. The commission determined he committed serious duty violations and suspected bribery, and has transferred his case to procuratorial organs for prosecution, with his alleged illegal gains to be confiscated.

rss · 中新网国内 · Dec 31, 02:32

**「Background」** The investigation into Zhou Changyou was conducted by the Heilongjiang Provincial Commission for Discipline Inspection after the Heilongjiang Provincial Party Committee approved the review, following standard procedures for handling serious disciplinary violations by senior officials.

**Tags**: `#anti-corruption`, `#discipline inspection`, `#Heilongjiang`, `#Hegang`, `#official misconduct`

---

<a id="item-china-news-3"></a>
### [China&\#x27;s 2026: 15th Five-Year Plan approved, party governance decision adopted](https://www.chinanews.com.cn/gn/2026/12-31/10757721.shtml) ⭐️ 7.0/10

In 2026, the 14th National People&\#x27;s Congress approved the 15th Five-Year Plan outline and passed the National Development Planning Law, the Ecological Environment Code, and the Ethnic Unity and Progress Promotion Law at its March session. In October, the 20th Central Committee of the Communist Party of China adopted a decision on persistently advancing full and strict party governance at its Fifth Plenum. The year marked the first year of the 15th Five-Year Plan, with all 31 provincial-level plans released and 109 major projects accelerated, according to a year-end review by Xinhua&\#x27;s First Studio.

rss · 中新网国内 · Dec 31, 02:09

**「Background」** The 15th Five-Year Plan is the successor to the previous five-year plan cycle, with 2026 as its first year. The party governance decision was prepared after Xi Jinping set the agenda for the Fifth Plenum at the start of 2026 and after a National Party Building Work Conference in June and a July celebration of the CPC&\#x27;s 105th anniversary.

**「Impact」** China&\#x27;s 2026 trade and travel measures had direct consequences for specific groups: exporters from all least developed countries and African countries with diplomatic relations faced zero tariffs, and travelers from over 70 countries benefited from unilateral visa-free or mutual visa exemption arrangements, according to the review. The review also reported that 109 major projects under the 15th Five-Year Plan were accelerated.

**Tags**: `#习近平年度活动综述`, `#十五五规划`, `#全面从严治党`, `#国家发展规划法`, `#中国式现代化`

---

<a id="item-china-news-4"></a>
### [China&\#x27;s major science facilities reach 2026 milestones](https://www.chinanews.com.cn/gn/2026/12-31/10757649.shtml) ⭐️ 7.0/10

China&\#x27;s major national science facilities reached several milestones in 2026. The High-Intensity Heavy-Ion Accelerator in Huizhou, Guangdong, passed national acceptance on Dec. 9 and began operation, and the High Energy Photon Source in Beijing Huairou passed acceptance on Dec. 23 and opened to global users. The FAST telescope marked its 10th anniversary in September, having discovered more than 1,300 pulsars, and the Qingzhou test spacecraft launched on March 30. Construction began in March on a deep-sea floating research facility in Shanghai, with completion planned for 2030.

rss · 中新网国内 · Dec 31, 00:11

**「Background」** These facilities have been under development or operation for years: the heavy-ion accelerator began construction in late 2018 and achieved full beam line in 2025; the photon source is China&\#x27;s first high-energy and Asia&\#x27;s first fourth-generation synchrotron radiation source; FAST has operated for a decade; and the EAST tokamak has run for 20 years with more than 160,000 plasma operations.

**「Impact」** The heavy-ion accelerator is now operational and the photon source is open to global users, effective Dec. 9 and Dec. 23 respectively; the photon source provides nanometer-scale spatial resolution and picosecond time resolution for applications such as brain imaging and chip inspection. The FAST Phase II array, with dozens of 40-meter telescopes planned, is expected to improve resolution by about 200 times, according to Jiang Peng. The BEST fusion device is targeted for completion by 2027.

**Tags**: `#大科学装置`, `#科技自立自强`, `#国家重大科技基础设施`, `#高能同步辐射光源`, `#强流重离子加速器`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Year in Review: Energy Crisis and Fed Rate Hikes](https://wallstreetcn.com/articles/3789214) ⭐️ 9.0/10

2026 was marked by geopolitical shocks and policy reversals: Brent crude peaked at $141.37/barrel \(highest since 2008\) during the Hormuz crisis, and the Fed under new Chair Warsh restarted rate hikes to 4.00%-4.25% as core PCE inflation rebounded to 3.4%.

rss · 华尔街见闻 · Dec 30, 11:56

**「Background」** The US-Iran conflict disrupted Hormuz Strait shipping, and the resulting energy shock revived inflation, ending the expected global rate-cut cycle.

**「Impact」** Energy-importing economies faced higher input costs, and the Fed&\#x27;s tightening plus a stronger dollar \(index up over 8% to above 106\) pressured emerging market assets and currencies.

**Tags**: `#地缘政治`, `#能源市场`, `#货币政策`, `#全球宏观经济`, `#通胀`

---

<a id="item-finance-news-2"></a>
### [China&\#x27;s 2027 &\#x27;two new&\#x27; program allocates 890 billion yuan, expands subsidies to cleaning robots](https://www.chinanews.com.cn/cj/2026/12-31/10757680.shtml) ⭐️ 9.0/10

China&\#x27;s 2027 &\#x27;two new&\#x27; program will allocate about 890 billion yuan in special treasury bonds, with 490 billion for equipment renewal and 400 billion for consumer trade-ins, according to the National Development and Reform Commission.

rss · 中新网财经 · Dec 31, 01:18

**「Background」** The program, in its third year, expands subsidies to include cleaning robots, wall-hung boilers, and new energy pickups, building on cumulative trade-in sales of 6.1 trillion yuan since 2024.

**「Impact」** Households replacing aging appliances and vehicles, and first-time buyers of new energy vehicles, will see lower upfront costs through the expanded subsidy categories.

**Tags**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#trade-in program`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [Fed minutes signal more rate hikes, with some open to bigger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

Federal Reserve officials at their Dec. 8-9 meeting signaled further rate hikes, with minutes showing almost all participants expect additional increases and a couple seeing merit in a 50-basis-point move; the committee unanimously raised its target range to 4%-4.25% and the dot plot points to at least two more hikes in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Inflation has run above the Fed&\#x27;s 2% target for nearly six years, and officials raised their estimate of the neutral rate to 3.4% from 3.2% in September, citing strong investment demand and productivity growth.

**「Impact」** Borrowers and businesses face higher financing costs as markets price a likely quarter-point hike at the Jan. 26-27 meeting and another later in 2027; some officials also noted a sufficiently restrictive stance could soften labor market conditions.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-4"></a>
### [US Benchmark Yield Set to End Year Above 5% for First Time Since 2001](https://www.bloomberg.com/news/articles/2026-12-31/the-us-benchmark-yield-is-set-to-end-the-year-at-25-year-peak) ⭐️ 8.0/10

The US benchmark 10-year Treasury yield is set to end 2026 above 5% for the first time since 2001, capping a yearly increase driven by inflationary pressures and higher interest rates.

rss · Bloomberg Markets · Dec 31, 00:23

**「Background」** The 10-year Treasury yield, a benchmark for US borrowing costs, has climbed as investors demand higher compensation for inflation and the Federal Reserve has signaled further rate hikes; it hit 5.31% in early October, its highest since May 2002.

**「Higher borrowing costs」** Higher benchmark yields raise borrowing costs for households, businesses, and governments, with long-term corporate issuers absorbing higher fixed-rate financing costs and 30-year Treasury yields at their highest since 2007.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/rates-bonds/u.s.-10-year-bond-yield">US 10 Year Treasury Yield - Investing.com</a></li>
<li><a href="https://tensorust.com/explainers/what-is-a-treasury-yield/">What Is a Treasury Yield , and Why Are Yields Rising in 2026 ?</a></li>
<li><a href="https://www.linkedin.com/posts/nima-hakimi_the-us-treasury-yield-curve-as-of-may-6-activity-7458003696128376832-G5_x">US Treasury Yield Curve Steepens, But Long End Faces... | LinkedIn</a></li>
<li><a href="https://meyka.com/blog/bond-rout-sends-long-term-borrowing-costs-to-highest-level-in-decades-2608/">Bond Rout Sends Long-Term Borrowing Costs to Highest... | Meyka</a></li>

</ul>
</details>

**Tags**: `#US Treasury yields`, `#interest rates`, `#inflation`, `#bond market`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [Fed minutes show broad support for further rate hikes as inflation progress stalls](https://wallstreetcn.com/articles/3789260) ⭐️ 8.0/10

The Federal Reserve&\#x27;s December meeting minutes showed almost all officials still see further rate increases as appropriate, and most said progress toward the 2% inflation target has stalled; the Fed had voted 12-0 to raise rates by 25 basis points, with 17 of 18 officials projecting more hikes in 2027.

rss · 华尔街见闻 · Dec 31, 00:10

**「Background」** The minutes follow an October meeting where the Fed held rates steady but signaled a hawkish tilt; the December hike was the first increase after that pause, and officials stressed future moves depend on inflation and jobs data.

**「Impact」** For households, businesses, and investors, the hawkish minutes point to higher borrowing costs and tighter financial conditions, with traders pricing a near-90% chance of a January rate hike; the Fed stressed no commitment and decisions depend on upcoming data.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#FOMC`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Billy Loughnane breaks AP McCoy&\#x27;s British calendar-year record](https://www.theguardian.com/sport/2026/dec/30/billy-loughnane-blasts-past-ap-mccoy-riding-record-newcastle-horse-racing) ⭐️ 9.0/10

Billy Loughnane, 20, passed Sir Anthony McCoy&\#x27;s British calendar-year record of 306 winners with a four-timer at Newcastle on 30 December 2026, taking his total to 307. Loughnane, who was crowned champion Flat rider for the first time in October, had already broken Sir Gordon Richards&\#x27;s 1947 Flat record of 269 winners earlier in the year. He surpassed McCoy&\#x27;s mark with a day of the calendar year remaining.

rss · The Guardian Sport · Dec 30, 18:23

**「Background」** Loughnane was crowned champion Flat rider for the first time in October 2026 and then began a pursuit of riding records, first overhauling Sir Gordon Richards&\#x27;s tally of 269 winners in a calendar year, a mark that had stood on the Flat since 1947, and then matching McCoy&\#x27;s seasonal best of 289.

**「Impact」** Loughnane&\#x27;s 307 winners now stand as the British calendar-year record, and with the year ending on 31 December, no other jockey can surpass it in 2026.

**Tags**: `#horse racing`, `#Billy Loughnane`, `#AP McCoy`, `#record`, `#British racing`

---

<a id="item-culture-news-2"></a>
### [Birth of Match of the Day: BBC2&\#x27;s role in football&\#x27;s TV revolution](https://www.theguardian.com/football/2026/dec/30/match-of-the-day-extract-football-look-away-now) ⭐️ 7.0/10

An excerpt from Nick Mawditt&\#x27;s new book recounts how the BBC&\#x27;s Match of the Day transformed football consumption in Britain. The piece traces the show&\#x27;s origins to BBC2, launched in 1964 under controller David Attenborough, whose 625-line UHF format and relaxed programming style enabled new sports coverage. The excerpt argues this experimental approach broadened football&\#x27;s appeal and created &\#x27;armchair fans&\#x27; just as England won the 1966 World Cup.

rss · The Guardian Sport · Dec 30, 10:00

**「Background」** BBC2 launched in 1964 under controller David Attenborough with a remit for experimentation and a 625-line UHF picture, which required viewers to buy a new set or aerial. The channel&\#x27;s relaxed style and expanded schedule allowed new programme formats, including longer cricket coverage and experiments with football.

**「A lasting fixture in British broadcasting」** The programme&\#x27;s launch on BBC2 in 1964, enabled by the channel&\#x27;s experimental remit and 625-line UHF technology, established a regular Saturday-night football highlights slot. Match of the Day has been on air since 22 August 1964 and was recognised by Guinness World Records in 2015 as the longest-running football television programme in the world.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Match_of_the_Day">Match of the Day - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Match of the Day`, `#BBC broadcasting history`, `#football culture`, `#David Attenborough`, `#British television`

---

<a id="item-culture-news-3"></a>
### [Philomena Lee, adoption rights campaigner, dies aged 93](https://www.bbc.co.uk/news/articles/cme33450xl04o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Philomena Lee, the Irish adoption rights campaigner whose story inspired the Oscar-nominated film &\#x27;Philomena,&\#x27; has died aged 93. Lee died in St Albans, England, in the early hours of Tuesday after a short illness, her family said. Forced to give up her son Anthony for adoption in a 1950s mother-and-baby home, she spent 50 years searching for him; he was renamed Michael Hess and died of HIV in 1995 before they could be reunited.

rss · BBC Entertainment &amp; Arts · Dec 30, 17:50

**「Background」** Lee&\#x27;s story was told by former BBC journalist Martin Sixsmith in his book &\#x27;The Lost Child of Philomena Lee,&\#x27; which inspired the 2013 film &\#x27;Philomena&\#x27; starring Judi Dench and Steve Coogan. The film received four Oscar nominations, including Best Picture, and Dench was nominated for Best Actress for her portrayal of Lee. Lee later campaigned through the Philomena Project and met Pope Francis in 2014.

**「Impact」** Philomena&\#x27;s Law, named in her honour, came into effect in the UK in October 2026, ensuring women would not lose social welfare entitlements if they received a payment from the Irish government&\#x27;s mother-and-baby homes redress scheme. Labour MP Liam Conlon, who brought the law to Parliament, said Lee &\#x27;advocated for thousands of women and children who, like her, suffered terrible injustices in Ireland&\#x27;s mother-and-baby homes.&\#x27;

**Tags**: `#Philomena Lee`, `#adoption rights`, `#Ireland`, `#film`, `#Judi Dench`

---

<a id="item-culture-news-4"></a>
### [Russ Winstanley, Wigan Casino founder, dies at 74](https://www.bbc.co.uk/news/articles/cm1dd4z990keo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Russ Winstanley, the DJ who founded Wigan Casino and helped popularise Northern Soul, has died at 74, his family announced on Facebook. He launched the Wigan Casino all-nighters in 1973; the venue attracted more than four million visitors before closing in 1981. His daughter, Dionne Woodward, said she had been inundated with messages from around the world.

rss · BBC Entertainment &amp; Arts · Dec 30, 19:39

**「Background」** Northern Soul emerged in the late 1960s and early 1970s, celebrating rare American soul and Motown records at clubs across the north of England. Winstanley helped popularise the scene, drawing thousands of fans to Wigan and inspiring others to become DJs. He was also a regular DJ at Blackpool Mecca&\#x27;s Highland Room, another influential Northern Soul venue of the 1970s.

**Tags**: `#Northern Soul`, `#Russ Winstanley`, `#Wigan Casino`, `#music history`, `#DJ`

---
{% endraw %}
