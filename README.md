# MEXC Live Trading Stats

![MEXC Live Trading Stats live app with the markets table, prices, volume and buy share](assets/mexc-live-stats-desktop.png)

[MEXC Live Trading Stats](https://logicencoder.com/mexc-app/) shows who is buying and who is selling on the MEXC spot market, pair by pair, for traders and analysts who want the trade flow behind a price move. It records the trades of every tracked USDT pair from the exchange's public feed and turns it into a market table, market-wide views of unusual volume and buying breadth, and per-pair sections for order flow, flow history, order-book liquidity, bot activity, the typical trading day, a MEXC against Gate.io comparison and a live trade tape. Prices and trades arrive over a WebSocket without reloading the page.

## Tech stack

| Layer | Technologies |
|---|---|
| Pages | WordPress plugin in PHP; the app page and one server-rendered page per pair with JSON-LD structured data |
| Interface | Plain JavaScript with its own SVG charts, no chart library; fonts served from the plugin |
| Live data | WebSocket with MessagePack frames; REST polling every 30 seconds when the socket is down |
| Data service | Python, FastAPI, asyncpg; subscribes to MEXC's public protobuf trade and best-price streams at 100 ms and samples the REST order book |
| Storage | PostgreSQL; 5-minute trade summaries kept 90 days, hourly summaries kept with no end date, order-book samples kept 30 days |
| Hosting | Two data servers; the page checks both and switches to the second when the first stops answering |

## Markets

**Markets** lists the tracked USDT pairs sorted by 24-hour volume, with price, 24-hour change, volume, buy share (the share of volume that takers bought), number of trades and bot score. Every column sorts, the search box matches the ticker or the coin name, **Ticker**, **Name** and **Both** choose how a pair is labelled, and the table shows 25, 50, 100 or all rows per page. A pair without trades in the last 24 hours shows dashes. While the table is open it reloads every 30 seconds. The pair list is checked against the exchange catalogue every hour, so delisted pairs drop out.

Six market tiles in the same view sum up the whole market: active pairs, total 24-hour volume, the buy-side share of that volume, the most traded pair, the top gainer and the number of pairs with a bot score of 50 or more.

A star next to a pair adds it to **Favourites**, a filtered table and a strip of chips with each favourite's 24-hour change. Favourites are kept in this browser; with none yet, the view suggests the most traded pairs.

## Unusual volume

**Unusual volume** ranks pairs whose last full hour was busier than that hour usually is. "Usual" is the median volume of the same hour on the previous 7 days, and a pair is compared only when it traded at least $10,000 in the hour and traded on at least 3 of those days. Up to 50 pairs are listed with volume, usual volume, the ratio to usual, the ratio to the same hour yesterday, buy share, net taker flow, price change within the hour and trades. The table refreshes every 5 minutes and a click on a row opens the pair.

![MEXC Live Trading Stats Unusual volume: pairs whose last full hour was busier than usual, with volume, ratios, net and price change](assets/mexc-live-stats-unusual-volume.png)

## Market breadth

**Market breadth** gives the share of active USDT pairs where takers bought more than they sold in the last full hour, a sentence comparing it with the 7-day median, the number of active pairs and the market-wide net flow. A 7-day hourly line plots that share against the 50 % line and the 7-day median; two more charts show net taker flow per hour and total volume per hour across all pairs over the same 7 days. Pointing at any chart reads out that hour in all three.

![MEXC Live Trading Stats Market breadth: share of pairs bought more than sold, with net flow and volume per hour over seven days](assets/mexc-live-stats-market-breadth.png)

## About & links

**About & links** shows a server-rendered summary of the market with its current figures and links to the other Logic Encoder apps, followed by three live ranked lists: most traded pairs, biggest gainers and biggest losers over 24 hours. Gainers and losers count only pairs with at least $10,000 of volume, so pairs with almost no trading do not lead the lists.

## Pair overview and chart

![MEXC Live Trading Stats Pair overview for BTC/USDT: last price, tiles, price sparkline, price range and volume split](assets/mexc-live-stats-pair-overview.png)

Opening a pair shows its last price, a sentence on whether buyers or sellers lead and how the price sits against 24 hours ago and the volume-weighted average price (VWAP), a sparkline of the latest trades and six tiles: change, volume, trades, VWAP, net flow and bot score. **Price range** places the last price, the open and the VWAP between the 24-hour low and high, and rates volatility against the pair's own median daily range of the last 7 full days. **Volume** splits the 24-hour volume into taker buys and sells in USDT and in the coin, with net flow, the buy/sell ratio and the whale share.

A whale order is an order at or above the pair's own 99th percentile order size over 7 days, and at least $1,000. Fills that share a timestamp and side count as one taker order.

**Chart** plots buy against sell volume as paired columns over 1, 3, 6 or 12 hours, 1, 3 or 7 days, in USDT or in the coin; pointing at a column reads out that period's buys and sells.

![MEXC Live Trading Stats Chart: buy against sell volume per hour over one day for BTC/USDT](assets/mexc-live-stats-volume-chart.png)

## Order flow

**Order flow** compares buy and sell trades by count and by volume: trades, buy and sell trades, their ratio, the average buy and sell in USDT and the buy volume share. **Trade size** splits trades into under $10, $10 to $100 and $100 or more, and gives the pair's own p50, p90 and p99 order sizes over 7 days, its whale threshold, the average trade, the average time between trades against the pair's usual pace, and the largest trade of the day with its side and time. **Buy share per hour** draws the last 24 hours as bars above or below the 50 % line.

![MEXC Live Trading Stats Order flow: trade counts, averages, trade size bands and the buy share of every hour](assets/mexc-live-stats-order-flow.png)

## Flow history

**Flow history** covers 24 hours in 5-minute buckets, or 7 or 30 days in hourly buckets. Tiles give net taker flow, price change, volume, whale net flow, whale share and price impact, the fitted price move per $100,000 of net taker buying, which needs at least 12 buckets. One sentence says whether the flow was large enough to explain the price move. Three aligned charts show price, cumulative net flow and whale net flow per bucket.

![MEXC Live Trading Stats Flow history over seven days: price, cumulative net flow and whale net](assets/mexc-live-stats-flow-history.png)

## Liquidity

**Liquidity** reads one order-book sample per pair every 5 minutes, 100 price levels a side, over 24 hours, 7 days or 30 days. Tiles give the spread in basis points, the average cost of a $1,000, $10,000 and $100,000 market buy against the mid price (the sell cost below each), the depth within ±2 % of the mid price and the bids' share of that depth; spread and costs are compared with the pair's own median over the range. A $100,000 order that the 100 levels cannot fill is marked as not fillable. Charts plot spread, the cost of a $10,000 buy, depth and bid share per sample.

![MEXC Live Trading Stats Liquidity: spread, cost of a market buy, depth and bid share over 24 hours](assets/mexc-live-stats-liquidity.png)

## Bot activity

**Bot activity** scores from 0 to 100 how much of the pair's taker order flow repeats mechanically in the last 24 hours. Four patterns are measured against the share that chance alone would give: **Repeated sizes** (chance level 20 %), **Regular timing** (2 %), **Round lots** (5 %) and **Bursts**, the same size repeated within one second (1 %). Only the part above chance counts, and one strong pattern is enough for a high score. Each pattern shows the measured share as a bar with a tick at the chance level. The section also shows the pair's rank among all active pairs, how many pairs fall into each 10-point band, the pair's score per hour over 7 days and the 20 most bot-like pairs of the last 24 hours, counting pairs with at least 6 scored hours and $50,000 of volume.

![MEXC Live Trading Stats Bot activity: four pattern checks, bot score across all pairs and the most bot-like pairs](assets/mexc-live-stats-bot-activity.png)

A pair traded mostly by bots looks like this:

<img src="assets/mexc-live-trading-stats-coin-bots.png" width="420" alt="Bot activity card with a score of 99.2 out of 100 and bars for repeated sizes, regular timing, round lots and bursts against their chance levels">

## Hourly

![MEXC Live Trading Stats Hourly: buy, sell, net, trades and buy share of each of the last 24 hours](assets/mexc-live-stats-hourly.png)

**Hourly** is a table of the last 24 hours, one row per hour, with buy volume, sell volume, net, buy share and a bar of the hour's volume against the busiest hour. Every column sorts, and volumes switch between USDT and the coin together with the chart.

## Typical day

**Typical day** compares today's volume per UTC hour with the pair's usual day: the median of the same hour on up to 30 earlier days, with a band for the middle half of those days. It needs 3 full days of history. Tiles give today so far against the usual by this time, the hour in progress, the last full hour, the busiest and quietest hours and the size of a usual day.

![MEXC Live Trading Stats Typical day: volume of each UTC hour today over the usual median and range](assets/mexc-live-stats-typical-day.png)

## MEXC vs Gate

**MEXC vs Gate** puts the pair next to the same pair on Gate.io over the last 24 hours. Tiles give the price gap now in basis points of the Gate price, the usual and the widest gap over the 5-minute steps in which both exchanges traded, MEXC's share of the two exchanges' volume and the 24-hour volume of each. **Who moves first** correlates 10-second price moves over the last 6 hours with Gate shifted 10 to 30 seconds against MEXC, and names a leader only when one direction is clearly stronger. Charts plot the gap per 5-minute step and MEXC's volume share per hour; the comparison refreshes every 5 minutes.

![MEXC Live Trading Stats MEXC vs Gate: price gap over 24 hours and the MEXC share of volume per hour](assets/mexc-live-stats-mexc-vs-gate.png)

## Live trades

**Live trades** lists the pair's trades as they happen, newest first, with time, price, amount, USDT value and side. **Freeze** holds the list for reading while new trades are queued, and **TXT**, **CSV** and **JSON** download up to the last 500 trades. Above it, **Recent activity** charts buy and sell volume for each of the last 6 hours, with trades per hour and the 6-hour buy and sell totals.

![MEXC Live Trading Stats Live trades: recent activity per hour beside the tape of the latest trades](assets/mexc-live-stats-live-trades.png)

## About the pair

**About** describes the pair in a few sentences with its current figures, lists the pair facts (symbol, base currency, exchange, volume and volume rank, price change, buy volume share, trades, volatility, last update), explains each figure in a glossary, and ranks the pairs next to it by 24-hour volume. The address of the page keeps the open pair and section, so a copied link opens the same view.

## Pair pages

Every tracked pair also has its own page at `/mexc/{PAIR}/`, for example [BTCUSDT](https://logicencoder.com/mexc/BTCUSDT/), rendered on the server so it reads without JavaScript. It carries the price, 24-hour change, volume, buy and sell split, trade analytics, bot signals, the last 6 hours and a 24-hour hourly table, a note on the data source and freshness, related pairs and a link to the live app. The figures come from one stats response reused for 30 seconds; when the data service is down, the last response up to 6 hours old is shown with a "stale since" line. A pair that is no longer tracked answers 410 Gone.

## Settings

**Settings** are kept in this browser only. They choose one of three dark themes (Console, Aurora, Terminal), the text font (Inter, IBM Plex Sans, Manrope, Lato or the system font), the numbers font, comfortable or compact density, smooth or reduced motion, one section at a time or every pair section on one long page, rows per page, the default chart range, compact or full numbers, local time or UTC, and whether live updates run or pause.

---

Private code: [mexc-live-stats](https://github.com/logicencoder/mexc-live-stats)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
