---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 43 items, 14 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 adds DeepSeek-V4.1, Kimi K3.1 Pro, CUDA 13.2, ROCm 10.1](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenRouter 2026 report: agent tokens hit 79%, open-weight share 78%](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp discloses security update for compromised CI systems and stolen release keys](#item-tech-news-3) ⭐️ 8.0/10
4. [Nano Banana 3 improves diagram accuracy and transparent image generation](#item-tech-news-4) ⭐️ 7.0/10
5. [Niantic&\#x27;s Vega: seamless city-scale 3D reconstruction from crowdsourced data](#item-tech-news-5) ⭐️ 7.0/10
6. [Essay argues against restricting LLM use in cryptography research](#item-tech-news-6) ⭐️ 7.0/10
7. [EU Chat Control 2.0 stalls after 7th trilogue ends without agreement](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare CLI \(cf\) 1.0 GA enables full dashboard-equivalent management](#item-tech-news-8) ⭐️ 7.0/10
9. [Earshot: 4-bit ONNX quantization enables browser-based real-time speech-to-text](#item-tech-news-9) ⭐️ 7.0/10
10. [US-China Commission Warns Chinese Hackers Stockpiling Encrypted Data for Quantum Decryption](#item-tech-news-10) ⭐️ 7.0/10
11. [ChatGPT launches dotmail, giving dot agent a dedicated email address](#item-tech-news-11) ⭐️ 7.0/10
12. [EU names AWS and Azure as DMA gatekeepers, six-month compliance deadline](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s industrial policy spending far exceeds U.S., CSIS report shows](#item-finance-news-1) ⭐️ 7.0/10
2. [China approves first gallium export to US since 2023](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 adds DeepSeek-V4.1, Kimi K3.1 Pro, CUDA 13.2, ROCm 10.1](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 is a major release with 1,709 commits from 571 contributors, adding end-to-end serving for Kimi K3.1 Pro, Tencent HY4/HY4 Flash, Thinking Machines Inkling 2, and DeepSeek-V4.1, plus NVIDIA Nemotron Shortcut and other models. The default Docker images and wheels now use Python 3.14, CUDA 13.2.1, and ROCm 10.1, with new NVIDIA decode/prefill speedups and AMD ROCm optimizations. Breaking changes include removal of Mamba1 models, the lm-format-enforcer structured-output backend, and several model families such as DBRX and TeleChat2/3, with legacy grpc\_server, api\_server, run\_batch, and TorchAO deprecated for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source high-throughput LLM inference engine used to serve large language models on GPUs. This release continues its regular cadence of adding support for new frontier models and hardware platforms, while also updating the default software stack.

**「Impact」** Users upgrading to v0.35.0 should expect the default CUDA build to move to CUDA 13.2.1 and release images to use Python 3.14, and should review the breaking changes: Mamba1 models, the lm-format-enforcer backend, and several model families \(DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, JinaEmbeddingsV5\) are removed, while legacy grpc\_server, api\_server, run\_batch, and the TorchAO quantization backend are deprecated for removal in v0.37.0.

**Tags**: `#vLLM`, `#LLM inference`, `#open source`, `#model support`, `#GPU optimization`

---

<a id="item-tech-news-2"></a>
### [OpenRouter 2026 report: agent tokens hit 79%, open-weight share 78%](https://openrouter.ai/state-of-ai/2026) ⭐️ 8.0/10

OpenRouter&\#x27;s 2026 State of AI report shows platform token volume grew from 5.4 trillion in the week of Dec 1, 2025 to 250 trillion in the last full week of November 2026. Agent API keys accounted for 79% of November tokens, up from 19% in December 2025, and open-weight models&\#x27; share rose from 31% to 78% over the same period. The report measures OpenRouter&\#x27;s own traffic, not the entire AI market, so these figures are a platform-level snapshot.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter&\#x27;s annual report tracks token consumption across models routed through its platform. The December 2025 week \(5.4 trillion tokens, 19% agent share\) serves as the baseline against which the 2026 figures are measured.

**「Impact」** For enterprises, the report&\#x27;s finding that 57% used more tokens in November than June while nearly a third saw spending fall means token volume is rising without proportional cost increases, so capacity planning should assume more agentic traffic at similar spend.

**「Community Discussion」** Commenters caution that OpenRouter is a small slice of the market: one notes global traffic is roughly 490 trillion tokens per day versus OpenRouter&\#x27;s 250 trillion per week, with most traffic still flowing through Anthropic and OpenAI. Another attributes part of the open-model token share to verbose Chinese models that repeatedly ping-pong tool calls, which may inflate open-weight usage.

**Tags**: `#AI`, `#machine-learning`, `#industry-report`, `#open-source`, `#enterprise`

---

<a id="item-tech-news-3"></a>
### [HashiCorp discloses security update for compromised CI systems and stolen release keys](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp has disclosed a security update \(HC SEC 2026-64\) addressing compromised CI systems and stolen release keys, following community reports of related attacks on multiple companies. The disclosure affects organizations using HashiCorp products and CI/CD pipelines, who should treat release keys and build artifacts as potentially compromised. The source item did not include the full advisory text, so specific remediation steps are not confirmed here.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s December 7, 2026 bulletin \(HCSEC-2026-64\) first disclosed unauthorized activity in its CI systems; the December 8 update confirms that bot accounts pushed secret-stealing workflows to 12 repositories, exposing the release signing keys for Vault and Terraform. The incident is a credential theft against HashiCorp&\#x27;s build and release pipeline, affecting the IBM-owned vendor behind Terraform, Vault, Consul, and Packer.

**「Terraform and Vault users at risk from stolen release keys」** Users of Terraform and Vault who rely on automatic upgrades are at risk of installing malicious releases, because stolen HashiCorp CI credentials and release keys could allow an attacker to sign and publish releases \(tool-3-1\). Aikido advises against automatic upgrades until HashiCorp confirms remediation \(tool-3-2\). The same attacker also hit other companies, including Gigasheet, which reported the same indicators of compromise, suggesting a broader supply-chain threat.

**「Community Discussion」** A commenter from Gigasheet reported their company was hit by the same attacker over Thanksgiving, sharing three matching indicators of compromise \(euploading\[.\]com, 147\[.\]161\[.\]246\[.\]254, 103\[.\]237\[.\]102\[.\]191\) and attacker-created logins at domains including northwind-traders\[.\]io and acme-logistics\[.\]net. Another commenter asked whether the frequency of major hacks will continue, while one sought audit playbooks for small companies.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://blog.ostorlab.co/hashicorp-ci-breach-signing-keys-hcsec-2026-64.html">HashiCorp CI Breach Exposes Release Signing Keys (HCSEC-2026-64)</a></li>
<li><a href="https://phoenix.security/hashicorp-ci-breach-hcsec-2026-64-release-signing-keys-stolen/">HashiCorp CI/CD Breach (No CVE, HCSEC-2026-64): Hijacked Bots ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://zeroday.mk/en/news/attacks/hashicorp-github-breach-stolen-secrets/">HashiCorp GitHub: Aikido on stolen secrets and keys</a></li>
<li><a href="https://audiotale.net/articles/hashicorp-release-keys-allegedly-stolen-via-github-bot-accounts-pin-terraform-an">HashiCorp release keys allegedly stolen via GitHub bot accounts: pin...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#HashiCorp`, `#CI/CD`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [Nano Banana 3 improves diagram accuracy and transparent image generation](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google&\#x27;s Nano Banana 3 image generation model, announced via a Gemini blog post, improves diagram accuracy and adds transparent image generation. Community testing on Hacker News found the model produced a coherent zipper-merge traffic diagram where earlier Nano Banana versions generated nonsensical scenes, and a Googler demonstrated transparent-image output combined with parallax scrolling for web design. A community-built head-to-head comparison app \(hn-nano-banana-vote.vercel.app\) pits Nano Banana 3 against 2.1 on 30 animal/action prompts, with one tester noting the new generation retains similar quirks to its predecessor. The release is an incremental model update rather than a paradigm shift, with transparent assets and diagram reliability as the concrete gains.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Background」** Nano Banana 3 is the latest release in Google&\#x27;s Nano Banana image generation model line, following Nano Banana 2.1. Earlier versions struggled with diagram accuracy, as one commenter reported that previous models produced chaotic scenes when asked for a zipper merge diagram. The new release aims to improve diagram generation and add transparent image support.

**「Impact on designers and developers」** For designers and developers, Nano Banana 3&\#x27;s layered transparent PNG and SVG output with hex color control means individual elements can be edited without regenerating the entire scene, and the API can output layered SVGs with live editable text. This directly addresses the background-removal pain point for game and interface asset creators, who can now get clean isolated images without post-processing. The Gemini app also gains a new gallery and custom styles, so the capability is available to consumers as well as API users.

**「Community Discussion」** Community testers reported mixed results: one built a head-to-head comparison app and found Nano Banana 3 retains similar quirks to 2.1, while another argued that clean, isolated transparent assets are more useful for game and interface work than photorealistic output. A third commenter preferred the reproducible AI-to-code \(Python/SVG/JS\) approach over generative image models.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/google-nano-banana-3-turns-194333605.html">Google’s Nano Banana 3 Turns Generated Images Into Editable ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/">Nano Banana 3 brings new image tools to Gemini - The Keyword</a></li>

</ul>
</details>

**Tags**: `#image generation`, `#Google Gemini`, `#Nano Banana`, `#AI models`, `#multimodal`

---

<a id="item-tech-news-5"></a>
### [Niantic&\#x27;s Vega: seamless city-scale 3D reconstruction from crowdsourced data](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic&\#x27;s Vega is a crowdsourced 3D reconstruction system that has produced a seamless, city-scale model of San Francisco, according to the project&\#x27;s demonstration. The system could support spatial computing, robotics, and gaming applications, but the technical details and novelty are not fully verified from the available information. The demonstration also raises concerns about data provenance and potential military use.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**「Background」** Niantic, the company behind location-based games such as Pokémon GO and Ingress, has long collected geospatial data from players&\#x27; mobile devices. Vega appears to build on this crowdsourced data collection, using the accumulated spatial information to create large-scale 3D reconstructions of cities.

**「Impact」** Niantic&\#x27;s Vega reconstructs city-scale 3D models more than 500× faster than prior methods, building a 15-billion-Gaussian splat of San Francisco in a weekend and generating visual positioning maps in seconds, which could enable real-time spatial computing, robotics, and gaming applications.

**「Community Discussion」** Commenters praised the seamless San Francisco reconstruction as a step toward real-time spatial computing and game LODs, with modeless calling it &quot;the turbocharged version of Google Earth I&\#x27;ve always wanted&quot; and cheschire hoping it could drive realistic world sims. Others raised concerns: Tepix noted that game players &quot;unknowingly contributed to AI models that will be used for military purposes,&quot; and s\_u\_d\_o questioned how Vega would handle real-time updates and robot-shared mapping.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial, Inc.</a></li>

</ul>
</details>

**Tags**: `#3D reconstruction`, `#spatial computing`, `#Niantic`, `#computer vision`, `#crowdsourced mapping`

---

<a id="item-tech-news-6"></a>
### [Essay argues against restricting LLM use in cryptography research](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

Security researcher Thomas Ptacek&\#x27;s essay &quot;Un cri de Cœur chiffré&quot; argues that restricting LLM usage for cryptography research is a mistake, framing such limits as harmful to legitimate research while failing to address real security risks. The essay, published on his University of Michigan page, has sparked a Hacker News debate \(310 points, 118 comments\) focused on whether such restrictions are practically feasible and whether they are temporary or permanent.

hackernews · tptacek · Dec 8, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50813672)

**「Background」** The debate follows OpenAI and Anthropic reporting that their researchers found cryptographic weaknesses behind the NSA warning, while NIST&\#x27;s post-quantum standards remain unaffected \(tool-1-2\). Earlier reporting also noted that Anthropic claimed 26% of AI R&amp;D work is now led by AI, and an ICML randomized study found substantial noncompliance when LLM use was restricted in peer review \(tool-1-3\).

**「Impact」** The practical consequence, as commenters note, is that such restrictions would be unenforceable: anyone can rent GPUs and run open-weight models that lag commercial models by only months, so the policy would burden legitimate researchers without stopping determined adversaries.

**「Community Discussion」** Commenters split on feasibility and intent: drnick1 argues restrictions are not practically feasible given GPU rental and open models, while s\_u\_d\_o suggests they may be temporary until institutions adopt stronger encryption, and aktuel contends restricting LLM use for anything a human can legally do is wrong.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>
<li><a href="https://www.lesswrong.com/posts/43yxfaejsrZi7cDff/ai-in-research-and-publishing-sep-2026">AI in research and publishing (Sep 2026) — LessWrong</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#LLM`, `#AI policy`, `#security research`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [EU Chat Control 2.0 stalls after 7th trilogue ends without agreement](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

The EU&\#x27;s 7th trilogue on Chat Control 2.0 ended without agreement, leaving Parliament and Council far apart and all EP groups defending their red lines; an 8th trilogue is expected. The analysis reports that the Council&\#x27;s own 2023 Legal Service analysis concluded detection orders aimed at all users of a service would amount to indiscriminate surveillance, and that Parliament&\#x27;s 2023 mandate allowed detection only against specific subjects with a judicial order. The proposal remains stalled rather than enacted, so the immediate effect is continued uncertainty for encryption, privacy, and digital-rights advocates.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「Background」** Chat Control is the EU&\#x27;s proposed regulation that would require messaging services to scan private communications for suspected child sexual abuse material. The current proposal, Chat Control 2.0, follows the Parliament&\#x27;s 2023 negotiating mandate, which restricted detection orders to specific subjects under judicial oversight, and the Council&\#x27;s own Legal Service analysis from the same year, which concluded that detection orders applied to all users would amount to indiscriminate surveillance. The 7th trilogue between Parliament and Council has just ended without agreement, with all Parliament groups defending those red lines.

**「Impact on EU users and developers」** Consequence: The 7th trilogue ended without agreement, so Chat Control 2.0 remains stalled but not dead; the Parliament&\#x27;s red lines—requiring judicial orders for targeted detection—are holding, and the Council&\#x27;s push for mass scanning continues. For EU citizens and developers, the immediate action is to contact the EP Trilogue Shadows \(key negotiators\) listed on fightchatcontrol.eu to shape the final text before the 8th trilogue; if the Council prevails, scanning could become mandatory on encrypted platforms.

**「Community discussion」** Commenters disagree on whether the stalemate is progress: one says the fight is working and urges continued pressure, while another asks which side is winning and a third calls the repeated attempts a &\#x27;ratchet&\#x27; that slowly builds stress until it breaks. A quoted former MEP calls the project &\#x27;a total surveillance machine,&\#x27; but the Council&\#x27;s 2023 legal analysis and Parliament&\#x27;s 2023 mandate are cited as evidence that indiscriminate detection orders were rejected.

<details><summary>References</summary>
<ul>
<li><a href="https://fightchatcontrol.eu/">Fight Chat Control - Protect Digital Privacy in the EU</a></li>
<li><a href="https://onehack.st/t/the-eu-just-made-it-illegal-to-scan-your-dms-big-tech-said-lol-nah/321043">The EU Just Made It Illegal to Scan Your DMs — Big Tech Said &#x27;LOL...</a></li>
<li><a href="https://www.patrick-breyer.de/en/leak-eu-interior-ministers-want-to-exempt-themselves-from-chat-control-bulk-scanning-of-private-messages/">Leak: EU interior ministers want to exempt themselves from chat ...</a></li>

</ul>
</details>

**Tags**: `#EU policy`, `#surveillance`, `#privacy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-8"></a>
### [Cloudflare CLI \(cf\) 1.0 GA enables full dashboard-equivalent management](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare&\#x27;s official CLI \(cf\) 1.0 is now generally available as of December 8, 2026, providing full dashboard-equivalent management from the command line. The release makes Cloudflare configurable by AI coding agents such as Claude Code. This is a shipped capability, not an announced plan.

hackernews · qainsights · Dec 8, 20:39 · [Discussion](https://news.ycombinator.com/item?id=50814250)

**「Background」** Cloudflare has historically required its web dashboard for full account and service configuration, with browser sign-in as the standard management path. The \`cf\` CLI 1.0 GA now provides a command-line alternative that the product manager says can perform every action previously requiring dashboard sign-in.

**「Impact」** For developers using AI coding agents, the CLI makes debugging easier with read-only tokens, but for infrastructure-as-code, commenters recommend Alchemy or the Terraform module.

**「Community discussion」** Commenters questioned whether the CLI merely wraps existing public APIs, with blakeashleyjr noting that anything the CLI can do could be done via the API; luisrudge recommended Alchemy for infrastructure-as-code, while ctmlr praised the Terraform module and the CLI&\#x27;s convenience over browser-based management.

**Tags**: `#cloudflare`, `#cli`, `#devops`, `#ai-agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-9"></a>
### [Earshot: 4-bit ONNX quantization enables browser-based real-time speech-to-text](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams ported Cohere&\#x27;s Transcript 2 Nano speech-to-text model to ONNX and quantized it to 4 bits using Opus 5.5, shrinking it from 933MB to roughly 290MB. The resulting model runs real-time transcription entirely in the browser, as demonstrated in a Hugging Face Spaces demo that loaded and transcribed successfully in Mobile Safari on an iPhone. This makes on-device speech-to-text practical in WebAssembly on mobile browsers, where the original 933MB model was too large to run comfortably.

rss · Simon Willison · Dec 8, 22:38

**「Background」** Simon Willison&\#x27;s December 7 report described getting Cohere Transcript 2 Nano working for real-time transcription on his Mac, but noted the 933MB model was too large to run comfortably in WebAssembly in a browser. Robert Wittams&\#x27; work addresses that limitation by porting the model to ONNX and quantizing it to 4 bits, shrinking it to roughly 290MB.

**「Impact」** Because the quantized model runs entirely in the browser, users can transcribe speech without uploading audio to a server, keeping recordings on-device. The working Mobile Safari demo shows this is now practical on iPhones, where the original 933MB model was too large for comfortable WebAssembly execution.

**Tags**: `#speech-to-text`, `#on-device AI`, `#model quantization`, `#WebAssembly`, `#browser`

---

<a id="item-tech-news-10"></a>
### [US-China Commission Warns Chinese Hackers Stockpiling Encrypted Data for Quantum Decryption](https://www.bloomberg.com/news/features/2026-12-08/ai-quantum-computing-discoveries-presents-threats-to-world-s-secrets) ⭐️ 7.0/10

The US-China Economic and Security Review Commission warned last month that Chinese hacker groups are stockpiling encrypted Western files — including weapons designs, biometric data, and intelligence personnel identities — that they cannot currently read but intend to decrypt once quantum computing matures. Bloomberg reports that AI models, quantum computing advances, and recent cybersecurity incidents have significantly shortened the timeline for organizations to harden their encryption against such &quot;harvest now, decrypt later&quot; attacks. The warning underscores the urgency of transitioning to post-quantum cryptography, though it reflects a government assessment rather than an independently confirmed breach.

telegram · zaihuapd · Dec 8, 09:23

**「Background」** The warning reflects a &\#x27;harvest now, decrypt later&\#x27; \(HNDL\) strategy, in which adversaries collect encrypted data today, betting that future quantum computers will break the public-key cryptography currently protecting it. This threat has driven a global push toward post-quantum cryptography, with standards bodies working to finalize quantum-resistant algorithms and organizations urged to migrate before quantum machines become practical.

**「Concrete migration roadmap now available」** Organizations now have a concrete, government-endorsed roadmap to counter the &\#x27;harvest now, decrypt later&\#x27; threat: NIST&\#x27;s finalized IR 8547 \(published Oct 27, 2026\) identifies existing quantum-vulnerable standards and the post-quantum digital signature and key-establishment schemes that products and services must transition to, with transition timelines and planning considerations. The report explicitly frames migration as urgent even before a cryptographically relevant quantum computer exists, because of the pressing threat — directly relevant to the long-lived data \(weapon designs, biometric records, intelligence personnel identities\) that the commission says Chinese hackers are stockpiling. For developers and security teams, this means prioritizing migration of such sensitive, long-lived data to post-quantum standards now, rather than waiting for quantum decryption to become feasible.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post-Quantum Cryptography Standards</a></li>

</ul>
</details>

**Tags**: `#quantum computing`, `#cybersecurity`, `#encryption`, `#AI`, `#geopolitics`

---

<a id="item-tech-news-11"></a>
### [ChatGPT launches dotmail, giving dot agent a dedicated email address](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

OpenAI&\#x27;s ChatGPT has launched dotmail, giving its dot agent a dedicated email address. Pro and Business users can send tasks to that address, forward messages, or CC dot into email threads, and dot completes the work and replies from its own mailbox. Enterprise access is currently in preview.

telegram · zaihuapd · Dec 9, 01:53

**「Background」** OpenAI&\#x27;s help center documents that a dot agent&\#x27;s email address can be set up from the dot&\#x27;s profile, with a welcome email sent to the address on the ChatGPT account that owns the dot. This builds on dot&\#x27;s existing role as a ChatGPT agent that can be assigned tasks and participate in email threads.

**「Impact」** For Pro and Business users, dotmail enables delegating email-based tasks directly to the agent without leaving the inbox, though Enterprise rollout remains limited to preview.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#ChatGPT`, `#email integration`, `#OpenAI`, `#productivity tools`

---

<a id="item-tech-news-12"></a>
### [EU names AWS and Azure as DMA gatekeepers, six-month compliance deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

On December 8, the European Commission designated Amazon Web Services and Microsoft Azure as &quot;gatekeepers&quot; under the Digital Markets Act, giving both six months to comply. Amazon called the finding factually and legally wrong and said it will appeal to the EU Court of Justice, while Microsoft argued regulators ignored Google Cloud and Gemini&\#x27;s growing strength. The Commission said the two are Europe&\#x27;s largest cloud providers and that enterprises depend on them heavily, making it difficult to switch to other suppliers.

telegram · zaihuapd · Dec 9, 02:53

**「Context」** The designation follows a preliminary finding in June that both companies should be subject to the DMA. Since the law took effect, seven companies have been formally designated as gatekeepers, including Alphabet, Apple, Amazon, Microsoft, Meta, ByteDance, and Booking, each facing sector-specific obligations such as opening app distribution or removing self-preferencing restrictions.

**「Consequences」** For enterprises running workloads on AWS or Azure in Europe, the designation means the Commission expects both providers to lower barriers and costs for customers migrating to other cloud services, directly addressing the high switching costs the regulator identified. Microsoft and Amazon&\#x27;s planned appeals could delay or alter these obligations, but the six-month compliance clock is now running.

**Tags**: `#欧盟`, `#数字市场法`, `#云计算`, `#监管`, `#AWS`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s industrial policy spending far exceeds U.S., CSIS report shows](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

China spent an estimated $5 trillion on industrial policy from 2019 to 2024, more than five times the $989.6 billion the U.S. spent over the same period, according to a CSIS report published Tuesday.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** The report comes as Washington has paired domestic manufacturing incentives with tighter export curbs, while Beijing has coordinated investment, universities and companies around strategic technologies.

**「Impact」** The gap is already reshaping corporate ties: German firms are seeking technology partnerships with Chinese companies, and Chinese firms such as Horizon Robotics are licensing technology abroad.

**Tags**: `#U.S.-China tech race`, `#industrial policy`, `#semiconductors`, `#economic policy`, `#China`

---

<a id="item-finance-news-2"></a>
### [China approves first gallium export to US since 2023](https://www.reuters.com/world/china/china-approves-first-us-gallium-shipment-since-2023-sources-say-2026-12-08/) ⭐️ 7.0/10

China has approved its first gallium export to the US since 2023, a shipment of less than 1 metric ton, according to three sources familiar with the matter. The approval came around the Trump-Xi meeting in Shenzhen last month, but it is unclear whether further batches have been approved.

telegram · zaihuapd · Dec 8, 13:42

**「Background」** China banned gallium exports to the US in December 2024 and suspended the ban in November 2025, but export data show no gallium metal has been shipped to the US since June 2023.

**Tags**: `#export controls`, `#gallium`, `#semiconductors`, `#US-China trade`, `#critical minerals`

---