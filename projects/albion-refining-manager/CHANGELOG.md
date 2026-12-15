# Changelog

Historical versions are documented for portfolio purposes only. Early prototype entries are summarized where detailed release notes are unavailable. Current test version: v0.19.2.

| Version | Update name | Changes |
|---|---|---|
| v0.1 | Initial Prototype | Initial HTML proof of concept for refining calculations. |
| v0.2 | Prototype Iteration | Continued development of the HTML prototype; exact change list unavailable. |
| v0.3 | Prototype Iteration | Continued interface and calculation prototyping; exact change list unavailable. |
| v0.4 | Prototype Iteration | Further prototype development; exact change list unavailable. |
| v0.5 | Refining Prototype | Final early HTML prototype phase before desktop packaging. |
| v0.6 | Desktop Foundation | Electron desktop packaging for Windows and SQLite persistence. |
| v0.7 | Live Market Data | Public AODP current-price integration. |
| v0.8 | Market History & Alerts | Historical price retrieval and opportunity notifications. |
| v0.9 | Market Simplification | Streamlined market interface. |
| v0.10 | Interface & Optimizer | Interface revisions and budget-based refining optimization. |
| v0.11 | Focus Specialization | Specialization tree and focus cost calculations. |
| v0.12 | Tier & Enchantment | Separate tier and enchantment selection; automatic saving. |
| v0.13 | Resource Returns | Resource return rate calculations integrated into refining plans. |
| v0.14 | Orderbook Preview | Experimental raw orderbook preview; endpoint and depth calculations not fully validated. |
| v0.15 | Database Separation | Independent data directory, migration, uninstall data-retention prompt and 10 GiB soft storage threshold. |
| v0.16 | Storage & Optimizer Consistency | Latest-price table, migration backup, deduplication, 90-day history loading and rejection of invalid optimizer results. |
| v0.16.1 | Interface & Consistency Patch | Version label correction, themed confirmation dialogs, scrollbars, opportunity popups and alert queue. |
| v0.17 | Settings & Assistant Beta | Categorized settings, floating assistant chat, local conversation history, rule-based market and inventory analysis, silent development launcher and Windows installer configuration. |

| v0.18 | Transport Logistics & Assistant Upgrade | Cargo estimates, equipment settings, owned mount library, transport recommendations, assistant improvements and GitHub Releases updater. |
| v0.18.1 | Transport Data & Assistant Patch | Horse and ox catalogue, icons, partial resource weights, assistant improvements and update artifact configuration. |
| v0.18.2 | Transport & Updater Fix | Centered update dialog, data retention changes, desktop shortcuts, expanded mount catalogue and public mount price lookup. |
| v0.19 | Refining Optimizer Overhaul | Multi-stage production chains, consolidated shopping tables and orders, optimization modes and compact interface. |
| v0.19.1 | Optimizer & Order Improvements | Grouped sales and refining rows, focus columns, price age warnings, purchase checklist and estimated material balance. |
| v0.19.2 | Dynamic Purchase Tracking | Manual price adjustments, partial purchase batches, weighted average prices, remaining quantities and dynamic cost/profit forecasts. |

## v0.19.2 — Current test release

Purchase tracking supports multiple manually recorded batches at different prices while retaining original planned prices. Consolidated orders recalculate projected costs and profits. Market fees and material returns remain estimates; transport costs are not deducted from forecasts. Transport equipment coverage is incomplete. Automatic updating was tested successfully by the project owner in earlier v0.18 builds; the latest calculations still require practical validation.

## v0.17 — Test release

### Distribution
The project owner built an NSIS Windows installer. Electron is packaged with the application; users should not need a separate Node.js installation. Windows installation and uninstall behavior still require practical validation.

### Interface
Settings grouped by purpose, floating assistant overlay accessible from other tabs, and consistent themed dialogs inherited from v0.16.1.

### Assistant
Local rule-based responses use application data to help inspect opportunities, inventory and financial results. A trained local language model is not yet integrated.

### Data and calculations
Existing SQLite data location and refining engine retained. Market data is sourced from public APIs only. No automatic in-game actions.

### Outstanding work
Windows regression testing, exact focus calibration, market depth, reuse of returned materials, database aggregation and maintenance, installer shortcut options and optional local language model integration.

Historical update names are descriptive portfolio labels rather than verified original release titles.
