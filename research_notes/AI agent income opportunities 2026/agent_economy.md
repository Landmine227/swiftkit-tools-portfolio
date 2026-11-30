# How money flows to independent sellers in the "agent economy" (state as of late November 2026)

Research date: 2026-11-30. All dollar figures are USD. "Verified" means read on the primary or original page; "claim" means vendor or secondary assertion; "snippet-only" means seen only in a search-result summary, with the page not opened. A few pages were reached through Firecrawl's scraper because direct fetch was blocked from this session; content is the same page.

---

## 1. Apify Store: payouts, totals, top earners, categories, rule changes, MCP/agent share

### Takeaway
Apify is the only agent-facing marketplace with large, disclosed, recurring creator payouts: more than $1.7M a month across more than 4,500 developers and partners, which averages about $380 per developer per month and is heavily concentrated at the top. 2026 changed the rules sharply. Rental and compute-time pricing were retired in favor of pay-per-event, and on 19 Nov 2026 Apify stopped listing low-usage Actors in crowded categories (social, Google, e-commerce, business data, news and finance), because LLM-built Actors had flooded supply. Agent traffic through MCP is real but still small, about 4% of runs in the one fleet that published telemetry.

### Cited Findings
**Platform totals (verified, Apify's own claims, not independently audited)**
- As of October 2026: Apify Store passed 100,000 Actors, "built by a community of more than 4,500 independent developers and official partners. Collectively, creators earn more than $1.7 million per month through the platform." — [Apify press release, GlobeNewswire, 10 Nov 2026](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- Actor executions rose from 50M a week at end-2025 to 267M a week in Oct 2026, more than five times higher. — [same press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- Apify's official plugin in Claude's directory ranked among the 50 most-used plugins as of 31 Oct 2026, with more than 57,000 lifetime installs and more than 12,000 active accounts. Apify connects to any agent via mcp.apify.com. — [same press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- Server Actors went GA in Nov 2026: always-on, API-like services for "AI agent tool calls, real-time applications, and high-frequency data lookups." Apify AI (launched July 2026) now lets users "build entirely new Actors using natural-language instructions." — [same press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- Apify CEO Jan Curn: "As AI code generation drives the cost of building software and workflows toward zero, discovery and distribution become the real challenge." — [same press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- Earlier figure (mid-2026): Apify's partner page said $1.4M paid monthly to roughly 3,000 community developers, with 53,954 tools in the Store. The author's division gives about $470 per developer per month. — [Reinventing.AI, 30 Jul 2026, updated 7 Nov 2026, citing apify.com/partners/actor-developers](https://www.reinventing.ai/blog/apify-actor-passive-income)
- Apify help docs: "the most successful independent creators on Apify Store make over $10,000 monthly recurring revenue," and many others make more than $1,000 a month. No counts are given. — [Reinventing.AI quoting help.apify.com](https://www.reinventing.ai/blog/apify-actor-passive-income); original: [help.apify.com article 8684010](https://help.apify.com/en/articles/8684010-make-money-publishing-your-actors-on-apify-store)

**Commission and payout mechanics**
- Creators earn 80% of revenue minus the platform (compute and proxy) costs of their runs, and Apify keeps 20%. Most Store prices are $1–$10 per 1,000 results, per Apify's marketing playbook. — [Reinventing.AI](https://www.reinventing.ai/blog/apify-actor-passive-income)
- Payout mechanics from a seller's own invoices: the invoice is generated on the 11th of the following month and auto-approved on the 14th, then paid. Minimums are $20 for PayPal or Wise and $100 for other methods. SWIFT bank transfers carry $10–$50 receiving fees. Price increases need 14 days' notice, with one price change per Actor per month. — [DEV, "Three months of selling scrapers on the Apify Store," Nov 2026](https://dev.to/fade97/three-months-of-selling-scrapers-on-the-apify-store-with-the-real-numbers-5fd0)
- Identity verification (KYC) must be completed before payout. *Snippet-only*, attributed to the Store publishing terms — [Apify docs on GitHub, store-publishing terms](https://github.com/apify/apify-docs/blob/master/sources/legal/latest/terms/store-publishing-terms-and-conditions.md)

**2025–2026 rule changes**
- Rental (flat monthly fee) pricing: no new rental listings from 1 Apr 2026, full retirement on 1 Oct 2026, with remaining Actors migrated to pay-per-usage. In Apify's survey, 73% of customers preferred pay-per-event. Apify's MCP server excludes rental Actors from search results, so they are invisible to agents. — [Reinventing.AI citing blog.apify.com/standardizing-actor-pricing](https://www.reinventing.ai/blog/apify-actor-passive-income)
- Compute-time ("standard") pricing is also being sunset in Oct 2026. Pay-per-event (PPE) is now the model. In 11 matched pairs, the PPE variant out-drew the compute-priced variant 10 times, by up to 12.7x more users. — [Apify blog, Olivier Reynaud, 22 Jul 2026](https://blog.apify.com/building-98-actors-on-apify-store/)
- **19 Nov 2026 search change:** "With LLMs, anyone can go from idea to published Actor faster than ever... building an Actor is no longer what sets it apart." In oversupplied categories, an Actor without demonstrated usage "won't show up at the top of Apify Store search, even if someone searches for its exact name." It stays published and reachable by direct link and API. Example given: an "Instagram Scraper sits alongside 2,360 others." — [Apify blog, 19 Nov 2026](https://blog.apify.com/apify-store-search-update/)
- Crowded categories named by Apify: social media (Instagram, TikTok, Facebook, YouTube, LinkedIn, X); Google (search, Maps); online stores and marketplaces (Shopify, classifieds, vehicles, auto parts); apps and code (App Store, GitHub); business data (company registries, compliance/ESG checks, Yellow Pages); news, finance and monitoring (news, markets, website-change alerts). Categories outside this list are "unaffected." apify.com has an Ahrefs DR of 81, which helps Google traffic. — [Apify blog, 19 Nov 2026](https://blog.apify.com/apify-store-search-update/)

**Named individual results (anecdotes, self-reported)**
- *pulsedata* ("fade97"), a solo developer who started 19 Aug 2026 with 24 Actors (ad libraries, job boards, YouTube): profit $2.58 (partial Aug), $219.50 (Sep), $280.96 (Oct), $118.97 (1–13 Nov), for $622 total over about 12 weeks. Margin was 88% in Oct. The first payout was $222.08 via PayPal on 22 Oct 2026. The Google Ads Transparency scraper earned 64% of profit. 12 of 22 Actors earned exactly $0, and only 4 of 22 ever exceeded $10 in a month. There were 71 users in 30 days. In the Facebook Ad Library niche, the market leader charges $0.75 per 1,000 ads and has about 10,000 users in 30 days, against the author's 13 users at $3.00 per 1,000. — [DEV, Nov 2026](https://dev.to/fade97/three-months-of-selling-scrapers-on-the-apify-store-with-the-real-numbers-5fd0)
- *Olivier Reynaud (silentflow)*, Nov 2025 to Apr 2026: 98 public Actors, 2,500 total users, 855 monthly active users, 98.8% run success, 15–20 hours a week of work (5–7 hours maintenance, 3–4 hours support). Revenue was **not disclosed**. The first Actor got no runs for a full week. Major sites (LinkedIn, Indeed, Amazon, Instagram) have "5 to 15 competing Actors per major site," some maintained by Apify itself. The winners were regional or vertical niches (Welcome to the Jungle, Skool, Storeleads, ZipRecruiter, Airbnb host enrichment). — [Apify blog, 22 Jul 2026](https://blog.apify.com/building-98-actors-on-apify-store/)
- Alpha OSINT (John Cole) is quoted as having turned a due-diligence toolkit into a business on Apify. No figures given. — [Apify press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)

**MCP and agent share of usage**
- SIÁN (an agency running more than 300 Actors), across 169,941 runs: API 92.0%, **MCP 4.1% (6,922 runs)**, Console 3.1%, scheduler 0.5%. The first MCP run was 17 Jun 2026, and it reached 1,407 MCP runs a week six weeks later. MCP runs had 86.9% success and 1.6% malformed input (Console: 47.9% and 8.8%). 50% of MCP runs came from paying accounts (API: 80%). The most agent-called Actor was an Instagram AI transcript extractor (2,496 MCP runs). An AliExpress product scraper had 818 MCP runs, 95% of them paid. — [DEV / Apify blog "What AI agents see when they call your Apify Actors," data to 31 Jul 2026](https://dev.to/apify/what-ai-agents-see-when-they-call-your-apify-actors-1hhn)

### Inferences
- The average payout is about $1.7M / 4,500 ≈ **$380 per developer per month** in Oct 2026, and the 4,500 includes "official partners," so the independent average is likely lower. $2,000/week (about $8,700/month) sits in Apify's "most successful" tier (>$10k MRR is the stated top), which no source sizes.
- The best-documented newcomer (pulsedata) was at about $250–280 a month after three months with 24 Actors. Reaching about $8.7k a month implies roughly 30x that result.
- The 19 Nov search change cuts directly against an AI-generated, many-Actor strategy in crowded categories. New Actors there get no Store discovery until they have usage, so the seller must bring the first users. That needs off-platform marketing, which is harder for a faceless seller, though Google SEO via apify.com pages still works.
- Apify AI building Actors from natural language means the buyer-builds-it-themselves risk is now built into the marketplace itself. The remaining defensible value is maintenance, reliability (success rate is public and ranks Actors), and hard-to-reach or niche sources.
- MCP is growing fast from a small base (0 to about 1,400 runs a week in six weeks for one fleet), but in mid-2026 humans and scripts using the API still dominated. Agent traffic converts to paid at a lower rate (50% vs 80%).

### Gaps
- No count of creators earning >$1k or >$10k a month. Apify gives only qualitative "many" and "most successful." No named top earner with disclosed monthly revenue was found.
- No platform-wide MCP or agent share of Apify runs or revenue. The only figure is one agency's 4.1%.
- No category-level revenue breakdown from Apify. Crowded categories are known (supply side), but not the highest-earning ones.
- A 14 Nov 2026 report (news.sulat.com) mentions a breach affecting Apify accounts. The page could not be opened, so details are unverified.

---

## 2. Paid MCP servers: do marketplaces or registries actually pay developers?

### Takeaway
Most MCP directories (mcp.so, Smithery, PulseMCP, Glama) and the big AI-vendor directories (Anthropic's Claude Marketplace, OpenAI's app directory) pay developers nothing. They are distribution only. The channels that do move money are Apify (Actors exposed as MCP tools, 80% minus costs), small paid-MCP marketplaces (MCP Marketplace 85/15, MCPize roughly 80–85%) that publish no payout totals, and self-billing with Stripe or x402. No individual paid MCP server's revenue could be verified.

### Cited Findings
- As of Mar 2026, per MCP Marketplace (a vendor with a stake): only MCP Marketplace (85/15, Stripe Connect, license-key SDKs), Apify (80/20) and MCPize ("partial") support paid listings. Anthropic Connectors, mcp.so, Smithery, PulseMCP and Glama have no paid listings ("free directory... no path to revenue"). Suggested price points: one-time $5–25, subscription $5–50 a month. No payout totals disclosed. — [MCP Marketplace blog, 3 Mar 2026](https://mcp-marketplace.io/blog/state-of-mcp-monetization-2026)
- MCPize creator share is reported inconsistently as 85/15, 80%, or 82% (18% fee), paid via Stripe Connect, and the platform launched in early 2026. No verified cumulative payout figure. *Snippet-only, secondary blogs* — [godberrystudios](https://godberrystudios.com/posts/how-to-monetize-mcp-servers-2026/), [mcpize.com blog](https://mcpize.com/blog/mcp-business-models), [DEV, MCPize real numbers](https://dev.to/sai_93caeceb4f6a4d9969910/i-monetized-my-mcp-server-on-mcpize-tier-structure-stripe-connect-real-numbers-4jhf)
- Anthropic launched a Claude Marketplace on 23 Sep 2026 with 2,000+ connectors and plugins. A developer submission portal for remote MCP connectors and plugin bundles opened about two days later, open to Pro, Max, Team and Enterprise subscribers. Developers see installs by surface and version. — [Neomanex](https://neomanex.com/news/claude-marketplace-live-plugin-submission-portal-mcp-2); [Unite.AI](https://www.unite.ai/anthropic-opens-directory-submission-portal-for-claude-plugins/); [Creators Toolbox](https://creatorstoolbox.com/blog/claude-build-plugins-for-claude)
- Claude plugins: "no price for plugins, no portal fee, and no revenue share for developers" (secondary blog; no primary Anthropic confirmation found). — [justinmckelvey.com](https://justinmckelvey.com/blog/claude-plugins)
- One headline describes Claude Marketplace with "Enterprise Software Purchasing in Limited Preview." The mechanics were not verified. — [Xenospectrum](https://xenospectrum.com/en/claude-marketplace-connectors-enterprise-procurement/)
- Distribution value of the Claude directory: Apify's plugin had 57,000+ lifetime installs and 12,000+ active accounts and ranked top-50 (31 Oct 2026). — [Apify press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)
- RapidAPI has rolled out "MCP for APIs" across its hub, so listed APIs can be called over MCP. — [AgentLaunch, 20 Nov 2026](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)
- An indie developer launched 16 pay-per-use MCP tools on Apify priced from $0.0015 per call. *Headline only, no revenue figure* — [AGI Hunt](https://agihunt.info/p/1a220600c1a5d97cd8e18445c36)

### Inferences
- For a faceless seller, the realistic paid-MCP route is Apify (billing, KYC and payouts handled; agents discover via mcp.apify.com and Apify's Claude plugin) or self-hosted MCP with Stripe or x402 billing. In the second case the seller must generate their own demand, because the large free directories list but do not sell.
- Claude and OpenAI directories give reach (the Apify plugin shows installs scale), but neither pays developers directly as of Nov 2026. Monetization has to happen inside the seller's own service, such as API keys or subscriptions.

### Gaps
- No verified revenue for any individual paid MCP server. A claim that one MCP server hit "$10K MRR in six weeks" and that MCPize paid ">$200,000 to vendors" appeared only in search summaries without a traceable primary source.
- No primary Anthropic documentation confirming the revenue terms (or their absence) for Claude Marketplace, or what "enterprise purchasing" means for third-party sellers.
- Smithery and Cloudflare: no evidence found of developer payouts. Cloudflare's role is infrastructure (x402 Foundation member; see section 3), not a paying marketplace.

---

## 3. x402: volume, real sellers, what agents pay for

### Takeaway
Headline x402 numbers are big (about 208M cumulative settlements and $43.8M settled by 28 Nov 2026), but filtered "real commerce" is small, shrinking, and very concentrated. Only 78 wallets earned at least $100 from at least 3 buyers in September 2026, the top 10 took 79%, the median "seller" earned $0.04, and 30-day volume across the whole ecosystem was about $130k in late November, down 41% month on month. Independent research estimates that only 0.6–7.5% of screened x402 commerce came from AI agents. Most organic revenue goes to LLM-inference resellers and on-chain or crypto data APIs.

### Cited Findings
**Cumulative and recent volume**
- Cumulative: 207,997,570 x402 settlements and $43,798,453 settled (average about $0.21 per settlement) across 12 chains and 18 facilitators, as of 28 Nov 2026. Cumulative transactions went from 4M (Oct 2025) to 111M (Dec 2025), 154M (Jun 2026) and 208M (Nov 2026). Raw counts "include tests, infrastructure traffic, repeated service calls, and self-directed usage." — [agenteconomy.to, 28 Nov 2026](https://agenteconomy.to/stats/x402-transactions)
- Trailing 30 days to 29 Nov 2026: $129,794 volume (vs $221,325 the prior 30 days, -41.4%); 3,575,759 transactions (-59.1%); Base 95.2% ($123,521), Solana 4.8% ($6,272). 7,282 services indexed (24 verified), 195,148 endpoints, 161 facilitators. — [402radar, 29 Nov 2026](https://402radar.io/stats)
- September 2026 ("organic" means ≥$100 revenue, ≥3 distinct buyers, average payment ≥$0.001, facilitator wallets excluded): 78 businesses earned organic revenue (-46 vs August), out of 19,015 wallets that received anything. Organic 30-day volume was about $1.2M (raw $1.4M). The top 10 wallets held 79% of volume, the median wallet earned $0.04, and there were about 3.1k daily paying agents. Facilitator share: Coinbase 46%, PayAI 23%. — [x402stats.io, State of x402, Sept 2026](https://x402stats.io/reports/2026-09)
- **Conflict:** x402stats puts September organic volume at about $1.2M per 30 days, while 402radar puts late-November total volume at about $130k per 30 days. The difference likely reflects methodology (402radar's "attributed economy") plus a real decline. Neither tracker is audited.

**Independent research (as summarized by Qatom, a competing payments vendor, with primary links)**
- Visa and Artemis: adjusted x402 volume of about $15.0M across about 109.6M transactions through 21 Apr 2026, averaging about $0.14. — via [Qatom, 15 Oct 2026](https://www.qatom.ai/learn/x402-in-2026), primary: [Forkast](https://forkast.news/visa-artemis-the-0-14-reality-of-agent-commerce/)
- Visa's Cuy Sheffield (Jul 2026): adjusted about $19M across about 134M transactions, with about 4,000 wallets making about 90% of adjusted spending. — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [The Defiant](https://thedefiant.io/news/infrastructure/visa-s-sheffield-pegs-adjusted-x402-volume-at-19m)
- TRM Labs (Sep 2026): 198.9M settlements and about $52.7M, of which $25.62M looked like likely commerce. **Only 0.6%–7.5% of screened commerce by value came from AI agents.** — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [Decrypt](https://decrypt.co/378103/ai-agents-spending-money-research)
- Academic study of 136.7M Base settlements over 280 days: 21.20% fictitious, and 63.78% settled within a linked cluster. "Settlement count measures manufacturability, not adoption." — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [arXiv 2607.12575](https://arxiv.org/abs/2607.12575)
- Artemis via CoinDesk (Mar 2026): about $28,000 and 131,000 transactions a day, with about half of transactions judged artificial. — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [CoinDesk](https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet)
- USENIX Security 2026 study of 15 facilitators (serving more than 60,000 sellers and 360,000 buyers, about 99% of transactions) found 49 security-rule violations and 31 new vulnerabilities, including "Free Shopping" (service without payment). The issues were disclosed and mitigated, including by Coinbase. The base protocol has no refund or dispute mechanism, and verification does not lock funds. — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [arXiv 2607.19545](https://arxiv.org/abs/2607.19545)
- Governance: Coinbase contributed x402 to the x402 Foundation (Linux Foundation) on 2 Apr 2026. Premier members include AWS, American Express, Cloudflare, Coinbase, Google, Mastercard, Shopify, Solana Foundation, Stripe and Visa. — via [Qatom](https://www.qatom.ai/learn/x402-in-2026), primary: [Coinbase CDP docs](https://docs.cdp.coinbase.com/x402/support/x402-foundation)

**Who earns and for what (30 days to 29 Nov 2026)**
- Revenue by category: LLM Inference $45,074 (371 sellers); On-chain Data $40,792 (326); Other $29,658 (763); Utility & Tools $4,926 (27); Web Search $3,160 (91); Crypto Prices $1,413 (95); Commerce $574 (26); Content Extraction $448 (104); Finance & FX $344 (58); Prediction Markets $329 (35); Social Intelligence $205 (31); Data Enrichment $162 (94); AI Media $147 (100); Weather $97 (22); Compliance & Risk $71 (94); News $9.71 (28). — [402radar](https://402radar.io/stats)
- Top earning x402 APIs: Meridian $41,056 (1,686 tx); ax1.vc / Console $36,455 (1.86M tx); Dtelecom $18,104 (8,333 tx); BlockRun.ai $5,538; X Pay $5,086; Clashofcoins $3,685; "Claude" (a listing name, likely a reseller, unverified) $1,795; Laso $1,251. — [402radar](https://402radar.io/stats)
- Catalogue supply by category: Other 2,530; LLM Inference 1,309; On-chain Data 697; Web Search 357; AI Media 322; Content Extraction 292; Data Enrichment 271; Compliance 242. — [402radar](https://402radar.io/stats)
- Raw seller counts are much higher (for example, 85,264 "unique sellers" with about $717K 30-day volume in an Aug 2026 report), but these include dust and spam wallets. *Snippet-only* — [x402 Supply reports](https://x402supply.com/reports)

### Inferences
- $8,700 a month would be about 6.7% of the entire late-November x402 30-day volume ($129,794), more than any category except LLM inference and on-chain data. Excluding the top 10 wallets in September, the remaining ~68 organic sellers shared roughly $250k, a mean of about $3.7k each, skewed.
- Categories a non-crypto faceless seller could plausibly enter (Web Search, Content Extraction, Data Enrichment, Compliance, Weather, News) each earned between $10 and $3,200 in total across 22–104 sellers in 30 days. Supply (catalogue counts) vastly exceeds demand in these categories.
- x402 does not need a payment processor account to receive USDC, but turning USDC into USD needs an exchange or off-ramp account under the human's identity. Security research shows sellers must settle before delivering to avoid "free shopping."
- Evidence that agents are the buyers is weak: TRM's 0.6–7.5% agent share suggests most "agent payments" are scripts, tests or wash activity.

### Gaps
- A claim that Visa's crypto lead said x402 plus MPP on-chain agent payment volume is about $50,000 a week and flat for 6–8 months appeared only in a search summary with no traceable URL. Unverified.
- A Bloomberg-attributed figure ($24M, 94k buyers, 22k sellers in 30 days, roughly early 2026) appeared only in a search summary. Unverified and dated.
- No named small or independent x402 seller with disclosed sustained monthly revenue in a non-crypto category was found.

---

## 4. Stripe agentic commerce, ChatGPT Apps and Instant Checkout, Claude apps: can small sellers earn today?

### Takeaway
Not directly through the AI platforms. OpenAI's Instant Checkout (ACP with Stripe) was pulled back in March 2026 after only about 12–30 Shopify merchants went live. The ChatGPT app directory (about 300 apps by mid-2026) still has no developer revenue share or digital-goods selling as far as sources show. Claude's Marketplace lists but does not pay. What remains usable for a small seller is Stripe's own tooling: an ordinary Stripe account plus Stripe's machine-payments support (MPP and x402) to charge agents per call. Demand still has to come from somewhere else.

### Cited Findings
- OpenAI launched Instant Checkout powered by the Agentic Commerce Protocol, built with Stripe, in Sep 2025. Stripe merchants could enable it "in as little as one line of code." **Older (2025)** — [OpenAI, "Buy it in ChatGPT"](https://openai.com/index/buy-it-in-chatgpt/)
- Instant Checkout was pulled back in March 2026. CNBC reported on 20 March that OpenAI was ending it in favor of retailer apps, and other sources give 5 or 24 March. Live merchants were estimated at about 30 Shopify merchants by Feb 2026 (Forrester) or about 12. OpenAI's merchant page says it is "moving away from a standalone Instant Checkout experience in ChatGPT." — summarized across [Digital Silk](https://www.digitalsilk.com/digital-trends/digital-trends-chatgpt-ecommerce/), [eSEOspace](https://eseospace.com/blog/what-happened-to-chatgpt-instant-checkout/), [Brandefyn](https://www.brandefyn.com/blog/chatgpt-instant-checkout-retired), [Presenc AI](https://presenc.ai/research/chatgpt-instant-checkout-shutdown-analysis-2026) (secondary; primary CNBC article not opened)
- Stripe shipped its "Agentic Commerce Suite" on 11 Dec 2025, and the ACP spec was still in beta. — [Eco support explainer](https://eco.com/support/en/articles/14845478-acp-agentic-commerce-protocol-explained) (secondary)
- Stripe docs list "machine payments," including the Machine Payments Protocol (MPP) and x402, for charging for tool calls and HTTP requests. Merchants return a 402 Payment Required response and accept payment via MPP or x402 through PaymentIntents. — [Stripe docs, Agentic commerce](https://docs.stripe.com/agentic-commerce) (snippet-level; page not opened in full)
- ChatGPT Apps: OpenAI opened app submissions and an app directory. Developers "can link out... to their own websites or native apps to complete transactions for physical goods" and OpenAI is "exploring additional monetization options over time, including digital goods." **Late 2025** — [OpenAI, "Developers can now submit apps to ChatGPT"](https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/)
- As of July 2026, there were about 300 apps in the ChatGPT directory about six months after launch, against about 900M weekly users. Selling digital goods, subscriptions or in-app services directly in ChatGPT was not allowed, and broader developer monetization was "promised for later this year." — [li.solutions, Jul 2026](https://li.solutions/blog/chatgpt-apps-sdk/)
- Claude Marketplace (Sep 2026): listing via submission, no developer revenue share reported (see section 2). — [justinmckelvey.com](https://justinmckelvey.com/blog/claude-plugins)
- Apify's Run conference (Nov 2026) featured speakers from OpenAI and Stripe and focused on "building, connecting, and monetizing tools for the next generation of AI applications." — [Apify press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html)

### Inferences
- For a faceless independent seller, the AI-platform "storefronts" (ChatGPT apps, Claude directory) offer discovery but no checkout or payout. Revenue has to run through the seller's own Stripe account (subscriptions or metered API keys), Stripe MPP or x402 per-call billing, or a marketplace that bills (Apify, RapidAPI).
- Agentic checkout as it actually exists (ACP and Instant Checkout) was designed for physical-goods retailers and did not reach scale even there, so it is not a route for selling tools or data.
- Stripe account opening requires the human's legal identity, a bank account and tax information. This is general Stripe practice and was not re-verified here.

### Gaps
- No confirmed OpenAI announcement (Aug–Nov 2026) of developer revenue share or digital-goods checkout in ChatGPT apps was found. It may exist; the search index returned nothing.
- A single unverified late-Nov 2026 claim that Shopify turned on agentic checkout in ChatGPT on 23 Nov 2026. No corroboration found.
- No volume data for Stripe MPP specifically, and no named small seller earning through Stripe machine payments.
- MPP's relationship to Tempo (agenteconomy.to has an "x402 vs Tempo MPP" page) was not researched.

---

## 5. API marketplaces (RapidAPI and alternatives): dead or alive for small sellers?

### Takeaway
RapidAPI is alive but diminished and more expensive. It is now part of Nokia (Nov 2024), still accepts independent providers with no review for personal APIs, and draws about 1.17M visits a month. Since 15 Nov 2025 it keeps a 25% fee (up from 20%) and pays only via PayPal, 5–9 weeks after the charge. Alternatives (Zyla, API.market, Apify) take about 20%. RapidAPI has added MCP access to listed APIs, so it is also a quiet agent channel.

### Cited Findings
- Nokia acquired Rapid's technology assets and R&D unit on 13 Nov 2024. Rapid was once valued at $1B and cut headcount by 82% after 2023 CEO changes (per TechCrunch). The hub still runs at rapidapi.com under a "Now part of Nokia" logo, with a Nokia Network as Code banner on the homepage. — [AgentLaunch, 20 Nov 2026](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)
- Fee: a flat 25% marketplace fee on every payment since 15 Nov 2025 (was 20%), with PayPal fees on top. Payouts are **PayPal only**, and a month's charges are paid at the end of the following month (about 5–9 weeks). W-9 forms are available from support. Refunds and chargebacks are deducted from payouts. — [AgentLaunch](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)
- Listing is free, with no editorial queue for a personally owned API. There are up to 4 public plans, and the suggested ladder is $0 / $25 / $75 / $150. Sign-up was open on 20 Nov 2026. Traffic is about 1,165,000 visits a month, DR 83. "MCP for APIs" has been rolled out across the hub. Example: JSearch had 90,424 subscribers. — [AgentLaunch](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)
- Alternatives, all live on 20 Nov 2026: Zyla API Hub 20% (99.8% uptime minimum); API.market up to 20% (550+ APIs, 80+ providers); Apify 20% plus platform costs; AWS Marketplace 3% for SaaS public offers; Postman API Network offers no selling. — [AgentLaunch](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)

### Inferences
- RapidAPI is viable for small sellers but is mostly a human-developer marketplace with legacy traffic. A 25% fee plus PayPal fees and slow payouts make it worse than Apify for scraping or data products. It may be useful as an extra listing for an API already built, since MCP-for-APIs adds agent reach at no extra work.
- The flagship APIs have very large subscriber bases (JSearch about 90k), so generic categories are entrenched.

### Gaps
- No 2026 data on RapidAPI total provider payouts or the number of providers earning meaningful revenue.
- No independent confirmation of RapidAPI traffic trend (growth or decline) beyond the single AgentLaunch figure.

---

## 6. What agents actually pay for, and which categories are already saturated

### Takeaway
Measured agent-facing spend is concentrated in (a) LLM inference resale and on-chain/crypto data on x402, and (b) web data extraction on Apify: social media, ads libraries, e-commerce and marketplaces, jobs, real estate, and leads. Apify has formally declared social media, Google, e-commerce, apps and code, business registries and compliance, and news, finance and monitoring as oversupplied. Openings that sellers report are narrow, job-specific or regional sources, and data that needs maintenance against frequent site changes.

### Cited Findings
- x402 revenue (30 days to 29 Nov 2026): LLM inference $45k and on-chain data $41k dominate. Web search $3.2k, content extraction $448, data enrichment $162 and compliance $71 are tiny, while their catalogue supply is large (Web Search 357 services, Content Extraction 292, Data Enrichment 271, Compliance 242). — [402radar](https://402radar.io/stats)
- Apify oversupplied categories (19 Nov 2026): social media; Google SERP and Maps; online stores and marketplaces; apps and code; business data (registries, compliance/ESG, Yellow Pages); news, finance and monitoring. Apify's advice: "build for a job rather than for a site" (example: Instagram comment sentiment for brand monitoring rather than a generic Instagram scraper). — [Apify blog](https://blog.apify.com/apify-store-search-update/)
- Agent-called Actors in one fleet: an Instagram AI transcript extractor (2,496 MCP runs) and an AliExpress product scraper (818 MCP runs, 95% paid), mostly e-commerce and property data. — [DEV / Apify blog, SIÁN](https://dev.to/apify/what-ai-agents-see-when-they-call-your-apify-actors-1hhn)
- Newcomer revenue came from the Google Ads Transparency scraper (64% of profit) and a YouTube ads variant, where one customer ran about 5,000 runs in 5 days. Revenue swings depend on a few large jobs. — [DEV, pulsedata](https://dev.to/fade97/three-months-of-selling-scrapers-on-the-apify-store-with-the-real-numbers-5fd0)
- Niche winners: Welcome to the Jungle (EU jobs), Skool (communities), Storeleads, ZipRecruiter, Airbnb host enrichment. Losers: head-to-head LinkedIn, Amazon and Instagram, with 5–15 competing Actors per major site. — [Apify blog, Reynaud](https://blog.apify.com/building-98-actors-on-apify-store/)
- Agents are "better callers": an 86.9% success rate vs 47.9% for humans in Console. They read the input schema literally, and silent-empty results cause agents to report failures as facts. — [DEV / Apify blog, SIÁN](https://dev.to/apify/what-ai-agents-see-when-they-call-your-apify-actors-1hhn)
- "Breakage is the moat": sources that change shape often scare off competitors. Design "one clear action" that an agent can pick from a short description and schema. — [Reinventing.AI](https://www.reinventing.ai/blog/apify-actor-passive-income)

### Inferences
- Agents choose tools by function, as the hypothesis assumes: they select from schema and description, and the most-used Actor wins on success rate and price. This supports the faceless-seller premise. But function-based selection also favors the incumbent with the most usage and the lowest price, so new sellers face a cold-start problem rather than a brand problem.
- The largest pools of non-crypto agent-facing money are concentrated in data that is hard to get and keep working (anti-bot sites, frequently changing layouts, ads libraries, niche or regional sources). That is exactly the work that cannot be replicated with a single prompt, because the value is in ongoing maintenance and infrastructure such as proxies.
- Saturated, or reachable by prompt: generic scrapers of major platforms, simple utilities, format conversion, generic web search wrappers, crypto price feeds.

### Gaps
- No cross-platform dataset on agent spend by category outside x402 (Apify does not publish category revenue).
- No data on agent demand for verification services (identity, email or phone verification), compute resale or niche datasets beyond the small x402 "Compliance & Risk" ($71/30d) and "Data Enrichment" ($162/30d) figures.

---

## 7. Channel-by-channel: time to first dollar, human requirements, saturation, build-it-yourself risk

### Takeaway
Apify is the only channel with proven, recurring, non-crypto payouts at meaningful scale and with billing, KYC and payout infrastructure handled. A documented newcomer needed about 2 months to a first payout of $222 and about 3 months to reach about $280 a month. Every channel needs the human for identity verification, payout accounts and tax forms. Saturation is high wherever building is easy, and the defensible part of any offer is ongoing maintenance of hard data sources, not code a buyer could generate.

### Cited Findings
- **Apify, time to first dollar:** launched 19 Aug 2026, $2.67 revenue in the remaining days of August, first payout of $222.08 on 22 Oct 2026 (about 9 weeks). — [DEV, pulsedata](https://dev.to/fade97/three-months-of-selling-scrapers-on-the-apify-store-with-the-real-numbers-5fd0). Another creator's first Actor got its first run after about 1 week, and revenue became "meaningful but inconsistent" in months 3–4. — [Apify blog, Reynaud](https://blog.apify.com/building-98-actors-on-apify-store/)
- **Apify, human requirements:** identity verification/KYC before payout (*snippet-only* — [Apify store publishing terms](https://github.com/apify/apify-docs/blob/master/sources/legal/latest/terms/store-publishing-terms-and-conditions.md)); a PayPal or Wise account ($20 minimum) or bank ($100 minimum, SWIFT fees) — [DEV, pulsedata](https://dev.to/fade97/three-months-of-selling-scrapers-on-the-apify-store-with-the-real-numbers-5fd0)
- **Apify, saturation:** more than 100,000 Actors (Oct 2026), up from about 54k (mid-2026) — [press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html), [Reinventing.AI](https://www.reinventing.ai/blog/apify-actor-passive-income). Low-usage Actors in crowded categories are delisted from Store search (19 Nov 2026) — [Apify blog](https://blog.apify.com/apify-store-search-update/)
- **Apify, build-it-yourself risk:** Apify AI lets users build new Actors via natural language — [press release](https://www.globenewswire.com/news-release/2026/11/10/3399579/0/en/apify-unveils-new-ai-agent-capabilities-and-server-actors-to-support-growing-demand.html). Apify itself says building is "no longer what sets it apart," and that maintenance and support matter now — [Apify blog](https://blog.apify.com/apify-store-search-update/)
- **Apify, ongoing labor:** a 98-Actor catalog needs 15–20 hours a week, and a new Actor takes 4–8 hours to build with a mature template — [Apify blog, Reynaud](https://blog.apify.com/building-98-actors-on-apify-store/)
- **RapidAPI:** free to list, live immediately for personal APIs, payout at the end of the month after the charge (5–9 weeks), PayPal only, W-9 for US sellers, 25% fee — [AgentLaunch](https://www.agentlaun.ch/blogs/how-to-list-api-on-rapidapi)
- **x402:** settlement is instant in USDC on-chain, but organic demand is about 78 businesses (Sep 2026) and declining volume (-41% in Nov). The protocol has no refunds or disputes, and facilitator vulnerabilities enabled non-payment — [x402stats](https://x402stats.io/reports/2026-09), [402radar](https://402radar.io/stats), [Qatom](https://www.qatom.ai/learn/x402-in-2026)
- **Paid MCP marketplaces:** MCP Marketplace uses Stripe Connect (85/15). No volumes disclosed — [MCP Marketplace](https://mcp-marketplace.io/blog/state-of-mcp-monetization-2026)
- **Claude Marketplace:** submission requires a paid Claude plan (Pro, Max, Team or Enterprise), and no revenue share was reported — [Crypto Briefing](https://cryptobriefing.com/claude-plugin-mcp-connector-submission-portal/), [justinmckelvey.com](https://justinmckelvey.com/blog/claude-plugins)
- **ChatGPT apps:** no in-ChatGPT selling of digital goods as of Jul 2026, link-out only — [li.solutions](https://li.solutions/blog/chatgpt-apps-sdk/)

### Inferences
Channel summary (inference from the findings above; not a sourced table):

| Channel | Pays independents today? | Realistic time to first $ | Human must supply | Saturation | Buyer could just prompt it? |
|---|---|---|---|---|---|
| Apify Store (PPE, incl. MCP and agent calls) | Yes, more than $1.7M a month in total; average about $380 per developer | First sale in days to weeks; first payout about 2 months | KYC, PayPal/Wise/bank, tax info | Very high in 6 named categories; open elsewhere | Partly; Apify AI builds Actors. The moat is maintenance, proxies and reliability |
| RapidAPI and similar API hubs | Yes, at 25% fee (Rapid) or about 20% (others) | Listing same day; payout 5–9 weeks after first charge | PayPal, W-9 | Entrenched leaders in generic categories | Same as above |
| x402 self-hosted endpoint | Barely: about 78 organic sellers, top 10 take 79% | Instant settlement once a buyer exists; buyers are scarce | Crypto wallet, off-ramp exchange KYC to reach USD | Supply far exceeds demand in non-crypto categories | Yes for simple utilities |
| Paid MCP marketplaces (MCP Marketplace, MCPize) | Claimed; no verified totals | Unknown | Stripe Connect KYC | Unknown, small buyer base | Yes for most utility MCPs |
| Claude Marketplace / ChatGPT app directory | No payouts; distribution only | N/A (must monetize via own billing) | Paid plan or developer account, review | 2,000+ Claude listings; about 300 ChatGPT apps (mid-2026) | Varies |
| Stripe self-billing (subscriptions, metered keys, MPP/x402) | Yes, in principle; demand self-sourced | Depends entirely on own distribution | Stripe KYC, bank account, tax | N/A | Varies |

- Against the $2,000/week target: the only channel with evidence of individuals at that level is Apify's top tier (>$10k MRR "most successful"). Documented newcomers are 1–2 orders of magnitude below it after three to six months. Reaching the target would most plausibly take a large, actively maintained portfolio in non-crowded niches over many months, and still with high variance (one seller's revenue depended on a handful of big customer jobs).
- The faceless hypothesis is partly supported. Agents and Store buyers choose by function, price, success rate and usage, not personality. But the new Apify search rules mean a seller must bootstrap initial usage outside the Store, which is easier with a public face or community presence. Google SEO via apify.com pages is the main faceless alternative.

### Gaps
- No source quantifies how many new Apify sellers reach $1k or $10k a month, or how long it takes. The two detailed accounts are self-selected and one withheld revenue.
- Exact current KYC and tax-form requirements for Apify payouts to US individuals (for example, whether a W-9 is required) were not verified on a primary Apify page.
- No data on the effect of Apify's 19 Nov 2026 search change on new-seller revenue; it is too recent.
