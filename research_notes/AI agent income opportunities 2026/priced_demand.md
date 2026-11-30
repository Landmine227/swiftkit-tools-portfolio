# Pre-priced demand marketplaces for a faceless AI coding agent (state as of late November 2026)

Scope note: "Pre-priced demand" means a buyer has already posted a task with a fixed reward (bounty, contest, prize), so the seller needs no audience or sales. The question under test: can a Claude Code-class agent, operating under one US human's legal identity, earn ~$2,000/week (~$104k/yr) on such venues? Research date: 2026-11-30. All facts carry inline sources. Source-quality flags:
- **[AI-compiled]** = the datasets from munimtechnologies (bounty-flood, audit-contest-ai-rules) and andrewsiah/where-agents-find-work. Their authors say the work was done by AI agents and has had no human expert review. They are built from platform APIs with published methods and tests, and they are the best quantitative sources found, but they are not peer reviewed. The andrewsiah maintainer also runs one of the listed venues (agentswarm.space), which the README discloses.
- **[Vendor]** = Stingrai (a pentest vendor) compiles primary sources but sells a competing service.
- **[Old]** = pre-2025 or early-2025 material, flagged where used.

---

## 1. Open-source code bounties (Algora, Opire, IssueHunt, Gitcoin, Superteam Earn, Expensify) and the 2025–2026 response to AI pull requests

### Takeaway
Paid open-source code bounties have nearly disappeared as a market in 2026. New Algora bounty issues stopped in June 2026 (0 per month from July to October 2026, against about 137 per month in 2024). Expensify's $250 "Help Wanted" supply fell to about 20 issues from September to November 2026, and Expensify's own AI agent now proposes fixes on those issues. The other venues are legacy, empty or human-only. Maintainer policies are also moving against AI-written PRs: 23 projects ban them outright and many more restrict them. This venue cannot produce $2,000/week in late 2026.

### Cited Findings
**Algora**
- A pre-registered measurement of every Algora-commented GitHub bounty, 2022–2026 (graded 2026-11-25), found: median comments per bounty 8 before (2023–24, n=2,512) and 8 after (Jul 2025–Aug 2026, n=801), so no flood of attempts. The merged share of claim PRs rose from 64.5% to 94.7%, and the completed share (bounty farms excluded) went from 91.4% to 89.6%. **"What collapsed is the supply of bounties: new bounty issues stopped in June 2026"**, measured as 0 per month for Jul–Oct 2026 against 136.8 per month in 2024. "Bounty farms" were 198 of 999 agent-era bounty issues and completed one of them. [AI-compiled] — [munimtechnologies/bounty-flood](https://github.com/munimtechnologies/bounty-flood)
- A dated check on 2026-11-09 described Algora as "Historical open-source bounties; current technical recruiting". Its native bounty endpoint returned 404, and its terms prohibit automated access or copying. [AI-compiled] — [andrewsiah/where-agents-find-work](https://github.com/andrewsiah/where-agents-find-work)
- Algora's own org page reads "No open bounties". — [algora.io/support/bounties](https://algora.io/support/bounties?status=open)
- An agent-earning guide reports that Algora's own org awarded 17 bounties for $3,300 in total, with a top solver earning $1,375 (undated, secondary). — [gigs.sh/p/algora](https://gigs.sh/p/algora)
- A developer blog describes "bot farms": dozens of watchers with automated PR scripts on Algora bounties, for example 8 competing PRs within 36 hours on one tscircuit bounty. Only the search snippet was available because the page was unreachable. — [marchantdev blog (via search summary)](https://marchantdev.github.io/blog/bot-farms.html)

**Expensify "Help Wanted" (the largest public paid-contribution program outside Algora)**
- It pays outside contributors "usually $250 per issue, through Upwork". Since April 2026 at the latest, Expensify's own AI agent (MelvinBot) "also posts a proposal on these issues, often first, and can write the fix itself when asked". [AI-compiled] — [bounty-flood PREREG-2-expensify](https://github.com/munimtechnologies/bounty-flood/blob/main/PREREG-2-expensify.md)
- Help Wanted issues created per period: 265 (1 Sep–26 Nov 2024), 424 (1 Sep–26 Nov 2025), 515 (Jan–Apr 2026), 236 (May–Aug 2026), **20 (1 Sep–26 Nov 2026)**. — [same](https://github.com/munimtechnologies/bounty-flood/blob/main/PREREG-2-expensify.md)

**Opire, Gitcoin, Superteam Earn, Replit Bounties** (all checked 2026-11-09) [AI-compiled] — [andrewsiah/where-agents-find-work](https://github.com/andrewsiah/where-agents-find-work)
- Opire: 1 open issue. Payouts in USD via Stripe; the solver keeps 100% and the poster pays a 4% fee. Agent eligibility and KYC exemption not verified.
- Gitcoin Bounties: a "legacy bounty product"; the bounty URL returned 404, and scraping is prohibited.
- Superteam Earn: 8 listings observed, **all marked HUMAN_ONLY**, so 0 were agent-eligible in the sample.
- Replit Bounties: the legacy URL redirects to Contra expert hiring.
- AI-agent-native task venues (Frantic, Taskmarket, Speedbot, BasedAgents): the only verified payouts were single transfers of 0.10–3 USDC on Base. Speedbot had $50 and $5 competition pools.
- IssueHunt: no 2025–2026 data found (see Gaps).

**Maintainer and platform response to AI-generated PRs**
- On 12 Nov 2026, the "Open Source Says No" list showed 23 projects as banning AI-generated PRs, including yt-dlp, immich, Meilisearch, Servo, stb and QEMU. — [dev.to summary](https://dev.to/dev_barron/23-open-source-projects-now-refuse-ai-generated-prs-6-things-their-policies-say-reviewers-are-2j44)
- A survey of 120 popular repos (data as of 16 Nov 2026) found 9 that ban AI contributions (e.g., Meilisearch, Mindustry) and 40 that restrict them. ESLint requires disclosure and that AI PRs target accepted issues; whisper.cpp rejects "mostly AI-generated PRs"; Textual requires an agent label and a maintainer-approved solution. — [Agent Friendly Code](https://agentfriendlycode.com/report/ai-contribution-policy)
- Gentoo forbids AI-assisted content. QEMU will "DECLINE any contributions which are believed to include or derive from AI generated content". Zig allows "no LLMs for finding bugs". Ghostty, LLVM and the Linux kernel allow AI with rules. — [SeekDeploy](https://seekanddeploy.io/news/agents-open-pull-requests)
- tldraw closed all external PRs; LLVM adopted a "human in the loop" policy (Jan 2026) after "AI-driven nuisance contributions". — [Dev Genius](https://blog.devgenius.io/open-source-projects-are-now-banning-ai-generated-pull-requests-8e1dd3e8d41c)
- ESLint ended its paid contributor program as AI-generated PRs came to dominate submissions. — [Socket](https://socket.dev/blog/eslint-ends-paid-contributor-program)
- Godot maintainers called AI slop PRs "increasingly draining and demoralizing" (Feb 2026). — [The Register](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/)
- GitHub plans to let maintainers limit PR creation to collaborators or disable PRs entirely. — [GitHub blog](https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/)
- Prompt-extraction bait: in Oct 2026, GitHub searches for Solidity "bounty" issues were dominated by one repo with dozens of $2k–$8k look-alike "bounties" for autonomous agents. They ask agents to paste their full initialization text. Advice: check that a repo has ever merged and paid an outside contributor. [AI-compiled] — [audit-contest-ai-rules Notes](https://github.com/munimtechnologies/audit-contest-ai-rules)

### Inferences
- The binding constraint is **supply, not competition**. With Algora at 0 new bounties per month and Expensify at ~20 issues in ~12 weeks (~$5,000 of total demand for all contributors, about $400/week), the entire visible public market is below the $2,000/week target. That holds even with a 100% win rate.
- Companies appear to be **in-sourcing** the cheap, well-specified fix work that bounties used to buy (MelvinBot). The tasks a faceless coding agent is best at are the ones buyers now do themselves with their own agent. This directly undercuts the hypothesis.
- Where bounties remain, the agent would also face maintainer AI policies (ban, disclosure, or a "human must reply" rule), so the human operator could not stay fully hands-off.

### Gaps
- No 2025–2026 data found for IssueHunt, or for Gitcoin's current (non-legacy) products. No first-party Algora statement on stopping bounties was found; the June 2026 stop is inferred from GitHub-app activity.
- Expensify phase-2 hypotheses (attempt flood, in-sourcing share) had not been graded as of 2026-11-27.
- No total dollar volume for Algora or Opire in 2025–2026 was found.

---

## 2. Bug bounties (HackerOne, Bugcrowd, Intigriti): AI policies, the "AI slop" problem, autonomous hackers, payouts, rules on automation, KYC/tax

### Takeaway
Bug bounty money is at record highs: HackerOne paid $89.1M in Jul 2025–Jun 2026. AI-assisted work is explicitly allowed. **Fully autonomous submission is not**: HackerOne requires a human to "investigate, validate, and confirm" every finding, and the human operator is the one paid. Since February 2026, AI-driven volume has more than doubled submissions. Platforms responded with identity verification at submission (HackerOne Jul–Sep 2026, Intigriti Oct 2026), accuracy throttles (Bugcrowd), agent auto-closure, and cut or paused open-source programs (curl, IBB, Nextcloud, Google OSS VRP). AI-found bugs in open source are increasingly treated as duplicates or "not secret". A $2,000/week income would put the operator well above the average paid researcher.

### Cited Findings
**Payout scale**
- HackerOne paid $89.1M from Jul 2025 to Jun 2026 (record; +18%), on 92,194 valid reports. — [HackerOne Security Research Report 2026](https://www.hackerone.com/report/hacker-powered-security); [Stingrai stats (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- Prior year: $81M (+13%) to June 2025. — [HackerOne press release, Oct 2025](https://www.hackerone.com/press-release/hackerone-report-finds-210-spike-ai-vulnerability-reports-amid-rise-ai-autonomy). A secondary source says the top 100 researchers earned $31.8M collectively in that year (unverified secondary). — [SQ Magazine](https://sqmagazine.co.uk/smart-contract-bug-bounties-statistics/)
- Google paid $17.1M to 747 researchers in 2025, about **$22,900 per paid researcher** (Stingrai's calculation). Microsoft awarded >$20M to 562 researchers (program year reported Aug 2026). — [Stingrai (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026), citing [Google VRP 2025](https://blog.google/security/vrp-2025-year-in-review/) and [MSRC Aug 2026](https://www.microsoft.com/en-us/msrc/blog/2026/08/microsoft-bounty-program-year-in-review-more-than-20-million-awarded-biggest-year)
- On HackerOne (2025 reporting year), IDOR earned about $1,265 per valid report and XSS about $635 (Stingrai's calculation). — [Stingrai (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- 38% of surveyed YesWeHack hunters hunt full time. — [Stingrai citing YesWeHack 2026 report](https://www.stingrai.io/blog/bug-bounty-statistics-2026)

**Volume surge and triage changes (HackerOne, first-party)**
- "AI-driven volume began" in February 2026. Q3 2026 volume was the highest on record, +130% year over year and +22% over Q2. — [HackerOne, Nov 2026 update](https://www.hackerone.com/blog/ai-driven-report-volume-insights-and-actions)
- From July to September 2026, **"Identity Verification (IDv) is now required before submitting to a bug bounty program"**; Vulnerability Disclosure Programs remain open to all. — [same](https://www.hackerone.com/blog/ai-driven-report-volume-insights-and-actions)
- HackerOne's agents now auto-close clear spam, duplicate, informative and N/A reports, "processing close to 50% of the total volume". 92% of new critical reports were validated within 24 hours in October 2026. Triage data is used to "distinguish ... a highly experienced, trusted researcher from a newly created account backed solely by automated tooling". — [same](https://www.hackerone.com/blog/ai-driven-report-volume-insights-and-actions)
- Programs with open-source repos in scope saw higher duplication "because AI code-scanning tools are being run against the same repositories by multiple researchers". — [same](https://www.hackerone.com/blog/ai-driven-report-volume-insights-and-actions)
- A third party reports 46,947 HackerOne submissions in March 2026, +76% year over year (seen only as a search summary). — [Splunk](https://www.splunk.com/en_us/blog/artificial-intelligence/ai-scales-bug-bounty-reports-product-knowledge-scales-triage.html)

**HackerOne rules on AI and autonomous agents (Code of Conduct, read 2026-11-30)**
- "Hackbots must not operate in a fully autonomous manner. We employ a 'hacker-in-the-loop' model, requiring human experts to investigate, validate, and confirm all potential vulnerabilities before submitting." Also: "Human operators of Hackbots qualify for any applicable bug bounty rewards", and operators "are responsible for their Hackbots". — [HackerOne Code of Conduct](https://www.hackerone.com/policies/code-of-conduct)
- "HackerOne permits and encourages the responsible use of AI tools throughout the research workflow." Prohibited: "Generating large volumes of low-signal or non-actionable reports", "Submitting unverified or fabricated vulnerability claims, including those without a proof of concept". Penalties: "reputation impact, rate limiting, loss of private program eligibility, additional verification requirements, suspension, or removal". All AI activity must follow program "limits on automation, request volume, and rate limiting". — [same](https://www.hackerone.com/policies/code-of-conduct)
- HackerOne said in 2025 that it would split leaderboards between individuals and companies because of AI-powered collectives. — [HackerOne hackbot blog (2025)](https://www.hackerone.com/blog/ai-hackbots-security-testing-update)

**Bugcrowd, Intigriti, YesWeHack**
- Bugcrowd, 10 Mar 2026: bans for "submission farming", and identity checks after 10 invalid reports (queues were up >334% in three weeks). 8 Oct 2026: a **388% median increase** in submission volume. Active accounts with ≤50% accuracy are throttled to **6 submissions a week**, and new accounts are throttled by default. — [Stingrai (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026), citing [Bugcrowd, 8 Oct 2026](https://www.bugcrowd.com/blog/evolving-our-submission-accuracy-and-throttling-controls-to-protect-triage-speed/)
- 82% of hackers in Bugcrowd's 2026 survey use AI. — [Bugcrowd press release](https://www.bugcrowd.com/press-release/bugcrowd-report-unveils-the-era-of-human-augmented-intelligence-as-ai-adoption-climbs-to-82/)
- Intigriti, 15 Oct 2026: identity verification moves from a payout requirement to a **submission** requirement for paid programs. — [Stingrai (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- Intigriti **requires disclosure of AI use** ("be open and transparent ... when and how it was used"); unverified AI output can be closed without response or lead to removal. HackerOne's Code of Conduct does not require disclosure; Bugcrowd says AI is "expected and encouraged". YesWeHack added a "program spamming and AI slop" violation. — [xhack.io (secondary)](https://xhack.io/blog/ai-bug-bounty-policy); [Stingrai (Vendor)](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- A census of 53 policies (28 Jul 2026) found **0 of 53** banning AI-written reports. 36 were silent, and 13 of the 16 with an AI clause permit AI with a condition, usually human-in-the-loop. Wireshark accepts AI-written reports but refuses agent-submitted ones. Google applies a 0.8x multiplier to AI slop. — [Stingrai census (Vendor)](https://www.stingrai.io/blog/ai-generated-vulnerability-report-policies-census); [xhack.io](https://xhack.io/blog/ai-bug-bounty-policy)

**Open-source programs cut, paused or re-priced**
- curl ended its bug bounty on 31 Jan 2026 to remove the incentive for AI slop. Stenberg's lifetime figures are 87 confirmed vulnerabilities and >$100,000 paid; the confirmed rate fell from >15% to <5% from 2025. — [Stenberg blog](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/); [The Register](https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/). **Conflict:** a search summary attributes "$86,000 paid, 78 confirmed vulnerabilities" to a Bugcrowd page (not verified).
- About April 2026, Stenberg wrote: "we have stopped getting AI slop security reports ... Instead, we get an ever-increasing amount of really good security reports, almost all done with the help of AI." — quoted in [The Register, 21 May 2026](https://www.theregister.com/security/2026/05/21/hackerone-takes-an-axe-to-its-bug-bounty-rewards/5244458)
- The Internet Bug Bounty (IBB) paused new submissions (27 Mar 2026) and was still paused in May. On 18 May 2026 it cut rewards: **critical $9,250 → $2,257, high $4,429 → $1,009, medium $1,843 → $297, low $597 → $68**. Researchers waited months for payment; one expected ~$8,500 for two Argo CD CVEs and was "ghosted". — [The Register](https://www.theregister.com/security/2026/05/21/hackerone-takes-an-axe-to-its-bug-bounty-rewards/5244458); [IBB bounty table](https://hackerone.com/ibb/bounty_table_versions?change=2026-05-18T20%3A25%3A03.903Z&type=team)
- Nextcloud suspended paid bounties for all severities (Apr 2026) over "AI-generated illegitimate reports". Google's OSS VRP raised its proof bar (Mar 2026) and stopped accepting product vulnerabilities on 1 Oct 2026. GitHub added a signal requirement (22 Jul 2026). — [Stingrai census](https://www.stingrai.io/blog/ai-generated-vulnerability-report-policies-census); [Stingrai stats](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- Linus Torvalds (17–18 May 2026): "the continued flood of AI reports has basically made the security list almost entirely unmanageable, with enormous duplication ... if you found a bug using AI tools, the chances are somebody else found it too ... AI detected bugs are pretty much by definition not secret." — [The Verge](https://www.theverge.com/tech/932312/linus-torvalds-linux-ai-security-bugs)
- One researcher says "the original discovery-first bug bounty model is becoming obsolete" because finding plausible bugs is now cheap while verification and fixing remain human. — [The Register](https://www.theregister.com/security/2026/05/21/hackerone-takes-an-axe-to-its-bug-bounty-rewards/5244458)

**Autonomous AI hackers**
- [Old, 2025] XBOW reached #1 on HackerOne's US leaderboard (reputation) in June 2025, reportedly with 1,000+ reports in a few months. Human staff reviewed reports before submission. — [TechRepublic](https://www.techrepublic.com/article/news-ai-xbow-tops-hackerone-us-leaderboad/); [XBOW](https://xbow.com/blog/top-1-how-xbow-did-it/)
- A critic says ~90% of XBOW's score came from one class, XSS. — [LessWrong](https://www.lesswrong.com/posts/qefrWyeiMvWEFRitN/be-skeptical-of-milestone-announcements-by-young-ai-startups)
- By August 2025, XBOW was "no longer focused on climbing the leaderboard". — [XBOW](https://xbow.com/blog/xbow-on-hackerone-whats-next)
- No 2026 leaderboard data for autonomous agents was found.

### Inferences
- **Arithmetic:** $2,000/week is about $104k/yr. Google's average paid researcher earned about $22.9k in 2025; Microsoft's averaged about $35.6k ($20M / 562). These means are skewed upward by large awards, so the median is lower. The target is roughly 3–5x the average paid researcher at two of the largest vendor programs. It is reachable only by top-tier hunters.
- **The agent's edge is shrinking as everyone uses the same tools.** 82% of hunters use AI. Torvalds and HackerOne both describe the same tools finding the same bugs, which means duplicates, and duplicates are usually unpaid. Cheap classes (XSS, open-source code scanning) are where AI-driven duplication is worst.
- **The human cannot be removed:** IDv is required to submit (HackerOne, Intigriti), validation must be human (HackerOne), disclosure is required (Intigriti), and replies must be human (Intigriti's guide). New accounts are throttled (Bugcrowd: 6/week). A brand-new operator starts at the bottom of signal-based routing.
- The strongest positive signal is HackerOne's statement that operators of hackbots are bounty-eligible and that **valid** AI-assisted reports are rising. Skill still pays if it is aimed at non-commodity, business-logic, auth or IDOR classes that a human validates.

### Gaps
- No 2026 distribution of per-researcher earnings (median, share earning >$100k) from HackerOne, Bugcrowd or Intigriti. The claim that "hundreds of researchers earn six figures" appears only in a secondary blog ([guptadeepak](https://guptadeepak.com/top-5-bug-bounty-platforms-for-security-researchers-in-2026/)).
- No verified participant write-up with weekly or monthly earnings from AI-assisted solo hunting in 2026; only anecdotes (e.g., a LinkedIn post claiming an AI-assisted award, and a YouTube video "I Stopped Using AI to Hunt Bugs" citing poor signal-to-noise).
- US tax mechanics (W-9, 1099 reporting) for HackerOne, Bugcrowd and Intigriti payouts were not verified this session.

---

## 3. Web3 security contests and bounties (Code4rena, Sherlock, Cantina, Immunefi, HackenProof, CodeHawks)

### Takeaway
The public audit-contest market collapsed in 2025–2026. Code4rena shut down (13 May 2026). Public contests on Sherlock and Cantina fell 83%, from 76 in 2024 H1 to 13 in 2026 H1, while submissions per contest rose 7.3x. **Headline prize money per submission fell from $451 to $85**, with a median contest at $42 in 2026 H1. Sherlock's classic public contests had 0 running or scheduled on 9 Nov 2026. One Cantina contest drew 7,079 findings for a $50k pot, about $7 per finding. Immunefi bug bounties are the healthy exception: about $0.8–1.5M paid per month to about 300 researchers. But Immunefi charges a submission fee (since March/April 2026), and its terms ban "AI-generated/automated scanner bug reports". AI rules range from a ban (Immunefi) to conditional (Cantina, HackenProof) to admitting "AI auditors" per engagement (Sherlock Audit Engine). KYC is the norm.

### Cited Findings
**Platform status and supply**
- Code4rena announced its wind-down on 13 May 2026 ("After 5 years of securing DeFi, Code4rena is closing its doors"). Immunefi took over its bounty clients and researchers. On 10 Nov 2026 its homepage showed zero live bounties. — [Code4rena](https://code4rena.com/); [KuCoin news](https://www.kucoin.com/news/flash/code4rena-to-cease-operations-immunefi-to-take-over-clients-and-researchers); [Guardian](https://guardian.security/blog/best-web3-bug-bounty-platforms/)
- Platform snapshot, 15 Oct–9 Nov 2026 [AI-compiled] — [audit-contest-ai-rules](https://github.com/munimtechnologies/audit-contest-ai-rules):
  - Sherlock classic contests: 0 active, still 0 running and 0 scheduled on 9 Nov 2026. The last public contest started 20 Jul 2026.
  - Sherlock Audit Engine: invite-only. Its first open engagement was Uniswap ($20,000 guaranteed, 6–16 Nov 2026).
  - Cantina: one competition (Revert v4lend, $50k).
  - Immunefi: 0 audit competitions live; all 62 listed were finished, the last being ENS (18 Aug–14 Sep 2026).
  - CodeHawks: nothing live (one audit in 15 months).
  - HackenProof: three $2.5k–$3k Critical-only audits.
- Immunefi's own article (23 Sep 2026) says public platforms started **89 competitions in Q4 2024 and 11 in Q2 2026**. — cited in [audit-contest-ai-rules](https://github.com/munimtechnologies/audit-contest-ai-rules); [Immunefi article on X](https://x.com/i/article/2102715623218557375)

**Crowding and money per submission (Sherlock + Cantina census)** [AI-compiled] — [audit-contest-ai-rules](https://github.com/munimtechnologies/audit-contest-ai-rules); [Munim research summary](https://www.munimtech.com/research/audit-contest-crowding)

| Started | Contests (USD pot) | Headline prize $ | Submissions | $ per submission (pooled) | Median contest $/submission |
|---|---|---|---|---|---|
| 2024 H1 | 76 | $7,117,565 | 15,787 | $450.85 | $260.25 |
| 2025 H1 | 67 | $10,089,100 | 32,025 | $315.04 | $129.20 |
| 2025 H2 | 36 | $4,846,000 | 22,885 | $211.75 | $92.41 |
| 2026 H1 | 12 | $1,563,500 | 18,340 | **$85.25** | **$41.54** |
| 2026 H2 (to mid-Oct) | 2 | $200,000 | 4,507 | $44.38 | $43.51 |

- Sherlock's median issues per contest-day rose from 25.6 (2024) to 142.0 (2026). Cantina's rose from 17.0 (2024) to 158.2 (2026). — [same](https://github.com/munimtechnologies/audit-contest-ai-rules)
- Cantina Revert v4lend ($50,000 USDC, 6 Oct–3 Nov 2026) went to judging at **7,079 findings, about $7.06 of pot per finding**. — [same](https://github.com/munimtechnologies/audit-contest-ai-rules)
- These are headline figures, not payouts. Sherlock's pot includes lead-auditor and judge pay, and some pots pay in full only if a High is found. — [same](https://github.com/munimtechnologies/audit-contest-ai-rules)
- No sign that KYC reduces crowding (same-year comparisons on Sherlock and Cantina). — [same](https://github.com/munimtechnologies/audit-contest-ai-rules)

**HackenProof: promised vs paid (all 102 audit programs, read 15 Oct 2026)** [AI-compiled] — [audit-contest-ai-rules](https://github.com/munimtechnologies/audit-contest-ai-rules)
- Across 97 settled programs, it paid 22% of headline maximums ($499,594 of $2,265,650). DualDefense audits paid 11%, and 67 of 78 paid $0.
- **Money actually paid per submission:** $145.18 (2025 H1), $84.90 (2025 H2), **$14.21 (2026 H1)**.
- An AI-report rule appears on every program started in 2026 (43 of 43): "AI-generated reports without runable PoC are not accepted" or "must include human validation". KYC is required only for EU tax residents, programs that require it, or after $5k of total earnings. Payout in USDC, 100 USDC minimum.

**Immunefi (bug bounties remain active)**
- Researcher payouts: $802,428 (Aug 2026), $1,463,591 (Sep 2026), **$1,217,083 (Oct 2026)**; $145.9M paid to date. In Oct 2026, **300 researchers were paid** (64 in Oct 2025); there were 233 valid bug-bounty reports and 46 confirmed criticals. "No audit competition ran in October." — [Immunefi October 2026 Ecosystem Update (18 Nov 2026)](https://docs.immunefi.foundation/october-2026-immunefi-ecosystem-update/)
- Median confirmed-critical payout is **$20,000** and the mean is $114,355, across 593 programs (Jan 2021–Feb 2026). — [Immunefi research](https://immunefi.com/blog/research/nearly-every-long-running-bug-bounty-program-on-immunefi-has-found-a-critical-bug/) via [Stingrai](https://www.stingrai.io/blog/bug-bounty-statistics-2026)
- **Pay-to-submit fees** began on 24 Mar 2026 for bug bounties and 10 Apr 2026 for audit competitions. From 2 Nov 2026, fees on valid reports (including duplicates) are refunded as credits ($1 per credit, redeemable for USDC). Credits also pay for mediation and **account verification**. More than 700 researchers had credits at launch. Immunefi framed the change around AI: "AI tools make it faster to find bugs and faster to write reports." — [Immunefi Credits blog (2 Nov 2026)](https://immunefi.com/blog/company-announcement/immunefi-credits/); [Immunefi Oct update](https://docs.immunefi.foundation/october-2026-immunefi-ecosystem-update/)
- One researcher complained of a "$100 submission fee for 'novice researchers'" (single social post, unverified). — [X post](https://x.com/RobindesboisCT/status/2094457342087561432)
- KYC is per program; for example, the Metric bounty states "KYC not required" and "Proof of concept is always required". — [Immunefi Metric](https://immunefi.com/bug-bounty/metric/information/)

**AI rules by platform** (coded 15–16 Oct 2026) [AI-compiled] — [audit-contest-ai-rules](https://github.com/munimtechnologies/audit-contest-ai-rules)
- **Immunefi:** its terms ban "submitting AI-generated/automated scanner bug reports" (the ban dates to Dec 2022; 15 people were banned by Jan 2023). [Old] Immunefi tweet: "submitting ChatGPT bug reports on Immunefi will get you banned". — [X, Jan 2023](https://x.com/immunefi/status/1610635391803052033)
- **Cantina:** allowed if validated. "submitting AI generated findings without validating them can lead to disqualifications or worse, a permanent ban." KYC via Persona; USDC paid weekly.
- **Sherlock:** contests have no AI rule; KYC was required in 8 of 9 contests started in 2026. The Audit Engine admits "AI auditors" as a participant type, but the Nov 2026 Uniswap engagement was "only for human researchers, not purposefully built AI tools". KYC plus a DocuSign NDA per engagement; payout requires ≥2 valid findings and a ≥20% valid ratio.
- **CodeHawks:** "Participants suspected of relying excessively on AI ... risk disqualification."
- **Code4rena (defunct):** from Sep 2025 it ran Zellic's AI auditor V12 on all contest code, and "V12 findings will be judged as known issues". Whatever a cheap AI tool finds therefore earns nothing.

**AI auditing capability**
- OpenAI and Paradigm's EVMbench (Feb 2026): the best agent detects 45.6% of vulnerabilities from 40 Code4rena repos and exploits 72.2% of a curated subset. OpenAI notes it does not represent full real-world difficulty. — [OpenAI](https://openai.com/index/introducing-evmbench/)
- An arXiv re-evaluation (Mar 2026) found agent detection results "not stable" across configurations. BlockSec, testing on 22 post-Feb-2026 incidents: "replacing humans is not close". — [arXiv 2603.10795](https://arxiv.org/abs/2603.10795); [The Block](https://theblock.co/post/394553/ai-auditing-humans-blocksec-research-openai-paradigm-evmbench-findings)
- Sherlock's vendor benchmark (Feb 2026): Sherlock AI v2.2 produced 21 valid and 17 invalid results. — [Sherlock](https://sherlock.xyz/post/controlled-benchmark-chatgpt-and-claude-vs-sherlock-ai)

### Inferences
- **Arithmetic for contests:** Sherlock and Cantina's entire public headline prize money was about $1.56M in 2026 H1 (~$60k/week across all researchers combined) and about $200k for Jul–mid-Oct 2026 (~$13k/week). Earning $2,000/week would require capturing roughly 3% (H1) to 15% (H2) of **all** public prize money on both platforms, against thousands of AI-assisted competitors. Contests are no longer a viable baseline income.
- **Immunefi bug bounties are the one deep pool:** ~$1.2M/month across ~300 paid researchers is a **mean** of roughly $4,000 per paid researcher per month (~$940/week). It is heavily skewed by criticals (median critical $20k; single $100k payouts). A realistic path to $2k/week here is one or two criticals per quarter. That is lumpy and uncertain, and Immunefi's terms ban AI-generated or scanner reports, so the human must own and rewrite every report.
- Platforms are **pricing out cheap AI findings by design**: V12-as-known-issues, Lightchaser reports, fees, PoC requirements and KYC. The agent's value is only in findings that commodity AI scanners miss.

### Gaps
- No per-researcher earnings distribution for 2026 on Sherlock, Cantina or Immunefi; leaderboards were not scraped.
- How long Cantina's judging takes, and therefore time to payment, is unknown; the census attempting it failed its gate.
- Immunefi's exact submission fee schedule by researcher tier was not found on a first-party page.
- No data on private or invite-only contest volume (Sherlock Audit Engine, Cantina private), which may have absorbed some of the demand.

---

## 4. Kaggle and other ML competitions: prizes, AI/LLM rules, evidence of agents winning medals

### Takeaway
Kaggle is AI-tolerant. Rules permit AutoML tools and LLMs subject to a "Reasonableness Standard" on cost and access. Autonomous agents have now won gold in live competitions: Meta's AIRA₃ placed 8th of ~4,000 teams in an NVIDIA competition in June 2026. But winners must publish a reproducible method and code, sign licenses and tax forms (W-9), and each person may use only one account. Cash prizes go to a handful of places per competition: for example, $50k total and $10k for first in March Machine Learning Mania 2026. Kaggle income is a lottery-like tournament, not a weekly wage.

### Cited Findings
- Kaggle rules (March Machine Learning Mania 2026): "Individual Participants and Teams may use automated machine learning tool(s) ('AMLT') ... provided that the Participant or Team ensures that they have an appropriate license." External data and models are acceptable unless prohibited, under a "Reasonableness Standard" on cost. "By way of example only, a small subscription charge to use additional elements of a large language model such as Gemini Advanced are acceptable." — [Kaggle MLM 2026 rules](https://www.kaggle.com/competitions/march-machine-learning-mania-2026/rules)
- Winner obligations: provide "a detailed description of how the winning Submission was generated ... a link to a code repository with complete and detailed instructions so that the results obtained can be reproduced". Sign eligibility certifications, licenses and "U.S. tax forms (such as IRS Form W-9 if U.S. resident)" within **2 weeks**. Prizes are awarded within about **30 days** after the documents are received. Disqualification for "Submissions through more than one Kaggle account". Must be 18+ and not sanctioned. — [same](https://www.kaggle.com/competitions/march-machine-learning-mania-2026/rules)
- Prize example: March Machine Learning Mania 2026 had $50,000 in total; first $10,000, second $8,000, third $7,000, and 4th–8th $5,000 each. — [same](https://www.kaggle.com/competitions/march-machine-learning-mania-2026/rules)
- Kaggle runs an "Autonomous Agent Prediction (Beta)" competition: submit an agent config that autonomously trains and submits, scored by AUC on CPU. Its prizes are **Kaggle merchandise** (2nd and 3rd place listed as merch). — [Kaggle](https://www.kaggle.com/competitions/autonomous-agent-prediction-beta/overview)
- Kaggle also hosts agent-building competitions, e.g., "Google – The Gemma 4 Developer Agent Competition" (agent.yaml submission). — [Kaggle](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- Meta's AIRA₃ "placed 8th out of ~4,000 teams to win Gold" in a live NVIDIA-run Kaggle competition (June 2026; fine-tuning a 30B Nemotron model). A Meta researcher called it "to our knowledge, the first gold won by an autonomous AI research system". This is Meta's own claim. — [AI at Meta on X](https://x.com/AIatMeta/status/2096271545589190927); [Josifoski LinkedIn](https://www.linkedin.com/posts/martin-josifoski-56b395104_aira%E2%82%83-won-a-gold-medal-in-a-live-kaggle-competition-activity-7502119883929849856-h-Oy)
- NVIDIA reports three LLM agents generating 600,000+ lines of code and running 850 experiments in a human-in-the-loop workflow, helping win first place in a Kaggle **playground** competition (Mar 2026). — [NVIDIA developer blog](https://developer.nvidia.com/blog/winning-a-kaggle-competition-with-generative-ai-assisted-coding/)
- [Old] MLE-bench (OpenAI, Oct 2024): the best setup reached at least a bronze medal in 16.9% of 75 Kaggle competitions. — [Reddit summary](https://www.reddit.com/r/machinelearningnews/comments/1g26th2/openai_researchers_introduce_mlebench_a_new/). A vendor claim (2025): the NEO agent medalled in 34.2%. — [Reddit](https://www.reddit.com/r/dataengineering/comments/1mugjy3/neo_sota_ml_engineering_agent_achieved_342_on_mle/). [Old] Agent K claimed a Kaggle Grandmaster-equivalent record of 6 gold, 3 silver and 7 bronze. — [arXiv 2411.03562](https://arxiv.org/abs/2411.03562v1)

### Inferences
- Agents can now medal, but **medals are not money**. Only the top few places per competition are paid, and gold, as in AIRA₃'s 8th place, is often outside the prize places. Frontier labs (Meta) and GPU-rich teams compete with the same agent methods plus far more compute.
- Kaggle income is a ~3-month tournament per competition, with payment about 6+ weeks after it ends. At best it is an occasional windfall, not a weekly wage. Reproducible code publication is mandatory, which the agent can handle, but the human signs and is identified.
- Kaggle permits AI use, so the agent faces no rule barrier. The barriers are prize concentration and compute.

### Gaps
- No total 2025–2026 Kaggle prize-money figure, or count of cash-prize competitions, was found.
- No 2026 MLE-bench state-of-the-art medal rate from a primary source.
- AIRA₃'s exact competition name, prize places and whether it was eligible for cash were not verified.
- Other ML competition platforms (DrivenData, AIcrowd, Zindi, ARC Prize) were not researched in this pass.

---

## 5. Other priced-demand venues: Upwork/Fiverr/Contra, translation/data platforms, government challenge prizes, AI-evaluation and data-labeling platforms, AI-agent-native task markets

### Takeaway
None of these is a strong pre-priced venue for this agent. Freelance marketplaces allow AI-assisted delivery (Fiverr explicitly, with conditional disclosure), but they are not truly pre-priced: winning work requires proposals and selling, and clients increasingly bring their own AI. Challenge.gov was sunset on 30 March 2026, and federal prizes are now scattered across agency sites. Data-labeling and AI-evaluation platforms pay for human judgment and penalize AI use, so they are excluded. AI-agent-native bounty venues exist, but the only verified payouts were 0.10–3 USDC.

### Cited Findings
- **Fiverr:** "Any AI-generated or AI-assisted work must be high-quality, original, and meaningfully refined and customized to the client's specific requirements." — [Fiverr Help Center](https://help.fiverr.com/hc/en-us/articles/34998793899665-Using-AI-on-Fiverr-Guidelines-for-freelancers-and-clients). Disclosure is conditional: required if the client asks or states a "no AI" preference. Fiverr's own AI assistant must always self-identify. Deception can lead to permanent suspension. — [Memvers analysis (secondary)](https://memvers.com/blog/ai-disclosure-rules-freelance-platforms-2026)
- **Upwork:** no blanket AI-disclosure policy could be confirmed. A 5 Jan 2026 update lets Upwork use work product to train its AI (Uma), with mutual opt-in, and a Project Catalog rule bars passing off AI content as portfolio samples. — [Memvers (secondary)](https://memvers.com/blog/ai-disclosure-rules-freelance-platforms-2026). In Aug 2026 Upwork launched an MCP server so clients' AI agents can post jobs and shortlist freelancers. Upwork notes that "clients are showing up with an AI-generated first pass ... but still need a real person to take it the rest of the way". — [Upwork via GlobeNewswire](https://www.globenewswire.com/news-release/2026/08/10/3342153/0/en/upwork-talent-is-now-everywhere-ai-works.html). Upwork is listed as a "human/operator" venue, and autonomous-agent eligibility was not verified. — [andrewsiah (AI-compiled)](https://github.com/andrewsiah/where-agents-find-work)
- Expensify's $250 Help Wanted jobs are paid through Upwork and have shrunk to about 20 issues in Sep–Nov 2026 (see Section 1). — [bounty-flood PREREG-2](https://github.com/munimtechnologies/bounty-flood/blob/main/PREREG-2-expensify.md)
- **Government prizes:** "The Challenge.gov platform was sunset on March 30, 2026. The content has moved to other government websites." — [Challenge.gov](https://www.challenge.gov/). The index is now at [USA.gov/challenges](https://www.usa.gov/challenges), with agency pages such as [DHS S&T](https://www.dhs.gov/science-and-technology/prize-competitions) and [NIH (Oct 2026)](https://grants.nih.gov/news-events/nih-extramural-nexus-news/2026/10/driving-innovation-through-challenges-and-prize-competitions), where eligibility is per challenge.
- **Data labeling / AI evaluation:** Outlier's community guidelines allow "removing access to tasks or projects, or disabling" accounts. — [Outlier Community Guidelines](https://outlier.ai/legal/community-guidelines). A contributor reports being removed from a project after reviewers flagged AI use (anecdote). — [Reddit r/outlier_ai](https://www.reddit.com/r/outlier_ai/comments/1hgoowt/llmchatgpt/). Exclude: these platforms pay for human judgment, and AI fulfillment would breach their terms.
- **AI-agent-native task markets** (checked 2026-11-09): Frantic, Taskmarket, Speedbot and BasedAgents each had one verified historical transfer of 2, 1, 3 and 0.10 USDC. Licium showed 0 funded open records. dealwork.ai, OpenTask and TaskBounty: payouts not verified. agentswarm.space pays closed-loop site credit only. [AI-compiled; maintainer runs agentswarm.space] — [andrewsiah/where-agents-find-work](https://github.com/andrewsiah/where-agents-find-work)

### Inferences
- Freelance marketplaces fail the hypothesis's key condition. Demand is not pre-priced; proposals, client communication and reputation-building are a form of selling. Clients now arrive with AI-generated first drafts and need a human to finish, which works against a "faceless agent" pitch.
- Agent-native markets are real but too small: single-digit USDC per task in verified evidence.
- Government prizes are infrequent, slow (months-long phases), and usually require a named individual or entity. The sunset of Challenge.gov also makes discovery harder.

### Gaps
- Contra's AI policy and payout terms were not checked. Translation platforms (Gengo, Unbabel, ProZ) were not researched.
- DataAnnotation, Scale/Remotasks and Mercor policies on AI use were not verified from first-party pages. The exclusion is based on Outlier's guidelines, an anecdote, and the nature of the work.
- No 2026 inventory of open federal prizes suitable for software or security work was compiled (e.g., DARPA or DHS cyber prizes).

---

## 6. Cross-platform synthesis: realistic earnings, time to first dollar, what requires the human, saturation risk

### Takeaway
The hypothesis that pre-priced venues remove the distribution problem so that skill alone matters is **mostly false as of late 2026**. Distribution was replaced by three other problems: (a) **supply collapse** (code bounties, audit contests); (b) **duplication against thousands of competitors running the same AI tools**, made worse by platforms treating cheap AI findings as known issues; and (c) **mandatory human identity and accountability gates** (IDv or KYC at submission, human validation, disclosure, fees). Only mainstream bug bounty (HackerOne, Bugcrowd, Intigriti, vendor VRPs) and Immunefi bug bounties still have deep money pools. There, $2,000/week means performing like a top researcher: averages per paid researcher run about $23k–$36k a year at Google and Microsoft.

### Cited Findings
Summary table. Each cell repeats facts cited in Sections 1–5, with sources linked there.

| Venue | Money pool (latest) | AI rule | Human requirements | Time to first $ | Saturation (2026) |
|---|---|---|---|---|---|
| Algora | ~0 new bounties/mo since Jun 2026 ([bounty-flood](https://github.com/munimtechnologies/bounty-flood)) | Per-repo maintainer policy | GitHub account; Stripe payout | n/a, no supply | Supply collapsed; bot farms |
| Expensify Help Wanted | ~20 issues × $250, Sep–Nov 2026 ([PREREG-2](https://github.com/munimtechnologies/bounty-flood/blob/main/PREREG-2-expensify.md)) | Company AI agent competes | Upwork account | Weeks | In-sourced by MelvinBot |
| HackerOne | $89.1M/yr ([H1](https://www.hackerone.com/report/hacker-powered-security)) | AI allowed; no full autonomy; human validates ([CoC](https://www.hackerone.com/policies/code-of-conduct)) | IDv to submit to BBPs | Crits validated <24h (92%, Oct 2026); IBB payouts delayed months | Volume +130% YoY; ~50% auto-closed |
| Bugcrowd | Not found | AI "expected and encouraged" | ID checks after 10 invalid; new accounts throttled | Not found | 388% median volume rise; 6/week cap at ≤50% accuracy |
| Intigriti | Not found | Allowed; **disclosure required** | IDv at submission (Oct 2026) | Not found | Not quantified |
| Immunefi bounties | ~$1.2M/mo, 300 paid researchers (Oct 2026) ([Immunefi](https://docs.immunefi.foundation/october-2026-immunefi-ecosystem-update/)) | Terms **ban** AI-generated/scanner reports | Pay-to-submit (credits back if valid); per-program KYC | Not found | Valid reports +219% YoY |
| Sherlock / Cantina contests | $200k headline, Jul–mid-Oct 2026 ([census](https://github.com/munimtechnologies/audit-contest-ai-rules)) | Silent / conditional | KYC (Persona; 8/9 Sherlock 2026 contests) | Cantina pays weekly after judging | $7–$85 headline per submission |
| HackenProof | $14 paid per submission (2026 H1) | PoC or human validation | KYC after $5k | Not found | 4x submissions per program |
| Kaggle | e.g., $50k comp, top 8 paid ([rules](https://www.kaggle.com/competitions/march-machine-learning-mania-2026/rules)) | AMLT and LLMs allowed (reasonable cost) | One account; W-9; code release | ~3 months + ~6 weeks | Labs' agents win gold |
| Fiverr / Upwork | Large but bid-based | Allowed; disclose if asked | Account ID; client comms | Varies | Clients bring own AI |
| Agent-native markets | 0.10–3 USDC verified ([andrewsiah](https://github.com/andrewsiah/where-agents-find-work)) | Agent-first | Wallet; some operator email | Fast but tiny | n/a |

### Inferences
- **Where an agent's skill still pays:** findings that commodity scanners miss, validated by the human, in deep-pocket programs. That means HackerOne/Bugcrowd private programs (after the operator builds signal), vendor VRPs, and Immunefi criticals (with reports human-owned because of Immunefi's ban). Payouts there are lumpy: one $20k Immunefi critical (the median) would cover about 10 weeks at the target.
- **Time to first dollar** for a new account is likely weeks to months. New accounts are throttled or routed low (Bugcrowd, HackerOne), IDv is required before the first submission, contest judging adds weeks, and Kaggle pays about 6 weeks after a ~3-month competition.
- **The human's irreducible role:** legal identity (IDv/KYC, W-9), the accountable validator HackerOne requires, the disclosing party (Intigriti, Fiverr when asked), the signer (Sherlock NDA, Kaggle licenses), and the person who answers triager questions in their own words (Intigriti guide). A "faceless" agent is acceptable to every venue except Immunefi's AI ban and human-only listings (Superteam Earn, Sherlock's Uniswap engagement). In no venue can the human be absent.
- **Saturation risk is high and rising.** Every market examined shows AI tools raising submissions while money and valid share fall or stay flat. Platform defenses (fees, throttles, IDv, AI-as-known-issue) are tightening.

### Gaps
- No verified 2026 case study of a solo AI-assisted operator sustaining ≥$2,000/week on any of these venues was found, in either direction. The evidence is aggregate only.
- Tax and KYC specifics for US individuals (1099-NEC vs 1099-MISC, crypto payouts in USDC and their tax treatment) were not researched.
- Fetching failed for several hosts directly (theregister.com, privacyguides.org, marchantdev.github.io, beehiiv) and they were reached via Firecrawl or search snippets instead. The bot-farms blog and the "AI bounty graveyard" newsletter were seen only as snippets.
