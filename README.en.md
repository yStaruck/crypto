<div align="center">

# Crypto

**AI trading platform that tracks about 390 cryptocurrencies in real time, being built to trade real capital with controlled risk.**

<sub>[Português](README.md) · **English**</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/agentes-escuro.webp">
  <img src="docs/img/agentes-claro.webp" alt="Agents screen: four strategies compared with Bitcoin from January 2023 to June 2025, with the drop from the peak and each test result" width="100%">
</picture>

<sub>The app's interface is in Portuguese.</sub>

</div>

## What it does

- **Live market:** about 390 cryptocurrencies, memecoins included, with search, strength and the reason behind each decision.
- **Two wallets:** short term, with trades of up to 7 days, and long term, up to 180. Buys stay among the 20 most traded coins.
- **Four agents:** each follows a different idea, with its own wallet and journal, and is compared with simply holding Bitcoin.
- **Risk:** the desk risks about 1% per trade, sets a stop on every one and pauses for 14 days if it falls 15%.
- **Help agent:** explains the numbers in plain language with the AI on your PC. It does not decide trades.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/moedas-escuro.webp">
  <img src="docs/img/moedas-claro.webp" alt="Coins screen: live prices, strength, status and the desk's plan for the selected coin" width="100%">
</picture>

## Where the project stands

**No strategy has passed every test yet.** The criteria are written before measuring, and a strategy that fails is not tuned until it passes.

| Desk, 5 years with fees | Result | Largest drop | Trades |
| --- | --- | --- | --- |
| Short term | −17.4% | 36% | 760 |
| Long term | −4.8% | 21% | 164 |
| Holding Bitcoin | −4.4% | 67% | |

- **Best agent so far:** Termostato returned 285.5% from January 2023 to June 2025, with a largest drop of 18.8%. Holding Bitcoin returned 543.9%, with a drop of 28.1%. It passed 5 of 6 criteria and failed to prove it was not luck.
- **Real capital:** opens only after a list of 10 conditions, including passing a sealed period and 180 live days. Until then, the system sends no orders.

## Availability

In development, with no public download. The source code is private. Past results do not guarantee gains, and nothing here is investment advice.
