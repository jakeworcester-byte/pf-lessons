# Phase 3 Portfolio: Weekly Review Log

**Portfolio opened:** November 18, 2026 (fills about 10:04 AM CT)
**Total invested:** $500.00
**Structure:** 5 equal-weight positions ($100 each), buy-and-hold
**Experiment duration:** 6 months minimum (3-month review February 18, 2027; 6-month review May 18, 2027)
**Primary benchmark:** SPY baseline $730.13 (recorded at fill time). **Diagnostic benchmarks:** one sector ETF per position, locked at entry.
**Runs alongside Phase 2**, which keeps its own log (`Phase_2_Weekly_Review_Log.md`).

> This is an append-only log. One entry per weekly check-in. Corrections go in the current week's entry with a note, never as edits to an earlier one.

---

## Baseline and Rules

**The hypothesis.** Stocks chosen for company-specific earnings drivers, with no two sharing a main price driver and no single name dominating risk, can outperform SPY over 6 to 12 months, and will beat their own sector benchmarks more often than not.

- **Goal (portfolio level):** total return beats SPY over the evaluation period.
- **Diagnostic (position level):** at least 3 of 5 positions beat their locked sector benchmark, and each result can be explained by the company's own numbers.
- **Failure:** the portfolio trails SPY, or the result is explained by a shared factor (see "Known tilt") rather than by company results. If so, the honest conclusion is that company-specific picking adds nothing over indexing at this account size.
- **Who picked:** Claude, at Jake's choice. The result scores the selection method, not Jake's own picking.

**Lessons this phase was built on (from Phase 2).**
1. Equal dollars are not equal risk. In Phase 2, MU was 20% of the dollars and about 75% of the daily risk.
2. Labels hide shared drivers. CEG was labeled Energy but traded partly on AI sentiment (0.45 correlation with semiconductors before purchase).
3. Company-specific earnings drivers beat macro-sentiment names. LLY, LMT and MA beat their sectors; MU and CEG lagged.

**Pre-purchase risk check** (daily closes, March 2 to September 8, 2026; window misses the October AI selloff; no SPY daily data was available):

| | PGR | TJX | ISRG | NFLX | MSFT |
|---|---|---|---|---|---|
| Annualized volatility | 29% | 23% | 40% | 34% | 37% |
| Share of portfolio risk at $100 each | 12% | 11% | 30% | 24% | 24% |
| Correlation with SMH | -0.49 | -0.19 | -0.08 | -0.26 | 0.01 |

Average pairwise correlation 0.16 (Phase 2: -0.05). Volatility rule (half position above 2x the median): not triggered; ISRG is 1.4x.

**Known tilt.** The book leans against the AI trade: equal-weight correlation with SMH of -0.32. MSFT replaced WM to cut that from -0.47. If AI stocks rally hard, the book will likely trail SPY for factor reasons. Read the SPY result alongside the sector count before concluding anything about stock-picking.

**Entry note.** TJX was bought on its Q3 report day (November 18), after a rise, against Lesson 4 ("Check the earnings calendar before entry"). Recorded so the next entry checks the calendar first.

**Reporting rules for this phase.**
- Every weekly entry reports the SPY comparison and the sector scorecard, and says which one explains the week.
- Quarterly reviews report each position's share of portfolio risk and the book's correlation with SMH, from daily closes.
- Thesis-break criteria are in `thesis-criteria.md` (Phase 3 section). Status changes come from company facts only.

**Decision audit (passed on).** WM (most anti-AI name, redundant with PGR), ORLY (shares the auto-repair-cost driver with PGR; first alternate), COST (forward P/E about 46), BKNG (Q4 guide cut on Middle East disruption), VRTX (binary FDA date November 30, shrinking core franchise), GOOGL (search and YouTube missed, negative free cash flow; more moving parts than MSFT), chip and AI-power names (excluded by design).

---

## Holdings Reference

| Ticker | Company | Price driver | Shares | Entry Price | Cost Basis | Sector ETF |
|--------|---------|--------------|--------|-------------|------------|------------|
| PGR | Progressive | Auto insurance pricing vs. claims | 0.44135 | $226.58 | $100.00 | KIE |
| TJX | TJX Companies | Off-price retail, trade-down | 0.69834 | $143.20 | $100.00 | XRT |
| ISRG | Intuitive Surgical | Surgical procedure volumes | 0.23485 | $425.80 | $100.00 | IHI |
| NFLX | Netflix | Subscriptions, pricing, ads | 1.67538 | $59.69 | $100.00 | XLC |
| MSFT | Microsoft | Azure cloud growth | 0.19805 | $504.90 | $100.00 | IGV |

---

## Benchmark Baselines

| Benchmark | Role | Baseline | Source |
|-----------|------|----------|--------|
| SPY | Primary | $730.13 | Recorded by Jake at fill time, November 18 |
| KIE | PGR sector | $64.74 | November 18 close, stockanalysis.com, confirmed by Yahoo Finance (recorded in the Week 1 run) |
| XRT | TJX sector | $90.30 | November 18 close, stockanalysis.com, confirmed by Yahoo Finance (recorded in the Week 1 run) |
| IHI | ISRG sector | $56.89 | November 18 close, stockanalysis.com, confirmed by Yahoo Finance (recorded in the Week 1 run) |
| XLC | NFLX sector | $105.58 | November 18 close, stockanalysis.com, confirmed by Yahoo Finance (recorded in the Week 1 run) |
| IGV | MSFT sector | $96.94 | November 18 close, stockanalysis.com, confirmed by Yahoo Finance (recorded in the Week 1 run) |

*Sector baselines use the November 18 close because intraday ETF prices at the fill time were not captured. When recorded, the same values go in `tools/fetch_prices.py` (`PHASES[3]["sector_base"]`) and `phase3.html` (`SECTOR_BASE`).*

---

## Cumulative Performance Tracker

*Updated each week. All % changes measured from the November 18, 2026 fills.*

| Week | Date | Portfolio Value | Price % | Cum. Div. | Total Return % | SPY % | vs. SPY |
|------|------|----------------|---------|-----------|----------------|-------|---------|
| W1 | November 20, 2026 | $484.35 | -3.13% | $0.19 | -3.09% | -5.52% | +2.43pp |
| W2 | November 27, 2026 | $506.66 | +1.33% | $0.19 | +1.37% | -0.25% | +1.62pp |
| W3 | December 4, 2026 | $483.37 | -3.33% | $0.19 | -3.29% | -0.28% | -3.01pp |
| W4 | December 11, 2026 | $478.28 | -4.34% | $0.19 | -4.31% | -3.40% | -0.90pp |
| W5 | December 18, 2026 | $488.24 | -2.35% | $0.19 | -2.31% | -0.38% | -1.94pp |
| W6 | December 24, 2026 | $504.42 | +0.88% | $0.19 | +0.92% | +1.38% | -0.46pp |

---

## Position Performance by Week

| Week | Date | PGR | TJX | ISRG | NFLX | MSFT |
|------|------|-----|-----|------|------|------|
| W1 | November 20, 2026 | +2.12% | -2.50% | -6.28% | -4.96% | -4.04% |
| W2 | November 27, 2026 | +5.54% | +0.40% | +1.03% | +2.08% | -2.39% |
| W3 | December 4, 2026 | +1.14% | -3.05% | -0.98% | -2.86% | -10.87% |
| W4 | December 11, 2026 | -1.48% | -5.63% | -5.43% | +3.69% | -12.87% |
| W5 | December 18, 2026 | -0.22% | -2.23% | -1.95% | +3.08% | -10.45% |
| W6 | December 24, 2026 | +1.71% | -2.53% | +2.93% | +9.88% | -7.58% |

---

## Sector Scorecard by Week

*Each cell is the position's return minus its sector ETF's return since November 18, in percentage points. "Beaten" counts positions ahead of their sector.*

| Week | Date | PGR vs KIE | TJX vs XRT | ISRG vs IHI | NFLX vs XLC | MSFT vs IGV | Beaten |
|------|------|------------|------------|-------------|-------------|-------------|--------|
| W1 | November 20, 2026 | +3.16pp | +1.72pp | -3.63pp | +0.30pp | +1.41pp | 4 of 5 |
| W2 | November 27, 2026 | +3.15pp | -0.03pp | -0.76pp | +0.28pp | -3.00pp | 2 of 5 |
| W3 | December 4, 2026 | +1.34pp | -0.01pp | -0.75pp | -5.19pp | -14.98pp | 1 of 5 |
| W4 | December 11, 2026 | +5.10pp | -1.03pp | -3.11pp | -1.43pp | -13.03pp | 1 of 5 |
| W5 | December 18, 2026 | +6.00pp | +2.56pp | -0.48pp | -4.88pp | -18.17pp | 2 of 5 |
| W6 | December 24, 2026 | +5.94pp | +3.47pp | +1.74pp | -1.91pp | -15.76pp | 3 of 5 |

---

## Dividend Ledger

*Append-only. A dividend counts when the ex-dividend date falls on or after entry (November 18, 2026) and the position is held.*

| Ex-Div Date | Ticker | $/Share | Shares | Dividend Earned | Status |
|-------------|--------|---------|--------|-----------------|--------|
| November 19, 2026 | MSFT | $0.98 | 0.19805 | $0.19 | Earned (bought November 18, held through ex-date). first Phase 3 dividend |
| **Total to date** | | | | **$0.19** | |

**Upcoming / expected** (confirm dates and amounts before booking):
- TJX, MSFT and PGR pay quarterly dividends; PGR also pays an annual variable dividend, usually declared in December. ISRG and NFLX pay none.
- MSFT: **Nov 19, 2026 ex-div earned** ($0.98, record Nov 19, pay Dec 10, per stockanalysis.com and Microsoft's September 15 release), added in W1: +$0.1941, cumulative $0.00 to $0.1941. Next quarterly ex-div ~Feb 2027.
- TJX: last ex-div was November 12, 2026 ($0.48), before entry, so not earned. Next ~Feb 2027.
- PGR: last quarterly ex-div October 1, 2026 ($0.10); next quarterly ~early January 2027. Watch for the annual variable dividend declaration in December.
- W2: no ex-dividend date fell between November 21 and November 27.
- W3: no ex-dividend date fell between November 30 and December 4. MSFT's next ex-date is February 18, 2027 ($0.98, stockanalysis.com).
- W4: no ex-dividend date fell between December 7 and December 11.
- PGR: on December 4 the board declared a **$10.00 annual dividend** and a **$0.25 quarterly dividend** (up 150% from $0.10), both payable January 14, 2027, to holders of record January 7, 2027 (company release, December 7). Together $10.25 per share, about $4.52 on 0.44135 shares, in the week ending January 8 if the ex-date matches the record date. Confirm the ex-date before booking. The board plans to keep $0.25 quarterly through 2027.
- W5: no ex-dividend date fell between December 14 and December 18.
- W6: no ex-dividend date fell between December 21 and December 24.

---

## Weekly Entries

### Week 1: November 20, 2026

*Portfolio is 2 days old (fills November 18 at about 10:04 AM CT, then two full sessions). All prices are Finnhub quotes stamped November 20, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent. Sector ETF baselines were recorded this run: November 18 closes from stockanalysis.com, each confirmed against Yahoo Finance.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $231.39 | $102.12 | +$2.12 | +$0.00 | +$2.12 | +2.12% | KIE -1.03% | +3.16pp |
| TJX | $143.20 | $139.62 | $97.50 | -$2.50 | +$0.00 | -$2.50 | -2.50% | XRT -4.22% | +1.72pp |
| ISRG | $425.80 | $399.05 | $93.72 | -$6.28 | +$0.00 | -$6.28 | -6.28% | IHI -2.65% | -3.63pp |
| NFLX | $59.69 | $56.73 | $95.04 | -$4.96 | +$0.00 | -$4.96 | -4.96% | XLC -5.26% | +0.30pp |
| MSFT | $504.90 | $484.52 | $95.96 | -$4.04 | +$0.19 | -$3.85 | -3.85% | IGV -5.45% | +1.41pp |
| **Total** | | | **$484.35** | **-$15.65** | **+$0.19** | **-$15.46** | **-3.09%** | | **4 of 5** |

*Price-only return -3.13%; total return **-3.09%**. "vs. Sector" compares price returns, matching the dashboard. First ex-dividend: MSFT $0.98 on November 19, +$0.1941 on 0.19805 shares (bought November 18, so held on the ex-date). Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $689.81 = **-5.52%**
- Portfolio (total return) vs. SPY: **+2.43 pp ahead**
- Sector scorecard: **4 of 5** positions ahead of their sector ETF; ISRG is the miss.

*The known AI tilt explains the week. SMH fell 12.94% from the November 18 close, and on November 20, when it fell 10.60%, the book lost 1.38% against SPY's 3.64%. Two sessions say nothing yet about stock picking.*

#### The Week's One Fact

**On November 20, when SMH fell 10.60% and SPY 3.64%, the book lost only $6.77 (1.38%), and PGR and TJX rose.** That one day supplies about 2.3 of the book's 2.43-point lead over SPY. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (+2.12% since entry).** Largest move: +0.83% from the fill to the November 18 close. That morning Progressive reported October: net premiums written +1%, combined ratio 91.2 against 89.7 a year earlier, policies in force +6% (SEC 8-K). The stock closed down 2.64% on the day but above our fill. It then rose 0.65% and 0.62% while KIE fell, so this was company-specific, not the sector.

**TJX (-2.50% since entry).** Largest move: -2.03% from the fill to the November 18 close. Bought on its Q3 report day after the open jump: comps +4%, adjusted EPS $1.34 in line, full-year comp guide raised to 4%, Q4 EPS guide lowered on tariff-refund compensation accruals (company release). Ross rose 3.3% and Burlington 5.5% that day (Trefis). TJX then held flat while XRT fell 4.2%. The entry-note risk cost 2.03 points.

**ISRG (-6.28% since entry).** Largest move: -3.26% on November 19, when IHI fell 1.51%. Reports cite a break below the 200-day moving average, valuation, and small planned insider sales (TradingKey, MarketBeat); no company news found. It fell 1.92% on November 20 with IHI down 1.16%. It fell more than twice as far as its sector without news, the one scorecard miss; two sessions is noise, not a thesis question.

**NFLX (-4.96% since entry).** Largest move: -2.96% on November 20, with XLC down 2.66%. It set multi-year lows this week, still weighed by the Q3 cut of the ad-revenue outlook to $2.7B and a Wells Fargo downgrade to Underweight (FX Leaders, Benzinga; downgrade date not confirmed). It moved with XLC on both days and finished 0.30 points ahead of it. No new company news.

**MSFT (-4.04% price since entry).** Largest move: -2.77% on November 20, when IGV fell 4.62% and SMH 10.60%. Reports tie it to the broad AI unwind and to Microsoft's warning that a proposed FCC ban on new Chinese optical transceiver models could slow data-center buildout (IBTimes, Traders Union). It fell with software, less than IGV. First dividend earned: $0.98 per share, ex-date November 19.

#### Macro Context

Shared with Phase 2's Week 28 entry. The book's two sessions were the end of a five-day AI selloff. Nvidia beat on November 17 but closed down about 3% on November 18 (Investing.com). On November 19 the S&P 500 fell 2.02% as an early rally on Anthropic's first trading day faded (CNBC). On November 20 Reuters reported an SEC probe of Nvidia's accounting; the Nasdaq fell 5.28%, the S&P 500 3.7%, and the S&P 500 and Dow closed in correction (UPI). The 10-year yield fell to about 4.92%, and markets price about a 92% chance of a December hike (CNBC). SMH moved more than 2% on both days. On November 19 PGR rose against it; on November 20 PGR and TJX did.

#### Lesson: None This Week

The book is two sessions old, and its first move was the AI tilt it was built with. Nothing new.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | October: policies in force +6%, combined ratio 91.2, still profitable underwriting. Premium growth slow at +1%. Rose while KIE fell. |
| TJX | ✅ Intact | Q3 comps +4%, full-year comp guide raised to 4%; Q4 EPS guide lowered on tariff-refund accruals. Held while XRT fell 4.2%. |
| ISRG | ✅ Intact | Fell 3.63 points behind IHI with no company news. No procedure, pricing or reimbursement change reported. Q4 report around January 28. |
| NFLX | ✅ Intact | Multi-year low on the ad-outlook cut and a downgrade, no new company news. Moved with XLC. |
| MSFT | ✅ Intact | Fell with software in the AI selloff, less than IGV. Azure facts unchanged since Q1 (+48%). First dividend earned. |

#### Things to Watch Next Week
- **AI tilt.** If chips rebound, expect the book to give back some of its SPY lead for factor reasons, not company ones.
- **ISRG.** Whether the gap to IHI keeps widening without company news.
- **MSFT.** Any FCC action on Chinese optical transceivers, and Nvidia SEC probe news that changes hyperscaler capex.
- **PGR.** November results in mid-December, and the annual variable dividend, usually declared in December.
- **Fed meeting December 8 and 9.** A hike is about 92% priced; higher rates help PGR's investment income.
- **Thanksgiving.** Markets close November 26 and close early November 27, so W2 uses the November 27 close.

---

*Next check-in: ~November 27, 2026 (Week 2). Thanksgiving November 26, Fed meeting December 8 and 9, PGR November results mid-December.*

### Week 2: November 27, 2026

*Portfolio is 9 days old. All prices are Finnhub quotes stamped November 27, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent. Markets were closed November 26 for Thanksgiving, and November 27 was a shortened session that closed at 1 p.m. ET.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $239.14 | $105.54 | +$5.54 | +$0.00 | +$5.54 | +5.54% | KIE +2.39% | +3.15pp |
| TJX | $143.20 | $143.77 | $100.40 | +$0.40 | +$0.00 | +$0.40 | +0.40% | XRT +0.43% | -0.03pp |
| ISRG | $425.80 | $430.18 | $101.03 | +$1.03 | +$0.00 | +$1.03 | +1.03% | IHI +1.79% | -0.76pp |
| NFLX | $59.69 | $60.93 | $102.08 | +$2.08 | +$0.00 | +$2.08 | +2.08% | XLC +1.80% | +0.28pp |
| MSFT | $504.90 | $492.85 | $97.61 | -$2.39 | +$0.19 | -$2.20 | -2.20% | IGV +0.61% | -3.00pp |
| **Total** | | | **$506.66** | **+$6.66** | **+$0.19** | **+$6.86** | **+1.37%** | | **2 of 5** |

*Price-only return +1.33%; total return **+1.37%**, up 4.46 points from W1's -3.09%. "vs. Sector" compares price returns, matching the dashboard. No new ex-dividend this week. Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $728.32 = **-0.25%** (+5.58% on the week)
- Portfolio (total return) vs. SPY: **+1.62 pp ahead**
- Sector scorecard: **2 of 5** positions ahead of their sector ETF (PGR, NFLX), down from 4 of 5. TJX is 0.03 points behind XRT.

*The known AI tilt explains the week. SMH rose 10.00% and the book gained 4.61% of its value against SPY's 5.58%, so the SPY lead narrowed 0.81 points. The sector count fell because TJX and MSFT lagged their ETFs in the rebound, not on company news.*

#### The Week's One Fact

**On November 23, when SMH rose 15.03% and SPY 4.71%, the book gained only $7.20 (1.49%); on November 24, when SMH fell 7.26%, it gained $11.86 (2.41%) while SPY slipped 0.49%.** Those two days are the tilt working in both directions. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (+3.35% WoW, +5.54% since entry).** Largest move: +2.31% on November 24, when KIE rose 1.24%, Allstate 1.93% and Travelers 1.56% as money rotated into steadier sectors. It rose with insurers on the week (KIE +3.46%) and finished 0.11 points behind its ETF for the week, still 3.15 ahead since entry. No company news; November results come in mid-December.

**TJX (+2.97% WoW, +0.40% since entry).** Largest move: +3.31% on November 24, the day Burlington reported Q3: adjusted EPS $1.73 above estimates, revenue and comps (+1%) short, full-year outlook cut, stock up about 8% (Seeking Alpha). Ross rose 4.21% and Burlington 3.90% that day, so this was the group. TJX fell 1.59% on November 27 while XRT rose 1.15%; no cause found (no company news, Ross +0.43%, the wraps name none).

**ISRG (+7.80% WoW, +1.03% since entry).** Largest move: +4.38% on November 24, when health care led the market (XLV +2.95%, IHI +1.72%, Stryker +2.51%) on a rotation out of chips (Kalkine). Medtronic fell 4.56% on its own report that day, so no medtech read-through. It also rose 4.31% on November 23 with IHI up 2.04%. The gap to IHI narrowed from 3.63 to 0.76 points. No company news; the $450M hospital antitrust settlement was charged in Q3.

**NFLX (+7.40% WoW, +2.08% since entry).** Largest move: +2.56% on November 27, with XLC up 1.99%; Disney and Spotify also rose all four sessions (Disney +7.85%, Spotify +7.51% on the week). It rebounded from a multi-year low with communication stocks and matched XLC's 7.45% on the week. No company news confirmed; one report ties the bounce to an NFL broadcast, which could not be verified.

**MSFT (+1.72% WoW, -2.39% price since entry).** Largest move: +1.65% on November 23, when IGV rose 3.93%. It fell 1.25% on November 25, recovering from about -3% intraday on backlash to its response to the November 12 and 13 cloud outage, the hot core PCE and tariffs (Investing.com, Benzinga). It trailed IGV by 4.68 points on the week but moved with Alphabet (+3.65%) and Amazon (+2.96%): megacaps lagged smaller software in the rebound.

#### Macro Context

Shared with Phase 2's Week 29 entry. Nvidia reinstated Huang on November 23 (Nvidia 8-K); Nvidia rose 31.48% and the S&P 500 4.7%, its best day since April 2025 (Fox Business). On November 24 Nvidia fell 5.86% and health care led; on November 25 October core PCE came in at 3.3% year over year against 3.2% expected, and the 10-year yield fell to about 4.81% to 4.85% (sources differ). A December hike is fully priced (CME FedWatch). The S&P 500 rose 5.60% on the week (TradingKey). SMH moved more than 2% on three days: November 23 (+15.03%, book +1.49% against SPY +4.71%), November 24 (-7.26%, book +2.41% against SPY -0.49%), and November 27 (+4.17%, book +0.48% against SPY +1.62%). The book moved against SMH on November 24 and lagged SPY on both up days.

#### Lesson: None This Week

The book trailed a chip-led rebound and outran SPY on the chip down day, which is the known tilt written into the baseline. Nothing new.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | Rose with insurers on rotation. No company news. October facts stand: policies in force +6%, combined ratio 91.2. November results mid-December. |
| TJX | ✅ Intact | Rose with Ross and Burlington on Burlington's report. No company news. Q3 comps +4% and the raised full-year comp guide stand. |
| ISRG | ✅ Intact | Rose with health care; the gap to IHI narrowed to 0.76 points. No procedure, pricing or reimbursement change reported. |
| NFLX | ✅ Intact | Rebounded with XLC from a multi-year low. No new company news. |
| MSFT | ✅ Intact | Lagged IGV with the megacaps; outage backlash weighed November 25. Azure facts unchanged since Q1 (+48%). |

#### Things to Watch Next Week
- **AI tilt.** Nvidia's SEC and DOJ probes and any hyperscaler capex change. A chip rally costs this book SPY ground for factor reasons.
- **MSFT.** Whether the gap to IGV keeps widening, and any further fallout from the November cloud outage.
- **TJX.** Holiday-season traffic reads after Black Friday.
- **PGR.** November results in mid-December, and the annual variable dividend, usually declared in December.
- **Fed meeting December 8 and 9.** A hike is fully priced; higher rates help PGR's investment income.

---

*Next check-in: ~December 4, 2026 (Week 3). Fed meeting December 8 and 9, PGR November results mid-December.*

### Week 3: December 4, 2026

*Portfolio is 16 days old. All prices are Finnhub quotes stamped December 4, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $229.16 | $101.14 | +$1.14 | +$0.00 | +$1.14 | +1.14% | KIE -0.20% | +1.34pp |
| TJX | $143.20 | $138.83 | $96.95 | -$3.05 | +$0.00 | -$3.05 | -3.05% | XRT -3.05% | -0.01pp |
| ISRG | $425.80 | $421.63 | $99.02 | -$0.98 | +$0.00 | -$0.98 | -0.98% | IHI -0.23% | -0.75pp |
| NFLX | $59.69 | $57.98 | $97.14 | -$2.86 | +$0.00 | -$2.86 | -2.86% | XLC +2.32% | -5.19pp |
| MSFT | $504.90 | $450.00 | $89.12 | -$10.88 | +$0.19 | -$10.69 | -10.69% | IGV +4.11% | -14.98pp |
| **Total** | | | **$483.37** | **-$16.63** | **+$0.19** | **-$16.43** | **-3.29%** | | **1 of 5** |

*Price-only return -3.33%; total return **-3.29%**, down 4.66 points from W2's +1.37%. "vs. Sector" compares price returns, matching the dashboard. No new ex-dividend this week. Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $728.08 = **-0.28%** (-0.03% on the week)
- Portfolio (total return) vs. SPY: **-3.01 pp behind**
- Sector scorecard: **1 of 5** positions ahead of their sector ETF (PGR), down from 2 of 5. TJX is 0.01 points behind XRT.

*Two things explain the week. The known AI tilt explains November 30 and December 1, when chips rallied and the book fell. MSFT explains the sector count: it fell 8.69% while IGV rose 3.48%, on OpenAI and AI-spending worries, the opposite of the tilt.*

#### The Week's One Fact

**On November 30 and December 1, when SMH rose 2.08% and 3.99% and SPY 0.63% and 0.84%, the book lost $17.25 (3.40%), three quarters of its $23.29 weekly loss.** MSFT alone lost $8.49 on the week. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (-4.17% WoW, +1.14% since entry).** Largest move: -3.13% on November 30, after Morgan Stanley cut it to Underweight with a $200 target from $235, citing slowing growth, more competition and a peaking auto insurance cycle (GuruFocus, Kalkine). KIE fell 1.27% and Allstate 2.41% that day. It fell 2.20% on December 1 with KIE down 1.02%. A downgrade is an analyst view, not a company fact. Still the only position ahead of its sector.

**TJX (-3.44% WoW, -3.05% since entry).** Largest move: -3.49% on November 30, with Ross down 3.43% and Burlington 4.97% as off-price retailers fell after Thanksgiving weekend; reports cite rotation into online names on a record Cyber Monday and holiday promotion worries (TradingKey, AAII). No company news. TJX then rose three straight sessions while Ross fell all five. It is even with XRT since entry. Barclays kept its Buy rating, target $186.

**ISRG (-1.99% WoW, -0.98% since entry).** Largest move: -2.88% on December 1, with Stryker down 3.43%, Medtronic 1.72% and IHI 1.24%; no company news found. It fell with medtech and matched IHI on the week, both -1.99%. The gap to IHI is 0.75 points, unchanged from W2.

**NFLX (-4.84% WoW, -2.86% since entry).** Largest move: -3.01% on December 4, while XLC fell 0.55%, Disney rose 0.06% and Spotify 0.10%, so it moved alone. No company cause found: checked company news, Disney, Spotify, XLC and the market wraps, which name only the Nasdaq selloff and valuation debate (TradingKey, MarketBeat). A settlement with DivX over patents is not material. Now 5.19 points behind XLC and near its 52-week low.

**MSFT (-8.69% WoW, -10.87% price since entry).** Largest move: -3.66% on December 4, after the Wall Street Journal reported that OpenAI fell short of its Q4 revenue targets; Oracle fell 9.44% and Nvidia 7.81% (Motley Fool, Benzinga). It fell 1.98% on December 3 after an NSA warning that AI threatens encryption (CNBC via Gotrade), and 2.41% on December 1. IGV rose 3.48% on the week, so this is Microsoft's OpenAI exposure, not software.

#### Macro Context

Shared with Phase 2's Week 30 entry. On December 4 the Wall Street Journal reported OpenAI short of its Q4 revenue targets and Nvidia said its 10-Q would be late; Nvidia fell 7.81% and the S&P 500 about 1.5% (Motley Fool). November payrolls fell 6,000 against about 86,000 expected, and the 10-year yield fell to about 5.02% after topping 5% on December 1 (CNBC). A December 9 hike is more than 94% priced. SMH moved more than 2% on all five days: November 30 (+2.08%, book -1.41% against SPY +0.63%), December 1 (+3.99%, book -2.02% against SPY +0.84%), December 2 (-2.51%, book +0.25% against SPY -0.03%), December 3 (+3.02%, book -0.56% against SPY +0.04%), and December 4 (-6.05%, book -0.93% against SPY -1.50%). The book moved against SMH on the first four days. On December 4 MSFT fell with the AI names.

#### Lesson: None This Week

The book fell while chips rallied, which is the known tilt, and PGR's drop came from an analyst downgrade, not company results. Three weeks is too short to say more about MSFT.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | Morgan Stanley's downgrade is an opinion; no combined ratio, policy count or reserve change. October facts stand. November results mid-December. |
| TJX | ✅ Intact | Fell with Ross and Burlington after Thanksgiving weekend; no company news. Q3 comps +4% and the raised comp guide stand. |
| ISRG | ✅ Intact | Fell with medtech and matched IHI on the week. No procedure, pricing or reimbursement change reported. |
| NFLX | ✅ Intact | Near its 52-week low with no company news. Memberships and revenue facts unchanged since Q3; Q4 report in January. |
| MSFT | ✅ Intact | Fell on OpenAI growth worries and the AI selloff. Azure (+48% in FY Q1) and backlog unchanged; an AI-spending scare is not a break criterion. |

#### Things to Watch Next Week
- **MSFT and OpenAI.** Any confirmation of OpenAI's revenue shortfall or a change in Microsoft's AI spending. Azure and backlog, not the price, are the break test.
- **AI tilt.** Nvidia's delayed 10-Q. A chip rally costs this book SPY ground for factor reasons.
- **Fed meeting December 8 and 9.** A hike is more than 94% priced; higher rates help PGR's investment income.
- **PGR.** November results mid-December, and the annual variable dividend, usually declared in December.
- **TJX.** Holiday-season traffic reads.

---

*Next check-in: ~December 11, 2026 (Week 4). Fed meeting December 8 and 9, PGR November results mid-December.*

### Week 4: December 11, 2026

*Portfolio is 23 days old. All prices are Finnhub quotes stamped December 11, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $223.23 | $98.52 | -$1.48 | +$0.00 | -$1.48 | -1.48% | KIE -6.58% | +5.10pp |
| TJX | $143.20 | $135.14 | $94.37 | -$5.63 | +$0.00 | -$5.63 | -5.63% | XRT -4.60% | -1.03pp |
| ISRG | $425.80 | $402.67 | $94.57 | -$5.43 | +$0.00 | -$5.43 | -5.43% | IHI -2.32% | -3.11pp |
| NFLX | $59.69 | $61.89 | $103.69 | +$3.69 | +$0.00 | +$3.69 | +3.69% | XLC +5.11% | -1.43pp |
| MSFT | $504.90 | $439.91 | $87.12 | -$12.88 | +$0.19 | -$12.69 | -12.69% | IGV +0.15% | -13.03pp |
| **Total** | | | **$478.28** | **-$21.72** | **+$0.19** | **-$21.53** | **-4.31%** | | **1 of 5** |

*Price-only return -4.34%; total return **-4.31%**, down 1.02 points from W3's -3.29%. "vs. Sector" compares price returns, matching the dashboard. No new ex-dividend this week; Progressive declared $10.25 per share in dividends with a January 7 record date (see the Dividend Ledger). Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $705.29 = **-3.40%** (-3.13% on the week)
- Portfolio (total return) vs. SPY: **-0.90 pp behind**
- Sector scorecard: **1 of 5** positions ahead of their sector ETF (PGR), unchanged from W3.

*The SPY comparison explains the week: the book fell 1.05% while SPY fell 3.13%, closing 2.11 points of the gap. The known AI tilt helped on December 7 and 9, when the book moved against SMH, and NFLX rose on its own news. The sector count did not change.*

#### The Week's One Fact

**December 10 cost the book $11.90, more than twice its $5.09 weekly loss; NFLX was the only position up for the week, +$6.55.** On December 7 and 9, when SMH fell 3.96% and then rose 3.04%, the book rose 0.37% and then fell 1.06%, the opposite way each time. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (-2.59% WoW, -1.48% since entry).** Largest move: -1.80% on December 11, when KIE fell 2.17%, Allstate 3.64% and Travelers 2.85%; one report ties the drop to Allstate's November catastrophe losses of about $485M, above estimates (Finexus; no Allstate release found). Progressive declared a $10.00 annual dividend and raised its quarterly dividend 150% to $0.25 (company release, December 7). KIE fell 6.39% on the week, so PGR's lead over its sector widened to 5.10 points.

**TJX (-2.66% WoW, -5.63% since entry).** Largest move: -3.34% on December 10, with Ross down 2.58%, Burlington 3.56% and XRT 2.18% in the broad CPI-day selloff. No company news found. It rose 1.60% on December 11 with Burlington up 3.06%. Ross fell 7.17% on the week, more than TJX. TJX is 1.03 points behind XRT.

**ISRG (-4.50% WoW, -5.43% since entry).** Largest move: -4.12% on December 10, with Stryker down 3.56%, Medtronic 3.38% and IHI 2.67% in the broad selloff. It fell 2.49% on December 9 while IHI fell 1.39%, as coverage revisited instrument price cuts starting in the first half of 2027 (Yahoo Finance); that is the 3% to 5% cut disclosed in October, not a new one. Now 3.11 points behind IHI.

**NFLX (+6.74% WoW, +3.69% since entry).** Largest move: +3.17% on December 11, on reports that it won U.S. streaming rights to the 2030 and 2034 men's World Cups for about $3.5B, beating Fox and Amazon (Motley Fool); neither Netflix nor FIFA has confirmed it. Disney fell 0.54% and Spotify 0.29% that day, so it moved alone. Piper Sandler cut it to Neutral, target $70 from $78. The gap to XLC narrowed to 1.43 points.

**MSFT (-2.24% WoW, -12.87% price since entry).** Largest move: +3.99% on December 8, when Brad Smith asked Congress for AI safety legislation and IGV rose 3.94% in a software rebound (Motley Fool, GuruFocus). It fell 3.98% on December 9, with IGV down 1.38%, on reports that the EU named Azure a Digital Markets Act gatekeeper and an analyst note on an outage and Copilot (GuruFocus). It fell 3.56% on December 10 with IGV. Still 13.03 points behind IGV.

#### Macro Context

Shared with Phase 2's Week 31 entry. December 10 decided the week: November CPI rose 3.7% on the year, core 2.9% (in line), Nscale paused an AI data center for lack of funding, Nvidia fell 5.46% after its delayed 10-Q flagged possibly material export penalties, and the S&P 500 fell 2.91% with all 11 sectors lower (AP, Motley Fool, Yahoo Finance). On December 9 the Fed raised rates 25 basis points and projected two more hikes in 2027. Brent fell 6.0% to $84.77 on December 11. SMH moved more than 2% on four days: December 7 (-3.96%, book +0.37% against SPY -0.95%), December 9 (+3.04%, book -1.06% against SPY +0.05%), December 10 (-5.11%, book -2.45% against SPY -2.93%), and December 11 (+3.27%, book +0.88% against SPY +0.25%). The book moved against SMH on December 7 and 9, and with the market on the two broad days.

#### Lesson: None This Week

The book beat SPY on the week by falling less on a broad down day and on NFLX's World Cup report; no company result changed. Four weeks is too short to say more.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | Declared a $10.00 annual dividend and raised the quarterly 150% to $0.25. Fell with insurers. November results expected December 16 (one source). |
| TJX | ✅ Intact | Fell with Ross and Burlington in the CPI-day selloff. No company news. Q3 comps +4% and the raised comp guide stand. |
| ISRG | ✅ Intact | Instrument price cuts start in the first half of 2027, within the guided 3% to 5%. Fell with medtech. No procedure or share change reported. |
| NFLX | ✅ Intact | The reported World Cup rights win is a content deal, not an acquisition, and unconfirmed. No membership or revenue change. Q4 report in January. |
| MSFT | ✅ Intact | The EU gatekeeper designation and an outage note are not break criteria. Azure (+48% in FY Q1) and backlog unchanged. FY Q2 report late January. |

#### Things to Watch Next Week
- **PGR.** November results, expected December 16 (one source, unconfirmed), and the dividend: $10.25 per share, record date January 7, about $4.52 on 0.44135 shares.
- **AI tilt.** Micron reports December 17; a chip rally costs this book SPY ground for factor reasons.
- **MSFT.** Any follow-through on the EU designation or AI-spending news. Azure and backlog, not the price, are the break test.
- **NFLX.** Confirmation of the World Cup rights and their cost.
- **TJX.** Holiday traffic reads.

---

*Next check-in: ~December 18, 2026 (Week 5). PGR November results ~December 16, Micron earnings December 17 (AI tilt), markets closed December 25, PGR dividend record date January 7.*


### Week 5: December 18, 2026

*Portfolio is 30 days old. All prices are Finnhub quotes stamped December 18, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $226.08 | $99.78 | -$0.22 | +$0.00 | -$0.22 | -0.22% | KIE -6.22% | +6.00pp |
| TJX | $143.20 | $140.01 | $97.77 | -$2.23 | +$0.00 | -$2.23 | -2.23% | XRT -4.78% | +2.56pp |
| ISRG | $425.80 | $417.49 | $98.05 | -$1.95 | +$0.00 | -$1.95 | -1.95% | IHI -1.48% | -0.48pp |
| NFLX | $59.69 | $61.53 | $103.09 | +$3.09 | +$0.00 | +$3.09 | +3.09% | XLC +7.97% | -4.88pp |
| MSFT | $504.90 | $452.15 | $89.55 | -$10.45 | +$0.19 | -$10.26 | -10.26% | IGV +7.73% | -18.17pp |
| **Total** | | | **$488.24** | **-$11.76** | **+$0.19** | **-$11.57** | **-2.31%** | | **2 of 5** |

*Price-only return -2.35%; total return **-2.31%**, up 2.00 points from W4's -4.31%. "vs. Sector" compares price returns, matching the dashboard. No new ex-dividend this week; Progressive's $10.25 per share has a January 7 record date (see the Dividend Ledger). Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $727.39 = **-0.38%** (+3.13% on the week)
- Portfolio (total return) vs. SPY: **-1.94 pp behind**
- Sector scorecard: **2 of 5** positions ahead of their sector ETF (PGR, TJX), up from 1 of 5 in W4.

*The known AI tilt explains the week. On December 17, when SMH rose 8.33%, the book rose 1.26% against SPY's 3.30%, more than the 1.04 points the book lost to SPY over the week. The sector count improved because TJX passed XRT.*

#### The Week's One Fact

**December 17, the chip rally day, cost the book about two points against SPY: SMH rose 8.33%, SPY 3.30%, the book 1.26%.** On the other two days SMH moved more than 2%, the book beat SPY: December 14 (SMH -2.85%), book -0.79% against SPY -1.11%; December 16 (SMH +5.54%), book +1.43% against SPY +1.10%. Every position but NFLX gained on the week; ISRG added the most, $3.48. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (+1.28% WoW, -0.22% since entry).** Largest move: -1.40% on December 14, with Travelers down 1.25%, Allstate 0.49% and KIE 0.28%; no company news or cause found. November results came December 16 (8-K): premiums written +6% (2 to 3 points from a closing-date quirk), policies in force +6%, combined ratio 90.8 against 87.1, net income -38% to $595M. The stock rose 1.29% that day. KIE rose 0.38% on the week; PGR leads it by 6.00 points.

**TJX (+3.60% WoW, -2.23% since entry).** Largest move: +2.59% on December 16, with Ross up 2.85%, Burlington 0.50% and XRT 0.75%, the day November retail sales were flat overall but up 0.7% excluding autos and gasoline (Advisor Perspectives). It rose 2.40% on December 14, a down day, with Ross and Burlington also higher; one report cites holiday traffic optimism (TradingKey). No company news. TJX moved ahead of XRT, by 2.56 points.

**ISRG (+3.68% WoW, -1.95% since entry).** Largest move: -2.09% on December 15, the producer-price selloff, while IHI fell 0.75% and Medtronic and Stryker edged up. No company news found; one automated report cites a planned 10b5-1 share sale by an officer and 2027 price-cut worries (Finexus, a lead only). It rose 1.91% on December 14 and 1.77% on December 18. Now 0.48 points behind IHI, from 3.11.

**NFLX (-0.58% WoW, +3.09% since entry).** Largest move: -4.01% on December 14, when Jefferies cut its target to $80 from $85, keeping Buy, citing the cost of the reported World Cup rights, put at $3.5B to $4B (TalkMarkets, Motley Fool). Disney rose 0.39% and Spotify fell 2.26%, so it was mostly company-specific. Netflix and FIFA have still not confirmed the deal. XLC rose 2.71% on the week; the gap widened to 4.88 points.

**MSFT (+2.78% WoW, -10.45% price since entry).** Largest move: +4.00% on December 17, with IGV up 3.37%, on AI-spending optimism after the Anthropic loan report, not Microsoft news (Kalkine). It rose 2.95% on December 18; Citi cut its target but kept Buy, and Morgan Stanley named it a top 2027 software pick (IBTimes). Oracle, an IGV holding, rose 23.96% after its December 14 report and IGV 7.56% on the week, so MSFT fell further behind, by 18.17 points.

#### Macro Context

Shared with Phase 2's Week 32 entry. December 15: core producer prices rose 0.4% against 0.2% expected and the S&P 500 fell 1.30% with all 11 sectors lower (BLS via Babypips, UPI). December 16: retail sales flat, control group +0.7%, and a Bloomberg report that Anthropic seeks a $17B loan for Nvidia chips. December 17: President Trump said China could buy lower-end AI chips, Nvidia rose 11.75%, the S&P 500 3.19% and SPY 3.30% (Benzinga, Yahoo Finance). The S&P 500 rose 3.33% on the week to 7,301.33. SPY's December 18 gain (+1.15%) is net of a $2.33653 ex-dividend, about 0.32 points. The 10-year Treasury yield closed at 4.98%, up from 4.88% (Treasury.gov); Brent rose 6.2% to $90.02 (Yahoo Finance). SMH moved more than 2% on three days: December 14 (-2.85%, book -0.79% against SPY -1.11%), December 16 (+5.54%, book +1.43% against SPY +1.10%), and December 17 (+8.33%, book +1.26% against SPY +3.30%). Only the last day went against the book, and it decided the SPY comparison.

#### Lesson: None This Week

Trailing SPY on a chip rally is the known tilt written into the baseline, not a new finding. Five weeks is too short to say more.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | November: premiums written and policies in force +6%, combined ratio 90.8 against 87.1, still an underwriting profit. Margin down, not broken. $10.25 dividend, record date January 7. |
| TJX | ✅ Intact | Rose with Ross as November core retail sales beat. No company news. Q3 comps +4% and the raised comp guide stand. Now ahead of XRT. |
| ISRG | ✅ Intact | Fell with the market on PPI day, then recovered. No procedure or share change reported. Instrument price cuts within the guided 3% to 5%. |
| NFLX | ✅ Intact | Jefferies cut its target on reported World Cup costs, still unconfirmed. A content cost, not a membership or revenue change. Q4 report in January. |
| MSFT | ✅ Intact | Rose on AI-spending optimism but trailed IGV, lifted by Oracle's 23.96% week. Azure (+48% in FY Q1) and backlog unchanged. FY Q2 report late January. |

#### Things to Watch Next Week
- **Short week.** Markets close December 25, so Week 6 uses the December 24 close (a shortened session).
- **AI tilt.** The Anthropic loan talks and China chip-sale rules; another chip rally costs this book SPY ground for factor reasons.
- **MSFT.** Whether the software rally reaches it; it is 18.17 points behind IGV with no change in Azure facts.
- **NFLX.** Confirmation of the World Cup rights and their price.
- **PGR.** Dividend $10.25 per share, record date January 7, about $4.52; December results January 27.

---

*Next check-in: ~December 24, 2026 (Week 6, Thursday close; markets closed December 25). PGR dividend record date January 7, PGR December results January 27.*


### Week 6: December 24, 2026

*Portfolio is 36 days old. All prices are Finnhub quotes stamped December 24, 2026, on all eleven symbols, and match the stockanalysis.com closes to the cent. Markets were closed Friday, December 25, for Christmas, so this week uses the Thursday close, a shortened session that ended at 1 p.m. ET.*

#### Prices Used

| Ticker | Entry Price | Current Price | Current Value | Price P&L | Dividend | Total P&L | Total Return % | Sector ETF % | vs. Sector |
|--------|-------------|---------------|---------------|-----------|----------|-----------|----------------|--------------|------------|
| PGR | $226.58 | $230.46 | $101.71 | +$1.71 | +$0.00 | +$1.71 | +1.71% | KIE -4.23% | +5.94pp |
| TJX | $143.20 | $139.58 | $97.47 | -$2.53 | +$0.00 | -$2.53 | -2.53% | XRT -6.00% | +3.47pp |
| ISRG | $425.80 | $438.28 | $102.93 | +$2.93 | +$0.00 | +$2.93 | +2.93% | IHI +1.20% | +1.74pp |
| NFLX | $59.69 | $65.59 | $109.89 | +$9.89 | +$0.00 | +$9.89 | +9.89% | XLC +11.79% | -1.91pp |
| MSFT | $504.90 | $466.63 | $92.42 | -$7.58 | +$0.19 | -$7.39 | -7.39% | IGV +8.18% | -15.76pp |
| **Total** | | | **$504.42** | **+$4.42** | **+$0.19** | **+$4.62** | **+0.92%** | | **3 of 5** |

*Price-only return +0.88%; total return **+0.92%**, up 3.23 points from W5's -2.31%, the book's first positive week-end since W2. "vs. Sector" compares price returns, matching the dashboard. No new ex-dividend this week; Progressive's $10.25 per share has a January 7 record date (see the Dividend Ledger). Cumulative dividends $0.1941.*

**Benchmarks:**
- SPY: $730.13 to $740.23 = **+1.38%** (+1.77% on the week)
- Portfolio (total return) vs. SPY: **-0.46 pp behind**
- Sector scorecard: **3 of 5** positions ahead of their sector ETF (PGR, TJX, ISRG), up from 2 of 5 in W5 and the first week at 3 or more since W1.

*The known AI tilt explains most of the SPY result. On December 22, when SMH fell 4.74%, the book rose 0.57% against SPY's -0.38%, about 0.95 of the 1.48 points the book regained on SPY. The sector count improved because ISRG rose 4.98% against IHI's 2.71%.*

#### The Week's One Fact

**On December 22, when a chip export bill sent SMH down 4.74% and SPY 0.38%, all five positions rose and the book gained $2.78.** That was the only day this week SMH moved more than 2%. NFLX added the most on the week, $6.80; TJX was the only loser, -$0.30, of the book's $16.18 gain. Daily closes per stockanalysis.com, valued at the book's share counts.

#### What Moved and Why

**PGR (+1.94% WoW, +1.71% since entry).** Largest move: +1.31% on December 24, with Allstate up 1.29%, Travelers 0.74% and KIE 0.99%. It also rose 1.30% on December 22, a down day for the market, with Travelers up 1.23% (Zacks). It moved with insurers; no company news. KIE rose 2.12% on the week, so the lead over KIE slipped to 5.94 points from 6.00.

**TJX (-0.31% WoW, -2.53% since entry).** Largest move: -2.63% on December 21, with Ross down 1.50%, Burlington 1.74% and XRT 1.78%, on a day the S&P 500 rose 0.66%. The group fell together; no company news, and the wraps checked name no cause for off-price retail. On December 22 SpendingPulse put holiday apparel sales up 3% and in-store sales up 2.9% (Mastercard). TJX rose the next three days while Ross and Burlington fell, and leads XRT by 3.47 points.

**ISRG (+4.98% WoW, +2.93% since entry).** Largest move: +2.97% on December 21, while IHI rose 0.70%, Stryker 0.38% and Medtronic fell 0.55%, so it moved alone. No cause found: checked company news, IHI, Stryker, Medtronic and the market wraps. One report ties its later gains to rotation into health care, with no company announcement (Kalkine). It rose all four days and moved 1.74 points ahead of IHI, from 0.48 behind.

**NFLX (+6.60% WoW, +9.88% since entry).** Largest move: +2.50% on December 21, with Spotify up 2.06%, Disney 1.25% and XLC 1.09%; MarketBeat names no cause. It rose 2.45% on December 23 with Disney up 2.11%; Benzinga cites momentum and the World Cup win. FIFA confirmed Netflix's 2030 and 2034 World Cup rights on December 17, at about $3.8B (CNBC; see the correction below). Still 1.91 points behind XLC, from 4.88.

**MSFT (+3.20% WoW, -7.58% price since entry).** Largest move: +1.46% on December 21, with Alphabet up 2.72% and Amazon 1.98%, megacaps rising together; no company news. It held flat (+0.03%) on December 22 while SMH fell 4.74%, and rose 1.40% on December 24 with IGV up 1.25%. IGV rose only 0.42% on the week as Oracle slipped 0.35%, so the gap narrowed to 15.76 points from 18.17.

#### Macro Context

Shared with Phase 2's Week 33 entry. December 21: the S&P 500 rose 0.66%, its fourth straight gain. December 22: the House had passed the chip export bill 331-0 and S&P Global cut Nvidia's credit rating; Nvidia fell 4.60% and the S&P 500 about 0.4%, though most of its stocks rose (AP). December 23: durable goods orders fell 1.6%, the third Q3 GDP estimate held at 4.3%, and the US-China trade truce was extended to July 10, 2027; the S&P 500 rose 0.82%. December 24: the S&P 500 rose 0.71% to 7,430.93, its highest close since November 13 (AP). The 10-year Treasury yield closed at 5.04%, up from 4.98% (Treasury.gov); Brent eased to about $88.22 (AP). SMH moved more than 2% on one day: December 22 (-4.74%, book +0.57% against SPY -0.38%). The book moved against SMH that day, and it explains most of the week's SPY gain.

#### Correction to Week 5

Week 5 said Netflix and FIFA had "still not confirmed" the World Cup rights deal, and the NFLX thesis note called it "still unconfirmed." FIFA announced Netflix's exclusive US English and Spanish rights to the 2030 and 2034 men's World Cups on December 17, at a reported price of about $3.8B (FIFA, CNBC).

#### Lesson: None This Week

The book rising while chips fell on December 22 is the known tilt written into the baseline. Six weeks is too short to say more.

#### Thesis Status Check

| Position | Thesis Status | Notes |
|----------|--------------|-------|
| PGR | ✅ Intact | Rose with insurers; no company news. November facts stand: premiums written and policies in force +6%, combined ratio 90.8. $10.25 dividend, record date January 7. |
| TJX | ✅ Intact | Fell with Ross and Burlington on December 21, then recovered; no company news. Q3 comps +4% and the raised comp guide stand. Leads XRT by 3.47 points. |
| ISRG | ✅ Intact | Rose all week and passed IHI with no company news. No procedure, pricing or reimbursement change reported. Q4 report around January 28. |
| NFLX | ✅ Intact | FIFA confirmed the 2030 and 2034 World Cup rights at about $3.8B: a content cost years out, not a membership or revenue change. Q4 report in January. |
| MSFT | ✅ Intact | Rose with megacaps and held flat in the chip selloff; gap to IGV narrowed to 15.76 points. Azure (+48% in FY Q1) and backlog unchanged. FY Q2 report late January. |

#### Things to Watch Next Week
- **Short week.** Markets close January 1, 2027, so Week 7 uses the December 31 close.
- **AI tilt.** Whether the chip export bill is signed and how China responds. A chip selloff helps this book against SPY for factor reasons; a rally hurts.
- **PGR.** Dividend $10.25 per share, record date January 7, about $4.52, in Week 8 if the ex-date matches. December results January 27.
- **Rates.** The 10-year yield is above 5%; higher rates help PGR's investment income.
- **Earnings season.** NFLX mid-to-late January, MSFT and ISRG late January.

---

*Next check-in: ~December 31, 2026 (Week 7, Thursday close; markets closed January 1). PGR dividend record date January 7, PGR December results January 27.*

---

## Quarterly Reviews

- **3-Month Review:** February 18, 2027 (written on the first run with a close on or after that date)
- **6-Month Review:** May 18, 2027

---

## Concepts Learned Index

| Week | Concept | One-Line Summary |
|------|---------|-----------------|

---

## Earnings Calendar (Phase 3)

| Company | Expected Report | Status |
|---------|----------------|--------|
| PGR | Monthly results mid-month; Q4 around January 27, 2027 | Q3 reported November 5, 2026: EPS $4.37 vs $4.42 expected, net premiums written +4%. October (W1): reported November 18, net premiums written +1%, combined ratio 91.2 vs 89.7, net income $828M (-2%), policies in force 40.53M (+6%). November (W5): reported December 16, net premiums written $6,557M (+6%, about 2 to 3 points from October 31 falling in November), combined ratio 90.8 vs 87.1, net income $595M (-38%), policies in force 40.57M (+6%) (8-K). December results January 27, 2027. |
| NFLX | Mid-to-late January 2027 (Q4) | Q3 reported October 20, 2026: EPS $0.87 vs $0.82, revenue $12.87B in line, 2026 ad outlook cut to $2.7B. |
| MSFT | Late January 2027 (FY Q2) | FY Q1 reported October 28, 2026: revenue $92.3B (+19%), Azure +48%, EPS $4.89 vs $4.72. |
| ISRG | Around January 28, 2027 (Q4) | Q3 reported October 20, 2026: procedures +15%, adjusted EPS $3.00 vs $2.65. |
| TJX | Late February 2027 (Q4 FY27) | Q3 FY27 reported November 18, 2026 (entry day): comps +4%, above plan. W1 detail: sales $16.0B (+6%), adjusted EPS $1.34 (+5%), full-year comp guide raised to +4%, Q4 comps planned +2% to +3%, Q4 EPS guide lowered on tariff-refund compensation accruals (company release). Stock +8.05% that session. |
