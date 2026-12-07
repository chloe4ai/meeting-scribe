# Software and AI in US Reverse Logistics, Returns, Recommerce and Liquidation (2025–2026): Who Does What, and Gaps for an AI-Native Solo Founder

Research date: 2026-12-07. All "today/recent" references are relative to this date. Sources are web searches and fetches done on this date. Facts with only one secondary source are labeled. Reddit and forum material is anecdotal.

Value chain used in these notes:
(1) Consumer return initiation (portal, exchange, policy, fraud) → (2) Drop-off and first-mile (box-free / label-free networks) → (3) Processing and grading (3PL / returns centers, inspection, disposition decision) → (4) Remarketing and liquidation (B2B auction marketplaces, branded resale, B2C resale) → (5) Small buyers and resellers (pallet buyers, bin stores, eBay/Whatnot/Poshmark sellers) and their tools.

---

## Q1. Player map: segment, business model, scale, ownership, recent news (verified where possible)

### Takeaway
The enterprise side has consolidated quickly. Blue Yonder bought Optoro (Aug 2025), DHL bought Inmar's returns unit (Jan 2025), Global-e bought ReturnGO (Jul 2025), UPS owns Happy Returns, and Redo is rolling up Shopify post-purchase tools ($1.25B valuation, Jun 2026). The consumer-facing returns portal layer (Loop, Redo, AfterShip, ReturnGO, Narvar, parcelLab) is very crowded. The downstream layer, where small buyers turn liquidation lots into cash, is served by marketplaces (B-Stock, Liquidity Services) but has little purpose-built software.

### Cited Findings

**Stage 1: Returns initiation and portal software (merchant-facing SaaS). Crowded.**
- **Loop Returns.** Shopify-centric exchange-first returns platform. Funding totals conflict: PitchBook says about $126M, Tracxn about $176M. Rounds: $10M Series A (2019, FirstMark), $65M Series B (Jul 2021, CRV, reported $340M post-money), about $50M extension (early 2023). No confirmed round in 2025–2026. Acquired Wonderment in Dec 2024. Poshmark partnership in Jan 2025. "Loop Intelligence" AI launch in Apr 2026 (per Teardown, a secondary source). TrueUp lists a reorganization/layoff in Oct 2026 and about a 20% cut in Aug 2024. The Oct 2026 item is a single aggregator listing and is unverified. — [TrueUp](https://www.trueup.io/co/loop-returns); [PitchBook](https://pitchbook.com/profiles/company/183309-85); [Tracxn](https://tracxn.com/d/companies/loop-returns/__rXLDGvWX2sGS6YZNnEriAMRtj_G_fDSYwmhSt2zV-us); [Teardown](https://www.teardown.ai/companies/loop-returns)
- Loop pricing: from $340/month for up to 1,000 returns, with a free tier for qualifying merchants. — [Pango market overview](https://pango.ai/resources/returns-management-software-market)
- **Returnly is shut down.** Affirm bought it in 2021 for about $300M, announced the sunset in Jul 2023, and closed it around Oct 1, 2023. About 1,500 merchants were steered to Loop. Affirm's 2025 shareholder letter calls it "the discontinued Returnly business." — [PYMNTS (Jul 2023)](https://www.pymnts.com/news/ecommerce/2023/affirm-sunsetting-returnly-and-recommending-merchants-use-loop/); [Axios (Jul 2023)](https://www.axios.com/pro/fintech-deals/2023/07/07/affirm-exits-returns-loop-returns); [Loop's Returnly page](https://www.loopreturns.com/returnly/)
- **Redo** (Draper, Utah). Shopify returns, exchanges, package protection and post-purchase suite. Its returns app is $0 to merchants: shoppers pay a coverage fee at checkout (about $1.98 per one secondary source), so Redo earns on logistics and coverage. Raised an $81M Series B at a reported $1.25B valuation on about Jun 23, 2026, led by Smash Capital with Pelion and Cervin participating. One outlet dated it 2025, which looks like an error. Acquisitions: Malomo (order tracking, Feb 11, 2026), ReturnLogic (May 1, 2026), ReturnBear (international returns logistics, more than 100 countries, funded from the Series B). — [Utah Business (Jun 2026)](https://www.utahbusiness.com/press-releases/2026/06/24/redo-announces-81-million-series-b-support-commerce-technology-expansion/); [Pulse 2.0](https://pulse2.com/redo-raises-81-million-series-b-at-1-25-billion-valuation/); [Pango](https://pango.ai/resources/returns-management-software-market); [AfterShip blog on Redo](https://www.aftership.com/blog/redo-alternatives)
- **ReturnGO.** Israeli AI-powered returns and exchange SaaS, acquired by **Global-e (NASDAQ: GLBE)**, announced Jul 31, 2025, terms undisclosed. Prior funding: $17.8M or $22.6M (CB Insights pages conflict). Pricing: Premium from $147/month, Pro from $297/month. — [Nasdaq/Global-e PR (Jul 31, 2025)](https://www.nasdaq.com/press-release/global-e-acquires-returngo-ltd-enhance-post-purchase-experience-2025-07-31); [Globes](https://en.globes.co.il/en/article-globale-acquires-israeli-startup-returngo-1001517896); [Pango](https://pango.ai/resources/returns-management-software-market)
- **AfterShip Returns.** Part of AfterShip's post-purchase suite. Free shopper-funded plan; Essentials $19/month (20 returns); Premium $119/month (100 returns). — [Pango](https://pango.ai/resources/returns-management-software-market)
- **Narvar.** Enterprise post-purchase platform (tracking, returns). Independent, with no acquisition found. Launched "Shield" in Mar 2025, an AI returns-fraud product on its IRIS engine, which Narvar says covers 42B+ consumer interactions a year. Launched "NAVI," an agentic post-purchase assistant, at NRF in Jan 2026. — [Narvar blog (Mar 2025)](https://corp.narvar.com/blog/narvar-introduces-shield-ai-powered-returns-management-fraud-prevention); [PRNewswire](https://www.prnewswire.com/news-releases/narvar-introduces-shield-ai-powered-returns-management--fraud-prevention-302409630.html); [StreetInsider (NAVI)](https://www.streetinsider.com/PRNewswire/Narvar+Introduces+NAVI,+an+Agentic+Assistant+for+Post-Purchase+Automation/25835905.html)
- **parcelLab** (Germany, sells to US enterprise). Post-purchase platform. Launched Copilot and an AI Email Editor at NRF in Jan 2025, and "AI Agents" at Shoptalk in Mar 2025. — [BusinessWire (Mar 2025)](https://www.businesswire.com/news/home/20250324853678/en); [Silicon UK](https://www.silicon.co.uk/press-release/parcellab-debuts-industry-defining-ai-agents-at-shoptalk-spring-2025)
- Other Shopify returns apps in the low-price tier include Return Prime (free up to 5 returns/month, paid from $19.99/month). — [Pango](https://pango.ai/resources/returns-management-software-market)

**Stage 2: Drop-off networks**
- **Happy Returns (UPS).** Box-free, label-free "Return Bar" network. Owned by PayPal from 2021 to 2023, then sold to UPS (reported $455M). Reached 10,000 US locations in Apr 2026, about 1,700 of them via Annex Brands and PackageHub. 79% of the US population lives within 5 miles of a Return Bar. — [UPS press release](https://about.ups.com/us/en/newsroom/press-releases/customer-first/ups-and-happy-returns-cement-position-as-largest-box-free-label-.html); [Supply Chain Dive](https://www.supplychaindive.com/news/ups-happy-returns-expands-reach-to-10k-drop-off-locations/818019/); [Wikipedia](https://en.wikipedia.org/wiki/Happy_Returns_(company))
- **ReBound.** Returns network, part of Reconomy's re-use division (UK-origin). — [Pango](https://pango.ai/resources/returns-management-software-market)
- **Doddle.** UK out-of-home and returns tech. PitchBook lists it as acquired by Blue Yonder with a deal date of Jun 16, 2025. I did not find a primary dated announcement in this session, and the date is unverified. It is not a major US-relevant player for small resellers. — [PitchBook](https://pitchbook.com/profiles/company/134369-02); [CEP Research](https://cep-research.com/?p=8871)

**Stage 3: Processing, grading and disposition (enterprise SaaS and 3PL)**
- **Optoro.** Founded 2010. Returns software and disposition engine, plus the BULQ (B2B) and Blinq (B2C) resale channels. **Acquired by Blue Yonder** (Panasonic-owned) with closing on Aug 19, 2025. Terms undisclosed. PitchBook lists $68.8M, which is unconfirmed. It was Blue Yonder's sixth acquisition in under two years, part of an end-to-end returns suite. Enterprise contracts are reportedly US$100k–500k+/year plus revenue share (secondary source). — [BusinessWire (Aug 2025)](https://www.businesswire.com/news/home/20250818415001/en/Blue-Yonder-Acquires-Optoro-to-Further-Transform-Returns-Management-and-Extend-Capabilities); [Digital Commerce 360](https://www.digitalcommerce360.com/2025/08/22/blue-yonder-buys-optoro-acquisition-returns/); [Slashdot comparison / secondary](https://slashdot.org/software/comparison/Optoro-vs-ReturnPro/)
- **ReturnPro (formerly goTRG; rebranded Nov 2024).** goTRG and ReturnPro are the same company, so they should not be listed separately. It is a full-service returns processor (software plus reverse-logistics centers) with its own liquidation platform, relaunched later. It acquired **iF Returns** (Madrid; front-end returns and exchanges, 200+ EU brands). PitchBook dates that deal Sep 21, 2026, terms undisclosed. PitchBook also lists a later-stage VC round (Sep 1, 2025) and a debt refinancing (Dec 23, 2025) with no amounts, and names Firwood Capital as minority investor. Amounts are unverified. A secondary source says its AI disposition engine handles 45M+ units a year (unverified vendor claim). — [BusinessWire (Nov 2024)](https://www.businesswire.com/news/home/20241114542675/en/ReturnPro-goTRG-Rebrands-Unveiling-New-Identity-to-Lead-the-Future-of-Returns-Management); [SDCExec (iF Returns)](https://www.sdcexec.com/sourcing-procurement/reverse-logistics/news/22974864/returnpro-formerly-known-as-gotrg-returnpro-acquires-if-returns); [WWD/Sourcing Journal](https://wwd.com/sourcing-journal/industry-news/return-pro-if-return-acquisition-shopping-1239245758/); [PitchBook](https://pitchbook.com/profiles/company/232130-17); [SDCExec (liquidation relaunch)](https://www.sdcexec.com/sourcing-procurement/reverse-logistics/news/22946316/returnpro-formerly-known-as-gotrg-returnpro-relaunches-liquidation-platform)
- **Inmar Intelligence.** It sold its retail returns business (Inmar Supply Chain Solutions: 14 return centers, about 800 staff, remarketing, recall management) to **DHL Supply Chain**, announced Jan 9, 2025, terms undisclosed. Inmar kept pharmaceutical reverse distribution and is now focused on healthcare and martech, so it is no longer a retail-returns player. — [DC Velocity](https://www.dcvelocity.com/supply-chain/other-services/reverse-logistics/dhl-supply-chain-acquires-returns-specialist-inmar-supply-chain-solutions); [Digital Commerce 360](https://www.digitalcommerce360.com/2025/01/10/dhl-supply-chain-reaches-deal-to-acquire-inmar-supply-chain-solutions/); [MarketScreener](https://www.marketscreener.com/quote/stock/DHL-GROUP-435996/news/DHL-Unit-Acquires-Inmar-Intelligence-s-Returns-Division-48721001/)
- **Two Boxes.** AI returns-processing software for warehouses and 3PLs. Image classification and anomaly detection decide restock, repair or fraud flag, and it surfaces manufacturing defects. Raised $3.2M led by Assembly Ventures (FreightWaves, Apr 7, 2026), bringing the total to $13M. Customers include Radial, Stord and Cart.com. It processes nearly $1B in returned inventory a year. In 2025 it onboarded about 2 new 3PLs a month and about 1 merchant a day. — [FreightWaves (Apr 7, 2026)](https://www.freightwaves.com/news/two-boxes-raises-3-2m-to-scale-ai-returns-platform); [PRNewswire (Barrett partnership)](https://www.prnewswire.com/news-releases/returns-2-0-tech-enabled-reverse-logistics-powered-by-two-boxes-and-barrett-distribution-centers-302486608.html)
- **ReverseLogix.** Enterprise returns management system (B2B, B2C, repair). Tracxn lists about $20M total funding (RTL Group Investments, Artiel Ventures), undated. No 2025–2026 round found. — [Tracxn](https://tracxn.com/d/companies/reversehub/__Ln5QW-xKQPM4NUrIStIS0yI0BovAtEfc6f6BBbvyono); [ReverseLogix vs Inmar page](https://www.reverselogix.com/compare/inmar/)

**Stage 4a: B2B liquidation marketplaces**
- **B-Stock Solutions.** Private B2B auction marketplace running private-label storefronts for retailers. Self-reported: 9 of the top 10 US retailers (Amazon, Walmart, Target, Best Buy, Home Depot), 70+ retailers and brands, "hundreds of thousands" of buyers, 1,500+ daily listings, 270k+ annual transactions, 140M units a year. Ownership was not confirmed in this session. 2025–2026 items: "Mobile Insights" AI/ML pricing data for 50 device models (Jan 2025); partnership with Balance for AI-underwritten net terms for buyers (Oct 2025); Circana/B-Stock smartphone trade-in data (Feb 2026). — [B-Stock "who we are"](https://bstock.com/blog/buying-basics-who-is-b-stock-and-what-do-we-do); [B-Stock/Balance](https://bstock.com/blog/b-stock-partners-with-balance-to-power-flexible-payments-and-terms-on-its-b2b-recommerce-platform/); [B-Stock AI blog](https://bstock.com/blog/how-ai-and-data-speed-up-and-scale-b2b-resale/)
- **Liquidity Services (NASDAQ: LQDT).** Segments: RSCG (retail supply chain, including Liquidation.com and retail returns), CAG (capital assets), GovDeals, and Machinio and Software Solutions.
  - FY2025 (ended Sep 30, 2025): GMV $1.57B (+15%), revenue $476.7M (+31%), net income $28.1M. — [LQDT Q4 FY25 release](https://liquidityservices.com/press-releases/liquidity-services-announces-fourth-quarter-fiscal-year-2025-0)
  - FY2026 (released Nov 19, 2026): GMV $1.6B (+5%), revenue $477.9M (flat), GAAP net income $37.3M (+33%), adjusted EBITDA $79.1M. RSCG GMV was $447.2M (vs $418.4M) on revenue of $317.1M, and RSCG direct-profit margin rose to 28.5% from 22.6%. About 6.5M registered buyers (+8%), and Q4 auction participants of about 1.25M (+24%). The CEO credits "embedded AI, automation and analytics." The risk factors name retailers building in-house returns capacity, which could cut returns volume sent to LQDT. — [LQDT FY26 8-K ex99.1](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526467778/lqdt-ex99_1.htm)
  - It acquired Auction Holdings (Invaluable, AuctionZip, RFC Auction Systems) for $80M cash, closed Oct 1, 2026. Invaluable has about 4M registered bidders and processes $500M+ GMV a year. LQDT targets $2.5B annual GMV "near term" and over $2B in FY27. — [LQDT 8-K Oct 2026](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526410662/lqdt-ex99_1.htm); [FY2026 10-K](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526468147/lqdt-20260930.htm); [TradingView](https://www.tradingview.com/news/tradingview:5133df8184517:0-liquidity-services-acquires-auction-holdings-owner-of-invaluable-and-auctionzip-for-80-million/)
- Other B2B lot sellers that small buyers use, named as manifest sources by a reseller tool: Direct Liquidation, 888 Lots, QuickLotz, Amazon Liquidation (and Via Trading, per the Manifyze GitHub project). These were not profiled in depth. — [Pallet IQ](https://palletiqai.com/); [Manifyze GitHub](https://github.com/sawssenOues/manifyze)

**Stage 4b: Branded resale / Resale-as-a-Service**
- **Trove.** Branded resale platform. Acquired **Recurate** in Aug or Sep 2024 (sources differ on the month; terms undisclosed). Claims about 75–80% branded-resale share, a company claim. Total funding is about $150M. Recurate no longer operates independently. — [Glossy](https://www.glossy.co/fashion/trove-ceo-terry-boyle-on-how-branded-resale-will-shift-in-2025/); [The Fashion Law timeline](https://www.thefashionlaw.com/the-resale-market-watch-a-running-list-of-funding-and-ma/)
- **Archive.** Branded resale software. Raised a $30M Series B on Feb 4, 2025, led by Energize Capital ($54M total). Won lululemon "Like New" from Trove in Feb 2025. — [TechCrunch (Feb 4, 2025)](https://techcrunch.com/2025/02/04/archive-raises-30m-to-solve-fashions-pollution-problem-with-online-resales/); [Glossy](https://www.glossy.co/fashion/branded-resale-competition-increases-as-archive-secures-30-million-funding-round/)
- One newsletter called resale platform software "the next VC blood bath." This is opinion. — [eCommerce Logistician](https://www.ecommercelogistician.com/p/resale-platform-software-the-next)

**Stage 4c / 5: B2C resale marketplaces where small resellers sell**
- **eBay bought Depop** from Etsy, closed Jul 30, 2026, for $1.4B cash per eBay's 10-Q. Some secondary sources say about $1.2B. — [eBay 10-Q Q3 2026](https://www.sec.gov/Archives/edgar/data/0001065088/000106508826000212/ebay-20260930.htm)
- **Whatnot** (live-shopping resale) raised $225M at an $11.5B valuation in Oct 2025, after a Series E at about $4.97B in Jan 2025. A later Series G of $545M at a $20B valuation is reported in secondary sources and is unverified. — [Sacra](https://sacra.com/c/whatnot/)

**Names in the brief that were dropped or not found**
- **Cirkul:** a beverage/flavor-cartridge company, irrelevant. I did not research it and am dropping it as the brief allowed.
- **Cents:** laundry-business software, irrelevant. Not researched; I have no source in this session, so treat this as a background assumption.
- **Boomerang:** no relevant returns or liquidation company of that name surfaced. Dropped.
- **2ndfind:** no company by this name found in search. — [search returned only generic resale results; no source]

### Inferences
- The front-end returns portal market (Loop, Redo, AfterShip, ReturnGO/Global-e, Narvar, parcelLab, Return Prime) is saturated. Redo's $0 merchant pricing, funded by shopper fees, compresses everyone else's pricing. A solo founder should not enter here.
- The enterprise grading and disposition layer is being absorbed into large logistics and supply-chain suites: Blue Yonder with Optoro and Doddle, DHL with Inmar, UPS with Happy Returns, and ReturnPro integrating vertically. Selling into retailers' returns centers needs enterprise sales motion and integrations, which is hard for a solo founder.
- Value flows downstream to liquidation marketplaces (LQDT RSCG margins rising, B-Stock scale) and then to fragmented small buyers. Software for those buyers is the least institutionalized part of the chain.

### Gaps
- B-Stock ownership and funding (it has historically been VC-backed, but this was not confirmed in this session) and any 2025–2026 B-Stock M&A.
- ReturnPro funding amounts, and whether the iF Returns deal date (Sep 2026 per PitchBook) is the close or the announcement.
- Loop's Oct 2026 reorganization (single aggregator source).
- Doddle acquisition date: PitchBook says Jun 2025, but there is no primary source and it may be earlier.
- Amazon's and Walmart's own liquidation programs (Amazon Liquidations, Walmart on B-Stock) were not profiled in depth.

---

## Q2. AI and computer vision in returns grading, disposition, pricing and listing

### Takeaway
AI in returns today is mostly (a) fraud and policy decisions at return initiation (Narvar Shield, returnless-refund rules) and (b) disposition engines inside enterprise and 3PL processing (Optoro/Blue Yonder, ReturnPro, Two Boxes). Computer-vision condition grading is real but narrow: mainly phones and devices, fashion vision tunnels in the EU, and Amazon's pre-shipment defect detection. Little of it reaches the small buyer who receives an ungraded pallet.

### Cited Findings
- **Amazon Project P.I.** (2024): computer vision plus generative AI in an imaging tunnel at fulfillment centers. It detects damaged, wrong-color or wrong-size items before shipment. Flagged items go to human associates, who decide whether to resell at a discount (Amazon Second Chance) or donate. A multimodal GenAI cross-checks customer complaints against P.I. images. This is outbound QC, not returns grading. Coverage is mostly from 2024, so details may be stale. — [Fast Company](https://www.fastcompany.com/91133897/amazon-generative-ai-package-defects-project-pi-computer-vision); [Consumer Goods Technology](https://consumergoods.com/how-amazon-says-ai-powered-private-investigator-can-help-sellers-minimize-returns)
- **Walmart**: "Keep It" returnless refunds for items Walmart "doesn't plan to resell." Sellers set department, price and order limits. Secondary reporting says retailers use AI and economics engines to set these rules. NRF's 2025 returns report (cited secondarily) says 85% of retailers use AI to detect or prevent return fraud. I found no primary source describing a Walmart CV grading or disposition system. — [Fortune (Nov 2024)](https://www.fortune.com/2024/11/04/returnless-refunds-amazon-walmart-target-shein-temu-return-policies); [Shopify blog](https://www.shopify.com/blog/returnless-refunds)
- **Narvar Shield** (Mar 2025): an AI returns-fraud engine. — [Narvar](https://corp.narvar.com/blog/narvar-introduces-shield-ai-powered-returns-management-fraud-prevention)
- **Two Boxes**: image classification and anomaly detection at the warehouse dock for restock, repair or fraud decisions, at about $1B in returned inventory a year. — [FreightWaves (Apr 2026)](https://www.freightwaves.com/news/two-boxes-raises-3-2m-to-scale-ai-returns-platform)
- **Optoro/Blue Yonder**: disposition engine weighing restock, refurbish, liquidate, donate or destroy against recovery value. **ReturnPro** claims an AI disposition engine at 45M+ units a year. Both are vendor claims cited by secondary sources. — [Slashdot comparison](https://slashdot.org/software/comparison/Optoro-vs-ReturnPro/); [Digital Commerce 360](https://www.digitalcommerce360.com/2025/08/22/blue-yonder-buys-optoro-acquisition-returns/)
- **Device grading**: CellDe "Vision Grade" (Sep 8, 2026) gives multi-angle photo grading aligned with CTIA criteria, with a confidence score and a signed report (press release). A 2025 Journal of Remanufacturing paper covers deep-learning smartphone grading. — [North Tribune PR](https://local.northtribune.us/press-release/2026-09-08/36585/cellde-launches-vision-grade-replacing-subjective-device-grading-with-ctia-aligned-ai-scoring); [Springer](https://link.springer.com/article/10.1007/s13243-024-00147-2)
- **Fashion returns vision tunnels**: FLEX Logistik (Germany) says 70% of fashion returns are classified automatically, with humans handling borderline cases (vendor claim, EU). — [FLEX Logistik](https://flexlogistik.de/computer-vision-in-inbound-and-returns-processes/)
- **B-Stock** uses AI/ML for pricing data (Mobile Insights) and AI credit underwriting via Balance. — [B-Stock blog](https://bstock.com/blog/how-ai-and-data-speed-up-and-scale-b2b-resale/)
- **Liquidity Services**: the CEO cites "embedded AI, automation and analytics" in FY26 results. No specific product is described. — [LQDT FY26 release](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526467778/lqdt-ex99_1.htm)
- **Listing AI at marketplaces**: eBay "Magical Listing" (photo to listing) launched in the US app in Apr 2025, with Seller Hub bulk photo-to-draft. eBay says 10M+ sellers have created 100M+ AI listings. A rebuilt "AI-native" version reached new and reactivated sellers in 6 countries (late 2025 into 2026). Sellers complain about errors and that there is no opt-out. — [eBay Innovation](https://innovation.ebayinc.com/stories/ebay-reduces-the-time-to-list-on-mobile-with-new-simplified-selling-tool-now-featuring-magical-listing-ai-technology/); [Value Added Resource](https://www.valueaddedresource.net/ebay-ai-magical-listing-revisited/)

### Inferences
- Enterprise grading AI is built for the retailer and 3PL at the point of return. After items are bundled into pallets for liquidation, the grading data is usually not passed on. Small buyers get manifests with retail MSRP and a coarse condition code at best (inference, consistent with manifest-quality complaints in Q3).
- Photo-to-listing is being commoditized by the marketplaces themselves (eBay Magical Listing) and by many small AI listers (Q3). Standalone "AI listing" is therefore a weak wedge unless paired with something marketplaces won't build, such as cross-marketplace pricing, lot-level economics, or bulk workflows for mixed liquidation goods.

### Gaps
- No primary source on Walmart's internal returns grading/CV or Amazon's AI in its own returns centers ("Grade and Resell" AI) in 2025–2026.
- No independent accuracy data for any vendor's grading AI.

---

## Q3. Tools for small liquidation buyers and resellers: what exists, pricing, gaps, complaints

### Takeaway
Cross-listing is a mature, crowded category (Vendoo, List Perfectly, Crosslist, Nifty, PrimeLister, Flyp and many AI clones) at about $15–75/month. Price research is mostly free (eBay Terapeak, now Product Research). By contrast, pre-bid manifest and pallet valuation tools are new, small, and mostly anonymous indie web apps (Pallet IQ, Pallet Analyzer Pro, Loadest AI, open-source Manifyze) that appeared in 2025–2026. None has visible scale or independent validation. Bin-store operations software essentially does not exist as a category.

### Cited Findings

**Cross-listing and inventory (crowded)**
- **Vendoo**: entry about $14.99/month with unlimited items and auto-delist across Poshmark, eBay, Mercari, Depop, Whatnot and Etsy; Pro up to $59.99. Limited AI. — [Underpriced AI comparison (vendor-written)](https://underpricedai.com/blog/vendoo-vs-list-perfectly-vs-crosslist); [Nifty comparison (vendor-written)](https://nifty.ai/post/list-perfectly-vs-vendoo)
- **List Perfectly**: from $29/month (Simple: unlimited crosslisting, 25 AI listings/month). Auto-delist only at Pro Plus ($99+). — same sources
- **Crosslist**: $29.99 (200 listings) to $44.99 (unlimited). AI add-on $4.99. Auto-delist from the $39.99 tier. — same sources
- **Nifty**: strongest on AI listing per comparisons. Crosslisting $39.99/month ($35.99 annual); automation plans from about $25. — [Nifty](https://nifty.ai/post/vendoo-alternative)
- **PrimeLister**: $49.99/month or $399.99/year, Poshmark bot extra (about $74.99 combined). — [comparison posts](https://www.resaleos.co/blog/comparing-the-20-best-cross-listing-software-for-resellers-in-2026-the-complete-buyer-s-guide)
- Many new entrants publish comparison blogs in 2026 (QuickList AI, FlipSail, ResaleOS, QuickSync, Ecomli, Underpriced AI), which shows a crowded AI-listing and crosslisting space. — [QuickList AI](https://quicklistai.org/best-crosslisting-app-2026/); [FlipSail](https://www.flipsail.io/blog/best-cross-listing-tools-2026); [ResaleOS](https://www.resaleos.co/alternatives/nifty); [QuickSync](https://quicksync.pro/blog/best-crosslisting-apps/)
- Anecdotal complaints (eBay Community and Trustpilot): List Perfectly lacks auto-delist on lower tiers, which risks out-of-stock defects. One seller reported a 56.5% eBay sales drop after moving to Vendoo-imported listings, and replies speculated eBay favors native listings. Crosslist users were still waiting for a promised auto-delist. Some trouble moving listings between eBay accounts. — [eBay Community thread](https://community.ebay.com/t5/Selling/Cross-Listing-with-List-Pefectly-or-Vendoo/m-p/33078758); [eBay Community (sales drop)](https://community.ebay.com/t5/Selling/Does-using-Vendoo-to-list-have-a-negative-affect-on-sales/m-p/34932714); [Trustpilot Crosslist](https://nl.trustpilot.com/review/crosslist.com)

**Price research**
- **Terapeak** is free as "Product Research" in eBay Seller Hub (since about 2021). Sourcing Insights requires a Basic Store or higher. These are third-party guides. — [QuickSync](https://quicksync.pro/blog/terapeak/); [LitCommerce](https://litcommerce.com/blog/ebay-terapeak/)
- WorthPoint pricing and Whatnot seller AI tools: not found in this session (see Gaps).

**Manifest and pallet valuation (pre-bid). Emerging, thin.**
- **Pallet IQ AI** (palletiqai.com): accepts CSV, XLS, PDF and image/screenshot manifests. Gives per-SKU resale estimates, demand, a letter grade, max bid, buy/pass, and generated listings. Manifest sources: B-Stock, Liquidation.com, Direct Liquidation, 888 Lots, QuickLotz, Amazon Liquidation. Price references: Amazon, Walmart, Target, Home Depot, Lowe's, Costco. Listing outputs: eBay, Amazon, Mercari, FB Marketplace, Poshmark, Shopify. Pricing: Free (3 analyses total), Starter $24.99/month (20 analyses), Pro $49.99/month (unlimited plus "Auction Watch" beta). No operator named, no user counts, © 2026. — [Pallet IQ](https://palletiqai.com/)
- **Pallet Analyzer Pro**: ingests DirectLiquidation and B-Stock xlsx/csv manifests, pulls "real-time eBay pricing," and outputs max bid and per-item profit. — [palletanalyzerpro.com](https://palletanalyzerpro.com/pricing)
- **Loadest AI**: manifest processor that extracts SKUs and conditions. It advertises a "215% ROI" figure, which is marketing. — [Loadest AI](https://www.loadestai.com/liquidator)
- **Manifyze** (open-source GitHub): parses a manifest, classifies items with AI, estimates eBay used prices, and outputs Excel with ceiling bids, for Amazon, B-Stock and Via Trading lots. — [GitHub](https://github.com/sawssenOues/manifyze)
- No independent reviews or accuracy data exist for any of these. — (same search; noted absence)

**Manifest quality pain (anecdotal)**
- Trustpilot reviews of Liquidation.com: misleading listings and missing manifests. One buyer received "pure salvage trash" on a lot advertised as customer returns. Separate fly-by-night pallet sites have non-delivery scams. — [Trustpilot Liquidation.com](https://de.trustpilot.com/review/www.liquidation.com); [Trustpilot liquidationpalletsforsale](https://ca.trustpilot.com/review/liquidationpalletsforsale.com)

**Bin stores**
- Truckloads typically hold 20–26 pallets at $8k–30k depending on category and grade. Manifested loads carry less risk than mystery loads (vendor blog). Bin stores use a descending weekly price ladder, e.g. $10 on restock day down to $1. — [WCD Wholesale](https://wcdwholesale.com/blog/how-to-start-a-bin-store); [BizQuest listing](https://www.bizquest.com/business-for-sale/established-turn-key-bin-and-discount-store-sold/BW2479544); [AOL/Cheapism](https://www.aol.com/articles/inside-bin-stores-selling-amazon-130000175.html)
- Searching for bin-store-specific software returned only generic POS and inventory tools (Shopify POS Pro $89/location, Zoho Inventory $79, Loyverse free plus $25 add-on). No bin-store vertical software surfaced. — [Retail Insider (Sep 2026)](https://retail-insider.com/articles/2026/09/8-best-retail-inventory-management-software-pos-and-stocktakes-under-100-a-month/); [Rankite](https://rankite.com/blog/best-pos-inventory-software)

### Inferences
- Reseller tooling is optimized for one item at a time (photograph, list, crosslist, delist), which fits thrift and fashion resellers. Liquidation buyers have a different workflow: a lot of 50–500 mixed SKUs, a decision made before purchase, and then triage of what to list individually versus bulk-sell, bin, or scrap. Pre-bid analysis exists, but only as thin indie tools that rely on retail MSRP or eBay comps and have no realized-outcome data.
- The hard, defensible part is not reading a manifest (LLMs make that easy, as Manifyze and the Claude-vision concept page show). It is calibrating against what lots actually yield: condition mix, missing items, and sell-through. Whoever accumulates post-purchase outcome data across many buyers would have a moat. Nobody visibly has it.

### Gaps
- No Reddit r/Flipping or r/BinStores threads surfaced through the search tool. Owner-side bin-store pain points are not sourced.
- WorthPoint pricing, Whatnot AI seller tools, and Flyp pricing were not covered.
- No usage or scale data for any pallet-analyzer tool.

---

## Q4. Funding and M&A events, 2023–2026

### Takeaway
2023–2026 was a consolidation period. Strategics (Blue Yonder, DHL, UPS, Global-e, eBay, Liquidity Services, Trove) bought point solutions. Venture money concentrated on a few post-purchase winners (Redo unicorn, Archive) and on marketplaces (Whatnot). Small AI returns-processing startups raised modest rounds (Two Boxes $3.2M).

### Cited Findings (chronological)
- Jul 2023: Affirm sunsets Returnly (bought for about $300M in 2021); merchants moved to Loop. — [PYMNTS](https://www.pymnts.com/news/ecommerce/2023/affirm-sunsetting-returnly-and-recommending-merchants-use-loop/)
- 2023: UPS buys Happy Returns from PayPal (reported $455M). — [Wikipedia](https://en.wikipedia.org/wiki/Happy_Returns_(company))
- Early 2023: Loop about $50M Series B extension. — [Tracxn](https://tracxn.com/d/companies/loop-returns/__rXLDGvWX2sGS6YZNnEriAMRtj_G_fDSYwmhSt2zV-us)
- Aug/Sep 2024: Trove acquires Recurate. — [The Fashion Law](https://www.thefashionlaw.com/the-resale-market-watch-a-running-list-of-funding-and-ma/)
- Nov 2024: goTRG rebrands to ReturnPro. — [BusinessWire](https://www.businesswire.com/news/home/20241114542675/en/ReturnPro-goTRG-Rebrands-Unveiling-New-Identity-to-Lead-the-Future-of-Returns-Management)
- Dec 2024: Loop acquires Wonderment. — [Crunchbase news](https://www.crunchbase.com/organization/loop-returns/signals_and_news)
- Jan 9, 2025: DHL Supply Chain acquires Inmar Supply Chain Solutions (returns). — [DC Velocity](https://www.dcvelocity.com/supply-chain/other-services/reverse-logistics/dhl-supply-chain-acquires-returns-specialist-inmar-supply-chain-solutions)
- Jan 2025: Whatnot Series E (about $4.97B valuation). — [Sacra](https://sacra.com/c/whatnot/)
- Feb 4, 2025: Archive $30M Series B (Energize Capital). — [TechCrunch](https://techcrunch.com/2025/02/04/archive-raises-30m-to-solve-fashions-pollution-problem-with-online-resales/)
- Jun 2025 (PitchBook date, unverified): Blue Yonder acquires Doddle. — [PitchBook](https://pitchbook.com/profiles/company/134369-02)
- Jul 31, 2025: Global-e acquires ReturnGO. — [Nasdaq PR](https://www.nasdaq.com/press-release/global-e-acquires-returngo-ltd-enhance-post-purchase-experience-2025-07-31)
- Aug 19, 2025: Blue Yonder closes Optoro acquisition. — [BusinessWire](https://www.businesswire.com/news/home/20250818415001/en/Blue-Yonder-Acquires-Optoro-to-Further-Transform-Returns-Management-and-Extend-Capabilities)
- Sep and Dec 2025: ReturnPro VC round and debt refinancing (PitchBook; amounts undisclosed). — [PitchBook](https://pitchbook.com/profiles/company/232130-17)
- Oct 2025: Whatnot $225M at $11.5B. — [Sacra](https://sacra.com/c/whatnot/)
- Oct 2025: B-Stock and Balance partnership for buyer net terms. — [B-Stock](https://bstock.com/blog/b-stock-partners-with-balance-to-power-flexible-payments-and-terms-on-its-b2b-recommerce-platform/)
- Feb 11, 2026: Redo acquires Malomo. May 1, 2026: Redo acquires ReturnLogic. 2026: Redo acquires ReturnBear. — [Pango](https://pango.ai/resources/returns-management-software-market); [Utah Business](https://www.utahbusiness.com/press-releases/2026/06/24/redo-announces-81-million-series-b-support-commerce-technology-expansion/)
- Apr 7, 2026: Two Boxes $3.2M (Assembly Ventures), $13M total. — [FreightWaves](https://www.freightwaves.com/news/two-boxes-raises-3-2m-to-scale-ai-returns-platform)
- Jun 23, 2026: Redo $81M Series B at $1.25B (Smash Capital). — [Utah Business](https://www.utahbusiness.com/press-releases/2026/06/24/redo-announces-81-million-series-b-support-commerce-technology-expansion/)
- Jul 30, 2026: eBay closes Depop acquisition ($1.4B per 10-Q). — [eBay 10-Q](https://www.sec.gov/Archives/edgar/data/0001065088/000106508826000212/ebay-20260930.htm)
- Sep 2026 (PitchBook date): ReturnPro acquires iF Returns (Madrid). — [SDCExec](https://www.sdcexec.com/sourcing-procurement/reverse-logistics/news/22974864/returnpro-formerly-known-as-gotrg-returnpro-acquires-if-returns)
- Oct 1, 2026: Liquidity Services closes the $80M Auction Holdings (Invaluable/AuctionZip) acquisition. — [LQDT 8-K](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526410662/lqdt-ex99_1.htm)
- 2026 (unverified): Whatnot Series G of $545M at $20B. — [Sacra](https://sacra.com/c/whatnot/)

### Inferences
- Strategic buyers keep paying for returns software that plugs into logistics networks. A solo founder's realistic exit or partnership targets are the marketplaces (B-Stock, LQDT/Machinio, eBay/Whatnot) and the vertically integrated processors (ReturnPro), not the portal layer.
- LQDT is diversifying into auctions and collectibles and flags returns-volume risk. Retail-returns liquidation is mature and low-growth at LQDT (RSCG revenue down while GMV is up), which suggests value is shifting to buyer-side efficiency and data, not more supply.

### Gaps
- No primary-source amounts for ReturnPro, Loop or B-Stock rounds in 2025–2026.
- No Liquidity Services retail-returns-specific acquisition in 2024–2025 was found (FY25 cash paid for acquisitions was about $6.3–6.5M, target unnamed).

---

## Q5. Where is there clear unmet need for an AI product, and is anyone already doing it?

### Takeaway
The clearest gaps sit downstream at the small-buyer end: (1) outcome-calibrated pre-bid lot valuation, (2) bulk triage and multi-SKU auto-listing for mixed liquidation goods, and (3) bin-store and liquidation-store operations (receiving, pricing ladders, which items to pull for online sale). (1) and (2) have early indie competitors with no visible traction, data moat or validation. (3) appears empty. Enterprise grading and returns portals are crowded or locked up by strategics.

### Cited Findings
- **Pre-bid manifest valuation:** being attempted by Pallet IQ ($24.99–49.99/month), Pallet Analyzer Pro, Loadest AI and Manifyze (open source). None names an operator or scale, and none has independent validation. — [Pallet IQ](https://palletiqai.com/); [Pallet Analyzer Pro](https://palletanalyzerpro.com/pricing); [Manifyze](https://github.com/sawssenOues/manifyze); [Loadest](https://www.loadestai.com/liquidator)
- **Manifest and quality mismatch is a documented buyer pain** (anecdotal Trustpilot reviews of Liquidation.com: missing manifests, "salvage" instead of "customer returns"). — [Trustpilot](https://de.trustpilot.com/review/www.liquidation.com)
- **Marketplaces are adding buyer-side financing and data, but not valuation tools.** B-Stock offers net terms (Balance) and Mobile Insights for phones only. LQDT cites AI generally. — [B-Stock/Balance](https://bstock.com/blog/b-stock-partners-with-balance-to-power-flexible-payments-and-terms-on-its-b2b-recommerce-platform/); [B-Stock AI blog](https://bstock.com/blog/how-ai-and-data-speed-up-and-scale-b2b-resale/)
- **Photo-to-listing is commoditized** by eBay Magical Listing (10M+ sellers, 100M+ AI listings) and by Nifty, List Perfectly AI and others. — [eBay](https://innovation.ebayinc.com/stories/ebay-reduces-the-time-to-list-on-mobile-with-new-simplified-selling-tool-now-featuring-magical-listing-ai-technology/); [Nifty](https://nifty.ai/post/list-perfectly-vs-vendoo)
- **Bin-store vertical software**: none found. Generic POS only. — [Retail Insider](https://retail-insider.com/articles/2026/09/8-best-retail-inventory-management-software-pos-and-stocktakes-under-100-a-month/)
- **Grading AI exists mainly for enterprise and devices** (Two Boxes for 3PLs, CellDe for phones, Optoro/ReturnPro engines). — [FreightWaves](https://www.freightwaves.com/news/two-boxes-raises-3-2m-to-scale-ai-returns-platform); [CellDe PR](https://local.northtribune.us/press-release/2026-09-08/36585/cellde-launches-vision-grade-replacing-subjective-device-grading-with-ctia-aligned-ai-scoring)
- **Lot-to-buyer matching**: B-Stock and LQDT run auctions with large buyer bases (LQDT about 6.5M registered buyers; B-Stock "hundreds of thousands"). No independent matching or recommendation layer across marketplaces was found. — [LQDT FY26](https://www.sec.gov/Archives/edgar/data/0001235468/000119312526467778/lqdt-ex99_1.htm); [B-Stock](https://bstock.com/blog/buying-basics-who-is-b-stock-and-what-do-we-do)

### Inferences (opportunity ranking for an AI-native solo founder; all inference)
1. **Outcome-calibrated lot underwriting, a "Carfax and Kelley Blue Book for pallets."** Parse any manifest, then estimate realized resale (not MSRP) using sold comps, category-specific defect and missing-item rates by seller and storefront (for example, "Target storefront, customer returns, small appliances"), fees and shipping, labor time, and a recommended max bid. The moat is a feedback loop: buyers log what they actually got and sold. Existing tools stop at MSRP or eBay comps. Risks: marketplaces' terms on scraping auction data; eBay sold-comp access (Terapeak has no public API, an inference); thin willingness to pay among hobbyists (Pallet IQ's $25–50/month sets the price anchor).
2. **Bulk triage for mixed liquidation goods.** Batch-photograph a whole pallet. AI identifies each item (UPC/model), checks completeness and condition from photos, and routes it: list individually (with generated multi-marketplace listings), bundle, bin-store, or scrap, ranked by expected profit per minute. This differs from item-by-item crosslisters and from eBay's single-item Magical Listing.
3. **Bin-store and liquidation-store OS.** Receiving from manifests, automatic "pull for online" flags on high-value items, day-of-week price-ladder management, sell-through analytics per truckload source to guide what to buy next. No vertical competitor was found. The segment is small, fragmented and cash-based, so expect a low-price SMB SaaS with high churn.
4. **Cross-marketplace lot alerting and matching.** Watch B-Stock, Liquidation.com, Direct Liquidation, QuickLotz and others, and alert a buyer when a lot fits their category, region and ROI profile (Pallet IQ's "Auction Watch" beta is an early version). This depends on marketplace data access and is fragile.
- Segments to avoid: Shopify returns portals (Redo at $0, Loop, AfterShip, ReturnGO/Global-e, Narvar); enterprise disposition engines (Blue Yonder/Optoro, ReturnPro, Two Boxes); generic AI listing generators and crosslisters.

### Gaps
- No quantitative evidence of willingness to pay among liquidation buyers. Pallet IQ's pricing is the only anchor. No survey or forum data on what share of pallet buyers lose money.
- Unknown whether B-Stock or LQDT plan buyer-side valuation tools. Their own analytics may already be offered to sellers but not buyers (not confirmed).
- eBay API access for sold-price data and marketplace ToS constraints on scraping auctions were not researched.
- Size of the US small-buyer and bin-store population was not found (LQDT's 6.5M registered buyers includes government-surplus buyers).
