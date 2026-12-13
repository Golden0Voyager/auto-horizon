---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

{% raw %}
> From 326 items, 24 important content pieces were selected

---

**Technology News**
1. [OpenAI releases Lean-formalized proofs of abc conjecture and ERH](#item-tech-news-1) ⭐️ 9.0/10
2. [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](#item-tech-news-2) ⭐️ 8.0/10
3. [AI-assisted extended Riemann hypothesis proof draws scrutiny over &\#x27;sorry&\#x27; placeholders](#item-tech-news-3) ⭐️ 8.0/10
4. [MediaTek mt\_wifi driver flaws allow WPA2/WPA3 bypass and SAE key recovery](#item-tech-news-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 patches critical security flaw](#item-tech-news-5) ⭐️ 7.0/10
6. [SECOM Trust Systems fixes predictable certificate serial numbers; 143k remain valid](#item-tech-news-6) ⭐️ 7.0/10

**World News**
1. [Deadly blast at Serbian explosives factory kills 11, injures 1,700](#item-world-news-1) ⭐️ 8.0/10
2. [Chinese car brands overtake Japanese in Europe as US moves to ban](#item-world-news-2) ⭐️ 8.0/10
3. [Trump says Putin agreed to holiday ceasefires; Zelensky backs proposal](#item-world-news-3) ⭐️ 8.0/10
4. [US imposes global export license requirements on quantum and semiconductor items](#item-world-news-4) ⭐️ 8.0/10
5. [Belgium&\#x27;s PM Bart De Wever resigns after coalition fails on budget](#item-world-news-5) ⭐️ 7.0/10
6. [One killed in neo-Nazi attack on Milwaukee mosque](#item-world-news-6) ⭐️ 7.0/10

**China Domestic News**
1. [Central Economic Work Conference sets 2027 employment, capital market priorities](#item-china-news-1) ⭐️ 8.0/10

**Science and Health News**
1. [Beam&\#x27;s base-editing therapy risto-cel eliminates sickle cell pain episodes](#item-science-news-1) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [G7 Central Banks Poised for Coordinated Rate Hikes](#item-finance-news-1) ⭐️ 9.0/10
2. [China sets 2027 economic agenda around six priorities, led by domestic demand](#item-finance-news-2) ⭐️ 9.0/10
3. [Kingdom Holding to Buy Riyad Bank Stake for $3.8 Billion](#item-finance-news-3) ⭐️ 8.0/10
4. [Australian Auction Market Sees Fifth Week of Unsold Homes](#item-finance-news-4) ⭐️ 8.0/10
5. [FT: Kremlin-backed scheme used Tether to launder $10bn](#item-finance-news-5) ⭐️ 8.0/10

**Culture, Society and Sports**
1. [Beau Greaves stuns James Wade to become second woman at PDC worlds](#item-culture-news-1) ⭐️ 9.0/10
2. [Mao Shimada wins Grand Prix Final with quad toe loop](#item-culture-news-2) ⭐️ 8.0/10
3. [Aston Martin F1 staff quit over Israeli military drone deal](#item-culture-news-3) ⭐️ 7.0/10
4. [Joshua beats Fury on points, dedicates win to late friends](#item-culture-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases Lean-formalized proofs of abc conjecture and ERH](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI&\#x27;s public math repository now contains Lean-formalized proofs of the abc conjecture, the Extended Riemann Hypothesis, and Schanuel&\#x27;s conjecture, released as 12 generated papers on December 12, 2026. MIT and Waterloo researchers have published independent verification results confirming the core formalized proofs, though some extended conclusions and the full codebase remain unverified.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture relates additive and multiplicative properties of integers; a proof would resolve many number-theoretic problems. Lean is a proof assistant that checks formal proofs mechanically, so a Lean-formalized proof can be verified by computer rather than by human review alone.

**「Impact」** For mathematicians, the machine-checked formalization means the core claims can be checked by anyone with Lean, reducing reliance on human peer review; however, the preprint status and unverified extended conclusions mean the results are not yet a settled proof, so researchers should treat the extended conclusions as provisional.

**「Community discussion」** Commenters note that the OpenAI proof of the Extended Riemann Hypothesis appears independent of Levent Alpöge&\#x27;s earlier announcement, yielding two distinct proofs of the Riemann Hypothesis within three weeks. One commenter questions why Alpöge pre-announced without releasing results, while another reports the full Lean proof is about 100k lines of code \(27k for abc, 70k for transcendence\).

**Tags**: `#abc conjecture`, `#Lean formalization`, `#OpenAI`, `#number theory`, `#AI for mathematics`

---

<a id="item-tech-news-2"></a>
### [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

A GPU-based image-matching analysis by Casey Handmer found reused images across Alzheimer&\#x27;s research papers, matching every image region against every other region from the same researcher while allowing cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. The findings raise concerns about scientific integrity in Alzheimer&\#x27;s research.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** GPU-based image matching can detect reused figures by comparing every image region against every other region from the same researcher, while allowing for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. The method&\#x27;s key limitation is that repeated panels are common even in honest papers—a repeated panel appeared in 59% of random papers and 60% of image-retracted papers—so the detector must separate legitimate repeats such as zooms, shared controls, and channel splits from suspicious duplication.

**「Impact on research integrity screening」** The GPU-based screen estimates that 700–1,100 Alzheimer&\#x27;s papers contain altered or duplicated images, with 60–140 already retracted for image reasons, implying that roughly 80–95% of image-reason retractions remain undiscovered. For journals and funders, this makes routine image-matching screening a practical integrity check; Retraction Watch reports that Elsevier&\#x27;s Journal of Chemical Neuroanatomy has already retracted eight articles for image manipulation and overlap, with more expected.

**「Community Discussion」** A commenter identifying as an Alzheimer&\#x27;s researcher \(h-index 35\) argued that the common claim that falsified papers misled the field into the &\#x27;amyloid path&\#x27; is incorrect, calling amyloid&\#x27;s role one of the most replicated findings in medicine. Another commenter noted the method&\#x27;s limits: retracted papers lose their figure files and many NIH author manuscripts never had them, while a third asked why journals don&\#x27;t run such checks on every submission given the low cost.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://retractionwatch.com/category/by-subject/basic-life-sciences-retractions/neuroscience-retractions/">neuroscience retractions – Retraction Watch</a></li>

</ul>
</details>

**Tags**: `#scientific integrity`, `#image forensics`, `#Alzheimer&\#x27;s research`, `#GPU computing`, `#AI`

---

<a id="item-tech-news-3"></a>
### [AI-assisted extended Riemann hypothesis proof draws scrutiny over &\#x27;sorry&\#x27; placeholders](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

An AI-assisted formal verification effort targeting the extended Riemann hypothesis has been published on MIT&\#x27;s mathematics site, with the Lean-based proof containing &\#x27;sorry&\#x27; placeholders that mark unproven obligations and prevent it from being a complete proof. The work follows earlier Anthropic-led verification of the Riemann hypothesis and has drawn community debate over whether machine-generated proofs carry the same value as human proofs. Commenters note the proof is not yet validated across multiple verification kernels, which they consider necessary for high confidence.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**「Background」** The extended Riemann hypothesis is a major open problem in number theory. A Horizon digest from three weeks ago reported that the published Lean source for the AI-assisted formalization compiles without errors, with the five headline theorems depending only on three standard axioms and every module replayed through the Lean kernel. A Horizon digest from five hours ago reported that independent replays accepted all 2,008 compiled modules with zero errors.

**「Verification standard for AI-generated proofs」** Independent mathematicians and the Lean FRO and Mathlib Initiative certified the AI-assisted proof of the Riemann hypothesis on 21 November, stating that &quot;both the statement and the proof of the Riemann Hypothesis are correct.&quot; This certification provides a concrete precedent for validating machine-generated proofs, meaning the extended Riemann hypothesis work discussed here will need to pass similar formal verification across multiple kernels before it can be considered complete; the presence of &\#x27;sorry&\#x27; markers in the current proof indicates it has not yet met that standard.

**「Community Discussion」** Commenters disagree on the proof&\#x27;s validity: Incipient notes the proof contains five &\#x27;sorry&\#x27; placeholders, which are &\#x27;don&\#x27;t validate this&\#x27; marks that should not appear in a completed proof, while icyfox argues confidence is already high from the original research team and approaches certainty once the proof passes verification across multiple kernels. verandaguy questions whether machine-generated proofs of long-unproven theorems retain the pedagogical value of human proofs, which traditionally taught the problem, the state of the art, and new mechanisms.

<details><summary>References</summary>
<ul>
<li>RH Lean proof: verification files</li>
<li>Lean Kernels Accept All 2,008 Modules of OpenAI Riemann Proof | AI Weekly</li>
<li>The AI Riemann hypothesis proof is true, independent mathematicians confirm | Scientific American</li>
<li>Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#formal verification`, `#Lean`, `#Riemann hypothesis`, `#automated theorem proving`

---

<a id="item-tech-news-4"></a>
### [MediaTek mt\_wifi driver flaws allow WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Researcher Mohammed al-Ramadany disclosed multiple vulnerabilities in MediaTek&\#x27;s mt\_wifi driver, tested on the GL.iNet GL-MT6000 router, that allow an attacker to join WPA2 or WPA3 networks without a password, recover WPA3 session keys, or trigger a pre-authentication reboot. The firmware versions he checked did not include fixes, so affected routers remain exposed. MediaTek Wi-Fi chips are widely used in consumer routers, making the driver a broad attack surface.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** MediaTek&\#x27;s proprietary mt\_wifi driver handles Wi-Fi authentication, the 4-way handshake, SAE, and WPS inside the kernel, rather than relying on the userspace hostapd daemon used by many other drivers \(tool-1-2\). WPA2 and WPA3 are the standard Wi-Fi security protocols that protect wireless networks, with WPA3 introducing SAE as a more secure key exchange \(tool-1-1\). This in-kernel design is what makes the disclosed flaws—authentication bypass, SAE key recovery, and pre-auth denial of service—particularly serious for the many routers using MediaTek chips.

**「Impact」** On the GL.iNet GL-MT6000 \(Flint 2\) running the current stable firmware 4.11.4 with mt\_wifi 7.6.7.1, a nearby attacker can join a WPA2 or WPA3 network without knowing the password and obtain a DHCP lease, even with WPS disabled. Because the same closed-source MediaTek driver is used in routers from ASUS, TP-Link, Xiaomi, and Cudy, users of those devices should check for firmware updates and not rely on Wi-Fi password authentication alone until a fix is available.

**「Community discussion」** Commenters noted that WPS-related bypasses have historically worked even when WPS is disabled, citing a similar vulnerability from about 15 years ago, and compared the MediaTek issue to a Broadcom home-router flaw that allowed unauthenticated wireless code execution. One user reported that their GL.iNet MT-6000 had SSH exposed to the Internet by default, suggesting the device&\#x27;s default configuration may compound the risk.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access">Wi - Fi Protected Access - Wikipedia</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://shattered.io/mediatek-mt-wifi-eight-flaws-wpa2-wpa3-password-bypass-routers-dec-13/">MediaTek Wi-Fi Flaws: 8 Bugs Bypass WPA2, WPA3 Passwords</a></li>

</ul>
</details>

**Tags**: `#security`, `#MediaTek`, `#Wi-Fi`, `#WPA2/WPA3`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [Home Assistant 2026.12.2 patches critical security flaw](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 2026.12.2, announced December 11, 2026, is a critical security update that addresses a vulnerability in the home automation platform. Community discussion links the issue to an unpatched critical bug in the orjson library, which Trail of Bits reported on December 10, 2026. Users should upgrade to 2026.12.2 to apply the fix.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant uses the orjson library for JSON serialization, and a critical vulnerability in that library prompted the emergency 2026.12.2 release, which replaces orjson with a patched version. The Home Assistant team issued the update immediately after the vulnerability was disclosed, and users are urged to upgrade to 2026.12.2 to mitigate the risk.

**「Upgrade required to close five orjson CVEs」** Home Assistant users running versions up to 2026.12.2 are exposed to five orjson CVEs \(CVE-2026-111182, CVE-2026-111186, CVE-2026-111189, CVE-2026-120505, CVE-2026-120506\) that can allow arbitrary code execution when serializing untrusted data; the 2026.12.2 update addresses this, but users upgrading from 2026.9 with an external config directory should back up device names, as one reported losing all device names after the upgrade.

**「Community Discussion」** One user reported losing all device names after upgrading from 2026.9 with a Docker setup and an external config directory, noting their configuration may not have matched the migration scenarios in the November 3 naming announcement. Another commenter said they upgraded and considered themselves &quot;mostly protected&quot; because they only access Home Assistant via WireGuard.

<details><summary>References</summary>
<ul>
<li>Critical security update in Home Assistant 2026.12.2 - Home Assistant</li>
<li>Update Home Assistant Core to address orjson vulnerabilities | Home Assistant Alerts</li>
<li>Critical security update in Home Assistant 2026.12.2 - Home Assistant</li>
<li>Pinned orjson 3.13.0 is affected by five CVEs, as is every upstream release since 3.10.6 · Issue #197750 · home-assistant/core · GitHub</li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#open-source`, `#orjson`, `#vulnerability`

---

<a id="item-tech-news-6"></a>
### [SECOM Trust Systems fixes predictable certificate serial numbers; 143k remain valid](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Japanese CA SECOM Trust Systems has replaced the random number generator used to create certificate serial numbers after Mozilla reported that the generator seeded from startup time made serial numbers predictable and reproducible. The fix, applied on November 5, 2026, affects certificates issued after that date, but 143,179 of the 1.01 million affected certificates remained valid as of November 30, 2026. Mozilla disclosed the issue in Bugzilla on October 30, 2026, after a third-party researcher found the flaw.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** Certificate serial numbers are unique identifiers that certificate authorities embed in each issued certificate, and relying parties such as browsers use them to distinguish certificates and detect collisions. Security standards require these numbers to be unpredictable, because a predictable serial number can let an attacker reproduce a certificate or forge a matching one. In this incident, SECOM Trust Systems seeded its random number generator with the system startup time, making the generated serial numbers reproducible rather than random.

**「Affected SECOM certificates face revocation by December 19, 2026」** Holders of affected SECOM-issued TLS and S/MIME certificates must replace them before December 19, 2026, when the certificates are scheduled to be revoked; 143,179 affected certificates were still valid as of November 30. Mozilla&\#x27;s assessment notes that the predictable serial numbers do not create a known practical path to the attack the requirement addresses, but the certificates are still being revoked as a precaution.

<details><summary>References</summary>
<ul>
<li>2096366 - SECOM: Predictable subscriber certificate serial numbers due to time-dependent seeding of SHA1PRNG</li>
<li>2104473 - SECOM: Delayed revocation of TLS and S/MIME subscriber certificates with predictable serial numbers Bug #2096366</li>
<li>SECOM Certificates to Be Revoked by December 19, 2026: Affected CAs and Steps - SmartScope</li>

</ul>
</details>

**Tags**: `#security`, `#certificate authority`, `#PKI`, `#vulnerability`, `#Mozilla`

---

## World News

<a id="item-world-news-1"></a>
### [Deadly blast at Serbian explosives factory kills 11, injures 1,700](https://www.theguardian.com/world/live/2026/dec/13/serbia-aftermath-deadly-blast-explosive-factory-prva-iskra-baric-belgrade-latest-updates) ⭐️ 8.0/10

A blast at the Prva Iskra-Namenska Proizvodnja explosives factory in Barič, near Belgrade, killed at least 11 people and injured more than 1,700, Serbian officials said. The explosion, which occurred early on Saturday, damaged thousands of homes and prompted evacuations. Acting Defense Minister Bratislav Gašić said he had not ruled out sabotage, while Acting President Aleksandar Čupić convened a national security council meeting.

rss · The Guardian World · Dec 13, 09:33

**「Background」** The factory, established in 1938, has been hit before: an explosion in 2006 levelled a production unit, killing three workers and injuring three others, and it was heavily damaged during the 1999 NATO bombing campaign against Yugoslavia. The blast comes amid a political transition, with the Student List having won October&\#x27;s parliamentary elections but not yet formed a government.

**「Impact」** Hospitals in Belgrade have been treating the injured, with staff called in on their days off, and authorities have appealed for blood donations. The government has declared three days of national mourning, and shelters have been set up at the Belgrade fairgrounds for those displaced.

**Tags**: `#Serbia`, `#industrial disaster`, `#explosion`, `#defense industry`, `#national security`

---

<a id="item-world-news-2"></a>
### [Chinese car brands overtake Japanese in Europe as US moves to ban](https://www.bbc.com/zhongwen/articles/cvn0d7n64djwo/trad?at_medium=RSS&amp;at_campaign=rss) ⭐️ 8.0/10

Chinese car brands overtook Japanese brands in European market share for the first time in a full quarter, according to Dataforce: in Q3 2026 Chinese registrations roughly doubled year-on-year to a 12.7% share, versus 11.9% for Japanese brands, up from about 1% five years earlier. On December 9, the US House of Representatives passed the Connected Vehicles Safety Act of 2026, which would ban import, sale, and production of vehicles from China, Russia, Iran, and North Korea until at least 2042; the bill still needs Senate approval and the president&\#x27;s signature. In China, Japanese brands&\#x27; retail share fell to 9.2% in November, and Mobility Global data shows Chinese automakers outsold Japanese brands in 39 of 93 comparable markets in the first nine months of 2026.

rss · BBC 中文 · Dec 13, 05:02

**「From Japan&\#x27;s 1980s to today」** The current shift echoes Japan&\#x27;s experience in the 1980s, when Tokyo accepted voluntary export limits of about 1.68 million cars per year to the US in 1981 and Japanese automakers responded by building plants in America, starting with Honda in Ohio in 1982 and Toyota&\#x27;s Kentucky plant in 1988. In Europe, the EU imposed countervailing duties of up to 35.3% on Chinese electric vehicles in October 2024, and on December 7, 2026, China and the EU confirmed a framework to replace those duties with a minimum import price mechanism.

**「What the shift means for key markets」** The reversal is driven by China&\#x27;s complete battery, electric-drive, and smart-cockpit supply chain, while Japanese automakers remain reliant on combustion and conventional hybrid vehicles, with pure electric vehicles accounting for under 3% of Japan&\#x27;s domestic sales in 2025. In Thailand, Japanese brands&\#x27; share fell 8 percentage points to 56% in a year while Chinese brands rose 11 points to 32%, and Chinese brands now hold over 70% of Thailand&\#x27;s electric vehicle market. The US bill&\#x27;s threshold would also apply to any automaker with more than 20% Chinese ownership, tightening to 15% from 2030, potentially affecting German brands with near-20% Chinese stakes, though Chinese brands currently hold under 1% of the US market.

**Tags**: `#China`, `#Japan`, `#automotive industry`, `#trade policy`, `#electric vehicles`

---

<a id="item-world-news-3"></a>
### [Trump says Putin agreed to holiday ceasefires; Zelensky backs proposal](https://www.dw.com/zh/%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%99%AE%E4%BA%AC%E5%90%8C%E6%84%8F%E8%8A%82%E6%97%A5%E5%81%9C%E7%81%AB%E3%80%80%E6%B3%BD%E8%BF%9E%E6%96%AF%E5%9F%BA%E8%A1%A8%E7%A4%BA%E6%94%AF%E6%8C%81/a-80207832?maca=chi-rss-chi-all-1127-rdf) ⭐️ 8.0/10

US President Donald Trump said on Friday \(Dec 11\) that Russian President Vladimir Putin agreed in a phone call to two holiday ceasefires in Ukraine — Dec 31 to Jan 2 for New Year and Jan 6 to 8 for Orthodox Christmas — with a Dec 24-26 pause also under consideration. Ukrainian President Volodymyr Zelensky said Ukraine supports the proposal, which Trump said also confirms a prisoner exchange of 3,404 POWs, half from each side, under arrangements reached in Abu Dhabi talks. The ceasefires have not been verified as implemented, and the announcement came from Trump; he did not mention Zelensky in his statement.

rss · 德国之声中文 · Dec 12, 11:25

**「Background」** The proposed holiday ceasefires follow a brief local truce in the Russian-occupied city of Oleshky in late October, reportedly facilitated with the help of US First Lady Melania Trump, which was described as the most significant pause since Russia&\#x27;s full-scale invasion began in 2022. The prisoner exchange plan for 3,404 POWs stems from earlier negotiations in Abu Dhabi, where the two sides had already reached an agreement on the swap.

**「Concrete consequences」** If implemented, the two ceasefires would pause fighting during the New Year and Orthodox Christmas periods, and 3,404 prisoners of war would return home, half from each side, under the exchange framework agreed in Abu Dhabi. The proposal follows a several-day local ceasefire in the Russian-occupied city of Oleshky in late October, reportedly facilitated by US First Lady Melania Trump, which was the most significant pause since the full-scale invasion began in 2022. Neither the ceasefires nor the exchange has been independently verified.

**Tags**: `#Russia-Ukraine war`, `#ceasefire`, `#diplomacy`, `#prisoner exchange`, `#Trump-Putin`

---

<a id="item-world-news-4"></a>
### [US imposes global export license requirements on quantum and semiconductor items](https://www.rfi.fr/cn/%E5%9B%BD%E9%99%85/20261212-%E7%BE%8E%E5%B0%86%E5%AF%B9%E7%89%B9%E5%AE%9A%E9%87%8F%E5%AD%90%E5%8F%8A%E5%8D%8A%E5%AF%BC%E4%BD%93%E5%95%86%E5%93%81-%E8%BD%AF%E4%BB%B6%E5%92%8C%E6%8A%80%E6%9C%AF%E5%AE%9E%E6%96%BD%E5%87%BA%E5%8F%A3%E8%AE%B8%E5%8F%AF%E8%A6%81%E6%B1%82) ⭐️ 8.0/10

The U.S. government is imposing global export license requirements on specific critical quantum and semiconductor goods, software, and technology, according to a Federal Register notice disclosed Friday. The Trump administration said the move reflects growing concern that these technologies could threaten the security of commonly used encryption.

rss · 法广中文 · Dec 12, 12:30

**「Background」** The new licensing requirement follows a series of U.S. export-control actions on advanced semiconductors; on November 19, 2026, the Bureau of Industry and Security issued an interim final rule addressing remote access to advanced semiconductors, extending license requirements to Indonesia, Malaysia, Singapore, Thailand, and Brazil.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Federal Register :: Addressing Remote Access to Advanced ...</a></li>

</ul>
</details>

**Tags**: `#United States`, `#export controls`, `#quantum technology`, `#semiconductors`, `#technology policy`

---

<a id="item-world-news-5"></a>
### [Belgium&\#x27;s PM Bart De Wever resigns after coalition fails on budget](https://www.bbc.co.uk/news/articles/c9772g3v4ng6o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Belgium&\#x27;s Prime Minister Bart De Wever resigned on 12 December 2026 after his five-party coalition failed to agree on budget cuts, and King Philippe accepted the resignation, leaving the government in caretaker mode. De Wever said the failure to find €10bn \(£8.34bn\) in savings was a &quot;particularly profound&quot; disappointment and warned that Belgium&\#x27;s public debt spiral had become &quot;untenable&quot;. The socialist Vooruit party refused to endorse the cuts, preferring higher taxes on the rich and smaller reductions to pensions and health. The collapse could lead to a new coalition or fresh parliamentary elections.

rss · BBC World · Dec 12, 19:03

**「Coalition and budget context」** De Wever, leader of the New Flemish Alliance \(NVA\), became prime minister in February 2025 after the NVA emerged as Belgium&\#x27;s largest party in the 2024 federal election and he formed a five-party coalition. The king had already refused an earlier resignation in November 2026, giving De Wever more time to negotiate. Belgium previously went 541 days without an elected government in 2010-11, a peacetime record, and De Wever&\#x27;s own coalition talks then failed.

**Tags**: `#Belgium`, `#government collapse`, `#budget crisis`, `#coalition politics`, `#European politics`

---

<a id="item-world-news-6"></a>
### [One killed in neo-Nazi attack on Milwaukee mosque](https://www.bbc.co.uk/news/articles/cq4gnd3v81dro?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

A 19-year-old gunman wearing body armor with a swastika shot and killed a volunteer security guard and wounded another person at the Islamic Dawah Center in Milwaukee, Wisconsin, on Friday afternoon, before being shot dead by an armed bystander, police said. The gunman, identified by law enforcement officials as Kaiden Fitterer, livestreamed the attack and had posted neo-Nazi rants on Telegram, according to officials. Milwaukee Police Chief Jeffrey Norman called it a &\#x27;targeted attack on the Muslim community.&\#x27; The victim was identified as David Alston, 21, a volunteer security guard, by CBS citing a relative.

rss · BBC World · Dec 12, 14:21

**「Background」** In May 2026, a separate attack on a San Diego mosque was reported by the BBC.

**「Impact」** In response, the Council on American-Islamic Relations called on Islamic institutions nationwide to step up security, and police in New York and Los Angeles increased patrols around mosques and other sensitive locations, according to officials. New York Mayor Zohran Mamdani said local police had stepped up patrols &\#x27;as a precaution,&\#x27; and the Los Angeles County Sheriff&\#x27;s Office said they were increasing patrols at places of worship &\#x27;out of an abundance of caution.&\#x27;

**Tags**: `#United States`, `#hate crime`, `#Islamophobia`, `#domestic terrorism`, `#Wisconsin`

---

## China Domestic News

<a id="item-china-news-1"></a>
### [Central Economic Work Conference sets 2027 employment, capital market priorities](https://www.chinanews.com.cn/gn/2026/12-13/10747814.shtml) ⭐️ 8.0/10

The Central Economic Work Conference set the policy direction for 2027, placing the strategy of expanding domestic demand and the employment priority strategy in a prominent position and, for the first time, including &\#x27;improving the capital market stabilization mechanism&\#x27; in its deployment under the &\#x27;coordinating development and security&\#x27; framework. The conference also called for monitoring and responding to artificial intelligence&\#x27;s impact on employment and for raising the share of labor remuneration and residents&\#x27; income. The decisions were reported by China News Service on December 13, 2026.

rss · 中新网国内 · Dec 13, 07:15

**「Background」** The report notes that the capital market stabilization mechanism was included in the Central Economic Work Conference&\#x27;s annual deployment for the first time, a change from previous years. The conference&\#x27;s employment priority strategy was presented as a complement to the domestic demand expansion strategy, with experts describing a positive cycle between the two.

**「Impact」** According to experts quoted in the report, the employment measures will expand job opportunities for ordinary workers and job seekers, particularly through support for small and medium-sized enterprises, the service industry, and entrepreneurship. The capital market stabilization mechanism is expected to enhance market stability through four planned policy directions: optimizing Central Huijin&\#x27;s quasi-stabilization fund, improving long-term funds entering the market, deepening issuance reform and delisting, and cracking down on financial fraud and market manipulation. These measures are part of the 2027 economic work plan.

**Tags**: `#中央经济工作会议`, `#就业政策`, `#资本市场`, `#中国经济`, `#2027年`

---

## Science and Health News

<a id="item-science-news-1"></a>
### [Beam&\#x27;s base-editing therapy risto-cel eliminates sickle cell pain episodes](https://www.statnews.com/2026/12/12/beam-therapeutics-crispr-therapy-sickle-cell-disease/?utm_campaign=rss) ⭐️ 7.0/10

At the American Society of Hematology annual meeting, Beam Therapeutics presented results from its BEACON trial showing that the one-time base-editing therapy risto-cel eliminated episodes of severe pain in people with sickle cell disease. The results are from a conference presentation, not a peer-reviewed publication, and the article did not report the trial&\#x27;s sample size or effect size. Beam expects to submit risto-cel to the U.S. Food and Drug Administration as early as the end of December; if approved, it would be the third gene therapy for sickle cell disease, after Vertex&\#x27;s Casgevy and Genetix Biotherapeutics&\#x27; Lyfgenia.

rss · STAT News · Dec 12, 15:00

**「Background」** Two gene therapies for sickle cell disease are already approved: Casgevy, a CRISPR-Cas9 therapy cleared by the FDA in 2023, and Lyfgenia. Risto-cel differs by using base editing, which changes a single DNA letter instead of cutting both strands, an approach designed to be more precise and less damaging to cells.

**「Regulatory and clinical impact」** Beam Therapeutics plans to submit risto-cel to the FDA as early as the end of December 2026; if approved, it would be the third gene therapy for sickle cell disease, after Casgevy and Lyfgenia. The BEACON phase 1–2 open-label trial enrolled 31 patients ages 12–35 with at least four severe vaso-occlusive episodes in the two years before treatment; updated interim results presented at the ASH annual meeting reported elimination of severe pain episodes. Because the study is single-group and not randomized, the durability of this effect and its comparative advantage over existing therapies remain uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://hemeoncbuddy.org/trials/beacon-risto-cel-in-scd/">BEACON (RISTO-CEL IN SCD) trial summary | HemeOncBuddy</a></li>
<li><a href="https://ashpublications.org/blood/article/148/Supplement+1/335/578972/Efficacy-safety-and-patient-reported-outcomes-of">Efficacy, safety, and patient-reported outcomes of risto-cel ...</a></li>
<li><a href="https://www.morningstar.com/news/globe-newswire/9894667/beam-therapeutics-reports-updated-data-from-beacon-phase-12-trial-of-risto-cel-in-sickle-cell-disease-in-an-oral-presentation-and-press-program-at-american-society-of-hematology-ash-annual-meeting">Beam Therapeutics Reports Updated Data from BEACON Phase 1/2 ...</a></li>

</ul>
</details>

**Tags**: `#sickle cell disease`, `#CRISPR gene editing`, `#Beam Therapeutics`, `#hematology`, `#clinical trial`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** The author argues that speed and memory usage are brute facts about a program, but whether it has bugs is not—it&\#x27;s a fact about the relationship between the program and the humans who use and maintain it.

**「Solution」** He illustrates this with categories. A &quot;bug feature&quot; is something built carefully that users report as a bug: his &quot;smart&quot; onboarding flow hid settings users couldn&\#x27;t interact with, and users hated it, so the team reverted the change—&quot;fixing&quot; the &quot;bug.&quot; Absence of a feature can also be a bug, since users don&\#x27;t care whether you failed or never got around to it; in this sense all software starts out buggy. Professional software like Linux has &quot;you&\#x27;re holding it wrong&quot; bugs, where only skilled users get to decide. Even &quot;obvious&quot; bugs \(crashes, 500 errors\) are obvious because everyone agrees they&\#x27;re bugs, not the other way around. Which humans count shifts with scale: the developer decides for small projects, users for bigger ones, and owners/managers for large companies—where free users&\#x27; opinions may lose to a Giant Enterprise Contract. Getting this wrong dooms your software to be buggier.

**「Takeaway」** Bug-free code is conceptually impossible, he concludes, because it would require developers, bosses, and users to perfectly agree on what the program ought to be—an irreducible human problem, not a program one. Minimizing obvious bugs is still worthwhile, but bugs will never go away.

**Tags**: `#software bugs`, `#social construction`, `#software engineering`, `#user expectations`, `#bug triage`

---

## Financial News

<a id="item-finance-news-1"></a>
### [G7 Central Banks Poised for Coordinated Rate Hikes](https://wallstreetcn.com/articles/3787974) ⭐️ 9.0/10

Markets expect the European Central Bank and Bank of England to raise rates on Thursday, with the Bank of Japan following on Friday, as G7 central banks coordinate tighter policy to fight inflation. The Bank of Japan is seen lifting its rate by 25 basis points to 1.5%.

rss · 华尔街见闻 · Dec 13, 03:02

**「Background」** The coordinated tightening follows rate hikes by the Federal Reserve and Bank of Canada, and was triggered by energy price spikes after the Middle East conflict erupted in late February.

**「Impact」** Investors face a higher-for-longer rate environment into 2027, with the Fed signaling at least two more hikes next year, affecting global fixed income and equity markets.

**Tags**: `#货币政策`, `#央行利率决议`, `#通胀`, `#全球市场`, `#加息周期`

---

<a id="item-finance-news-2"></a>
### [China sets 2027 economic agenda around six priorities, led by domestic demand](https://www.chinanews.com.cn/cj/2026/12-13/10747715.shtml) ⭐️ 9.0/10

China&\#x27;s Central Economic Work Conference, held December 9-10 in Beijing, set the 2027 policy agenda around six priorities, led by expanding domestic demand, which contributed 74.8% of economic growth in the first three quarters of 2026.

rss · 中新网财经 · Dec 13, 04:53

**「Background」** The conference also called for accelerating &\#x27;six networks&\#x27; construction—water, power grid, computing, communications, urban pipelines, and logistics—with investment estimated at about 26 trillion yuan over the 15th Five-Year Plan period \(2026-2030\).

**「Impact」** Households may see effects through new employment measures, while businesses in construction, infrastructure, and technology sectors could benefit from the &\#x27;six networks&\#x27; investment push.

**Tags**: `#central economic work conference`, `#economic policy`, `#domestic demand`, `#new quality productive forces`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [Kingdom Holding to Buy Riyad Bank Stake for $3.8 Billion](https://www.bloomberg.com/news/articles/2026-12-13/kingdom-holding-in-pact-to-buy-riyad-bank-stake-from-wealth-fund) ⭐️ 8.0/10

Kingdom Holding, the investment firm controlled by Saudi Prince Alwaleed Bin Talal, agreed to buy a stake in Riyad Bank from Saudi Arabia&\#x27;s Public Investment Fund for 14.3 billion riyals \($3.8 billion\).

rss · Bloomberg Markets · Dec 13, 06:38

**「Background」** The Public Investment Fund \(PIF\), Saudi Arabia&\#x27;s sovereign wealth fund, would see its stake in Riyad Bank fall to 4.7% if the proposed sale of a 17% stake to Kingdom Holding is completed.

**「Impact」** Kingdom Holding is considering selling some overseas investments to help fund the purchase, which would shift its portfolio toward Saudi banking and give the Public Investment Fund cash from a domestic holding.

<details><summary>References</summary>
<ul>
<li>Arab News | Kingdom Holding explores $3.81bn purchase of Riyad Bank stake from PIF</li>
<li>Kingdom Holding seeks $3.8 billion Riyad Bank stake from Saudi wealth fund By Investing.com</li>
<li><a href="https://saudistandard.com/2026/12/13/kingdom-holding-eyes-14-28b-sar-riyad-bank-stake/">Kingdom Holding Eyes 14.28B SAR Riyad Bank Stake - The Saudi ...</a></li>
<li><a href="https://thearabianpost.com/kingdom-holding-weighs-3-8bn-riyad-bank-share-purchase/">Kingdom Holding weighs $3.8bn Riyad Bank share purchase</a></li>

</ul>
</details>

**Tags**: `#Saudi Arabia`, `#banking`, `#acquisition`, `#sovereign wealth fund`, `#Kingdom Holding`

---

<a id="item-finance-news-4"></a>
### [Australian Auction Market Sees Fifth Week of Unsold Homes](https://www.bloomberg.com/news/articles/2026-12-13/most-australian-homes-go-unsold-at-auction-for-fifth-week-in-row) ⭐️ 8.0/10

Most Australian homes put up for auction went unsold for a fifth consecutive week, according to Bloomberg, as the country&\#x27;s housing market heads toward its deepest downturn in at least 40 years.

rss · Bloomberg Markets · Dec 13, 01:30

**「Background」** The market has been weakening for months, with interest rates at an 18-year high and Sydney&\#x27;s median house price nearly 12% below its peak; auction clearance rates have also been below year-earlier levels for about 40 consecutive weeks.

**「Impact」** The downturn affects homeowners and prospective sellers through falling prices and difficulty selling, while renters may face rising rents as some owners shift to rentals.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/australia-news/2026/dec/01/australia-housing-downturn-largest-and-fastest-price-fall-buyers-flee-market-interest-rates">Australia records ‘largest and fastest’ fall in house prices in 40 years ...</a></li>
<li><a href="https://www.macrobusiness.com.au/2026/11/australias-housing-downturn-worsens/">Australia &#x27;s housing downturn worsens - MacroBusiness</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-08/2026-australia-housing-market-wrap-mortgage-rental-pain/107442332">Mortgage pain, rent rises and falling prices define 2026 ...</a></li>

</ul>
</details>

**Tags**: `#Australian housing market`, `#auction clearance`, `#housing downturn`, `#real estate`, `#economic indicators`

---

<a id="item-finance-news-5"></a>
### [FT: Kremlin-backed scheme used Tether to launder $10bn](https://www.ft.com/content/524aa3d7-77c6-4ad4-b5ca-db953a6f5328?syn-25a6b1a6=1) ⭐️ 8.0/10

The Financial Times reported that a Kremlin-backed fintech scheme, known as A7, used the stablecoin Tether \(USDT\) to launder $10bn and help Russian businesses pay for imports despite Western sanctions.

rss · Financial Times · Dec 13, 05:00

**「Background」** A7, a Moscow-based payments firm, bought Tether&\#x27;s USDT, a dollar-pegged stablecoin, from sellers in Russia and Hong Kong to help Russian businesses pay for imports, bypassing Western sanctions; according to the FT, it moved over $10bn, faster than any other sanctions evasion scheme investigators had seen.

**「Impact」** Crypto exchanges and stablecoin issuers face heightened sanctions-enforcement and compliance pressure, as regulators have already targeted stablecoin use for Russian sanctions evasion.

<details><summary>References</summary>
<ul>
<li>Kremlin-backed payments firm A7 moved over $10bn of Tether&#x27;s USDT to help Russian firms get around sanctions, reports FT | Dealroom.co</li>
<li>Kremlin-backed fintech A7 moved more than $10bn in Tether - Traders Union</li>
<li><a href="https://www.coindesk.com/business/2026/02/23/elliptic-flags-russia-linked-crypto-platforms-ongoing-sanctions-evasion">Elliptic flags Russia -linked crypto exchanges over sanctions exposure...</a></li>
<li><a href="https://www.elliptic.co/insights/ofac-targets-use-of-stablecoins-for-russian-sanctions-evasion/">OFAC targets use of stablecoins for Russian sanctions evasion</a></li>

</ul>
</details>

**Tags**: `#sanctions evasion`, `#Tether`, `#Russia`, `#money laundering`, `#stablecoins`

---

## Culture, Society and Sports

<a id="item-culture-news-1"></a>
### [Beau Greaves stuns James Wade to become second woman at PDC worlds](https://www.theguardian.com/sport/2026/dec/12/pdc-darts-world-championship-jack-drayton-cameron-menzies-james-wade-beau-graves) ⭐️ 9.0/10

On 12 December 2026, Beau Greaves, 22, beat James Wade 3-0 at Alexandra Palace to become the second woman to win a match at the PDC World Darts Championship. Greaves won nine legs to Wade&\#x27;s three, hit all six of the contest&\#x27;s 180s, and finished with an average more than 10 points above her opponent. The result follows Fallon Sherrock&\#x27;s history-making run to the third round seven years earlier.

rss · The Guardian Sport · Dec 12, 22:21

**「Background」** Fallon Sherrock was the first woman to win a PDC World Championship match, reaching the third round seven years before Greaves&\#x27; victory.

**Tags**: `#darts`, `#PDC World Championship`, `#Beau Greaves`, `#women in darts`, `#James Wade`

---

<a id="item-culture-news-2"></a>
### [Mao Shimada wins Grand Prix Final with quad toe loop](https://www.theguardian.com/sport/2026/dec/12/mao-shimada-grand-prix-final-japan-podium-sweep) ⭐️ 8.0/10

Teenager Mao Shimada won the women&\#x27;s Grand Prix Final on Saturday, landing a clean quadruple toe loop and seven triple jumps in the free skate. The 18-year-old scored 162.31 points in the free skate and 247.42 total, the highest ever recorded by a Japanese woman at the event. Shimada led a Japanese sweep of the podium, with Nakai taking silver and Chiba bronze. In the pairs event, Hase and Volodin won their third Grand Prix Final title.

rss · The Guardian Sport · Dec 12, 15:05

**「Background」** Shimada had won the Junior Grand Prix Final three consecutive years, becoming the first Japanese woman to take that title in 13 years when she first won it.

**「Impact」** Shimada&\#x27;s record total of 247.42 is the highest by a Japanese woman at the Grand Prix Final, and the podium sweep places three Japanese skaters on the women&\#x27;s podium, reflecting the country&\#x27;s current depth in the discipline.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mao_Shimada">Mao Shimada - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#figure skating`, `#Mao Shimada`, `#Grand Prix Final`, `#quad toe loop`, `#Japan sweep`

---

<a id="item-culture-news-3"></a>
### [Aston Martin F1 staff quit over Israeli military drone deal](https://www.theguardian.com/sport/2026/dec/13/aston-martin-f1-staff-quit-israeli-military-drone-maker-ondas) ⭐️ 7.0/10

A number of Aston Martin Formula One staff have left the team after being asked to promote Ondas, a technology company with a multimillion-dollar contract to build drones for the Israeli Ministry of Defence. The partnership was announced before the Las Vegas Grand Prix last month, and Ondas branding appeared on the cars of Fernando Alonso and Lance Stroll for the final races of the season in Las Vegas, Qatar and Abu Dhabi. The company&\#x27;s logo will also be on the drivers&\#x27; race suits for the next three seasons.

rss · The Guardian Sport · Dec 13, 08:00

**「Context」** Ondas, a technology company with a multimillion-dollar contract to build drones for the Israeli Ministry of Defence, announced a three-and-a-half-year marketing partnership with Aston Martin before the Las Vegas Grand Prix in November 2026. The team described the deal as an &\#x27;engineering and technology exchange&\#x27;.

**「Impact」** The resignations are a direct consequence of the team&\#x27;s instruction that staff promote Ondas, a company whose drones are used by the Israeli military, and they leave Aston Martin to manage the multi-season partnership with a reduced workforce.

**Tags**: `#Formula One`, `#Aston Martin`, `#sponsorship ethics`, `#Israeli military drones`, `#Ondas`

---

<a id="item-culture-news-4"></a>
### [Joshua beats Fury on points, dedicates win to late friends](https://www.theguardian.com/sport/2026/dec/13/anthony-joshua-honours-late-friends-victory-over-tyson-fury-boxing) ⭐️ 7.0/10

Anthony Joshua beat Tyson Fury on points in a 12-round decision at Principality Stadium in Cardiff on 12 December 2026, before a crowd of 74,075 that booed much of the bout. Joshua dedicated the win to Sina Ghami and Latif Ayodele, his close friends and camp members who died in a car crash in Nigeria in late December 2025. The fight was described as tedious, with Joshua controlling the pace and reducing Fury to grappling and holding.

rss · The Guardian Sport · Dec 13, 08:00

**「Context」** Joshua had waited years to face Fury. In late December 2025, Joshua was injured in a car crash in Nigeria that killed Ghami and Ayodele, who had been key members of his camp.

**「Stakes」** The points win gives Joshua the option to leave boxing on his own terms, as Lennox Lewis did, and leaves Fury with a defeat in a long-awaited grudge match.

**Tags**: `#Boxing`, `#Anthony Joshua`, `#Tyson Fury`, `#Heavyweight division`, `#Grief and dedication`

---
{% endraw %}
