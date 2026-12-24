# EyePoint (EYPT) Risk Analysis

**Would past volatility have warned me about a 67% one-day crash?**

I owned EyePoint, a US biotech stock, when it fell 67% on August 17, 2026. This project uses Python to look at what happened, whether the stock's normal volatility gave any warning, and whether the rest of the biotech sector fell with it.

## Key results

| | EyePoint (EYPT) | Biotech fund (XBI) |
|---|---|---|
| Growth from start to Aug 14, 2026 | +103% | +72% |
| Day before the crash (Aug 14) | +9.4% | +0.35% |
| Crash day (Aug 17) | -67% | +1% |
| $100 invested at the start, as of Dec 22, 2026 | $2.76 | $170.02 |

![Growth of 100 dollars in EyePoint vs. XBI over 2 years](growth.png)

- Typical daily move in the 30 trading days before the crash (standard deviation): **4.4%**
- Size of the crash: **15.29 standard deviations**

The day before the crash, EyePoint was ahead of the biotech fund.

## What happened

EyePoint was testing a drug for wet AMD, a disease that damages eyesight. On August 17, 2026, it announced that its first Phase 3 trial had missed its main goal in the full dataset. The trial needed to show the drug was at least as good as aflibercept, the existing treatment, and it did not.

## Why volatility didn't warn me

The 4.4% only describes how the price moved over the previous 30 trading days. It can't predict the result of a clinical trial. Investors knew the results were coming, but not whether they would be good or bad. When the results missed, people sold and the price dropped far beyond anything in its recent history.

## Why the biotech fund didn't fall

This was company-specific risk. XBI holds around 150 biotech stocks, so one company's bad news has little effect on the whole fund. It rose 1% on the day EyePoint lost 67%.

## What I would do differently

I should have followed the news more closely and done more research on when the trial results were due. The company had said they would start coming in August, but nobody outside it knew how they would go.

So I would have sold about half my shares before the results. If the news was good, I would still have gained on the rest. If it was bad, I would have lost much less. Waiting to sell until after the news wouldn't have worked, because the stock was already down about 70% before the market opened.

## How it works

1. Downloads two years of daily closing prices for EYPT and XBI with `yfinance`
2. Removes days with missing prices
3. Calculates daily returns
4. Measures the standard deviation of returns over the 30 trading days ending August 14, 2026
5. Divides the size of the crash by that number
6. Rescales both price histories to start at $100 so they can be compared fairly

The data covers the two years ending December 22, 2026.

## Limitations

- This looks at one stock, which I chose because I owned it, so it doesn't prove anything about biotech stocks in general.
- Standard deviation works best when returns follow a bell curve. A 15 standard deviation move shows that these returns don't.
- The code uses closing prices only, so it doesn't show how the price moved during the day.

## Tools

Python, pandas, yfinance, matplotlib, Google Colab

## Sources

- Price data: Yahoo Finance, through `yfinance`
- [EyePoint news release on the LUGANO trial, August 17, 2026](https://investors.eyepoint.bio/node/20086)
- [RTTNews: EyePoint premarket price, August 17, 2026](https://www.rttnews.com/3681147/eyepoint-s-duravyu-phase-3-lugano-trial-misses-primary-endpoint-stock-plunges.aspx)
- [State Street: XBI fund page](https://www.ssga.com/us/en/individual/etfs/state-street-spdr-sp-biotech-etf-xbi)

*This is a personal learning project, not investment advice.*
