# FINRA Series 7 Top-Off & SIE Formula & Rule Reference (2026–2027)

> Interactive calculators & free practice: [Series 7 4-in-1 Calc Studio](https://mockexamkit.com/series-7-options-calculator) · [Series 7 Full Study Guide](https://series7practice.com/series-7-study-guide) · [Free SIE Practice Exam](https://series7practice.com/sie-practice-exam) · [Series 7 vs SIE Breakdown](https://series7practice.com/blog/series-7-vs-sie)

## 1. Official Exam Blueprints

| Metric | FINRA SIE | FINRA Series 7 Top-Off |
| --- | --- | --- |
| Scored / Pretest Questions | 75 scored + 5 pretest (80 total) | 125 scored + 5 pretest (130 total) |
| Time Limit | 105 minutes | 225 minutes (3h 45m) |
| Passing Score | 70 (scaled) | 72% |
| Firm Sponsorship Required? | No (open to anyone 18+) | Yes (FINRA member firm) |
| Highest-Weight Section | Section 2: Products & Risks (44%) | Function 3: Providing Investments (73% · 91/125 Qs) |

## 2. Options Breakeven & Max Gain/Loss Matrix

Memory hooks: **CALL UP / PUT DOWN** (single options) · **CAL** (Call Add Lower) & **PSH** (Put Subtract Higher) for vertical spreads.

| Strategy | Market Outlook | Breakeven Formula | Max Gain | Max Loss |
| --- | --- | --- | --- | --- |
| **Long Call** | Bullish | `Strike + Premium` | Unlimited | Premium Paid |
| **Short Call** | Bearish / Neutral | `Strike + Premium` | Premium Received | Unlimited |
| **Long Put** | Bearish | `Strike - Premium` | `(Strike - Premium) × 100` | Premium Paid |
| **Short Put** | Bullish / Neutral | `Strike - Premium` | Premium Received | `(Strike - Premium) × 100` |
| **Bull Call Spread (Debit)** | Moderately Bullish | `Lower Strike + Net Debit` | `Strike Diff - Net Debit` | Net Debit |
| **Bear Call Spread (Credit)** | Bearish / Neutral | `Lower Strike + Net Credit` | Net Credit | `Strike Diff - Net Credit` |
| **Bear Put Spread (Debit)** | Moderately Bearish | `Higher Strike - Net Debit` | `Strike Diff - Net Debit` | Net Debit |
| **Long Straddle** | Volatility (Either Way) | `Strike + Total Prem` & `Strike - Total Prem` | Unlimited (upside) | Combined Premium Paid |

## 3. Order Execution Hook: SLOBs over BLiSS

```
Above Current Market:   Sell Limit  |  Buy Stop     (SLOBs)
--------------------- Current Market Price ---------------------
Below Current Market:   Buy Limit   |  Sell Stop    (BLiSS)
```

## 4. Bond Seesaw & Yield Formulas

- **Discount Bond** (`Price < $1,000`): `Nominal (Coupon) < Current Yield < YTM < YTC`
- **Premium Bond** (`Price > $1,000`): `YTC < YTM < Current Yield < Nominal (Coupon)` (Quote **YTC** as Yield to Worst on premium callable bonds)
- **Current Yield**: `Annual Interest ÷ Market Price`
- **Approx. YTM**: `[Annual Interest + (Par - Price) / Years] ÷ [(Par + Price) / 2]`
- **Accrued Interest Day Count**: Corporate & Municipal = `30/360`; U.S. Treasuries = `Actual/Actual`
- **Tax-Equivalent Yield (TEY)**: `Municipal Yield ÷ (1 - Federal Tax Bracket)`

## 5. Reg T Margin & FINRA Rule 4210 Maintenance

| Account Type | Equity Formula | Initial Reg T | FINRA Maintenance Minimum | Maintenance Call Trigger |
| --- | --- | --- | --- | --- |
| **Long Margin** | `LMV - Debit = Equity` | 50% of purchase | 25% of LMV | `LMV < Debit ÷ 0.75` |
| **Short Margin** | `Credit - SMV = Equity` | 50% of short sale | 30% of SMV | `SMV > Credit ÷ 1.30` |

- **SMA (Special Memorandum Account)**: Credit line capturing excess equity (`Equity - 50% Reg T`). Buying Power = `2 × SMA`. SMA does **not** decrease when market value falls. Deep dive: [Series 7 SMA Rules & Examples](https://series7practice.com/topics/special-memorandum-account).
- **Restricted Account (`Equity < 50%`)**: Selling stock retains **50%** of proceeds to pay down debit and credits **50%** to SMA.

## 6. Current FINRA Settlement & Tax Traps

- **T+1 Regular-Way Settlement**: Equities, corporate bonds, municipal bonds, and options settle next business day (`T+1`).
- **61-Day IRS Wash Sale Rule**: 30 days before + trade date + 30 days after selling a security at a loss.
- **Mutual Fund Sales Charge**: `(POP - NAV) ÷ POP` (FINRA maximum **8.5%**).
- **Convertible Parity**: `Conversion Ratio = $1,000 ÷ Conversion Price`; `Stock Parity = Bond Price ÷ Conversion Ratio`.

---
Practice these live with zero signup: [MockExamKit Series 7 (60 Free Qs)](https://mockexamkit.com/series-7) · [4-in-1 Calculation Studio](https://mockexamkit.com/series-7-options-calculator) · [PrepVale Series 7 & SIE iOS App](https://prepvale.com/apps/series-7-sie)
