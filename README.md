# MEXC Live Trading Stats

![MEXC Live Trading Stats live app with the markets table, prices, volume and buy share](assets/mexc-live-stats-desktop.png)

Live: [logicencoder.com/mexc-app](https://logicencoder.com/mexc-app/)

This is my test of optimisation: how to process a lot of real-time data, add it up and draw it for many visitors at once without wasting resources.

MEXC Live Trading Stats shows who is buying and who is selling on the MEXC spot market, pair by pair. The price tells you that something moved; here you can look at the trades behind it. The app records the trades of every USDT pair it follows from the public feed of the exchange. From them it builds a table of the markets, views of the whole market with unusual volume and how many pairs are being bought, and for each pair its order flow and history, order-book liquidity, signs of bots, what a usual day looks like, a comparison of MEXC and Gate.io, and the trades as they come. It all arrives live, without reloading the page.

## Tech stack

| Layer | Technologies |
|---|---|
| Pages | WordPress plugin in PHP |
| Interface | JavaScript, SVG charts |
| Live data | WebSocket |
| Data service | Python, FastAPI |
| Storage | PostgreSQL |

## Markets

**Markets** is the table of all tracked USDT pairs, the biggest 24-hour volume first. For each pair you see the price, 24-hour change, volume, buy share (how much of the volume takers bought), number of trades and bot score. Every column sorts, and you can search by ticker or by the name of the coin. **Ticker**, **Name** and **Both** choose how a pair is written, and you can have 25, 50, 100 or all rows on a page. A pair without trades in the last 24 hours shows dashes. Delisted pairs disappear by themselves.

Six tiles in the same view say how the whole market is doing: active pairs, total 24-hour volume, the buy side of that volume, the most traded pair, the top gainer and how many pairs have a bot score of 50 or more.

Put a star next to a pair and it goes to **Favourites**, a table with only your pairs and a strip of chips with their 24-hour change. They are kept in your browser. When you have none yet, the most traded pairs are suggested.

## Unusual volume

Something is going on with a coin and you want to know where. **Unusual volume** ranks the pairs whose last full hour was busier than that hour usually is. "Usual" is the median volume of the same hour on the previous 7 days. So that small pairs do not fill the list, a pair must have traded at least $10,000 in the hour and must have traded on at least 3 of those days.

Up to 50 pairs are listed with volume, usual volume, the ratio to usual, the ratio to the same hour yesterday, buy share, net taker flow, price change within the hour and trades. A click on a row opens the pair.

![MEXC Live Trading Stats Unusual volume: pairs whose last full hour was busier than usual, with volume, ratios, net and price change](assets/mexc-live-stats-unusual-volume.png)

## Market breadth

One coin can go up while everything else is being sold. **Market breadth** shows in how many of the active USDT pairs takers bought more than they sold in the last full hour, with a sentence that compares it with the 7-day median, the number of active pairs and the net flow of the whole market.

The line shows that share per hour for 7 days, against the 50 % line and the 7-day median. Two more charts show net taker flow and total volume per hour across all pairs over the same 7 days. Point at an hour in any of them and you read it in all three.

![MEXC Live Trading Stats Market breadth: share of pairs bought more than sold, with net flow and volume per hour over seven days](assets/mexc-live-stats-market-breadth.png)

## About & links

**About & links** has a summary of the market with its current figures, rendered on the server, and links to the other Logic Encoder apps. Under it are three live lists for 24 hours: most traded pairs, biggest gainers and biggest losers. A pair needs at least $10,000 of volume to be a gainer or a loser, so pairs with almost no trading do not lead the lists.

## Pair overview and chart

![MEXC Live Trading Stats Pair overview for BTC/USDT: last price, tiles, price sparkline, price range and volume split](assets/mexc-live-stats-pair-overview.png)

When you open a pair, you see its last price and one sentence: whether buyers or sellers lead, and how the price stands against 24 hours ago and against the volume-weighted average price (VWAP). Next to it is a small line of the latest trades and six tiles: change, volume, trades, VWAP, net flow and bot score.

**Price range** puts the last price, the open and the VWAP between the lowest and highest price of 24 hours, and rates the volatility against the pair's own median daily range of the last 7 full days. **Volume** splits the 24-hour volume into what takers bought and sold, in USDT and in the coin, with net flow, the buy/sell ratio and the share of whales.

What is a whale here? Every pair has its own limit: an order at or above the pair's 99th percentile order size over 7 days, and at least $1,000. Fills with the same timestamp and side count as one taker order.

**Chart** draws buy and sell volume side by side over 1, 3, 6 or 12 hours, or 1, 3 or 7 days, in USDT or in the coin. Point at a column and you read the buys and sells of that period.

![MEXC Live Trading Stats Chart: buy against sell volume per hour over one day for BTC/USDT](assets/mexc-live-stats-volume-chart.png)

## Order flow

**Order flow** compares buy and sell trades by count and by volume: all trades, buys and sells, their ratio, the average buy and sell in USDT and the buy share of the volume.

**Trade size** tells you who trades here, small or big ones. It splits trades into under $10, $10 to $100 and $100 or more, and gives the pair's own p50, p90 and p99 order sizes over 7 days, its whale limit, the average trade, the average time between trades against the usual pace of the pair, and the largest trade of the day with its side and time. **Buy share per hour** draws the last 24 hours as bars above or below the 50 % line.

![MEXC Live Trading Stats Order flow: trade counts, averages, trade size bands and the buy share of every hour](assets/mexc-live-stats-order-flow.png)

## Flow history

**Flow history** goes further back: 24 hours in steps of 5 minutes, or 7 or 30 days by the hour. The tiles are net taker flow, price change, volume, whale net flow, whale share and price impact. Price impact says how much the price moves for $100,000 of net taker buying, and it needs at least 12 steps to be computed.

One sentence says whether the flow was big enough to explain the move of the price. Three charts under each other show price, cumulative net flow and whale net flow.

![MEXC Live Trading Stats Flow history over seven days: price, cumulative net flow and whale net](assets/mexc-live-stats-flow-history.png)

## Liquidity

A price on the screen is not what you pay when you buy for more money. **Liquidity** shows what an order would really cost. It looks at 100 price levels on each side of the order book, now and over 24 hours, 7 days or 30 days.

You see the spread in basis points and the average cost of a market buy for $1,000, $10,000 and $100,000 against the mid price, with the cost of selling below each. There is also the depth within ±2 % of the mid price and how much of it are bids. Spread and costs are compared with the pair's own median over the range. When the 100 levels are not enough for a $100,000 order, it is marked as not fillable. Charts draw the spread, the cost of a $10,000 buy, the depth and the bid share.

![MEXC Live Trading Stats Liquidity: spread, cost of a market buy, depth and bid share over 24 hours](assets/mexc-live-stats-liquidity.png)

## Bot activity

**Bot activity** gives a score from 0 to 100: how much of the pair's taker orders repeats like a machine in the last 24 hours. It looks for four patterns: **Repeated sizes**, **Regular timing**, **Round lots** and **Bursts**. Each has its own bar, so you see which one gave the pair away.

You also see the rank of the pair among all active pairs, how many pairs are in each 10-point band, its score per hour over 7 days and the 20 most bot-like pairs of the last 24 hours.

![MEXC Live Trading Stats Bot activity: four pattern checks, bot score across all pairs and the most bot-like pairs](assets/mexc-live-stats-bot-activity.png)

A pair traded mostly by bots looks like this:

<img src="assets/mexc-live-trading-stats-coin-bots.png" width="420" alt="Bot activity card with a score of 99.2 out of 100 and bars for repeated sizes, regular timing, round lots and bursts">

## Hourly

![MEXC Live Trading Stats Hourly: buy, sell, net, trades and buy share of each of the last 24 hours](assets/mexc-live-stats-hourly.png)

**Hourly** is a simple table of the last 24 hours, one row per hour: buy volume, sell volume, net, buy share and a bar that compares the hour with the busiest one. Every column sorts, and the volumes switch between USDT and the coin together with the chart.

## Typical day

Is this a lot for this coin, or is it always like this in the afternoon? **Typical day** compares today, hour by hour in UTC, with a usual day of the pair. Usual is the median of the same hour on up to 30 earlier days, with a band where the middle half of those days was. It needs 3 full days of history.

The tiles give today so far against the usual by this time, the hour in progress, the last full hour, the busiest and quietest hours and how big a usual day is.

![MEXC Live Trading Stats Typical day: volume of each UTC hour today over the usual median and range](assets/mexc-live-stats-typical-day.png)

## MEXC vs Gate

**MEXC vs Gate** puts the pair next to the same pair on Gate.io over the last 24 hours. You see the price gap now in basis points of the Gate price, the usual and the widest gap over the 5-minute steps in which both exchanges traded, what share of the volume of both belongs to MEXC, and the 24-hour volume of each.

**Who moves first** tries to find which exchange goes ahead. It correlates 10-second price moves over the last 6 hours with Gate shifted 10 to 30 seconds against MEXC, and it names a leader only when one direction is clearly stronger. Charts draw the gap per 5-minute step and MEXC's volume share per hour.

![MEXC Live Trading Stats MEXC vs Gate: price gap over 24 hours and the MEXC share of volume per hour](assets/mexc-live-stats-mexc-vs-gate.png)

## Live trades

**Live trades** is the tape: trades as they happen, the newest on top, with time, price, amount, USDT value and side. When it runs too fast, **Freeze** holds the list so you can read it, and new trades wait in a queue. **TXT**, **CSV** and **JSON** download up to the last 500 trades. Above the list, **Recent activity** draws buy and sell volume for each of the last 6 hours, with trades per hour and the 6-hour totals of buys and sells.

![MEXC Live Trading Stats Live trades: recent activity per hour beside the tape of the latest trades](assets/mexc-live-stats-live-trades.png)

## About the pair

**About** describes the pair in a few sentences with its current figures. It lists the facts (symbol, base currency, exchange, volume and volume rank, price change, buy volume share, trades, volatility, last update), explains every figure in a glossary and shows which pairs are next to it by 24-hour volume. The address of the page remembers the open pair and section, so when you copy the link, the other person sees the same view.

## Pair pages

Every tracked pair also has its own page at `/mexc/{PAIR}/`, for example [BTCUSDT](https://logicencoder.com/mexc/BTCUSDT/). It is rendered on the server, so it can be read without JavaScript. On it are the price, 24-hour change, volume, buy and sell split, trade analytics, bot signals, the last 6 hours and a 24-hour hourly table, a note on where the data come from and how fresh they are, related pairs and a link to the live app.

## Settings

**Settings** let you make it your own, and they are kept only in your browser. You choose one of three dark themes (Console, Aurora, Terminal), the text font (Inter, IBM Plex Sans, Manrope, Lato or the system font), the font of the numbers, comfortable or compact density and smooth or reduced motion. You can have one section at a time or all sections of a pair on one long page. And there are rows per page, the default range of the chart, compact or full numbers, local time or UTC, and whether live updates run or pause.

---

Private code: [mexc-live-stats](https://github.com/logicencoder/mexc-live-stats)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
