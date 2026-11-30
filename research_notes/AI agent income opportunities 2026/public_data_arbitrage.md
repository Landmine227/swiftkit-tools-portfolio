# Public-Data "Latency Arbitrage" Businesses (US, as of Nov 30, 2026)

Labels used below: **[V]** = read directly on the vendor's or agency's own page during this research (Nov 30, 2026); **[S]** = taken from search-result excerpts or third-party pages, not opened in full; **[C]** = a vendor or seller claim or a self-reported figure that no independent source confirms. Many pricing figures come from competitor-run comparison sites (CivicIQ, Fed-Spend, GovContractFinder), and I flag those where they appear. Some sources are older than 2025, and I mark them as older.

---

## 1. New business filings (state Secretary of State data): sellers, prices, buyers, freshness, state restrictions

### Takeaway
Raw new-LLC and new-corporation feeds are now a **commodity**. In 2026 the Apify Store lists well over a dozen "new business filings" scrapers at about **$1.25–$20 per 1,000 records**. Florida publishes a **free daily file**, and several states (CO, NY, OR, CT, WV) publish open or bulk data. Packaged subscriptions sell for **$49–$599/month**, and several of them look like recently launched AI-built storefronts. Freshness alone is not scarce in this category. Any edge would have to come from enrichment (phone and email for the new owner), from coverage of states that don't publish clean feeds (DE, CA, TX charters), and from fitting the feed into a specific buyer's workflow.

### Cited Findings
- **Apify marketplace supply glut [S]:** One search turned up roughly 19 Apify actors selling daily new-business-filing feeds, priced per 1,000 records from **$1.25** (cheapest) through $2–$5 (several) up to **$20.00** (most expensive). Some charge per record, for example **$0.003/record**. Coverage is usually CO, NY, OR, CT, FL, TX, PA. Examples: [scrapemint new-business-registration-leads](https://apify.com/scrapemint/new-business-registration-leads), [whetstonetools 6-state monitor ($3/1K)](https://apify.com/whetstonetools/new-business-filings-monitor), [pink_comic NY DOS monitor ($2/1K)](https://apify.com/pink_comic/new-york-business-leads), [lergassy "$4/1K"](https://apify.com/lergassy/us-business-filings), [tidyfold CO/NY/OR](https://apify.com/tidyfold/new-business-filings), [great_pistachio daily feed](https://apify.com/great_pistachio/us-new-business-filings).
- **[C]** One Apify actor says "lead list services sell the same public data for **$50 to $200 a month**" while charging $10/1,000 rows itself. This is a seller's marketing claim. — [Apify new-business listings (e.g., scrapemint)](https://apify.com/scrapemint/new-business-registration-leads)
- **Coverage gaps [S/C]:** One vendor says Florida (Sunbiz), Delaware and California do not publish their registries as open-data APIs. Another says New York and Oregon list only active businesses, and that Texas publishes *new sales-tax permits*, not SOS charters. — [Apify listings](https://apify.com/devilscrapes/new-business-filings-leads-scraper.md). **Partly contradicted:** Florida does publish **free daily bulk files** over SFTP, generated each work day with that day's filings, plus quarterly full files (cordata.zip). These cover corporations, LLCs and LPs. — [FL Division of Corporations – Daily Data [S]](https://dos.fl.gov/sunbiz/other-services/data-downloads/daily-data/); [Data Downloads](https://dos.fl.gov/sunbiz/other-services/data-downloads/). A 2026 third-party guide says there is "no official API" for Sunbiz, only the free SFTP feeds. — [GlobalDatabase](https://www.globaldatabase.com/florida-sunbiz-company-search-what-data-is-free-whats-paid-and-whats-not-available-2026)
- **Colorado** publishes its business-entities dataset on data.colorado.gov with daily updates [S]. — [Apify listings summary](https://apify.com/tidyfold/new-business-filings)
- **State bulk-data sale terms (2026 guide, read in full) [V]:** The West Virginia SOS bulk data service has a "New Companies" file that is generated daily, plus a weekly version every Monday. Minnesota SOS sells an active-business dataset for **$30**, updated weekly. OpenCorporates is free for open-data projects and paid for commercial use. Data Axle Reference Solutions is free through libraries with a 250-record export cap. ZoomInfo costs about **$14,995/yr** minimum. Crunchbase runs **$29–$49/user/mo**. — [Prospeo, "How to Find Newly Registered Businesses in 2026"](https://prospeo.io/s/how-to-find-newly-registered-businesses)
- **States that charge commercial users differently [S]:** Minnesota sells bulk corporate data to commercial users at a fixed fee and has a separate free request form for non-commercial users ([MN commercial form](https://sos.mn.gov:443/media/5124/bulkrequestcorp_commercialusers.pdf)). Kentucky charges subscribers a monthly fee, and the fee changes if the use becomes commercial ([KY Bulk Data Service](https://sos.ky.gov/bus/Pages/Bulk-Data-Service.aspx)). West Virginia asks buyers whether they will resell and makes resellers sign a separate commercial-resale contract ([WV form](https://apps.wv.gov/SOS/BulkData/Content/BED_RequestForm.pdf)). Indiana charges bulk-data fees that it describes as typically for commercial buyers ([75 IAC 9-3-2](https://www.law.cornell.edu/regulations/indiana/75-IAC-9-3-2)).
- **Packaged subscription competitors (2026) [S/C]:**
  - DayOneLead: **$49/month** "for every live state, new verified leads every morning" (Toolradar, checked Nov 2026). — [Toolradar](https://toolradar.com/tools/dayonelead)
  - DailyLeadPro: from **$49/month**, leads "from government filings and public records." — [Product Hunt](https://www.producthunt.com/products/dailyleadpro)
  - DataSignal AI, targeting insurance: **$149 / $349 / $599 per month**, month-to-month. — [datasignalai.pages.dev/insurance](https://datasignalai.pages.dev/insurance/)
  - Another storefront: [firstfiled.pages.dev](https://firstfiled.pages.dev/) (no price captured).
  - Cobalt Intelligence offers a Secretary-of-State data API aimed at business verification (KYB), not lead generation. — [Startups for the Rest of Us ep. 703](https://www.startupsfortherestofus.com/episodes/episode-703-the-accidental-saas-entrepreneur)
- **Restrictions on solicitation use:** I found no state *business-entity* bulk-data rule that expressly bans solicitation. The closest are Illinois's bar on commercial solicitation for bulk *driver/ID* data ([Ill. Admin. Code tit. 92 §1002.60](https://www.law.cornell.edu/regulations/illinois/Ill-Admin-Code-tit-92-SS-1002.60)) and Michigan's statute limiting personal information in bulk records to permitted uses ([MI SOS / MCL](https://codes.findlaw.com/mi/chapter-28-michigan-state-police/mi-comp-laws-28-300/)). Neither is about business filings. [S]

### Inferences
- In this niche, an agent's ability to scrape is matched by dozens of existing Apify actors and by several $49/mo storefronts, many of which appear to have been built by other agents. The rejected "one-off artifact a buyer could prompt for" risk applies here too: a buyer can rent an Apify actor for under $5 per 1,000 rows. What the buyer pays for is a cleaned, deduplicated, enriched daily feed sent to the tool they already use (CRM, dialer, mail house) for *their* territory. They are not paying for the raw rows.
- Where a small operator could win: (a) a vertical-specific feed such as "new restaurant LLCs + health permit + liquor license application in Metro X" for POS, merchant-services or insurance reps; (b) enrichment by matching the registered agent or organizer to a phone or email, which costs money (skip-trace runs about 10–12¢/contact; see PropStream add-ons in §5); (c) states without clean feeds.
- Arithmetic: $2,000/week ≈ **$8,670/month**. At $49/mo that takes about 177 paying subscribers. At $149/mo it takes about 58, and at $599/mo about 15. Selling raw rows at $1–$20 per 1,000 cannot reach the target.

### Gaps
- I found no verified list of incumbents built specifically for insurance or merchant-services new-business leads, and no prices from legacy list houses (Data Axle/infoUSA, Salesgenie). Their pricing is behind quotes.
- I found no statistic on how quickly states publish filings (same day vs. weekly) across all 50 states. Only FL (daily), CO (daily), WV (daily/weekly) and MN (weekly) are sourced.
- I found no source on buyer conversion rates or churn for new-business lead lists.
- I could not confirm Delaware's or California's bulk-data terms or prices.

---

## 2. Building permits: incumbents, pricing, buyers, data-access difficulty

### Takeaway
Permits are the strongest "fresh data is still scarce" case. Many cities expose permits through Socrata open-data APIs, but the long tail of jurisdictions sits behind dozens of incompatible portals. Incumbents price high: Shovels **$599–$999/mo**, ConstructConnect **$117–$199/mo per market per seat** up to **$10k+/yr**. Small permit products already exist at **$9–$15** entry prices, though, and Apify sells city permit feeds at **$3–$100 per 1,000 records**. A single operator's best angle is **one metro, one trade, and a lead-to-action product** (for example, the "new pool permit → pool-fence and landscaping companies" pairing). Selling raw permit data is the weak angle.

### Cited Findings
- **Shovels pricing [V]:** Free $0/mo (500 credits, 1 year of history, up to 10 results per query). **Basic $599/mo** (25,000 credits, full history, 1 seat). **Pro $999/mo** (50,000 credits, up to 2 seats). Enterprise is custom. "1 credit = 1 record." Plans are billed monthly. Datasets include permits, contractors, zoning "decisions", properties, and "residents… with contacts". Shovels also sells an Enterprise Data License through Snowflake, Databricks and BigQuery, plus a CLI "built for terminals and AI agents". The industry pages it targets are building materials, construction tech, energy and climate, homebuilders, home services, real estate, telecom, research, and insurance. — [shovels.ai/pricing](https://www.shovels.ai/pricing)
- **[S, secondary AI-generated report]:** Shovels reportedly dropped upstream licensing in favor of first-party data collection in 2025–26, and its permit count fell from more than 200M to about **178M**. — [Sacra](https://sacra.com/chat/h/7f1d47bc-6c87-45fb-894a-afce94a4ad55/)
- **ConstructConnect pricing [V]:** Project Intelligence Starter is **$129/mo billed monthly or $117/mo billed annually**, per market and per seat. Professional starts at **$199/mo** per market per seat on an annual contract. Premium starts at **$10,000/yr**. Coverage is commercial bidding and planning projects. — [constructconnect.com/pricing](https://www.constructconnect.com/pricing)
- **Construction Monitor [S, undated/older]:** Publishes weekly, with PDF or CSV export depending on subscription. Prices depend on population and permit volume. One example: Los Angeles at **$96/1 mo, $540/6 mo, $960/yr** (undated JLC article). — [JLC](https://www.jlconline.com/business/sales/pulled-permits-as-a-source-of-leads). It is also resold through D&B, which describes "tens of thousands of residential, commercial, and solar construction projects" collected weekly. — [D&B Marketplace](https://www.dnb.com/en-us/marketplace/data/construction-monitor.html)
- **Self-serve permit-API challengers [S]:** Zabalist's August 2026 comparison shows PermitStack running from a Free tier (100 requests/day) to Business at **$149/mo**, with custom Enterprise above that. It also states that permit data "lives behind **50+ separate permit portals with no unified free API** – the exact fragmentation Shovels (quote-gated) and BuildZoom monetize." Note: Shovels now publishes its prices, so the "quote-gated" description is out of date. — [Zabalist vs PermitStack](https://www.zabalist.com/compare/permitstack); [Zabalist API pricing](https://www.zabalist.com/developers/pricing)
- **Indie permit products [S/C]:**
  - Permit Ledger sells filtered remodel and new-construction permit CSVs as "one-time snapshots or weekly subscriptions. Starts at **$14.99**." — [Product Hunt](https://www.producthunt.com/products/permit-ledger)
  - PermitRadar claims "1.6M+ building permits across 85+ US cities." — [Product Hunt](https://www.producthunt.com/p/permitradar)
  - PermitData sells bulk permit data by county, trade and date range, and has a free Florida dashboard. — [Product Hunt](https://www.producthunt.com/products/permitdata/makers)
  - None of these disclose revenue.
- **Open-data access:** Austin, Chicago, New York, Los Angeles and Seattle publish permits on Socrata portals with public APIs. — [DEV Community guide](https://dev.to/salimsquared/how-to-get-building-permit-data-for-any-us-city-free-from-official-open-data-3ehc). A 2026 developer post is titled "Every City Has Permit Data Online. Almost None of It Has an API. Here's How I Scraped 200 Cities." — [Hashnode](https://hashnode.com/posts/every-city-has-permit-data-online-almost-none-of-it-has-an-api-heres-how-i-scraped-200-cities/69ced2efbf11b310c8daab57)
- **Apify permit feeds [S]:** Prices run from **$3.00/1,000 results** up to "from **$100.00/1,000** permit records," usually covering a handful of open-data cities. — [lowlanddata Building Permit Monitor](https://apify.com/lowlanddata/building-permit-monitor); [esco.api NYC/Chicago/LA/SF/Austin](https://apify.com/esco.api/building-permits)
- **What contractor buyers already pay for leads (benchmark) [S/C]:** One roofing vendor says real-time roofing leads run "**$10–100+ each**" and sells flat-rate territories. — [StreetSonar pricing](https://streetsonar.onrender.com/pricing). Tracerfy charges a **$199 monthly membership** plus pay-per-lead for solar leads. — [Tracerfy solar leads](https://qa1st.tracerfy.com/solar-leads)

### Inferences
- Willingness to pay is clearly established. Shovels sells 25,000 records for $599, about **2.4¢/record**, and home-service contractors pay **$10–$100+ per lead**. The gap between a 2¢ raw record and a $10+ actionable lead is where the margin sits. It requires filtering (permit type, valuation, the homeowner as the target) and contact enrichment, which Shovels' "residents… with contacts" dataset already offers.
- Saturation is high at the national API layer (Shovels, BuildZoom, PermitStack, Zabalist, ConstructConnect). It looks low in **long-tail suburban and county jurisdictions that have no Socrata API**, which is where agent-built scrapers that need maintenance have a real but fragile edge. Portal changes will break scrapers, so ongoing human or agent maintenance is a cost.
- Time to first dollar: probably weeks. The agent can build a one-metro, one-trade feed in days, but selling to local contractors means outreach, and that needs a human identity, a phone, and compliance with CAN-SPAM and TCPA (§6).

### Gaps
- I could not find BuildZoom's current data-product pricing.
- I found no source quantifying what share of US jurisdictions offer API or bulk permit access versus portal-only access.
- I found no verified revenue for any indie permit-alert product.
- I found no buyer-side source on insurance carriers' spending on permit data. Shovels lists insurance as a target industry, but that is not evidence of spend.

---

## 3. Government contracts and bids: SAM.gov, bid aggregators, micro-purchase threshold (2026), niche bid alerts, AI-fulfilled small contracts

### Takeaway
The federal **micro-purchase threshold (MPT) is $15,000**, effective Oct 1, 2025, and the simplified acquisition threshold is **$350,000**. I found no further 2026 change. The Revolutionary FAR Overhaul is still in progress: class deviations came first, then proposed rules for 20 FAR Parts were published June 23, 2026, and I could not confirm whether final rules have been issued as of November 2026. Aggregator pricing runs from **$0–$1,999/yr** (BidNet Direct, by number of states) and **$500–$2,500/yr** (HigherGov) up to **about $11k/yr median** (GovSpend). The market is crowded with competitor comparison sites and AI-native entrants. A niche alert product (one state or city cluster, one category) can be built, but the price ceiling is low because free government sources and cheap aggregators exist. Selling AI-fulfilled micro-purchases is legally possible, but government buyers have to *find* the vendor.

### Cited Findings
- **MPT/SAT:** The Aug 27, 2025 inflation-adjustment rule raised the MPT in FAR 2.101 from **$10,000 to $15,000**, the SAT from **$250,000 to $350,000**, and the contingency-operations MPT from $20,000 to $25,000, all effective **Oct 1, 2025**. — [Federal Register 2025-16412](https://www.federalregister.gov/documents/2025/08/27/2025-16412/federal-acquisition-regulation-inflation-adjustment-of-acquisition-related-thresholds); [GSA SmartPay bulletin](https://smartpay.gsa.gov/guidance-and-audits/smart-bulletins/002/); [acquisition.gov thresholds table](https://www.acquisition.gov/tableofeffectivedatesforMPTandSAT). GSA warns that the overhaul site may not reflect the new thresholds in every Part right away [S]. Some DoD supplements cite other figures, $20,000 and $25,000, for certain purchases [S]. — [DFARS PGI 213](https://www.acquisition.gov/index%2Ephp/dfarspgi/pgi-part-213-simplified-acquisitionprocedures)
- **Purchase-card micro-purchases:** FAR 13.201 makes the government purchase card the preferred way to buy and pay for micro-purchases. A FAR 13.2 provision exempts card-paid purchases at or below the MPT from SAM verification [S; the snippet was garbled, so check the wording]. — [eCFR FAR 13.2](https://www.ecfr.gov/current/title-48/chapter-1/subchapter-C/part-13/subpart-13.2)
- **FAR overhaul status [S]:**
  - Phase one was Part-by-Part model text adopted through agency class deviations. — [Wiley](https://www.wiley.law/FAR-Overhaul-Class-Deviations)
  - In April 2026, 12 final rules were reported "still under review" at OMB/OIRA. — [Washington Technology, Apr 2026](https://washingtontechnology.com/contracts/2026/04/far-overhaul-final-rules-stall-omb-weighs-changes/413130/)
  - On **June 23, 2026**, the FAR Council published proposed rules revising **20 FAR Parts**. — [Wiley alert](https://www.wiley.law/alert-FAR-Council-Begins-Rulemaking-to-Implement-FAR-Overhaul-Proposing-Revisions-to-20-FAR-Parts); [White House/OMB, June 2026](https://www.whitehouse.gov/releases/2026/06/omb-advances-revolutionary-far-overhaul-with-formal-publication-of-regulatory-changes/); [GovExec](https://www.govexec.com/management/2026/06/federal-acquisition-overhaul-proposed-rules/414348/)
  - I found no final-rule publication between June and November 2026.
- **SAM.gov API limits [S]:** A non-federal user with no role gets **10 requests/day**. A non-federal user with a role, or a federal user, gets **1,000/day**. A federal system account gets **10,000/day**. Requests over the limit return HTTP 429 and a temporary block. One Apify actor claims 40/day for new accounts, which conflicts with the official figure. — [open.gsa.gov Opportunities API](https://open.gsa.gov/api/get-opportunities-public-api/); [api.sam.gov rate limits](https://api.sam.gov/docs/rate-limits); [Entity Extracts API](https://open.gsa.gov/api/sam-entity-extracts-api)
- **Apify SAM.gov scrapers [S]:** Priced as low as **$1.50/1,000**, and "Federal Bid Alerts" monitors already exist. — [ahmed_jasarevic/sam-scraper](https://apify.com/ahmed_jasarevic/sam-scraper); [cranewell/sam-gov-monitor](https://apify.com/cranewell/sam-gov-monitor)
- **GovSpend [S]:** Sold as an annual subscription. Vendr reports a **median of $11,000/yr** across 28 purchases, with a range of **$8,050–$32,166**. — [Vendr](https://www.vendr.com/marketplace/gov-spend); [GovSpend FAQ](https://govspend.com/faq/). Fed-Spend, a competitor, cites a median of **$11,576**, range $8,500–$24,750. — [Fed-Spend](https://fed-spend.com/blog/govspend-pricing-2026-cost-alternatives)
- **BidNet Direct [S, competitor source]:** Supplier tiers are **$0, $599, $1,199, $1,999/yr** depending on the number of states (captured from the live page Aug 26, 2026). — [CivicIQ](https://civiciq.com/blog/civic-iq-bidnet-direct-pricing)
- **GovWin IQ (Deltek):** No public price. — [G2](https://www.g2.com/products/govwin-iq/pricing); [CivicIQ](https://civiciq.com/blog/how-much-does-govwin-cost-small-businesses)
- **HigherGov / GovTribe / BidPrime [S, mostly competitor sources]:**
  - HigherGov: Starter **$500/yr**, Standard **$2,500/yr**, Enterprise custom (GovContractFinder, checked July 20, 2026). — [GovContractFinder pricing guide](https://govcontractfinder.com/tools/government-contracting-software-pricing-guide)
  - GovTribe: **$1,900/seat/yr** for one seat, falling to $1,200/seat at 6+ seats. GovTribe Pro is $2,100 falling to $1,400. 7-day trial. — [GovTribe vs HigherGov](https://govtribe.com/compare/govtribe-vs-highergov); [GovTribe pricing](https://govtribe.com/pricing)
  - BidPrime: **$4,600–$9,500/yr**. — [GovContractFinder comparison report](https://govcontractfinder.com/data/government-contracting-software-comparison-report)
- **Crowding signal [S]:** Searches surfaced many vendor-run "pricing comparison" sites from newer entrants: CivicIQ, Fed-Spend, GovContractFinder, SamSearch ([SamSearch HigherGov alternatives 2026](https://samsearch.co/blog/highergov-alternatives-and-competitors-in-2026)).

### Inferences
- A niche bid-alert product priced like BidNet's per-state tiers ($599–$1,999/yr) would need about **55–175 subscribers** to reach about $104k/yr. That is a lot for a faceless operator in a market where HigherGov starts at $500/yr with full federal, state and local coverage.
- The most defensible version is likely **hyper-local and long-tail**: city, county, school-district and special-district bids posted only as PDFs on their own sites, which the big aggregators cover unevenly. Combine that with **category-specific triage** (for example, "janitorial/landscaping bids under $250k in Ohio counties, summarized with due dates and pre-bid meeting requirements"). This is inference; I found no data on aggregator coverage gaps.
- SAM.gov's 10 requests/day limit for non-federal users without a role means a SAM-based product needs a SAM role (registered entity), bulk extracts, or scraping. Each has setup or ToS implications, and the registration is tied to the human's identity.
- **Winning micro-purchases fulfilled with AI** (for example, transcription, data cleanup, small research reports under $15k) means registering a legal entity, a UEI, and often SAM (needed above the MPT or for non-card payment). It also takes human-led relationship selling to contracting officers and card holders. Time to first dollar is likely months. This is inference; I found no case-study evidence.

### Gaps
- Whether any RFO final rules were published between June and November 2026, and whether they change the MPT, is unconfirmed.
- I found no data on how much of state and local bid volume the major aggregators *miss*.
- I found no verified revenue for any small or solo bid-alert business.
- I found no evidence of solo operators winning micro-purchases with AI-fulfilled deliverables.

---

## 4. Grants: grant-alert/matching services, pricing, and ethics of contingency grant writing

### Takeaway
Grant discovery is a mature, priced market. Instrumentl runs about **$299–$999/mo** (annual), GrantWatch **$22/week, $49/month, about $249/yr**, and GrantStation **$199–$699/yr**. Professional ethics codes **prohibit percentage or contingency compensation** for grant writers, which rules out the obvious "write it with AI, take a cut if funded" model with reputable nonprofits.

### Cited Findings
- **Instrumentl [S]:** Four tiers in 2026: **Discover $299/mo** (annual; $349 month-to-month, 3 users), **Pre-Award $499/mo**, **Full Lifecycle $999/mo** (annual; $579 and $1,159 monthly), and custom Enterprise. 14-day free trial. — [AIToolsBakery, 2026](https://aitoolsbakery.com/blog/instrumentl-pricing/). Visualping reports that the Discover monthly price changed from **$349 to $326**. — [Visualping](https://visualping.io/pages/instrumentl-pricing-alerts-4894411). Capterra still lists older tiers ($179–$899). — [Capterra](https://www.capterra.com/p/233384/Instrumentl/pricing/)
- **GrantWatch [S]:** Weekly **$22**, monthly **$49**, quarterly **$100**. — [GrantWatch plans](https://grantwatch.com/plans.php). Annual **$249** per an April 2026 review. — [GrantSights](https://grantsights.com/blog/grantwatch-review-alternative-2026)
- **GrantStation [S, conflicting]:** Public listing at **$199/1 yr or $299/2 yrs**, while its About page and TechSoup still show **$699/yr** regular. — [GrantSights June 2026](https://grantsights.com/blog/grantstation-review-alternative-2026)
- **Candid (Foundation Directory, now merged into Candid search):** Premium and Ultimate tiers with an AI assistant. Prices were not captured. — [CASRAI guide (checked 2026-11-07)](https://casrai.org/guides/foundation-directory-online)
- **Ethics:**
  - **GPA Code of Ethics item 19:** "Members shall not accept or pay a finder's fee, commission, or percentage compensation based on grants." — [GPA Strategy Papers vol. 8.4](https://cdn.ymaws.com/grantprofessionals.org/resource/resmgr/publications/strategy_papers/gpa_strategy_papers_vol_8.4.pdf)
  - AFP has a parallel prohibition. — [AFP Standard 21 deep dive](https://afpglobal.org/ethical-standard-deep-dive-standard-21); [Nonprofit Marketing Guide](https://www.nonprofitmarketingguide.com/avoiding-unethical-pay-structures-a-guide-for-grant-writers-nonprofit-professionals/)
  - A minority view (2010 blog, **older**) argues that a percentage can be ethical if it is reasonable. — [Grant Goddess](https://grantgoddess.blogspot.com/2010/03/faux-ethics-debate-on-percentage.html)

### Inferences
- Generic grant alerts compete with free Grants.gov notifications (*unsourced here; see Gaps*) and with GrantWatch at $49/mo, so a faceless entrant would need a narrow niche. Examples are "state and local grants for rural fire departments in the Midwest" or "small-business grants and economic-development incentives by county." Both are long-tail, PDF-heavy sources that need daily monitoring.
- Contingency writing is effectively off the table under GPA and AFP norms. Flat-fee or subscription models are the compliant path.

### Gaps
- Candid's 2026 prices were not captured. I did not source Grants.gov's free alert feature or its API terms.
- I found no revenue evidence for niche grant-alert newsletters or products.
- I found no data on how much funders and nonprofits object to AI-drafted applications.

---

## 5. Other public-record lead sources (probate, evictions, foreclosures/pre-foreclosures, code violations, tax delinquency, liquor/health permits, USPTO, UCC, FCC/FDA, new domains, new Shopify stores)

### Takeaway
Real-estate "motivated seller" lists (pre-foreclosure, probate, tax-delinquent, vacant, liens) are dominated by low-priced all-in-one platforms: **PropStream $99–$699/mo** with 20 prebuilt lead lists and skip tracing at 10–12¢. Probate leads sell for anywhere from **$0.10 to about $2 per lead** at the cheap end, with some per-county subscriptions above that. UCC, restaurant-license and Shopify feeds are commoditized on Apify at **$2–$8 per 1,000**. Newly-registered-domain feeds sell for about **$500/mo**. Trademark-filer solicitation carries reputational and FTC deception risk, and the USPTO actively warns applicants about it. Eviction data used for tenant decisions falls under the **FCRA**.

### Cited Findings
- **PropStream [V]:**
  - Plans: **Essentials $99/mo** ($81/mo annual, $972/yr), 25,000 monthly saves and exports. **Pro $199/mo** ($165/mo annual), 50,000, with free skip tracing through the PropStream Connect bundle. **Elite $699/mo** ($583/mo annual), 100,000.
  - "20 Lead Lists" and "165+ search filters" (pre-foreclosure, liens, MLS status, and more).
  - Add-ons: skip tracing **12¢/contact** (Essentials) or **10¢** (Pro/Elite); exports from **10¢** each; postcards from **57¢**; emails **2¢**; deeds and mortgage documents **$5**.
  - [propstream.com/pricing](https://www.propstream.com/pricing)
- **BatchLeads [S, 2025 third-party]:** Four tiers from **$119/mo** to **$749/mo**, with a 40% discount for annual billing. — [REsimpli](https://resimpli.com/blog/batchleads-pricing/). In March 2026 PropStream's BatchDialer announced reduced, simplified pricing. — [BusinessWire, Mar 24, 2026](https://www.businesswire.com/news/home/20260324385159/en/)
- **Probate [S/C]:**
  - Tracerfy: **$0.10/lead** with skip tracing, no subscription. — [Tracerfy probate](https://www.tracerfy.com/leads/probate/)
  - Warren Group example: **$0.50/record**, or about $900/yr for one county at 150 records/month. — [Warren Group](https://www.thewarrengroup.com/solutions/marketing-lists/probate-leads)
  - All The Leads: reportedly **$150/mo for 25 leads, $200 for 50, $300 for 100**, custom whole-county pricing (third-party article; the vendor does not publish prices). — [FitSmallBusiness](https://fitsmallbusiness.com/probate-leads-find-buy) / [AgentAdvice 2026](https://www.agentadvice.com/best-probate-lead-sellers) (I could not confirm which of these two carried the figure)
  - PropertyLeads: exclusive leads with per-county bidding. — [PropertyLeads FAQ](https://support.propertyleads.com/support/solutions/articles/157000238737-faqs)
  - BiggerPockets posters report about **$2/lead** and "$1 each" offers (**undated/older**). — [BiggerPockets](https://www.biggerpockets.com/forums/517/topics/152244-probate-leads-most-counties-one-dollar-each)
  - A self-promotional storefront lists **$499–$2,999/mo per county feed**. It looks like an AI-agent-built site, and no sales are shown. — [openclaw-revenue.vercel.app](https://openclaw-revenue.vercel.app/products/probate-leads)
- **Tax-delinquent / code-violation lists [S, forum/anecdotal]:** One county reportedly sells a tax-delinquent list for about **$250** but requires an **affidavit restricting commercial use**. Another sells one without addresses for $150. Tax rolls are often free CSV downloads, and code violations are often searchable on city portals. A post (likely promotional) says investors pay VAs **$500–$1,000/month** to pull these lists daily. — [BiggerPockets – sworn affidavit thread](https://www.biggerpockets.com/forums/93/topics/265003-tax-delinquent-list---sworn-affidavit); [BiggerPockets code violations/tax delinquent](https://biggerpockets.com/forums/48/topics/1187636-code-violations-and-tax-delinquent-property-lists); [BiggerPockets article on list pitfalls](https://www.biggerpockets.com/posts/7324286)
- **UCC filings (buyers: merchant-cash-advance and business lenders) [S/C]:**
  - Apify actors: about **$0.02/record**, **$3.80/1K**, and daily "just-financed businesses w/ phone" feeds. — [deadwood UCC leads](https://apify.com/deadwood_data_solutions/ucc-filing-leads); [bulkleads UCC $3.80/1K](https://apify.com/bulkleads/ucc-filings-scraper)
  - An MCA lead-vendor guide claims UCC leads command "**$100–200 per lead**." This is vendor marketing. — [MCA leads pricing guide](https://master-kappa-lilac.vercel.app/blog/how-much-do-mca-leads-cost-pricing-breakdown/)
  - Maine sells UCC bulk data. — [Maine UCC bulk data](https://maine.gov/sos/cec/ucc/ucconline/bulkdata.html)
- **Restaurant / health permits [S]:**
  - Newly issued Chicago food-service licenses: **$5/1,000**. — [rook-data-tools](https://apify.com/rook-data-tools/new-food-service-license-leads)
  - Health-inspection feeds (NYC, Chicago, King County, Delaware): **$8/1,000**. — [scrapers_lat](https://apify.com/scrapers_lat/usa-restaurant-inspections-scraper)
  - Restaurant prospect lists: **$0.05/lead**. — [nexgendata](https://apify.com/nexgendata/restaurant-food-business-leads)
  - Salesgenie sells restaurant leads (no price shown). — [Salesgenie](https://www.salesgenie.com/leads/food-and-restaurant-leads)
- **USPTO trademark filings:** USPTO warns that private companies send "unsolicited requests for fees for monitoring and document filing" built from USPTO serial numbers and owner names, sometimes designed to look official. It says it lacks authority to stop them and refers victims to the FTC. — [USPTO solicitation warnings](https://www.uspto.gov/trademarks/solicitation_warnings.jsp); [USPTO warning re monitoring companies](https://www.uspto.gov/trademarks/trademark-updates-and-announcements/warning-uspto-customers-trademark-monitoring-and)
- **New domain registrations [S]:**
  - WHOXY daily NRD database: **$495/mo or $4,950/yr**. — [WHOXY pricing](https://www.whoxy.com/pricing.php)
  - WhoisFreaks NRD: **$500/mo** billed yearly. — [WhoisFreaks](https://www.whoisfreaks.com/products/newly-registered-domains)
  - WhoisXML NRD2 averaged **250,000+ new domains/day** (2024, **older**). — [CircleID](https://circleid.com/posts/20240126-whoisxml-api-newly-registered-domains-v2-nrd2-achieved-massive-coverage-growth)
  - These feeds are sold mainly to security and brand-protection buyers.
- **New Shopify stores [S]:**
  - StoreLeads: **$75 / $250 / $450 / $950 per month**, 15% off annual (checked July 5, 2026). — [ColdIQ](https://coldiq.com/blog/storeleads-pricing)
  - StoreLeads says about **135,000 new active stores are added every week**. — [storeleads.app](https://www.storeleads.app)
  - BuiltWith from **$295/mo**. — [ColdIQ](https://coldiq.com/blog/storeleads-pricing)
  - Apify Shopify lists: about **$2–$8 per 1,000**. — [Apify example](https://apify.com/insanedev/shopify-store-list)
- **Evictions (FCRA exposure):**
  - Tenant-screening reports that include eviction or criminal history are litigated under the FCRA and California's ICRAA. — [Moran v. The Screening Pros (9th Cir. 2019, older)](https://law.justia.com/cases/federal/appellate-courts/ca9/12-57246/12-57246-2019-05-14.html)
  - The CFPB found that screening companies' procedures can produce inaccurate or outdated information. — [CFPB 2022 (older)](https://files.consumerfinance.gov/f/documents/cfpb_consumer-snapshot-tenant-background-check_2022-11.pdf)
  - California's AG reached $625,000 in settlements with RealPage and Holland over tenant-screening practices. — [CA AG](https://oag.ca.gov/node/596396)

### Inferences
- **Real-estate investor lists** are the most saturated category. PropStream's $99 Essentials tier with 20 lead lists sets a low ceiling. A solo operator would need **data PropStream lacks or gets late**: same-day probate filings, code-enforcement cases, utility shutoffs, or pre-foreclosure notices from counties that publish only PDFs or portals. Even then, buyers (wholesalers) are price-sensitive, at roughly $0.10–$2/lead.
- **UCC → MCA lenders** has a large reported spread between raw cost (about $0.02/record) and claimed lead value ($100+). The MCA industry, however, is a heavy TCPA-litigation target. Buyers will cold-call the leads, which shifts reputational and possibly contributory risk onto the data seller.
- **Trademark-filer leads** should be avoided or handled with great care, given USPTO's public warnings about deceptive solicitations.
- **Domain and Shopify feeds** are mature, $75–$500/mo products. The data is not scarce.

### Gaps
- Liquor-license application feeds: I found no vendor pricing or state ABC data-access terms.
- FCC and FDA registrations: I found nothing on commercial lead products or their buyers.
- Pre-foreclosure (lis pendens / NOD) incumbent pricing beyond PropStream, for example ATTOM: not found.
- I did not confirm California's eviction-record masking rules or any 2025–26 changes.

---

## 6. Legal constraints: FCRA, TCPA, CAN-SPAM, state data-broker laws, scraping case law, contacting people from public records

### Takeaway
Selling public-record-derived lists about **individuals** (homeowners, decedents' heirs, LLC organizers as people) increasingly makes the seller a **"data broker."** That means registration in CA (**$6,000/yr**, possibly rising to $9,500), VT (**$900/yr** from 2026), OR (**$600/yr**) and TX (**$300/yr**). In California it also means processing **DROP** deletion requests every 45 days since Aug 1, 2026, with **$200/day per unhonored request** in fines. A pure **B2B** feed (business entities, commercial permits, bids) carries much lower risk; Vermont's law expressly carves out publicly available information about a person's business or profession. The 2024 CFPB data-broker/FCRA rule was withdrawn in May 2025, but the FCRA still applies whenever data is used for eligibility decisions (tenant, employment, credit, insurance). CAN-SPAM allows B2B cold email if it is honest and includes an opt-out, with penalties up to **$53,088 per email**. The TCPA's one-to-one consent rule was vacated in January 2025, but its autodialer, prerecorded and Do-Not-Call obligations remain, and new revocation rules took effect **Nov 25, 2026**.

### Cited Findings
- **FCRA / CFPB:** On **May 15, 2025** the CFPB withdrew its Dec 2024 proposed rule ("Protecting Americans From Harmful Data Broker Practices (Regulation V)"). That rule would have treated many data brokers as consumer reporting agencies, including for non-credit uses such as marketing. The Bureau said rulemaking was "not necessary or appropriate at this time." — [Federal Register 2025-08644](https://www.govinfo.gov/content/pkg/FR-2025-05-15/html/2025-08644.htm); [ABA Banking Journal](https://bankingjournal.aba.com/2025/05/cfpb-withdraws-proposals-on-data-brokers-digital-payment-mechanisms/). State data-broker laws and FTC authority remain in force. — [Holland & Knight](https://www.hklaw.com/en/insights/publications/2025/05/cfpb-continues-efforts-to-rescind-multiple-biden-era-rules)
- **California Delete Act / DROP:**
  - Brokers must start processing DROP deletion requests on **Aug 1, 2026**, access DROP at least every **45 days**, and report a status for each record. — [CalPrivacy – Processing DROP requests](https://privacy.ca.gov/drop-for-data-brokers/process-drop-requests/); [DROP for data brokers](https://privacy.ca.gov/drop-for-data-brokers/)
  - Fines: **$200/day per deletion request** not honored, plus investigation costs. — [CalPrivacy](https://privacy.ca.gov/drop-for-data-brokers/)
  - SB 361 raised the daily fine for failing to register from $100 to **$200**. — [TrustArc](https://trustarc.com/?p=9789)
  - Volume: more than **500,000** Californians had submitted DROP requests as of Aug 25, 2026 (EPIC). — [EPIC](https://epic.org/?p=48000)
  - First enforcement action, against **LocateSmarter LLC**, for failing to register (announced Aug 11–13, 2026). — [Governor's office](https://www.gov.ca.gov/2026/08/13/icymi-california-takes-historic-action-against-data-brokers/); [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260819-california-data-broker-updates)
  - Registration fee: **$6,000** plus processing of no more than 2.99%, nonrefundable. — [CalPrivacy fees page](https://privacy.ca.gov/drop-for-data-brokers/account-creation-fees-and-annual-registration/). **Conflict:** WilmerHale (Aug 2026) reports that the CPPA voted to raise it to **$9,500**, and I could not confirm the effective date. — [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260819-california-data-broker-updates)
  - Sources also conflict on the deletion window, 45 vs. 90 days. — [TechCrunch](https://techcrunch.com/?p=3079517)
- **Vermont:**
  - H.211 was signed **June 16, 2026**. The annual fee rises from **$100 to $900**, and filing materially incorrect information carries a civil penalty of **$25,000**. — [Legal500](https://www.legal500.com/intelligence/united-states/privacy/vermont-strengthens-its-data-broker-law); [9 V.S.A. §2446](https://legislature.vermont.gov/statutes/section/09/062/02446)
  - "Brokered personal information" **excludes publicly available information to the extent it relates to a consumer's business or profession**. Providing such information is also listed as an activity that does not make a business a data broker (§2430(4)(D)). — [9 V.S.A. §2430](https://legislature.vermont.gov/statutes/section/09/062/02430); [Act 138 as enacted](https://legislature.vermont.gov/Documents/2026/Docs/ACTS/ACT138/ACT138%20As%20Enacted.pdf); [VT SOS data brokers](https://sos.vermont.gov/corporations/other-services/data-brokers)
- **Oregon:** **$600** application or renewal fee and $50 late fee (OAR 441-840-0050). An active Oregon business registration is required. — [Cornell LII](https://www.law.cornell.edu/regulations/oregon/Or-Admin-Code-SS-441-840-0050); [DFR registry](https://dfr.oregon.gov/business/licensing/data-broker-registry). Privacy Rights Clearinghouse counted 275 registered in Oregon and 475 brokers registered in other states missing from Oregon's registry. — [PRC letter, June 2025](https://privacyrights.org/sites/default/files/2025-06/2025-06-24%20-%20Oregon%20Data%20Broker%20Letter.pdf)
- **Texas:** **$300** annual registration fee under Bus. & Com. Code ch. 509. — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/more-states-aim-to-rein-in-track-broker-sales-of-personal-data); [PRC Texas letter](https://privacyrights.org/sites/default/files/2025-06/2025-06-24%20-%20Texas%20Data%20Broker%20Letter.pdf)
- **Other states [S, single source]:** A 2026 guide also lists **Connecticut and New Jersey** registries. — [DataGrail 2026 field guide](https://www.datagrail.io/blog/data-privacy/data-broker-compliance/)
- **TCPA:**
  - The Eleventh Circuit **vacated the FCC one-to-one consent rule** on Jan 24, 2025 (*Insurance Marketing Coalition v. FCC*): the TCPA "requires only 'prior express consent'—not 'prior express consent' plus." — [MoFo](https://www.mofo.com/resources/insights/250130-eleventh-circuit-vacates-fcc-s-tcpa-one-to-one-consent-rule). The FCC formally removed the rule in 2025. — [Goodwin, Sept 2025](https://www.goodwinlaw.com/en/insights/blogs/2025/09/the-fcc-issues-final-rule-formally-eliminating-the-one-to-one-consent-requirement)
  - Revised revocation-of-consent rules, published at 91 FR 67214 on Oct 26, 2026, **take effect Nov 25, 2026**. Informational-call revocation can now be category-specific, and callers can designate exclusive opt-out methods. **Telemarketing stays under "revoke all"**, and revocations must still be honored within **10 business days**. — [Brownstein](https://www.bhfs.com/insight/new-tcpa-revocation-of-consent-rules-take-effect-on-november-25/); [Troutman, Sept 17, 2026](https://www.troutman.com/insights/fcc-revises-tcpa-revocation-of-consent-rules-that-were-set-to-go-into-effect-in-january/); [DLA Piper, Oct 2026](https://www.dlapiper.com/en/insights/publications/2026/10/fcc-tcpa-rule)
- **CAN-SPAM:** Civil penalty up to **$53,088 per violating email**. The FTC made **no 2026 inflation adjustment** and continues to apply the 2025 level. — [FTC CAN-SPAM guide](https://www.ftc.gov/business-guidance/resources/CAN-SPAM-act-compliance-guide-business); [FR 2026-18853](https://public-inspection.federalregister.gov/2026-18853.pdf)
- **Scraping case law:**
  - *Meta v. Bright Data* (N.D. Cal., Jan 23, 2024): summary judgment for Bright Data, holding that logged-out scraping of public data did not breach Meta's terms (**2024**). — [Farella Braun](https://www.fbm.com/business-litigation/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/); [TechCrunch](https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued)
  - *X Corp v. Bright Data* (Judge Alsup) dismissed X's claims, finding the contract claim preempted by copyright, with leave to amend. — [NatLawReview](https://natlawreview.com/node/273855/printable/print); [SocialMediaToday](https://www.socialmediatoday.com/news/x-formerly-twitter-loses-lawsuit-against-data-scrapers/715868/). *Date conflict: one search summary called it a 2025 ruling. My understanding is that the dismissal was May 2024; verify.*
  - Google v. SerpApi (reportedly filed Dec 2025) is unverified and comes from a personal wiki. — [wiki](https://publish.obsidian.md/twsc-public/Web+Scraping/Wiki/concepts/web-scraping-legal-landscape)
  - These are trial-level, fact-specific rulings.
- **Statutory solicitation bans on specific public records:**
  - Florida crash reports are confidential for **60 days**. Access during that window requires a sworn statement that the information will not be used for commercial solicitation of accident victims, and criminal penalties apply. — [Fla. Stat. 316.066 (2024)](https://www.flsenate.gov/Laws/Statutes/2024/316.066); [2014 House analysis](https://flsenate.gov/Session/Bill/2014/863/Analyses/h0863e.EAC.PDF)
  - Illinois bars commercial solicitation as a permitted use of bulk driver and ID data. — [Ill. Admin. Code tit. 92 §1002.60](https://www.law.cornell.edu/regulations/illinois/Ill-Admin-Code-tit-92-SS-1002.60)
  - Some counties require **affidavits restricting commercial use** of tax-delinquent lists (anecdotal). — [BiggerPockets](https://www.biggerpockets.com/forums/93/topics/265003-tax-delinquent-list---sworn-affidavit)

### Inferences
- **The lowest-risk lane for a solo operator is B2B public data about entities and projects** (business filings framed as company records, commercial permits, bids, licenses), delivered to business buyers. Consumer-level lists such as homeowners, heirs, evictees and debtors bring in data-broker registration (CA $6k+, plus DROP processing), FCRA exposure if any buyer uses the data for eligibility decisions, and TCPA/DNC liability passed through from buyers who call. Every one of these lands on the **human's legal identity**.
- A new-LLC list likely still contains *personal* information (organizer and agent names, home addresses). California's data-broker definition and Vermont's business/profession carve-out would need a lawyer's reading before selling CA- or VT-resident data at scale. (This is my inference; I did not find a sourced reading on this.)
- Contracts should prohibit buyers from using the data for FCRA-covered eligibility decisions, and should require buyers to scrub against DNC and follow TCPA/CAN-SPAM. This is standard data-licensing practice (inference).
- The scraping rulings favor scraping **logged-out, public** pages and do not cover evading technical blocks or breaching government portal terms. Official bulk files and APIs, such as FL SFTP and Socrata, are safer than scraping portals.

### Gaps
- I could not confirm whether the CCPA's B2B exemption expiry (Jan 1, 2023) makes B2B contact lists "personal information" for California data-broker registration. No search source confirmed it.
- The California registration fee increase ($9,500) and its effective date are unconfirmed.
- Texas 2025–26 amendments to ch. 509 were not reviewed.
- I found no source on state "mini-TCPA" laws (FL, OK, MD) as applied to public-record leads.
- California's eviction-record masking and state laws restricting commercial use of court records were not sourced.

---

## 7. Evidence of small/solo operators making money with niche data feeds or alert products (2024–2026), with revenue figures

### Takeaway
Hard, verified revenue figures for solo **public-record** feed businesses are **scarce**. The best quantified evidence is platform-level: Apify reports paying developers **$563k in September 2025** (6x year over year), says top creators make **$10k+ MRR**, and says "many" make **$1k+/mo**. Niche permit and new-business products exist at $9–$49/mo price points, but none disclose revenue. A visible wave of AI-agent-built lead storefronts on pages.dev and vercel.app suggests the hypothesis is being tested widely. Without disclosed traction, that mostly points to rising supply.

### Cited Findings
- **Apify (company-reported) [S]:**
  - Paid out more than **$563,000** to community developers in **Sept 2025**, about 6x the previous year, and more than **$4M** in total since launching the Store. — [NatLawReview press release](https://natlawreview.com/press-releases/apify-bets-1m-independent-developers-building-ais-missing-tools)
  - "The most successful independent creators… make over **$10,000** monthly recurring revenue, and many others make more than **$1,000** every month." Apify keeps a **20% commission**. — [Apify help](https://help.apify.com/en/articles/8684010-how-does-actor-monetization-work); [Apify docs](https://docs.apify.com/platform/actors/publishing/monetize)
  - One profiled solopreneur went from about $500/mo on other side projects to **$2,000+/mo** from the Apify Store. — [Apify blog](https://blog.apify.com/turning-code-into-cash-with-apify/)
  - Czech press: Apify paid developers "24 million" last year (currency in the source). — [Lupa.cz](https://www.lupa.cz/aktuality/scrapuji-vsichni-na-svete-cesky-obchod-s-roboty-pro-stahovani-dat-loni-vyvojarum-vyplatil-24-milionu/)
- **Small Apify data project:** "From 0 to $80 in 9 days," about $80–90 in revenue from Korean data APIs. The author called it "not life-changing money." — [Indie Hackers](https://www.indiehackers.com/post/from-0-to-80-in-9-days-what-i-learned-building-korean-data-apis-on-apify-b21e776df9)
- **Acquire.com listing [C, now removed]:** A search snippet showed "Real-time job leads for home service pros – **$68.6k ARR**, 4 states, no pay-per-lead," with **$5.5K** gross revenue last month. The listing now returns 404, so I could not verify its data source (possibly permits) or the figures. — [Acquire (404)](https://app.acquire.com/public/20oo6folv6-real-time-job-leads-for-home-service-pros-68-6k-arr-4-states-no-pay-per-lead)
- **Space Jam Data** (commercial real-estate analytics) is listed at **$25K/mo** on Indie Hackers. It is not a permit or public-record feed, and the figure is self-reported. — [Indie Hackers](https://www.indiehackers.com/product/space-jam-data/revenue)
- **Lead resale business (not public records, older):** seoleadhq.com, 15 years old, reported about **$4,400/mo average profit** (and $5,600/mo) selling SEO leads to 75+ companies, listed on Flippa around 2023. — [Flippa](https://flippa.com/2705312-4-400-mo-average-profit-for-one-full-year-asset-customer-database-included)
- **Starter Story aggregates [C]:**
  - "Lead generation business" average revenue **$176K/mo**, with a range of $120/mo to $1.6M/mo. This is a self-reported, survivorship-biased average.
  - "Public records finder" idea page shows $200K/mo (people-search SaaS, not lead feeds).
  - A local lead-gen founder story: **$12K/month**.
  - Sources: [Starter Story lead gen](https://www.starterstory.com/ideas/lead-generation-business/how-much-do-they-make); [Public Records Finder](https://www.starterstory.com/ideas/public-records-finder); [My Media Pal story](https://www.starterstory.com/stories/my-media-pal)
- **Agent-built storefronts (supply signal) [C]:** [DataSignal AI ($149–$599/mo)](https://datasignalai.pages.dev/insurance/), [firstfiled.pages.dev](https://firstfiled.pages.dev/), [openclaw-revenue.vercel.app probate feed ($499–$2,999/mo/county)](https://openclaw-revenue.vercel.app/products/probate-leads), [MCA lead guides on vercel.app](https://master-kappa-lilac.vercel.app/guides/ucc-leads/). None disclose revenue.

### Inferences
- The realistic benchmark for an Apify-style data seller is **$1k–$10k/mo at the top**. Netting $8.7k/mo after Apify's 20% cut would take about $10.8k/mo gross, which matches what Apify itself calls the top tier. Hitting the $2,000/week target through marketplaces alone is **possible but top-decile**.
- A direct-to-buyer vertical subscription (for example, $299/mo to 30 roofers or MCA shops) is arithmetically easier but needs sales. Outreach, contracts and payment disputes all sit with the human.

### Gaps
- I found no verified MRR for any solo new-LLC, permit-alert, probate-feed or bid-alert business in 2024–2026.
- Reddit and X build-in-public threads with revenue numbers did not surface in searches.
- I found no churn data for lead-feed subscriptions.

---

## 8. Per-opportunity scorecard: willingness to pay, price points, incumbents, differentiation, time to first dollar, human dependencies, saturation

### Takeaway
On the evidence, the "fresh data is scarce" hypothesis is **partly true**. Raw freshness is cheap and abundant wherever a government agency publishes a feed (FL SFTP, Socrata, SAM.gov API). Scarcity, and therefore pricing power, survives where (a) the source is a fragmented, portal- or PDF-only long tail (suburban and county permits, local bids, county probate and code enforcement), and (b) the product turns records into a **ready-to-act lead for one trade in one territory**, with enrichment. The best-fit lanes for a faceless agent under one human's identity are **B2B permit-triggered leads** and **local/long-tail bid alerts**. Consumer-level real-estate lists carry the most incumbent price pressure and legal exposure.

### Cited Findings (price anchors, see sections above for sources)
- Permits: Shovels **$599–$999/mo** ([pricing](https://www.shovels.ai/pricing)); ConstructConnect **$117–$199/mo/market/seat**, Premium **$10k+/yr** ([pricing](https://www.constructconnect.com/pricing)); contractor lead value **$10–$100+ each** ([StreetSonar](https://streetsonar.onrender.com/pricing)).
- Bids: BidNet **$0–$1,999/yr** ([CivicIQ](https://civiciq.com/blog/civic-iq-bidnet-direct-pricing)); HigherGov **$500–$2,500/yr** ([GovContractFinder](https://govcontractfinder.com/tools/government-contracting-software-pricing-guide)); GovSpend median **$11k/yr** ([Vendr](https://www.vendr.com/marketplace/gov-spend)).
- New businesses: **$49–$599/mo** subscriptions ([Toolradar/DayOneLead](https://toolradar.com/tools/dayonelead); [DataSignal AI](https://datasignalai.pages.dev/insurance/)); raw **$1.25–$20/1K** ([Apify](https://apify.com/whetstonetools/new-business-filings-monitor)); FL daily files free ([FL DOS](https://dos.fl.gov/sunbiz/other-services/data-downloads/daily-data/)).
- Real estate: PropStream **$99–$699/mo** ([pricing](https://www.propstream.com/pricing)); probate **$0.10–$2/lead** ([Tracerfy](https://www.tracerfy.com/leads/probate/); [BiggerPockets](https://www.biggerpockets.com/forums/517/topics/152244-probate-leads-most-counties-one-dollar-each)).
- Grants: Instrumentl **$299–$999/mo** ([AIToolsBakery](https://aitoolsbakery.com/blog/instrumentl-pricing/)); GrantWatch **$49/mo** ([GrantWatch](https://grantwatch.com/plans.php)).
- Domains / Shopify: about **$495–$500/mo** NRD feeds ([WHOXY](https://www.whoxy.com/pricing.php)); StoreLeads **$75–$950/mo** ([ColdIQ](https://coldiq.com/blog/storeleads-pricing)).

### Inferences (scorecard; all ratings are my judgment from the cited anchors)

| Lane | Buyer WTP | Realistic price | Main incumbents | Small-operator differentiation | Time to 1st $ | Needs the human for | Saturation | Legal risk |
|---|---|---|---|---|---|---|---|---|
| **Permit-triggered trade leads (one metro, one trade)** | High (contractors pay $10–$100+/lead) | $99–$499/mo per contractor or territory | Shovels, BuildZoom, ConstructConnect, Construction Monitor, PermitStack | Long-tail jurisdictions without APIs; same-day delivery; homeowner enrichment; trade-specific filtering | 2–6 weeks | Sales calls and emails, contracts, Stripe account, skip-trace vendor accounts | Medium (national APIs crowded, local lanes open) | Medium (homeowner contact data → TCPA/CAN-SPAM for buyers; data-broker registration if selling consumer data) |
| **Local/long-tail bid alerts (city, county, school district, one category)** | Medium | $50–$150/mo, or $600–$2,000/yr | BidNet, HigherGov, GovSpend, GovWin, BidPrime, GovTribe, many AI entrants | PDF-only local portals; summaries; category triage | 1–3 months | Selling to small contractors; SAM role for API volume | Medium-high | Low (government data about procurements, B2B) |
| **New-business filings feed** | Low-medium | $49–$149/mo | DayOneLead, DailyLeadPro, DataSignal AI, ~19 Apify actors, Data Axle | Hard-to-get states; vertical bundles (new restaurant = LLC + health + liquor); enrichment | 2–4 weeks | Sales; possibly data-broker registration (CA/VT/OR/TX) if individuals' data is sold | High | Medium |
| **UCC → MCA/business-lender feed** | High (claimed $100+/lead) | Per-record or $300–$1,000/mo | Apify actors, MCA lead vendors | Daily freshness across hard-to-reach state UCC portals | 2–4 weeks | Contracts; reputational and TCPA exposure via buyers | Medium-high | Medium-high (heavily litigated cold-calling buyers) |
| **Real-estate distress lists (probate, code, tax-delinquent, pre-foreclosure)** | Low per lead | $0.10–$2/lead; $150–$300/mo | PropStream, BatchLeads, DealMachine, county list pullers | Same-day county data PropStream lacks | 2–4 weeks | Data-broker registration; affidavits for county lists | Very high | High (consumer data, DROP, TCPA via wholesalers) |
| **Grant alerts (niche)** | Medium | $20–$50/mo | Instrumentl, GrantWatch, GrantStation, Candid | Hyper-niche verticals; local funders | 1–3 months | Audience building | Medium-high | Low (no contingency fees) |
| **Domains / Shopify / trademarks** | Medium | $75–$500/mo | WHOXY, WhoisFreaks, WhoisXML, StoreLeads, BuiltWith | Little; data is not scarce | — | — | Very high | Trademarks: high reputational and FTC-deception risk |

- **Overall:** On the evidence, $2,000/week from fresh public data is **achievable only as a vertical, sales-driven B2B subscription** (about 20–60 customers at $150–$450/mo), not as a raw-data marketplace play. The agent can automate collection, cleaning, enrichment and delivery. Getting customers, accepting contract liability, holding compliance registrations and handling buyer disputes all depend on the human.

### Gaps
- None of the scorecard figures for time to first dollar or customer counts come from observed operators. They are inferences, because I found no verified solo-operator case studies in this niche.
- I found no buyer-side surveys on willingness to pay for freshness (same-day vs. weekly).
