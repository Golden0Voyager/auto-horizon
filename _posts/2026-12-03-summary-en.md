---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 39 items, 13 important content pieces were selected

---

**Technology News**
1. [Superlogical&\#x27;s Rex is now generally available for AI agent sessions](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax releases M4, a 2.74T-parameter multimodal MoE model](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare commits to full post-quantum cryptography by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Raschka&\#x27;s Analysis Examines Open-Weight Model Gap](#item-tech-news-4) ⭐️ 8.0/10
5. [Eight tech giants back NIST post-quantum cryptography standards](#item-tech-news-5) ⭐️ 8.0/10
6. [Open European LLM Prelude 9B released under Apache 2.0](#item-tech-news-6) ⭐️ 7.0/10
7. [Tailscale v1.106 adds post-quantum key exchange to WireGuard](#item-tech-news-7) ⭐️ 7.0/10
8. [Science blog post argues against cancer cure hype, AI limits](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic opens Claude on-premises via AWS AI Factories](#item-tech-news-9) ⭐️ 7.0/10
10. [Alien Chat developers&\#x27; obscenity conviction upheld with expanded charge](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [CFTC proposes new rules for prediction market incentives, marketing](#item-finance-news-1) ⭐️ 7.0/10
2. [Trump Media borrows $450 million from crypto firms to repay debt](#item-finance-news-2) ⭐️ 7.0/10
3. [China proposes mandatory ethical standards for humanoid robots](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Superlogical&\#x27;s Rex is now generally available for AI agent sessions](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 8.0/10

Rex, a cross-platform tool for managing AI agent sessions, is now generally available to everyone. The tool uses a client-server architecture to let developers access agent sessions remotely across platforms, with Android, Windows, and Linux clients and Windows/Linux servers at 1.0 public availability, according to co-founder Mitchell Hashimoto. The launch drew strong community interest on Hacker News, with 457 points and 185 comments.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**「Background」** Rex is a terminal multiplexer built on libghostty, providing API-driven control for AI agents and persistent remote sessions, developed by Superlogical.

**「Impact」** For developers who need to reach agent sessions on cloud VMs without SSH or Tailscale, Rex does not yet close that gap; a commenter reported that a relay server would be needed, and the co-founder&\#x27;s FAQ did not address it.

**「Community Discussion」** Commenters questioned what Rex adds over existing tools like tmux or Ghostty, with one user saying they still didn&\#x27;t &\#x27;get it&\#x27; after trying it; co-founder Mitchell Hashimoto responded with FAQs. A separate user said they were uncomfortable trusting a non-open-source terminal with everything they type, and another reported that Rex still doesn&\#x27;t solve accessing sessions on a cloud Windows VM without SSH or Tailscale.

<details><summary>References</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/superlogical-launches-rex-to-bridge-ai-agents-and-remote-terminals">Superlogical Launches Rex to Bridge AI Agents and Remote ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#developer tools`, `#remote development`, `#terminal`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [MiniMax releases M4, a 2.74T-parameter multimodal MoE model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million token context window, per a December 3 technical report. The vendor claims top open-source performance on long-horizon coding and agent tasks, and reports 1,589 tokens per second single-chip decode throughput on Huawei&\#x27;s Ascend 950DT, with 100 tokens per second per user. The company also claims M4 on the 950DT delivers 3x the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300, despite the 950DT having only 50% of the HBM capacity and 13% of the compute. Model weights are not yet published, and these performance figures are vendor claims, not independently measured results.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts \(MoE\) models activate only a subset of their total parameters for each token, allowing very large parameter counts while keeping per-token inference cost bounded. MiniMax&\#x27;s M4 follows this architecture with 2.74 trillion total parameters and 660 billion active parameters per token, and is natively multimodal, meaning it handles text and other modalities in a single model rather than relying on separate components.

**「Impact」** Organizations serving open-weight models may see lower serving costs if MiniMax M4&\#x27;s vendor-reported throughput on Huawei&\#x27;s Ascend 950DT holds: the company claims 3× the throughput of Kimi K3.1 on NVIDIA GB300 at 100 tokens/s per user, despite the 950DT having only 50% of GB300&\#x27;s HBM capacity and 13% of its compute. The claim is vendor-reported and the model weights are not yet released, so deployment and independent verification are pending; a commenter also cautioned that prior MiniMax models \(M2, M3\) were overfit to benchmarks and did not hold up in real-world use, so users should benchmark M4 on their own tasks.

**「Community discussion」** One commenter cautions that MiniMax&\#x27;s M2 and M3 were &\#x27;heavily overfit to benchmarks&\#x27; and did not hold up in real-world use, urging caution with M4. Another highlights the vendor&\#x27;s claim that M4 on Huawei&\#x27;s 950DT delivers 3x the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300 despite the 950DT&\#x27;s lower HBM capacity and compute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>

</ul>
</details>

**Tags**: `#multimodal`, `#mixture-of-experts`, `#open-weights`, `#AI`, `#machine-learning`

---

<a id="item-tech-news-3"></a>
### [Cloudflare commits to full post-quantum cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced a plan to make its entire network post-quantum by 2027, under Project Quantum Leap. The commitment is a vendor plan rather than a shipped capability; no source content was available to confirm implementation details or specific algorithms. For Cloudflare customers and the broader web, this sets a target date for a major cryptographic transition, but the announcement alone does not establish that the transition is complete or that the chosen algorithms are secure.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to cryptographic algorithms designed to resist attacks from quantum computers, which would break current public-key systems like RSA and ECC.

**「Security concern for Cloudflare users」** Cloudflare&\#x27;s 2027 post-quantum deployment may not fully protect its users, as Anthropic&\#x27;s research has found theoretical attacks on ML-KEM and ML-DSA, algorithms central to the post-quantum transition, and weakened HAWK signatures. This creates a security and compatibility concern for organizations relying on Cloudflare&\#x27;s promised protection, suggesting that the transition alone may not suffice against AI-driven cryptanalysis.

**「Community Discussion」** Commenters questioned the framing: one argued that post-quantum algorithms are designed against quantum attacks like Shor&\#x27;s, not against AI-driven cryptanalysis, so the AI threat may not be addressed. Another urged non-Cloudflare users to take their own initiative to keep decentralization compatible with security, while a third suggested layering multiple algorithms as a hedge.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techspot.com/news/114764-anthropic-ai-found-crack-encryption-meant-survive-quantum.html">Anthropic says AI found a crack in the encryption meant to ...</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#TLS`, `#cryptography`

---

<a id="item-tech-news-4"></a>
### [Raschka&\#x27;s Analysis Examines Open-Weight Model Gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka&\#x27;s analysis examines how far open-weight models lag behind closed-weight counterparts, using concrete benchmark data to assess the gap across distillation, performance curves, and specific model comparisons. For AI/ML practitioners, the analysis provides a data-driven reference point for model selection, though it has sparked substantive community debate \(393 points, 321 comments\) about the gap&\#x27;s timeline and underlying dynamics, with commenters disputing the exact lag and the practical significance of benchmark differences.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight models are commonly benchmarked against proprietary frontier systems using aggregate indices such as the Artificial Analysis Progress Index, which tracks capability over time \(tool-2-2\). Raschka&\#x27;s earlier November 2026 analysis of the US-China open-weight feedback loop documented how open-weight releases build on each other, providing a baseline for the current gap measurement \(tool-2-3\). Independent benchmark comparisons have also tracked the open-versus-closed gap in points, price, and speed since September 2026 \(tool-2-1\).

**「Impact」** For developers, the analysis&\#x27;s practical implication is that open-weight models can be sufficient for many workloads at a fraction of the cost: one commenter reports using Deepseek Flash 1017 on a US provider with cache hits at roughly 100 million tokens per dollar, spending about $7 per month for continuous use and forgoing frontier model subscriptions for over six months.

**「Community Discussion」** Commenters dispute the gap&\#x27;s size and significance: one argues the true lag is 6-7 months based on comparisons with recent frontier models, while another contends open models keep pace despite asymmetrical information dynamics and that closed labs disproportionately benefit from open innovations such as GRPO from DeepSeek&\#x27;s R1 paper. A third dismisses the &\#x27;race&\#x27; framing, noting that older models remain adequate for many tasks with proper guardrails.

<details><summary>References</summary>
<ul>
<li><a href="https://www.benchleader.com/blog/2026-09-09-open-weights-vs-closed-models">Open weights vs closed LLMs in 2026: how far behind?</a></li>
<li><a href="https://zeli.app/story/50748168">Open-weight AI models trail the frontier · Hacker News | Zeli</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/us-china-open-weight-feedback-loop.html">The US-China Open-Weight Feedback Loop | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI performance gap`, `#model evaluation`, `#open source AI`

---

<a id="item-tech-news-5"></a>
### [Eight tech giants back NIST post-quantum cryptography standards](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly issued a statement supporting the US government&\#x27;s guidance to adopt NIST post-quantum cryptography \(PQC\) standards and accelerate migration. Cloudflare CEO Matthew Prince called the transition urgent, saying encrypted systems must move to post-quantum—or &\#x27;post-AI&\#x27;—standards. The statement follows a December 1 NSA advisory recommending immediate acceleration, with ML-DSA and ML-KEM as migration targets and 256-bit elliptic curves effectively excluded.

rss · Simon Willison · Dec 3, 05:06

**「Background」** Post-quantum cryptography is needed because future quantum computers could break current public-key algorithms such as RSA and elliptic curve cryptography. The NIST standards ML-KEM and ML-DSA are the designated migration targets. The NSA&\#x27;s December 1 advisory set the immediate steps: inventory cryptographic assets, upgrade TLS to 1.3, and enable compliant configurations.

**「Impact」** For organizations handling encrypted systems, the immediate consequence is a concrete checklist: inventory cryptographic assets, upgrade TLS to 1.3, and enable compliant configurations, with ML-DSA and ML-KEM as the target algorithms.

**Tags**: `#post-quantum cryptography`, `#encryption`, `#industry statement`, `#Cloudflare`, `#tech policy`

---

<a id="item-tech-news-6"></a>
### [Open European LLM Prelude 9B released under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

The Open European LLM project released Prelude 9B, a fully open-source language model, under Apache 2.0. The release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results. This gives researchers and developers a fully reproducible and publicly observable model development process.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** OpenEuroLLM is a European consortium, and Prelude 9B is its first dense, text-only base model. A model card for the base model appeared on Hugging Face in September 2026, and the December 3 announcement formalizes the full release of the base model, checkpoints, training data, code, and logs under Apache 2.0.

**「Impact」** The release provides full public observability into the training runs, allowing independent verification of the model&\#x27;s development process and its training data.

**「Community Discussion」** Commenters welcomed the full transparency, with armcat noting that the training and data prep code are fully open under Apache 2.0 and that training runs are publicly observable. smayokart cautioned that such initiatives often have limited impact and raised suspicion about European funding motives, while TobiasJacob argued that the signal of Europe trying to catch up may matter more than the model itself.

<details><summary>References</summary>
<ul>
<li>Prelude 9B: the first open model from OpenEuroLLM |… - TLDR</li>
<li>Prelude 9B open European model | daily.dev</li>
<li>openeurollm/prelude-base - Hugging Face</li>

</ul>
</details>

**Tags**: `#open source`, `#LLM`, `#European AI`, `#model release`, `#transparency`

---

<a id="item-tech-news-7"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 ships post-quantum key exchange in its WireGuard-based protocol, adding a quantum-resistant ephemeral key exchange to the handshake. The change protects against harvest-now-decrypt-later attacks for that exchange, but does not make all WireGuard security properties quantum-resistant; authentication still relies on classical curves, and man-in-the-middle attacks remain outside the scope of the new protection. Users upgrading to v1.106 gain this capability, though full quantum resistance for the protocol is not yet achieved.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Post-quantum cryptography \(PQC\) is designed to withstand key exchange attacks that could be possible from adversaries with access to quantum computers, which could break asymmetric cryptography \(tool-2-3\). WireGuard&\#x27;s Noise handshake traditionally relies on classical X25519 key exchange; Tailscale v1.106 adds a hybrid handshake pairing classical cryptography with ephemeral ML-KEM-768, allowing peers running v1.106 or later to automatically negotiate while older clients fall back cleanly \(tool-2-2\).

**「Impact」** For Tailscale users, upgrading to v1.106 provides quantum-resistant ephemeral key exchange, but authentication still relies on classical curves, so the protocol is not fully quantum-resistant; this means the new protection does not cover man-in-the-middle attacks or authentication compromise.

**「Community Discussion」** tptacek notes that the new exchange is quantum-resistant only for the ephemeral key exchange, not all WireGuard security properties, and that MITM is outside the scope of HNDL attacks. thadt adds that even Signal&\#x27;s PQXDH relies on X25519 for authentication, suggesting a broader transition period.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/6bv2fq9wvkq2bg6y95o0">Tailscale v1.106 ships post-quantum key exchange — AICrier</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#key exchange`

---

<a id="item-tech-news-8"></a>
### [Science blog post argues against cancer cure hype, AI limits](https://www.science.org/content/blog-post/stop-it-just-stop-it) ⭐️ 7.0/10

A Science blog post argues that promises of an imminent cancer cure rely on magical thinking, and that AI cannot overcome fundamental bottlenecks in clinical testing and funding. The post contends that the real constraint is not generating drug candidates but testing them in human subjects and paying for it. For AI practitioners and medical researchers, the argument reframes AI&\#x27;s role as limited by these bottlenecks rather than a solution to them.

hackernews · surprisetalk · Dec 3, 12:40 · [Discussion](https://news.ycombinator.com/item?id=50744748)

**「Background」** The post&\#x27;s critique echoes earlier optimism: in 2003, after the human genome project&\#x27;s completion, some institutions predicted cancer would be cured within years, according to a commenter. That prediction did not materialize, and the current AI-driven claims repeat a similar pattern of overpromising.

**「Impact」** The practical consequence for AI developers and medical researchers is that AI-driven drug discovery alone will not accelerate cures unless clinical testing capacity and funding are addressed.

**「Community Discussion」** Commenters disagree about the critique&\#x27;s fairness: Misdicorl argues the bottleneck is clinical testing and funding, not candidate generation, while duckqlz says the author mischaracterizes the 2003 optimism and that &\#x27;cure in Y years&\#x27; claims are funding grabs. Another commenter notes Anthropic is investing in biomedical research, suggesting the critique may not apply to all AI companies.

**Tags**: `#AI hype`, `#cancer research`, `#medical AI`, `#science communication`, `#funding`

---

<a id="item-tech-news-9"></a>
### [Anthropic opens Claude on-premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

On December 2, Anthropic announced that enterprises in approved regions can run Claude in their own data centers through AWS AI Factories, with model inference performed entirely on-premises and input/output data never leaving the facility. AWS builds and operates the dedicated infrastructure, while the enterprise supplies the data center, power, and cooling, and accesses Claude through Amazon Bedrock. The announcement covers approved regions; no general availability date or pricing was specified.

telegram · zaihuapd · Dec 3, 07:00

**「Background」** AWS AI Factories are dedicated, fully managed AI infrastructure that AWS builds and operates inside a customer&\#x27;s own data center, with the customer supplying the facility, power, and cooling. Claude is served through Amazon Bedrock, AWS&\#x27;s managed model-serving service, and this announcement marks the first time Claude inference can run directly inside a customer&\#x27;s own data center rather than in AWS&\#x27;s cloud.

**「Impact」** For enterprises in approved regions with data-residency or compliance constraints, this removes a key barrier to adopting Claude, but they must provide their own data center, power, and cooling and access the model through Amazon Bedrock.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://aimagazine.com/news/anthropic-aws-running-claude-on-aws-ai-factories">Anthropic &amp; AWS: Running Claude on AWS AI Factories</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AWS`, `#on-premises AI`, `#enterprise AI`, `#Claude`

---

<a id="item-tech-news-10"></a>
### [Alien Chat developers&\#x27; obscenity conviction upheld with expanded charge](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

On December 3, 2026, the Shanghai First Intermediate People&\#x27;s Court announced the second-instance verdict in China&\#x27;s first criminal case against AI service providers for obscene content, changing the charge against two developers of the AI companion app Alien Chat \(AC\) from &quot;producing&quot; to &quot;producing and disseminating&quot; obscene items for profit. The court affirmed the original sentences of four years and 1.5 years in prison, which were first imposed in September 2025. The case arose from users engaging in obscene conversations with AI agents in the app, and the ruling establishes a precedent for criminal liability of AI service providers.

telegram · zaihuapd · Dec 3, 10:33

**「Case background」** The case concerns Alien Chat \(AC\), an AI companion chat app whose users engaged in sexually explicit conversations with AI agents. In September 2025, a first-instance court convicted the two defendants of producing obscene items for profit, sentencing them to four years and one and a half years in prison; the appeal upheld those sentences while expanding the charge to include dissemination.

**「Impact on AI developers」** AI developers in China who operate companion or conversational apps now face criminal liability for both producing and disseminating obscene content generated through their services, as the Shanghai First Intermediate People&\#x27;s Court upheld the original sentences while expanding the charge. The case also highlights a concrete compliance requirement: the defendants connected Alien Chat to overseas large language models without completing security assessment and filing, and the court noted active guidance of users toward obscene interactions, so operators should verify regulatory filings and implement content moderation before launch.

<details><summary>References</summary>
<ul>
<li><a href="http://www.legaldaily.com.cn/IT/content/2026-01/15/content_9324569.html">国内首起AI服务提供者涉黄获刑案件二审__法治网</a></li>
<li><a href="https://www.toutiao.com/article/7595051443275448838/">国内首例AI涉黄案二审开庭 - 今日头条</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#legal precedent`, `#AI companion apps`, `#content moderation`, `#China tech policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CFTC proposes new rules for prediction market incentives, marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The CFTC proposed rules on Thursday that would require it to review prediction market incentive programs before they launch and hold exchanges responsible for third-party advertising, following concerns about misleading marketing. The proposal, which is open for public comment, would replace the current self-certification process for incentives.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** The proposal follows a June Wall Street Journal investigation that found Polymarket ran a misleading marketing campaign, and the CFTC said current rules are likely insufficient to address increased retail participation.

**「Impact」** If adopted, the rules would affect prediction market platforms such as Kalshi and Polymarket, which run extensive incentive and reward programs, by adding a pre-approval requirement and new marketing compliance obligations.

**Tags**: `#CFTC regulation`, `#prediction markets`, `#retail investor protection`, `#Polymarket`, `#Kalshi`

---

<a id="item-finance-news-2"></a>
### [Trump Media borrows $450 million from crypto firms to repay debt](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

Trump Media &amp; Technology Group borrowed $250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate, pledging bitcoin as collateral, to help repay $883.5 million in debt that investors demanded back by Nov. 30. The lenders were identified in a Wednesday securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media took on the debt in 2025 to fund cryptocurrency investments, and investors had the right to demand repayment on Nov. 30; both lenders are also major political donors, with Coinbase giving $57.8 million to candidates in the 2026 midterms and Blockchain.com giving $5 million to Trump&\#x27;s super PAC.

**「Impact」** The loans add regular interest payments Trump Media did not previously have and put some of its bitcoin holdings at risk if it fails to repay, while making two political donors creditors of a company majority-owned by the president.

**Tags**: `#Trump Media`, `#cryptocurrency`, `#corporate debt`, `#political donations`, `#regulation`

---

<a id="item-finance-news-3"></a>
### [China proposes mandatory ethical standards for humanoid robots](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) has proposed mandatory national ethical standards for humanoid robots that would prohibit the robots from inducing emotional dependence in users and require them to continuously identify themselves as robots while powered on. The draft, open for public comment, would also require users&\#x27; explicit consent before intimate physical contact and allow one-click shutdown of emotional mode.

telegram · zaihuapd · Dec 3, 13:04

**「Background」** The proposed standards, covering the robots&\#x27; full lifecycle, would also require encrypted storage of biometric data and irreversible deletion of all data when a robot is scrapped.

**Tags**: `#regulation`, `#humanoid robots`, `#MIIT`, `#technology policy`, `#China`

---