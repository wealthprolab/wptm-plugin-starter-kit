# WPTM Plugin Starter Kit (`v1.0`)

Build custom **Pine Script v6** setup plugins that plug directly into **WPTM Engine Core v1.2** and **WPTM Engine Pro v1.2** using the standardized 4-channel Data Window bus.

## 4-Channel Bus Contract

Every plugin must emit these four plots **at the end of the script** using `display = display.data_window`:

| Channel Name | Type | Accepted Values |
| :--- | :--- | :--- |
| `WP_Signal` | `int` / `float` | `1` = Long, `-1` = Short, `0` = Flat / Reset |
| `WP_Entry_Price` | `float` | Stop-entry price, or `0.0` for Market Order |
| `WP_Stop_Loss` | `float` | Structural SL price, or `0.0` for Engine ATR/Points fallback |
| `WP_Setup_ID` | `int` | Locked integer tag (`199` default in starter template) |

## Quick Wiring Steps in TradingView

1. Load **WPTM Engine** and your plugin indicator onto the same chart.
2. Open **WPTM Engine → Settings → Inputs** and bind all 4 `WP_*` source dropdowns to your plugin's plots (do **not** leave them on `close`).
3. Gate all signal logic on `barstate.isconfirmed` to avoid repainting.
4. Keep visual plots on `display = display.pane` so the Data Window holds strictly the 4 bus channels.

## Disclaimer

Analytical charting template only — not financial, investment, or SEBI-registered advisory services.
