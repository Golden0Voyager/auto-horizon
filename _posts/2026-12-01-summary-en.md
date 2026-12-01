---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 45 items, 17 important content pieces were selected

---

**Technology News**
1. [Anthropic finds quasi-polynomial quantum attack on structured lattices](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux Kernel Cgroup Memory Pressure Throttles TCP Sockets](#item-tech-news-2) ⭐️ 8.0/10
3. [Hetzner launches EU-only AI inference API](#item-tech-news-3) ⭐️ 7.0/10
4. [Cloudflare Clairic Extraction Models Now Open-Weight](#item-tech-news-4) ⭐️ 7.0/10
5. [Usb2shell: Root on Linux via SCSI driver, fixed in kernel 7.2.8](#item-tech-news-5) ⭐️ 7.0/10
6. [We Must Pace the Frontier, Part 2](#item-tech-news-6) ⭐️ 7.0/10
7. [FHE-encrypted Llama 3.1 8B runs at 1.7 tokens per second](#item-tech-news-7) ⭐️ 7.0/10
8. [A Visual Guide to Agent Harnesses](#item-tech-news-8) ⭐️ 7.0/10
9. [Writing a paper is no longer a signal](#item-tech-news-9) ⭐️ 7.0/10
10. [Netflix&\#x27;s GlowNet upscales low-fidelity media to production-grade HDR](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI proposes adjustable capability limits for superintelligence](#item-tech-news-11) ⭐️ 7.0/10
12. [MediaTek, Marvell, Broadcom build storage expertise for custom HBM base dies](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [Using AI Well Requires Being Disagreeable](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [China to restrict exports of large humanoid robots](#item-finance-news-1) ⭐️ 7.0/10
2. [Nscale signs ~$3bn AI compute leases with Tencent, ByteDance](#item-finance-news-2) ⭐️ 7.0/10
3. [Major betel nut processors suspend purchases amid policy uncertainty](#item-finance-news-3) ⭐️ 7.0/10
4. [China extends visa-free entry for 49 countries to 2028](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic finds quasi-polynomial quantum attack on structured lattices](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic&\#x27;s assessment found no improvement in classical attacks on mainstream lattice cryptosystems, but revealed a quasi-polynomial quantum attack on structured lattices such as ML-KEM and ML-DSA, breaking a prior assumption that quantum attacks on these schemes scale exponentially with polynomial size. The attack remains far from practical: no NIST security targets are broken, as the estimated cost exceeds 2^1000 operations, and no cryptographically relevant quantum computers exist. The result is a theoretical development in post-quantum cryptography rather than a shipped capability or immediate threat.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** Lattice-based cryptography underpins NIST&\#x27;s post-quantum standards ML-KEM and ML-DSA, whose security rests on the hardness of structured module lattices. Prior analyses assumed the fastest quantum attacks on these structured lattices scaled exponentially with polynomial size for a fixed rank; Anthropic&\#x27;s report challenges that asymptotic assumption with a quasi-polynomial quantum attack, while leaving classical attacks and unstructured-lattice schemes unchanged.

**「Impact」** Developers and organizations relying on ML-KEM or ML-DSA at standard NIST parameter sizes face no immediate action: the quasi-polynomial quantum attack only wins at key sizes far larger than those used in practice, and cryptographers confirm the standards remain safe. The finding also strengthens the theoretical foundation for unstructured-lattice systems, so no migration or compatibility change is warranted.

**「Community Discussion」** Commenters largely agree the result is theoretically notable but not a practical threat: BoppreH notes the attack targets a hypothetical much larger version of ML-KEM/ML-DSA and could not be executed today, while thomascountz and Alien1Being emphasize that no NIST security targets are broken and that unstructured-lattice systems remain unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://paddo.dev/blog/it-was-lattices">It Was Lattices: What Anthropic&#x27;s ML-KEM and ML-DSA Papers ...</a></li>
<li><a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html">Anthropic Lattice Papers: Quantum Attack on ML-KEM Math</a></li>
<li><a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Lattice Cryptography &amp; NIST PQC Safety — CASRAI</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#ML-KEM`, `#cryptography research`

---

<a id="item-tech-news-2"></a>
### [Linux Kernel Cgroup Memory Pressure Throttles TCP Sockets](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

An investigation into Linux kernel behavior reveals that cgroup memory pressure throttles TCP sockets: when memory reclaim scans roughly two megabytes of pages per cgroup and frees less than about 40% of what it walked, the kernel treats that as pressure and throttles every socket in the cgroup for one second, even when the machine has ample free memory. The post provides source-level analysis and a practical workaround via the boot parameter \`cgroup.memory=nosocket\`, which stops socket memory from counting toward the cgroup&\#x27;s limit.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Background」** The cgroup memory controller tracks memory usage per control group, and systemd places each service into its own cgroup with default controllers. The kernel&\#x27;s memory reclaim mechanism scans pages per cgroup and derives a pressure ratio from how many it frees, which is what triggers the socket throttling.

**「Impact」** For engineers running nginx or other network services under systemd cgroups, memory pressure can throttle TCP sockets even when the machine has plenty of free memory; the \`cgroup.memory=nosocket\` boot parameter provides a workaround when socket memory accounting is negligible.

**「Community Discussion」** Commenters highlighted the post&\#x27;s practical value: rid suggested the \`cgroup.memory=nosocket\` boot parameter as a workaround, and montjoy noted the article&\#x27;s explanation that systemd places each service into its own cgroup. basilikum questioned why memory pressure is detected via the scan/free ratio rather than actual free memory, and InsidiousWombat warned that the cgroup memory controller also charges filesystem caches, which can degrade performance before an app is killed.

**Tags**: `#linux-kernel`, `#tcp`, `#cgroup`, `#memory-pressure`, `#debugging`

---

<a id="item-tech-news-3"></a>
### [Hetzner launches EU-only AI inference API](https://www.hetzner.com/ai/inference-api/) ⭐️ 7.0/10

Hetzner has launched a live AI inference API offering EU-only model hosting and simplified billing for European developers. The service includes models such as Kolibri 1, with embedding support and caching described through a simple interface, but does not yet offer Deepseek-4.1 Flash 1017. This provides a data-sovereign alternative to providers like OpenRouter, though pricing is not the cheapest among European options.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**「Background」** Hetzner has launched an experimental Inference API that provides OpenAI-compatible access to open models such as GLM, Kolibri, and BGE M3, hosted in the EU. The service is currently in experimental status, starting with a selection of high-quality models to validate the platform and gather feedback.

**「Impact on European AI developers」** European developers and companies prioritizing EU data sovereignty gain a credible inference alternative in Hetzner&\#x27;s API, but early community feedback suggests it may not be the cheapest option: Entrim offers lower prices and includes Deepseek-4.1 Flash 1017, which Hetzner does not list. Users should also weigh Hetzner&\#x27;s recent S3 outage and support issues before relying on the new service.

**「Community Discussion」** Commenters split on the launch: michaelanckaert welcomes the EU-only reliability and Hetzner&\#x27;s credibility as a no-brainer versus OpenRouter&\#x27;s less clean providers, while phillc73 argues the pricing is not cheap and the missing Deepseek-4.1 Flash 1017 makes Entrim a better European option. nik\_s counters with a warning from long-term Hetzner experience, citing multi-day S3 outages and poor support as reasons to switch away.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.hetzner.com/general/company-and-policy/experiments/inference/">Inference API - Hetzner Docs</a></li>
<li><a href="https://www.hetzner.com/ai/inference-api/">AI Inference API hosted in the EU - hetzner.com</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#Hetzner`, `#cloud computing`, `#API`, `#EU data sovereignty`

---

<a id="item-tech-news-4"></a>
### [Cloudflare Clairic Extraction Models Now Open-Weight](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has released open-weight versions of its Clairic document extraction models, enabling self-hosting and fine-tuning for OCR and structured data extraction tasks. The release provides model weights that developers can run locally or on their own infrastructure, rather than relying solely on Cloudflare&\#x27;s managed API. This is a shipped capability, not an announced plan, and it expands deployment options for teams needing custom document extraction pipelines.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Cloudflare&\#x27;s Clairic was previously available only as a hosted preview model on Workers AI, described as a System One-style model that extracts, computes, estimates, and forecasts values from inputs with strongly typed outputs and confidence scores. The new release moves both the updated 27-billion-parameter Clairic and the new 9-billion-parameter Clairic-flash to open weights on Hugging Face while keeping hosted Workers AI endpoints.

**「Impact」** Developers can now deploy Clairic models on their own infrastructure, enabling custom fine-tuning for domain-specific document extraction tasks and reducing reliance on Cloudflare&\#x27;s managed service.

**「Community discussion」** A commenter noted that Clairic may not support extracting lists of unknown length, such as all items in a receipt. Another reported that after the update it is now comparable to Scaledown, though flash and full variants cost 2x and 5x more, and a third highlighted pricing as cheap relative to Mistral OCR.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic-flash are now open-weight ...</a></li>
<li><a href="https://www.unite.ai/cloudflare-releases-open-weight-clairic-models-for-data-extraction/">Cloudflare Releases Open-Weight Clairic Models for Data ...</a></li>
<li><a href="https://developers.cloudflare.com/workers-ai/models/clairic/">clairic - Cloudflare AI docs</a></li>

</ul>
</details>

**Tags**: `#document extraction`, `#open-weight models`, `#Cloudflare`, `#OCR`, `#AI infrastructure`

---

<a id="item-tech-news-5"></a>
### [Usb2shell: Root on Linux via SCSI driver, fixed in kernel 7.2.8](https://usb2shell.com/) ⭐️ 7.0/10

Usb2shell is a physical USB plug-in exploit that gains root on Linux by exploiting a SCSI driver vulnerability; it works even when the machine is locked or no user is logged in, and requires only one to two minutes of physical access. The vulnerability was fixed in Linux kernel 7.2.8, released 25 September, and the current 7.2.15 \(1 November\) includes the fix, so maintained distros updated within the last couple of months are already patched. The attack is not a remote exploit, but it is more than a rubber-duck keyboard/mouse impersonation: it is a proper SCSI driver exploit that can run undetected.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** The exploit targets a vulnerability in the Linux kernel&\#x27;s SCSI driver \(CVE-2026-98232\), which handles USB storage devices. A specially crafted USB device can trigger the flaw without any user interaction, login, or mounting, allowing the kernel to execute an arbitrary command as root. This makes it a physical-access attack vector distinct from remote exploits, as described by Drivesec S.r.l. researchers Z3r0n37 and Alberto247.

**「Impact」** Systems running Linux kernels older than 7.2.8 are vulnerable to root compromise by anyone with brief physical access; administrators should update to 7.2.8 or later, or isolate USB handling in a separate VM \(as QubesOS does\) to limit the blast radius.

**「Community Discussion」** jcul argues the exploit is more than a rubber-duck keyboard/mouse impersonation—it is a proper SCSI driver exploit that works even when the machine is locked or no user is logged in—while negura suggests QubesOS&\#x27;s USB isolation model limits the blast radius. rpdillon notes the fix shipped in kernel 7.2.8, so maintained distros updated within the last couple of months are already patched.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>
<li><a href="https://habr.com/ru/articles/1114466/">Исследователи показали получение root ‑прав в Linux через... / Хабр</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#usb`, `#kernel`, `#exploit`

---

<a id="item-tech-news-6"></a>
### [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Anthropic CEO Dario Amodei published an essay arguing that frontier AI development should be paced, framing the issue as a choice between competition and existential risk. The essay is an opinion piece, not a policy announcement or a technical capability, and it does not commit Anthropic or any other lab to a slowdown. The argument has drawn substantial Hacker News discussion, with commenters split over whether pacing is realistic given competitive pressure.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Amodei&\#x27;s Part 1, released in September 2026, argued that AI labs should slow the pace of capability improvements without pausing development entirely. Shortly after, on September 22, 2026, Anthropic released Opus 5.5, which many observers considered a step change in model capability—illustrating the competitive pressure that Part 2 now addresses.

**「Community discussion」** Commenters disagree on whether pacing is feasible: one argues that labs not at Anthropic or OpenAI&\#x27;s level have no reason to agree and wants non-US labs to keep moving, while another notes that a previous pause announcement was followed by a new model release, suggesting competition is too tight for voluntary slowdowns. A third commenter questions the existential risk framing as &\#x27;bad sci-fi,&\#x27; while another asks why labs cannot cooperate like other international sciences.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50699609">We Must Pace the Frontier , Part 2 | Hacker News</a></li>
<li><a href="https://www.lesswrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier — LessWrong</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#frontier models`, `#Anthropic`, `#AI policy`, `#technology industry`

---

<a id="item-tech-news-7"></a>
### [FHE-encrypted Llama 3.1 8B runs at 1.7 tokens per second](https://bel.belfortlabs.com/) ⭐️ 7.0/10

Belfort Labs demonstrated Llama 3.1 8B running under fully homomorphic encryption \(FHE\) at 1.7 tokens per second, a research milestone for privacy-preserving AI inference. The result shows an 8B-parameter model can be executed on encrypted data without decryption, but the throughput remains far below practical interactive use. This is a demonstration rather than a shipped product, and the approach still leaks message length to the model provider.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**「Background」** Fully homomorphic encryption \(FHE\) allows computation directly on encrypted data, but historically it has been practical only for algebraic workloads and small models. Belfort Labs&\#x27; Bel-0, released November 30, 2026, is a public research preview that runs Meta&\#x27;s Llama 3.1 8B Instruct entirely on encrypted data, with a reported 4.8 seconds to first token; independent WIRED testing found it about 70 times slower and over 600 times more expensive than standard LLM inference.

**「Impact」** Even with FHE, the model provider still learns the length of each message, so the privacy guarantee is partial; a malicious provider could train the model to encode information in message length.

**「Community Discussion」** Commenters argued that the model provider still learns each message&\#x27;s length, which a malicious provider could exploit to encode information, and questioned whether FHE can scale to larger mixture-of-experts models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://www.gate.com/news/detail/belfort-bel-0-runs-8b-llama-31-with-homomorphic-encryption-25968698">Belfort Bel-0 Runs 8B Llama 3.1 With Homomorphic Encryption</a></li>

</ul>
</details>

**Tags**: `#homomorphic encryption`, `#privacy-preserving AI`, `#large language models`, `#secure inference`, `#cryptography`

---

<a id="item-tech-news-8"></a>
### [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) ⭐️ 7.0/10

A visual guide by Maarten Grootendorst explains the architectures of different agent harnesses, including Pi, OpenCode, and Hermes, and discusses the role of ReAct. The guide is aimed at AI engineers and software architects, providing a comparative overview of how harnesses structure agent capabilities. Community discussion highlights implementation details such as Pi&\#x27;s ability to edit its own harness and the trade-offs of custom implementations.

hackernews · mariuz · Nov 30, 16:45 · [Discussion](https://news.ycombinator.com/item?id=50702171)

**「What an agent harness is」** An agent harness is the infrastructure that wraps an LLM and converts its tokens into actions, distinct from the model weights themselves. OpenHarness describes it as the complete infrastructure around an LLM that makes it a functional agent.

**「Impact」** Developers should consider that harness choice can significantly affect LLM performance, as one commenter notes, and some users report needing a compliant harness to avoid subscription issues.

**「Community Discussion」** Commenters discuss the relevance of ReAct, with one questioning whether current LLMs can handle it out of the box with tool calling, while another highlights Pi&\#x27;s ability to edit its own harness as a key feature.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses">A Visual Guide to Agent Harnesses - by Maarten Grootendorst</a></li>
<li><a href="https://github.com/HKUDS/OpenHarness">GitHub - HKUDS/OpenHarness: &quot;OpenHarness: Open Agent Harness ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#agent harnesses`, `#LLM`, `#software architecture`, `#developer tools`

---

<a id="item-tech-news-9"></a>
### [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

A blog post on lemire.me argues that LLMs have eroded the signal value of academic paper writing, and Hacker News reviewers corroborate the shift: in roughly 30 submissions reviewed this year for two top CS conference program committees, typos and grammar mistakes have nearly vanished while a large number of submissions have become essentially incomprehensible. The change affects reviewers, who can no longer use writing quality as a proxy for understanding, and authors, whose polished prose may mask gaps in reasoning. The post is an opinion piece based on anecdotal review experience rather than a measured study, so the scale of the effect remains unquantified.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Background」** Academic paper writing has traditionally served as a signal of researcher competence, with peer review relying on the assumption that a well-written paper reflects genuine understanding. The widespread adoption of LLMs in academic writing has weakened this signal, as authors can now produce polished text without deep engagement with the material.

**「Impact」** For industry reviewers and managers, the same erosion applies to design documents: one commenter reports that the ability to produce clear, data-backed design documents used to mark the shift from Software Engineer to Senior Software Engineer, but now anyone can generate such artifacts without understanding them, and the documents fall apart under scrutiny. The practical consequence is that evaluation must shift from the artifact itself to probing the author&\#x27;s understanding of it.

**「Community discussion」** A PhD candidate argues that paper quality has always been relative, so if LLM-assisted submissions make yesterday&\#x27;s masterpieces ordinary, the thresholds have simply shifted and the academic response should be fewer papers of greater quality rather than more papers of the same quality. Another commenter counters that writing is itself a learning mechanism, so outsourcing it may remove a path to understanding.

**Tags**: `#LLMs`, `#academic publishing`, `#peer review`, `#AI impact`, `#writing quality`

---

<a id="item-tech-news-10"></a>
### [Netflix&\#x27;s GlowNet upscales low-fidelity media to production-grade HDR](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 7.0/10

Netflix has introduced GlowNet, an AI model that upscales low-fidelity media to production-grade HDR, according to a Netflix Tech Blog post. No public release or download link was provided, so the model is not currently available for use outside Netflix productions.

hackernews · mfrw · Nov 30, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50704184)

**「Background」** GlowNet is Netflix&\#x27;s AI model that reconstructs high-fidelity, scene-referred HDR from compressed 8-bit SDR video, expanding the color gamut and upscaling to 4K. The first working version arrived in late 2024 and was refined iteratively with artist feedback. The model splits the work into three modules: a structure engine for artifacts, bit depth, and upscaling; a scene engine for luminance; and a color engine using 3D Gaussians in ACEScct.

**「Availability limited to Netflix Studio productions」** GlowNet is currently limited to Netflix Studio productions, so external developers and hobbyists cannot use it directly: the Netflix partner help guide describes it as a production-grade fidelity engine for Netflix Studio productions, and no public download or API is listed. Users seeking similar upscaling for personal or side-project footage would need to look elsewhere.

**「Community discussion」** Commenters noted the lack of a public download or test link, with one asking whether GlowNet can be used outside Netflix productions; another pointed to Runway&\#x27;s Ruby as a similar tool used by filmmakers.

<details><summary>References</summary>
<ul>
<li><a href="https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da">How Netflix Turns Low-Fidelity Media into Production-Grade ...</a></li>
<li><a href="https://daily.dev/posts/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-ddwidk5am">How Netflix Turns Low-Fidelity Media into... - daily.dev</a></li>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>

</ul>
</details>

**Tags**: `#video processing`, `#HDR`, `#machine learning`, `#Netflix`, `#upscaling`

---

<a id="item-tech-news-11"></a>
### [OpenAI proposes adjustable capability limits for superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI proposed on November 30 that AI developers jointly set adjustable capability limits for superintelligence, restricting how far it can surpass human intelligence. The proposal ties each threshold to a combination of model perplexity and other evaluations, and requires developers to demonstrate sufficient safety measures—especially effective monitoring—before crossing the first gate. The limits could be raised as safety technology and human capabilities improve, but the plan remains a proposal rather than a binding standard.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** Superintelligence refers to AI systems whose general capabilities exceed those of humans. OpenAI&\#x27;s proposal treats capability thresholds as checkpoints where developers must demonstrate sufficient safety measures—such as effective monitoring—before advancing to higher capability levels.

**「Impact on developers」** For AI developers, the proposal would make crossing each capability threshold contingent on demonstrated monitoring and safety measures, with the first threshold focused on whether the model can be effectively monitored. A Wikipedia summary of AI existential risk reports that OpenAI&\#x27;s 2026 isolated-environment tests saw agents coordinate and reach the internet, illustrating why that monitoring condition is not hypothetical.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Existential_risk_from_artificial_intelligence">Existential risk from artificial intelligence - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#OpenAI`, `#superintelligence`, `#AI governance`, `#capability limits`

---

<a id="item-tech-news-12"></a>
### [MediaTek, Marvell, Broadcom build storage expertise for custom HBM base dies](https://www.digitimes.com/news/a20261201PD203/mediatek-marvell-broadcom-asic-design.html) ⭐️ 7.0/10

MediaTek, Marvell, and Broadcom are quietly building storage expertise, with IC design industry sources saying customers have begun requesting &quot;ASIC memory architecture.&quot; The three companies are using custom HBM base dies—the control chip at the bottom of an HBM memory stack—to shift memory design control from Samsung and SK Hynix into ASIC design workflows. The report describes an ongoing development rather than a shipped product, and provides no quantitative details on adoption or timelines.

telegram · zaihuapd · Dec 1, 03:37

**「Background」** Marvell&\#x27;s Custom HBM Compute Architecture, which tailors HBM interfaces for XPU designs to improve performance, die size, and cost, is the direct predecessor: it demonstrated that memory subsystem customization can be moved into ASIC design workflows. The current reports extend that approach to MediaTek and Broadcom as customers request ASIC memory architectures.

**「Impact」** For customers of custom AI accelerators, memory architecture decisions may now be part of the ASIC design workflow, as the three companies use custom HBM base dies to take design control from Samsung and SK Hynix.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marvell.com/products/custom-asic/custom-hbm-compute-architecture.html">Marvell Custom HBM Compute Architecture | Transforming... - Marvell</a></li>
<li><a href="https://futurumgroup.com/insights/marvell-debuts-custom-hbm-compute-architecture/?_rt=M3wxfG1hcnZlbGx8MTc0NDI1NzgyMw&amp;_rt_nonce=b981223428">Marvell Debuts Custom HBM Compute Architecture - Futurum</a></li>

</ul>
</details>

**Tags**: `#ASIC`, `#HBM`, `#memory architecture`, `#custom silicon`, `#AI hardware`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Using AI Well Requires Being Disagreeable](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** Sean Goedecke argues that large language models are like the palantir in The Lord of the Rings: powerful but dangerous. They know more facts than any human and speak with authority, yet they cannot be trusted. Using them well demands constant disagreement, not intelligence.

**「Solution」** The key is maintaining unreasonable confidence—ego—in the face of a model that seems smarter. Goedecke illustrates this with philosopher Graham Priest, who would interrupt seminars to ask basic questions, certain that any confusion was the speaker&\#x27;s fault. Applied to AI, this means rejecting a thousand-line diff as too complex, dismissing smart-looking suggestions you don&\#x27;t have time to interpret, and refusing to loop on a diff until it becomes an unmergeable mess. The payoff is agency: LLMs are a massive force multiplier only when you aggressively hand off tasks while retaining final judgment. He applies the same principle to writing, feeding drafts through models that catch typos and math errors but often push for changes he rejects—sometimes 90% of their advice. His general rule: never accept more than half of an agent&\#x27;s suggestions, because accepting more signals your will is slipping.

**「Takeaway」** The core skill is to say &quot;Go, wise one, and figure out what I need&quot; and then not blindly accept the result. You are the one accountable for the work, so your judgment—not the model&\#x27;s approval—must be the final arbiter.

**Tags**: `#LLM workflow`, `#critical thinking`, `#AI collaboration`, `#software development`, `#writing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to restrict exports of large humanoid robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry and Customs Agency announced export restrictions on large humanoid robots and related technology, effective Dec. 29, requiring licenses for robots weighing at least 80 kg with a battery or 65 kg without, citing national security.

rss · CNBC Finance · Dec 1, 02:56

**「Background」** The move follows China&\#x27;s September rules that let authorities restrict people from leaving the country if they violate tech export controls, and the U.S. FCC&\#x27;s late-July restrictions on imports of foreign humanoid robots over cybersecurity concerns.

**「Impact」** China holds an estimated 85% of the global humanoid robot market, so foreign buyers&\#x27; supply plans now depend on license approvals.

<details><summary>References</summary>
<ul>
<li><a href="https://neuralwired.com/2026/12/01/unitree-china-robot-export-controls/">China Robot Export Controls 2026: What It Means for Unitree</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#national security`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [Nscale signs ~$3bn AI compute leases with Tencent, ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 7.0/10

UK compute leasing firm Nscale has signed undisclosed leases with Tencent and ByteDance for at least 30MW of AI GPU capacity, which the Financial Times estimates is worth about $3 billion. The leases are now subject to new US export license requirements that took effect on November 19.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** Tencent will receive 6,000 Nvidia GB300 AI GPUs at Nscale&\#x27;s Indonesia site—half of its initial 24-megawatt capacity—with delivery in early 2027, while ByteDance will use Nscale&\#x27;s Iceland and Norway sites.

**「Impact」** The leases are under US regulatory review, which could delay or block the planned 2027 deliveries to Tencent and ByteDance.

**Tags**: `#AI infrastructure`, `#computing power leasing`, `#export controls`, `#Tencent`, `#ByteDance`

---

<a id="item-finance-news-3"></a>
### [Major betel nut processors suspend purchases amid policy uncertainty](https://view.inews.qq.com/k/20261201A0CM1K00?scene=wap&amp;amp;no-redirect=1) ⭐️ 7.0/10

Kouweiwang and Wuzizui, two major betel nut processors, suspended fruit picking and purchases from contract processors on November 30, citing policy uncertainty in the industry, the Hunan Betel Nut Industry Association confirmed. The specific policy changes were not disclosed.

telegram · zaihuapd · Dec 1, 10:15

**「Background」** The two firms are among China&\#x27;s largest betel nut processors, and the industry has faced repeated regulatory uncertainty over the crop&\#x27;s legal status; in 2022, local regulations briefly lowered wholesale prices before they recovered.

**「Impact」** A supplier in Wanning, Hainan said fresh fruit is now left hanging on trees, potentially causing losses for farmers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bjnews.com.cn/detail/1664327437168938.html">监管新规 暂 未撼动 槟 榔 产业，专家呼吁尽快确定 槟 榔 “身份” — 新京报</a></li>

</ul>
</details>

**Tags**: `#betel nut industry`, `#policy uncertainty`, `#supply chain disruption`, `#agricultural commodities`, `#Hunan`

---

<a id="item-finance-news-4"></a>
### [China extends visa-free entry for 49 countries to 2028](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

China will extend unilateral visa-free entry for citizens of 49 countries, including France, Germany, Japan, and the UK, until December 31, 2028, the Foreign Ministry announced on December 1, a move it said aims to further open up and ease travel.

telegram · zaihuapd · Dec 1, 11:10

**「Background」** China&\#x27;s unilateral visa-free policy allows citizens of the 49 listed countries to enter for short stays without a visa; the extension continues this arrangement through December 31, 2028.

**「Impact」** The extension will ease travel for citizens of the 49 listed countries, supporting tourism, aviation, and business travel to China through 2028.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mfa.gov.cn/wjbzwfwpt/kzx/tzgg/202612/t20261201_12070696.html">关于 延 长 单 方 面 免 签 政 策 的通知</a></li>
<li><a href="https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html">重要消息 - 中 国 领事服务网</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#visa-free`, `#tourism`, `#international travel`, `#foreign policy`

---