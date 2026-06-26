    ETF Intelligence Dashboard — NSE India

A single   page, interactive dashboard analyzing 328 ETFs listed on the NSE (National Stock Exchange of India), built with plain HTML/CSS/JS and Chart.js — no build step, no backend, no framework.

   [Live demo](   )     —   (update this link once GitHub Pages is enabled — see below)  

![dashboard preview](   ) <!       optional: add a screenshot to /assets and link it here       >

       Features

        Overview     — KPI cards (total ETFs, market value, gainers/losers, average/best returns), a 365‑day return distribution, top‑10 volume leaders, and a category return breakdown
        Top 10 ETFs     — ranked by a transparent weighted composite score, with rank badges, 52‑week position bars, and score bars
        Sector Analysis     — Chart.js bar/doughnut charts for category returns, return distribution, and value traded by sector, plus a 30D‑vs‑365D performance quadrant
        Methodology     — a documented 5‑step data pipeline (ingestion → cleaning → stats → normalization → scoring) and the exact scoring formula used

       Scoring methodology

Each ETF's composite score is a weighted blend of three normalized (MinMaxScaler, 0–1) metrics:

| Metric | Weight | Rationale |
|         |         |         |
| 365‑day return | 50% | Captures structural, longer   term performance |
| 30‑day return (momentum) | 30% | Reduces mean   reversion risk |
| Traded value (liquidity) | 20% | Ensures execution quality for larger orders |

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
normed = scaler.fit_transform(df[['365D_PCT', '30D_PCT', 'VALUE']])

df['SCORE'] = (
    0.50    normed[:, 0] +       1   yr return
    0.30    normed[:, 1] +       30d momentum
    0.20    normed[:, 2]         liquidity
)

top10 = df.nlargest(10, 'SCORE')
```

       Tech stack

    HTML5 / CSS3 (custom properties, CSS grid, no framework)
    Vanilla JavaScript (DOM rendering — no React/Vue/build step)
    [Chart.js 4.4.1](https://www.chartjs.org/) via CDN
    Google Fonts — DM Sans / DM Mono

       Data

        Source:     NSE India, market watch ETF export (`MW   ETF   26   Jun   2026.csv`)
        Processing:     Pandas (cleaning, type casting, statistics) + scikit   learn `MinMaxScaler` (normalization)
    All data currently lives inline in the `DATA` object inside `index.html`'s `<script>` tag — there is no API or database behind this dashboard.

       Running locally

No build step required — just open the file directly:

```bash
open index.html            macOS
    or
start index.html           Windows
```

Or serve it (recommended, avoids any local file:// quirks):

```bash
python3    m http.server 8000
```

Then visit `http://localhost:8000`.

       Deploying to GitHub Pages

1. Push this repo to GitHub.
2. Go to     Settings → Pages    .
3. Under "Build and deployment," choose     Deploy from a branch    , then select the `main` branch and `/ (root)` folder.
4. Save. Your dashboard will be live at:
   `https://<your   username>.github.io/<repo   name>/`

       Updating with new data

Replace the `DATA` object inside the `<script>` tag in `index.html` with freshly processed numbers (e.g. the next trading day's NSE export run through the same cleaning/scoring pipeline). The KPI cards, tables, and charts all render dynamically from that object — no other markup changes are needed for a routine data refresh.

       Disclaimer

This dashboard is for informational purposes only. Rankings are data   driven and     not investment advice    .

       License

Released under the [MIT License](LICENSE).
