---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 18 important content pieces were selected

---

**Technology News**
1. [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Qwen4-35B-A3B: Open-Source MoE Model with 3B Active Parameters](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4: 2.74T-parameter multimodal MoE, weights pending](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon Trainium3 Shows Superior Performance per Dollar vs GB300](#item-tech-news-4) ⭐️ 8.0/10
5. [Tailscale v1.106 adds post-quantum ephemeral key exchange to WireGuard](#item-tech-news-5) ⭐️ 7.5/10
6. [Senate grills Nvidia&\#x27;s Huang on chip exports and business practices](#item-tech-news-6) ⭐️ 7.0/10
7. [Generative AI reliance risks &\#x27;intellectual debt,&\#x27; essay argues](#item-tech-news-7) ⭐️ 7.0/10
8. [Ethereum hard-fork proposal for quantum emergency draws debate](#item-tech-news-8) ⭐️ 7.0/10
9. [Black Forest Labs releases Flux 3.1 with fixes and faster variant](#item-tech-news-9) ⭐️ 7.0/10
10. [New analysis quantifies open-weight vs closed model gap](#item-tech-news-10) ⭐️ 7.0/10
11. [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic launches Terraform provider beta for Claude agent management](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [Qwen4-35B-A3B on vLLM: Day-0 Support](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Finds Proofs by Reasoning, Not Brute Force](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law to shorten energy infrastructure permitting](#item-finance-news-1) ⭐️ 9.0/10
2. [CFTC proposes rules to rein in prediction-market marketing, incentives](#item-finance-news-2) ⭐️ 8.0/10
3. [Trump Media borrows $450 million from crypto firms to repay debt](#item-finance-news-3) ⭐️ 7.0/10
4. [Apple&\#x27;s Q3 2026 shipment share rose across laptops, smartphones, and tablets](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome will stop trusting Certification Authority \(CA\) keys that use ECDSA P-256 \(secp256r1\) starting March 15, 2027, according to Google&\#x27;s security team announcement on December 3, 2026. Websites whose certificate chains terminate under such CAs must reissue with a different key type or users will see a full-screen warning page. The change is a planned deprecation, not yet in effect, and applies to CA keys specifically. Separately, Mozilla announced the same day that Firefox will prefer P-384 over P-256 in key-sharing configurations when hybrid post-quantum schemes are unavailable, following the NSA&\#x27;s recommendation to accelerate the post-quantum transition.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 is an elliptic-curve digital signature algorithm using the secp256r1 curve, commonly used by certificate authorities to sign website certificates. Chrome&\#x27;s plan to stop trusting CA keys using ECDSA P-256 from March 15, 2027 is part of a broader post-quantum transition, in which classical ECC is combined with lattice-based ML-KEM to resist quantum attacks; Mozilla&\#x27;s same-day announcement says Firefox will prefer P-384 over P-256 when hybrid post-quantum is unavailable, following the NSA&\#x27;s recommendation to migrate immediately.

**「Chrome to block P-256 CA chains by March 2027」** Website operators and PKI administrators must inventory certificate chains and migrate affected certificates before March 15, 2027, because Chrome will stop trusting CA keys using ECDSA P-256 \(secp256r1\) and show full-page trust warnings for sites whose chains still rely on them. The change applies to any chain rooted in a P-256 CA key, so reissuing or re-signing affected chains is required to avoid user-facing warnings.

**「Community Discussion」** Commenters debated whether the deprecation signals a practical break of P-256, with one citing Bruce Schneier&\#x27;s report that &\#x27;ECC P-256 was broken&\#x27; \(though cryptographers use a different definition of &\#x27;broken&\#x27;\), while another asked why browsers converge on hybrid X25519MLKEM768 rather than the NSA-recommended SecP384r1MLKEM1024, suggesting practical limitations such as packet MTU may drive the choice. These are community opinions, not confirmed by the source.

<details><summary>References</summary>
<ul>
<li><a href="https://securityarsenal.com/blog/chrome-to-distrust-ecdsa-p-256-ca-keys-in-march-2027-pki-inventory-and-migration-guide-for-defenders">Chrome to Distrust ECDSA P-256 CA Keys in March 2027: PKI ...</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>

</ul>
</details>

**Tags**: `#security`, `#cryptography`, `#chrome`, `#post-quantum`, `#https`

---

<a id="item-tech-news-2"></a>
### [Qwen4-35B-A3B: Open-Source MoE Model with 3B Active Parameters](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen released Qwen4-35B-A3B, an open-source mixture-of-experts multimodal model, on December 4 under Apache 2.0. The model has 35B total parameters with 3B active per inference, supports a million-token context, and handles vision and video; quantized versions can run on a single GPU. Artificial Analysis scores it 25 on the AA Intelligence Index v5.0.2, placing it near Mistral Large 4 \(26\) and below Qwen3.8-Flash-Next \(28\).

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Mixture-of-experts \(MoE\) models activate only a fraction of their total parameters per token, trading total capacity for inference efficiency; Qwen4-35B-A3B follows this design with 3B active parameters out of 35B total.

**「Impact」** Community benchmarks on an RTX-6000 MaxQ 96GB report 438 tokens/s with NVFP4 quantization and 1M context, with accuracy loss within measurement error, indicating the quantized model is practical on a single high-end GPU.

**「Community Discussion」** Commenters report strong coding and vision performance but note weaknesses: gmerc found it &\#x27;not even close&\#x27; to Qwen3.8-Flash-Next in prompt adherence for complex tasks, and jjcm found tool usage &\#x27;wasn&\#x27;t great&\#x27; despite impressive image-to-HTML results.

**Tags**: `#Qwen4`, `#LLM`, `#Mixture-of-Experts`, `#Open Source`, `#Benchmarks`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4: 2.74T-parameter multimodal MoE, weights pending](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active per token, and a 1 million token context window; model weights are not yet released. The vendor claims M4 achieves 1,589 tokens/s single-chip decoding throughput on Huawei&\#x27;s Ascend 950DT and 100 tokens/s per user, and that at 100 TPS it delivers 3x the throughput of Kimi K3.1 on NVIDIA GB300 despite the 950DT having only 50% of HBM capacity and 13% of compute. These performance figures are vendor claims and have not been independently verified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts \(MoE\) models activate only a subset of their parameters for each token, which is why M4&\#x27;s 2.74 trillion total parameters correspond to 66 billion active parameters per token. This architecture allows the model to scale total capacity while keeping inference cost closer to the active parameter count.

**「Verify M4&\#x27;s claims before relying on them」** Developers should treat M4&\#x27;s benchmark and efficiency claims as vendor-reported until independently verified: the 3× throughput on Huawei 950DT vs NVIDIA GB300 is a company claim, and community reports say MiniMax&\#x27;s M2 and M3 were heavily overfit to benchmarks and underperformed in real-world coding use. On OpenRouter, M4 defaults to the Max reasoning level when none is specified, which can raise token usage and cost for agentic workloads.

**「Community Discussion」** Commenter ianlevesque cautioned that earlier MiniMax models \(M2 and M3\) were &quot;heavily overfit to benchmarks&quot; and did not hold up in real-world use, so M4 should be approached with care. Simon Willison reported testing M4&\#x27;s reasoning levels through OpenRouter and found them &quot;pretty good,&quot; though he noted the &\#x27;high&\#x27; setting used more reasoning tokens than &\#x27;xhigh&\#x27;.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#multimodal`, `#mixture-of-experts`, `#open-weight`, `#LLM`, `#hardware-efficiency`

---

<a id="item-tech-news-4"></a>
### [Amazon Trainium3 Shows Superior Performance per Dollar vs GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

Amazon&\#x27;s Trainium3 is now running on InferenceX and, per SemiAnalysis micro-benchmarking, delivers superior performance per dollar versus NVIDIA&\#x27;s GB300, validating Annapurna&\#x27;s ground-up ML design approach. At Re:Invent 2026, Amazon also introduced Trainium3SR, an SRAM-based low-latency decode chip that joins Cerebras and Groq in the fast inference arena, and released Amazon Ergo, a 1.1-trillion-parameter Mixture-of-Experts open-weights model with 55B active parameters and top-8 routing out of 256 experts. Amazon plans to sell Trainium3 externally on a merchant basis starting next year, following the December 2025 reorg that placed Annapurna under a separate organization with its own P&amp;L.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Amazon&\#x27;s Trainium2 deep dive established the company&\#x27;s trajectory toward competitive custom silicon across chip, system, and compiler levels. In December 2025, Amazon reorganized Annapurna into a separate organization under Peter DeSantis reporting directly to CEO Andy Jassy, and in its Q3 2026 earnings call Jassy confirmed external sales of Trainium3 would begin next year.

**「Impact」** For AI infrastructure buyers, Trainium3&\#x27;s demonstrated performance-per-dollar advantage over GB300 on InferenceX, combined with Amazon&\#x27;s plan to sell the chip externally next year, offers a credible alternative to NVIDIA&\#x27;s GB300 and could pressure pricing in the AI accelerator market.

**Tags**: `#AI hardware`, `#custom silicon`, `#AWS`, `#performance benchmarking`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 adds post-quantum ephemeral key exchange to WireGuard](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.5/10

Tailscale v1.106 adds post-quantum ephemeral key exchange to its WireGuard-based protocol, providing quantum-resistant key exchange for VPN connections. The update ships a quantum-resistant ephemeral key exchange, but does not extend quantum resistance to all security properties of WireGuard&\#x27;s Noise handshake. The exchange is theoretically vulnerable to man-in-the-middle attacks, though such attacks fall outside the scope of harvest-now-decrypt-later threats.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Tailscale&\#x27;s VPN is built on WireGuard, whose Noise handshake performs an ephemeral key exchange between peers. Tailscale v1.106 adds a post-quantum variant of that exchange, so the ephemeral key agreement becomes quantum-resistant while the other security properties of the handshake remain unchanged.

**「Impact」** For users, Tailscale v1.106 can protect non-post-quantum-ready applications from harvest-now-decrypt-later attacks while they are inside the tunnel, though data outside the tunnel and data at rest still require separate protection.

**「Community Discussion」** tptacek notes that the update provides quantum-resistant ephemeral key exchange but not quantum resistance across all WireGuard security properties, and that the exchange is theoretically MITM-vulnerable, though MITM is outside the scope of HNDL attacks. gz5 highlights the practical use of tunneling non-PQC-ready apps through Tailscale to mitigate harvest-now-decrypt-later, while cautioning that segments outside the tunnel and data at rest still need attention.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#VPN`, `#WireGuard`, `#security`

---

<a id="item-tech-news-6"></a>
### [Senate grills Nvidia&\#x27;s Huang on chip exports and business practices](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

Jensen Huang testified before a Senate committee on December 3, 2026, facing questions about Nvidia&\#x27;s chip export practices and business conduct. The hearing drew criticism from senators and observers, with community commenters who watched the full proceedings describing Huang as unprepared and &quot;anything but defiant,&quot; contradicting the article&\#x27;s framing. The testimony highlights ongoing regulatory scrutiny of AI hardware exports, though no new policy or enforcement action was announced in the report.

hackernews · JumpCrisscross · Dec 3, 23:09 · [Discussion](https://news.ycombinator.com/item?id=50753804)

**「Background」** US export controls have restricted Nvidia&\#x27;s advanced AI chips to China, and the Senate hearing examined whether the company has complied with those rules. Al Jazeera reported that Huang acknowledged computers containing Nvidia&\#x27;s advanced AI chips are being smuggled to China, while maintaining the company has not knowingly allowed restricted technology to be sold there. CNN reported senators from both parties blasted Huang over chip smuggling and other matters.

**「Regulatory exposure for Nvidia and customers」** The Senate grilling comes amid reported smuggling schemes that put Nvidia&\#x27;s export-control compliance under scrutiny: a $2.5 billion alleged scheme involving Super Micro servers and Nvidia GPUs diverted to China via Thailand, and a separate $1 billion ring cracked by Chinese authorities. Nvidia has responded by emphasizing its compliance framework, but the allegations raise the risk of stricter enforcement and legal exposure for Nvidia and its customers, potentially disrupting AI hardware supply chains.

**「Community Discussion」** Commenters who watched the full hearing disputed the article&\#x27;s &quot;defiant&quot; framing, with joshellington calling Huang &quot;wholly unprepared&quot; and Bluestein describing &quot;calculated containment.&quot; Another commenter, internet\_points, cited claims that a substantial portion of Nvidia&\#x27;s business &quot;appears to be a chip-smuggling operation&quot; and that Huang&\#x27;s reinstatement owed to direct presidential intervention, though these remain unverified assertions from the comments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html">Nvidia CEO Jensen Huang Senate testimony recap</a></li>
<li><a href="https://www.cnn.com/2026/12/03/politics/live-news/nvidia-jensen-huang-congress-testimony">Senators blast Jensen Huang over chip smuggling... | CNN Politics</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/3/nvidia-ceo-jensen-huang-testifies-before-us-senate-key-takeaways">Nvidia CEO Jensen Huang testifies before US Senate ... | Al Jazeera</a></li>
<li><a href="https://au.finance.yahoo.com/news/nvidia-smuggling-allegations-put-export-100845510.html">Nvidia Smuggling Allegations Put Export Controls And Investor...</a></li>
<li><a href="https://www.msn.com/en-us/money/other/china-cracks-a-1-billion-nvidia-chip-smuggling-ring/ar-AA1QKcmO">China cracks a $1 billion Nvidia chip smuggling ring</a></li>
<li><a href="https://aimagazine.com/news/arrests-made-as-millions-of-nvidia-chips-smuggled-into-china">The Smuggling of Nvidia ’s Chips Into China: Explained | AI Magazine</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#chip exports`, `#AI hardware`, `#regulatory policy`

---

<a id="item-tech-news-7"></a>
### [Generative AI reliance risks &\#x27;intellectual debt,&\#x27; essay argues](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

An essay in Noema argues that over-reliance on generative AI can create &\#x27;intellectual debt&\#x27;—a loss of deep understanding—and urges practitioners to retain cognitive ownership of their work. The argument distinguishes delegating implementation from delegating technical decision-making, warning that the latter erodes the ability to maintain and reason about code. For software engineers, the practical takeaway is to keep decision-making authority even when using AI for coding.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Earlier research on cognitive debt」** Earlier research examined the neural and behavioral consequences of LLM-assisted essay writing, comparing participants who used ChatGPT, a search engine, or no tools \(arXiv:2506.08872\). The current essay extends that concern to professional practice, arguing that reliance on generative AI can create &\#x27;intellectual debt&\#x27; and urging practitioners to retain cognitive ownership of their work.

**「Impact」** For engineers, the essay&\#x27;s argument implies a concrete practice: review AI-generated code for understanding before merging, as one commenter did by rejecting a PR that touched foundational code. The commenter&\#x27;s rationale—that the author must be able to explain the code—highlights a maintainability concern that the essay frames as intellectual debt.

**「Community discussion」** Commenters largely agreed that delegating coding is acceptable but delegating technical decision-making is not; one reported rejecting an AI-written PR because the author could not explain the code, while another suggested that AI agents can produce &\#x27;technical dividends&\#x27; by speeding up CI/CD and monitoring.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2506.08872">[2506.08872] Your Brain on ChatGPT: Accumulation of Cognitive Debt ...</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#critical thinking`, `#AI adoption`

---

<a id="item-tech-news-8"></a>
### [Ethereum hard-fork proposal for quantum emergency draws debate](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

A technical proposal on ethresear.ch outlines an Ethereum hard-fork strategy to protect user funds in a quantum computing emergency, by reverting blocks after large-scale theft is detected. The proposal is not a deployed solution; it is a design discussion. It addresses the risk that public keys are exposed after transactions, enabling private key derivation if quantum computers break ECDSA. The proposal faces practical obstacles: retroactive rollback may not recover funds already moved off-chain, and dependent chains could be affected.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** Ethereum accounts are secured with ECDSA signatures, and every transaction exposes the signer&\#x27;s public key on-chain; a sufficiently capable quantum computer could invert the elliptic-curve step and derive private keys from those exposed public keys \(tool-1-2\). The proposal addresses this by describing a hard fork that would let users move funds to new addresses using a quantum-resistant signature scheme, with the infrastructure potentially buildable immediately \(tool-1-1, tool-1-3\).

**「Quantum threat already moving funds」** For Ethereum users, the proposal offers a potential mechanism to protect funds, but it remains unimplemented. Meanwhile, the quantum threat is already causing concrete action: four Satoshi-era Bitcoin wallets moved 200 BTC out of early address formats vulnerable to quantum computing into modern SegWit addresses on December 3, 2026, hours after an NSA warning on quantum-resistant technology \(tool-2-1, tool-2-2, tool-2-3\).

**「Community Discussion」** Commenters debate the proposal&\#x27;s feasibility: Animats notes that a retroactive rollback would be difficult because funds would already be elsewhere and dependent chains could be affected, while AnotherGoodName clarifies that public keys are exposed after transactions, making the risk real for active addresses. A commenter also asks why crypto is singled out when banking faces similar encryption risks.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum ...</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum ...</a></li>
<li><a href="https://daily.dev/posts/vitalik-buterin-how-to-hard-fork-to-save-most-funds-in-a-quantum-emergency-2024--x0lwed9kw">Vitalik Buterin: How to hard-fork to save most funds in...</a></li>
<li><a href="https://www.cointribune.com/en/bitcoin-4-dormant-wallets-move-after-nsa-quantum-alert/">Bitcoin: 4 Dormant Wallets Move After NSA Quantum Alert</a></li>
<li><a href="https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years">Four wallets dormant for 17 years move 50 BTC each after NSA ...</a></li>
<li><a href="https://en.cryptonomist.ch/2026/12/03/dormant-bitcoin-wallets-move/">Dormant Bitcoin Wallets Move 200 BTC Amid NSA Quantum Alert</a></li>

</ul>
</details>

**Tags**: `#blockchain`, `#cryptography`, `#quantum computing`, `#Ethereum`, `#hard fork`

---

<a id="item-tech-news-9"></a>
### [Black Forest Labs releases Flux 3.1 with fixes and faster variant](https://bfl.ai/blog/flux-3-1) ⭐️ 7.0/10

Black Forest Labs has released Flux 3.1, an update to its open-source image generation model, featuring fixes and a faster variant. One commenter estimates the fast variant is about 15% faster. Community reception is mixed, with some hoping the update addresses anatomy and hallucination issues from the previous version.

hackernews · leumon · Dec 3, 18:30 · [Discussion](https://news.ycombinator.com/item?id=50750293)

**「Background」** Black Forest Labs introduced FLUX 3.1 Image on December 3, 2026, as the latest release in its FLUX image model line. The company positions it for fast generation and editing, with support for up to 10 reference images, painted masks, and 4K outputs.

**「Impact」** One commenter plans to try Flux 3.1 as a potential replacement for Google&\#x27;s Nano Banana in their 3D modeling pipeline, though they note the fast variant appears only about 15% faster.

**「Community Discussion」** Commenters are divided: one reports that the previous version had disfigured anatomy and hallucinations and hopes 3.1 fixes these, while another finds the new samples &\#x27;shockingly bland&\#x27; and a step back from earlier success. A third plans to try the fast variant as a potential replacement for Google&\#x27;s Nano Banana in their 3D modeling pipeline.

<details><summary>References</summary>
<ul>
<li><a href="https://bfl.ai/blog/flux-3-1">Introducing FLUX 3.1 Image | Black Forest Labs - bfl.ai</a></li>
<li><a href="https://explainx.ai/blog/black-forest-labs-flux-3-1-image-fast-editing-december-2026">FLUX 3.1 Image: $0.015 Fast Mode, 4K Edits | explainx.ai Blog</a></li>
<li><a href="https://docs.bfl.ai/flux_3_1/flux31_image_overview">FLUX 3.1 Image - Black Forest Labs - docs.bfl.ai</a></li>

</ul>
</details>

**Tags**: `#image generation`, `#AI model`, `#Flux`, `#Black Forest Labs`, `#machine learning`

---

<a id="item-tech-news-10"></a>
### [New analysis quantifies open-weight vs closed model gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka&\#x27;s new analysis quantifies the performance gap between open-weight and closed AI models using publicly available benchmark scores, providing a data-driven comparison for AI practitioners. The analysis estimates how far leading open-weight models trail frontier closed models. The results are based on measured benchmark performance rather than vendor claims, but benchmark scores are an imperfect proxy for real-world capability.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight models are those whose weights are publicly released, in contrast to proprietary frontier models whose weights remain closed. Sebastian Raschka&\#x27;s analysis measures the lag in days between a proprietary model&\#x27;s benchmark score and the date an open-weight model reached the same score, plotting this gap from May 2024 to December 2026.

**「Impact」** For developers with high-volume inference workloads, the analysis&\#x27;s comparison supports the practical viability of open-weight models, and one commenter reports using Deepseek Flash 1017 at 100M tokens per dollar with cache hits, spending about $7 per month for non-stop use, and not paying for frontier models in over 6 months.

**「Community discussion」** Commenters disagree about the usefulness of benchmark scores: some argue that models optimize for benchmarks and that older models are adequate for many tasks, while others use the scores to estimate a 6-7 month lag for the top Chinese open-weight model. One commenter also notes that western labs have accelerated since September, which may widen the gap.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model comparison`, `#machine learning`, `#AI research`

---

<a id="item-tech-news-11"></a>
### [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

An article demonstrates running the unmodified 748B-parameter DeepSeek-v4.1-Flash model on a single RTX 4090 by offloading weights to system RAM, a setup practical only for users with very large system RAM. The approach trades GPU memory limits for substantial RAM requirements. The demonstration shows the feasibility of serving a 748B model on consumer hardware, but performance and cost trade-offs remain central to the discussion.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek-V4.1-Flash is a 748B-parameter mixture-of-experts model, with the October 17, 2026 snapshot \(DeepSeek-V4.1-Flash-1017\) distributed as official FP8+MXFP4 weights without re-quantization. Running such a model on a single consumer GPU like the RTX 4090 requires offloading most weights to system RAM, which is the technique the Axel Labs article demonstrates.

**「Practical use requires high RAM and yields low throughput」** The RTX 4090&\#x27;s 24GB VRAM \(tool-3-1\) means the 748B model cannot fit on the GPU, so the unmodified offloading approach depends on system RAM capacity and bandwidth; commenters report needing ~500GB of RAM and seeing ~40 tok/s decode, below the 40-120 tok/s typical for GPU-resident LLM inference on the same card \(tool-3-1\). For developers, this means the setup is only practical for high-RAM workstations and is not a drop-in replacement for GPU-resident inference.

**「Community discussion」** Commenters questioned the practicality of the RAM-heavy approach: proxysna suggested NVMe offloading optimizations would be a more likely scenario and bz\_bz\_bz noted the setup requires roughly $20k of RAM, while PcChip reported only 40 tok/s decode on a 512GB DDR4 system with two 3090s and two 4090s. proxysna also reported ~300 tok/s with a different setup, highlighting the performance variability across configurations.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017">DeepSeek V 4 . 1 Flash 1017 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek -ai/ DeepSeek - V 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://www.spheron.network/blog/rtx-4090-for-ai-ml/">RTX 4090 for AI: 24GB VRAM, TFLOPS, Specs and Benchmarks ...</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#model offloading`, `#DeepSeek`, `#GPU memory`, `#performance`

---

<a id="item-tech-news-12"></a>
### [Anthropic launches Terraform provider beta for Claude agent management](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has released a public beta Terraform provider that lets developers manage Claude hosted agents, workspaces, and members through declarative configuration. The provider, configured as anthropics/anthropic, enables these resources to be version-controlled alongside other infrastructure and previewed before changes take effect. In a demo, a single command created a workspace, members, and agents. The provider is in beta, and the announcement is based on a secondary social media repost rather than official documentation.

telegram · zaihuapd · Dec 4, 04:35

**「Background」** Terraform is an infrastructure-as-code tool that lets teams define cloud resources in declarative configuration files, version them alongside application code, and preview changes before applying them. Providers are plugins that extend Terraform to manage specific services; Anthropic&\#x27;s new provider brings Claude agent, workspace, and member management into this same workflow.

**「Impact」** Developers can now define Claude Managed Agents, workspaces, and members as Terraform configuration using the anthropics/anthropic provider, enabling these resources to be version-controlled alongside other infrastructure and reviewed with terraform plan before changes are applied. The provider is in public beta, so early adopters can use it today, but it is not yet a stable release.

<details><summary>References</summary>
<ul>
<li><a href="https://registry.terraform.io/providers/anthropics/anthropic/latest/docs">Docs overview | anthropics/anthropic | Terraform | Terraform ...</a></li>
<li><a href="https://x.com/claudedevs/status/2128621163396088106">The Anthropic Terraform provider is now in public beta ...</a></li>
<li><a href="https://github.com/anthropics/terraform-provider-anthropic">GitHub - anthropics/terraform-provider-anthropic</a></li>

</ul>
</details>

**Tags**: `#Terraform`, `#Infrastructure as Code`, `#Anthropic`, `#Claude`, `#AI Agents`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B on vLLM: Day-0 Support](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B, the first open Qwen4 model, is a multimodal mixture-of-experts with 35B total but only 3B active parameters, plus a 20B-parameter N-gram table, a 2B MTP module, and a native 1M-token context. Serving it efficiently means fitting the model and a full context on one GPU while keeping decode latency low.

**「Solution」** vLLM keeps the 20B N-gram table in pinned host memory, gathering only the few rows each token needs over a side stream, so the model and a 1M-token context fit on one B300. Because only the 10 Qwen Sparse Attention layers keep a KV cache—in NVFP4, which the model is trained for—a full context costs 8 GiB instead of 80 GiB with BF16 full attention. At 3B active parameters, a decode step is only about 4 ms, so vLLM attacks the exposed overhead: it updates MTP indexer metadata in place on the GPU so draft steps 2 and 3 replay as one CUDA graph, splits each token&\#x27;s vocabulary across SMs for exact top-k/top-p masking, and overlaps dependent kernels with programmatic dependent launch. With VLLM\_BATCH\_INVARIANT=1 on GB200, vLLM rollout and Megatron-LM training produce bitwise-identical logprobs \(0/682,536 mismatches across 10 DAPO steps\) while keeping NVFP4 KV, FP8 indexer, MTP-3, prefix caching, and CUDA graphs enabled, at 92.7% of standard rollout throughput \(6,322 tokens/s\).

**「Takeaway」** The post&\#x27;s central point is that day-0 support for Qwen4-35B-A3B comes from treating memory placement, kernel scheduling, and batch invariance as first-class engineering problems, not just adding a model config. The techniques—host-resident embeddings, sparse NVFP4 attention, CUDA-graph MTP, and zero-mismatch RL—transfer to other small, sparse MoEs with large auxiliary tables.

**Tags**: `#vLLM`, `#Qwen4`, `#sparse attention`, `#CUDA graphs`, `#RL training`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Finds Proofs by Reasoning, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** The common explanation for AI&\#x27;s recent mathematics results is brute force: models generate millions of candidate proofs and check them in Lean. Sean Goedecke argues the evidence points the other way—proofs are discovered through natural-language reasoning and formalized only afterward.

**「Solution」** Goedecke cites OpenAI&\#x27;s August proofs, which were found and then &quot;prepared into manuscripts&quot; before Lean formalization, and its October drop, which explicitly dates the ETH disproof and local smoothing proof as discovered in natural language and formalized the next day. Kevin Buzzard reports OpenAI&\#x27;s May disproof of the Unit Distance conjecture was not formalized in Lean, with a separate group doing it a week later, and his colleague Akhil Mathew generated a counterexample with Sol before turning to Fable for the Lean proof. Anthropic&\#x27;s Riemann Hypothesis lower bound was written up informally and formalized after, and its released subagent transcript contains natural-language reasoning but no Lean code. Brute-force approaches like AlphaProof and Aristotle exist, but Goedecke says they are not behind the headline results. He concedes LLMs do combine existing ideas at superhuman speed, which has &quot;brute force vibes,&quot; but not the candidate-generation kind.

**「Takeaway」** The brute-force story, Goedecke argues, mainly lets people preserve the belief that AI cannot have creative insight. The evidence instead supports human-like reasoning with formalization as verification, not discovery.

**Tags**: `#AI mathematics`, `#LLM reasoning`, `#proof formalization`, `#Lean`, `#creativity`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law to shorten energy infrastructure permitting](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 9.0/10

President Trump signed the Bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power plants, transmission lines, and pipelines and bars future administrations from intervening in approved projects. The law also requires data center operators to pay all transmission costs.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The Bipartisan American Affordability and Jobs Act, released on September 30, 2026, shifts grid costs by requiring new and existing data centers to pay the full incremental cost of the transmission infrastructure built to serve them, alongside permitting reforms.

**「Impact」** Data center operators will bear higher transmission costs, while energy developers face faster permitting and less regulatory uncertainty.

<details><summary>References</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “Affordability” in the Bipartisan American ...</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#regulation`, `#infrastructure`, `#data centers`, `#environmental review`

---

<a id="item-finance-news-2"></a>
### [CFTC proposes rules to rein in prediction-market marketing, incentives](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 8.0/10

The CFTC proposed new rules on Thursday to regulate prediction-market marketing and incentive programs, including requiring agency review of incentives before they take effect and holding exchanges responsible for third-party ads.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** The proposal follows a Wall Street Journal investigation that found Polymarket ran a misleading marketing campaign, and comes amid CFTC probes of Polymarket and Kalshi.

**Tags**: `#CFTC regulation`, `#prediction markets`, `#retail investor protection`, `#marketing practices`, `#incentive programs`

---

<a id="item-finance-news-3"></a>
### [Trump Media borrows $450 million from crypto firms to repay debt](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

Trump Media &amp; Technology Group borrowed $450 million from Coinbase and Blockchain.com, using bitcoin as collateral, to repay $883.5 million in debt that came due Nov. 30, according to a securities filing. The loans covered slightly more than half of what it owed, with the balance financed partly by selling bitcoin-related securities.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The debt stemmed from a $2.4 billion fundraising in May 2025 that included $1 billion in convertible notes; all investors holding the notes chose to demand repayment. Both lenders were major 2026 midterm donors, and Coinbase received final conditional approval for a national trust bank 24 days before the loan.

**「Impact」** Trump Media now faces regular interest payments—8.15% annual from Blockchain.com—and risks losing pledged bitcoin if it fails to repay, while the loans further tie the president&\#x27;s financial interests to crypto firms his administration regulates.

**Tags**: `#Trump Media`, `#Cryptocurrency`, `#Debt Financing`, `#Political Donations`, `#Regulation`

---

<a id="item-finance-news-4"></a>
### [Apple&\#x27;s Q3 2026 shipment share rose across laptops, smartphones, and tablets](https://9to5mac.com/2026/12/03/report-apples-global-shipment-share-grew-across-three-major-product-categories-in-q3/) ⭐️ 7.0/10

Apple&\#x27;s global shipment share rose in laptops, smartphones, and tablets in the third quarter of 2026, with laptop share jumping to 20% from 11% a year earlier, according to Counterpoint Research. iPhone revenue share of the global smartphone market reached 50%, up from 44%.

telegram · zaihuapd · Dec 4, 04:50

**「Background」** Counterpoint Research, a market research firm, published the estimates for the July-September quarter. Apple&\#x27;s smartwatch shipment share was unchanged at 23%, while wireless earbuds fell to 20% from 21%.

**Tags**: `#Apple`, `#market share`, `#Counterpoint Research`, `#smartphones`, `#consumer electronics`

---