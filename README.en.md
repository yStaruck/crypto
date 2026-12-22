<div align="center">

# Crypto

**A desk of agents that trades 15 cryptocurrencies with play money and real prices.**

<sub>[Português](README.md) · **English**</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/mesa-escuro.png">
  <img src="docs/img/mesa-claro.png" alt="Short-term screen: live prices, agent consensus, forecast and desk conversation" width="100%">
</picture>

</div>

## What it does

- **Short term:** trades of up to 5 days, with 1-day and 7-day forecasts.
- **Long term:** a separate wallet, with trades of up to 60 days and 30-day and 90-day forecasts.
- **Live:** prices arrive every second and stops are checked on arrival. Buy decisions run once a day, at the daily close (00:00 UTC).
- **Desk conversation:** an AI model on your own PC discusses the numbers of the day. It explains and does not decide. Lines with numbers that are not in the data are dropped.
- **Risk:** up to 1% of the wallet per trade, a stop on every trade, and a 14-day pause if the wallet falls 15%.

The autopilot works while the program is open. The interface is in Portuguese.

## What the simulation shows

Five years, fees included, parameters chosen each half-year using only earlier data:

| | Return | Largest drop | Trades | Win rate |
| --- | --- | --- | --- | --- |
| Short term | +104.5% | 32% | 859 | 44% |
| Long term | +13.8% | 19% | 193 | 26% |
| Holding Bitcoin | −4.4% | 67% | | |
| Holding all 15 coins | −39.3% | 71% | | |

Read with care:

- Picking random coins on the same days did as well as the desk 7% of the time in the short term and 22% in the long term.
- Only 5 of 10 half-years were profitable in the short term, and half of the gain came from one of them.
- The coins were picked today, which flatters the past.
- The short horizon was tested after a 15-day one on the same period, which also flatters the result.
- An 85% win rate is possible with a 2% target and a 12% stop, but it loses 0.39% per trade.

**This project places no real orders.** Past results do not guarantee gains.

## Availability

Research project in development, with no public download. This page presents the project; the source code is private. Nothing here is investment advice.
