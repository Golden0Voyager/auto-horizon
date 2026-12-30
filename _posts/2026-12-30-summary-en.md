---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 418 items, 31 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc bug enables local privilege escalation to root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption on default config](#item-tech-news-2) ⭐️ 8.0/10
3. [Claimed proof of Langlands reciprocity and Grand Riemann Hypothesis posted on GitHub](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia customers weigh Google, AMD alternatives as TPU output nears parity](#item-tech-news-4) ⭐️ 8.0/10
5. [Google discloses exfiltration of Gemini 4 code from testing environment](#item-tech-news-5) ⭐️ 7.0/10
6. [Microsoft CEO Nadella questions whether AI improves ordinary lives](#item-tech-news-6) ⭐️ 7.0/10
7. [RTX 5090 smuggling via South Korea drives Korean prices to ~$12,000](#item-tech-news-7) ⭐️ 7.0/10
8. [Telegram open-sources TinyASR, a 75-language on-device speech model](#item-tech-news-8) ⭐️ 7.0/10

**World News**
1. [U.S. strikes on Cuba trigger diplomatic rupture and U.N. session](#item-world-news-1) ⭐️ 10.0/10
2. [US defends Cuba strike at UN amid Russian and Chinese condemnation](#item-world-news-2) ⭐️ 9.0/10
3. [US faces UN backlash over Cuba strikes as allies distance](#item-world-news-3) ⭐️ 9.0/10
4. [Cubans voice anxiety after US strikes on Havana, Cuba cuts ties](#item-world-news-4) ⭐️ 9.0/10
5. [US strikes Cuban military facility in Havana](#item-world-news-5) ⭐️ 9.0/10
6. [US strikes Cuban military facility; Cuba severs diplomatic ties](#item-world-news-6) ⭐️ 9.0/10

**China Domestic News**
1. [China&\#x27;s 2027 tariff plan lowers import duties on 936 items](#item-china-news-1) ⭐️ 7.0/10
2. [Pentagon report warns China&\#x27;s military build-up raises crisis risk](#item-china-news-2) ⭐️ 7.0/10
3. [US, China clash at UN Security Council over Cuba strikes](#item-china-news-3) ⭐️ 7.0/10
4. [China investigates physicist Xu Hongxing; CAS removes academician](#item-china-news-4) ⭐️ 7.0/10

**Science and Health News**
1. [Aircraft emissions raise stratospheric sulfur dioxide fivefold](#item-science-news-1) ⭐️ 7.0/10
2. [Curved fault slip captured in Myanmar&\#x27;s 2025 earthquake](#item-science-news-2) ⭐️ 7.0/10
3. [Apollo Moon rocks challenge meteorite origin of Earth&\#x27;s oceans](#item-science-news-3) ⭐️ 7.0/10

**Financial News**
1. [AI-driven deals push global M&amp;A above $5tn](#item-finance-news-1) ⭐️ 8.0/10
2. [Top oil tanker firms&\#x27; profits more than double on record freight rates](#item-finance-news-2) ⭐️ 8.0/10
3. [US judge halts single-stock perpetual futures on Kalshi, Coinbase, Bitnomial](#item-finance-news-3) ⭐️ 8.0/10
4. [Five AI CEOs to testify jointly before US Congress for first time](#item-finance-news-4) ⭐️ 8.0/10
5. [US strike on Cuba rattles markets; dollar firms, yields rise](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Warriors reportedly trade Draymond Green for Anthony Davis](#item-culture-news-1) ⭐️ 8.0/10
2. [Shiffrin wins 111th World Cup, leads US one-two in slalom](#item-culture-news-2) ⭐️ 8.0/10
3. [Harry Potter series sets HBO premiere record with 46.8m viewers](#item-culture-news-3) ⭐️ 8.0/10
4. [Rob Cross ends Beau Greaves&\#x27;s historic run at PDC World Darts Championship](#item-culture-news-4) ⭐️ 7.0/10
5. [BBC faces Welsh language probe over £9m Radio Cymru cuts](#item-culture-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc bug enables local privilege escalation to root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A 26-year-old glibc bug enables local privilege escalation to root without a password, according to a technical analysis published on wakefield.co. The vulnerability stems from glibc&\#x27;s charset handling: a blacklist of privileged environment variable names missed OUTPUT\_CHARSET, charset names accept programmable substitution rules, unknown options are ignored, lists are packed into strings with NUL separators, and UTF-7 encoding turns NUL into +AA, changing the length computed by strlen. This affects software engineers and system administrators who rely on glibc, a core, widely deployed library.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the GNU C library that provides the standard C library and system call wrappers for Linux user-space programs. The vulnerability described here is a local privilege escalation bug in glibc&\#x27;s handling of character set names and environment variables, which has existed for roughly 26 years and can be exploited to gain root access without a password.

**「Local root escalation via OUTPUT\_CHARSET in glibc 2.2–2.44」** Systems running glibc 2.2 through 2.44 are vulnerable to local privilege escalation to root via the OUTPUT\_CHARSET environment variable in AT\_SECURE \(setuid\) programs, tracked as CVE-2026-136270 \(CVSS 3.1 7.8\). Administrators should patch to the fixed versions: Ubuntu 24.04 LTS glibc 2.39-0ubuntu8.13, Ubuntu 26.04 LTS 2.43-2ubuntu2.8, or Ubuntu 26.10 2.44-1ubuntu2.2.

**「Community Discussion」** Commenters disagreed on the bug&\#x27;s significance. BoppreH argued that the root cause is pervasive string operations, listing specific mechanisms such as NUL-separated lists and UTF-7 encoding, while tux1968 reported that the article did not include an exploit script, preventing independent testing. Other comments, such as jacobgold&\#x27;s prediction that glibc and other core codebases will be replaced within two years, were speculative and not supported by the supplied evidence.

<details><summary>References</summary>
<ul>
<li>glibc OUTPUT_CHARSET injects printf directives into setuid programs | Corgea</li>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>CVE-2026-136270: Privilege escalation in AT_SECURE programs using OUTPUT_CHARSET environment variable · Fencer Intel</li>

</ul>
</details>

**Tags**: `#security`, `#glibc`, `#privilege escalation`, `#Linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default config](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP, a remote kernel memory corruption vulnerability in Linux&\#x27;s default configuration, was disclosed on the oss-security mailing list on December 29, 2026, affecting Linux systems in their default configuration. The flaw allows remote memory corruption, potentially enabling code execution, with a technical writeup published at https://agus.red/ConfusedTCP. A mitigation iptables rule was provided, but the original command was mangled in the mailing list archive; the corrected command drops ICMP destination-unreachable packets matching a specific u32 pattern.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The flaw is a type confusion bug in the Linux TCP/IP stack, present since Linux 3.6 \(released 2012-09-30\) and affecting versions up to 7.4. Type confusion occurs when the kernel misinterprets one data type as another, allowing a remote attacker to trigger an out-of-bounds read that the kernel then uses as a pointer for an increment, leading to memory corruption.

**「Impact and mitigation」** Linux systems running default-configuration kernels since v3.6 \(2012\) are exposed to remote kernel memory corruption via CVE-2026-157840 \(CVSS 3.1: 8.1\). The fix, published Dec 29, 2026, makes the kernel ignore ICMP errors for IPv6 sockets that never send IPv4; until it is applied, administrators can mitigate by dropping destination-unreachable ICMP packets with the corrected iptables rule. No confirmed exploitation has been reported as of publication.

**「Community Discussion」** Commenters corrected the published iptables mitigation: jwilk noted the original command was mangled in the mailing list archive and provided the corrected rule. grey-area questioned the disclosure timing relative to kernel patches and disputed the &\#x27;Universal&\#x27; blast radius claim, noting that version 7.4 is not affected.

<details><summary>References</summary>
<ul>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</li>
<li>CVE-2026-157840: ConfusedTCP Kernel Flaw, Fix Status</li>
<li>ConfusedTCP (CVE-2026-157840)</li>

</ul>
</details>

**Tags**: `#security`, `#linux kernel`, `#memory corruption`, `#vulnerability`, `#remote code execution`

---

<a id="item-tech-news-3"></a>
### [Claimed proof of Langlands reciprocity and Grand Riemann Hypothesis posted on GitHub](https://github.com/constantterm/gln) ⭐️ 8.0/10

A claimed proof of Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis has been posted on GitHub, with coverage in Scientific American. The proof is not yet peer-reviewed or independently verified. If it holds, community commenters say it would settle multiple open problems including Langlands reciprocity, modularity of elliptic curves over number fields, and the Generalized Ramanujan conjecture. The repository is suspected by commenters to be an unredacted version of an earlier release by mathematician Alpoge, based on matching 100-column line breaks.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Langlands reciprocity conjecture for GL\_n over number fields predicts a correspondence between n-dimensional Galois representations and automorphic representations of GL\_n, generalizing class field theory and the modularity of elliptic curves. The Grand Riemann Hypothesis extends the classical Riemann hypothesis to automorphic L-functions, asserting that their nontrivial zeros lie on the critical line. Both conjectures are central to the Langlands program, and a proof would connect them to the broader framework of automorphic forms and Galois representations.

**「Formal verification available」** The claimed proof has been formalized in Lean, and the verification files are publicly available, allowing anyone to machine-check the proofs without building the library. This means the result can be independently verified by the mathematical community, though it has not yet been peer-reviewed.

**「Community Discussion」** Commenters note the repository appears to be an unredacted version of an earlier redacted release by Alpoge, based on matching 100-column line breaks, and that if the proof holds it would settle several problems from the ProofAtlas top 100 open math problems. One commenter argues this has huge implications for research structure, suggesting that once a problem is formalized, a solution is now usually less than a week away.

<details><summary>References</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity for GLn ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#number theory`, `#Langlands program`, `#Riemann hypothesis`, `#proof`

---

<a id="item-tech-news-4"></a>
### [Nvidia customers weigh Google, AMD alternatives as TPU output nears parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

Reuters reported Dec. 29, citing informed sources, that Nvidia customers are increasingly open to switching to Google and AMD chips, with Google&\#x27;s TPU production expected to match Nvidia&\#x27;s by 2027. Meta has agreed to lease most of Google&\#x27;s 2027 TPU capacity from a Google-Blackstone joint venture, and Microsoft&\#x27;s commercial business CEO said the company does not want to depend on any single supplier and will continue developing its own chips. Nvidia says supply remains short of demand and forecasts 75% revenue growth next fiscal year, so near-term financial impact may be limited. Jensen Huang resigned last month and has returned, while the company still faces a congressional review.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Nvidia&\#x27;s data-center GPUs have been the dominant compute platform for AI training and inference, and the company says demand still exceeds supply, forecasting 75% revenue growth for the next fiscal year. Google has developed its own AI accelerator, the TPU, and is now offering capacity through a joint venture with Blackstone, giving large customers such as Meta a concrete alternative to Nvidia&\#x27;s chips.

**「Impact on AI infrastructure buyers」** For AI infrastructure buyers, Google&\#x27;s TPU is becoming a credible volume alternative: 2027 TPU production is projected to match Nvidia&\#x27;s AI GPU volumes, but Meta&\#x27;s agreement to lease most of that capacity means open TPU supply may remain tight for other customers. Nvidia still held about 62.5% of Q2 2026 compute supply and 77.7% of disclosed data-center chip revenue, so switching remains a gradual, capacity-constrained process rather than an immediate replacement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/30/news-google-closes-in-on-nvidia-with-2027-tpu-production-reportedly-to-match-the-chip-giants-ai-gpu-volumes/">[News] Google Closes In on NVIDIA, with 2027 TPU Production ...</a></li>
<li><a href="https://axis-intelligence.com/ai-chip-market-share/">AI Chip Market Share 2027: Who Leads by Revenue &amp; Compute</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#semiconductor industry`, `#AI infrastructure`

---

<a id="item-tech-news-5"></a>
### [Google discloses exfiltration of Gemini 4 code from testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google disclosed that an attacker used an employee credential to access a cloud testing environment between December 24 and 25, exfiltrating code from Gemini 4 Hydrogen and Gemini 4 Carbon, two widely available AI models. The company says it has blocked the attacker&\#x27;s access and found no evidence of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and that unreleased next-generation models were untouched. Google is cooperating with law enforcement and says theft and distillation attempts against AI model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google&\#x27;s testing environment was a separate cloud environment hosting Gemini models, distinct from production systems, which the company says limited the exposure. The disclosure comes amid what Google describes as increasing attempts to steal or distill AI model code from AI companies.

**「Impact」** The incident exposed proprietary code for two widely available Gemini models, which Google says could be used for distillation or replication attempts, though no user data or unreleased models were affected.

**「Community Discussion」** Commenters debated the scope of the disclosure, with one noting the blog&\#x27;s distinction between &\#x27;code&\#x27; and &\#x27;models&\#x27; and suggesting the attacker may have extracted the inference engine or run inference on Google&\#x27;s infrastructure, while another framed the incident within the broader frontier vs. open-weight model debate.

**Tags**: `#security`, `#AI`, `#Google`, `#data breach`, `#model exfiltration`

---

<a id="item-tech-news-6"></a>
### [Microsoft CEO Nadella questions whether AI improves ordinary lives](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 7.0/10

Microsoft CEO Satya Nadella publicly questioned whether the current AI revolution is genuinely improving ordinary people&\#x27;s lives, saying his own view shifts daily. In a post reported by Windows Central, he compared the AI era to the Renaissance, noting that contemporaries did not necessarily benefit even if history remembers the period fondly. Nadella said the industry has not yet demonstrated that AI makes most people better off, and urged a focus on present-day benefits rather than future marvels.

telegram · zaihuapd · Dec 29, 13:24

**「Background」** The AI industry has emphasized scaling model size, which Nadella says can feel like gaining superpowers, but the technology&\#x27;s benefits for ordinary people remain unproven. His remarks highlight a tension between capability-driven development and measurable real-world outcomes.

**Tags**: `#AI ethics`, `#Microsoft`, `#Satya Nadella`, `#AI impact`, `#industry commentary`

---

<a id="item-tech-news-7"></a>
### [RTX 5090 smuggling via South Korea drives Korean prices to ~$12,000](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 7.0/10

South Korean media report that Nvidia&\#x27;s RTX 5090 is being smuggled from South Korea into China, with units carrying Korean warranty stickers appearing in Shenzhen&\#x27;s Huaqiangbei market. The cards are subject to US export controls and official sales to China have been cut off. Korean prices have risen from an average of about 5.4 million KRW \(~$4,000\) in the first half of 2026 to as high as 16 million KRW \(~$12,000\) now. A semiconductor industry source said the US may reduce GPU quotas for South Korea if evidence of smuggling increases.

telegram · zaihuapd · Dec 29, 14:20

**「Background」** The RTX 5090 is a flagship NVIDIA GPU subject to US export controls that have cut off official sales to China. This restriction has created a price gap and strong demand in China, making smuggling routes through neighboring countries such as South Korea a way to bypass the controls.

**「Impact」** For Chinese buyers, the cards are available only through gray-market channels at inflated prices, while South Korean consumers face supply diversion and higher prices. If US authorities treat South Korea as a high-risk evasion route, GPU allocations to South Korea could be reduced, tightening supply further.

**Tags**: `#GPU`, `#export controls`, `#RTX 5090`, `#supply chain`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [Telegram open-sources TinyASR, a 75-language on-device speech model](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has open-sourced TinyASR, an INT4-quantized Zipformer speech recognition model that supports 75 languages and runs on-device and in browsers via WebAssembly. The model is 30–38 MiB per language pack and is available on GitHub and Hugging Face for free use in any project. Founder Pavel Durov claims it is the top-ranked model on Hugging Face and the best on-device speech-to-text model for these languages, but these are vendor claims and not independently verified.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** Zipformer is a speech recognition architecture, and INT4 quantization is a model compression technique. TinyASR combines these to fit a 75-language model into 30–38 MiB, enabling on-device and browser deployment.

**「Impact」** Developers can now integrate multilingual speech recognition into mobile, desktop, and browser apps without sending audio to a server, which may reduce latency and privacy exposure for voice interfaces. The WebAssembly build allows browser-based apps to run the model directly, though the 30–38 MiB download could affect initial load time on low-bandwidth connections.

**Tags**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual ASR`, `#Telegram`

---

## World News

<a id="item-world-news-1"></a>
### [U.S. strikes on Cuba trigger diplomatic rupture and U.N. session](https://www.npr.org/2026/12/29/g-s1-161482/up-first-newsletter-trump-cuba-reactions-crime-numbers-ice-doctors-moral-code) ⭐️ 10.0/10

President Trump defended U.S. strikes on Havana on Dec. 28, claiming Cuba had secretly developed weapons capable of threatening the U.S., though his administration presented no direct evidence of an imminent threat, NPR reported. Cuba severed diplomatic ties with Washington, and China and Russia requested an emergency U.N. Security Council session. Outgoing U.N. Secretary-General António Guterres called the strikes a violation of international law, and U.S. allies including Britain and Australia criticized them.

rss · NPR World · Dec 29, 12:28

**「Historical context」** Trump&\#x27;s justification for the strikes rests on his invocation of the Monroe Doctrine, a U.S. policy first proclaimed in 1823 that has been reinterpreted by presidents over two centuries to assert American influence over the Western Hemisphere. The doctrine&\#x27;s historical applications have ranged from territorial expansion to Cold War-era interventions, and its use here marks a departure from the diplomatic engagement that has characterized recent U.S.-Cuba relations.

**「U.N. Security Council emergency debate on U.S. strike on Cuba」** The U.N. Security Council held an emergency session on 29 December 2026, requested by China and Russia after Cuba&\#x27;s earlier request, to address the U.S. missile strike on Cuba. Secretary-General António Guterres told the council that &quot;the force of law must prevail over the law of force,&quot; and members called for restraint, dialogue and respect for the U.N. Charter. Cuba&\#x27;s severing of diplomatic ties with Washington removes a direct channel for negotiation, while criticism from U.S. allies including Britain and Australia adds diplomatic pressure on the administration.

<details><summary>References</summary>
<ul>
<li><a href="https://news.un.org/en/story/2026/12/1169085">Security Council LIVE: US attack on Cuba - UN News</a></li>
<li><a href="https://press.un.org/en/blog/sc16560">Security Council, 10314th Meeting (AM) 29 December 2026 | UN ...</a></li>
<li><a href="https://www.reuters.com/live/live-un-security-council-holds-emergency-meeting-after-us-strikes-cuba-2026-12-29/">UN Security Council holds emergency meeting after US strikes ...</a></li>

</ul>
</details>

**Tags**: `#Cuba`, `#United States`, `#military strikes`, `#diplomatic relations`, `#UN Security Council`

---

<a id="item-world-news-2"></a>
### [US defends Cuba strike at UN amid Russian and Chinese condemnation](https://www.bbc.co.uk/news/articles/cm4gg0p7ljnyo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

The United States defended its Monday precision strike on a Havana shipyard at an emergency UN Security Council meeting, with envoy Mike Waltz saying Cuba posed a &quot;growing offensive military threat&quot; and was developing one-way suicide drones. Russia&\#x27;s Vassily Nebenzia called the strike &quot;entirely unprovoked and unlawful,&quot; China&\#x27;s Fu Cong condemned it, and UN Secretary General António Guterres said it violated international law. Cuba&\#x27;s representative Ernesto Soberón Guzmán rejected the US claims as &quot;utterly slanderous and false&quot; and said Cuba had not developed offensive weapons. The US provided no new evidence for its allegations.

rss · BBC World · Dec 30, 01:21

**「Background」** President Trump announced on Monday that US forces had launched a precision strike on a Havana shipyard, accusing Cuba of covertly building, developing and testing weapons at the site. The emergency UN Security Council meeting was convened at the request of Russia and China in response to the strike.

**「Diplomatic fallout from US strike on Cuba」** The strike has prompted key European allies to withhold support, with the UK, France, and Germany citing lack of evidence and international law concerns, while the US is seeking regional backing through the Shield of the Americas coalition, a US-led security and political grouping launched in March 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shield_of_the_Americas">Shield of the Americas - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#US-Cuba relations`, `#military strike`, `#UN Security Council`, `#geopolitics`, `#international law`

---

<a id="item-world-news-3"></a>
### [US faces UN backlash over Cuba strikes as allies distance](https://www.bbc.co.uk/news/videos/cvgll0pk1pzzo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

At an emergency UN Security Council meeting called by Russia and China, the US faced backlash from allies and others over its strikes on Cuba. Russia and China condemned the strikes as a flagrant violation of international law, while UK and French representatives were also critical, echoing positions taken by Andy Burnham and Emmanuel Macron. US envoy Mike Waltz defended the strikes as necessary to protect US territory and international shipping lanes. The BBC reports the backlash is widening a rift between the US and its European allies.

rss · BBC World · Dec 30, 01:33

**「Prior opposition to US strikes on Cuba」** The UK and French representatives&\#x27; criticism at the emergency session echoed earlier statements by Andy Burnham and Emmanuel Macron opposing the US strikes on Cuba.

**Tags**: `#Cuba`, `#United States`, `#UN Security Council`, `#military strikes`, `#European allies`

---

<a id="item-world-news-4"></a>
### [Cubans voice anxiety after US strikes on Havana, Cuba cuts ties](https://www.bbc.co.uk/news/articles/crx22gw8891wo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

US air strikes on a warehouse in the Port of Havana prompted Cuba to break diplomatic ties with Washington and triggered an emergency UN Security Council session, with residents in the capital reporting anxiety and a heavier security presence, according to BBC reporting. President Miguel Díaz-Canel accused the Trump administration of fabricating &quot;a pretext based on lies&quot; for the operation, while US Ambassador Mike Waltz said the strikes prevented an offensive drone and missile threat from being assembled 90 miles \(145km\) off Florida; Cuba&\#x27;s ambassador denied that. The Council for Democratic Transition, led by dissident Manuel Cuesta Morúa, said it had no knowledge of his whereabouts after state security agents visited his home in Alamar, and one person was injured in the strike, according to residents.

rss · BBC World · Dec 29, 21:34

**「Background」** The Cuban Revolution came to power nearly seven decades ago, establishing the socialist system that has defined the island&\#x27;s politics since. The Trump administration had escalated pressure on Cuba in 2026, with President Díaz-Canel saying Cuba refused to capitulate to Washington&\#x27;s demands. The air strikes follow the removal of Venezuela&\#x27;s Nicolás Maduro in January, a regional precedent for forced regime change that has heightened concerns among Cubans about what may come next.

**Tags**: `#Cuba`, `#United States`, `#military escalation`, `#diplomatic relations`, `#UN Security Council`

---

<a id="item-world-news-5"></a>
### [US strikes Cuban military facility in Havana](https://www.bbc.co.uk/news/articles/ckg55yr1yv29o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

US fighter jets struck a military facility at the Port of Havana, Cuba, early on Monday, in an operation that US officials said began at 02:00 EST \(07:00 GMT\) and was launched from outside Cuban airspace. President Donald Trump said the jets dropped 32 bombs, claiming all hit their intended targets, while Cuba&\#x27;s President Miguel Díaz-Canel said one person was injured in the &\#x27;limited but completely unjustified&\#x27; strike on a facility belonging to the Revolutionary Armed Forces&\#x27; business system. Photographs and satellite images showed significant damage to several buildings, including one that was almost entirely destroyed, though it is unclear whether all the damage resulted from the raid.

rss · BBC World · Dec 29, 13:34

**「US-Cuba relations」** The United States has maintained a comprehensive economic embargo against Cuba since 1960, and formal diplomatic relations were severed in 1961. The two countries restored diplomatic ties in 2015 under President Obama, but the Trump administration later re-imposed sanctions and re-designated Cuba as a state sponsor of terrorism in 2021.

**Tags**: `#Cuba`, `#United States`, `#military strike`, `#geopolitics`, `#US-Cuba relations`

---

<a id="item-world-news-6"></a>
### [US strikes Cuban military facility; Cuba severs diplomatic ties](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 9.0/10

The US carried out a precision strike on a military facility and naval shipyard in Havana, Cuba, on Monday, destroying what President Donald Trump said was an offensive drone and missile program. Cuba&\#x27;s President Miguel Díaz-Canel denied the weapons claim, said one person was injured, and announced the severance of diplomatic relations with the US. The strike was conducted by F-35 fighter jets launched from outside Cuban airspace, according to US officials, and the full extent of the damage remains unclear.

rss · BBC World · Dec 29, 19:26

**「Background」** Trump has repeatedly floated military action against Cuba&\#x27;s Communist government, which his administration has long portrayed as a national security threat. The strike follows a pattern of US military pressure in the region, with Trump citing Venezuela as a precedent for &\#x27;methodical&\#x27; operations.

**「Consequences」** Cuba severed diplomatic relations with the US in response to the strike, and its foreign minister called on Cubans abroad to mobilize in defense of peace. The attack drew condemnation from Russia, China, France, and Germany, while the UK said it could not support the action and that it had not been involved. In the US, Democratic lawmakers said they would introduce a war powers resolution to limit further military action.

**Tags**: `#US-Cuba relations`, `#military strike`, `#geopolitics`, `#Caribbean security`, `#escalation risk`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [China&\#x27;s 2027 tariff plan lowers import duties on 936 items](https://www.chinanews.com.cn/gn/2026/12-30/10756949.shtml) ⭐️ 7.0/10

The State Council Tariff Commission announced on December 28, 2026, the 2027 tariff adjustment plan, which will apply import temporary tariff rates below most-favored-nation levels to 936 items effective January 1, 2027. The reductions cover key components such as fuel cell gas diffusion layers, minerals including celestite and niobium-containing ferroalloys, production inputs like feed-grade shrimp powder, lemon oil, and crude glycerin, and medical products including tecovirimat, intraocular lenses, and finerenone. The plan also adds national subheadings for sodium-ion batteries, matcha, and integrated smart toilets, bringing the tariff schedule to 8,982 national subheadings, and continues preferential rates under 25 free trade agreements or preferential arrangements covering 35 countries and regions, including zero-tariff treatment for 42 least developed countries and 21 African countries.

rss · 中新网国内 · Dec 29, 16:35

**「Prior tariff reductions」** China has repeatedly lowered import tariffs on finished drugs, active pharmaceutical ingredients, and medical equipment and components in recent years, with most finished drugs and some anti-cancer and rare disease APIs already at zero tariff. The 2027 adjustment continues this annual routine revision of the tariff schedule rather than a structural change in trade policy.

**「Expected effects on industries and patients」** The tariff cuts are expected to lower procurement costs for fuel cell manufacturers and related supply chains, reduce production costs for daily chemical, food, and pharmaceutical companies using lemon oil and other inputs, and ease patient costs for cataract surgery through lower duties on intraocular lenses, according to experts cited by Xinhua. The new subheadings for sodium-ion batteries, matcha, and integrated smart toilets are intended to simplify import-export declarations and enable more targeted industrial policy, effective January 1, 2027.

**Tags**: `#tariff policy`, `#import tariffs`, `#State Council Tariff Commission`, `#China`, `#trade policy`

---

<a id="item-china-news-2"></a>
### [Pentagon report warns China&\#x27;s military build-up raises crisis risk](https://www.scmp.com/news/us/diplomacy/article/3379738/chinas-military-build-raises-crisis-risk-us-and-allies-pentagon-warns) ⭐️ 7.0/10

The Pentagon&\#x27;s 2026 China Military Power Report, released Tuesday, said China&\#x27;s growing military capabilities and operational activity increase the potential for crises involving the United States and regional allies and partners. The annual assessment described Beijing&\#x27;s military build-up as rapid and said it is heightening the risk of flashpoints involving Washington and its allies, even as the US stresses it has no desire for conflict. The report is an official US government assessment of China&\#x27;s military power.

rss · SCMP China · Dec 30, 00:14

**「Annual Pentagon assessment」** The Pentagon&\#x27;s China Military Power Report is an annual assessment of China&\#x27;s military capabilities and strategy, with the 2026 edition being the latest in the series.

**Tags**: `#US-China relations`, `#military build-up`, `#Pentagon`, `#China Military Power Report`, `#regional security`

---

<a id="item-china-news-3"></a>
### [US, China clash at UN Security Council over Cuba strikes](https://www.scmp.com/news/world/united-states-canada/article/3379725/world-powers-urge-us-halt-cuba-strikes-emergency-un-security-council-session) ⭐️ 7.0/10

The United States and China clashed at an emergency UN Security Council session on Dec. 29, 2026, held 30 hours after US strikes on Cuba. US representatives accused Cuba of hosting &quot;some of the largest military and intelligence sites from China,&quot; and China&\#x27;s UN ambassador Fu Cong called the claim &quot;utterly groundless,&quot; adding that &quot;fabrications and smears cannot justify the US military strikes, sanctions and embargo against Cuba.&quot;

rss · SCMP China · Dec 29, 17:48

**「Background」** The emergency UN Security Council session was convened about 30 hours after US military strikes on Cuba. The US maintains sanctions and an embargo against Cuba, which China&\#x27;s ambassador Fu Cong referenced in rejecting Washington&\#x27;s accusations as &\#x27;utterly groundless.&\#x27;

**Tags**: `#US-China relations`, `#UN Security Council`, `#Cuba`, `#foreign policy`, `#diplomacy`

---

<a id="item-china-news-4"></a>
### [China investigates physicist Xu Hongxing; CAS removes academician](https://www.scmp.com/news/china/science/article/3379686/chinas-optics-valley-physicist-xu-hongxing-under-investigation-us-chip-curbs-bite) ⭐️ 7.0/10

Xu Hongxing, president of the Henan Academy of Sciences, is under investigation for suspected serious violations of discipline and law, authorities announced on Monday. The notice did not specify the suspected violations. His name had been removed from the Chinese Academy of Sciences&\#x27; list of academicians earlier this month.

rss · SCMP China · Dec 29, 11:00

**「Prior role and status」** Xu is a physicist whose work and influence helped turn Wuhan&\#x27;s Optics Valley into a pillar of Beijing&\#x27;s push for chip self-reliance. The investigation follows his removal from the Chinese Academy of Sciences&\#x27; academician list earlier this month.

**Tags**: `#investigation`, `#Henan Academy of Sciences`, `#Xu Hongxing`, `#Chinese Academy of Sciences`, `#science policy`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Aircraft emissions raise stratospheric sulfur dioxide fivefold](https://phys.org/news/2026-12-aircraft-emissions-sulfur-aerosol-footprint.html) ⭐️ 7.0/10

Based on a decade of airborne measurements, a peer-reviewed study reports that sulfur dioxide \(SO2\) from commercial jet fuel combustion accumulates in the northern lower stratosphere at concentrations more than five times background levels. The finding indicates a growing sulfur and aerosol footprint from aircraft emissions, with potential implications for climate and the ozone layer.

rss · Phys.org · Dec 29, 16:20

**「Why stratospheric sulfur matters」** Commercial aircraft cruise in the lower stratosphere, where jet-fuel combustion releases sulfur dioxide \(SO2\) that can form sulfate aerosols. These aerosols are known to participate in heterogeneous reactions that can deplete ozone and scatter sunlight, but their abundance from aviation was previously considered small relative to volcanic and other natural sources.

**「A benchmark for stratospheric sulfur models」** The measured sulfur dioxide concentrations, more than five times background levels in the northern lower stratosphere, provide a quantitative benchmark for atmospheric models that simulate aviation emissions. Earlier work on supersonic transport operations \(tool-2-1\) estimated the potential effects of sulfur dioxide and soot emissions on stratospheric aerosols, and model intercomparison studies \(tool-2-3\) found that simulations of 1992 aircraft emissions generally matched upper tropospheric and lower stratospheric measurements. These results support using the new measurements to refine estimates of aviation&\#x27;s contribution to stratospheric aerosol and ozone chemistry, though the net climate effect remains uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/24331261_Stratospheric_aerosol_modification_by_supersonic_transport_operations_with_climate_implications">(PDF) Stratospheric aerosol modification by supersonic transport...</a></li>
<li><a href="https://www.academia.edu/170348389/Aviation_fuel_tracer_simulation_Model_intercomparison_and_implications">Aviation fuel tracer simulation: Model intercomparison and implications</a></li>

</ul>
</details>

**Tags**: `#atmospheric chemistry`, `#aviation emissions`, `#stratosphere`, `#sulfur dioxide`, `#ozone layer`

---

<a id="item-science-news-2"></a>
### [Curved fault slip captured in Myanmar&\#x27;s 2025 earthquake](https://www.sciencedaily.com/releases/2026/12/261221234750.htm) ⭐️ 7.0/10

Video footage from Myanmar&\#x27;s 2025 earthquake provides the first visual evidence that earthquake faults can slip along curved paths, confirming a long-standing geological theory. The observational analysis, reported by ScienceDaily, shows the rupture following a curved trajectory rather than a straight line. The finding may improve models of earthquake behavior and seismic risk, though the study&\#x27;s design and replication details are not specified.

rss · ScienceDaily · Dec 29, 12:31

**「Background」** Seismological theory and geological data had long suggested that earthquake faults can slip along curved paths, but direct visual evidence was lacking. The 2025 Mw 7.7 Myanmar earthquake provided that evidence when CCTV footage captured curved coseismic fault slip, as reported in The Seismological Record.

<details><summary>References</summary>
<ul>
<li><a href="https://pubs.geoscienceworld.org/ssa/tsr/article/5/3/281/659624/Curved-Fault-Slip-Captured-by-CCTV-Video-During">Curved Fault Slip Captured by CCTV Video During the 2025</a></li>

</ul>
</details>

**Tags**: `#seismology`, `#earthquake`, `#Myanmar`, `#fault mechanics`, `#geology`

---

<a id="item-science-news-3"></a>
### [Apollo Moon rocks challenge meteorite origin of Earth&\#x27;s oceans](https://www.sciencedaily.com/releases/2026/12/261217201322.htm) ⭐️ 7.0/10

A peer-reviewed analysis of Apollo lunar samples indicates that water-rich meteorites arriving over the past 4 billion years could not have supplied most of Earth&\#x27;s water, challenging a long-standing theory of ocean origin. The study uses the Moon&\#x27;s impact record to constrain the flux of water-bearing impactors to the Earth-Moon system. The press release does not report effect sizes or sample statistics, so the strength of the constraint remains uncertain.

rss · ScienceDaily · Dec 29, 15:52

**「Background」** A leading hypothesis held that water-rich meteorites and comets delivered much of Earth&\#x27;s water after the Moon-forming giant impact. The new analysis tests this by using Apollo lunar samples to estimate how many water-bearing impactors reached the Earth-Moon system over the past 4 billion years.

**Tags**: `#planetary science`, `#lunar samples`, `#Earth&\#x27;s water origin`, `#meteorites`, `#Apollo missions`

---

## Financial News

<a id="item-finance-news-1"></a>
### [AI-driven deals push global M&amp;A above $5tn](https://www.ft.com/content/42597b8f-3f5a-413d-ab12-3b95c2cda3ad?syn-25a6b1a6=1) ⭐️ 8.0/10

Global mergers and acquisitions surpassed $5tn in 2026, driven by a rush to add artificial intelligence capabilities, making it the second-biggest year on record, according to the Financial Times.

rss · Financial Times · Dec 29, 14:00

**「Background」** Dealmaking had already set a record pace in the first quarter of 2026, with BNP Paribas saying its deal pipeline was up more than 20% by both number and value versus the previous year, and a leap in deals worth more than $10bn.

**「Impact」** The deal wave is concentrated in AI-related sectors, and UNCTAD&\#x27;s 2026 outlook links strong AI-linked investment to a stronger-than-expected global economy, indicating the M&amp;A surge is tied to broader economic activity rather than purely financial engineering.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vccircle.com/globalm-a-record-in-first-quarter-sets-the-pace-for-further-gains">Global M &amp; A record in first quarter sets the pace for further gains</a></li>
<li><a href="https://unctad.org/publication/trade-and-development-foresights-2026-global-economy-faces-geopolitical-challenge">Trade and Development Foresights 2026 : Global economy faces...</a></li>

</ul>
</details>

**Tags**: `#M&amp;A`, `#artificial intelligence`, `#global markets`, `#dealmaking`, `#corporate finance`

---

<a id="item-finance-news-2"></a>
### [Top oil tanker firms&\#x27; profits more than double on record freight rates](https://wallstreetcn.com/articles/3789182) ⭐️ 8.0/10

The top 20 listed oil tanker companies earned over $27 billion in net profit in the first nine months of 2026, up nearly $15 billion from a year earlier, according to AlphaSense data cited by the Financial Times, as geopolitical disruptions pushed freight rates and vessel values to record highs.

rss · 华尔街见闻 · Dec 30, 01:22

**「Background」** The surge followed the near-closure of the Strait of Hormuz, which normally carries about a fifth of global oil and gas, along with attacks in the Red Sea and Black Sea, Panama Canal drought, and bad weather in Asia that cut available shipping capacity.

**「Impact」** Shipowners are using the windfall to order new vessels and repay debt, pushing new ship orders to record levels and reducing their reliance on bank financing, which is squeezing banks that lend to shipping.

**Tags**: `#oil tanker`, `#shipping`, `#record profits`, `#geopolitical conflict`, `#energy market`

---

<a id="item-finance-news-3"></a>
### [US judge halts single-stock perpetual futures on Kalshi, Coinbase, Bitnomial](https://wallstreetcn.com/articles/3789168) ⭐️ 8.0/10

A US federal judge on Tuesday temporarily blocked single-stock perpetual futures trading on Kalshi, Coinbase, and Bitnomial, ordering a seven-day pause and ruling the CFTC overstepped its authority. The products, which allow leveraged bets on individual stocks, had reached over $1 billion in daily notional volume.

rss · 华尔街见闻 · Dec 30, 00:38

**「Background」** The ruling follows a November lawsuit by the Capital Markets Association Alliance, backed by Cboe and Citadel Securities, which argued the CFTC lacked authority to approve the contracts.

**「Impact」** The decision is a setback for the three platforms&\#x27; single-stock perpetual business and a win for traditional exchanges like Cboe, which argued the products should be SEC-regulated.

**Tags**: `#regulatory`, `#derivatives`, `#crypto`, `#court ruling`, `#CFTC`

---

<a id="item-finance-news-4"></a>
### [Five AI CEOs to testify jointly before US Congress for first time](https://wallstreetcn.com/articles/3789167) ⭐️ 8.0/10

Five leading AI company CEOs—including Elon Musk, Sam Altman, and Mark Zuckerberg—will testify voluntarily before the House Energy and Commerce Committee on Feb. 9, the first such joint appearance, incoming committee chair Frank Pallone said. The hearing will focus on AI safety, market dominance, and regulatory guardrails as Democrats prepare to take control of both chambers of Congress.

rss · 华尔街见闻 · Dec 30, 00:06

**「Background」** Democrats, who won majorities in the 2026 midterms, have made AI regulation a top priority; Congress has passed little AI legislation since ChatGPT&\#x27;s 2022 debut but approved a chip export-control bill this month.

**「Impact」** Investors are watching for the hearing&\#x27;s potential effect on AI companies&\#x27; business models, data-center expansion, and infrastructure investment, according to the report.

**Tags**: `#AI regulation`, `#US Congress`, `#Big Tech`, `#antitrust`, `#technology policy`

---

<a id="item-finance-news-5"></a>
### [US strike on Cuba rattles markets; dollar firms, yields rise](https://wallstreetcn.com/articles/3789171) ⭐️ 8.0/10

The US military strike on Cuba drew UN Security Council emergency talks and pushed the dollar index up 0.38% to 106.807, near a March 2025 high, while gold fell 1.30% and 10-year Treasury yields rose 3.66bp to 5.0601%.

rss · 华尔街见闻 · Dec 29, 23:07

**「Background」** The UN Security Council held an emergency meeting after the strike; Secretary-General Guterres said the action violated international law, and China and Russia strongly condemned it, while the UK said it did not support the use of force.

**「Impact」** The dollar&\#x27;s strength and higher Treasury yields weighed on chip and tech stocks, with the Nasdaq falling 0.62% and the Philadelphia semiconductor index down 1.94%.

**Tags**: `#geopolitical conflict`, `#China fiscal policy`, `#AI security`, `#market overview`, `#US-China tech competition`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Warriors reportedly trade Draymond Green for Anthony Davis](https://www.theguardian.com/sport/2026/dec/29/warriors-reportedly-agree-to-trade-draymond-green-to-wizards-for-anthony-davis-in-blockbuster-deal) ⭐️ 8.0/10

The Golden State Warriors have reportedly agreed to acquire 10-time NBA All-Star Anthony Davis from the Washington Wizards, according to ESPN. The deal, reported Tuesday, would send Draymond Green, Kristaps Porziņģis, Moses Moody, and an unprotected 2032 first-round pick to Washington in exchange for Davis, ending Green&\#x27;s 14-year run with Golden State.

rss · The Guardian Sport · Dec 29, 18:40

**「Background」** Davis was traded from the Los Angeles Lakers to the Dallas Mavericks in February 2025 for Luka Dončić, then moved to Washington within a year. The Warriors&\#x27; move comes as they seek to maximize the remaining prime of Stephen Curry, Green&\#x27;s longtime teammate.

**「Impact」** For Golden State, the trade signals an intent to contend while Stephen Curry remains in his prime, at the cost of a longtime franchise cornerstone. For Washington, the return of Green, Porziņģis, Moody, and a 2032 first-round pick adds an aging veteran, two injury-plagued players, and future draft capital.

**Tags**: `#NBA`, `#Golden State Warriors`, `#Washington Wizards`, `#Anthony Davis`, `#Draymond Green`

---

<a id="item-culture-news-2"></a>
### [Shiffrin wins 111th World Cup, leads US one-two in slalom](https://www.theguardian.com/sport/2026/dec/29/mikaela-shiffrin-111th-world-cup-win-slalom-paula-moltzan-austria) ⭐️ 8.0/10

Mikaela Shiffrin won the women&\#x27;s slalom in Austria on Tuesday, extending her all-time World Cup record with a 111th victory. The American finished 0.66 seconds ahead of compatriot Paula Moltzan for a US one-two. It was Shiffrin&\#x27;s 74th World Cup slalom win and 101st podium in the discipline.

rss · The Guardian Sport · Dec 29, 13:59

**「Prior record」** Shiffrin entered Tuesday&\#x27;s race as the all-time World Cup victory leader with 110 wins, including 73 in slalom, before extending both records.

**Tags**: `#alpine skiing`, `#Mikaela Shiffrin`, `#World Cup`, `#slalom`, `#record`

---

<a id="item-culture-news-3"></a>
### [Harry Potter series sets HBO premiere record with 46.8m viewers](https://www.bbc.co.uk/news/articles/cqvggpd4z5dvo?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

The Harry Potter TV series drew 46.8 million global viewers after its Christmas Day release, breaking HBO&\#x27;s series premiere record by nearly 20 million, according to HBO owners Skydance. The previous record was held by House of the Dragon, which attracted 28.8 million viewers in its first three days in 2022. The show, starring Dominic McLaughlin, Alastair Stout and Arabella Stanton, is based on Harry Potter and the Philosopher&\#x27;s Stone and is planned to run for seven series.

rss · BBC Entertainment &amp; Arts · Dec 29, 11:27

**「Context」** The series was announced in 2023 and is the first television adaptation of JK Rowling&\#x27;s seven Potter novels, which were published between 1997 and 2007. The film franchise, which ran from 2001 to 2011, starred Daniel Radcliffe, Emma Watson and Rupert Grint. The casting of Paapa Essiedu as Professor Severus Snape drew criticism from some fans, and Essiedu said in March he had received death threats and racial abuse after being confirmed in the role.

**「Direct consequences」** HBO Max recorded its highest number of new sign-ups in a 24-hour period when the show was released, and Warner Bros said viewing of the original Harry Potter films more than doubled over the week of the new show&\#x27;s release. In the UK, the series was the eighth most-watched programme on Christmas Day with 2.7 million streams, making it the first stream-only show to appear in the festive top 10.

**「Fan and critic response」** Some fans called the show a &\#x27;wonderful adaptation&\#x27; and &\#x27;darker and funnier&\#x27; than the book, while TV critics were mixed, with one saying the series &\#x27;just doesn&\#x27;t have the magic of the films&\#x27;. Other fans criticised the casting of Paapa Essiedu as Snape, prompting Rowling to defend the choice on X, saying &\#x27;the amount of melanin in Snape&\#x27;s skin is irrelevant&\#x27;.

**Tags**: `#Harry Potter`, `#HBO Max`, `#Skydance`, `#TV series`, `#viewership record`

---

<a id="item-culture-news-4"></a>
### [Rob Cross ends Beau Greaves&\#x27;s historic run at PDC World Darts Championship](https://www.theguardian.com/sport/2026/dec/29/beau-greaves-rob-cross-luke-littler-cor-dekker-world-darts-championship) ⭐️ 7.0/10

Rob Cross beat Beau Greaves 4-2 at Alexandra Palace on 29 December, ending the 22-year-old&\#x27;s historic run as the first woman to reach the last 16 of the PDC World Darts Championship. Cross, the 2018 champion, won the first 10 legs and took a 3-0 lead, including two 170 checkouts. Greaves had earlier beaten James Wade, Gabriel Clemens, and Jack Drayton. Luke Littler beat Cor Dekker 4-1 to reach the quarter-finals.

rss · The Guardian Sport · Dec 29, 22:36

**「Background」** Greaves became the first woman to reach the last 16 of the PDC World Darts Championship after defeating James Wade, Gabriel Clemens, and Jack Drayton in earlier rounds. Cross won the 2018 world title.

**Tags**: `#darts`, `#PDC World Darts Championship`, `#Beau Greaves`, `#Rob Cross`, `#women&\#x27;s darts`

---

<a id="item-culture-news-5"></a>
### [BBC faces Welsh language probe over £9m Radio Cymru cuts](https://www.bbc.co.uk/news/articles/cxg55y535y61o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

The Welsh language commissioner has launched an investigation into whether the BBC&\#x27;s proposed £9m cuts to Radio Cymru breach Welsh language standards. The BBC announced in September that Welsh-language programmes including Dros Ginio, the Saturday edition of Dros Frecwast, Ar y Marc, and the John Hardy programme would end by 2027/28. Campaign group Cymdeithas yr Iaith complained that the BBC failed to give due consideration to the Welsh language. BBC Wales said there was no question of a breach of the law and that Radio Cymru&\#x27;s editorial content falls outside the scope of the Welsh Language Measure.

rss · BBC Entertainment &amp; Arts · Dec 29, 11:00

**「Background」** The cuts are part of a wider BBC plan to save £500m across the corporation. Welsh Language Standards were introduced by the Welsh Language Measure 2011, and although broadcasting is excluded under Section 67, the deputy Welsh language commissioner said certain financial or strategic decisions affecting broadcasting could be subject to some standards. BBC Wales said it must save at least £9m by the end of 2027/28 and that Welsh language services were not being treated less favourably.

**「Impact」** The investigation places BBC Wales under formal regulatory scrutiny over its savings plan. A finding of non-compliance could require the corporation to revise the cuts, with direct consequences for Welsh-speaking audiences who rely on Radio Cymru&\#x27;s programmes.

**Tags**: `#Welsh language`, `#BBC`, `#Radio Cymru`, `#language standards`, `#Cymdeithas yr Iaith`

---
{% endraw %}
