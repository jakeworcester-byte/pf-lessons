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

---

## Position Performance by Week

| Week | Date | PGR | TJX | ISRG | NFLX | MSFT |
|------|------|-----|-----|------|------|------|
| W1 | November 20, 2026 | +2.12% | -2.50% | -6.28% | -4.96% | -4.04% |
| W2 | November 27, 2026 | +5.54% | +0.40% | +1.03% | +2.08% | -2.39% |
| W3 | December 4, 2026 | +1.14% | -3.05% | -0.98% | -2.86% | -10.87% |

---

## Sector Scorecard by Week

*Each cell is the position's return minus its sector ETF's return since November 18, in percentage points. "Beaten" counts positions ahead of their sector.*

| Week | Date | PGR vs KIE | TJX vs XRT | ISRG vs IHI | NFLX vs XLC | MSFT vs IGV | Beaten |
|------|------|------------|------------|-------------|-------------|-------------|--------|
| W1 | November 20, 2026 | +3.16pp | +1.72pp | -3.63pp | +0.30pp | +1.41pp | 4 of 5 |
| W2 | November 27, 2026 | +3.15pp | -0.03pp | -0.76pp | +0.28pp | -3.00pp | 2 of 5 |
| W3 | December 4, 2026 | +1.34pp | -0.01pp | -0.75pp | -5.19pp | -14.98pp | 1 of 5 |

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
| PGR | Monthly results mid-month; Q4 around January 27, 2027 | Q3 reported November 5, 2026: EPS $4.37 vs $4.42 expected, net premiums written +4%. October (W1): reported November 18, net premiums written +1%, combined ratio 91.2 vs 89.7, net income $828M (-2%), policies in force 40.53M (+6%). November results expected mid-December. |
| NFLX | Mid-to-late January 2027 (Q4) | Q3 reported October 20, 2026: EPS $0.87 vs $0.82, revenue $12.87B in line, 2026 ad outlook cut to $2.7B. |
| MSFT | Late January 2027 (FY Q2) | FY Q1 reported October 28, 2026: revenue $92.3B (+19%), Azure +48%, EPS $4.89 vs $4.72. |
| ISRG | Around January 28, 2027 (Q4) | Q3 reported October 20, 2026: procedures +15%, adjusted EPS $3.00 vs $2.65. |
| TJX | Late February 2027 (Q4 FY27) | Q3 FY27 reported November 18, 2026 (entry day): comps +4%, above plan. W1 detail: sales $16.0B (+6%), adjusted EPS $1.34 (+5%), full-year comp guide raised to +4%, Q4 comps planned +2% to +3%, Q4 EPS guide lowered on tariff-refund compensation accruals (company release). Stock +8.05% that session. |
