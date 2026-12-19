# eCloud

**A paper-trading app for crypto, US stocks and Indonesian stocks.** Start with $10,000 of practice money, place market and limit orders, and follow your profit and loss. No real money, broker or wallet is involved.

**Live demo: [ecloud-six.vercel.app](https://ecloud-six.vercel.app)**

![eCloud promo](assets/promo/ecloud-promo.gif)

> The source code is in a private repository. This repository is the public showcase: previews, screenshots, features and the tech stack.

## Motion

![Reveal, number ticker, slider and order confirmation](assets/promo/ecloud-motion.gif)

## Features

- **Paper account.** $10,000 of practice cash, a 0.1% fee per fill, and you can reset the account at any time.
- **Live crypto prices.** The top 50 coins by market cap come from the CoinGecko API, with 7-day sparklines and charts for 1D, 1W, 1M and 3M. If the network is down, the app uses the last cached prices, and if there is no cache it uses clearly labelled sample prices.
- **US stocks.** Twelve large US stocks with simulated prices that move every few seconds, so there is always something to trade.
- **Indonesian stocks (IDX).** Twelve IDX stocks, including BBCA, BBRI, BMRI, TLKM, ASII, GOTO and ANTM.
  - Prices are shown in rupiah and simulated.
  - Shares trade in lots of 100.
  - Trades settle in your USD cash at a sample exchange rate that is shown in the app.
  - A chip shows whether the IDX session (09:00–16:00 WIB) is open.
- **Market and limit orders.**
  - A limit order that can trade right away fills at the market price.
  - Otherwise the cash or shares it needs are set aside until it fills or you cancel it.
  - Open orders show a progress bar for how close the price is to your limit.
- **Portfolio.**
  - Balance, total return, and realised and unrealised profit and loss.
  - A breakdown of your holdings across crypto, US stocks, Indonesian stocks and cash.
- **Activity.** Open orders you can cancel, and history grouped by day. Tap a row to see its fill price, fee and the time it was placed.
- **Watchlist.** Star any coin or stock to keep it in one place.
- **Motion and sound.**
  - Prices and balances roll digit by digit when they change.
  - Screens fade in from the bottom, one element after another.
  - Asset pages slide in from the right.
  - Short sounds play for buy, sell, limit fills, errors and confirmations. They are generated in the browser, and a switch turns them off.
  - Animations are reduced when the device asks for less motion.
- **Works offline.** The account, watchlist and orders are saved in the browser.

## Previews

| | |
|---|---|
| ![Paper trading](assets/previews/preview-1.png) | ![Indonesian stocks](assets/previews/preview-2.png) |
| ![Order sheet](assets/previews/preview-3.png) | ![Limit orders](assets/previews/preview-4.png) |
| ![Activity](assets/previews/preview-5.png) | ![Live crypto prices](assets/previews/preview-6.png) |

Promo video: [ecloud-promo.mp4 on Google Drive](https://drive.google.com/file/d/1Awedidh_1YVWMa0RYfcJP5cDky11_fYO/view)

## Screenshots

### Mobile

| | | |
|---|---|---|
| ![Home, empty](assets/screenshots/mobile-01-home_empty.png) | ![Home with positions](assets/screenshots/mobile-02-home.png) | ![Explore crypto](assets/screenshots/mobile-03-explore.png) |
| ![Indonesia tab](assets/screenshots/mobile-04-idx.png) | ![IDX stock detail](assets/screenshots/mobile-05-asset_idx.png) | ![Buying lots](assets/screenshots/mobile-06-sheet_idx.png) |
| ![Order confirmed](assets/screenshots/mobile-07-done.png) | ![Limit sell](assets/screenshots/mobile-08-limit_sheet.png) | ![Not enough cash](assets/screenshots/mobile-09-error.png) |
| ![Limit order filled](assets/screenshots/mobile-10-limit_filled.png) | ![Activity](assets/screenshots/mobile-11-activity.png) | ![Order details](assets/screenshots/mobile-12-activity_expanded.png) |
| ![Reset dialog](assets/screenshots/mobile-13-reset_dialog.png) | | |

### Desktop

| | |
|---|---|
| ![Home](assets/screenshots/desktop-home.png) | ![Indonesia](assets/screenshots/desktop-idx.png) |
| ![IDX stock detail](assets/screenshots/desktop-asset_idx.png) | ![Activity](assets/screenshots/desktop-activity_expanded.png) |

The screenshots were taken from the running app with Playwright. Crypto prices in them are live CoinGecko data from the time of capture. Stock prices are simulated.

## Tech stack

- React 19 and TypeScript 5.9, built with Vite 8
- A pure TypeScript paper-trading engine (orders, reservations, fills, valuation), covered by Vitest unit tests
- CoinGecko public API for crypto markets and price history, with a cache and sample-data fallback
- Hand-built SVG charts, sparklines and illustrations; no chart library
- Web Audio API for interface sounds; CSS motion based on the Material 3 motion tokens
- Inter Variable font (SIL Open Font License), self-hosted through Fontsource
- Local storage for the account, orders and watchlist; hash routing, deployable as static files

## Source code

The code lives in a private repository. Here it is on GitHub:

![Private repository on GitHub](assets/source/private-repo.png)

## Notes

- eCloud is a practice tool. It does not place real trades, and its stock prices are not real quotes.
- Crypto market data: [CoinGecko](https://www.coingecko.com/).
- The illustrations, icons, sounds and logo were made for this project.
