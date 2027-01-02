# Albion Wingman

**Windows desktop application · v0.25.6 test build · In development**

An independent companion tool for Albion Online players focused on resource refining, market analysis and investment planning. It uses public Albion Online Data Project market data and local calculations; it does not automate gameplay or access game memory.

Formerly **Albion Refining Manager**. Existing local data and the update channel are retained.

[Albion Wingman website](https://albion-wingman.aleksyhanzewniak4.chatgpt.site) · [Join the Discord community](https://discord.gg/nD44TNhceM) · [Windows releases](https://github.com/Hanzikkk/Hanzikkk/releases/latest)

## Features

- **Dashboard and profile** show stock, sales, profit, orders, gathering, guild, alliance, Focus and LP. Switch between raw and refined stock.
- **Portrait and frame** are experimental. On first connection per character per launch, recognized IDs can load images from [albion-icons](https://github.com/oscarxdev/albion-icons). Images are cached locally. Missing IDs keep the previous image. Manual selection is available.

- **Black Market** in Caerleon shows observed buy and sell prices, order depth and seven-day trading volume. Compare city prices before taxes and transport.
- **Character** shows Focus and Learning Points and automatically saves detected gathering and refining levels by character name. This is on by default and requires passive monitoring. You can disable character readings separately in Settings. Missing readings leave existing levels intact.

- Search 10,089 item variants in 18 categories by Polish or English name. Filter by tier, enchantment and quality. Compare Buy and Sell prices and their timestamps across six cities, with optional Brecilien. The catalog uses [Albion game data](https://github.com/ao-data/ao-bin-dumps).
- The resource market retains manual refresh, historical averages and opportunity alerts. Manage automatic refresh and category monitoring in **Ustawienia → Rynek i API**.
- Gathering sessions display fame to one decimal place and reuse icons during updates.
- Budget-based refining plans, purchase and sale routes, market fees, Premium, resource returns and focus allocation.
- Manual entry and market prices for raw T1 hide, wood and rock. The compact optimizer shows the budget after reserves and groups advanced settings and transport in expandable sections.
- Sort active gathering sessions by tier, quantity or estimated value within each resource group. The app remembers your choice.
- Record bulk sales by city, resource and form. Review quantities and suggested prices across tiers before saving. Gross sales revenue appears next to the stock valuation.
- Record completed player trades and stock removals by city. The warehouse shows three suggested prices, units sold and gross revenue. Reserved items stay in stock. The app does not interact with the game market.
- Opportunity filters apply to live offers, alerts and the 48-hour history view. Choose the minimum drop, tier, enchantment, cities and resource types. Sales and removals are listed separately in groups of ten.
- Review raw and refined materials separately before saving a screenshot import. The app learns from form corrections locally and tracks form accuracy from v0.20.4 onward. Earlier stock entries remain unchanged.
- The warehouse displays separate raw and refined sections with 115 refined material icons. Prices, stock adjustments and sales distinguish materials of the same tier by form.
- Saved screenshot imports include item details, quantities and estimated silver. The percentage of entries left unchanged is tracked separately for tier, enchantment and quantity. Starting with v0.20.1, the detection metric counts correctly identified resource types. Manually added rows reduce both detection and overall accuracy. These metrics depend on user review.
- Stock and sale search accept queries such as `skura 42` for Skóra T4.2 without changing the text you enter.
- Warehouse valuation uses the lowest sell offers recorded across cities in the last 24 hours. Missing prices are flagged. Availability groups identical resources by city, tier, enchantment and form while retaining individual entries in the log.
- Local inventory, orders, investment records and financial statistics.
- Tier-based specialization tree with automatic saving and estimated focus costs.
- Persistent SQLite storage separate from application installation, with migration and backup mechanisms.
- Floating local rule-based assistant (beta), categorized settings and custom dialogs.
- Transport planning with cargo estimates, owned mount library, mount recommendations and public market prices for supported mounts.
- Multi-stage refining chains, consolidated shopping tables by city, production balances and combined investment orders.
- Manual purchase batches at different prices, weighted average costs, remaining quantities and dynamic profit forecasts.
- Automatic Windows updates through GitHub Releases; update detection and installation were successfully tested by the project owner.

- Gathering session history (20 per page) with timestamps, destination city, resource counts, fame and estimated value at save time. Separate refining and gathering statistics.
- Searchable warehouse, local inventory screenshot recognition, gathering specializations, 48-hour opportunity history and optional Windows startup.

- Session duration and color-coded comparisons of hourly quantity, silver and fame with earlier sessions. A combined score of 100% represents the historical average.

## Gathering and inventory

Passive monitoring is enabled by default and requires Npcap x64. You can turn it off in Settings. It reads incoming gathering events locally. A single monitor is selected automatically. With multiple displays, select the game screen on first use. For manual screen import, open the inventory with 80% UI scale and small slots. Review quantities and enchantments before saving. Local patterns can be reset or exported. This is an independent beta project.

## Technology

Electron, Node.js, JavaScript, HTML/CSS, SQLite, public AODP API, electron-builder / NSIS.

## Test build

The current test version is v0.25.6. It shows resource cluster counts on Avalon maps and estimates Learning Points spent per gathered resource. It includes a Black Market opportunity scanner, zoomable Roads of Avalon maps, a party loot logger and a damage and healing meter. Windows installers are distributed through GitHub Releases; source code is not published here.

**[Download for Windows — v0.25.6 BETA](https://github.com/Hanzikkk/Hanzikkk/releases/latest)**

Select the EXE under Assets for a first installation. Existing installations with the updater can check for updates. Release metadata and blockmaps support automatic updates.

If you use v0.19.6, see an update error, or tested a build labeled 1.19.x, run the 0.20.2 installer manually to resume automatic updates. The installer is unsigned. Save your work before starting an in-app update. The app shows download progress and requests a silent install and restart. Windows may still ask for administrator approval. Manual installation keeps the setup wizard.

Status: experimental; back up existing data before updating.

## Development history

See [CHANGELOG.md](CHANGELOG.md) for the version-by-version history.

## Known limitations

Some base focus costs and rounding rules remain unverified. Market data can be stale or incomplete. Orderbook depth is not fully integrated into optimization; material return reuse is estimated and automatic historical aggregation remains unfinished. The 10 GiB storage threshold is not a guaranteed physical file-size cap. The assistant is rule-based, not a trained language model. Transport equipment coverage is incomplete, some weights are estimated, mount prices require manual refresh, and transport costs are not yet deducted from projected profits. Purchase tracking is manual. Results are estimates, not guaranteed in-game profits.

## Polski opis

W zakładce Rynek znajdziesz Black Market w Caerleon, ceny skupu i sprzedaży, zlecenia oraz porównanie miast. Postać pokazuje Focus i punkty nauki. Rozpoznane poziomy zbieractwa i refiningu zapisują się automatycznie. Odczyt postaci można wyłączyć w Ustawieniach niezależnie od zbieractwa.

Albion Wingman to dawna aplikacja Albion Refining Manager. Nowy pulpit pokazuje magazyn, sprzedaż i aktywną sesję. W zakładce Postać możesz wybrać portret i ramkę, gdy gra nie udostępni ich identyfikatorów.

Niezależna aplikacja desktopowa do analizy rynku, planowania refiningu i zarządzania inwestycjami w Albion Online. Wersja v0.25.6 BETA obejmuje wieloetapowe plany refiningu, zbiorcze listy zakupów, rekomendacje transportowe, rejestr zakupów partiami i automatyczne aktualizacje. Dodano również historię sesji zbieractwa, statystyki, wyszukiwanie w magazynie, import ekwipunku z ekranu i opcjonalny autostart. Historia pokazuje czas trwania oraz tempo zbierania względem wcześniejszych sesji. Magazyn wycenia stan według najniższych zapisanych cen sprzedaży z 24 godzin i łączy identyczne surowce w obrębie miasta. Historia zbieractwa pokazuje po 20 sesji na stronie. Dodano ręczne wprowadzanie i wycenę skóry, drewna i kamienia T1. Optymalizator pokazuje budżet po odjęciu rezerwy. Przy jednym monitorze import wybiera ekran automatycznie. W magazynie można rejestrować sprzedaż i usunięcia wolnych sztuk. Aplikacja podpowiada ceny i sumuje przychód brutto. Historia importu z ekranu pokazuje wycenę i udział pozycji zapisanych bez poprawek. Filtry okazji obejmują spadek ceny, tier, enchant i miasta. Historia sprzedaży pokazuje po 10 wpisów. Import lepiej rozpoznaje zaklęte surowce i mierzy, ile pozycji wykrywa bez ręcznego uzupełniania. W okazjach można wybrać rodzaje surowców. Wyszukiwarki w magazynie rozpoznają np. „skura 42” jako skórę T4.2. Po zatwierdzeniu aktualizacji aplikacja pokazuje postęp pobierania i uruchamia się ponownie po instalacji. Jeśli aktualizator zgłasza błąd, zainstaluj ręcznie v0.25.6. Projekt pozostaje w fazie testów. Korzysta z publicznego API oraz lokalnej bazy danych, bez ingerencji w klienta gry.

Projekt nie jest oficjalnym produktem Albion Online ani Sandbox Interactive.
