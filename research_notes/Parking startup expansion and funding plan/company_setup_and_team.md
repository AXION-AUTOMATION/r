# Company Setup, Legal/Financial Housekeeping, and Team-Building Before Applying to Accelerators / Pitching Pre-Seed (Orlando, FL founder; as of Nov 29, 2026)

_General information, not legal or tax advice. Items flagged **[lawyer]** or **[CPA]** need a professional. Vendor prices change often; every figure below carries its source date where known. Primary sources (Delaware, IRS, USPTO, Apple, YC) were fetched directly on 2026-11-29; Carta and Sunbiz pages returned HTTP 403 to direct fetch, so their figures come from search-result summaries of those pages and should be re-checked._

## 1. Entity choice (Delaware C-corp vs Florida LLC), whether to incorporate before applying, formation costs, Delaware franchise tax, Florida foreign qualification

### Takeaway
YC says you do **not** need to incorporate before applying ("Nope"), and helps accepted companies incorporate. For a VC path, though, the default is a **Delaware C-corp**, and the cheapest clean route is **Stripe Atlas at $500 all-in for year 1** (Delaware fee, registered agent, EIN filing, Cooley-designed founder docs, and 83(b) filing). Recurring cost is roughly **$700–$800/yr**: Delaware ~$450 (APVC-method franchise tax + $50 report), registered agent ~$100–125, Florida annual report $150, Apple $99. The Florida foreign qualification is a **one-time ~$105**. The most expensive avoidable mistake is paying Delaware's default **Authorized Shares** franchise-tax bill (~$85K for a typical 10M-share startup) instead of filing under the **Assumed Par Value Capital** method (~$400).

### Cited Findings
**Do you have to incorporate before applying? Which jurisdiction?**
- YC FAQ, on whether you must incorporate before applying: "Nope." If accepted, YC helps you incorporate. Companies incorporated outside the US, Canada, Singapore or Cayman must create a parent company in one of those jurisdictions, which YC calls "a significant effort on your part." YC invests **$500,000** in each company. — [YC FAQ](https://www.ycombinator.com/faq)
- YC's deal page says it invests in corporations in the US, Canada, Cayman and Singapore. It does not say "Delaware" explicitly. — [YC Deal](https://www.ycombinator.com/deal)
- YC's Send-a-SAFE tool supports only US-incorporated companies. — [YC Documents](https://www.ycombinator.com/documents)
- **Techstars:** I found no Techstars FAQ answer requiring a Delaware C-corp at application time. A secondary source says top investors "ultimately want and expect you to be a Delaware C Corporation, but it's not an absolute requirement for your initial accelerator application." — [Techstars help center (searched)](https://help.techstars.com/support/solutions/folders/4000039668); [wisp.blog](https://wisp.blog/blog/do-you-need-a-delaware-c-corp-to-apply-to-yc-or-hustle)
- An LLC has to convert to a Delaware C-corp to raise VC. — [SeedLegals](https://seedlegals.com/us/resources/how-to-incorporate-a-startup-usa/)
- (Search-result summary; the specific source among AngelList/Stripe explainers was not pinned down) The overwhelming majority of venture-backed startups are incorporated in Delaware, even when they have no operations there. — [AngelList – Delaware C-corp](https://www.angellist.com/learn/delaware-c-corp); [Stripe – What is a Delaware C-corp](https://stripe.com/au/resources/more/what-is-a-delaware-c-corp)

**Formation services (2026 pricing)**
- **Stripe Atlas: $500 one-time**, "including Delaware filing fees and your first year of registered agent service." Registered agent is **$100/yr** after year 1. Documents were designed with Cooley and include bylaws, board consents, stock purchase agreements, and board/officer appointments. You set founder vesting period, cliff and start date. **83(b) is filed with the IRS at no additional cost.** IP assignment is part of the setup. Atlas forms Delaware C-corps or LLCs. The application takes under 10 minutes, and most companies are incorporated within one business day. The EIN usually arrives in **1–2 business days** if you have a US SSN, US address and US phone; otherwise it can take several weeks. Perks: $2.5K Stripe credits, more than $200K in partner offers (AWS, Google and OpenRouter named), and **$500** if you open a Stripe Treasury account within 7 days of incorporating. — [Stripe Atlas](https://stripe.com/atlas)
- **Clerky:** about $427 pay-per-use formation, or about $819 for a lifetime plan with unlimited legal documents for the company's life. Registered agent is about $125/yr. Includes 83(b) paperwork. Delaware C-corp only. **Firstbase Start:** $399 plus state fees, with registered agent renewal about $299/state/yr. **Gust Launch:** about $450/yr. **Doola:** about $297. Atlas's optional compliance service is about $500/yr. Source is a third-party comparison dated Oct 23, 2026. — [Beancount.io (Oct 2026)](https://beancount.io/blog/2026/10/23/stripe-atlas-vs-firstbase-vs-clerky-incorporation-service-comparison-guide)
- Clerky's standard founder terms: 4-year monthly vesting, 1-year cliff, and 100% double-trigger acceleration that users can't change. — [Clerky Help](https://help.clerky.com/article/1736-what-are-customary-stock-vesting-terms-for-startup-founders)
- Two unverified secondary reports: Firstbase was offered at $99 (vs $399 list) on Oct 17, 2026, with state fees extra; and Clerky is "joining Stripe," with no pricing changes announced. — [Rho – Atlas vs Clerky](https://www.rho.co/blog/stripe-atlas-vs-clerky); [Rho – Firstbase pricing](https://www.rho.co/blog/firstbase-pricing)
- **DIY Delaware:** the Division of Corporations publishes a Corporate Fee Schedule (Aug 2026 PDF) and filing-fee calculators. I couldn't extract the exact certificate-of-incorporation fee. — [Delaware – Fees](https://corp.delaware.gov/fee/)

**Delaware annual franchise tax and annual report**
- Due **March 1** every year. Annual report fee is **$50** for a non-exempt domestic corporation. Minimum tax is **$175** under the Authorized Shares method and **$400** under the Assumed Par Value Capital (APVC) method. Maximum is $200,000 ($250,000 for large corporate filers). Late filing costs a **$200 penalty** plus **1.5%/month interest**. Quarterly installments apply only if you owe at least $5,000. — [Delaware – Franchise Tax](https://corp.delaware.gov/frtax/)
- **Authorized Shares method:** 5,000 shares or fewer = $175; 5,001–10,000 = $250; then +$85 for each additional 10,000 shares or part of 10,000. Delaware's own examples: 10,005 shares = $335; 100,000 shares = $1,015. — [Delaware – Franchise Tax Calculation](https://corp.delaware.gov/frtaxcalc/)
- **APVC method:** you report total issued shares and total gross assets ("total assets" on Form 1120 Schedule L). Assumed par = gross assets ÷ issued shares, to 6 decimals. Assumed par value capital = assumed par × authorized shares whose par is below the assumed par (plus par × shares whose par is higher). Tax is $400 per $1M or part of $1M, with a **$400 minimum**. — [Delaware – Franchise Tax Calculation](https://corp.delaware.gov/frtaxcalc/)
- Conflict: a vendor blog puts the Delaware minimum at "roughly $300" and suggests budgeting "$400–$600/year." The official minimums are $175 or $400, plus the $50 report fee. Use the official figures. — [Beancount.io](https://beancount.io/blog/2026/10/23/stripe-atlas-vs-firstbase-vs-clerky-incorporation-service-comparison-guide) vs [Delaware](https://corp.delaware.gov/frtax/)

**Florida foreign qualification and annual report (Delaware corp doing business in Orlando)**
- A foreign profit corporation registers to transact business in Florida on **Form CR2E007**, online through Sunbiz or by mail. Secondary sources put the state cost at **$70 filing + $35 registered agent designation = $105**. The official PDF and fee page returned 403 to my fetch, so verify before paying. — [LegalZoom](https://www.legalzoom.com/articles/how-to-register-a-foreign-llc-or-corporation-in-florida); [Northwest Registered Agent](https://www.northwestregisteredagent.com/foreign-florida-corporation.html); [Sunbiz CR2E007 (PDF)](https://files.floridados.gov/media/700430/cr2e007.pdf)
- The Florida profit-corporation **annual report costs $150** and is due by **May 1**. Filing after May 1 costs **$550** ($400 late fee). Sunbiz.org is the only approved filing site. — [Sunbiz fees](https://dos.fl.gov/sunbiz/forms/fees/); [Sunbiz annual report](https://dos.fl.gov/sunbiz/manage-business/efile/annual-report/)

### Inferences
- **Worked franchise-tax pitfall** (my calculation from Delaware's official rules): Atlas- and Clerky-style startups typically authorize about **10,000,000 shares** at a tiny par value such as $0.00001.
  - Authorized Shares method: $250 + 999 × $85 = **$85,165**. This is the alarming default bill many founders see.
  - APVC method, using illustrative figures of $50,000 gross assets and 9,000,000 issued shares: assumed par = $0.005556; APVC = 10M × $0.005556 ≈ $55,556; tax = $55,556 ÷ $1M × $400 ≈ $22, which rises to the **$400 minimum**.
  - Total due March 1 is about **$450**. To get it, file the annual report online, enter issued shares and gross assets so Delaware recalculates under APVC, and pay by March 1.
  - A C-corp must also prepare Form 1120 (federal corporate return), which supplies the gross-asset figure. **[CPA]**
- **LLC vs C-corp for this founder:** a Florida LLC is cheaper but would need converting before any VC/SAFE round. Since the stated plan is YC, Techstars and pre-seed VCs, forming the Delaware C-corp directly avoids conversion legal fees and tax complexity. A Florida C-corp is legally fine and saves about $500/yr (no Delaware fees, no foreign qualification), but it creates friction with investors and standard documents. Ask a lawyer about QSBS (IRC §1202, C-corps only), which is a further reason founders choose a C-corp early. **[lawyer/CPA]**
- **When to incorporate:** you can apply to YC unincorporated. Incorporate now, before applying, if any of these apply:
  - you are about to sign a pilot or LOI with a mall owner (contract with an entity and limit personal liability);
  - you are adding a cofounder (vesting and IP assignment are needed immediately);
  - you need an Apple Developer **organization** account (requires a legal entity and a D-U-N-S number; Section 6);
  - you are taking any money;
  - a credit program requires an entity.
- **Year-1 cost of the core setup** (Atlas route): $500 Atlas + about $105 Florida qualification ≈ **$605**. You can serve as your own Florida registered agent if you have a Florida street address.

### Gaps
- Exact 2026 Delaware certificate-of-incorporation filing fee for DIY formation (the fee PDF couldn't be extracted).
- Official Sunbiz confirmation of the $70 + $35 foreign-qualification fee (fetch blocked).
- Techstars' official position on incorporating before applying.
- No primary source confirms that "Clerky is joining Stripe."
- No source found on whether Delaware prorates first-year franchise tax for a company formed late in the year.

## 2. Founder equity: vesting, cliff, acceleration, stock purchase agreement, IP assignment (including pre-incorporation code), 83(b) election

### Takeaway
The standard is **4-year vesting with a 1-year cliff, monthly thereafter, plus double-trigger acceleration**. Founders buy restricted stock for a nominal price under a stock purchase agreement and assign their IP to the company, including code written before incorporation. Every founder must file an **83(b) within 30 days of the stock grant**. The IRS has accepted online filing on **Form 15620** since July 2025, and Stripe Atlas files it for free. A missed 83(b) is essentially unfixable: each vesting date becomes ordinary income at the then-current value.

### Cited Findings
- The customary founder schedule is **4 years with a 1-year cliff**, monthly or quarterly after the cliff. If service ends before the cliff, nothing has vested and the company can repurchase all the shares. — [Clerky Help](https://help.clerky.com/article/1736-what-are-customary-stock-vesting-terms-for-startup-founders); [Manatt](https://www.manatt.com/insights/newsletters/manatt-for-entrepreneurs/founders-stock-vesting-and-acceleration)
- **Double-trigger acceleration** speeds up vesting only when the company is sold **and** the founder is then terminated without cause or leaves for good reason. — [Manatt](https://www.manatt.com/insights/newsletters/manatt-for-entrepreneurs/founders-stock-vesting-and-acceleration); [Cooley GO – Founder's Stock](https://www.cooleygo.com/founder-basics-founders-stock); [Orrick (Apr 2026)](https://www.orrick.com/zh-TW/Insights/2026/04/Single-and-Double-Trigger-Vesting-Acceleration-What-founders-and-employees-should-know)
- Founder stock is often issued for a nominal cash payment (Cooley GO's default is $0.0001/share) and/or an **assignment of intellectual property**. Founders often get **retroactive vesting credit** for work done before incorporation. — [Cooley GO – Founder's Stock](https://www.cooleygo.com/founder-basics-founders-stock)
- Stripe Atlas includes founder equity issuance with chosen vesting and cliff, stock purchase agreements, IP assignment, and an 83(b) filing. — [Stripe Atlas](https://stripe.com/atlas)
- **83(b) online filing:** since July 2025, the IRS has accepted **Form 15620** online. You create an IRS online account, complete the form, and submit it electronically or download it to mail. The **30-day deadline is unchanged**. Download the confirmation and give a copy to the company. The online form asks you to confirm you haven't already mailed an election for the same stock. Mail, including practitioner-prepared forms, is still accepted. — [Morrison Foerster (Jul 2025)](https://www.mofo.com/resources/insights/250724-say-goodbye-to-paper-cuts-section-83-b); [Goodwin (Jul 2025)](https://goodwinlaw.com/en/insights/publications/2025/07/alerts-practices-erisa-online-filing-of-section-83b-elections); [Baker Donelson](https://www.bakerdonelson.com/irs-streamlines-83b-election-process-with-new-online-filing-option)
- Quirks of online filing: originally a maximum of **999,999 securities per submission** and only 2 decimal places for price. In **October 2025** the IRS raised this to 4 decimals and up to 99,999,999.99 securities. Sidley calls the 30-day deadline "rigid." Save the IRS confirmation page or PDF. — [Sidley (Aug 2025)](https://www.sidley.com/en/insights/newsupdates/2025/08/83b-goes-digital-two-quirks-founders-should-know-before-you-click-submit)
- IRS listing for Form 15620 (revision April 2025): marked as requiring an online account. — [IRS mobile-friendly forms](https://www.irs.gov/forms-pubs/mobile-friendly-forms?find=15620)
- **Without an 83(b)**, each vesting date counts as compensation equal to the fair market value of the shares that vest, taxed at ordinary income rates even if you sell nothing. Founders can owe tax on large amounts of "phantom income" over 4 years. One illustration: 1,000,000 shares vesting at $2.00 creates about **$740,000** of federal tax at 37%, versus about **$370** at grant with an election. — [Gust](https://gust.com/blog/missing-the-83b-deadline-can-spell-disaster-for-founders/); [Carta – 83(b) guide](https://carta.com/learn/equity/stock-options/taxes/83b-election/); [Rho – 83(b) guide (2026)](https://www.rho.co/blog/83b-election)
- **Remedies for a missed 83(b)** are limited. A vendor blog says the IRS won't accept late filings. Practitioners describe fact-specific workarounds, such as rescinding and re-issuing the stock or checking the actual issuance date in the grant agreement. — [Rho](https://www.rho.co/blog/83b-election); [FourScore Law](https://fourscorelaw.squarespace.com/resources/how-to-correct-a-missed-83b-filing); [The Tax Adviser](https://www.thetaxadviser.com/issues/2023/dec/missed-sec-83b-elections-partnership-and-llc-special-issues/)

### Inferences
- **For this founder:** if you've already written CV or app code, trained models, collected or labeled datasets, or registered a domain, list them in the founder's technology/IP assignment, or contribute them as part of the stock purchase. This lets investors confirm the company owns the core IP. Every later founder, employee and contractor should sign a confidential information and invention assignment agreement (CIIAA) or contractor IP assignment. Unassigned founder or contractor code is a common due-diligence problem. **[lawyer]**
- Calendar the 83(b) for the day of stock issuance, not day 30. If Atlas files it for you, still keep the IRS confirmation in the data room. Founders without an SSN or IRS online account may need to file by mail. **[CPA]**
- For a solo founder, vesting still matters. Investors usually expect it, and it protects the company if a cofounder joins and later leaves.

### Gaps
- No primary source found on whether the online 83(b) works for founders without an SSN or ITIN.
- I didn't retrieve Cooley GO's or Orrick's template wording for pre-incorporation IP assignment.

## 3. Cofounder equity splits and agreements; finding a technical cofounder; red flags; contractors vs cofounders; advisor equity

### Takeaway
Equal or near-equal splits are now the norm. In 2025, **44.6% of two-founder teams split equally**, the median split was **51/49**, and Carta found no difference in VC fundraising success between equal and unequal splits. For finding a CV/ML cofounder, the free YC Co-Founder Matching platform plus Orlando's UCF incubator and Starter Studio ecosystem are the low-cost channels. Antler is a structured but in-person (NYC/Austin) option. Advisors should get roughly **0.15–1%** under the Founder Institute's FAST agreement, vesting over time with a 3-month cliff.

### Cited Findings
- **Splits (Carta):**
  - 44.6% of two-founder teams split equally in 2025, the highest in a decade; a February 2026 analysis of 40,228 US startups gives 44%.
  - The median two-founder split is **51–49**, down from 57–43 in 2021.
  - 27% of 3-founder teams and 5% of 5-founder teams split equally in 2025.
  - In 2015, only 31.5% of two-founder teams split equally.
  - Carta's January 2025 analysis found **no meaningful difference in VC fundraising rates** between equal and unequal splits.
  - Sources: [Carta Founder Ownership Report 2026](https://carta.com/data/founder-ownership-2026-full-report/); [Carta – Two-founder teams](https://carta.com/data/two-founder-teams/); [Carta – 50/50 and fundraising](https://carta.com/data/linkedin-50-50-equity-split-vc-fundraising-performance/)
- **YC on team composition:** solo founders are accepted, but "you're more likely to succeed with a co-founder." "It's important for the founding team to have the skills to build their product themselves… For most businesses, that usually means you need a technical co-founder." — [YC FAQ](https://www.ycombinator.com/faq)
- **YC Co-Founder Matching** launched July 2021 and is free. Founders build profiles (location, skills, interests, what they want in a cofounder) and get suggested matches. YC also provides a template agreement for newly matched founders. Early stats: more than 16,000 profiles and 33,000 matches in the first months; these figures are old. — [YC blog – launch](https://www.ycombinator.com/blog/co-founder-matching/); [YC Co-Founder Matching](https://ycombinator.com/cofounder-matching); [YC – Does co-founder matching work?](https://www.ycombinator.com/blog/does-co-founder-matching-work)
- **Antler US:** an **8-week in-person** pre-investment residency, then a pitch to the Investment Committee. The 2023 terms were **$250K at $2.75M post-money (~9.09%)**. Third-party 2026 descriptions differ (one cites $250K for 9% plus a $150K uncapped MFN SAFE, with hubs in NYC and Austin). There's no fee to join. Antler closed its second US fund in January 2026. — [Antler – US terms](https://www.antler.co/blog/antler-reveals-revamped-us-investment-terms); [Antler US](https://www.antler.co/us); [Built In](https://builtin.com/articles/antler-new-investment-terms)
- **Orlando ecosystem:**
  - The **UCF Business Incubation Program** has helped more than 300 startups since 1999. It's a partnership of UCF, the City of Orlando, Orange County, Seminole County, Winter Springs, and the Florida High Tech Corridor Council. In August 2026 it was reported as the highest-ranked traditional incubator on TIME's 20 Best Incubators and Accelerators in America 2026. — [UCF Incubator](https://incubator.ucf.edu/?p=27928); [UCF News](https://www.ucf.edu/news/what-is-ucfs-incubation-program)
  - **Starter Studio** is a 501(c)(3) nonprofit accelerator in downtown Orlando (at CANVS) running 90-day programs. It was founded by Gregg Pollack (Envy Labs/Code School) and is the first **UCF I-Corps** community affiliate. — [City of Orlando – Starter Studio](https://orlando.gov/Our-Government/Departments-Offices/Economic-Development/Business-Development/View-Our-Economic-Development-Partners/Starter-Studio); [UCF I-Corps](https://icorps.cie.ucf.edu/starter-studio-becomes-first-ucf-i-corps-community-affiliate/)
  - **Tech Hub Orlando** combines the UCF Business Incubation Program, Innovate Orlando and OMG Labs. — [UCF Incubator](https://incubator.ucf.edu/?p=12315)
- **Advisor equity (FAST):**
  - Founder Institute grid, standard advisor (monthly meetings): **0.25%** at idea stage, 0.20% at startup stage, 0.15% at growth stage.
  - Expert advisor (contacts and projects): **1.00% / 0.80% / 0.60%**.
  - 3-month cliff, so an unproductive advisor relationship can end without any equity granted.
  - FAST isn't meant for project consulting or work-for-hire.
  - Version 3 (updated July 2026) simplifies the commitment levels across pre-seed, seed and Series A; I didn't retrieve its new percentages.
  - Sources: [Founder Institute FAST](https://fi.co/fast); [FI – FAST explainer](https://fi.co/insight/the-founder-institute-s-standard-advisor-agreement-for-startups-fast)
- Third-party advisor ranges: 0.25–1.0% for a standard advisor (2–4 hrs/month) and 1–2% for a strategic advisor (4–8+ hrs/month) before funding. — [Promise Legal template](https://promise.legal/templates/advisor-agreement)

### Inferences
- **Practical split approach:** if a technical CV cofounder joins full-time near the start, a near-equal split with identical 4-year/1-year vesting is market-standard and avoids resentment. Vesting, not a smaller split, protects you if they leave. Put the founder agreement in writing (roles, decision-making, IP assignment, time commitment, departure terms) before writing more code together. YC's matching template is a free starting point. **[lawyer]**
- **Cofounder red flags** (general practice, not sourced here): unwilling to vest or sign an IP assignment; wants salary or cash instead of equity while unpaid; part-time with no date to go full-time (YC requires full-time); no shipped CV or ML work you can check (GitHub, papers, deployed models); disagreements over values or roles in the first weeks. Try a 2–6-week paid or unpaid trial project before formalizing.
- **Contractors vs cofounders:** use contractors (paid cash or small vested equity, with a written IP assignment) for bounded work like mobile UI or labeling. Don't give a contractor cofounder-level equity. Investors and YC expect the core CV capability to be in-house with a founder.
- For local recruiting, use the UCF ecosystem: UCF has strong CS/optics/ECE programs, and the I-Corps link to Starter Studio connects to UCF researchers and students.

### Gaps
- I couldn't verify a current calendar for Orlando tech meetups (e.g., Orlando Devs, Orlando Tech Association) or any Orlando cofounder-matching events.
- Antler's current (2026) US terms conflict across sources.
- FAST v3 (July 2026) percentages weren't retrieved.

## 4. What accelerators expect from the team for a computer-vision + mobile app startup, and how investors view a founder building with AI coding tools

### Takeaway
YC's explicit test is whether the founders can build the product themselves. For a CV parking product, that means at least one founder who personally owns the computer-vision and edge pipeline. The minimum credible team is **2 founders**, a CEO who sells to mall owners and property managers plus a technical CV/ML founder, with mobile and frontend work that can be AI-assisted or contracted. Building with AI coding tools is now normal. About a quarter of YC's W25 batch had 95% AI-generated code, but YC stressed those founders were highly technical, so AI tools don't replace a technical cofounder in investors' eyes.

### Cited Findings
- YC: "It's important for the founding team to have the skills to build their product themselves… For most businesses, that usually means you need a technical co-founder." Founders must commit full-time. — [YC FAQ](https://www.ycombinator.com/faq)
- YC managing partner Jared Friedman said about **25% of the W25 batch had codebases that were ~95% AI-generated**, excluding boilerplate. He added: "It's not like we funded a bunch of non-technical founders." — [TechCrunch (Mar 6, 2025)](https://techcrunch.com/2025/03/06/a-quarter-of-startups-in-ycs-current-cohort-have-codebases-that-are-almost-entirely-ai-generated)
- YC CEO Garry Tan warned that AI-generated code may struggle at scale and that developers still need classical coding skills to sustain products. — [TechCrunch (Mar 2025)](https://techcrunch.com/2025/03/06/a-quarter-of-startups-in-ycs-current-cohort-have-codebases-that-are-almost-entirely-ai-generated)
- Critics note AI-generated code can introduce security flaws and outages, and question whether MVPs built this way can become production software. — [LeadDev](https://leaddev.com/?p=24601); [Harness](https://www.harness.io/press-and-news/95-ai-written-code-unpacking-the-y-combinator-ceos-developer-jobs-bombshell)

### Inferences
- **Suggested minimum viable team for this startup:**
  1. **CEO / sales / ops** (the current founder?): signs pilots with outlet-mall owners and property managers, handles customer discovery, fundraising and partnerships.
  2. **Technical cofounder (CV/ML + edge):** owns detection accuracy (occlusion, lighting, weather), camera and edge hardware, and the data pipeline and backend.
  3. Optional third role or contractor: **mobile/frontend** (consumer app, owner dashboard). Highly AI-assistable.
  - 2 founders is the target; 3 is a nice-to-have.
- **Pitch framing if the founder uses AI coding tools:** present it as speed and capital efficiency ("we shipped X in Y weeks for $Z") while showing someone on the team understands and can maintain the CV system: accuracy metrics, failure modes, a deployed pilot. A non-technical solo founder whose demo is entirely AI-built will likely face the "can you build it yourselves?" objection at YC.

### Gaps
- No 2026 survey data found on how pre-seed VCs specifically weigh "AI-built" MVPs from non-technical founders. The evidence is anecdotal and from YC.

## 5. Fundraising instruments: YC post-money SAFE (cap, discount, MFN), dilution worked example, typical 2025–2026 pre-seed caps, cap table tools

### Takeaway
Pre-seed is almost entirely **post-money SAFEs with a valuation cap**: 93% of pre-seed rounds were SAFEs in Q2 2026, and 94% of post-money SAFEs had a cap in H1 2026. On a post-money SAFE, ownership sold = **investment ÷ post-money cap**, and every SAFE stacks on the founders. National median caps are about **$7–7.5M for raises under $250K** and about **$10M for $250K–$1M raises** (2025 tier data; caps rose further in 2026). A Florida pre-revenue CV startup should benchmark at or below these medians. **Carta Launch** (free under 25 stakeholders and under $1M raised) handles the cap table, though its status is disputed.

### Cited Findings
- **YC SAFE forms (US):**
  - Valuation Cap, no Discount: "The default instrument investors expect."
  - Discount, no Cap.
  - Uncapped MFN: no separate form; use the Discount form with a 100% discount rate.
  - Optional pro rata side letter.
  - Post-money SAFEs have been YC's standard since 2018. "On a post-money valuation cap SAFE, the ownership sold equals the investment divided by the valuation cap." The cap is "post" all SAFE money and the existing options/pool, but **not** any new or increased pool adopted in the priced round.
  - YC's examples: selling 15% for $1M implies a ~$6.7M post-money cap; $500K at a $5.5M cap (~9%) plus $500K at $8.3M (~6%) ≈ 15%.
  - Source: [YC Documents](https://www.ycombinator.com/documents)
- **YC standard deal:** $500K in total, made up of **$125K on a post-money SAFE for 7%** and **$375K on an uncapped MFN SAFE**, which converts on the best terms (lowest cap or discount) of SAFEs issued from about batch start until the priced round. Example: at a $15M post-money cap, the $375K MFN = 2.5%. Not tied to milestones; no fees. — [YC Deal](https://www.ycombinator.com/deal)
- **Caps (Carta):**
  - April 2025 medians: **$7M** for raises under $250K, **$10M** for $250K–$499K, **$10M** for $500K–$999K. — [Carta – Pre-seed SAFE benchmarks](https://carta.com/data/linkedin-preseed-safe-valuation-benchmarks-q4/); [Carta – SAFE benchmarks 2025](https://carta.com/data/linkedin-safe-benchmarks-2025-valuation-caps/)
  - Q2 2025: **$7.5M** for rounds under $250K, up from $6.5M. — [Carta State of Pre-Seed Q2 2025](https://carta.com/data/state-of-pre-seed-q2-2025/)
  - Early 2026: about **$10M post-money** for a $1M raise, with heavy clustering at $10–11M. Carta defines pre-seed as post-money SAFEs under $2M before any priced round. — [Carta – Cap by round size](https://carta.com/data/linkedin-preseed-safe-valuation-cap-by-round-size/); [Carta – Pre-seed definitions](https://carta.com/data/linkedin-pre-seed-definitions-quantitative-approach/)
  - Q2 2026: 93% of pre-seed rounds were SAFEs; 94% of post-money SAFEs had a cap in H1 2026; median cap for SAFEs above $2.5M was **$35M** (+40% YoY). — [Carta – SAFE caps Q2 2026](https://carta.com/data/safe-valuation-caps-q2-2026/)
  - Q3 2026: the median post-money SAFE cap rose year over year in every round-size tier. Rounds of $2.5M+ had a median of **$40M**, up from $30M. — [Carta State of Pre-Seed Q3 2026](https://carta.com/data/state-of-pre-seed-q3-2026-full-report/)
  - Carta's own data says pre-revenue pre-seed startups are "not raising at wild valuations." — [Carta](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/)
- **Carta Launch:** free for startups with **under 25 stakeholders and under $1M raised**. Sign-up needs an email and the certificate of incorporation. Carta's terms say you must sign up through a law-firm partner, which conflicts with its page saying you can self-sign-up. A third-party guide checked in October 2026 says the Launch program is "gone" but a free early-stage plan remains. This is unverified. — [Carta Launch](https://carta.com/equity-management/launch/); [guptadeepak.com](https://guptadeepak.com/startup-offers/programs/carta-launch)

### Inferences
- **Worked SAFE dilution example** (my illustration, simplified; ignores rounding and the precise SAFE "Company Capitalization" definition):
  - **Start:** founders hold 9,000,000 shares and there's a 1,000,000-share option pool, so 10,000,000 fully diluted.
  - **Pre-seed:** raise $500K at a $5M post-money cap (10%) plus $250K at a $6.25M post-money cap (4%). SAFE holders are promised **14%** at conversion. Founders' share drops from 90% to about 77.4%, and the pool from 10% to 8.6%.
  - **SAFE conversion at seed:** SAFE shares = 14/86 × 10,000,000 ≈ 1,627,907. Total ≈ 11,627,907.
  - **Seed:** investors buy 20% post-money, i.e. new shares = 11,627,907 × 0.25 ≈ 2,906,977. Total ≈ 14,534,884.
  - **Result:** founders ≈ **61.9%**, pre-seed SAFEs ≈ 11.2%, pool ≈ 6.9%, seed ≈ 20%.
  - If the seed lead requires a larger option pool (e.g., 10% post-money, created before the round), founders absorb that too, landing around the mid-to-high 50s%.
  - **Lesson:** every post-money SAFE dilutes only the existing holders (mainly founders). Keep a running "pro-forma ownership" sheet and avoid stacking many small SAFEs at low caps.
- **YC plus other SAFEs:** YC's 7% plus the MFN means each SAFE you sign after joining YC sets YC's MFN conversion price. A low-cap angel SAFE during the batch reprices YC's $375K.
- **Discounts:** discount-only or cap-plus-discount SAFEs are uncommon at pre-seed (the cap is the default). Accepting an uncapped MFN from friends and family is cheap now but takes the best later terms.
- **Free cap table tools:** Carta Launch if it's still available; otherwise a spreadsheet plus the formation platform's records (Atlas, Clerky). Keep signed SAFEs, board consents and 83(b) confirmations together.

### Gaps
- 2026 tier medians for raises under $250K and $250K–$1M weren't retrievable (Carta pages blocked to direct fetch).
- No Florida or Southeast-specific cap data found.
- Carta Launch's status as of November 2026 is unconfirmed.

## 6. Banking and basics: EIN, bank account, bookkeeping, cloud credits, NVIDIA Inception, Apple Developer (organization, D-U-N-S)

### Takeaway
Get the **EIN free from the IRS** (issued instantly online; never pay a third party) or through Atlas. Open a **$0-fee Mercury or Relay** account. Stack credits: **AWS Activate Founders ($1,000)**, **Google for Startups Cloud "Start" ($2,000)**, Microsoft for Startups (amounts unclear after its 2026 restructuring), **NVIDIA Inception** (free; credits depend on profile and NVIDIA usage), and Atlas partner perks. For the iOS app, enroll in the **Apple Developer Program as an organization ($99/yr)**. That requires a legal entity (not a DBA), a **free D-U-N-S number** (allow up to 5 business days plus 2 for Apple; third parties report up to 30), a working website on the company domain, and a domain email.

### Cited Findings
- **EIN:** "get an EIN directly from the IRS in minutes for free… You never have to pay a fee for an EIN." Beware of sites that charge. Apply online in one session (15-minute inactivity timeout); the responsible party needs an SSN or ITIN; form the corporation with the state first; one EIN per responsible party per day; issued immediately online. Hours (ET): Mon–Fri 6am–1am, Sat 6am–9pm, Sun 6pm–midnight. — [IRS – Get an EIN](https://www.irs.gov/businesses/small-businesses-self-employed/get-an-employer-identification-number)
- **Banks:**
  - Mercury: $0 monthly fee (NerdWallet lists "$300" as a qualification figure). Relay: $0 monthly, no minimum opening deposit, no overdraft fees, free ACH.
  - Mercury banks through Choice Financial Group and Column N.A.; Relay through Thread Bank.
  - Sweep FDIC coverage is up to $5M at Mercury and up to $3M at Relay (per Rho, a competitor).
  - Mercury Pro's dedicated relationship manager costs $299/month (May 2026 pricing).
  - NerdWallet: Mercury is "best for seed-stage startups."
  - Sources: [Relay vs Mercury (Relay)](https://relayfi.com/blog/relay-vs-mercury/); [Mercury compare page](https://mercury.com/compare/relay-vs-mercury-business-banking); [NerdWallet – Best banks for startups](https://www.nerdwallet.com/business/banking/best/banks-for-startups); [Rho – Mercury vs Relay (2026)](https://www.rho.co/blog/mercury-vs-relay)
- **AWS Activate:** Founders tier is **$1,000** for self-funded startups, and some may qualify for up to $5,000 over time. The Portfolio tier (via an accelerator or VC provider) is "up to $100,000" on AWS's page, while a 2026 AWS article says up to $200,000. Eligibility: pre-Series B, website or profile, founded in the last 10 years, AWS account on a paid-tier plan. — [AWS Activate credits](https://aws.amazon.com/startups/credits); [AWS – Everything about Activate credits](https://aws.amazon.com/aws-startups/learn/everything-you-need-to-know-about-aws-activate-credits/); [AWS Builder Center](https://builder.aws.com/content/3JOxPQzn2fITkrTWsBYDV4jCeZE/aws-activate-credits-a-practical-guide-for-startups-building-on-aws)
- **Google for Startups Cloud Program:** the "Start" tier for pre-funded startups gives **$2,000** in credits. It targets startups founded within the past 2 years, with a working MVP and plans to raise VC; credits are valid one year. The Scale tier offers up to $200,000 ($350,000 for AI startups). Credits can't be used on third-party Marketplace services. — [Google – Pre-seed/Start](https://cloud.google.com/startup/pre-seed); [Google – Benefits](https://cloud.google.com/startup/benefits)
- **Microsoft for Startups:** the "Founders Hub" name is retired and everything is now "Microsoft for Startups." Startups that joined on or after May 29, 2026 activate through the Azure portal. TechRadar reported Microsoft "pulled" a generous Azure boost and moved to a two-track system that includes an investor-referral route. — [Microsoft Learn – Changes](https://learn.microsoft.com/en-us/startups/changes-microsoft-for-startups); [Microsoft Learn – Azure benefits](https://learn.microsoft.com/en-gb/microsoft-for-startups/benefits/azure); [TechRadar](https://www.techradar.com/pro/microsoft-pulls-program-that-gave-generous-azure-boost-to-ai-startups)
- **NVIDIA Inception:** no fees, deadlines or cohorts; open at any funding stage. Cloud-credit requests depend on NVIDIA technology adoption, intended use and how complete the profile is. Free DLI self-paced courses and workshop discounts. Excluded: consultancies, crypto companies, cloud providers, resellers and public companies. Third-party listings cite access to AWS Activate packages of $25K–$100K and up to $350K in Google Cloud credits (unverified). Forum threads from Oct–Nov 2026 report members unable to access credits in the portal (anecdotal). — [NVIDIA Startups](https://www.nvidia.com/startups); [NVIDIA Inception FAQ](https://www.nvidia.com/en-eu/startups/faq); [Glasswing – Inception VCA benefits (PDF)](https://glasswing.vc/wp-content/uploads/2025/07/NVIDIA-Inception-VCA-Benefits.pdf); [NVIDIA forums](https://forums.developer.nvidia.com/tag/inception/592)
- **Stripe Atlas perks:** $2.5K Stripe credits, more than $200K in partner offers (AWS, Google, OpenRouter), and $500 for opening Stripe Treasury within 7 days. — [Stripe Atlas](https://stripe.com/atlas)
- **Apple Developer Program (organization):**
  - USD **$99/membership year**.
  - The organization must be a **legal entity**; Apple doesn't accept DBAs, fictitious or trade names, or branches. Sole proprietors enroll as individuals.
  - A **D-U-N-S number** is required (except for government entities).
  - The enroller needs legal authority to bind the organization.
  - You need a **public, functional website on the org's domain** (social pages and parked domains are rejected) and a work email on that domain.
  - The org name appears as the App Store seller.
  - Fee waivers exist only for nonprofits, educational institutions and government.
  - Source: [Apple – Enroll](https://developer.apple.com/programs/enroll/)
- **D-U-N-S:** free through Apple's lookup tool. Allow **up to 5 business days** for D&B to issue the number, then **up to 2 business days** for Apple to receive it. Expediting doesn't shorten Apple's wait. D&B's own site says normal processing can take up to 30 business days. — [Apple – D-U-N-S](https://developer.apple.com/support/D-U-N-S/); [Dun & Bradstreet](https://www.dnb.com/en-us/smb/duns/get-a-duns.html)

### Inferences
- **Sequence:** incorporate → EIN → bank account → domain and website plus domain email → D-U-N-S (via Apple's tool) → Apple org enrollment → cloud credits (AWS Founders, Google Start, NVIDIA Inception, Microsoft). Credit programs and Apple both check for a real website and domain, so build a simple landing page early.
- Since this is CV inference, apply to **NVIDIA Inception** and **Google Start ($2K)** / **AWS Founders ($1K)** early. Larger tiers ($100K+) usually need an accelerator or VC "provider" code, which YC, Techstars and some angel networks provide.
- **Bookkeeping:** from day 1, use a dedicated business account and card with no commingling. Simple free or low-cost bookkeeping (a spreadsheet or the bank's exports) is enough at pre-seed. You still need Form 1120 each year, which also feeds the Delaware APVC calculation, plus the Delaware and Florida annual reports. **[CPA]**

### Gaps
- Google Play Console developer fee and Android organization-verification requirements weren't researched.
- Microsoft for Startups' 2026 credit amounts weren't verified.
- The Portfolio-tier conflict on AWS's site ($100K vs $200K) is unresolved.

## 7. Protecting the idea: provisional patent, trademark, domain, NDAs

### Takeaway
At pre-seed, protection is mostly about **clean IP ownership** (assignments) and moving fast, not patents. A **DIY provisional patent** is cheap in filing fees (**$65 micro / $130 small entity**), secures a priority date and "patent pending" for **12 months**, and is worth filing **before public demos or pitches** if there's a genuinely novel technical method. A USPTO trademark costs **$350/class** (plus surcharges if you don't use the ID Manual). Professional investors almost never sign NDAs, and asking signals inexperience.

### Cited Findings
- **USPTO fees** (effective Jan 19, 2025; page last revised Nov 1, 2026):
  - Provisional application (37 CFR 1.16(d)): **$325 undiscounted / $130 small / $65 micro**.
  - Utility nonprovisional basic filing + search + examination: **$2,000 / $800 / $400**. Paper filings add $400/$200.
  - Source: [USPTO Fee Schedule](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule)
- **Trademark** (electronic only; no small-entity discount):
  - Base application **$350/class**.
  - "Insufficient information" surcharge **$100/class**.
  - Free-form text instead of the ID Manual: **+$200/class**.
  - +$200 per additional 1,000 characters.
  - Paper trademark filings are no longer accepted.
  - Source: [USPTO Fee Schedule](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule)
- **Provisional patents:** a provisional establishes a filing date and gives "patent pending" status for up to 12 months. It lapses after a year unless converted to a nonprovisional application. Advice is to file before any public disclosure, public use, offer to sell, or investor meeting. — [Revision Legal](https://revisionlegal.com/corporate/revision-legal/protect-startup-intellectual-property-before-investor-pitch/); [Day Pitney](https://www.daypitney.com/article/print/4737); [PatentPC](https://patentpc.com/blog/how-to-protect-your-company-when-investors-refuse-to-sign-ndas)
- **NDAs:** Cooley says professional investors nearly always refuse to sign NDAs. A vendor blog claims fewer than 5% of seed VCs will sign one before seeing a deck, and that pushing "signals inexperience" (no primary data). Fortune advises getting an NDA before disclosing details of a potential patent, so sources partly disagree. Best practice is to share the business case and hold back technical internals. — [Cooley GO](https://www.cooleygo.com/should-you-require-a-signed-nda-from-a-potential-investor/); [Peony (2026)](https://peony.ink/blog/startup-nda-guide); [Fortune](https://fortune.com/2012/06/21/when-is-a-startup-non-disclosure-really-required/)

### Inferences
- **Is a provisional worth it for this startup?** It's optional. Patents on software or CV methods face subject-matter-eligibility hurdles (Alice/§101; ask a patent attorney), and competitors in parking-occupancy CV already exist. Investors at pre-seed weigh traction (pilots, LOIs) far more. If you file:
  - Do it DIY at the micro or small entity fee **before** public demos, accelerator Demo Days, or detailed pitches.
  - Describe the specific technical method thoroughly (camera placement and calibration, occlusion handling, edge inference pipeline, spot-mapping algorithm), because a vague provisional gives weak priority.
  - Budget $65–$130 in fees. Attorney-drafted provisionals cost far more (not researched here). **[patent attorney]**
- **Trademark:** run a free USPTO trademark search (and a state Sunbiz name search) before settling on a brand. Defer the $350/class filing until the name is final and there's budget. Register the matching domain now; a working site on it is needed for Apple and cloud programs.
- **NDAs:** use NDAs with **customers and pilot partners** (mall data, site plans, camera access), not investors. (Common Paper, whose free LOI template is cited in Section 8, also publishes standard B2B agreements; verify an NDA form there.)

### Gaps
- Micro-entity eligibility thresholds (gross income limit, prior-application limit) for 2025–2026 weren't verified this pass.
- Typical 2026 attorney fees for provisionals and trademarks weren't researched.
- Domain registration prices weren't researched.

## 8. Documents to have ready before applying or pitching (one-pager, deck, demo video, data room, pilot LOIs, customer interview notes)

### Takeaway
For a B2B2C parking product, the strongest pre-seed evidence is **signed pilot LOIs or paid pilots with mall owners or property managers**, ideally with pricing, success criteria, and a path to a paid contract. Alongside them: a short deck, a one-pager, a 1–2-minute product demo video (real camera footage → live availability in the app), customer interview notes, and a lightweight data room with formation docs, cap table, IP assignments and 83(b)s.

### Cited Findings
- **Pilot and LOI contents:**
  - Usually **non-binding**, but say so explicitly, with binding exceptions for confidentiality and expenses (each party pays its own costs).
  - Define pilot **duration, milestones, deliverables, data access, checkpoints, and acceptance (success) criteria** to avoid endless pilots.
  - Get written commitment to **what happens after a successful pilot**, including **pricing and trigger conditions** ("without exact pricing and trigger conditions, it isn't really a letter of intent").
  - Ask for customer "skin in the game": senior staff time for weekly check-ins or data reviews, and budget holders involved.
  - Keep IP developed during the pilot with the startup, and disclaim liability for bugs and interruptions given the low pilot fee.
  - Keep it short so it doesn't read like a definitive agreement.
  - Get permission to name the customer in investor materials.
  - Common Paper offers a free B2B LOI template (CC BY 4.0).
  - Sources: [Common Paper – LOI](https://commonpaper.com/standards/letter-of-intent); [Alchemist – Pilots, POCs and LOIs](https://www.alchemistaccelerator.com/blog/using-pilots-pocs-and-lois); [Traction Thinking](https://tractionthinking.substack.com/p/your-loi-isnt-worth-the-pdf-its-written); [Silicon Flatirons LOI template (PDF)](https://siliconflatirons.org/wp-content/uploads/2018/10/Letter-of-Intent.pdf)
- Alchemist advises including LOIs in the pitch deck. — [Alchemist help center](https://intercom.help/alchemistacc/en/articles/8511513-should-we-include-letters-of-intent-in-our-pitch-deck)

### Inferences
- **Pilot LOI checklist for a mall owner or property manager:**
  - parties (the company entity, so incorporate first);
  - site(s) and number of spaces or zones;
  - camera, power and network access the landlord provides;
  - pilot length (e.g., 60–90 days);
  - success metrics (e.g., ≥95% spot-level accuracy, app adoption, dwell time, reduced circling);
  - data ownership and privacy (no retained faces or plates unless agreed);
  - pilot fee (even a nominal fee is a strong signal) or free;
  - post-pilot price per site, per month or per space, with a conversion trigger;
  - named decision-maker or budget-holder signature;
  - permission to use the logo and name in fundraising;
  - non-binding clause with binding confidentiality.
  - **[lawyer review recommended; legal fees may exceed budget, so start from the Common Paper template]**
- **Lightweight data room** (Google Drive or Notion folder):
  - certificate of incorporation, bylaws, board consents;
  - founder stock purchase agreements, IP/tech assignments, CIIAAs, **83(b) confirmations**;
  - cap table and any SAFEs;
  - EIN letter, Florida foreign qualification;
  - pilot LOIs or contracts, customer interview log (date, role, pain, willingness to pay);
  - product demo video, deck, one-pager;
  - basic financial model and use of funds.
- **Customer interview notes:** keep a structured log (20–30+ interviews with mall GMs, property managers and parking operators) with quotes and willingness-to-pay data. Accelerators value evidence of talking to users. The accelerator-criteria notes cover application-specific requirements such as YC's founder video.

### Gaps
- Pilot-pricing benchmarks for parking-occupancy CV systems weren't researched in this file (likely covered in market notes).
- YC and Techstars application artifacts (founder video length, demo requirements) are covered in the separate accelerator-criteria notes.

## 9. Florida-specific: sales tax on SaaS; Florida startup programs that may require Florida incorporation or location

### Takeaway
Pure SaaS subscriptions are **generally not subject to Florida sales tax** (DOR TAA 16A-014). However, two parts of this business could be taxable and need a CPA review: **hardware** (cameras or edge devices sold or leased to malls) and **"information services"** (compiled data or reports sold to more than one customer, Rule 12A-1.062). Florida programs I found key on **location in Florida or the region and university partnerships** (e.g., the Florida High Tech Corridor Matching Grants with UCF/USF, up to $150K matched), not on Florida incorporation. A Delaware corp registered in Florida should generally qualify, but confirm with each program.

### Cited Findings
- **Florida DOR TAA 16A-014:** the subscriptions and cloud services at issue were **not** subject to Florida sales and use tax. — [FL DOR TAA 16A-014 (PDF)](https://floridarevenue.com/TaxLaw/Documents/16A-014.pdf)
- **Rule 12A-1.032 (Computer Software):** canned software on physical media is taxable; customized software is treated as a non-taxable service. The rule was amended in 2021. — [Rule 12A-1.032 (flrules)](https://flrules.org/gateway/RuleNo.asp?id=12A-1.032); [Cornell LII](https://www.law.cornell.edu/regulations/florida/Fla-Admin-Code-Ann-R-12A-1-032)
- **Rule 12A-1.062 (Information Services):** charges for information services such as reports of compiled information "not produced for and provided exclusively to a single customer" are taxable. TAA 09A-049 links information-service dealers to taxable tangible property. — [Cornell LII – 12A-1.062](https://www.law.cornell.edu/regulations/florida/Fla-Admin-Code-Ann-R-12A-1-062); [FL DOR TAA 09A-049 (PDF)](https://floridarevenue.com/TaxLaw/Documents/09A-049.pdf)
- Non-taxable SaaS receipts generally don't count toward Florida's remote-seller economic-nexus threshold. This comes from a vendor blog. — [Kintsugi – Florida SaaS sales tax (2026)](https://trykintsugi.com/blog/florida-saas-sales-tax); [FloridaSalesTax.com (Jul 2026)](https://www.floridasalestax.com/florida-tax-law-blog/2026/july/is-software-as-a-service-saas-taxable-in-florida/)
- **Florida High Tech Corridor Matching Grants Research Program (MGRP):** for small-to-mid-sized companies **located in the 23-county Corridor region** (Orlando included) that partner with **UCF or USF** researchers, with student participation. Up to **$150,000** in matching funds, never more than the company's cash investment. SBIR/STTR awardees partnering with UCF or USF may also qualify. I found no confirmed 2026 deadlines. — [USF – Florida High Tech Corridor MGRP](https://www.usf.edu/research-innovation/innovation-enterprise/florida-high-tech-corridor/matching-grant-research-program.aspx); [MGRP guidelines (PDF)](https://usf.edu/research-innovation/innovation-enterprise/usf-connect/documents/mgrp-guidelines.pdf)
- The Corridor published an FL FAST SBIR/STTR reauthorization guide in April 2026. — [Florida High Tech Corridor (DOCX)](https://floridahightech.com/wp-content/uploads/2026/04/FL-FAST-SBIR-Reauth-Full-Guide-Final.docx)

### Inferences
- **Structure pricing to reduce sales-tax exposure** (confirm with a Florida CPA):
  - Sell the dashboard and app as a SaaS subscription.
  - Handle hardware separately: Florida generally taxes tangible goods. If the startup supplies cameras or edge boxes, decide whether to sell them (collect tax), lease them, or have the property owner buy them directly.
  - Avoid framing deliverables as generic "parking data reports" sold to multiple customers, which could fall under information services.
- **The consumer app is B2B2C:** if it's free to drivers, there's no consumer sales-tax issue. Any paid consumer features through the App Store are handled by Apple as marketplace facilitator. This is unverified here.
- **Florida incorporation isn't needed** for the Corridor MGRP, which keys on location and a university partnership. The MGRP requires cash matching, so it fits better after a pre-seed raise. The UCF ecosystem (incubator, I-Corps, Starter Studio) is the gateway.

### Gaps
- I didn't verify Florida's state sales-tax rate or the Orange County discretionary surtax for 2026.
- I found no Florida state startup grant or fund that explicitly requires **Florida incorporation**. This is a search gap; I can't confirm none exist.
- Florida Opportunity Fund and Florida Venture Forum eligibility weren't researched.

## 10. Putting it together: sequenced checklist, timeline and budget for a ~$1,000–$2,000 founder

### Takeaway
The core "fundable company" setup fits in about **$700 cash in year 1**: Stripe Atlas $500 + Florida qualification about $105 + Apple $99. That leaves $300–$1,300 for a domain and website, an optional DIY provisional patent ($65–$130), and limited legal review of the pilot LOI or founder agreement. Recurring costs from year 2 are about **$800/yr**. The critical-path deadlines are the **83(b) (30 days from grant)**, the **Delaware report and franchise tax (March 1, APVC method)** and the **Florida annual report (May 1)**.

### Cited Findings
- Stripe Atlas: $500 (year 1, including Delaware fee and registered agent), then $100/yr registered agent; 83(b) filing included. — [Stripe Atlas](https://stripe.com/atlas)
- Delaware: March 1 deadline; $50 report fee plus a $400 minimum under APVC; $200 late penalty plus 1.5%/month interest. — [Delaware – Franchise Tax](https://corp.delaware.gov/frtax/)
- Florida: foreign qualification about $105 (secondary sources); annual report $150 by May 1 ($550 if late). — [LegalZoom](https://www.legalzoom.com/articles/how-to-register-a-foreign-llc-or-corporation-in-florida); [Sunbiz fees](https://dos.fl.gov/sunbiz/forms/fees/)
- Apple Developer organization account: $99/yr; D-U-N-S is free (up to 5 + 2 business days). — [Apple – Enroll](https://developer.apple.com/programs/enroll/); [Apple – D-U-N-S](https://developer.apple.com/support/D-U-N-S/)
- EIN: free and instant online. — [IRS](https://www.irs.gov/businesses/small-businesses-self-employed/get-an-employer-identification-number)
- Provisional patent: $65 micro / $130 small; trademark $350/class. — [USPTO](https://www.uspto.gov/learning-and-resources/fees-and-payment/uspto-fee-schedule)

### Inferences
**Suggested sequence (my synthesis):**

**Week 0–1:**
- Settle the cofounder conversation and equity split. Agree on vesting (4 years / 1-year cliff / double trigger) and roles in writing.
- Pick a name: check the USPTO trademark search, a Sunbiz name search and domain availability. Buy the domain.

**Week 1:**
- Incorporate a Delaware C-corp through Stripe Atlas ($500): 1 business day, with founder stock, IP assignment and 83(b) filed.
- Each founder confirms their 83(b) within 30 days and saves the IRS confirmation.
- EIN arrives in 1–2 business days (with a US SSN, address and phone).

**Week 1–2:**
- Open a Mercury or Relay account ($0).
- File Florida foreign qualification on Sunbiz (~$105).
- Launch a simple website and domain email.
- Request a D-U-N-S number through Apple's tool (≤5 + 2 business days), then enroll in Apple Developer as an organization ($99).

**Week 2–3:**
- Apply for AWS Activate Founders ($1K), Google for Startups Start ($2K), NVIDIA Inception and Microsoft for Startups.
- Set up a cap table on Carta Launch (if available) or a spreadsheet.

**Weeks 2–8:**
- Run customer interviews, then secure 1–3 pilot LOIs with mall or property owners. Use the Common Paper template, with pricing and conversion triggers.
- Film a demo video and build the one-pager, deck and data room.
- Optionally file a DIY provisional patent ($65/$130) before public demos.

**Then:**
- Apply to YC (no incorporation required, but having it done de-risks pilots and cofounder IP), Techstars, and local programs such as Starter Studio and UCF.
- Pitch pre-seed investors on a post-money SAFE, benchmarking caps against Carta medians.

**Recurring calendar:**
- **March 1:** Delaware annual report + franchise tax. File with issued shares and gross assets so APVC applies (~$450).
- **May 1:** Florida annual report ($150).
- Registered agent renewal (~$100–125) on its anniversary.
- Apple renewal ($99).
- Form 1120 federal return. **[CPA]**

**Year-1 budget (cash):**

| Item | Cost |
|---|---|
| Atlas | $500 |
| Florida qualification | ~$105 |
| Apple | $99 |
| Domain/website | ~$20–$200 (unverified) |
| Optional provisional patent | $65–$130 |
| Optional trademark | $350 |
| **Core total** | **≈ $725–$900** |
| With trademark and provisional | **≈ $1,200–$1,400** |

- Remaining budget (~$600–$1,000) is best spent on a limited-scope lawyer review of the founder or cofounder agreement and the pilot LOI.

### Gaps
- Domain, website and lawyer flat-fee prices weren't researched.
- Exact 2026 Delaware DIY filing fee wasn't researched.
- Sunbiz official fee confirmation is still needed.
