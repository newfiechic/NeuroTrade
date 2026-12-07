# NeuroTrade

A trading bot I've been building for Hyperliquid perpetuals, using LightGBM, quantitative signals, and exchange-side protection.

## December 2026 update

When I put up the public README in April 2026, I had the basic loop in place. NeuroTrade could collect five-minute candles, train models, backtest a few modes, and send orders to Hyperliquid. I was still working out which signals held up live and what happened when a fill, a stop, or a reversal behaved differently from the replay.

The newer working build has been called **NeuroTrade2** while I develop it. I plan to bring it forward under the **NeuroTrade** name. The code in this public repository is still the April snapshot. This update describes what I've built and tested since then.

## What changed in the newer build

**Discovery can do the first pass for me.** I used to start with a list of markets. The scanner can now shortlist Hyperliquid movers and recently seen listings using volume and available candle history. I can rank by 24-hour movement or use closed candles to check the last hour. That is how a market I hadn't been following, like ZETA, can end up in a backtest. Live rotation compares challengers with the current market. If the current market still leads or ties, it stays. If another qualifies and leads, the bot queues the handoff and waits for the exchange to confirm the current position is flat and pending entries are clear. The scanner shows when it's waiting and starts a fresh search when a queued candidate expires.

**I've fixed how the bot handles stops and repeat entries.** The working build supports native, reduce-only trailing stops on standard Hyperliquid perps, alongside a fixed backup stop. After a favorable move, it can tighten that backup and verify the replacement before canceling the prior stop. I also added a guard against re-entering a market on the same closed signal candle after a fill. Smart Flip waits for two closed candles with a qualifying opposite signal and verifies the old position is flat before trying the other side. Live stop fills can still slip past their trigger price.

**Training, replay, and live use the same five-minute candle interval.** Scalp, normal, swing, and hype train different models with label windows of 40, 60, 80, and 120 minutes. They also use different initial stop and target settings. I can replay LightGBM alone, add the candle-based quant filters, or compare trend continuation and range reversal on the same saved candidate. The replay uses estimated fees and fixed exits. Live adds the order book and has its own execution and exit behavior.

## How I read confidence now

A high score can be a strong **HOLD**. I used to see numbers that made different problems look alike. The reports now separate the model's HOLD, LONG, and SHORT scores, the signals that clear the entry checks, and average confidence on trades that actually execute. A missing live model shows an unavailable signal, and a replay with no fills shows average trade confidence as **n/a**.

For selection I look at the held-out replay, including the trade count, net return after estimated fees, and macro F1 against a majority-class baseline. This gives me a way to ask whether the model adds anything and whether the setups that actually traded held up after costs.

## What the trade history shows

The export contains **195 fills across seven markets** in two sampled periods. The figures below sum the exported P&L field across both open and close rows, which already reflects the recorded fill fees. A close row is a fill, so multiple close fills can belong to one position.

| Export sample | Fill rows | Close rows | Net P&L (USDC) |
|---|---:|---:|---:|
| Dec. 7–23, 2025 | 110 | 55 | −0.5386 |
| Nov. 25–Dec. 7, 2026 | 85 | 42 | +0.4323 |
| ZETA within the 2026 sample | 40 | 20 | +1.1363 |
| Full export | 195 | 97 | −0.1063 |

The newer sample is encouraging. ZETA contributed most of the gains in that period, and I still had losses elsewhere. The two periods cover different markets and sizes, so I’m treating the export as a development record. [Download the trade-history summary CSV](docs/trade-history-summary.csv)

## What I'm testing next

I'm focusing on which signals make sense in a clean trend, which ones work around a range, and how much fees, spread, and stop slippage change the result. I want to keep comparing ML-only and quant-assisted entries on data the model hasn't seen. I’d also like to test 15- and 30-minute context alongside the five-minute entries.

For a front end, I'd start with a read-only dashboard where I can see trending candidates, why a signal passed or was skipped, the active market and queued switch, and the exchange's actual protective orders and fills. That's the information I currently check across the scanner terminal, the live terminal, and Hyperliquid.

<details>
<summary>April 2026 README, architecture, and setup for this snapshot</summary>

# NeuroTrade - This is the older version. New one to follow later.

An algorithmic trading bot for Hyperliquid DEX using machine learning, quantitative filters, and adaptive risk management.

## Overview

NeuroTrade is a full-stack crypto trading system that combines ML signal generation with multi-layer quantitative validation to trade perpetual futures on Hyperliquid. It runs on 5-minute candles, supports multiple trading modes, and includes a complete pipeline from data collection through live execution.

## Architecture

```
run_all.py          ← Full pipeline runner
├── tools/generate_training_data.py   ← Fetch & label OHLCV data
├── tools/trainer.py                  ← Train LightGBM models
├── sim/run_backtest.py               ← Backtest with realistic simulation
├── tools/plot_signals.py             ← Visualize signals
└── tools/select_best_models.py       ← Select top 2 models for live trading

live.py             ← Live trading loop
├── core/unified_signal.py            ← ML + quant signal pipeline
├── exchange/trade_manager.py         ← Order execution with IOC ladder
├── exchange/hyperliquid_api.py       ← Market data & position queries
├── risk/account_manager.py           ← Account-level risk controls
└── core/position_manager.py          ← Position state tracking
```

## Trading Modes

| Mode | Timeframe | Use Case |
|------|-----------|----------|
| scalp | ~30 min forward | Fast moves, tight stops |
| normal | ~50 min forward | Standard conditions |
| swing | ~80 min forward | Trending markets |
| hype | ~2 hours forward | High volatility events |

## Signal Pipeline

1. **ML Model** — LightGBM trained on 60 features, outputs LONG/SHORT/HOLD with confidence
2. **Quant Filters** — Trend, momentum, entropy, VWAP, orderflow, EMA/RSI confirmation
3. **Advanced Quant** — Hurst exponent, Market Efficiency Ratio, Z-score, CVD, volume profile
4. **Signal Override** — Quant can override ML in strongly trending/diverging conditions
5. **Entry Validator** — Blocks entries on adverse momentum or extreme volatility

## Key Features

- **IOC order ladder** — Progressive slippage (0.15% → 0.3% → 0.5%) for reliable fills
- **Trailing stops** — High watermark based, debounced to prevent over-updating
- **Smart flip** — Position reversal logic with profit/loss-aware confirmation
- **Orphan detection** — Reconciles exchange positions vs tracked state every 60s
- **Anti-churn** — Symbol-specific cooldowns, consecutive loss tracking, circuit breaker
- **ATR-based TP/SL** — Dynamic levels scaled to current volatility per mode

## Setup

### Requirements

```bash
pip install -r requirements.txt
```

### Configuration

1. Copy your wallet credentials to `dontshareconfig.py`:
```python
AGENT_WALLET_PRIVATE_KEY = "0x..."
MAIN_WALLET_PUBLIC_ADDRESS = "0x..."
```

2. Set your trading symbols (examples below) in `config/user_settings.py`:
```python
DEFAULT_SYMBOLS = ["BTC", "ETH", "HYPE"]
```

3. Adjust position sizing:
```python
TRADE_AMOUNT_USD = 15.0
LEVERAGE = 2
```

### Running the Pipeline

```bash
# Full pipeline (generates data, trains models, backtests, selects best)
python run_all.py --mode recommended

# Fast mode (skips feature selection, ~5 min)
python run_all.py --mode fast

# Full ensemble mode (~45 min)
python run_all.py --mode full
```

### Live Trading

```bash
python live.py
```

## Risk Management

- **Per-trade risk** — Max 5% of account per trade (configurable)
- **Daily loss limit** — Bot stops if daily drawdown exceeds threshold
- **Consecutive loss circuit breaker** — Pauses trading after N losses
- **Max exposure** — Hard cap on total notional exposure
- **Emergency stop** — Set `EMERGENCY_STOP = True` in user_settings to halt immediately

## File Structure

```
config/         Trading configuration and symbol settings
core/           Signal generation, ML inference, position management
exchange/       Hyperliquid API, order execution, metadata
quant/          Quantitative filters and signal aggregation
risk/           Position sizing, account risk management
sim/            Backtesting engine and portfolio simulation
strategies/     Pattern detection, regime classification
tools/          Data generation, model training, visualization
utils/          Helpers, logging, indicators
live.py         Main live trading entry point
run_all.py      Full pipeline runner
```

## Backtesting

The backtest engine simulates realistic execution:
- Entry on open of next bar (no lookahead)
- ATR-based TP/SL matching live system
- Sanity checks (RSI, VWAP, R:R ratio)
- Cooldown periods between trades
- Results saved to `journals/backtest_summary.csv`

Best performing symbol/mode combinations are automatically selected and saved to `config/live_universe.json` for live trading.

## Notes

- Designed for Hyperliquid mainnet perpetuals
- Requires an agent wallet configured in Hyperliquid for API trading
- `dontshareconfig.py` is gitignored — never commit private keys
- All position state persists in `live_positions.json`

</details>
