# StableScan · Live Stablecoin Terminal

A live, keyless dashboard for the stablecoin market — total supply, dominance, **peg integrity**, mint/burn flows, chain coverage, and history. Pulls from the **DeFiLlama** stablecoins API (supply, market cap, history) and **CoinGecko** (peg price). No API key, no backend, no build step — one static folder.

Works as a normal website **and** installs as a real app on iPhone, iPad, Android, and desktop (installable PWA, offline app-shell, safe-area aware, light/dark).

## What's new in this version

- **Redesigned "instrument" UI** — a precision terminal aesthetic (JetBrains Mono + Inter), refined ink palette, and a light mode. Theme is remembered and follows your system by default.
- **Peg Integrity gauge (signature)** — the top panel plots every tracked coin as basis-point deviation from `$1.0000`. Tightly-pegged coins collapse into one "holding within ±5 bp" pill; anything drifting gets its own labelled marker. A header chip summarizes overall health: **Stable / Watch / Depeg**.
- **Sortable, filterable markets** — tap any column header to sort; filter by symbol or name. Desktop gets a dense table; phones get tap-friendly cards.
- **Tap any asset** for a detail sheet: peg price, dominance, 24h/7d/30d supply change, a circulating-supply sparkline, and every chain it's deployed on.
- **Live auto-refresh** every 60s with a countdown ring (pauses when the tab is hidden; heavy history/peg charts refresh at most every 5 min to respect rate limits). Manual refresh any time.
- **Mobile-native layout** — bottom tab bar (Overview · Markets · Charts · Flows) with scroll-spy, iOS safe-area insets, standalone status bar, and 44px touch targets.
- **Installable PWA** — web app manifest, maskable icons, and a service worker that caches the app shell for offline launches.

## Run it

It's static. Any static host works. Locally:

```bash
# from this folder
python3 -m http.server 8080
# open http://localhost:8080
```

> Open it through a server (not `file://`) so the service worker and "Install" button work.

### Deploy to GitHub Pages
Commit this folder to your repo and enable Pages (Settings → Pages → deploy from branch). All paths are relative, so it works from a project subpath like `https://<user>.github.io/Stablescan/`.

## Install as an app

- **iPhone / iPad (Safari):** Share → **Add to Home Screen**. It launches full-screen with its own icon and status bar.
- **Android (Chrome) & desktop (Chrome/Edge):** use the **Install** button in the header, or the browser's install prompt.

## Files

```
index.html            the whole app (markup + styles + logic)
manifest.webmanifest  PWA metadata (name, icons, theme)
sw.js                 service worker (offline app shell)
icons/                app + maskable + favicon icons
```

## Data sources

- `stablecoins.llama.fi` — market cap, circulating supply, history, chains, peg price
- `api.coingecko.com` — 30-day USDT/USDC peg price chart

Both are public and keyless. If CoinGecko rate-limits the peg chart, the panel says so and the live peg gauge stays populated from DeFiLlama.
