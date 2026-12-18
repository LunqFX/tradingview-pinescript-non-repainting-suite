# TradingView Pine Script v6 Non-Repainting Suite & LunqFX Script Directory

A curated index of `26+` public TradingView indicators published by **LunqFX** (`3.3K+` followers, `50+` public scripts) covering ICT / Smart Money Concepts, Liquidity Sweeps, Order Flow CVD, Volume Profile, and Risk Management — paired with 4 MIT-licensed Pine Script v6 starter templates built strictly around `barstate.isconfirmed` and `barmerge.lookahead_off`.

[![License: MIT](https://img.shields.io/badge/License-MIT-0F8A5F.svg)](LICENSE)
[![TradingView Profile](https://img.shields.io/badge/TradingView-3.3K%2B%20Followers%20%C2%B7%2050%2B%20Scripts-0F8A5F.svg)](https://www.tradingview.com/u/LunqFX/)
[![TradingView Premium](https://img.shields.io/badge/Invite--Only-7--Day%20Free%20Trial-0D0F12.svg)](https://lunqfx.com/premium?utm_source=github&utm_medium=readme&utm_campaign=tv-pinescript-suite)

![LunqFX TradingView Suite Preview](assets/tv-suite.png)

---

## Open-Source Pine Script v6 Starter Templates (`templates/`)

Copy any template directly into TradingView's Pine Editor to study or extend non-repainting architecture:

| File | What It Demonstrates |
|---|---|
| [`templates/01_closed_candle_signal_skeleton.pine`](templates/01_closed_candle_signal_skeleton.pine) | EMA/ATR entry skeleton gated by `barstate.isconfirmed` with fixed ATR Stop Loss and TP1/TP2 lines |
| [`templates/02_safe_mtf_trend_filter_no_lookahead.pine`](templates/02_safe_mtf_trend_filter_no_lookahead.pine) | H1/H4/D1 higher-timeframe trend table strictly fetching `[1]` completed bars with `barmerge.lookahead_off` |
| [`templates/03_xauusd_round_levels_and_sessions.pine`](templates/03_xauusd_round_levels_and_sessions.pine) | XAUUSD `$50`/`$10` round levels, closed `PDH`/`PDL`, and Asian / London / NY UTC session windows |
| [`templates/04_prop_position_size_hud.pine`](templates/04_prop_position_size_hud.pine) | On-chart prop-firm position size HUD computing fixed-% lot size, target reward, and daily-limit cushion |

---

## Public LunqFX TradingView Script Directory

All scripts below are published directly on [tradingview.com/u/LunqFX](https://www.tradingview.com/u/LunqFX/) and can be added to any TradingView chart free of charge.

### Risk & Trade Management
- [Position Size Calculator & Risk Manager (Risk/Reward)](https://www.tradingview.com/script/FWhsL4nb-Position-Size-Calculator-Risk-Manager-Risk-Reward-L-LunqFX/)
- [Trade Planner (Buy/Sell Signals, Stop Loss & TP)](https://www.tradingview.com/script/pdfPtD0d-Trade-Planner-Buy-Sell-Signals-Stop-Loss-TP-LunqFX/)

### ICT & Smart Money Concepts (SMC)
- [ICT Setup Screener (Liquidity Sweep, MSS, FVG Scanner)](https://www.tradingview.com/script/6g7YF3N1-ICT-Setup-Screener-Liquidity-Sweep-MSS-FVG-Scanner-LunqFX/)
- [ICT Entry Model (Liquidity Sweep, MSS & FVG)](https://www.tradingview.com/script/TP7yixOx-ICT-Entry-Model-Liquidity-Sweep-MSS-FVG-LunqFX/)
- [ICT PD Arrays (FVG, Displacement & Smart Money Zones)](https://www.tradingview.com/script/U5qHodUJ-ICT-PD-Arrays-LunqFX-FVG-Displacement-Smart-Money-Zones/)
- [ICT Unicorn Model (Breaker Block + FVG Zone)](https://www.tradingview.com/script/ncO5H2lB-ICT-Unicorn-Model-Breaker-Block-FVG-Zone-LunqFX/)
- [ICT Market Maker Model (MMXM / SMR Liquidity Targets)](https://www.tradingview.com/script/ogSx81Jb-ICT-Market-Maker-Model-MMXM-SMR-Liquidity-Targets-LunqFX/)
- [ICT Fractal Model (HTF Candles, CISD & C2 Targets)](https://www.tradingview.com/script/HGW9NYJZ-ICT-Fractal-Model-HTF-Candles-CISD-C2-Targets-LunqFX/)
- [CRT Candle Range Theory Screener (Sweep Targets)](https://www.tradingview.com/script/4KmeCfV4-CRT-Candle-Range-Theory-Screener-Sweep-Targets-LunqFX/)
- [Smart Money Concepts (Order Blocks & Liquidity)](https://www.tradingview.com/script/u2RNGKe4-Smart-Money-Concepts-Order-Blocks-Liquidity-LunqFX/)

### Order Flow, Volume Profile & VWAP
- [Order Flow Volume Delta (CVD, Absorption & Divergence)](https://www.tradingview.com/script/Vgitqk52-Order-Flow-Volume-Delta-CVD-Absorption-Divergence-LunqFX/)
- [Smart Volume Profile (VPVR, POC, Value Area & S/R)](https://www.tradingview.com/script/Y1H9GJzv-Smart-Volume-Profile-VPVR-POC-Value-Area-SR-LunqFX/)
- [Volume Profile & Anchored VWAP (AVWAP Deviation Bands)](https://www.tradingview.com/script/JXRllDuK-Volume-Profile-Anchored-VWAP-AVWAP-Bands-Deviation-LunqFX/)

### Non-Repainting Signals, Trend & Reversals
- [Reversal Signals Buy/Sell No Repaint + TP/SL (NRB)](https://www.tradingview.com/script/1sBScfGQ-Reversal-Signals-Buy-Sell-No-Repaint-TP-SL-NRB-LunqFX/)
- [No-Repaint Entry Score (Multi-Factor Confluence)](https://www.tradingview.com/script/lkUx8S57-No-Repaint-Entry-Score-Multi-Factor-Confluence-LunqFX/)
- [MTF Trend Dashboard (Buy/Sell Signals & Bias Alignment)](https://www.tradingview.com/script/lgrlHXeZ-MTF-Trend-Dashboard-Buy-Sell-Signals-Bias-Alignment-LunqFX/)
- [Breakout & Retest Buy/Sell Signals with TP/SL](https://www.tradingview.com/script/vXEhdCLn-Breakout-Retest-Buy-Sell-Signals-with-TP-SL-LunqFX/)
- [Heikin Ashi Candles Trend Strength & Trend Age Stats](https://www.tradingview.com/script/2zabSb5O-Heikin-Ashi-Candles-Trend-Strength-Trend-Age-Stats-LunqFX/)
- [Renko Bricks Overlay (Trend Run & Reversal Stats)](https://www.tradingview.com/script/vZwpgyEu-Renko-Bricks-Overlay-Trend-Run-Reversal-Stats-LunqFX/)

### Structure, Patterns & Classical Technical Analysis
- [Support and Resistance Zones (Key Levels & Hold Rate)](https://www.tradingview.com/script/qGKZaQ9p-Support-and-Resistance-Zones-Key-Levels-Hold-Rate-LunqFX/)
- [Auto Fibonacci Retracement (Golden Zone & OTE Levels)](https://www.tradingview.com/script/3KtyXsmo-Auto-Fibonacci-Retracement-Golden-Zone-OTE-Levels-LunqFX/)
- [Harmonic Patterns (Gartley, Bat, Butterfly, Crab & PRZ)](https://www.tradingview.com/script/6IDKt96R-Harmonic-Patterns-Gartley-Bat-Butterfly-Crab-PRZ-LunqFX/)
- [Quasimodo (QM) Pattern (QML, BOS & Liquidity Sweep)](https://www.tradingview.com/script/qzJwzB8k-Quasimodo-QM-Pattern-QML-BOS-Liquidity-Sweep-LunqFX/)
- [Wyckoff Accumulation & Distribution (Spring, UTAD, SOS)](https://www.tradingview.com/script/y9jjEUGv-Wyckoff-Accumulation-Distribution-Spring-UTAD-SOS-LunqFX/)
- [Gann Fan Angles (1x1, 2x1 Reaction Stats)](https://www.tradingview.com/script/CfQgH6Oc-Gann-Fan-Angles-1x1-2x1-Reaction-Stats-LunqFX/)
- [Wolfe Wave Pattern (EPA Target Line & ETA Time)](https://www.tradingview.com/script/Nni4E1Rn-Wolfe-Wave-Pattern-EPA-Target-Line-ETA-Time-LunqFX/)

---

## Upgrade Paths (TradingView & MetaTrader)

| Platform & Tier | What Is Included | Link |
|---|---|---|
| **TradingView Premium (Invite-Only)** | 5 invite-only scripts (Obsidian, MTF Smart Money Suite, Nova Reversal Bands, Momentum Matrix, Market Analog) with a **7-day free trial** | [lunqfx.com/premium](https://lunqfx.com/premium?utm_source=github&utm_medium=readme&utm_campaign=tv-pinescript-suite) |
| **Free MT4 & MT5 Indicators ($0)** | Gold Levels (+ 10-page Playbook PDF), Quiet Hours, NeuroLunq FX Free, Arc Scalper | [lunqfx.com/free-indicators](https://lunqfx.com/free-indicators?utm_source=github&utm_medium=readme&utm_campaign=tv-pinescript-suite) |
| **All-Access MT4 & MT5 Indicators** | Complete closed-candle indicator suite (AURUM, KINETIC, RIPTIDE, FLEET, DESK, Obsidian, NRB, SIESTA Signals) with **14-day Demo & Strategy Tester Guarantee** | [lunqfx.com/all-access](https://lunqfx.com/all-access?utm_source=github&utm_medium=readme&utm_campaign=tv-pinescript-suite) |

---

## License

Templates in `templates/` are released under the [MIT License](LICENSE).
