# Contingency-Fee "Money Recovery" Businesses (US, as of late Nov 2026): Fit for a Solo AI-Agent Operator

Scope note: Research done 2026-11-30. Most sources are 2025–2026; older ones are flagged. Many are vendor blogs with a commercial stake, which is flagged where it matters. Primary sources (Amazon Seller Central and the developer portal, TDLR, Florida statutes, Stripe support) are marked **[primary]**. WebFetch could not reach novadata.io or damlawfirm.com from this sandbox because of the network allowlist. Those pages were seen only as search snippets or covered through other sources.

Target math used throughout: $2,000/week is about $104,000/year in fees. At a 20–25% contingency, that means recovering roughly $415k–$520k a year for clients.

---

## 1. Amazon FBA reimbursements: policy changes, fees, incumbents, market size, SP-API access

### Takeaway
Amazon has shrunk this market a lot since 2024. It now reimburses most warehouse losses automatically (from Nov 1, 2024). Manual claim windows dropped from 18 months to about 60 days. Pre-order losses are now paid at manufacturing/sourcing cost rather than sale price (from March 2025). Commissions have fallen to 5–25%, and $19–$97/month self-serve tools, including ones that hook seller data straight into Claude/ChatGPT, now compete with done-for-you services. SP-API access is free again (Amazon cancelled the planned $1,400/yr fee), so a solo developer can get in technically. The commercial case for a new entrant is weak.

### Cited Findings
**Policy timeline (primary where marked)**
- **[primary]** Amazon forum announcement: "Starting November 1, 2024, we'll proactively reimburse you for Fulfillment by Amazon (FBA) items that are lost in our fulfillment centers. Almost all reimbursement claims related to warehouse lost and damaged and customer returns cases will now be proactively reimbursed." The same post sets the windows: fulfillment-center claims no later than 60 days after the item is reported lost or damaged; customer-return claims between 60 and 120 days after the refund/replacement date; other removal claims within 60 days of delivery back to the seller. — [Amazon Seller Forums](https://sellercentral.amazon.com/seller-forums/discussions/t/81c3235d-4c44-47ba-96c5-883cecab3244)
- A seller comment in the same thread says Amazon moved to an 18-month window in 2013, and that window is now 60 days. — [Amazon Seller Forums](https://sellercentral.amazon.com/seller-forums/discussions/t/81c3235d-4c44-47ba-96c5-883cecab3244)
- **[primary]** Current help pages: fulfillment-center operations claims must be filed "no later than 60 days after the date the item was reported as lost or damaged" ([Amazon help GGEV4254LJJ9BAEG](https://sellercentral.amazon.com/gp/help/external/GGEV4254LJJ9BAEG)). Shipment-to-Amazon (inbound) claims must be filed "no later than nine months after the verified date of a shipment" ([Amazon help GEYPWTSQRTXXXMVB](https://sellercentral.amazon.com/gp/help/external/GEYPWTSQRTXXXMVB)). Removal claims for items lost in transit run from 15 to 75 days after the shipment-creation date; damaged or grading claims must be filed within 60 days of delivery ([Amazon help G9ZB3H4DP4H72U6R](https://sellercentral.amazon.com/gp/help/external/G9ZB3H4DP4H72U6R)).
- **[primary]** For shipment-to-Amazon, removal and fulfillment-center claims (pre-order events), "we will reimburse you the sourcing cost of the item." Valuation disputes on customer-return reimbursements must be filed within 60 days after the reimbursement is issued. — [Amazon help G200213130](https://sellercentral.amazon.com/help/hub/reference/external/G200213130)
- Manufacturing-cost valuation began March 10, 2025 and excludes "shipping, handling, customs duties, or other costs." If the seller has not entered its costs, Amazon uses its own estimate from comparable products. Example given: a $27.99 item with $5.40 manufacturing cost now reimburses at "likely under $6," described as an over-75% loss versus 2024 norms. — [Seller Labs, May 29, 2025](https://www.sellerlabs.com/blog/amazon-2025-fba-reimbursement-policy-change/). Leviathan Sellers (updated Nov 2026) gives the same March 2025 date, announced Dec 18, 2024, and puts the claim-window change at Oct 23, 2024 (announced Jul 24, 2024). — [Leviathan Sellers](https://www.leviathansellers.com/blog/amazon-fba-reimbursement-policy-2026)
  - **Conflict:** SellerForge gives "since March 31, 2025" ([SellerForge, Oct 2026](https://www.sellerforge.ai/blog/best-amazon-reimbursement-service)). Some 2026 SEO blogs claim the 18-month-to-60-day change takes effect "October 15, 2026," or that valuation changed in "late May 2026" ([veonib](https://veonib.com/articles/2026-07-29/amazon-fba-fee-changes-2026-new-surcharges-reimbursement-pol.html), [novadata](https://novadata.io/resources/blog/amazon-reimbursement-guide)). Amazon's own Nov 2024 forum post contradicts both, so treat those dates as errors.
- Forum anecdotes after the change: sellers report payouts around "50% (or even less)" of item value. Anecdotal. — [Amazon Seller Forums](https://sellercentral.amazon.com/seller-forums/discussions/t/68864b6f-0ab8-41ef-be18-069c33df6336)

**Fees and incumbents (Oct–Nov 2026 snapshots, vendor-authored comparison pages)**
- GETIDA "starting at 20%," no monthly fee, first $400 recovered free. Seller Investigators 25%, charged after payout, part of Carbon6. Threecolts Seller 365 takes 15%, falling to 5% on the top plan (plans from $69/mo). sellerboard $19–$79/mo with no commission, where the seller files the cases. DataDoe $97/mo is a data layer that connects FBA ledger, returns and removals data to Claude or ChatGPT so sellers can audit themselves; it does not file claims. Read Nov 10, 2026. — [AISell (2026)](https://aisell.com/article/amazon-fba-reimbursement-services)
- Verified Oct 2026: Seller Investigators is owned by SPS Commerce and charges 25%. Helium 10's managed refund service charges 15% (Platinum) or 10% (Diamond). TrueOps charges 10% with a $9.99 minimum. The page says once monthly recoveries pass about $600–$1,500, flat-fee software plus an hour or two of self-filing beats any commission. Its advice for sellers under about $500K/yr FBA revenue is to enter sourcing costs, let the automation work, and file occasional cases themselves. (Author sells competing flat-fee software.) — [SellerForge](https://www.sellerforge.ai/blog/best-amazon-reimbursement-service)
- SPS Commerce agreed to acquire Carbon6 (announced Jan 2, 2025), per one review site. Another site says the business was "sold in 2026 to an undisclosed buyer," which conflicts. — [Hackceleration](https://hackceleration.com/labs/review/carbon6), as summarized in search results; unresolved.
- Kyzenn (Sep 2026) claims its "average recovery per account audit exceeds 12,500 dollars" (self-reported, unverified). RefundPros: sellers keep at least 75%. — [Kyzenn](https://kyzenn.com/blog/best-amazon-fba-reimbursement-services)

**Market size / recovery per seller**
- Before the change, TrueOps co-founder Joel MacPherson estimated lost or damaged reimbursements at 1–3% of a seller's annual revenue (vendor estimate, cited around the 2025 change). — [search summary of Seller Labs/forum coverage](https://www.sellerlabs.com/blog/amazon-2025-fba-reimbursement-policy-change/). Other vendors claim 1–3% or 0.4–3.0% of annual sales (self-reported). — [Helium 10 / vendor pages](https://www.helium10.com/solutions/amazon-reimbursement/)
- "In 2026 that offer is worth less than it was two years ago" because losses are auto-reimbursed, windows are shorter and payout is at cost. The gaps that remain are removals, inbound shipments, customer returns and fee errors. — [AISell](https://aisell.com/article/amazon-fba-reimbursement-services)
- Reddit threads (2025–2026) ask whether 25% is still worth paying after the March 2025 change, and whether third-party reimbursement services are worth it at all. — [r/AmazonFBA](https://www.reddit.com/r/AmazonFBA/comments/1t31eki/getida_takes_25_of_your_reimbursements_with_the/); [r/FulfillmentByAmazon](https://www.reddit.com/r/FulfillmentByAmazon/comments/1w86z79/amazon_fba_reimbursement_services_are_charging/); [r/FulfillmentByAmazon](https://www.reddit.com/r/FulfillmentByAmazon/comments/1i13zbm/is_there_any_point_of_using_getida_anymore/)
- Saturation signal: Fiverr and Upwork carry many listings for "Amazon FBA reimbursement" claim filing, mostly offshore freelancers on percentage or no-win-no-fee terms. — [Fiverr example](https://fiverr.com/muneeb00/amazon-reimbursement-and-refund-for-lost-and-damaged-inventory); [Upwork example](https://www.upwork.com/services/product/admin-customer-support-amazon-reimbursements-for-lost-or-damaged-inventory-1318513666482548736)

**SP-API access**
- **[primary]** Amazon: "we have decided that we will not move forward with the SP-API usage and annual fees at this time." It will remove the fee preview dashboard from the Solution Provider Portal. — [Amazon developer portal](https://developer.amazonservices.com/cancellation-of-sp-api-fees)
- Original plan, announced Nov 3, 2025: a $1,400/yr subscription starting Jan 31, 2026, plus GET-call usage fees from Apr 30, 2026 (tiers from $0 to $10,000/mo, $0.40 per 1,000 calls overage). Sellers using SP-API only for their own business were exempt. Timeline: delayed in January, postponed indefinitely in March, dropped in May 2026. — [PPC Land](https://ppc.land/amazon-introduces-fees-for-third-party-developer-api-access-in-2026/); [Fivetran](https://www.fivetran.com/blog/no-walled-gardens-amazon-reversed-its-seller-partner-api-fees); [Adweek exclusive](https://www.adweek.com/commerce/exclusive-amazon-scraps-planned-api-fees-after-backlash-from-tech-firms/). The specific "May 12, 2026 email" date comes only from Novadata, a vendor. — [Novadata](https://novadata.io/resources/news/amazon-cancels-sp-api-fees-may-2026)

### Inferences
- **Economics for a new solo entrant are poor.** To earn $104k/yr at 20%, the operator must recover about $520k/yr. If a $1M/yr seller now has roughly $5k/yr left to recover after automation and cost-basis payouts (my assumption, below the old 1–3% vendor figures), that is about $1k/yr in fees per client, so roughly 100 active clients would be needed. The operator would be competing on price against 10% (TrueOps), 5% (Threecolts top tier), flat $19/mo tools, and DIY-with-Claude setups ($97/mo DataDoe).
- This niche directly undercuts the "outcome pricing survives AI" hypothesis. The finding step is being sold as a cheap AI tool to the client, so the client can now do it themselves, and commissions are compressing visibly.
- A possible remaining wedge is narrow, process-heavy cases that automation misses: removals, inbound shortages under the 9-month window, customer returns not received within 60–120 days, fee overcharges such as size-tier or dimension errors, and correcting sourcing-cost submissions. Even these are now advertised by incumbents.
- Human dependencies: the client must grant Seller Central user permissions or authorize an SP-API app. A public SP-API app needs a Solution Provider Portal account under the human's identity. Amazon's data-protection and acceptable-use policies apply, and restricted (PII) roles involve extra review (from general knowledge; not verified in this session).
- Time to first dollar could be fast (weeks) once a client is signed, because Amazon resolves cases quickly. Client acquisition is the bottleneck.

### Gaps
- No independent, post-2025 figure for average recoverable dollars per seller. All per-seller numbers are vendor claims.
- Could not verify current SP-API developer approval rules for a reimbursement-type app (which roles it needs, whether restricted-data audits apply) or whether Amazon restricts third parties from opening cases.
- Carbon6/Seller Investigators ownership in 2026 is unresolved (SPS Commerce acquisition vs. "sold in 2026").
- No operator-level revenue stories (Indie Hackers or Reddit) for small FBA reimbursement agencies.

---

## 2. Property tax appeals: fees, licensing and which states allow a paid non-attorney agent, AI startups, room for a small operator

### Takeaway
Contingency fees of 25–35% of first-year savings are the norm. Ownwell (AI-driven, about $54M equity raised, profitable, 500k+ customers) shows the model works at scale. The average win is small, though: about $774/yr in savings, so roughly $190–$270 in fees. Licensing is the main barrier for a solo, faceless operator. Texas requires TDLR registration (40 classroom hours, a sponsor and an exam), unless the person is a real estate licensee working on residential property. Florida allows unlicensed representatives only if they are not paid. Ohio and many Illinois counties treat filing for others as practice of law. Cash also arrives once a year, after tax bills come out.

### Cited Findings
- Ownwell raised $50M (Feb 19, 2026): $30M equity plus $20M debt, $54M total equity since 2020. It reports 500k+ customers, 1M+ appeals processed, $400M+ in tax savings and 100%+ annual growth every year, with customers up 180%+ in 2025. It is cash-flow and net-income positive and serves about 12 states (TX, NY, FL, CA, IL, GA, WA, MD, CO, AZ, PA, MI). Fees are 25–35% of savings depending on the market. It also earns referral commissions from carriers and lenders. Its software "analyzes millions of local records," and it uses AI to produce DIY "how to appeal" packets for markets it doesn't serve. — [Crunchbase News, Feb 19, 2026](https://news.crunchbase.com/venture/ownwell-raise-lower-homeowner-property-tax/)
- Ownwell pricing page: the fee applies to actual first-year savings. It is invoiced after a successful appeal, with a "Savings-or-Free Guarantee." Customers who win a reduction save **$774/yr on average**. — [Ownwell pricing](https://www.ownwell.com/pricing)
- State rates reported by competitor review sites citing Ownwell: 25% in TX, IL and NY; 35% in CA, FL and PA. Ownwell charges only once it holds a taxing-authority document showing the reduction. — [AppealDesk (competitor)](https://www.appealdesk.com/blog/ownwell-pricing-review); [TaxFightBack](https://taxfightback.com/articles/competitor-comparisons/ownwell-review). Trustpilot complaints include a $168 savings outcome and fees charged on savings that were later reduced. — [Trustpilot](https://ca.trustpilot.com/review/ownwell.com)
- 2026 Ownwell survey: 9 in 10 Texans worry about property tax affordability, but 54% have never protested (vendor survey). — [Ownwell](https://www.ownwell.com/insight/texas-homeowner-survey-property-tax)
- Texas raised the school-tax homestead exemption from $100,000 to $140,000 (applies in 2026), which shrinks taxable value on homesteads. — [The Ambrose Group](https://theambrosegroup.com/texas-property-tax-protest-guide/); [Keenan Group](https://thekeenangroup.com/the-source/central-texas-property-tax-protest-guide-2026)

**Licensing / who may represent for pay**
- **[primary] Texas (TDLR):** registration is required for anyone performing property tax consulting services for compensation under Occupations Code ch. 1152. That includes people who spend 50%+ of their time on it or earn 50%+ of their income from it, and people who assist or give testimony. Exempt: Texas Bar attorneys, Texas CPAs, and TREC real estate brokers/salespersons or certified appraisers whose consulting is limited to farms, ranches or single-family residences. Requirements: 40 classroom hours (8 law, 16 appraisal, 8 consulting, 8 ethics), sponsorship by a Senior Property Tax Consultant, an exam (passing score 70%), and $50 in fees. Real estate licensees need only a 4-hour course. — [TDLR FAQ](https://www.tdlr.texas.gov/ptc/ptcfaq.htm). The exam is 90 minutes and 50 questions; the license is valid 1 year initially, then 2 years, with a $135 renewal. TDLR opened a rule review of 16 TAC ch. 66 in 2026 (comments due Jul 20, 2026). — [TDLR](https://www.tdlr.texas.gov/ptc/ptcapply.htm); [TDLR rulemaking notice](https://www.tdlr.texas.gov/news/rulemaking/2026/06/23/notice-of-intent-to-review-rules-8/)
- **[primary] Florida:** s.194.034(1)(a) lists who may represent petitioners before the Value Adjustment Board. The excerpt seen begins "an employee of the taxpayer or an affiliated entity, an attorney who…". Under (1)(c), any other person with written authorization may represent "for which such person receives no compensation," valid for one petitioner, one year and named parcels only. A petition must be signed by the taxpayer or come with written authorization or a power of attorney (valid one assessment year), unless the filer is in the (1)(a) list. — [Fla. Stat. 194.034 (2025)](https://www.flsenate.gov/Laws/Statutes/2025/194.034); [Fla. Stat. ch. 194 (2025)](https://www.flsenate.gov/Laws/Statutes/2025/Chapter194/All)
- **Ohio:** preparing and filing a board-of-revision complaint for a taxpayer is the practice of law (Sharon Village, 1997, an older precedent). — [Ohio Supreme Court](https://www.supremecourt.ohio.gov/rod/docs/pdf/0/1997/1997-ohio-197.pdf). A 2019 decision held that a property manager filing a tax complaint was unauthorized practice. — [Ohio RE law blog, 2019](http://www.ohiorelaw.com/2019/03/dont-get-knocked-out-of-gate-before.html)
- **Illinois:** Lake County became the 12th Illinois county to bar non-attorneys from representing parties before its board of review (2013, old). An ISBA ethics opinion says a non-attorney completing a valuation complaint for an owner is unauthorized practice. — [ISBA, 2013](https://www.isba.org/ibj/2013/06/lawpulse/lakecountybansnonlawyerrepresentati); [ISBA opinion](https://www.isba.org/ethics/opinions/9220)
- **Georgia:** no property-tax-specific rule found. One annotation describes a company representing a taxpayer before a board of equalization under an agreement held not void as unauthorized practice. — [Justia O.C.G.A. 15-19-51](https://law.justia.com/codes/georgia/title-15/chapter-19/article-3/section-15-19-51/)

### Inferences
- **Unit economics:** at $774 average savings and 25–35%, the operator earns about $195–$270 per winning residential client per year. Reaching $104k/yr needs roughly 400–530 wins a year, and Ownwell, which is profitable with 500k customers, already competes for those clients. Commercial parcels pay far more per win but are relationship-driven and often handled by law firms or established Texas consultants.
- **Seasonality kills "$2k/week":** in Texas, protests are filed by about May 15 and fees are billed after bills are certified (roughly Oct–Nov). Revenue lands once a year, and the first dollar could come 6–12 months after starting.
- **The human cannot be faceless in Texas.** The registrant must complete 40 classroom hours, find a Senior Property Tax Consultant sponsor and pass the exam, and ARB hearings may need testimony. Florida rules out paid unlicensed representation entirely. Ohio and much of Illinois require attorneys. The best paths for a non-licensed person are states or counties that allow a compensated agent with only signed authorization (not verified state by state) or a DIY-packet model, which Ownwell already gives away free with AI.
- AI clearly lowers evidence-building cost: comps analysis and packet generation are what Ownwell automates. That makes this the strongest example of the hypothesis working, but it favors scaled players with data, brand and licensing.

### Gaps
- No verified 50-state list of states that allow a paid, unlicensed, non-attorney agent. Not checked: Georgia, Washington, Colorado, Arizona, Michigan, Pennsylvania, New York (SCAR/BAR) or California (AAB agents).
- Full text of Fla. Stat. 194.034(1)(a) (likely also licensed appraisers, brokers and CPAs) was seen only truncated; verify it.
- No data on Texas protest volumes or consultant market share for 2025–2026.

---

## 3. Parcel and freight audit for e-commerce shippers: guarantee status, billing errors, fees, incumbents

### Takeaway
Late-delivery money-back guarantees exist only for premium air and express services: FedEx overnight and 2Day A.M. (reinstated Jan 13, 2026 domestic and Feb 12, 2026 international), UPS Next Day and 2nd Day Air A.M., and USPS Priority Mail Express. They do not apply to the Ground, Home Delivery, Ground Saver and standard 2Day services most small e-commerce sellers use. What is left to recover is billing errors and misapplied surcharges. Incumbents charge 40–50% for small shippers, and the space has many software competitors.

### Cited Findings
- FedEx suspended its money-back guarantee on time-definite services Dec 1, 2025. It reinstated U.S. domestic coverage Jan 13, 2026 and international Feb 12, 2026. Covered: First, Priority and Standard Overnight, 2Day A.M., International First and the International Priority family. Excluded: Ground, Home Delivery, standard 2Day, Express Saver, Ground Economy, International Economy. UPS covers Next Day Air Early, Next Day Air, Next Day Air Saver, 2nd Day Air A.M. and Worldwide Express; it excludes Ground, 2nd Day Air, 3 Day Select and Ground Saver. USPS covers only Priority Mail Express. As of Oct 9, 2026, no holiday 2026 notice had been published. — [ReachShip, Oct 10, 2026](https://reachship.com/peak-season-shipping-guarantees-2026/)
- As of Nov 4, 2026, FedEx had not announced a holiday suspension but says guarantee status is "evaluated on an ongoing basis." Another blog says both carriers pushed back commitment times instead of suspending. One blog's claim that FedEx Ground and Home Delivery refunds have been approved since Sept 2026 conflicts with stated policy (anecdotal). — [ShipPlug](https://blog.shipplug.com/holiday-2026-late-delivery-refunds-fedex-and-ups-changes); [Fulfill.com](https://www.fulfill.com/blog-posts/ups-fedex-late-delivery-refunds)
- The FedEx Canada service guide (2022, older) says FedEx may, at its sole discretion, decline the money-back guarantee when a third party other than the payor makes the request. Refund requests must go through online tools within 15 calendar days of the invoice date. The U.S. guide was not checked. — [FedEx Canada Service Guide 2022](https://www.fedex.com/content/dam/fedex/ca-canada/MVP/downloads/CA_EN_2022_FedEx-Service-Guide.pdf)
- Refund Retriever: 50% of refunds for shippers spending up to $250k/yr and 45% up to $500k/yr (directory listing). Other sources say 40–50%, with no setup fee or contract. Shipware (now part of SIB) does not publish pricing and charges a percentage of savings, including consulting. General market range: 25–40% where published. — [SocialAtoZ](https://www.socialatoz.com/software/refund-retriever/); [LateShipment](https://www.lateshipment.com/alternatives/refund-retriever/); [ShipScience](https://www.shipscience.com/the-8-best-parcel-audit-companies-in-2026-compared/)
- Billing errors, misapplied surcharges and incorrect charges remain recoverable whatever the guarantee status. — [Parcel Management Group](https://www.parcelmanagementgroup.com/blog/ups-fedex-late-delivery-refunds/)

### Inferences
- Small DTC sellers using Ground or discounted platform labels (Shopify Shipping, ShipStation, Pirate Ship) mostly fall outside guarantee coverage. Platform-label invoices may also not be the shipper's own carrier account, which shrinks the claimable pool (not verified).
- The work is highly automatable (invoice parsing, tracking matching, surcharge checks) and therefore already commoditized: LateShipment, Refund Retriever, 8-plus "best parcel audit" lists. Contingency pricing at 40–50% exists mainly because volumes and refunds per shipper are small.
- A solo operator would need carrier invoice access (the client's account login or EDI/CSV exports) and would face carrier discretion over third-party requests.

### Gaps
- No current U.S. FedEx Service Guide or UPS Tariff text on third-party auditors.
- No figures on average billing-error recovery per small shipper.

---

## 4. Chargeback representment: fee models, incumbents, whether processors allow third-party submissions

### Takeaway
Third-party representment is allowed and common through processor integrations and APIs. It is now a funded, automated software category: Chargeflow takes 25% of recovered chargebacks, has 20,000+ merchants and a $35M Series A (Nov 2025). Competitors include Disputifier (20%, capped at $250), flat-fee ChargePay and enterprise firms. Stripe added a $15 counter fee in June 2025, refunded on a win, which raises merchants' cost of fighting weak disputes. A solo operator would be a reseller of what these platforms already automate.

### Cited Findings
- Chargeflow: Automation takes 25% of recovered chargebacks, with a "4x ROI guarantee." Alerts cost $29 per deflected chargeback; Prevent costs $0.10 per scanned transaction; Insights is free. It reports 20,000+ businesses in 90 countries, $200M+ recovered, a $35M Series A (Nov 2025, Viola Growth) and $49M raised in total. Integrations: Shopify, Stripe, PayPal, Adyen, Braintree, Checkout.com, WooCommerce, BigCommerce, Klarna, Affirm, Square and SFCC, live in under 24 hours. Page verified Nov 2, 2026 (self-reported). — [Chargeflow AI-info](https://www.chargeflow.io/ai-info)
- Disputifier takes 20% per case with a $250 cap. ChargePay has flat plans of $19.99–$99.99/mo by Shopify tier. ClearSale's entry plan is $250/mo. Chargebacks911 is enterprise-focused. (Comparison pages, several written by competitors.) — [Chargeflow blog](https://www.chargeflow.io/blog/chargeflow-alternatives); [Chargeflow vs ChargePay](https://www.chargeflow.io/blog/chargeflow-vs-chargepay); [Startup Stash](https://startupstash.com/best-chargeback-management-tools/)
- **[primary] Stripe:** for disputes opened after June 17, 2025, Stripe charges $15 when a dispute is received and $15 when it is countered (US standard). The counter fee is refunded if the merchant wins. Evidence submitted through the API, or auto-submitted by Stripe, triggers the counter fee. — [Stripe support](https://support.stripe.com/questions/june-2025-pricing-updates-for-disputes); [Stripe docs](https://docs.stripe.com/disputes/responding)

### Inferences
- Processors clearly allow third-party apps to submit evidence (Stripe API, Shopify, PayPal integrations). The barrier is commercial, not legal: AI-native incumbents already automate evidence compilation, and merchants can switch them on in a day.
- A solo agent could only compete on niche verticals or high-value disputes where human-quality narratives matter (B2B SaaS, travel, high-ticket goods). Pay-on-win at 20–25% then has to beat the $250-cap and flat-fee options.
- Time to first dollar depends on network dispute timelines, typically 30–90 days (general knowledge, unverified here).

### Gaps
- Chargeback Gurus pricing was not found.
- Win-rate claims are all vendor-reported. No independent win-rate data was found.

---

## 5. Unclaimed property finder fees: state caps and finder registration or licensing

### Takeaway
Fee caps are low: mostly 10%, ranging from 5% in Washington to 20% in FL, MI, NJ and NC. Most states also bar finder agreements until the property has been held about 24 months. Some states require finders to be registered or licensed: Florida limits paid finders to attorneys, CPAs or licensed private investigators registered with the state, and Texas requires Comptroller registration. Owners can search free state databases, so finders are paid only for reaching people who never search.

### Cited Findings
- 2026 table (updated May 3, 2026; consumer-education site): CA 10%, 24-month wait (CCP §1582). FL 20% (40% for some pre-escheat claims), 24 months (§717.135). GA 10%, 24 months (§44-12-228). IL 10%, 24 months (765 ILCS 1026/15-1302). MI 20% (10% for some), 24 months (MCL 567.255). NJ 20% (35% under some conditions), 24 months. NY 15%, 24 months (Aband. Prop. Law §1416). NC 20%, 24 months. OH 10%, 24 months (ORC 169.13). PA 15%, 24 months. TX 10% on most property, finder must register with the Comptroller (Prop. Code §74.507). WA 5% on property in state custody, 24 months (RCW 63.30.860). — [The Missing Mint](https://themissingmint.com/guides/unclaimed-money-finder-fee-cap-by-state)
- A Rhode Island Treasurer document (2024) says at least 14 other states cap finder fees at 10%, while RI's statute did not limit them (the bill aimed to close that gap). — [RI Treasurer testimony, 2024](https://www.rilegislature.gov/Special/comdoc/House%20Judiciary%202024/03-05-2024--H7569--The%20Honorable%20James%20A.%20Diossa,%20RI%20General%20Treasurer.pdf)
- **[primary] Florida:** a claimant's representative must be an attorney licensed in Florida, a Florida-licensed CPA, or a private investigator licensed under ch. 493, and must be registered with the Department of Financial Services. Chapter 717 was amended by ch. 2026-174. — [Fla. Stat. 717.1400](https://m.flsenate.gov/statutes/717.1400); [Fla. Stat. ch. 717 (2026)](https://www.flsenate.gov/Laws/Statutes/2026/Chapter717/All)
- Some sources conflict (Arkansas 20% vs 10%; Colorado 20% from an old item; Alabama "no fee limit" from an unreliable site). — [search summary](https://www.uppo.org/blogpost/925381/Unclaimed-Property-Focus?tag=legislation&DGPCrSrt=&DGPCrPg=3)

### Inferences
- With ~10% fees and small typical balances, $104k/yr would require recovering about $1M a year for owners, roughly hundreds to thousands of claims. Each claim needs the owner's signed agreement and often notarized ID or proof-of-ownership forms. The human must handle identity documents, and in Florida must hold a license.
- AI helps with matching state databases to living people and businesses (entity lookups, skip tracing). The same AI and free state portals help owners claim directly, and states run their own outreach. Business-owned unclaimed property (larger balances, B2B outreach by email) is the most email-friendly segment; not verified.

### Gaps
- No data on average claim size by state or on the share of claims filed through finders.
- Texas Comptroller finder registration details (bond, process) were not verified on the Comptroller site.

---

## 6. Surplus funds from foreclosure and tax sales: recovery-agent rules

### Takeaway
After *Tyler v. Hennepin* (2023) required counties to return surplus to owners, surplus recovery became a popular "side hustle." It is a legal minefield. Rules vary by state: attorney-only or private-investigator-licensed states, caps ranging from fixed dollar amounts to about 20–25%, and waiting periods before agents can contact owners. The source rule summaries conflict, and the space is full of coaching and lead-list sellers. It depends on phone and mail outreach, notarized documents and sometimes court filings, which is a poor fit for a faceless email-only agent.

### Cited Findings
- *Tyler v. Hennepin County* (2023): keeping sale proceeds above the tax debt violates the Takings Clause. Hennepin kept about $25,000 of surplus. — [Wikipedia](https://en.wikipedia.org/wiki/Tyler_v._Hennepin_County)
- 2026 roundup (lead-data vendor; no statutory citations): Florida about 12% plus licensing and insurance/bond before soliciting. Georgia, Michigan, Ohio and Pennsylvania: no statutory cap. Texas up to 20%, with limits on non-attorneys pursuing claims for others. California restricts fees on excess proceeds claims. North Carolina a low fixed ceiling. Colorado up to 20% with a waiting period. Arizona the lesser of a percentage or a fixed ceiling in the low thousands. Tennessee about 10% with professional licensing. Washington a low single-digit percentage. — [USForeclosureLeads, Jan 2026](https://usforeclosureleads.com/blog/2026-finder-fee-limits-by-state)
  - **Conflicts:** other 2026 vendor pages say Colorado is capped at the lesser of 10% or $1,000 for early contracts (2024 statute). Texas is variously described as the lesser of 25% or $1,000, as 10% under Prop. Code §74.507, or as attorney-only. Tennessee is described as 10% or $50 with a PI license required, and Pennsylvania as 15%. — [AuctionBlock CO](https://claims.auctionblock.org/blog/whitepaper-co-2026); [TaxLienSimple](https://taxliensimple.com/blog/how-to-become-a-surplus-funds-recovery-agent); [LienSuite](https://liensuite.com/tools/surplus-claim-deadline-lookup). These are not reconcilable from secondary sources.
- Coaching and "done-for-you" risk: a Trustpilot review of SurplusFund.com describes paying $30,000 for a "done-for-you business" and then losing contact (single anecdote). — [Trustpilot](https://au.trustpilot.com/review/surplusfund.com)

### Inferences
- Large per-claim amounts (often five figures) are the draw. But legality depends on the state, sometimes attorney-only or PI-licensed. Owners are often distressed and hard to reach, and must sign notarized assignments or contracts. Lead lists and skip tracing are sold to everyone, so saturation is high. It is a poor fit for an AI agent that cannot make calls or appear in court.
- If pursued, it would require choosing one state with clear statute text and a non-attorney path, and having a licensed attorney partner.

### Gaps
- Primary statute text was not verified for any state. Post-Tyler 2024–2026 amendments (MN, MI, ND and others) were not catalogued.
- No reliable earnings data for agents.

---

## 7. Other B2B audits: sales tax overpayment (reverse audits), utility/telecom, SaaS overbilling

### Takeaway
All three are commonly sold on contingency, but they are dominated by CPA firms (sales tax) or long-standing cost-reduction consultancies with minimum-spend thresholds (utilities/telecom). Most of the documentation is old. SaaS overbilling recovery is an emerging AI-native niche (Vaudit), with vendor claims of 3–7% recoverable spend and no independent data.

### Cited Findings
- Reverse sales/use tax audits are often done on contingency because recovery is uncertain, with the fee charged on net tax recovered. Findings-based fees are "restricted in some jurisdictions and for publicly held companies." Filing refund claims can trigger a broader audit. Sources are mostly 2016–2019 (older). — [NJCPA, 2016](https://njcpa.org/article/2016/12/08/reverse-sales-tax-audits); [CBH](https://www.cbh.com/services/tax/state-local-tax/sales-use-tax/reverse-sales-tax-audit-services/); [Thomson Reuters](https://tax.thomsonreuters.com/blog/uncovering-hidden-opportunities-the-power-of-reverse-audits-in-sales-tax-compliance/)
- Utility and telecom auditing is contingency-based with no upfront cost. One firm requires minimum annual spend of $60,000 for telecom and $30,000 for deregulated electric or gas. A 50% split was not confirmed. — [Cost Analysts FAQ](https://www.costanalysts.com/faqs/); [Cost Analysts utility](https://costanalysts.com/services/utility-auditing/)
- Vaudit audits SaaS, cloud, ad and AI-usage bills on contingency ("2x guaranteed, or you don't pay"). It targets duplicate subscriptions and deprovisioned-but-billed seats, claims $1.2B audited, $50M+ recovered and 3–7% recoverable value (self-reported). It launched "TokenAudit" for AI spend in mid-2026. — [Vaudit](https://www.vaudit.com/pricing); [Las Vegas Sun, 2026](https://lasvegassun.com/news/2026/jun/30/vaudit-launches-tokenaudit-to-recover-millions-in-/)

### Inferences
- Sales tax refund work may touch state tax practice rules, and buyers expect CPA credentials. Clients need to share purchase ledgers and invoices, and state refund processing can take months.
- SaaS/AI-spend overbilling is the newest and least crowded of these niches, and fits an AI agent well (parsing invoices against contracts and usage). Buyers are mid-market finance teams, which means cold outreach, long sales cycles and security reviews. Refunds depend on vendor goodwill or contract terms rather than a statutory right.

### Gaps
- No published contingency percentages for reverse sales tax audits or SaaS recovery (Vaudit's percentage was not shown).
- No current (2025–2026) independent data on utility or telecom billing error rates.

---

## 8. Class-action settlement claim filing for businesses

### Takeaway
Filing claims for businesses on contingency (15–40%) is lawful, but federal courts scrutinize it heavily, above all in the Visa/Mastercard interchange case. Courts have imposed mandatory disclosure language, enjoined or sanctioned firms (most recently Betz & Baril, Apr–May 2026), voided contracts, ordered refunds, and let administrators reject batch-submitted claims. Volume, automation and misleading cold pitches are exactly what get sanctioned, which is a bad match for a cold-email AI agent.

### Cited Findings
- Fees: Settlement Recovery Group 35%; other interchange filers up to 25%; Betz & Baril agents quoted 40%; ClaimClam at least 15%; ClaimsHero 25%. — [OpenClassActions, Nov 24, 2026](https://openclassactions.com/blog/class-action-claims-filing-services-fees-court-rulings.php)
- Court actions in *In re Payment Card Interchange Fee* (E.D.N.Y.): 2014, an injunction against Premier Enterprises Group and mandatory disclosure that merchants need not hire anyone and free help exists. Nov–Dec 2023, a recommendation to void settlement2023.org contracts. Jul 2024, Milberg acknowledged 116 fraudulent authorizations and paid Epiq $25k. Feb 21, 2025, Merchant Stronghold permanently enjoined. Apr 14, 2025, 2,184 proofs of authority from JAM3STRO withdrawn. Jun 27, 2025, Pacific Travel and Services ordered to refund. Apr 1 and May 7, 2026, Betz & Baril and lead-generator ClickFunds sanctioned for false or misleading statements, with clients given 30 days to cancel. Also: in Juul (Sept 2023) the court upheld rejection of ClaimClam's en-masse claims, and in *Lopez v. Apple* (Jun 2025) ClaimsHero's motion to force acceptance of third-party submissions was denied. — [OpenClassActions](https://openclassactions.com/blog/class-action-claims-filing-services-fees-court-rulings.php)
- Business-focused filer Collectively states that claimants may file on their own at no cost. Business antitrust claims can require years of purchase or card-processing records. — [Collectively](https://collectivelyapp.com/); [OpenClassActions](https://openclassactions.com/blog/class-action-claims-filing-services-fees-court-rulings.php)

### Inferences
- A legitimate niche exists for document-heavy B2B antitrust claims (food-protein, card fees), where assembling records is real work. Doing it compliantly requires court-mandated disclosures, genuine signed authorizations and no batch filing. The flagship interchange claims deadline has passed (Collectively listed a Discover merchant deadline of May 18, 2026, also passed), so the pipeline depends on new settlements.

### Gaps
- No data on the total value of open business-claimant settlements in late 2026, or per-business payouts.

---

## 9. Cross-cutting: how AI changes the economics, and solo-operator feasibility for about $2,000/week

### Takeaway
The evidence partly supports and partly undercuts the hypothesis. AI lowers the cost of finding money, but the same tools reach clients directly: Ownwell gives away AI DIY packets, DataDoe pipes Amazon data into Claude, and Chargeflow-style platforms turn on in a day. Where the finding step can be automated, commissions compress (FBA services at 5–25%, falling) and scaled, funded players capture the volume. What still holds a fee are the parts AI does not remove: licensing (TX property tax, FL unclaimed property), signed authorizations or POAs, hearings and phone outreach, plus trust and distribution. Those are exactly what a faceless agent lacks.

### Cited Findings
- AI-native and funded incumbents: Ownwell ($54M equity, profitable, 500k+ customers, AI on "millions of local records") — [Crunchbase News](https://news.crunchbase.com/venture/ownwell-raise-lower-homeowner-property-tax/). Chargeflow ($49M raised, 20,000+ merchants) — [Chargeflow](https://www.chargeflow.io/ai-info).
- Self-serve AI substitutes: DataDoe ($97/mo) connects Amazon reimbursement and ledger data to Claude or ChatGPT for DIY audits; sellerboard ($19–$79/mo) flags errors. — [AISell](https://aisell.com/article/amazon-fba-reimbursement-services)
- Commission compression in FBA: 25% (Seller Investigators), 20% (GETIDA), 10% (TrueOps), 15%→5% (Threecolts). — [AISell](https://aisell.com/article/amazon-fba-reimbursement-services); [SellerForge](https://www.sellerforge.ai/blog/best-amazon-reimbursement-service)
- Platform policy moves that shrink third-party pools: Amazon's automatic reimbursements and cost-basis payouts — [Amazon forum](https://sellercentral.amazon.com/seller-forums/discussions/t/81c3235d-4c44-47ba-96c5-883cecab3244). Carrier guarantees limited to air services — [ReachShip](https://reachship.com/peak-season-shipping-guarantees-2026/). Stripe's counter fee — [Stripe](https://support.stripe.com/questions/june-2025-pricing-updates-for-disputes).

### Inferences (ranking for a solo, faceless agent with one human's identity; my synthesis)
| Niche | Fee | Per-client value | Licensing/legal barrier | Faceless fit | Saturation | Verdict |
|---|---|---|---|---|---|---|
| FBA reimbursements | 5–25% | Shrunk (post-2024/25) | Low (Amazon ToS, SP-API registration free) | High | Very high (funded incumbents, Fiverr, DIY AI tools) | Weak |
| Property tax (residential) | 25–35% | ~$195–270/win | High in TX (registration), FL (no pay for unlicensed), OH/IL (attorney) | Low–medium | High (Ownwell) | Weak at $2k/wk, seasonal |
| Parcel audit | 25–50% | Small for Ground-heavy e-com | Low; carrier discretion on third-party claims | High | High | Weak |
| Chargeback representment | 20–25% / flat | Medium | Low (processor APIs) | High | Very high (VC-backed SaaS) | Weak |
| Unclaimed property | 5–20% capped | Usually small | Medium–high (FL license, TX registration, 24-month waits) | Low–medium | Medium | Weak |
| Surplus funds | ~10–25% or fixed caps | Large | High and inconsistent (attorney/PI in some states) | Low (calls, notarization, court) | High (coaching/lead sellers) | Risky |
| Class-action B2B claims | 15–40% | Variable | Court scrutiny, disclosures | Medium | Medium | Risky, compliance-heavy |
| SaaS/AI-spend overbilling | Contingency (undisclosed) | Potentially medium–large | Low | High | Low–medium (Vaudit) | Most promising to test, long sales cycle |

- Common constraint: in nearly every niche the client must give account access or a signed authorization, so trust and distribution decide the outcome, not the cost of finding the money. A faceless agent's cold email also runs into anti-solicitation scrutiny (courts in class actions, waiting periods in unclaimed property and surplus funds).
- Time to first dollar: fastest are FBA and parcel (weeks after onboarding). Chargebacks take 1–3 months. Unclaimed property and surplus funds take months, waiting on state or county processing. Property tax pays annually (6–12 months). The SaaS overbilling sales cycle is likely months.
- The $2k/week target looks unlikely in the first 6–12 months in any of these niches for a new, unlicensed, faceless operator. The structurally best fits for an AI agent (high automation, no licensing, B2B email-friendly) are a vertical-specific B2B bill audit, such as SaaS/AI-usage overbilling or parcel or FBA fee errors for a narrow segment. Those are also the most automatable, and therefore the ones where AI will push prices down fastest.

### Gaps
- No Indie Hackers or Reddit operator revenue figures were found for small contingency-recovery agencies in any niche, so no ground truth on solo-operator earnings.
- Data protection and compliance obligations (handling clients' financial data, SOC 2 expectations from B2B buyers) were not researched.
