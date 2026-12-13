# NeuroTrade

A trading bot I've been building for Hyperliquid perpetuals, using LightGBM, quantitative signals, and exchange-side protection.

## December 7–13, 2026 update

This week I moved the live bot and market scanner to an Ubuntu Server VM on Proxmox. I also tightened the handoff between the two processes, fixed the daily loss check to use realized exchange activity, and added a shadow test for a BTC volatility gate. The next build is a read-only web dashboard. The server gives it a place to read the same scan results, signals, order state, and fills that I currently check in separate windows.

I develop the current trading engine under the name **NeuroTrade2** and plan to bring it forward under the **NeuroTrade** name. This public repository is the project overview and development record. The links at the end cover the earlier updates.

## How the system runs

`run_all.py` finds markets, trains candidate models, and decides whether to propose a switch. `live.py` reads the active market and model, manages open positions, and decides whether a fresh signal can become an order. They run as separate processes on the VM.

```mermaid
flowchart TB
    subgraph Research["run_all.py · Discover, train, and select"]
        R1["Shortlist Hyperliquid movers and recent listings"] --> R2["Check volume and refresh closed five-minute candles"]
        R2 --> R3["Train LightGBM candidates and replay held-out data"]
        R3 --> R4{"Does a challenger qualify and outrank the active market?"}
        R4 -->|Yes| R5["Queue the market and model"]
        R4 -->|No| R1
    end

    subgraph Trading["live.py · Trade and manage risk"]
        L1["Reconcile exchange positions and orders"] --> L2{"Queued switch?"}
        L2 -->|Flat and clear| L3["Install the selected model and switch markets"]
        L2 -->|Position or pending entry| L4["Manage exits and wait"]
        L2 -->|No switch queued| L5["Score the active market from the latest closed candle"]
        L3 --> L5
        L5 --> L6{"Directional signal and entry checks pass?"}
        L6 -->|Yes| L7["Submit the entry and protect the fill"]
        L6 -->|Hold or blocked| L8["Log the decision"]
        L7 --> L8
        L8 --> L1
        L4 --> L1
    end

    R5 --> L2
```

In one-hour scan mode, the recent move determines which markets move up the shortlist. The scanner judges the candidates on a longer, chronological replay. A candidate needs at least five replay trades, positive modeled returns after fees, and a macro F1 score above a simple majority-class baseline. If a batch produces no better eligible candidate, the current market stays selected and discovery continues.

### The main parts today

| Part | What it does |
|---|---|
| Market data | Hyperliquid perpetuals supply closed five-minute candles and volume. Live decisions also use quotes, order book data, and the exchange's position and order state. |
| Discovery and replay | `run_all.py` and `tools/research_models.py` shortlist markets, train LightGBM on CPU, and use held-out candles to replay entries and fixed exits with estimated fees. |
| Trading signals | `core/unified_signal.py` combines the model's **LONG**, **SHORT**, or **HOLD** with quantitative checks such as trend, momentum, VWAP, and order flow. A high confidence score can be a strong **HOLD**. The live loop polls about every 15 seconds and uses closed five-minute candles for signals. |
| Execution | `exchange/trade_manager.py` checks buying power and uses immediate-or-cancel limit orders with bounded entry slippage, or post-only orders for configured markets. It reconciles the position using exchange-reported fills. |
| Risk and state | `risk/account_manager.py`, the live loop, and the trade manager apply account limits, track positions, and verify protection and order state on Hyperliquid. |
| Records and research | Scan and replay reports, the live log, exchange fill exports, and a local SQLite BTC shadow journal provide the inputs for reviewing decisions and building the dashboard. |

The model has four modes. Each uses five-minute candles with a different training label window and initial stop and target settings.

| Mode | Label window |
|---|---:|
| Scalp | 40 minutes |
| Normal | 60 minutes |
| Swing | 80 minutes |
| Hype | 120 minutes |

## My risk system

- **Before an entry.** The bot checks the signal against recent price direction and trade sanity checks, then verifies leverage, buying power, and proposed exposure. Cooldowns, consecutive-loss controls, and one filled entry per closed signal candle help prevent repeat orders.
- **At the account level.** The daily loss limit uses realized P&L for standard Hyperliquid perpetuals since the machine's midnight. Fill fees and funding count toward the limit. The current defaults set the daily entry cutoff at 5% of account equity and check total position notional plus the proposed order against 200% of equity. Reaching the daily limit or losing access to the day's P&L pauses new entries.
- **After a fill.** The bot puts the fixed stop on Hyperliquid first, then places the take-profit order. If it cannot confirm the initial stop, it attempts an emergency close. For supported perps, native reduce-only trailing can run alongside the backup stop. The bot verifies a replacement before canceling the prior stop. Actual stop fills can slip past the trigger price.
- **When changing direction or market.** Smart Flip requires qualifying opposite signals on two closed candles and confirmation that the old position is flat. Market rotation waits for the current positions and pending entry orders to clear. While waiting, the live loop keeps managing exits. It also checks exchange state during startup and at intervals, and pauses automated trading on positions it cannot safely attribute to the bot.

## What improved this week

| Change | What it improved |
|---|---|
| **Moved to a Linux VM** | The live process and scanner now run on Ubuntu Server LTS under Proxmox, with CPU-based LightGBM. I connect from Windows over SSH and can edit the project with VS Code Remote SSH. The VM holds the models, logs, and journals in one place for the dashboard to read. |
| **Fixed startup on Python 3.10** | Pinned a compatible NumPy version for the indicator library and added the missing Matplotlib dependency to the Conda environment. I verified the bot reached startup on the VM. |
| **Improved discovery and rotation** | Added the one-hour shortlist, compared challengers with the active market, and gave queued switches priority before another entry. The scanner keeps scouting while a handoff waits and starts training again promptly when it clears or expires. One overnight run logged six live market switches. |
| **Recovered from temporary failures** | Fixed a traceback after protected fills, restored live logging, and added retries for recoverable exchange errors. Incomplete replay batches are held back from publishing a new selection. |
| **Fixed the daily loss check** | The account risk system now uses exchange fills and funding to calculate the realized daily result, including across restarts. A failed history check blocks new entries. |
| **Added the BTC calm shadow test** | A background recorder saves the volatility of the last 60 completed one-minute BTC returns. The report applies the 6.7 basis-point threshold to actual entry times and compares after-fee results with keeping the same number of trades at random. The CSV report uses Hyperliquid's already-net P&L so it counts fees once. |

On an initial sample of 71 closed positions with matching BTC data, the 6.7 bps cutoff kept 26 trades and performed about the same as random picks matched by market and day. A looser 10 bps cutoff kept 55 trades and had the strongest net result among the cutoffs I tried on that sample. That's an exploratory result. The next comparison uses fresh fills, with the BTC recorder in shadow mode.

## Next up · The frontend

The first dashboard will be a read-only web app running alongside the bot on the VM. I'll open it in a browser from Windows. It will bring together the views I currently check in the scanner terminal, the live terminal, and Hyperliquid.

| View | What I want to see |
|---|---|
| **Server and bot status** | Whether the scanner and live process are running, when each last updated, and recent errors. |
| **Market scanner** | One-hour movers, the shortlist, held-out replay results after estimated fees, and why each candidate qualified or was skipped. |
| **Live decisions** | The active market and mode, the latest LONG, SHORT, or HOLD, the confidence and skip reason, and the status of any queued switch. |
| **Positions and risk** | Exchange-confirmed positions, protective orders, fills, exposure, realized daily P&L, and any active risk limits. |
| **Shadow research** | The BTC volatility reading at each entry, which trades each threshold would skip, and the after-fee comparison with the same trade count. |

I’ll start with a small read-only data service on the VM and build the dashboard around those views. I also want to set up managed services for startup and recovery, then continue the fresh-fill gate comparison and test whether 15- and 30-minute context improves the five-minute entries.

## Earlier updates and trade history

The Dec. 7 update includes a summary of 195 fills across seven markets. It covers two sampled periods with different markets and position sizes. The figures sum the export's P&L field across entries and exits, including fill fees. Multiple close fills can belong to one position.

| Export sample | Fill rows | Close rows | Net P&L (USDC) |
|---|---:|---:|---:|
| Dec. 7–23, 2025 | 110 | 55 | −0.5386 |
| Nov. 25–Dec. 7, 2026 | 85 | 42 | +0.4323 |
| ZETA within the 2026 sample | 40 | 20 | +1.1363 |
| Full export | 195 | 97 | −0.1063 |

[Dec. 7 development update](https://github.com/newfiechic/NeuroTrade/blob/0c560837ebd3f9ff2d529e558d07cb0cf08d7ab1/README.md) · [Trade-history summary CSV](docs/trade-history-summary.csv) · [April 2026 project overview](https://github.com/newfiechic/NeuroTrade/blob/3c2a49ac7e61e50ce6f05570819226a1b1667d43/README.md)
