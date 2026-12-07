# Salmon — notes and sources for the deck

How I thought about each question, what is fact and what is estimate, a one-minute pitch, and sources with a reliability grade. Scale: A — primary source (regulator, company report, Salmon data); B — major study or media citing a source; C — industry review without a primary source; D — indirect estimate. All links to primary sources are at the end, in the section “Sources with links”.

**There is one set of economics across the deck:** Salmon revenue of 1.9% on card spend. 1.9% is my estimate of Salmon's revenue on spend before losses: interest on revolve (debt the client carries into the next month) and Salmon's share of MDR (the merchant fee for card payment). I subtract losses separately — the channel's missed first payments (FPD); I don't subtract funding. FPD is not built into the 1.9%, so there is no double counting. The ≈1–2.5% benchmarks are my estimate, level C. This is Salmon's revenue, not the client's rate; 3% per month in the prototype is the client's rate in an installment example. Channel risk is the amount of missed first payments per activation (some is paid later; I don't subtract late defaults, funding or servicing, so this is a channel comparison, not the full economics of the line).

**How the client's 3% per month turns into 1.9% on spend.** 1.9% ≈ share of spend that goes into revolve × 3% per month × months of debt + Salmon's share of MDR. For example, the client carries ≈30% of spend as debt for one month on average — that is ≈0.9% on spend; Salmon's share of MDR is ≈1% on spend. Both shares are my assumptions, not data; this is the first question for finance (sheet “Company questions”).

**Horizon.** I count the value of a line over the first 6 months of its life. Over 12 months (my extrapolation: after month 5, active users −10% per month), risk-adjusted at 1.9%: ASA +₱1,792, Meta −₱72, Google −₱179, TikTok −₱456, affiliates −₱665. Over 12 months Meta and Google are ≈−₱70…−180 — around zero, so I hold Meta rather than cut it deeper; I check retention before deciding. Spreadsheet, “Economics”, rows 17–26. 2.5% is the optimistic scenario. Risk-adjusted, only ASA pays back; Google, Meta and TikTok are around zero without risk and negative with full risk; affiliates are negative at any market rate (1–2.5%).

**I don't switch anything off completely without a test.** Everything I cut (affiliates, moloco, part of Meta Android, TikTok) I do through a reverse experiment: I switch it off or reduce it on part of the traffic, regions or days, with a control alongside, and cut further only if the overall total does not drop (slides 18, 36, 50).

**How the deck is built.** All calculations are in the Google Sheet “Salmon — deck calculations” (link on slide 51). Tabs are named by task (T1, T2, T3); the sheet's contents list the slide numbers. Slide numbers in the text refer to deck v20 (52 slides). Slide 3 is data and assumptions. Tasks run in order: Task 1 — slides 4–18, Task 2 — 19–36, Task 3 — 37–50, appendix — 51–52. Each task starts with a summary, then the main slides, then details for questions and “what I don't do”. Links in slide captions are clickable: “Spreadsheet” goes to the Google Sheet with calculations, “Doc” to this document, names of studies and rules to the primary sources.

### Slide 3. Data and assumptions

**How I think.** Before drawing conclusions about the market and channels, I separate what I know from Salmon data from what I assume. Big claims about the market stay here, with a reliability level, not on the decision slides.

- **Salmon data (fact).** The task file, 5 sheets, Mar–Aug 2026: installs and sign-ups by channel, spend, funnel cohorts, spend on lines, FPD. The data has no Salmon revenue, no retention beyond 5 months, no funding cost and no merchant data.
- **External sources.** Regulators (BSP, SEC, PSA), bureaus (TransUnion), company reports and press — each graded A–D. Market figures in the deck are level-B benchmarks, not Salmon facts.

| Assumption | Value | Why | How I'll check |
|---|---|---|---|
| Salmon revenue on spend | 1.9%; 2.5% — optimistic | no revenue in the data; interest on revolve and share of MDR, market 1–2.5% | I'll request P&L by line in the first 2 weeks |
| Risk | I subtract channel FPD; not funding | FPD is the only loss metric in the data | I'll reconcile with losses over 3–6 months |
| Payback horizon | 6 months; 12 months — extrapolation | spend on lines is visible up to month 5 | Mar–Apr cohorts by summer 2027 |
| Clean window | Mar–Jul; excluding May 5–24 for ASA and Meta iOS, excluding Jul 1–14 for retargeting | the iOS outage and spend pause distort CAC; August has not matured | I'll recalculate when August matures |
| USD → PHP rate | BSP monthly rate | spend in dollars, card spend in pesos | — |
| Middle class | 49% (PIDS) | share by household income; I apply it to people | survey at sign-up: income and job |
| Market size and shares | bureau and company reports (B) | Salmon does not disclose the market, companies use different metrics | bureau data on shares, if they provide it |
| Experiment effect | my estimate (D), stress test: probabilities halved | no external measurements | the experiments themselves |
| Salmon's role | lender — Salmon Finance (SEC) | salmon.ph website and SEC register | I'll confirm with the company |

If an assumption is wrong, the conclusion is recalculated by formula: Spreadsheet, sheet “Economics” (rate — cell B1).

# Task 1. Question 1 — market and competitors

**Question from the task:** identify the key competitors Salmon actually fights for the same customers, and where you see the largest sources of new audience.

**Answer in three sentences:**
1. Salmon's direct rivals are those who give a line to the same customer without proof of income: Skyro, Home Credit, BillEase, Atome (and the smaller luvit, Cashalo). Skyro and Home Credit also sit in the same stores. All of them offer ₱0 for 30 days — you can't win on price.
2. Customers choose on speed, price and trust. Salmon is stronger on access without proof of income and on the interest-free period, weaker on reach and on rate transparency.
3. The largest source of new customers is people taking credit for the first time: about 6M a year. Their first loan is almost always an installment or a small loan.

All numbers with sources and reliability are in the Spreadsheet, sheets “T1 Market” … “T1 Audience sources”.

---

### Slide order

Task 1 summary — slide 4.

Main part:
- slide 5 — state of the market;
- slide 6 — sizing.

Details:
- slide 10 — who Salmon competes with;
- slide 11 — what customers choose on;
- slide 12 — sources of new audience;
- slide 13 — tactics by segment.

### Slide 5. State of the market

**How I think.** Before choosing competitors and customers, I need to understand where the market is heading. The slide has four blocks: market stage, tech adoption, traditional forces and banks.

- **Stage: mass entry into credit.** Active small loans and BNPL grew 3.3× in 2.5 years (from 39M to 128M accounts); fintechs make 92.5% of disbursements. 95.5% of new deals are a person's first loan. The average ticket fell from ₱13,500 to ₱3,700. Only ≈3% of adults have a credit card: the market is not saturated. Risk grows along with first-timers: fintech delinquency on small loans is 12.9%. (CIBI on CIC data, Dec 2023 → Jun 2026 · B; Findex 2024 · A.)
- **Tech adoption: the customer is already on the phone.** 93% use at least one fintech product; 81% have an e-wallet, 52% a digital bank. QR Ph payments grew 14× in 2025; GCash has 42M monthly users. Fast applications and phone KYC win, and payment data lowers risk: GCash delinquency is 4.8%. (TransUnion CPI 2026 · B; BSP, QR Ph 2025 · A; Mynt report Sep 2026 · B.)
- **Traditional forces: family, sari-sari store, pawnshop.** 49% of adults borrowed from family and friends, 40% bought food on credit at a sari-sari store, 14% of borrowers went to “5-6” moneylenders; there are ≈16k pawnshops. But people turn to family less and less: 45% are willing to borrow vs 56% a year ago. This is the biggest competitor by volume, but its share is falling; Salmon takes it with the message “no awkwardness with your relatives”. (Findex 2024 · A; BSP FIS 2021 · A; TransUnion CPI 2026 · B; BSP, pawnshops 2023 · A.)
- **Banks.** Strengths: cheap money and trust, large limits, 15M cards in circulation, payroll programs and income data. Weaknesses: they need proof of income and a credit history, reject 30–40% of applications (estimate, D), and issue fewer new cards — 3.2M in 2025 vs 3.7M. A bank won't take people with no history and a cash salary. That is Salmon's spot. (BSP 2025 · A; rejections — calculators.ph · D.)

Regulator and platform rules (card rate cap of 3% per month, Meta's ban on ads for loans under 90 days, SEC register — 219 online platforms) are on slide 52 and in the “Appendix” section below.

**Takeaway for Salmon:** the winner is not whoever has more advertising, but whoever assesses risk with data. Salmon has that data: installment payment history.

### Slide 6. Sizing

**How I think.** “All adults in the Philippines” is too broad a number for a decision. What's useful is something else: how many new credit lines and cards are issued per year to people without a bank card. That is the flow Salmon competes for. So the slide goes top-down, from the big number to Salmon's share.

| Step | Number | Based on |
|---|---|---|
| Adults 15+ | 75.6M | BSP CFIS 2025 · A |
| Middle-class households without a credit card | 13.8M | 29.7M × 49% × 95% (PIDS, PSA + assumption that 95% have no card) |
| First-time borrowers per year | ≈6M | CIBI bureau · B |
| New lines and cards per year among people without a bank card | 3.2M (2.7–3.7) | Atome ≈2M cards a year plus first bank cards 1.3–1.5M, minus overlaps · B |
| Salmon | ≈40k lines a year (average Mar–Jul run rate × 12 + own base) | ≈1.2% of the flow (corridor 1.0–1.7%), i.e. ≈1 in 80 (1 in 60–100). The share is overstated: the denominator excludes Skyro, Home Credit, BillEase |

**Cross-check with another method:** 13.8M households × 3% take a line per year ≈ 414k. The method is weak because 3% is my judgment. I keep it only as a cross-check. It diverges a lot from the issuance flow: here only middle-class families are counted, while the flow covers all new issuances in a year. The conclusion about Salmon's share does not depend on the method: it is small in both.

**Takeaway.** Even at the top of the corridor Salmon has less than 2% of the flow. The market is not the constraint: the constraints are the economics of one line and the cost of acquisition (paid activation ₱561). Economics (slide 39): base case — revenue of 1.9% on card spend, 2.5% is the optimistic scenario; “risk-adjusted” — if the first payment is not repaid. Risk-adjusted, only ASA pays back; Google, Meta and TikTok are around zero without risk and negative with full risk; affiliates are negative at any market rate (1–2.5%).

### Slide 10. Competitors

**How I think.** A competitor is not whoever has a similar license, but whoever a Salmon customer would leave for. So I apply a simple three-question filter:
1. Is it the same customer: middle class without a bank card?
2. Is it the same job: a line or “pay later”?
3. Is it the same channel: store or app?

If the customer and the job match, the competitor is direct; I show the channel separately — a shared channel intensifies competition. Same customer but a different product — indirect. Same need but the solution is outside fintech — adjacent.

**What we see:**
- **Direct — six, four of them large.**
  - **Skyro** — the closest: same model, 7M+ users and 2M loans in stores; since Nov 19, 2026 its line sits right in partners' checkout.
  - **Home Credit** — 13M+ customers, 18,000 stores; the sales consultant offers the Qwarta line when setting up an installment.
  - **BillEase** — the same 62 interest-free days and its own card, about 1.3M new customers in 2025.
  - **Atome Card** — ≈4M cards issued, limit up to ₱200,000 with no income requirement; for 80% of holders it is their first card.
  - **luvit and Cashalo** — small, just starting: lines up to ₱200,000 for young professionals.
- **Indirect.**
  - **GCash and Maya** — 7.8M and 3.0M borrowers; a short loan in the wallet, but more expensive. Maya has already signed with the IT-BPM association, i.e. it is going after the same customer.
  - **SPayLater and LazPayLater** — “pay later” online and via QR; SPayLater's portfolio is over $1B. LazPayLater's audience is shrinking along with Lazada (≈6% of online retail).
  - **Lending apps** (Tala, MocaMoca): 219 platforms in the SEC register; fast cash, but more expensive and shorter than a line.
  - **Digital banks** (Tonik, ₱6.8B portfolio): a “build your history” loan through employers and merchants.
  - **Bank card**: ≈3% of adults own one (BSP CFIS 2025); many have several cards. Cheaper, but needs verified income.
- **Adjacent.** Family and the sari-sari store. In a year 49% of adults borrowed from family, 40% bought food on credit. No application form, but it doesn't build a history. The intention to borrow from family is falling: 56% → 45%. People are moving to digital products, and that is Salmon's chance.

**Gaps.** Everyone's volumes are of a different type: Skyro — registered users, Home Credit — cumulative since 2013, Atome — cards issued, GCash and Maya — active borrowers, Tala (5M+) — cumulative. So I don't put them on one scale. I have no direct proof of customer overlap (bureau data): that's a question for the company.

### Slide 11. What customers choose on and where Salmon is stronger

**How I think.** First I look at what matters to the customer, then I compare Salmon with rivals on exactly those criteria.

**What matters to the customer:**
- **BSP, 8,784 in-person interviews, 2025** (the most reliable source). Speed of approval 31%, repayment term 30%, rate 26%, ease of application 24%.
- **TransUnion, online panel, 2026.** When choosing a lender, reliability matters for 46%, rate 46%, speed 41%. People abandon an application because it's expensive (35%), they fear rejection due to income (28%) or the decision takes too long (22%).

**Where Salmon is stronger:**
- gives a line without proof of income, based on installment history, and the limit grows — this addresses the fear of rejection (28%);
- 62 interest-free days — same as BillEase, more than Skyro (up to 45 days) and Atome (40);
- the highest limit (up to ₱250,000, average approved ₱48k), although the limit has little influence on choice (≈17%).

**Where it's weaker:**
- reach — 2.1M MAU (self-reported; external estimates 0.8–1.0M) vs 42M for GCash;
- the rate after the grace period is not disclosed, while reliability together with rate is the top criterion (46% each). So in my ads I include the lender line and the rate;
- 0.5% cashback vs “up to 30% by category” at Skyro.

**“n/a” in the table** means there is no data. This applies to some terms of Skyro, BillEase and Atome. I'll fill them in from the product websites and a test application.

### Slide 12. Where the new customers are

**How I think.** An audience source is not an “ad channel” but people with a specific job who are currently solving it with something else. So I look through the customer's eyes: what job they have, what they use for it now, why they'd switch and what stops them. Takeaways for Salmon are in a separate line at the bottom.

| Customer job | What they use now | How many people · based on | Why they'd switch | What stops them |
|---|---|---|---|---|
| I want my first card, but the bank won't give me one | Atome, luvit, small loans | ≈6M new borrowers a year (CIBI on CIC data: 14M for Mar 2024–Jun 2026) | a line without proof of income, the limit grows with payments | fears rejection: without a history, everyone gives a small limit |
| Pay now, repay from my salary | GCash, SPayLater, family | 7.8M active GCash borrowers (Mynt, Sep 2026) | ₱0 per purchase for 30 days vs ₱500–700 in GCash | the loan is already in the wallet, one tap; habit |
| Buy electronics in installments | Home Credit, Skyro, BillEase | ≈1.8M smartphones on installment a year at Home Credit (5,000 a day × 365) | after the installment — one line for all purchases, no new application | at checkout Home Credit and Skyro are offered to them first |
| Make it to payday without borrowing from relatives | family, food on credit at the sari-sari store | 49% of adults borrowed from family (Findex 2024) | no awkwardness with relatives, builds a credit history | 7 in 10 think taking a loan is a bad idea (BSP 2025) |
| Already bought from Salmon on installment · CRM | Salmon installment | ≈0.45M (estimate) | no new application needed: payments are already visible | doesn't know they can get a line |

**Own installment base** — a separate line. For Salmon these people are not new, but they are new to the line; the channel is CRM (app, SMS). About 0.45M is my estimate: 10,000+ stores × 3–6 disbursements per month × 12 months, minus those who already have a line. There is no company data.

**Main takeaway for Salmon.** Among first-timers, 95.5% of first deals are an installment or a small loan. So I reach them not with “credit card” ads, but through installments and “pay later”, and then move them to the line.

---

### Slide 13. Tactics by segment

**How I think.** Each segment has a main blocker (slide 12). A tactic is a mechanic that removes exactly that obstacle. I take mechanics from those for whom they already work.

| Segment · persona | Tactic | Which blocker it removes | Status |
|---|---|---|---|
| 1. Employees · Mylene | Line after installment: limit check via QR at checkout; Exp. 1 landing page on current Meta traffic (like Home Credit Qwarta, BillEase QR Ph) | The bank doesn't see a cash salary | Experiment 1; stores — backlog |
| 1. IT-BPM (core) · Jerome | “Check if you qualify” before install; later — the employer (like GCash, Maya, Tonik Tendo). I don't scale Meta | Fear of fraud (51%); a loan is already in the wallet | Experiment 1; employers — later |
| 2. Young professionals · Paolo | Message “the line grows with your payment history” in the App Store (ASA); Exp. 1 doesn't cover it (iOS) | Fear of rejection (28%); first-timer risk (≈30% delinquent) | I scale ASA; iOS landing page — later |
| 3. Micro-business and sari-sari | Not launching yet: watching the Home Credit × Puregold card | Unstable income | Later |
| Own installment base (not new) | Upgrade to a line after the last payment (push, SMS, banner), with a control group (like Home Credit Qwarta, GCash GScore) | No ads needed, the risk is already visible | Planned |

**Not taking:**
- **a price war** — four players already offer ₱0 for 30 days;
- **scaling TikTok** — it's a working channel, but quality there is worse (approval 28%, first payment default 7.3%). I hold it and check incrementality and the platform's rules for an SEC-registered lender;
- **TikTok creators** — 24th of 25 in the backlog (−₱120k, slide 25);
- **giveaways and a celebrity campaign** — I don't expand them until I check incrementality;
- **own kiosks** — Salmon already has 10,000+ stores.

Google for Paolo — after the APR (annual rate) is disclosed on the landing page.

### What is fact and what is estimate

| Number | What it is | Level |
|---|---|---|
| BSP choice criteria | primary source | A, high |
| Home Credit, GCash, Atome volumes | company reports and releases | A/B |
| Skyro | the company's own release, no financial reporting | D (scale — slide 51; same on slide 16) |
| 6M a year | CIBI bureau | B. The report has an internal contradiction on ages, so I take only the total flow |
| 1.8M smartphones | my calculation from company data | — |
| 0.45M own base | my assumption | — |

### What's still missing and how to get it

- **Rivals' active customers:** group financial reports or paid estimates (AppMagic, Statista).
- **Skyro's terms and rivals' decision speed:** websites and a test application.

### One-minute pitch

“The direct rivals are those who give a line without proof of income to the same customer: Skyro, Home Credit, BillEase and Atome. Skyro and Home Credit also sit in the same stores. According to BSP, customers choose on speed, term and price, and TransUnion adds reliability. Salmon is stronger where the customer is most afraid: 28% fear rejection because of income, and Salmon gives a line based on installment history. It's weaker on reach and on not disclosing its rate. The largest source of new customers is about 6M people a year taking credit for the first time. Their first loan is almost always an installment, so I reach them through installments and then move them to the line.”

### Sources

CIBI / CIC (BusinessWorld), TransUnion CPI 2026 and Consumer Pulse 2026, BSP CFIS 2025, BSP FIS 2021, BSP E-payments 2025 (QR Ph), BSP Financial Inclusion Dashboard 2023 (pawnshops), World Bank Findex 2024, Mynt report (InsiderPH), Home Credit, SkyroCredit (TechNode), BillEase, GGives, calculators.ph — links in the section “Sources with links”. Spreadsheet, sheets “T1 Market”, “T1 Sizing”, “T1 Competitors”, “T1 Adjacent”, “T1 Criteria”, “T1 Comparison”, “T1 Audience sources”, “T1 Mechanics”.

---

# Task 1. Question 2 — audiences

**Question from the task:** identify the audiences we should acquire, with a focus on the middle class. Choose the segments and personas you would prioritize and explain why.

**Answer in three sentences:**
1. The middle class is 14.5M households, but for a line the two lower tiers matter (≈13.4M): they live paycheck to paycheck and have almost no cards.
2. The largest segment is private-sector employees and IT-BPM, but the quarter's ad budget increase (+₱55k in ASA) goes to young professionals aged 25–34 (Paolo): ASA brings them, and it already pays back risk-adjusted. I acquire employees without growing ads: Meta Android (a third of the budget) stays, plus stores, the own base and Exp. 1.
3. Three personas — Mylene, Jerome and Paolo — show when the line is needed most, what the person fears and where to find them. A persona is a composite picture of a typical customer in the segment.

### Slide 14. Who the middle class is

**How I think.** The middle class is not uniform. For a credit line, what matters is not “how many people” but “who will use the line every month and pay interest”. Whether Salmon makes money depends on that share.

| Tier | Monthly income of a family of 5 | Households | Who they are in practice | Role |
|---|---|---|---|---|
| Lower middle | ₱27.7–55.5k | ≈9.8M (33%) | two earners with around-average salaries (₱21.5k) — retail, office, service | core: short before payday, will pay interest |
| Middle middle | ₱55.5–97.1k | ≈3.6M (12%) | a family where one works in IT-BPM / ICT (₱43.7k on average) and the other also works | core: lower risk, spend more |
| Upper middle | ₱97.1–166.5k | ≈1.2M (4%) | managers, business owners; many have a card | I postpone: they repay within the grace period, no interest, Salmon earns almost nothing. First improve monetization: paid installments for large purchases, a subscription with a higher limit |

The boundaries are from PIDS, 2023 data. They are not adjusted to 2026 prices, so the real boundaries today are higher. PIDS counts income per person (from 2 to 12 poverty lines); the amounts in the table are for a family of 5 (poverty line ≈₱13.9k per family per month). Per person, the lower boundary is ≈₱5.5k and the upper is ≈₱33.3k. So I set a persona's tier by her family's income: living alone, a person earning ₱35k or more is already above the middle class. Two more facts on the slide: the national average salary is ₱21.5k (PSA OWS 2024 · B) — below the lower middle-class boundary for a family with one earner; ≈70% of private-sector salaries are paid in cash (BSP FIS 2021 · B, outdated) — the bank doesn't see these people and doesn't give them a card.

### Slide 7. Segments and priority

**How I think.** Segments are people who are new to Salmon. I compare them on five questions:
1. How many are there?
2. Can Salmon see their risk?
3. How much does entry cost?
4. Will they pay interest?
5. Who is already fighting for them?

Risk and entry cost weigh more than size: the average paid customer costs ₱561, 34% of applications are approved (Mar–Aug), and risk-adjusted (if the first payment is not repaid) at the 1.9% base on spend only ASA pays back. On the slide each estimate shows where it comes from, and the “where to meet them” column is described in words: where these people spend time, without channels and prices.

1. **Private-sector employees and IT-BPM (Mylene, Jerome) — priority 1.** ≈24.7M private-sector employees = 31.7M employees × 78% (PSA LFS, Sep 2026 · B); in the middle class ≈12M = 24.7M × 49% (PIDS) — my estimate. Salaries are often paid in cash, the bank doesn't see them and doesn't give a card. 1.89M work in IT-BPM (IBPAP via Maya/PLDT, 2026); they have stable income and a salary paid to a card, but no history yet. Where to meet them: in electronics stores and malls, where they already take installments; among Salmon installment customers; near BPO offices in Cebu, Metro Manila, Davao, through the employer. I acquire them through partner stores, the own installment base and the Experiment 1 landing page “Check if you qualify” on current Meta and PMax Android traffic. I don't scale the Meta budget: risk-adjusted, the channel gives −₱364 per line. Stores — after company data on stores: Home Credit and Skyro are already at the checkout.
2. **Young professionals 25–34 looking for a first limit (Paolo) — priority 2.** ≈20.2M people aged 25–34 (PSA projection, JILPT 2026 report · B); in the middle class ≈10M = 20.2M × 49% — my estimate. About 6M people a year take credit for the first time. The best of them search for a credit card or a “loan app” in the App Store themselves: risk-adjusted only ASA pays back, so I bring them through it. Priority 2 is by segment size and risk, but this quarter the whole ad budget increase goes here, into ASA. Segment 1's ad budget does not grow: Meta Android (a third of the budget) stays, stores — after the company's answer, offer to the own base — Exp. 2 from Jan 19, Exp. 1 — a test on current traffic.
3. **Own installment base — not new customers.** ≈0.45M = 10,000+ stores × 3–6 disbursements per month × 12 — my assumption; I'll ask Salmon for the base size. Channel — CRM: app, SMS. I count it separately, as an upgrade.
4. **Micro-business and sari-sari — later.** Income is unstable, not launching yet. Wallet users who have hit their limit I reach with a message within segment 2.
5. **Bank rejects — selectively.** Only with a strict risk cutoff.

**Not taking:**
- upper middle with a card (postponed until monetization is improved — slides 14, 18);
- Gen Z without income;
- gig workers;
- government employees;
- OFW families as a separate campaign.

Segments overlap; they can't be added up. 49% is the share of middle-class families (PIDS DP 2026-01, 2023 data) applied to people: it's an estimate.

### Slide 15. Personas

| Persona | Who | Income | Why this priority |
|---|---|---|---|
| Mylene, 30 | mall sales clerk, Cavite; family ≈₱40k, lower middle, segment 1 | ≈₱20k in cash | the largest segment; she is paid in cash, the bank doesn't see it; she runs the family budget. Where to find her: partner store, Salmon ambassador, Facebook. Fear: “Will I drown in debt?” |
| Jerome, 26 | BPO agent, Cebu; lives with his parents, family ≈₱50k, lower middle, IT-BPM core | ≈₱32k (agents ₱20–45k) | stable IT-BPM income; Maya and Tonik are already fighting for him. I find him through the Exp. 1 landing page on current Meta traffic, later — the employer; I don't scale the Meta budget. Fear: “Is it a scam? Will they call my contacts?” |
| Paolo, 28 | junior developer, Quezon City; family of 5, two earners, ≈₱65k, middle middle, segment 2 | ≈₱42k (estimate ₱35–55k) | the bank already rejected him, he is looking at Atome; those who search for credit in the App Store themselves spend 2.5× more. I find him through ASA (iOS) and scale it after an incrementality test; Exp. 1 (Android) doesn't cover him — iOS version after the test. Fear: “Will they approve me without a history?” |

Persona incomes are my estimates within the corridors. For BPO I rely on salary sites (Bossjob, Indeed, JobStreet), level C; PSA OWS 2024 — B. I have not interviewed customers.

### One-minute pitch

“The middle class is 14.5M households, but I need the two lower tiers. They live paycheck to paycheck, they almost never have a card, and they are the ones who will use the line every month. I postpone the upper tier: it repays within the grace period, and Salmon earns almost nothing on it. I choose segments by size and risk, and the channel by entry cost: risk-adjusted, only ASA pays back. So first come private-sector employees and IT-BPM; I test them with a cheap ‘Check if you qualify’ test. Second are young professionals who search for credit in the App Store themselves. The own base is not new customers; I count it separately.”

### Sources

PIDS DP 2026-01 (middle class), PSA OWS 2024 (salaries), PSA LFS Sep 2026, IBPAP via Maya/PLDT, BSP FIS 2021, World Bank Findex 2024 — links to PIDS, PSA OWS, BSP FIS 2021 and Findex in the section “Sources with links”. Spreadsheet, sheet “T1 Segments”.

---

# Task 1. Question 3 — mechanics

Slides: main 8 (competitor ads) and 9 (what I take for Salmon), details 16 (competitor mechanics), 17 (how well it works), 18 (what I don't do).

### How I think
1. First I look at **where competitors meet the customer**: in a store, inside an app, at a merchant, through a friend, through an employer or in ads.
2. Then I ask: **is there proof that it works?** Competitors don't disclose conversion. So I look in this order:
   1. Salmon's own data. Salmon already has analogues: referrals, TikTok, affiliates, stores.
   2. A study or an A/B test.
   3. A competitor's public scale. It says the mechanic is alive, but not what it costs.
3. I score each mechanic on four axes:
   - reach in the chosen segments;
   - customer quality (approval, FPD);
   - cost per customer;
   - strength of evidence (strong — own data or a study, medium — an analogue, weak — an assumption).
4. I take what improves customer quality and cost **on traffic Salmon already pays for**, and doesn't drag Salmon into a price war. Partner mechanics come later: they take long to launch, and there is no data on their economics.
5. **For each mechanic I take, three metrics** (slide 9): the primary business metric, a proxy metric and a cost metric.

| Mechanic · taken from | For whom | Primary metric | Proxy | Cost metric |
|---|---|---|---|---|
| Check if you qualify · GCash, banks | employees and IT-BPM on Android | activated lines per click (now 2.5%) | approved per click | spend per activation in group B vs A |
| KYC with National ID · BPI (in the backlog) | all new customers | activations per sign-up (13.1%) | passed KYC within 7 days | CAC: ₱561 → target ₱517 |
| Bring a Friend: fix it · Tala | all customers | activations of referred users per month | approval of referred users: 43% → 19% after Aug 10 | bonus and FPD per activation |
| Stores and employers · Home Credit, Tendo | employees and IT-BPM | activations per location and per company per month | applications per location | cost of a location per activation |

**Competitor ads (slide 8).** Tala answers the fear of rejection (“up to ₱25,000, even without a credit history”) — my version is Exp. 1. Maya — simple KYC (“verification in minutes”) — my version is KYC with National ID, in the backlog. Salmon promises “up to ₱250,000”, while the average approved limit is ₱48k, and there is no lender or regulator line. In my ads I state the typical limit and the lender line (SEC requires it). The collection is in the Doc “Competitor creatives for the middle class” (27 ads, 9 messages; Meta Ad Library, ads active as of Dec 6, 2026).

### What is fact and what is estimate
| Statement | Type |
|---|---|
| Salmon referrals: approval 43% → 19% after Aug 10, FPD 3.5%, 13% of activations | fact (company data, Mar–Aug 2026). Referral CAC can't be calculated from the data: bonus costs are not in the export |
| Salmon TikTok: approval 27.6%, FPD 7.3% | fact |
| Referred customers are 16% more valuable and churn 18% less | study (Schmitt, Skiera, Van den Bulte, J. of Marketing, 2011; a German bank, 9,495 customers); transfer to the Philippines is an assumption |
| A pre-approved offer is accepted by 4–6% / 15–20% | benchmark (US), assumption for PH |
| KYC with National ID gives ≈ +30% new customers | analogue (BPI) |
| An in-store promoter costs ₱750 per store per week | model assumption |
| Scale of Home Credit, GCash, Atome, Tendo | fact (company data) |
| Competitor ads | fact (Meta Ad Library, Dec 6, 2026) |

Caveat: referrals are cheap, but since Aug 10 their approval fell from 43% to 19%; the cause is a fraud filter or a new rule — a question for the risk team (a loss of ≈330 customers per month; the window after Aug 10 has not matured). Referred users have a lower limit (₱38k) and low spend on the line (₱8k in the first month). So I don't scale referrals right away: first I work out the rule with the company, then I bring them back with anti-fraud and a bonus after the friend's first payment (like Tala).

Platform rules: Meta bans ads for loans with terms under 90 days, Google requires APR and a cost example on the landing page, TikTok in PH allows credit ads only from BSP licensees; I'm clarifying how this applies to an SEC-registered finance company. TikTok is a working channel: I hold it, don't scale it and check incrementality with a reverse experiment (slide 18); I don't take TikTok creators. I don't use the “30-day loan” message on Meta.

Salmon already has: its own ambassadors, ₱100 to sales staff per approval, offer to the own base, a giveaway and a celebrity campaign (Sam YG). This is shown in a separate column on slide 16, so as not to present what exists as new.

### One-minute pitch
“Big players don't buy customers with cold ads. They meet the customer where they already pay. Home Credit works through 18 thousand stores, GCash inside the wallet, Atome at Jollibee. Nobody discloses conversion, so I checked effectiveness on Salmon's data. Referrals give the most free volume, but spend the least of all (₱8k in the first month), and a referral's line has low value (₱116 over 6 months); TikTok brings the riskiest customer. In their ads, competitors answer the fear of rejection and of complicated KYC. I answer the fear of rejection with a ‘check if you qualify’ landing page — that's Exp. 1. Exp. 2 is a line offer to the own installment base: like Home Credit Qwarta, based on the payment history Salmon already sees. KYC with National ID is in the backlog. I fix referrals after working out the Aug 10 rule — for volume toward the goal, not for money. I add stores and employers after the first mechanics produce numbers. I don't go into a price war or cashback: Skyro has up to 30%, Salmon 0.5%. TikTok is a working channel: I hold it and check incrementality, I don't scale it. Affiliates are negative risk-adjusted — I cut them through a reverse experiment.”

### Slide 18. What I don't do

**How I think.** I explain each “don't do” item in two ways, not with random arguments:
- **customer choice criterion from studies:** reliability and rate — 46% each, speed of approval — 41% (TransUnion CPI 2026); speed 31%, term 30%, rate 26% (BSP CFIS 2025); limit ≈17%, recommendation 4% (TransUnion CPI 2025); fear of rejection 28% (Consumer Pulse 2026); Gen Z plans to take credit more often — 58% (Consumer Pulse 2025); discounts when choosing an installment — 71% (Milieu 2023, outdated);
- **Salmon economics:** revenue ≈1.9% on spend; risk-adjusted, only ASA pays back (slide 3).

Instead of “what I do instead” — a hypothesis and a way to test it. Everything I cut goes through a reverse experiment: I switch it off on part of the traffic, regions or time, with a control and a harm metric alongside, and cut further only if there is no harm.

| Don't do | What matters to the customer | Salmon economics | Hypothesis and how I test it |
|---|---|---|---|
| Price war and cashback | they choose on reliability and rate; four players already offer ₱0 for 30 days | 0.5% cashback is a quarter of revenue on spend; Salmon can't afford 30% like Skyro | a lender line and a clear rate give more activations than a discount; message A/B test on Meta |
| “Up to ₱250,000” in creatives | the limit matters to only ≈17%; 28% fear rejection | average limit ₱48k: a big promise lowers activation of approved users (78%) | an honest typical limit gives more activations; A/B test on the landing page |
| “30-day loan” on Meta | term matters to 30%, but 62 interest-free days is a line, not a loan | Meta rules: loans under 90 days can't be advertised | “a line for purchases” converts no worse; creative A/B test |
| Bonuses and giveaways without a control | discounts matter when choosing an installment — 71% (Milieu 2023, outdated) | ₱100 bonus for the first purchase: −₱100k, 22nd of 25 (slide 25) | a giveaway pays back on new customers; only with a 10% holdout |
| Scaling TikTok | Gen Z plans to take credit more often: 58% — the channel works | approval 28%, first payment default 7.3%; risk-adjusted −₱661 per line | part of the effect comes as brand and organic; reverse experiment: I reduce it in some regions for 2–3 weeks and cut only if there is no harm |
| Scaling affiliates | no surveys; per Salmon data, limit and activity are the lowest of all channels | CAC ₱880; 41% active in month 5; risk-adjusted −₱867 per line | a few affiliates bring good customers; reverse experiment: I switch off the worst half for a month |
| Upper middle class with a card | ≈3% of adults own a card (BSP CFIS 2025) | they repay within the grace period — Salmon earns almost nothing | paid installments or a subscription will make the segment profitable; test — after monetization is improved |

### Sources
All links are collected in the Spreadsheet (sheets “T1 Mechanics”, “T1 Ads”, “T1 Effectiveness”, “Channel quality”) and in the section “Sources with links”: Meta Ad Library (https://www.facebook.com/ads/library/), TransUnion CPI 2026 and 2025, Consumer Pulse Q2 2026 and Q2 2025, BSP CFIS 2025, Milieu 2023 (Philstar), Meta, Google Ads and TikTok rules. Exp. 1 runs on Android (Meta Android + PMax) and covers Mylene and Jerome; it doesn't cover Paolo (iOS, ASA) — iOS version after the test.

---

# Task 2. Question 1 — funnel

Slides: summary 19, main 20 (funnel structure) and 21 (where Salmon loses money), details 29 (main problems).

### How I think
1. Funnel: impression, click, install, sign-up, KYC, application, approval, activation, retention, first payment. Everything except 12-month retention is in the task data; one-year retention is an estimate (after month 5, −10% per month).
2. I compare each step with two things. The first is our own organic: same product, different traffic. The second is the market norm, if there is one. If paid lags organic, the issue is traffic. If organic also lags the market, the issue is the product. The KYC screen is the same for paid and organic, so the 53% vs 61% gap may come from the audience: paid users more often lack the right ID and have less trust. The KYC test from the backlog will separate the screen from the audience: if the gap doesn't shrink, the issue is people, not the screen.
3. **Why paid is worse — motivation (slide 20).** Organic users searched for Salmon themselves, while paid users were “invited” by the feed. Those who have intent reach the line like organic: App Store search — 10.1 per 100 installs, “Bring a Friend” — 10.2, organic — 9.1. The feed is lower: Meta 6.1, affiliates 5.5, TikTok 4.9. That's normal. Hence the takeaway: I warm up paid traffic before install — a “why a line” message, a “check if you qualify” check before the store (Exp. 1), retargeting for those who didn't reach KYC. But KYC even for ASA is only 54%: at this step the process itself gets in the way — that's the KYC test in the backlog.
4. I count losses in money, not percentages. To do that, I split paid spend by the step at which the person dropped off. For each loss point (slide 21) — likely causes and the tool I use to check them:
   - **before sign-up** (₱360k, 45%): they install “to have a look”; the ad promises ₱250k, but the app opens with a form; part of the installs is platform fraud. I check with the MMP (AppsFlyer/Adjust) by creative, placement and OS, with onboarding screens in Amplitude and session recordings, and the fraud share by placement;
   - **at KYC** (₱210k, 26%): no suitable ID, bad photo, liveness fails, fear of handing over data. I check with the KYC vendor's logs with rejection reasons and response time, where people drop off by screen, and OTP delivery;
   - **approval rejection** (₱120k, 15%): an audience without income or history — scoring rejection reasons by channel and creative;
   - **KYC → application** (₱50k, 6%): they saw the terms and changed their mind (hypothesis) — time on the terms screen, session recordings;
   - **did not activate** (₱13k, 2%): no urgent purchase — first purchase by days after approval.
5. I define good traffic not by conversion but by health metrics: approval, limit and spend, missed first payment (FPD), retention, break-even rate. The bottom line is the value of a line over 6 months at revenue of 1.9% on spend, minus cost per activation and minus the full FPD amount per activation (risk-adjusted, if the first payment is not repaid). This is not a hard bound: some FPD is paid later, and I don't subtract late defaults and funding.

### Numbers on the slides
| Number | Value | Source |
|---|---|---|
| Out of 100 installs, reach an active line | paid 6, organic 9 | T2 Funnel, Mar–Aug |
| KYC | paid 53% vs organic 61% = **8 pp** | Conversions data |
| Approval | paid 34% vs 38% | Conversions data |
| Paid spend per month | **≈₱811k**, Mar–Jul | Cost data × monthly rate (Spreadsheet, sheet “FX rate”) |
| Losses by step (Mar–Jul, 10 paid campaigns) | before sign-up 45% ≈₱360k; KYC 26% ≈₱210k; rejection 15% ≈₱120k; KYC → application 6% ≈₱50k; did not activate 2% ≈₱13k; became customers 6% ≈₱50k (≈15 lost installs per customer) | recalculation: the campaign's installs lost at the step × its spend |
| Before and at KYC | 71% ≈₱570k per month (in the clean window without the iOS outage — 70%: 43% + 27%) | sum of the first two rows |
| Risk-adjusted at 1.9% per activation over 6 months | ASA +₱849; Google −₱483; Meta −₱364; TikTok −₱661; affiliates −₱867 | Spreadsheet, sheet “Economics” |
| Share of Google + Meta + TikTok in paid spend | ≈70% (Meta + TikTok 59%); everything except ASA — 86% | Cost data, Mar–Jul |


### What is fact and what is assumption
| Statement | Type |
|---|---|
| Step conversions, approval, limit, spend, FPD, retention up to month 5 | fact, task data |
| Active after 12 months ≈22% | estimate: extrapolation of −10% per month after month 5 |
| KYC norm 60–80% | benchmark B (Lorikeet), not Philippine |
| “More than half don't sign up” | C, no primary source |
| Revenue of 1.9% on spend | assumption until the company answers (market ≈1–2.5%); 2.5% is the optimistic scenario |
| CTR of 1.2% is the same for all channels | a fact of the data, but it looks smoothed, so I don't use it |

### One-minute pitch
“Out of 100 paid installs, 6 reach an active line; out of organic — 9. That's normal: organic users searched for Salmon themselves, while paid users were invited by the feed; ASA and referrals, where there is intent, perform like organic. Money is lost before KYC and at it. 71% of paid spend, about ₱570k a month out of ₱811k, goes on people who dropped off before or at KYC. Drop-off before sign-up is close to the market norm, but KYC is lower: 53% for paid vs 61% for organic, and even ASA is only 54%. And almost all this money is in channels that don't pay back risk-adjusted: only ASA pays back. Google, Meta and TikTok come out around zero without risk and negative with full risk. Affiliates are negative at any market rate (1–2.5%). So the order is: first, through a reverse experiment, I cut affiliates and reallocate part of Meta Android to ASA, then I launch two tests: a pre-store landing page from Dec 14 and a line offer to the own installment base from Jan 19. One-pass KYC is the next test from the backlog. Where I could be wrong: there is no revenue per line in the data, so the first question to the company is how it works.”

### Where the numbers are
Google Sheet “Salmon — deck calculations”: tabs “T2 Funnel”, “T2 Steps”, “T2 Losses”, “Economics”; risk-adjusted economics — tab “Economics”. KYC norm — Lorikeet (link in the section “Sources with links”).

---

# Task 2. Question 2 — backlog and plan

Slides: main 22 (growth levers), 23 (3-month plan), 24 (goal), 25 (all 25 ideas), details 30 (first two weeks), 31 (how I prioritize).

### How I think

1. **Understand first, then change.** I launch no experiments before Dec 14; the ASA incrementality test (Dec 8–21) is a budget check. In the first two weeks I check four data oddities (slide 30): the drop in referral approval after Aug 10 (43% → 19%: ≈330 fewer activations a month, the window is not mature yet), suspiciously good approval at moloco (50% vs 33%, p < 0.001), the iOS outage in May (≈340 lost activations), and 4% of activations with no source. In parallel I ask the company three questions: revenue per line, stores and ambassadors, the size of the installment base and marketing consents. Right away I cut only what loses money under any answer, and even that through a reverse experiment.
2. **All ideas in one currency (slides 25, 31).** Value over 6 months = probability of success × max(0; effect in ₱ per month) × 6 − cost. I take lines acquired over 6 months and the value of each over the first 6 months of its life; budget savings over 6 months. Line value = line spend over 6 months × 1.9% minus the full amount of unpaid first payments per activation (risk-adjusted, if the first payment does not come back). The effect of new ideas = activation uplift × line value without the cost per activation (the clicks are already paid for): all sources ≈₱379, paid ≈₱390, organic ≈₱451, Meta ≈₱241. I don't use ICE (eyeballed scores): in pesos the error is visible and can be checked.
3. **I take probability of success from data.** Tests 0.33 (top of the 8–33% range per Kohavi). Budget decisions 0.55–0.9: the effect is already visible in the data. Reallocation to ASA gets 0.55: ASA may largely cannibalize organic, so first an incrementality test (switchback of non-brand keywords every other day, Dec 8–21, ≈₱30k). I look at iOS installs and sign-ups (ASA and organic): they show the same day, while activation takes weeks. The decision on the first step on Dec 22 is based on them, confirmation by activations ≈Jan 5. Rule set before the start: step up if the uplift is at least half of ASA volume (≈60 installs a day). In 2 weeks the test can detect an uplift from ≈30 installs a day if iOS organic is low-noise, and only from ≈150 if it is as noisy as all organic (iOS organic can't be isolated in the data). If it can't tell, I extend to 4 weeks, first step ≈Jan 5. Then +20% steps every 2 weeks while the next customer costs no more than ₱450.
4. **Four checks on top of the formula.** Stress test (probabilities halved — the top 5 does not change), overlap (I don't add up two ideas aimed at the same loss), value of information (VOI), dependencies and traffic (no more than three tests on new lines at once).
5. **Tests in money.** Exp. 1 (landing page) at baseline −₱56k: new lines from the same clicks give +₱12k a month, but the test costs ₱80k. Its value is in the decision about the entry point: on Go I put the “check if you qualify” step into all web entry points. On iOS I carry over only the message: a Custom Product Page changes only the store page, and ASA pays per tap, so the check itself goes in the app before KYC. Separately I look at whether the check filters out risky customers (approval and FPD in group B). Over 12 months of rollout its value is ≈₱0.05M with probability 0.33 — less than the ₱80k cost: I run it for the answer on risk, it is cheap. The Meta budget does not depend on the test. It won't make Meta pay back: even +15% gives a Meta Android CAC of ≈₱540 against a risk-adjusted line value of up to ₱242. The test runs on Meta Android and PMax, because only this traffic can be sent to a web landing page: in ASA the click goes straight to the App Store. Exp. 2 (offer to the own installment base, 10% holdout) is #1 on the list: ≈₱744k over 6 months with probability 0.33 and a cost of ₱150k, at the lower bound of the base-size assumption (+1,000 activations a month). One-pass KYC went to the backlog (#11): ≈0 at baseline, +₱142k at 2.5%; over 12 months of rollout on Go it gives ≈₱1.2M (271 lines a month × ₱379), with probability 0.33 — ≈₱0.4M against a ₱0.2M cost, so it is the next test after Exp. 2. The two experiments cost ₱230k. Exp. 2 will finish within the quarter: wave 1 from Jan 19, 30 days + 7 to mature → decision ≈Feb 25. Exp. 1 won't finish by Feb 28: early read Feb 22 (only with an effect of +21% or more, or a guardrail breach), final ≈Apr 20. The ASA incrementality test and Exp. 2 will finish within the quarter.

### Growth levers and budget hygiene (slide 22)

Budget reallocations save money but don't grow activations. So the top of the backlog is the big growth levers, which I measure in activations, and budget hygiene in pesos.

| Growth lever (now ≈2,900 activations a month) | Scale, activations a month | Based on | Check |
|---|---|---|---|
| 1. Own installment base → line: CRM offer to people who already bought on installment with Salmon | ≈+900–1,800 | ≈30–60k purchases a month (my estimate of the base) × 3% take a line; advertising is almost free | Exp. 2: 10% holdout, from Jan 19 |
| 2. Line at checkout: the merchant or a QR code offers the line at purchase in a partner store | ≈+300–900 | the same purchase flow × 1–3% at checkout; I don't know the cost per point of sale yet | pilot in some stores after the company answers |
| 3. Fix “Bring a Friend”: approval fell from 43% to 19% after Aug 10 | ≈+170 | loss of activations since Aug 10 per Salmon data | review with Risk, December |
| 4. IT-BPM employers: the line as an employee benefit | ≈+100 per company | 2,000 employees × 5% (estimate); 1.89M workers in the industry | 2–3 BPOs, February |
| 5. Entry point (Exp. 1); KYC — backlog | ≈+60; KYC ≈+270 | experiment calculations, slide 27; sheet “T2 All ideas” | Exp. 1 from Dec 14; KYC after Exp. 1 and 2 |
| Budget hygiene: moloco paused until audit; ₱55k from Meta Android to ASA in steps; affiliates halved | ≈0 activations | ₱1.2–1.7M value over 6 months; every shutdown through a reverse experiment (slide 50) | December |

Order: first what is cheap to check and gives more activations (1, 3), then what waits for the company's answer (2, 4). The scale estimates are orders of magnitude: base size and the share at checkout and at employers are my assumptions (slide 3), and the first test checks them. ≈+170 for referrals is recovering half of the loss since Aug 10 (≈330 a month); the same in the backlog (slide 25): +167 a month with probability 0.33.

### The full backlog — slide 25 (25 ideas; lines over 6 months, each over its first 6 months of life; baseline 1.9% risk-adjusted)

| Rank | Idea | Activations a month | Value, ₱k | Probability | Cost, ₱k | Status | When |
|---|---|---|---|---|---|---|---|
| 1 | **Exp. 2: credit-line offer to the own installment base, 10% holdout** | +1,000 | 744 | 0.33 | 150 | experiment | Jan 19 |
| 2 | moloco paused until attribution audit | — | 737 | 0.9 | 10 | planned | December |
| 3 | ₱55k from Meta Android to ASA in steps | — | 518 | 0.55 | 10 | planned | after the ASA test |
| 4 | Affiliates halved: keep the best | — | 331 | 0.9 | 10 | planned | December |
| 5 | Line at checkout: merchant and QR | +300 | 144 | 0.3 | 100 | awaiting data | after the company answers |
| 6 | Limit +50% after 3 clean cycles | — | 121 | 0.33 | 80 | planned | February |
| 7 | Meta retargeting holdout | — | 91 | 0.33 | 25 | planned | December |
| 8 | Declined applicants — installment at a partner | — | 21 | 0.33 | 40 | planned | January |
| 9 | Budget and CRM on paydays | +30 | 13 | 0.33 | 10 | backlog | — |
| 10 | Three messages in Meta (Taglish) | +57 | 4 | 0.33 | 40 | backlog | — |
| 11 | One-pass KYC | +271 | 4 | 0.33 | 200 | backlog | after Exp. 2 |
| 12 | TikTok: regional incrementality check | — | 0 | 1 | 0 | planned | December |
| 13 | Fix “Bring a Friend” | +167 | −2 | 0.33 | 40 | planned | January |
| 14 | “Your limit is waiting” to approved users | +40 | −10 | 0.33 | 40 | backlog | — |
| 15 | Meta optimizing for the “approved” event (CAPI) | +62 | −10 | 0.33 | 40 | backlog | — |
| 16 | One-screen sign-up | +144 | −12 | 0.33 | 120 | backlog | after Exp. 1 |
| 17 | ASA and Google brand switchback | — | −16 | 0.33 | 40 | planned | December |
| 18 | ASA incrementality test | — | −30 | 1 | 30 | planned | Dec 8–21 |
| 19 | Virtual card in onboarding | +60 | −39 | 0.3 | 80 | backlog | — |
| 20 | Short pre-filled application | +86 | −55 | 0.33 | 120 | backlog | — |
| 21 | **Exp. 1: check before install** | +60 | −56 | 0.33 | 80 | experiment | Dec 14 |
| 22 | ₱100 bonus for the first purchase | +80 | −100 | 0.33 | 100 | not taking | — |
| 23 | IT-BPM employers, 2 companies | +200 | −103 | 0.3 | 240 | awaiting data | February |
| 24 | TikTok creators | — | −120 | 0.3 | 120 | not taking | — |
| 25 | Own ambassadors, 120 stores | — | −720 | 0.3 | 720 | awaiting data | after the company answers |

The first 14 rows of the sheet “T2 All ideas” link to “T2 Backlog”; the 11 new ones are calculated on the sheet from “Economics” (rate B1 = 1.9%).

**Why these two experiments.** Exp. 2 — the credit-line offer to the own installment base — is #1 (≈₱744k): the own base is cheaper than any advertising, and the holdout shows the net uplift; answer ≈Feb 25, still within the quarter. Exp. 1 — the landing page before install — ranks low, #21 (≈−₱56k), but the task requires a pre-install test, and 45% of paid spend is lost before sign-up (slide 21). Budget decisions (#2–4) I make without an A/B test; rollback is through a reverse experiment. One-pass KYC is #11 (≈₱4k): the answer is valuable, but the 6-month horizon understates it (over 12 months on Go ≈₱0.4M), so it is the next test from the backlog, after Exp. 2.

**Caveat.** The offer to the base and checkout are at the lower bound of the slide 22 assumptions (base size, share at checkout). So they are not included in the ₱1.2–1.7M plan value.

**Plan value ≈₱1.2–1.7M** (point estimate ≈₱1.6M; with probabilities ×0.5 ≈₱0.3–0.5M; at 2.5% ≈₱1.5–2.2M). This is value, not cost: lines acquired over 6 months, each over 6 months of life, so revenue arrives up to 11 months ahead. Costs of tests and product work in the plan ≈₱0.5M (₱515k, excluding KYC from the backlog). The range comes from moloco: ₱395k if its customers are real and spend as in August (36 activations in 22 days of August with a 0.65 maturation adjustment — that is ≈78 lines a month, a line ≈₱1,200 over 6 months); ₱902k if it is attribution hijacking and the lines are worth nothing. At the point estimate (₱737k) the moloco pause is first among budget decisions; if the customers are real, it ranks below the reallocation to ASA (₱518k). Limit +50%: spend of lines aged 4 months and older (August, ₱39M) × 20% spend growth (my estimate) × (1.9% − losses on extra spend) ≈₱102k a month; installment for declined applicants is an expert estimate, not from data. I count the moloco savings at a monthly run rate: ₱120k over 22 days of August is ≈₱169k a month. For affiliates, moloco, ASA and Exp. 1 I subtract the cost per activation once: lost or new lines are taken at value without the cost per activation.

### 3-month plan (slide 23)

- **Budget, December:** affiliates halved and moloco paused — through reverse experiments; TikTok — incrementality check in some regions.
- **ASA:** incrementality test Dec 8–21; Dec 22 — first +20% step based on iOS installs, Jan 5 — confirmation by activations; then +40% in two +20% steps if the uplift is confirmed.
- **Meta and brand:** retargeting holdout and brand switchback; the Meta and brand step depends on the results.
- **Exp. 1:** landing page before the store, Android, Meta + PMax, 50/50 by click, from Dec 14; Feb 22 — rollout (Go) only at ≈+21% or more; final ≈Apr 20.
- **Exp. 2:** credit-line offer to the own installment base. Preparing the base and the offer Dec 8–Jan 16; wave 1 (20% of the base, 90/10) — first touch Jan 19; decision ≈Feb 25 (30 days + 7 to mature); on Go, wave 2 to the whole base from Mar 2, 10% holdout kept permanently.
- **Referrals:** review of the approval rule, new rule from Jan 15.
- **Product:** installment for declined applicants, limit +50%.
- **Jan 15:** if revenue is below 1.9% — −⅓ Meta Android and TikTok (through a reverse experiment, slide 50).

### Quarter goal (slide 24)

- One baseline for activations and money — the current run rate with moloco. July 3,246 activations − referral loss ≈330 a month (494 in July → ≈161 after Aug 10, adjusted for the immature window) + ≈78 moloco lines a month (36 activations in 22 days of August with a 0.65 maturation adjustment) = **≈2,990 a month, ≈96.5 a day, ≈8,680 a quarter** (90 days).
- Reallocation and moloco pause: −94 a month × 83 days (Dec 8–Feb 28) = −251. Referrals: recover half (167 a month) × probability 0.33 × 45 days (Jan 15–Feb 28) = +80.
- **Plan ≈8,500 activations (8,513): ≈2% below the current run rate with moloco (8,684), but ₱0.62M less spend over the quarter** (of which ₱0.45M is the moloco pause). Spend of the quarter's new lines in their first month of life +₱2.3M (≈₱0.04M revenue at 1.9%). If moloco is attribution hijacking and there are no lines behind it, the pause costs no activations: the plan of 8,495 is +0.5% to the run rate without moloco (8,457).
- **The goal is ≈10% below July.** The July run rate over a quarter is 3,246 / 31 × 90 ≈ 9,420. The difference: referrals approve less after Aug 10 (−≈970 over the quarter), moloco from August (+≈230), reallocation and moloco pause (−250), referral recovery (+80). Organic lost 32% of activations from March to July (there was a rebound in May–June, a June spike Jun 22–28); its further decline is built into the lower bound.
- **Corridor ≈7,770–8,920.** Lower bound: organic falls 5% a month from July (March → July it lost 32% of activations; −747 over the quarter), 8,513 − 747 ≈ 7,770. Upper ≈8,920 — only if the Risk team fully restores the referral rule (+480 instead of +80). More likely it is a fraud filter: referral installs are the same, approval fell on a single day. Then there is nothing to recover, and the upper bound is ≈8,500. I don't build the TikTok regional incrementality check into the goal. I don't build the growth levers (offer to the base, checkout, employers) into the goal: they are assumptions until the company's data. Exp. 1 has its effect after the quarter; Exp. 2 on Go gives ≈+1,000 a month only from March, and I don't build it into the 8,500 goal. I don't put the savings back into advertising.
- **Organic is the main threat to the goal** (56% of activations, installs a day March–May → July −20%). Action: by Dec 31 I break down the decline — the app store, brand search (−32% impressions), seasonality. If the cause is a brand cut, I bring back brand spend. The decline scenario is the lower bound of the corridor (−747).
- **The price of growth.** +10% to the goal (≈850 activations) through Meta Android at a next-customer price of ₱570 is ≈₱0.49M of advertising. The risk-adjusted value of these lines over 6 months of life ≈₱0.21M, net ≈−₱0.28M at 1.9%; over 12 months — around zero (Task 3, Question 1). I don't buy that kind of growth. I keep the ₱570 marginal CAC constant — an optimistic estimate: +850 activations is ≈+47% of the Meta Android budget, the price at that growth is higher, and the result is worse. The next Meta Android customer pays back risk-adjusted from ≈2.9% revenue on card spend; at 3% Meta pays back up to a CAC of ≈₱620, Google up to ≈₱550. From ≈3% the goal becomes a growth goal: I scale Meta and Google up to that price.
- Daily: if the run rate is below ≈89 activations a day two weeks in a row, I first look for the cause: organic, tracking, referrals. Activations over 2 weeks are not mature yet, so I also watch sign-ups and KYC. I add budget to ASA while the next customer is cheaper than ₱450, and to tests. I put money back into Meta Android only if revenue on card spend is ≥≈2.9%.
- Fallback plan: if revenue is below ≈1.9% — second step: I cut Meta Android and TikTok by another third (through a reverse experiment in some regions), keeping only ASA and brand. Why the ≈1.9% threshold: without risk Meta pays back from 1.75%, TikTok from 1.83%; at 1.75% both are ≈0.
- Quality in the goal: “good active lines” — active in month 3 with no FPD.

### Fact vs estimate

| What | Type | Reliability |
|---|---|---|
| Share of successful tests 8–33% | Kohavi et al., KDD 2022 | A |
| Cost per activation, line spend, FPD by channel, referral approval drop, moloco, iOS outage | task data | A |
| Effect of budget decisions in ₱ | calculation from Salmon data | B |
| Effect of tests and product ideas in ₱ | a hypothesis, which is what I am testing | C |
| Size of the own installment base, share at checkout and at employers | my assumption (growth levers, slides 22 and 25) | D |
| Revenue 1.9% of card spend | my assumption until the company answers: revenue before losses — revolving interest and a share of MDR (the merchant's fee for card payment); I subtract FPD separately, funding — not; benchmarks ≈1–2.5% are my estimate, the breakdown is at the start of the Doc | C |

### One-minute pitch

“For the first two weeks I run no experiments except the ASA incrementality test: I dig into the data and ask the company three questions — the main one about revenue per line. I look for growth not in reallocations but in big levers: the own installment base — a CRM offer, ≈+900–1,800 activations a month (this is Exp. 2, with a 10% holdout, decision ≈Feb 25), the line at checkout and fixing “Bring a Friend” (≈+170). In parallel — budget hygiene through reverse experiments: moloco paused, ₱55k from Meta Android to ASA, affiliates halved. I take ASA steps only after the incrementality test: on Dec 22 I decide on iOS installs, by Jan 5 I confirm on activations. I compare all 25 ideas in one currency: probability × effect over half a year − cost, at 1.9% revenue on spend and with channel risk. I take two tests: the offer to the own base — the most valuable idea on the list, and the landing page before install — around zero in money, but the task requires a pre-install test, and that is where the most expensive loss is. Plan value ≈₱1.2–1.7M (the range is moloco), ≈₱0.3–0.5M if all probabilities are halved; costs of tests and product work ≈₱0.5M. The quarter goal is ≈8,500 activations: ≈2% below the current run rate and 10% below July, but ₱0.62M less advertising; corridor ≈7,770–8,920. At 1.9% growth does not pay back over 6 months: +10% to the goal costs ≈−₱0.28M; from ≈3% revenue on spend I switch to growth. If revenue turns out below 1.9%, I cut Meta Android and TikTok by another third.”

### Sources

- Google Sheet “Salmon — deck calculations”: “T2 Backlog”, “T2 All ideas”, “T2 Plan”, “T2 Quarter goal”.
- Kohavi R., Deng A., Vermeer L. “A/B Testing Intuition Busters”. KDD 2022: https://www.researchgate.net/publication/361226478. Reliability A.

---

# Task 2. Questions 3–4 — experiments and prototype

Slides: main 26 (choice), 27 (Exp. 1), 28 (Exp. 2), details 32 (Exp. 1 plan), 33 (Exp. 2 plan), 34 (decision rules), 35 (prototype), 36 (what I don't do).

### How I think

1. **Two tests: the most expensive loss before entry and the most valuable backlog idea.** The most expensive points in the funnel:
   - before sign-up Salmon loses ≈₱360k of paid budget a month (out of ≈₱811k, March–July);
   - at KYC — ≈₱210k a month.

   The task requires one pre-install test, and that is also where the most expensive loss is — so Exp. 1 sits before install. I pick the second test by value: the credit-line offer to the own installment base is #1 of 25 in the backlog (≈₱744k over 6 months with probability 0.33 and a cost of ₱150k). Advertising is almost free, the design is clean — a random holdout, answer ≈Feb 25, still within the quarter. One-pass KYC is #11: the answer is valuable, but it costs more than the test and would not finish by Feb 28, so I launch it after Exp. 2. The full backlog of 25 ideas is on slide 25; why these two were chosen is in the section above.
2. **A pre-install check is the cheapest option.** The “check if you qualify” step on the website costs ₱80k. It runs on clicks Salmon already pays for and does not wait for the company's answer. Ambassadors also work before install, but cost 9 times more (₱720k) and wait for the answer about stores, so I keep them in the backlog. I don't take one-screen sign-up either: the gap with organic there is smaller (56% vs 62%), and at KYC it is 8 pp.
3. **The primary metric is the line, not the install or the application.** Intermediate steps are easy to “improve” by pushing the drop-off further down. So I look at whether the person got to a line they use. In Exp. 1 — activated lines per click. In Exp. 2 — opened lines per customer over 30 days across everyone assigned the offer (intention-to-treat), group B vs the holdout. Guardrail metrics stop me from buying growth at the cost of risk: in Exp. 1 — worse risk grades, fraud, later first payment default; in Exp. 2 — FPD of new lines, delinquency on the current installment, unsubscribes and complaints.
4. **I calculate the sample size before the start, and don't fit it afterwards.** Exp. 1 runs only on Android clicks that remain after the Dec 8 cuts: Meta Android after the cut (−16%) and Google PMax, ≈520 a day. To detect an effect from 15%, it needs 29k clicks per group, which is ≈105–113 days: enrollment from Dec 14 to ≈Apr 6, with 14 days to mature the final read is ≈Apr 20 (interim read: 56 + 14 days → ≈Feb 22). 113 days is based on average clicks and the March–August baseline (conservative); on July–August clicks (≈560 a day) it is ≈105, on the March–July baseline (2.7%) ≈106. PMax in the data has no OS split and the clicks are smoothed, so in the first week I count clicks with the redirector and recalculate the timeline. On day 56 — one interim read: early Go only at an effect of ≈+21% or more (O'Brien–Fleming boundary, z = 2.80 at half the sample) or a stop on guardrail metrics. Exp. 2: without the offer ≈1% of the base opens a line within 30 days (assumption, I'll measure it in the holdout). To detect +0.5 pp (1% → 1.5%) at α 5% and 80% power with a 90/10 split, it needs ≈3.6k in the holdout and ≈32.6k in group B. That is wave 1 = 20% of the base (≈36k of ≈180k). I expect ≈+3 pp, the Go threshold is 6 times lower — a large power margin. The Go, Iterate and Kill rules are also written down in advance (slide 34).
5. **Tests in money.** At the 1.9% risk-adjusted baseline Exp. 1 gives −₱56k over 6 months (new lines from the same clicks +₱12k a month minus the ₱80k cost). Exp. 2 gives ≈₱744k: probability 0.33 × 1,000 activations a month × ₱451 (value of an organic line without the cost per activation) × 6 − ₱150k. This is at the lower bound of the base-size assumption, so Exp. 2 is not included in the 8,500 goal or in the ₱1.2–1.7M plan value. The value of Exp. 1 is in the answer: on “yes” it gives ≈60 activations a month from the same clicks (520 × 30 × 2.5% × 15%). I also run Exp. 1 for the quality hypothesis: does the check filter out risky customers before install (approval and FPD in group B). Exp. 1 covers Meta Android and PMax — ≈38% of the paid budget: of the ₱360k lost before sign-up, ≈₱125k is on its traffic. Before Feb 28 the answer comes from Exp. 2 (≈Feb 25); the Exp. 1 final is ≈Apr 20. Exp. 1 covers Android (Mylene, Jerome); Paolo (iOS, ASA) — not, the iOS version comes after the test.
6. **The tests don't overlap.** Exp. 1 — new paid clicks, Exp. 2 — the own installment base. For the duration of the test I exclude the base from paid retargeting so the offer and the ads don't mix.
7. **The control must not see the promise of a check.** Both groups see the same web ad with a neutral creative and a shared redirector salmon.ph/go: group A goes to the store, group B to the check. Otherwise group A sees “check if you qualify” but lands in the store, and the test compares the wrong thing. I check the split every day (SRM) and don't change the channel mix during the test. If I bring back the Meta Android cut in February, the budget changes in both groups at once. In Exp. 2 the holdout gets the same as now (the general offer, the regular banner) — so the net uplift from the offer is visible.

### Exp. 2 — credit-line offer to the own installment base (slides 28, 33)

Decision on Dec 7: Exp. 2 is the offer to the base, not one-pass KYC (KYC is in the backlog, #11).

| What | How |
|---|---|
| Hypothesis | Customers who already bought on installment with Salmon in a partner store and pay on time will open a credit line more often if they get a personal offer (3 touches over 14 days) on top of the current general offer |
| Why this one | #1 in the backlog (≈₱744k over 6 months, probability 0.33, cost ₱150k); the biggest growth lever (slide 22: ≈+900–1,800 activations a month); advertising is almost free; clean holdout; answer before the end of the quarter |
| Who is in the test | Salmon installment customers over the last 6 months: ≥1 payment on time, no delinquency (DPD), no line, marketing consent or legitimate interest (NPC Circular 2023-07), not on the risk stop list. ≈180k is an assumption (≈30–60k purchases a month, lower bound); in Task 1 the whole base is ≈0.45M — over 12 months and without filters. I check the size in the first 2 weeks |
| Design | Randomization by customer ID, strata — store category and purchase month. 90% — offer (group B), 10% — holdout (general offer only). Wave 1 = 20% of the base; on Go wave 2 — the whole base, 10% holdout kept permanently |
| What group B gets | In-app push + SMS + in-app banner, 3 touches over 14 days, Taglish, unsubscribe in every message, SEC lender line. No “pre-approved” and no amount: “Puwede ka nang mag-apply sa Salmon Credit Line” + “Subject to approval”. The application is pre-filled from the installment profile: the customer has already passed KYC |
| Metrics | Primary: opened lines per customer within 30 days of the first touch, B vs holdout (ITT). Leading: offer click, applications. Guardrails: FPD of new lines no worse than organic +1 pp; delinquency on the current installment — no more than +0.5 pp; unsubscribes and complaints ≤ 0.5% |
| Sample size | ≈32.6k in B and ≈3.6k in the holdout detect +0.5 pp (1% → 1.5%), α 5%, 80% power. I expect ≈+3 pp (slide 22 assumption) |
| Timeline | Preparation Dec 8–Jan 16: base data and consents, risk filter, copy, tracking. Wave 1 — first touch Jan 19; 30 days + 7 to mature → decision ≈Feb 25; wave 2 — from Mar 2. Early stop: complaints > 1% or the FPD guardrail |
| Cost and value | ₱150k (CRM flow, SMS, tracking), no media beyond the plan. Value ≈₱744k over 6 months. I don't build it into the 8,500 quarter goal: on Go it is ≈+1,000 a month above the goal from March |

Sample size calculation — Spreadsheet, sheet “T2 Sample size”, rows 24–34; comparison of the two experiments — sheet “T2 Experiments” (column C — Exp. 2, column E — KYC from the backlog); row H02 on the sheet “T2 All ideas” — status “EXP. 2”.

### Decision rules (slide 34)

| | Exp. 1 — check before install | Exp. 2 — offer to the own base |
|---|---|---|
| Go — I roll out | Lower bound of the uplift in activated per click above zero, guardrails OK. Early Go on day 56 — from ≈+21% | Lower bound of the uplift above zero and uplift of +0.5 pp or more, guardrails OK: the whole base, 10% holdout kept permanently |
| Iterate — I rework | Estimate above zero but below 15%: I change the copy and the number of questions | Uplift above zero but below +0.5 pp: I change the copy, the channel, how the limit is shown |
| Kill — I close it | Estimate ≤ 0, a guardrail threshold breached, or worse approval in B; on FPD — stop at rollout | Uplift ≤ 0 or a guardrail breached: FPD, delinquency, complaints |
| When | Enrollment from Dec 14. Reads: 56 + 14 days → ≈Feb 22; 113 + 14 days → ≈Apr 20 | Wave 1 — Jan 19; decision ≈Feb 25; wave 2 — from Mar 2 |
| If traffic or the base is smaller | I don't lower the 15% threshold, I extend enrollment | I widen wave 1 to 40% of the base, I don't lower the threshold |
| Cost | ₱80k: the page and click_id matching | ₱150k: CRM flow, SMS and tracking |

Rollout of both has an auto-stop: FPD 1 pp worse than control — rollback.

### Exp. 2 risks and what I do

| Risk | What I do |
|---|---|
| Base size and consents are unknown | A question to the company in the first 2 weeks; if the base is smaller, I widen wave 1 to 40% and don't lower the threshold |
| They would have taken a line anyway (cannibalizing the general offer) | Hence the 10% holdout: it shows how many lines the base opens on its own and how many because of the offer |
| Over-indebtedness | Risk filter, only customers with no delinquency, limit by scoring; guardrails — FPD and installment delinquency |
| Data Privacy Act | Only marketing consent or legitimate interest (NPC Circular 2023-07), unsubscribe in every touch |
| Message fatigue | No more than 3 touches over 14 days; complaints > 1% — stop |
| Mixing with advertising | For the duration of the test I exclude the base from paid retargeting |

### Screen design

The screens are in the clickable prototype (link — slide 51). This is a candidate's concept, not official Salmon material.

- **salmon.ph style.** Dark top block (hero), coral #F04C54, pill buttons, short bold headlines. Taken from the website on Dec 6.
- **Language — Taglish**, like Skyro, Home Credit and GCash; legal lines in English.
- **One idea and one button per screen.** Answers by tapping options, a progress bar on top.
- **Trust in one line, not paragraphs:** “Hindi makakaapekto sa credit record mo ang pre-screening. May CIC check kapag nag-apply ka sa app.” I don't write “Walang CIC check” or “30 segundo”: CIC is checked at application, and I have not verified the response time.
- **The ad is neutral and the same for both groups.** No “Takot ma-reject?”: under Meta's rules an ad can't imply a person's financial situation. The ad text includes Salmon Finance, Inc., SEC Reg. and CA No. (per SEC MC 20).
- **A “not yet” screen with a reason.** No ID — I show where to get one. Under 21 — I just say thank you. No job and no income — one reminder, only with consent. I don't offer installment to people with no income, and I don't promise timelines like “in 60 days”. The “apply anyway” button is always there, except for “under 21”: scoring will certainly decline that application.
- **Consent and age.** The consent checkbox is empty; the person ticks it themselves (RA 10173, Sec. 3(b)). Age is sensitive personal information (Sec. 3(l)), so I ask a single threshold “21 taong gulang ka na ba?”, without the exact date. The answers and the result are not sent to pixels or Meta CAPI.
- **I don't show an example limit.** The screen shows only “yes” or “not yet”. So there is nothing to mistake for “pre-approved”.
- **Exp. 2: push, offer and a ready application.** The push is neutral, with no amount: “May bago para sa'yo sa Salmon app”. Offer screen: “Puwede ka nang mag-apply sa Salmon Credit Line”, the line “Subject to approval…”, the button “Tingnan ang detalye mo”. The application is pre-filled from the installment profile; consent to the CIC check is an empty checkbox the person ticks themselves. The holdout sees the regular banner. Unsubscribing from the offer takes one tap.
- **Legal text.** In the ad and on the landing page — the full block per SEC MC 20: lender and platform (OLP), SEC Reg., CA No., “registered with and regulated by the SEC” and complaint channels; the rate — via the link “Rates, EIR at terms”. Competitors do something similar: Atome has the block with SEC Reg. and CA in the footer, BillEase has a “Disclosures” link and regulator logos.

### What I added to the design for conversion

| Technique | Where | Why it works |
|---|---|---|
| A photo of a person instead of an abstraction; the same hero in the ad and on the landing page | Ad, landing page | Matching the ad message and the page reduces drop-off after the click. The photo is AI-generated (Figma, gpt-image) |
| The benefit as a number: “4 na tanong lang” instead of “0%”. There is no “0%” in the creative: without the EIR next to it, it is misleading, and RA 3765 and SEC MC 20 require rate disclosure. No NBA badge: there is no license for the mark | Landing page | The person sees how much effort is needed before the questions |
| Auto-advance after an answer, “Huling tanong na!” on the last question | Questions | Goal-gradient effect: people speed up closer to the finish (Kivetz, Urminsky, Zheng, 2006, Journal of Marketing Research) |
| 1.5 s of “Sinusuri ang sagot mo…” with checkmarks | Before the result | Shows which answers were taken into account. At launch the pause is no longer than the real check: fake “work” in lending feels like pressure |
| “Puwede kang mag-apply. Hindi pa ito approval” without confetti, the line “the decision comes after the check in the app”, a 4-step timeline, one button | “Yes” screen | Less choice means less drop-off; a celebration before scoring would read as “pre-approved”. On iOS I don't promise to save the answers: in Meta iOS without IDFA the click can't be matched, and in ASA a landing page can't be added |
| “Not yet” with a reason and a next step | “Not yet” screen | The person knows what to do and stays with the brand |
| A neutral push with no amount and no product name on the lock screen | Exp. 2, push | Doesn't reveal too much on the lock screen and doesn't sound like “pre-approved” |
| The application is pre-filled from the installment profile, one button “Tingnan ang detalye mo” | Exp. 2, offer and application | The customer doesn't need a new form or a new KYC: the main barrier is “I don't know I can get a line” (slide 12) |
| No more than 3 touches over 14 days, one-tap unsubscribe | Exp. 2, push, SMS, banner | The offer doesn't become annoying, and unsubscribes and complaints are visible as a guardrail metric |

The store mockup has no rating, download count or app size: I don't have that data. Animations turn off with the “reduce motion” setting.

### Backlog: one-pass KYC

Until Dec 7 this was Exp. 2. Now it is #11 in the backlog (≈₱4k over 6 months with probability 0.33, cost ₱200k, +271 activations a month, “after Exp. 2”). The idea: I show in advance which document will work (ePhilID and PRC ID are on the list), capture the photo automatically, save progress and send reminders with consent. Expectation: +10% to KYC → +8.5% activations, paid CAC ₱561 → ₱517. The answer is valuable (over 12 months on Go ≈₱0.4M), but it costs more than the test, and it would not finish by Feb 28: 56 days of enrollment + 14 to mature. So it is the next test after Exp. 2. The KYC screens stay in the prototype as a concept.

### Fact vs estimate

| What | Type | Reliability |
|---|---|---|
| Exp. 1 baselines: activated per click 2.5% and approved 3.2% (Android Meta and PMax, March–August) | Salmon data | A |
| Sample size and timeline | Formula calculation (sheet “T2 Sample size” in the Spreadsheet; Exp. 2 — rows 24–34) | A |
| Base size ≈180k and general-offer share 1% over 30 days (Exp. 2) | My assumption, I check it in the first 2 weeks and in the holdout | D |
| 28% abandon an application for fear of rejection (PH market; not measured at Salmon) | Consumer Pulse Q2 2026 | B |
| +15% activated lines per click (Exp. 1) | My estimate, no external benchmark | C |
| ≈+3 pp over the general offer (Exp. 2): ≈30–60k purchases a month × 3% ≈ +1,000 activations | My estimate (slide 22 assumption) | C |
| 38% abandoned an application because they lacked the right document (argument for KYC in the backlog) | Signicat 2022, Europe | B |
| +10% to KYC → +8.5% activations (KYC in the backlog) | My estimate | C |

Gap: I found no public study on how much a pre-install “check if you qualify” step raises approval. There are only product examples of such a check with no impact on credit history (soft check) at US banks, with no effect figures. So the corridor is wide: from −10 to +25%. The Go threshold is not below the detectable effect: Go only if the test detected growth; a smaller effect I call “below detectable”. For the offer to the base there is no Salmon data either: the pre-approved offer benchmark (4–6% / 15–20%, US) can't be carried over to PH, which is why I measure the effect with a holdout.

Open questions for the company: can Meta Android and PMax be sent to the web redirector, and how much of PMax is Android. If there are fewer than 520 clicks a day, I don't lower the 15% threshold, I extend the test. For Exp. 2 — the size of the installment base and marketing consents: the size of wave 1 depends on the answer.

### Slide 36. What I don't do

| I don't do | Why | Hypothesis and how I check it |
|---|---|---|
| Tests without a decision rule written down in advance | the result can be fitted after the fact | Go / Iterate / Kill are written down before the start |
| Priorities by eyeballed ICE scores | different people's scores can't be compared, money can | probability × effect × 6 months − cost, and the “probabilities halved” stress test |
| “Pre-approved” and an example limit before scoring | Salmon may not keep that promise; companies have been fined for it (FTC vs Credit Karma, 2022) | “check if you qualify” without a promise lifts applications — Exp. 1 |
| Rollout without an automatic stop on delinquency | bad customers can come along with growth | stop if FPD is 1 pp worse |
| In-store ambassadors now | ₱720k over 3 months, and the cost per store and the number of ambassadors are unknown | the point of sale gives cheap activations — a pilot in some stores after the company answers |
| Growing ASA by +40% at once | volume is limited by App Store search: each next customer costs more | incrementality test Dec 8–21, then +20% steps, stop if the next customer costs more than ₱450 |
| Experiment 1 on iOS | in ASA a landing page can't be put before the store; in Meta iOS the click can't be matched without IDFA | the message works in the App Store too — later a Custom Product Page in ASA |

### One-minute pitch

“I take two experiments. The first is before install: the task requires it, and that is where the most expensive loss is — 45% of paid spend is gone before sign-up. A person from an ad lands not in the store but on a salmon.ph page, answers four questions and sees whether they can apply. I split Android clicks 50/50 with one ad and a redirector and look at activated lines per click. To detect +15%, it needs 29 thousand clicks per group; after the cuts that is about 16 weeks; in week eight — an early decision if the effect is ≈+21% or more. In money it is around zero, but the answer decides whether to route all paid Android through the landing page, and shows whether the check filters out risky customers. The second is the credit-line offer to the own installment base, #1 of 25 ideas: ≈₱744 thousand over half a year at a cost of ₱150 thousand. These people have already passed KYC and pay Salmon on time; advertising is almost free. 90% get three touches over 14 days — push, SMS and a banner; 10% are the holdout: it shows how many lines the base would have opened anyway. Wave 1 — 20% of the base from Jan 19; I can detect an uplift from +0.5 pp, I expect about +3. Decision ≈Feb 25, still within the quarter. Guardrails — FPD, installment delinquency and unsubscribes. One-pass KYC is the next test from the backlog. The decision rules are written down before the start; rollout has an auto-stop on delinquency.”

### Sources

- Experiment numbers: sheets “T2 Experiments” and “T2 Sample size” of the Google Sheet; value at 1.9% risk-adjusted — tabs “T2 Backlog” and “T2 All ideas”. Reliability A–B.
- Signicat, “The Battle to Onboard 2022” (argument for KYC in the backlog): https://www.signicat.com/press-releases/the-battle-to-onboard-2022. Reliability B.
- TransUnion Consumer Pulse Q2 2026 (28% abandon an application for fear of rejection): https://www.transunion.ph/content/dam/transunion/ph/business/collateral/report/4467950-ph-cps-q2-26-rpr.pdf. Reliability B.
- FTC vs Credit Karma, 2022 (a “pre-approved” promise without approval found deceptive): https://consumer.ftc.gov/consumer-alerts/2022/09/ftc-orders-credit-karma-halt-deceptive-pre-approved-credit-offers. Reliability A.
- Kohavi, Deng, Vermeer, “A/B Testing Intuition Busters”, KDD 2022: https://www.researchgate.net/publication/361226478. Reliability A.
- NPC Circular 2023-07 (legitimate interest) — the basis for the offer to the base without separate consent; unsubscribe in every touch.
- Screens: clickable prototype (link — slide 51).

---

# Task 3. Question 1 — key findings

Slides: summary 37, main 38 (channel quality) and 39 (payback — chart), details 43 (five findings). Calculations: Spreadsheet, sheet “T3 Payback” (rate from “Economics”!B1 = 1.9%, scenario — D1 = 2.5%; channel risk in K, risk-adjusted result in M–O).

### Line payback over 6 months (March cohort)
| Channel | Line spend over 6 months | CAC | FPD per activation | No risk at 1.9% | **Risk-adjusted at 1.9%** | Risk-adjusted at 2.5% | Break-even no risk / risk-adjusted |
|---|---|---|---|---|---|---|---|
| ASA | ₱102k | ₱357 | ₱740 | +₱1,589 | **+₱849** | +₱1,463 | 0.35% / 1.07% |
| Google | ₱45k | ₱536 | ₱802 | +₱319 | **−₱483** | −₱212 | 1.19% / 2.97% |
| Meta | ₱35k | ₱605 | ₱416 | +₱52 | **−₱364** | −₱156 | 1.75% / 2.95% |
| TikTok | ₱26k | ₱477 | ₱678 | +₱17 | **−₱661** | −₱505 | 1.83% / 4.44% |
| Affiliates | ₱27k | ₱880 | ₱504 | −₱363 | **−₱867** | −₱704 | 3.23% / 5.09% |

**Finding (one statement):** risk-adjusted, only ASA pays back over 6 months. Google, Meta and TikTok come out around zero without risk and negative with full risk. Affiliates are negative at any market rate (1–2.5%).

**If the horizon is 12 months.** Spend in months 7–12 is my extrapolation: after month 5, active lines −10% a month, spend per active line as in month 6. Risk-adjusted at 1.9%: ASA +₱1,792, Google −₱179, Meta −₱72, TikTok −₱456, affiliates −₱665; risk-adjusted, Meta pays back from 2.04%, Google from 2.19%. Over 12 months Meta and Google are ≈−₱70…−180 — around zero, so I hold Meta rather than cut deeper; I check retention after month 6 before the decision. I don't change the goal or the decisions: the baseline is 6 months. Spreadsheet, “Economics”, rows 17–26.

### Channel decisions (the same on slides 38–42)
- ASA — grow in +20% steps, but first an incrementality test (switchback of non-brand keywords every other day, Dec 8–21, ≈₱30k). Decision on Dec 22 based on iOS installs and sign-ups, confirmation by activations ≈Jan 5. Rule set before the start: step up if the uplift is at least half of ASA volume; if it can't tell in 2 weeks, I extend to 4 weeks (details in the section “Task 2. Question 2”, item 3). A step up to +40% only if the uplift is confirmed.
- Google — hold, don't grow; check PMax delinquency and brand (switchback).
- Meta — don't grow. Android: move ₱55k to ASA. Hold iOS. Reason: Meta Android is 1.7–2 times more expensive than ASA on a like-for-like basis: average price ₱621 vs ₱357 (in July ₱736 vs ₱350, +61% since March), next customer ₱570 vs ₱292. The ASA next-customer estimate (₱292) is below the average: auto-bidding spends more on high-conversion days, and day of week doesn't explain it. So I base the decision on the average price and the incrementality test.
- TikTok — a working channel: I hold it, don't scale it, and check incrementality. Part of its effect may come through as untagged brand and organic, so the budget decision comes only after a reverse experiment: I reduce TikTok in some regions for 2–3 weeks and cut only if the overall result doesn't fall. Risk-adjusted, TikTok is worse than Meta (−₱661 vs −₱364 per line). I'm clarifying the platform's rules for an SEC-registered lender; I don't use creators.
- Affiliates — halve, keep the best: a reverse experiment — I switch off the worst half for a month. moloco — a 2-week pause as a reverse experiment plus an attribution audit: if organic and approved don't fall, I switch it off.
- Fallback plan: if revenue is below ≈1.9% — cut Meta Android and TikTok by another third (through a reverse experiment) and keep only ASA and brand. At 1.75% Meta and TikTok are ≈0 without risk, so the threshold is ≈1.9%. Upside: from ≈3%, risk-adjusted, Meta (up to a CAC of ≈₱620) and Google (up to ≈₱550) pay back — then the goal becomes a growth goal.

### Caveats
- Spend over 6 months is a single March cohort: TikTok 68 lines, affiliates 93, Google 150. It is a guide, not an exact number.
- FPD is only the first payment; full 30+ day losses are higher, but some FPD is paid later. The “risk-adjusted” column is conservative on FPD, but late defaults, funding and servicing are not subtracted in it.

### One-minute pitch
“I start with money. A paid activation costs from ₱357 in ASA to ₱880 at affiliates, and cheap doesn't mean good: TikTok approves 28% and 7% miss the first payment, ASA 2%, and ASA customers spend several times more. Revenue is not in the data, so I take 1.9% of card spend — my estimate of Salmon's revenue before losses: revolving interest and a share of MDR (the merchant's fee for card payment); benchmarks ≈1–2.5%. I subtract losses separately — the channel's unpaid first payments; I don't subtract funding. Then only ASA pays back over 6 months. Google, Meta and TikTok are around zero without risk and negative with full risk. Affiliates are negative at any market rate. So I scale ASA after the incrementality test (iOS installs — Dec 22, activations — by Jan 5), move part of Meta Android to ASA, halve affiliates through a reverse experiment, hold TikTok and check its incrementality. By July organic fell 20% — that is the main risk to the plan. And in the funnel I fix the entry point (Exp. 1); KYC with an 8 pp gap is the next test from the backlog.”

---

### Sources
- Task data Growth_Manager_Credit_Line_Task_Data.xlsx, all sheets; calculations — Spreadsheet, sheet “T3 Payback” (live formulas, the rate in a single cell). Reliability A.
- BSP FX rate, Table 12, monthly average (March 59.41 … August 61.33). A.
- BSP Circular 1242 (cap of 3% a month). A.
- CFPB, Consumer Credit Card Market Report 2025, fig. 50. A.
- PayMongo pricing (Dec 6, 2026). A; issuer share — estimate C.
- Card NPL 5.3% — BSP, H1 2026 report via Daily Tribune, Nov 8, 2026. B.



---

# Task 3. Question 2 — effective channels

Slides: 40 (main, campaign ranking), 44 (details, cost per activation by month — line chart), 45 (details, what the finding is based on). Calculations: Spreadsheet, sheet “T3 Campaigns” (rate from “Economics”!B1, payback at 2.5% — column W, decisions — column X).

### One-minute pitch
“The best campaign is ASA: every peso of advertising brings ₱106 of customer spend already in the first month, 3–7 times more than the rest, and gives ₱2 of revenue per ₱1 of advertising before risk; risk-adjusted, ASA pays back in month 3. Next come brand search and PMax. Brand may be taking credit for people who would have come anyway, and Google has high delinquency. I hold both: I check brand with a switchback, PMax with delinquency by campaign. Meta Android is a third of the budget, and the channel's price is up 61% since March, so I move part of the money to ASA. TikTok is cheap, but its customers spend little and miss payments more often: I hold it and check incrementality. Affiliates have the worst return, I halve them. ASA growth only after the incrementality test: iOS installs — Dec 22, activations — by Jan 5.”

---

### Sources

| Source | What was taken | Reliability |
|---|---|---|
| Growth_Manager_Credit_Line_Task_Data.xlsx (Cost, Funnel, Line Usage, FPD) | all campaign and channel figures | A (company data) |
| BSP, credit card rate cap of 3% a month | ceiling on the customer rate (not Salmon's revenue) | A |
| Industry estimates of MDR and issuer share (Philippines) | composition of the 2.5% rate | B–C |
| Kohavi et al., “Trustworthy Online Controlled Experiments” | holdout method for brand and retargeting | A |

---

# Task 3. Question 3 — where the money goes

Slides: 41 (main, campaign decisions), 46 (details, reallocation), 47 (details, what to dig into). Calculations: Spreadsheet, sheet “T3 Reallocation” (rate from “Economics”!B1; revenue at 2.5% — B16).

### One-minute pitch
“I decide not by the average customer price but by a rough estimate of the next customer's price and how much that customer spends. Right now that favors only ASA. But App Store search may cannibalize organic, so first I check incrementality: every other day I switch off non-brand keywords and watch iOS installs. If it's confirmed, I scale ASA in 20% steps with a ₱450 stop rule. I take the money from Meta Android, where the average price is up 61% since March and the next customer costs almost twice as much as in ASA (₱570 vs ₱292; on average 1.7 times), from the affiliates with the worst return, and from moloco. Every cut goes through a reverse experiment. I save ₱233 thousand a month, with 1% fewer paid customers than in July (6% fewer counting moloco) and ₱0.9 million more card spend. I keep the savings in reserve for checks and experiments rather than putting them back into advertising. I hold brand, retargeting and Google until I check them with a switchback, a holdout and delinquency by campaign.”

---

### Sources

| Source | What was taken | Reliability |
|---|---|---|
| Growth_Manager_Credit_Line_Task_Data.xlsx (Cost, Conversions, First Payment Defaults, Line Usage) | all figures | A (company data) |
| BSP monthly average USD/PHP rate  | converting spend to ₱ | A |
| 1.9% rate on spend (2.5% — scenario) | Task 3, Question 1 | C (estimate) |

---

# Task 3. Question 4 — what is unclear

Slides: 42 (main, what could change the findings), 48 (details, four open oddities), 49 (details, nine explained ones), 50 (what I don't do). Calculations: Spreadsheet, sheet “T3 Robustness” (rate from “Economics”!B1, channel risk in I, risk-adjusted result in J–L).

### One-minute pitch
“There are four open oddities in the data, and each one changes a decision. moloco is too good for its price. Cannibalizing organic is unlikely: organic did not dip after Aug 10. More likely it is a small sample (96 applications) and optimization for a late funnel event (activation). A pause is a cheap way to check, plus an attribution audit. moloco launched on Aug 10 — the day referral approval fell: by device ID I'll check whether moloco is hijacking the attribution of approved referrals. Unknown jumped in a step on Aug 6, 4 days before moloco: either a new source without a link, or Salmon is losing Meta attribution. Approval in “Bring a Friend” fell in a single day — I'm asking the Risk team: about 330 customers a month depend on the answer. And there is no revenue per line — I calculate at 1.9% with channel risk. Two findings barely depend on the rate: I halve affiliates at any rate, and I scale ASA if revenue is 1.1% or more. KYC is the next test from the backlog. The rest is conditional: if revenue is below 1.9%, I cut Meta Android and TikTok by another third and keep only ASA and brand.”

### Slide 50. What I don't do

The main rule: I switch nothing off completely without a test. An untested hypothesis I neither scale nor switch off — I hold it or pause it as a reverse experiment.

| I don't do | Why | Hypothesis and how I check it |
|---|---|---|
| Switch off Meta and TikTok completely | without risk at 1.9% they are around zero (+₱52 and +₱17 per line), with full risk negative; part of their effect may come through as brand and organic | without them brand and organic will fall; reverse experiment: I reduce Meta Android and TikTok in some regions for 2–3 weeks and cut only if the overall result doesn't fall |
| Grow ASA by +40% at once | incrementality is not proven: some customers would have found Salmon in the App Store anyway | incrementality test Dec 8–21, then +20% steps up to a customer price of ₱450 |
| Switch off brand and retargeting without a test | some customers would have come anyway, how many is unknown | reverse experiment: on/off days for brand and a 10% retargeting holdout |
| Close moloco permanently | approval 50% vs 33% and spend ×3.5 on 96 applications | reverse experiment: a 2-week pause; if organic and approved don't fall, I switch it off, plus an attribution audit |
| Judge channels by average price | a half-year average hides growth: Meta Android got 61% more expensive from March to July | price by month and the next customer's price |
| Take August as is | Unknown jumped in a step on Aug 6 from ≈85 to ≈270 installs a day, ≈330 from Aug 10 | clean March–July window, a question to the company |
| Look at CTR | CTR ≈1.2% for all campaigns: the data seem smoothed | I look at cost per click and per install |

---

### Sources

| Source | What was taken | Reliability |
|---|---|---|
| Growth_Manager_Credit_Line_Task_Data.xlsx, all 5 sheets | all figures | A (company data) |
| BSP USD/PHP rate, monthly average | converting spend to ₱ | A |
| 1.9% rate on spend (2.5% — scenario) | Task 3, Question 1 | C (estimate) |


---

# Appendix. Rules that ads and tests follow (slide 52)

| Rule | What it requires | Where it is covered in the deck |
|---|---|---|
| SEC MC 20 s.2026, Sec. 23 (MC 19 s.2019 repealed by MC 20 Sec. 32) | In ads: the name of the financing company and the platform, SEC Reg. No., C.A. No., “registered with and regulated by the SEC”, official complaint channels | Lender block in the ad and on the Experiment 1 landing page (slide 27) |
| MC 20 Sec. 20, 24; the Truth in Lending Act RA 3765 | Before confirmation: amount, monthly rate and effective interest rate (EIR), fees, schedule, term | “Rates” drawer with a sample rate and EIR in the prototype (slide 35); the full Disclosure Statement is in the Salmon app |
| SEC MC 14 s.2025 | Caps on rates and fees of financing companies for loans from Apr 1, 2026 | The sample rate on the landing page is within the cap; Salmon provides the real terms |
| Pre-scoring — credit assessment by the platform (MC 20) | Approval can't be promised before scoring; a limit only “subject to approval” | No “pre-approved” and no example limit (slides 32, 36); FTC vs Credit Karma, 2022 — an example of a penalty |
| Meta policy | Loans with a term of up to 90 days can't be advertised; 18+ targeting; no direct collection of personal data in ads | The message is “a line for shopping”, not “a 30-day loan” (slide 18); the sample rate is for 6 months |
| Google Ads policy | Financial Services Verification; personal loans: term from 61 days, the landing page shows the minimum and maximum term, APR, a cost example. Whether it applies to a line — I'll clarify | Experiment 1 landing page |
| TikTok policy (Financial Services, Sep 2026) | Consumer loans in PH are advertised by BSP-registered organizations; how this applies to an SEC-registered financing company or a group bank — I'll clarify | I hold TikTok and check incrementality; I'm clarifying the rules for an SEC-registered lender (slides 18, 50) |
| Data Privacy Act RA 10173, NPC Circular 2023-04 (consent) and 2022-02 (loans) | Notice at the time of collection; separate consent for each purpose, no pre-ticked boxes; biometrics notice; sending “approved” to Meta CAPI — only with consent | Two checkboxes on the landing page; landing page answers are not sent to pixels (slide 27); the offer to the base goes only to customers with marketing consent or under legitimate interest (NPC Circular 2023-07), unsubscribe in every touch (slide 28) |
| MC 20 Sec. 2(b) | An in-store booth is not a branch if it only gives access to the app and makes no decisions | Ambassadors — after the company answers (slides 26, 36) |
| SEC MC 18 s.2019 | Collection: no contact before 6:00 or after 22:00 without consent | Exp. 2 touches (push, SMS) — in the daytime |

Primary sources (pages as of Dec 6, 2026): SEC MC 20 s.2026 — https://www.sec.gov.ph/wp-content/uploads/2026/07/2026MC-No-20-S-of-2026-Lifting-the-Moratorium-on-Online-Lending-Platforms-2.pdf (full text also in RegAlert); SEC MC 14 s.2025 — NDV Law explainer: https://ndvlaw.com/ceilings-on-interest-rates-for-unsecured-loans-not-exceeding-p10000-an-explainer-on-the-recalibrated-ceilings-on-interest-rates-and-other-fees-charged-by-financing-companies-and-lending-companies-s/; RA 3765 — https://lawphil.net/statutes/repacts/ra1963/ra_3765_1963.html; RA 10173 — https://privacy.gov.ph/data-privacy-act/; NPC Circular 2023-04 — https://privacy.gov.ph/wp-content/uploads/2023/11/NPC-Circular-No.-2023-04_Guidelines-on-Consent_07Nov2023.pdf; NPC Circular 2022-02 — https://privacy.gov.ph/wp-content/uploads/2023/05/NPC-Circular-No.-2022-%E2%80%93-02-Amending-20-01-Loan-Related-Transactions.pdf; Meta policy — https://transparency.meta.com/policies/ad-standards/restricted-goods-services/financial-services; Google Ads — https://support.google.com/adspolicy/answer/2464998; TikTok Ads — https://ads.tiktok.com/help/article/tiktok-ads-policy-financial-services; FTC vs Credit Karma — https://consumer.ftc.gov/consumer-alerts/2022/09/ftc-orders-credit-karma-halt-deceptive-pre-approved-credit-offers. Source level — A, except the “I'll clarify” rows and the NDV Law explainer (C). The Meta rule on loan term is per Meta's help page; I'll recheck it before launch.

---

# Sources with links

Reliability level: A — primary source (regulator, company report, Salmon data); B — a major study or media citing a source; C — an industry review without a primary source; D — an indirect estimate. The same links are in the slide captions of the deck.

| Source | Link | Level |
|---|---|---|
| TransUnion Credit Perception Index 2026 (credit selection criteria) | https://www.transunion.ph/content/dam/transunion/ph/business/collateral/report/4651729-ph-cpi-prt.pdf | B |
| TransUnion Credit Perception Index 2025 | https://www.transunion.ph/content/dam/transunion/ph/business/collateral/report/credit-perception-index-report-2025.pdf | B |
| TransUnion Consumer Pulse Q2 2026 (why people abandon an application) | https://www.transunion.ph/content/dam/transunion/ph/business/collateral/report/4467950-ph-cps-q2-26-rpr.pdf | B |
| TransUnion Consumer Pulse Q2 2025 | https://www.transunion.ph/content/dam/transunion/ph/business/collateral/report/Consumer-Pulse-Q2-2025-Report.pdf | B |
| BSP Consumer Finance and Inclusion Survey 2025 | https://www.bsp.gov.ph/Inclusive%20Finance/Financial%20Inclusion%20Reports%20and%20Publications/2025/2025CFISreport.pdf | A |
| BSP Financial Inclusion Survey 2021 | https://www.bsp.gov.ph/Inclusive%20Finance/Financial%20Inclusion%20Reports%20and%20Publications/2021/2021FISToplineReport.pdf | A |
| BSP Financial Inclusion Dashboard 1Q2023 (pawnshops) | https://www.bsp.gov.ph/Media_And_Research/Financial%20Inclusion%20Dashboard/2023/FIDashboard_1Q2023.pdf | A |
| BSP Report on E-payments Measurement 2025 (QR Ph) | https://newsbytes.ph/wp-content/uploads/2026/08/2025_Report_on_E-payments_Measurement.pdf | A |
| World Bank Global Findex 2024, Philippines (microdata) | https://microdata.worldbank.org/catalog/7965 | A |
| CIBI / CIC: new borrowers and NPL (BusinessWorld, Nov 24, 2026) | https://bworldonline.com/banking-finance/2026/11/24/796379/consumer-npls-rise-as-fintechs-disburse-more-small-ticket-loans/ | B |
| Mynt / GCash: 7.8M active borrowers (InsiderPH) | https://insiderph.com/gcash-wallet-data-fueled-43-loan-surge-kept-defaults-in-check | B |
| PIDS DP 2026-01: middle class | https://pidswebs.pids.gov.ph/CDN/document/pidsdps2601.pdf | A |
| PSA OWS 2024: wages (BusinessWorld) | https://www.bworldonline.com/labor-and-management/2025/11/28/715107/phl-monthly-full-time-wage-averages-p21544/ | B |
| Home Credit PH: 13M+ customers | https://corporate.homecredit.ph/press-releases/future-focus | A |
| SkyroCredit at checkouts (TechNode, Nov 2026) | https://technode.global/2026/11/19/skyrocredit-partner-checkouts-philippines/ | B |
| BillEase Credit Line FAQ | https://billease.ph/faq/credit-line/ | A |
| GCash GGives | https://new.gcash.com/app/ggives/promos | A |
| Milieu Insight 2023: installment selection criteria (Philstar) | https://www.philstar.com/business/2024/01/22/2327478/more-pinoys-do-buy-now-pay-later-transactions | B, outdated |
| calculators.ph: bank card approval | https://calculators.ph/best-banks-credit-cards-philippines-2026/ | D |
| Meta Ad Library, Philippines | https://www.facebook.com/ads/library/ | A |
| Kohavi, Deng, Vermeer. A/B Testing Intuition Busters, KDD 2022 | https://www.researchgate.net/publication/361226478 | A |
| Lorikeet: KYC completion benchmarks | https://www.lorikeetcx.ai/articles/kyc-kyb-completion-rate | C |
| Signicat, The Battle to Onboard 2022 | https://www.signicat.com/press-releases/the-battle-to-onboard-2022 | B |
| FTC vs Credit Karma, 2022 (pre-approved) | https://consumer.ftc.gov/consumer-alerts/2022/09/ftc-orders-credit-karma-halt-deceptive-pre-approved-credit-offers | A |
| SEC MC No. 20 s.2026 (online lenders, disclosure) | https://www.sec.gov.ph/wp-content/uploads/2026/07/2026MC-No-20-S-of-2026-Lifting-the-Moratorium-on-Online-Lending-Platforms-2.pdf | A |
| SEC MC 14 s.2025: rate caps (NDV Law explainer) | https://ndvlaw.com/ceilings-on-interest-rates-for-unsecured-loans-not-exceeding-p10000-an-explainer-on-the-recalibrated-ceilings-on-interest-rates-and-other-fees-charged-by-financing-companies-and-lending-companies-s/ | C |
| RA 3765 Truth in Lending Act | https://lawphil.net/statutes/repacts/ra1963/ra_3765_1963.html | A |
| RA 10173 Data Privacy Act | https://privacy.gov.ph/data-privacy-act/ | A |
| NPC Circular 2023-04 (consent) | https://privacy.gov.ph/wp-content/uploads/2023/11/NPC-Circular-No.-2023-04_Guidelines-on-Consent_07Nov2023.pdf | A |
| NPC Circular 2022-02 (loans) | https://privacy.gov.ph/wp-content/uploads/2023/05/NPC-Circular-No.-2022-%E2%80%93-02-Amending-20-01-Loan-Related-Transactions.pdf | A |
| Meta: financial services advertising rules | https://transparency.meta.com/policies/ad-standards/restricted-goods-services/financial-services | A |
| Google Ads: Financial services | https://support.google.com/adspolicy/answer/2464998 | A |
| TikTok: financial services advertising rules | https://ads.tiktok.com/help/article/tiktok-ads-policy-financial-services | A, I'll recheck before launch |

Not linked in this list (named in the text, primary source in the Spreadsheet, sheets “T1 …”, “T2 Sources”, “FX rate”): BSP FX rate Table 12, BSP Circular 1242, CFPB Consumer Credit Card Market Report 2025, PayMongo pricing, Daily Tribune (card NPL), PSA LFS, IBPAP, JILPT, Schmitt–Skiera–Van den Bulte (2011), Kivetz–Urminsky–Zheng (2006), Kohavi et al. “Trustworthy Online Controlled Experiments”, salary sites Bossjob, Indeed, JobStreet.
