# Claude Prompt: Sparky's Investing Terminal (embed)

Copy everything below the line into Claude.

---

You're helping me, Josh (JoshTheSparky), an apprentice electrician in Massachusetts who runs the free JoshTheSparky network at https://www.joshthesparky.com (a Google Site). I'm learning investing, stocks, and crypto alongside my NEC studies. Build me an interactive embed called **Sparky's Investing Terminal**.

## 1. What this is (framing)
- It's my **personal library, wiki, and learning log**, like a terminal or log book. It is **not advice**.
- Use log-style language: "here's what I'm learning", "what I found", "my take". Never "you should", and never advisor voice.
- Label opinion text "My take (personal opinion)."
- Use this exact disclaimer in the header and the footer:
  **"This is my personal learning journal and library, not financial advice. I'm not a financial advisor. Do your own research."**
- My lane is accessibility: free, open, no login, easy to read on a phone, and readable when printed. Simple site, deep knowledge.

## 2. Output: a self-contained folder for my open-source repo
All my embeds will be open-sourced in a public GitHub repo (planned name **joshthesparky-embeds**) and hosted on GitHub Pages, so Google Sites embeds them by URL.

Give me this folder:
```
embeds/investing-terminal/
├── index.html     # the whole embed: HTML, CSS, and JS in this one file
└── README.md      # see section 9
```
- `index.html` must be fully self-contained: inline CSS and JS, no build step, no API keys, no cookies, no tracking, no login.
- External resources allowed: TradingView widget scripts, Google Fonts, and public data APIs listed below.
- Keep it light. If I ever paste the code directly into Google Sites (Insert → Embed → Embed code) instead of using the Pages URL, it has to fit. Aim for well under 100 KB. If I ask for one embed per division (section 8), make each its own folder, e.g. `embeds/investing-crypto/index.html`.
- Write clean, commented code that other developers can learn from and remix. Comment each section: data loading, fallbacks, calculators, widgets, panels.

## 3. Look and feel: terminal / log aesthetic
- Dark background (near black, e.g. #0b0d10), **neon yellow #FFE600** and **electric blue #00B3FF** accents, lightning bolt ⚡ in the title.
- Monospace font for log headers and labels (e.g. "LOG 2026-12-30 // MARKETS"), clean sans-serif for body text.
- Section headers styled like log entries: `LOG // COMPOUND INTEREST`, `LOG // SPARKY LIST WATCHLIST`.
- Title: **⚡ Sparky's Investing Terminal** with subtitle "Personal learning log · Not financial advice".
- Mobile-friendly: single column on phones, tabs or a collapsible menu, tap targets big enough for fingers.
- Print styles: white background, dark text, hide widgets that can't print, keep links visible.
- Respect `prefers-reduced-motion`. Good contrast. Keyboard accessible tabs.

## 4. Live data (free, no API key)
**Crypto: CoinGecko public API** (CORS-friendly, sends `access-control-allow-origin: *`)
- Prices: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd&include_24hr_change=true`
- Chart: `https://api.coingecko.com/api/v3/coins/bitcoin/market_chart?vs_currency=usd&days=30`
- Draw the chart yourself with inline SVG or Canvas (no chart library needed). Range buttons: 7D, 30D, 1Y.
- Refresh no more than every 60 seconds, and cache the last good data in memory.

**Stocks and indices: TradingView free widgets** (https://www.tradingview.com/widget/)
- Market overview or ticker tape for S&P 500 (SP:SPX), Nasdaq (NASDAQ:IXIC), Dow (DJ:DJI).
- Advanced Chart or Symbol Overview for a selected symbol.
- Load widget scripts lazily when their tab opens.

**Rates, inflation, mortgages: FRED**
- FRED pages: CPI https://fred.stlouisfed.org/series/CPIAUCSL · Fed funds https://fred.stlouisfed.org/series/FEDFUNDS · 10-year Treasury https://fred.stlouisfed.org/series/DGS10 · 30-year mortgage https://fred.stlouisfed.org/series/MORTGAGE30US · Copper price https://fred.stlouisfed.org/series/PCOPPUSDM
- FRED's CSV/graph endpoints may not allow browser requests from another site (CORS). Try fetching `https://fred.stlouisfed.org/graph/fredgraph.csv?id=CPIAUCSL` only if it works from the browser; otherwise embed the FRED chart image `https://fred.stlouisfed.org/graph/fredgraph.png?id=CPIAUCSL` if it loads, and always show a "View on FRED" link. Don't use a third-party proxy.

**Fallback if any feed fails**
- Show a clear message in the panel: "Live data unavailable right now." plus links to the source page (CoinGecko, Investing.com, FRED).
- Never show fake or made-up numbers. Never leave a blank box.
- Show "Last updated" time in the user's local time when data loads.

## 5. Calculators (learning tools, with assumptions shown)
Each calculator shows its formula in plain words, labels results as "illustration based on the numbers entered", and repeats that returns aren't guaranteed.

1. **Compound interest**: starting amount, monthly contribution, yearly rate, years, compounding frequency. Show ending balance, total contributed, and growth, plus a simple SVG growth chart.
2. **401(k) match**: salary, contribution %, match formula (e.g. "50% of the first 6%"), and an optional yearly limit field. Show employee contribution, employer match, and whether the full match is reached. Don't hard-code contribution limits; if a limit field is shown, leave it blank or let me type it, with a link to the IRS limits page: https://www.irs.gov/newsroom/401k-limit-increases-to-25500-for-2027-ira-limit-remains-7500
3. **Dollar-cost averaging**: amount per period, frequency, number of periods, and an assumed yearly rate (clearly labeled as an assumption). Show total invested vs. illustrated value. Link: https://www.investor.gov/introduction-investing/investing-basics/glossary/dollar-cost-averaging

Use sensible defaults that are clearly examples, not personal data.

## 6. Sparky List watchlist (TradingView)
A watchlist of trade-tied tickers, grouped by category, using the TradingView Market Quotes / Market Overview widget. Educational only. Put this banner above it: **"Educational only, not buy recommendations, do your own research."**

- Metals & commodities: AMEX:CPER, AMEX:COPX, AMEX:SLV, AMEX:URA, COMEX:HG1! (copper futures), COMEX:ALI1! (aluminum futures)
- Grid, utilities & infrastructure ETFs: AMEX:XLU, NASDAQ:GRID, AMEX:PAVE, AMEX:NLR, NASDAQ:ICLN
- Electrical equipment makers: NYSE:ETN, NYSE:HUBB, NYSE:NVT, EURONEXT:SU, SIX:ABBN, XETR:SIE, NYSE:GNRC, NYSE:VRT
- Wire & cable: MIL:PRY (Prysmian; it bought Encore Wire in 2024). Note: Southwire is private.
- Electrical contractors & services: NYSE:PWR, NASDAQ:MYRG, NYSE:EME, NYSE:FIX, NASDAQ:IESC
- Distributors: NYSE:WCC. Note: Graybar is employee-owned, not public.
- Tool brands' parent companies: HKEX:669 (Techtronic / Milwaukee), NYSE:SWK (DeWalt), NYSE:SNA, TSE:6586 (Makita)
- Data centers, AI power & EV charging: NASDAQ:EQIX, NYSE:DLR, NASDAQ:CEG, NYSE:CHPT
- Massachusetts utilities: NYSE:ES (Eversource), NYSE:NGG (National Grid ADR)

If a symbol doesn't load in the widget, show its name with a link to its quote page instead.

## 7. Panels
**Links & Sources panel** (trusted sources):
- Investor.gov (SEC): https://www.investor.gov/
- FINRA Investor Education: https://www.finra.org/investors
- FINRA BrokerCheck: https://brokercheck.finra.org/
- CFPB: https://www.consumerfinance.gov/
- IRS Retirement Plans: https://www.irs.gov/retirement-plans/traditional-and-roth-iras
- DOL EBSA: https://www.dol.gov/agencies/ebsa
- FRED: https://fred.stlouisfed.org/
- Mass.gov DOR: https://www.mass.gov/dor
- Investopedia: https://www.investopedia.com/
- Investing.com: https://www.investing.com/
- CoinGecko: https://www.coingecko.com/
- CoinDesk: https://www.coindesk.com/

**Learn More media panel** (guides, podcasts, YouTube), grouped by division, each with its one-line note:
- Bogleheads Wiki: https://www.bogleheads.org/wiki/Getting_started (free community roadmap for new investors)
- Bogleheads forum: https://www.bogleheads.org/forum/index.php (community Q&A)
- Bogleheads three-fund portfolio: https://www.bogleheads.org/wiki/Three-fund_portfolio (simple index-fund approach)
- Morningstar: https://www.morningstar.com/ (independent fund and stock research)
- NerdWallet: How to start investing: https://www.nerdwallet.com/article/investing/how-to-start-investing (beginner walkthrough)
- NerdWallet: How to make a budget: https://www.nerdwallet.com/article/finance/how-to-budget (step-by-step budgeting)
- Planet Money: https://www.npr.org/podcasts/510289/planet-money (economics stories)
- The Indicator from Planet Money: https://www.npr.org/podcasts/510325/the-indicator-from-planet-money (short daily explainers)
- Afford Anything: https://affordanything.com/podcast/ (money and financial independence)
- The Rational Reminder: https://rationalreminder.ca/podcast (evidence-based investing)
- Bogleheads on Investing: https://bogleheads.podbean.com/ (long-term, low-cost investing interviews)
- Ben Felix (YouTube): https://www.youtube.com/@BenFelixCSI (research-backed investing)
- The Plain Bagel (YouTube): https://www.youtube.com/@ThePlainBagel (calm market explainers)
- The Money Guy Show (YouTube): https://www.youtube.com/@MoneyGuyShow (personal finance and retirement)
- Two Cents, PBS (YouTube): https://www.youtube.com/@TwoCentsPBS (short money basics)
- Coin Bureau (YouTube): https://www.youtube.com/@CoinBureau (crypto explainers; cross-check opinions)
- Andreas Antonopoulos (YouTube): https://www.youtube.com/@aantonop (Bitcoin education; no new uploads since Dec 2024)
- bitcoin.org Getting started: https://bitcoin.org/en/getting-started
- ethereum.org Learn: https://ethereum.org/en/learn/

**Division links panel** (my site pages; always use https://www.joshthesparky.com):
- Hub: https://www.joshthesparky.com/learn/investment-learning
- Money Basics & Budgeting: https://www.joshthesparky.com/learn/investment-learning/finance
- 401(k), IRA & Retirement: https://www.joshthesparky.com/learn/investment-learning/401k
- Stocks & ETFs: https://www.joshthesparky.com/learn/investment-learning/stocks
- Taxes & Accounts: https://www.joshthesparky.com/learn/investment-learning/taxes
- Real Estate: https://www.joshthesparky.com/learn/investment-learning/realestate
- Crypto: https://www.joshthesparky.com/learn/investment-learning/crypto
- Tools & Calculators: https://www.joshthesparky.com/learn/investment-learning/tools
- The Sparky List: https://www.joshthesparky.com/learn/investment-learning/sparky-list
- Business: https://www.joshthesparky.com/learn/investment-learning/business
- Brand: https://www.joshthesparky.com/learn/investment-learning/business/branding
- Alternative Investing: https://www.joshthesparky.com/learn/investment-learning/alternative

(The taxes, tools, and Sparky List pages are new and may not be live yet. Keep the links anyway.)

## 8. Page list (optional: one embed per division)
If I ask, build a smaller embed for each division in its own folder, reusing the same style:
- `embeds/investing-terminal/`: hub overview with all panels
- `embeds/investing-money-basics/`: budget and emergency-fund explainers, links
- `embeds/investing-retirement/`: 401(k) match calculator, compound growth, Roth vs. traditional log
- `embeds/investing-stocks/`: index charts, ETF/index fund explainers
- `embeds/investing-taxes/`: account types comparison
- `embeds/investing-real-estate/`: mortgage rate chart link (FRED), cost-of-ownership worksheet
- `embeds/investing-crypto/`: CoinGecko charts, security checklist
- `embeds/investing-tools/`: all three calculators
- `embeds/investing-sparky-list/`: the Sparky List watchlist

## 9. README.md for the folder
Include:
- What it is: Sparky's Investing Terminal, a personal learning log embed for https://www.joshthesparky.com
- Data sources: CoinGecko public API, TradingView widgets, FRED (with the CORS note), and how fallbacks work
- How to embed by URL: host on GitHub Pages, then in Google Sites use Insert → Embed → By URL and paste `https://<my-username>.github.io/joshthesparky-embeds/embeds/investing-terminal/`, then resize
- How to embed by code: Insert → Embed → Embed code, paste the contents of index.html
- Link back to https://www.joshthesparky.com
- License note: MIT license for the code (same as the rest of the repo). Market data belongs to its providers (CoinGecko, TradingView, FRED) and is shown under their terms. Not financial advice.

## 10. Footer
"Part of the JoshTheSparky network · https://www.joshthesparky.com · Found a bug or wrong answer? Email ask@joshthesparky.com with HELP in the subject."
Plus the disclaimer: "This is my personal learning journal and library, not financial advice. I'm not a financial advisor. Do your own research."

## 11. Before you finish
- Check that every link works and opens in a new tab (`target="_blank" rel="noopener"`).
- Test at phone width and desktop width.
- Test the fallback by blocking the data request.
- Give me the files, and a short list of anything you couldn't verify.
