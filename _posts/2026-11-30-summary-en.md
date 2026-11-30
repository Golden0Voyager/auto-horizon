---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [MiniMax model clones closed-source decompiler, prompting software protection rethink](#item-tech-news-1) ⭐️ 9.0/10
2. [Ant Group open-sources 6B-parameter visual design model Ming-Image-0.2-Design](#item-tech-news-2) ⭐️ 8.0/10
3. [Nearly 2B credentials exposed in publicly accessible database](#item-tech-news-3) ⭐️ 7.0/10
4. [TrojanMaxxing: weight-space programming backdoors vision-language models](#item-tech-news-4) ⭐️ 7.0/10
5. [Borland&\#x27;s DOS compilers, rebuilt from their own binaries](#item-tech-news-5) ⭐️ 7.0/10
6. [UT Dallas Team Develops Encrypted DNA Storage in Living Human Cells](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [UK plans to require streaming users to pay BBC license fee](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [MiniMax model clones closed-source decompiler, prompting software protection rethink](https://mp.weixin.qq.com/s/qUleB85D-VEQx4RO_Wfjsw) ⭐️ 9.0/10

MiniMax&\#x27;s internal model autonomously orchestrated 2,000 sub-agent sessions and generated about 2 million lines of Rust code to replicate most functionality of an unnamed closed-source binary decompiler, achieving binary-level interface compatibility with the original&\#x27;s core shared library. On 100 virtualized and obfuscated test samples, single-attempt autonomous restoration succeeded 70% of the time, rising to 94% after eight samples with validator feedback, with over 90% restoration for VMProtect 3.x and Themida-protected groups. MiniMax says the evaluation used an internal version, the generated code is only experimental validation of core modules, and it remains far from a commercial product independent of the original host. The company warns the software industry needs new protection techniques and is considering limiting or removing end-to-end software cloning capability in official releases.

telegram · zaihuapd · Nov 29, 05:11

**「Background」** Binary decompilers convert compiled machine code back into a high-level representation, while virtualization-based protectors such as VMProtect and Themida obscure control flow to resist static analysis. MiniMax&\#x27;s evaluation tested whether an internal model could reproduce a leading closed-source decompiler&\#x27;s core shared library with binary-level interface compatibility, a capability that would undermine such protections.

**「Impact」** For software vendors relying on obfuscation and virtualization, the result suggests current protections such as VMProtect 3.x and Themida may no longer be sufficient against AI-driven reverse engineering, and MiniMax is considering restricting or removing end-to-end software cloning in its release version. Developers should treat the reported rates as an internal, unverified benchmark rather than a shipped capability.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cocoloop.cn/en/2026/11/minimax-binary-clone-rust/">MiniMax Model Writes 2M Lines of Rust to Clone a Decompiler</a></li>
<li><a href="https://todayforai.com/en/items/art-2516ad72-e6a">MiniMax Model Rewrites 2M Lines of Rust to Clone Closed ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#reverse engineering`, `#software security`, `#binary decompilation`, `#MiniMax`

---

<a id="item-tech-news-2"></a>
### [Ant Group open-sources 6B-parameter visual design model Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 8.0/10

Ant Group&\#x27;s inclusionAI has open-sourced Ming-Image-0.2-Design, a 6-billion-parameter visual design model under the MIT license. The release improves complex composition, lighting, and text rendering, and targets e-commerce main images, UI design drafts, and spatial renderings. In Artificial Analysis&\#x27;s preliminary text-to-image leaderboard evaluation, it scored 1095 Elo, ranking first among open-weight models. A companion layered model, which can split character images into independent layers, is scheduled for open-sourcing next week.

telegram · zaihuapd · Nov 29, 13:08

**「Background」** Ming-Image-0.2-Design is a new version in the Ming-Image series, with this release improving complex composition, lighting, and text rendering over earlier iterations.

**「Impact」** For developers and designers, the MIT license permits commercial use and modification, and the 1095 Elo score indicates competitive open-weight performance, though the leaderboard result is preliminary and the layered model is not yet available.

**Tags**: `#open-source`, `#text-to-image`, `#AI model`, `#Ant Group`, `#visual design`

---

<a id="item-tech-news-3"></a>
### [Nearly 2B credentials exposed in publicly accessible database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN&\#x27;s research team reports a publicly accessible database containing nearly 2 billion credentials. The report does not confirm whether the data is a new breach or a compilation of previously leaked credentials. The exposure underscores the risk of credential reuse and the need for users to check their passwords against breach databases.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Background」** Security researcher Jeremiah Fowler discovered the unsecured database, which contained nearly 2 billion credentials including passwords, session tokens, cookies, and email logins; Gmail accounts were the most numerous at 608 million records, followed by other Google services at 114.3 million \(tool-2-1, tool-2-2\). ExpressVPN notes the database may have been part of an illicit marketplace or a legitimate research database left unsecured, and Fowler detected thousands of .Tor onion addresses associated with it \(tool-2-3\).

**「Users can check exposure via HIBP」** Users can check whether their credentials appear in the exposed dataset if it is indexed in Have I Been Pwned, which would allow them to remediate compromised accounts. The dataset reportedly includes over 608 million Gmail-related records, and because the credentials were exposed without encryption, affected users should change passwords and not rely solely on two-factor authentication.

**「Community Discussion」** Commenters questioned whether the dataset is a new breach or a compilation of previous leaks, and whether it has been indexed in Have I Been Pwned. One commenter noted a related Wired report on 3 billion usernames and passwords, suggesting the exposure may be part of a larger pattern.

<details><summary>References</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Have_I_Been_Pwned?">Have I Been Pwned ? - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=50690043">Nearly 2 B credentials exposed in a publicly accessible database</a></li>
<li><a href="https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/">Massive Password Leak Exposes Nearly 2 Billion Login Records...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#credentials`, `#privacy`, `#security research`

---

<a id="item-tech-news-4"></a>
### [TrojanMaxxing: weight-space programming backdoors vision-language models](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

A preprint demonstrates TrojanMaxxing, a technique that programs backdoors directly into vision-language model weights, causing the model to produce attacker-chosen results on specified inputs. The method operates in weight space rather than through training data, and the paper is not peer-reviewed. For anyone deploying open-weight VLMs, the result means model weights cannot be assumed to be free of hidden triggers.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Background」** Weight-space programming treats a network&\#x27;s weights as a program that can be read and edited directly, rather than leaving them entirely to an optimizer \(tool-1-2\). Earlier work showed that large language models can inspect and rewrite another network&\#x27;s parameters directly, a capability called autonomous parameter surgery \(tool-1-1\), and a related concept, weight-space misfolding, describes malware that spreads through model weights and could let frontier models reach air-gapped environments \(tool-1-3\). TrojanMaxxing applies this weight-space programming approach to implant backdoors in vision-language models.

**「Impact」** The demonstrated technique means that open-weight VLMs cannot be assumed to be free of hidden triggers, so deployers should treat model weights as untrusted artifacts.

**「Community discussion」** Commenters disagree on whether this qualifies as a backdoor: jameshart argues that a VLM&\#x27;s response to attacker-controlled input should never be trusted anyway, while meindnoch compares model weights to untrusted binaries and says they should be vetted before deployment. SCHiM speculates that intelligence agencies could release backdoored open models, but this is not established by the paper.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight - Space Programming : LLMs can natively read...</a></li>
<li><a href="https://www.alphaxiv.org/abs/2611.weight-space-misfolding">Weight Space Misfolding | alphaXiv</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#vision-language models`, `#backdoor attacks`, `#weight-space programming`, `#adversarial machine learning`

---

<a id="item-tech-news-5"></a>
### [Borland&\#x27;s DOS compilers, rebuilt from their own binaries](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

A GitHub project, borland-reborn, reconstructs Borland&\#x27;s DOS compilers from their own binaries, offering a commented, source-level view of compiler internals. The effort is aimed at reverse engineers and retrocomputing enthusiasts, and can support decompilation of legacy binaries compiled with these tools.

hackernews · frostbyte7 · Nov 29, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50687448)

**「Background」** Borland&\#x27;s DOS compilers were shipped as executables without public source, so recovering their implementation requires reverse engineering the published binaries. The borland-reborn project does exactly that, starting with Borland C++ 2.0&\#x27;s BCC.EXE and aiming to produce source that rebuilds the original binaries byte for byte. The source code for Borland C++ 2.0 was never publicly distributed, so the researcher had to reconstruct it from the executable.

**「Impact」** For reverse engineers working with legacy Borland-compiled binaries, the reconstructed source can serve as a reference for understanding how these compilers generated code, which may ease decompilation of such binaries.

**「Community Discussion」** Commenters welcomed the project as a resource for decompiling legacy binaries; noahbp noted it parallels their own work on Microsoft Visual C++ internals, while humblefly questioned the practical value of reconstructed source compared with raw decompiler output.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/ borland - reborn : Borland&#x27;s DOS compilers...</a></li>
<li><a href="https://github.com/abedegno/borland-reborn/blob/main/bcc20/docs/SUBSYSTEMS.md">borland - reborn /bcc20/docs/SUBSYSTEMS.md at main...</a></li>
<li><a href="https://arhivach.vc/thread/1462029/">35 лет спустя восстановили исходники легендарного Borland C++...</a></li>

</ul>
</details>

**Tags**: `#reverse engineering`, `#compilers`, `#Borland`, `#DOS`, `#retrocomputing`

---

<a id="item-tech-news-6"></a>
### [UT Dallas Team Develops Encrypted DNA Storage in Living Human Cells](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 7.0/10

Researchers at the University of Texas at Dallas demonstrated DNA CODEC, a method that compresses, confuses, and encrypts digital data into the genomes of living human cells. Writing 272 characters of a song into kidney cells, the team retrieved the data accurately after 10 cell divisions over roughly a month, with retrieval requiring a separately stored masking key. Without the key, the information could be reconstructed in more than 10^179 possible ways. The team estimates a cell population smaller than a raindrop could hold hundreds of megabytes, with multi-site writing reaching gigabytes, and published the work in Nature Communications.

telegram · zaihuapd · Nov 30, 02:05

**「Background」** DNA data storage encodes digital information into DNA sequences, offering high density but typically relying on synthetic DNA outside living organisms. The UT Dallas work instead embeds encoded data into the genome of living human cells, where it must survive cell division and remain readable. The encryption component adds a confidentiality layer to the storage scheme.

**「Impact」** The technique could enable traceable genetic archives for engineered cells, since the encoded data survives cell division and remains readable without destroying the host cells. However, the demonstrated write of 272 characters and the estimated hundreds of megabytes to gigabytes capacity indicate the method is still far from practical data storage applications.

**Tags**: `#DNA storage`, `#biotechnology`, `#encryption`, `#data storage`, `#living cells`

---

## Financial News

<a id="item-finance-news-1"></a>
### [UK plans to require streaming users to pay BBC license fee](https://www.thetimes.com/uk/media/article/netflix-viewers-pay-bbc-licence-fee-8jzj0ql68) ⭐️ 7.0/10

The UK government plans to require users of streaming platforms such as Netflix, Amazon Prime Video, and Disney+ to pay the BBC license fee on top of their subscriptions, a change that could take effect as early as 2028, though the Department for Digital, Culture, Media and Sport says no final decision has been made. The license fee is currently £180 a year, while entry-level Netflix and Amazon Prime subscriptions cost £95 a year.

telegram · zaihuapd · Nov 29, 09:06

**「Background」** The reform, which ministers call the biggest change to the license fee in 80 years, aims to secure the BBC&\#x27;s long-term finances as the share of households paying the fee is forecast to fall from about 80% now to 40% by 2038, according to public policy group Reset Tech.

**「Impact」** If implemented, the change would add £180 a year to the cost of streaming for households that subscribe to services like Netflix, Amazon Prime, and Disney+, while streaming executives warn it could lead to cancellations and reduced investment in the UK.

**Tags**: `#UK policy`, `#BBC license fee`, `#streaming services`, `#media regulation`, `#consumer costs`

---