# Albion Refining Manager

**Windows desktop application · v0.17 test build · In development**

An independent companion tool for Albion Online players focused on resource refining, market analysis and investment planning. It uses public Albion Online Data Project market data and local calculations; it does not automate gameplay or access game memory.

## Features

- Market comparison across cities, five resource categories, tiers and enchantments; price age, historical averages and opportunity alerts.
- Budget-based refining plans, purchase and sale routes, market fees, Premium, resource returns and focus allocation.
- Local inventory, orders, investment records and financial statistics.
- Tier-based specialization tree with automatic saving and estimated focus costs.
- Persistent SQLite storage separate from application installation, with migration and backup mechanisms.
- Floating local rule-based assistant (beta), categorized settings and custom dialogs.

## Technology

Electron, Node.js, JavaScript, HTML/CSS, SQLite, public AODP API, electron-builder / NSIS.

## Test build

The Windows installer v0.17 has been built by the project owner. The installer is distributed through GitHub Releases. No source code or historical binaries are published here.

**[Download for Windows — v0.17 BETA](https://github.com/Hanzikkk/Hanzikkk/releases)**

Open the Albion Refining Manager release and select the EXE under Assets.

- Filename: `AlbionRefiningManager_Setup_v0.17.exe`
- Status: experimental; not independently tested on Windows. Back up existing data before updating.

## Development history

See [CHANGELOG.md](CHANGELOG.md) for the version-by-version history.

## Known limitations

Some base focus costs and rounding rules remain unverified. Market data can be stale or incomplete. Orderbook depth is not fully integrated into optimization; repeated use of returned resources and automatic historical aggregation remain unfinished. The 10 GiB storage threshold is not a guaranteed physical file-size cap. The assistant is rule-based, not a trained language model. Results are estimates, not guaranteed in-game profits.

## Polski opis

Niezależna aplikacja desktopowa do analizy rynku, planowania refiningu i zarządzania inwestycjami w Albion Online. Projekt rozwijany iteracyjnie, obecnie w fazie testów. Korzysta z publicznego API oraz lokalnej bazy danych, bez ingerencji w klienta gry.

Projekt nie jest oficjalnym produktem Albion Online ani Sandbox Interactive.
