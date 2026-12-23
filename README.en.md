<div align="center">

# Crypto

**AI trading platform that tracks about 390 cryptocurrencies in real time, being built to trade real capital with controlled risk.**

<sub>[Português](README.md) · **English**</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/mesa-escuro.png">
  <img src="docs/img/mesa-claro.png" alt="Coins screen: live prices, strength, status and the desk's plan for the selected coin" width="100%">
</picture>

</div>

## What it does

- **Broad list:** about 390 cryptocurrencies with live prices, memecoins included, with search and filters. The list follows the exchange on its own.
- **Short term:** trades of up to 7 days, with 1 and 7 day forecasts.
- **Long term:** a separate wallet, with trades of up to 180 days and 30 and 90 day forecasts.
- **Buys only the largest:** the desk scores every coin but buys only among the 20 most traded over the last 90 days.
- **Help agent:** answers in plain Portuguese from its own guide and the AI on your PC. Questions about profit, risk and "should I buy?" only get reviewed text.
- **Agents' conversation:** the AI explains the day's numbers and never decides. Any line with a number that is not in the data is dropped.
- **Risk:** about 1% of the wallet per trade, a stop on every trade and a 14-day pause if the wallet falls 15%.

Autopilot works while the program is open. Buying decisions come once a day, at 00:00 UTC.

## What the simulation shows

**The desk does not yet make money reliably.** Five years, fees included, delisted coins included. Each half-year used parameters chosen only from earlier data:

| | Result | Largest drop | Trades | Win rate |
| --- | --- | --- | --- | --- |
| Short term | −17.4% | 36% | 760 | 39% |
| Long term | −4.8% | 21% | 164 | 26% |
| Holding Bitcoin | −4.4% | 67% | | |
| Holding every coin | −80.8% | 82% | | |

- Picking random coins on the same days did as well as the desk 70% of the time in the short term and 44% in the long term. Real money stays blocked until that is below 5%.
- An earlier study showed +104.5% in the short term. It used 15 coins picked today, so it only saw the survivors.
- Without the top 20 limit, the short term lost 37.0%. The limit was added after seeing that, so confirmation has to come from the live simulation.
- An 85% win rate is possible with a 2% target and a 12% stop, but it loses 0.76% per trade.

**Trading real capital only opens once the strategy passes every check above.** Until then, the system sends no orders. Past results do not guarantee gains.

## Availability

Research project in development, with no public download. This page presents the project; the source code is private. Nothing here is investment advice.
