# ScalpScope AI - Vercel Optimized

A Next.js screenshot-based scalp analysis web app. Users upload a chart screenshot and receive a conservative quick scalp result:

- BUY / SHORT / NO_TRADE
- Confidence score
- Entry plan
- Stop loss
- TP1 / TP2
- Risk/reward
- Key levels
- Invalidation notes
- Screenshot quality check
- Dark / Light / System theme selector

## Important

This is educational decision-support software only. It does not guarantee profit, win rate, or trading success. Always verify the setup manually and use proper risk management.

## Vercel optimization included

- `app/api/analyze/route.ts` uses `runtime = "nodejs"`
- `maxDuration = 30` for AI screenshot analysis
- `dynamic = "force-dynamic"` for fresh API responses
- `vercel.json` also sets the route function duration
- Client-side screenshot compression before API upload
- Environment-only OpenAI key handling
- Theme selector with `system`, `light`, and `dark`

## Local setup

```bash
npm install
cp .env.example .env.local
```

Add your OpenAI API key:

```bash
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4.1-mini
```

Run locally:

```bash
npm run dev
```

Open:

```bash
http://localhost:3000
```

## Deploy on Vercel

1. Push this folder to GitHub.
2. Go to Vercel > Add New > Project.
3. Import the GitHub repo.
4. Keep framework preset as `Next.js`.
5. Add environment variables:

```bash
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4.1-mini
```

6. Deploy.

## Best screenshot format

Upload a clean chart screenshot with:

- Candlesticks visible
- Timeframe visible
- Price scale visible
- Recent price action visible
- Indicators visible if you use them
- No heavy cropping

## Recommended future upgrades

1. Connect live OHLCV data from Binance, Twelve Data, Polygon, or Alpha Vantage.
2. Add server-side technical indicator confirmation.
3. Add user login and analysis history.
4. Add a paper trading journal.
5. Add backtesting to validate signal logic.
