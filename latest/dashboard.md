# Weekly US Stock Screen — 2026-12-18

Research output only. No trading instructions are generated. Screening
scores only narrow the pool; final ordering comes from scenario
valuation and risk-adjusted return, never from fixed factor weights.
Bear/base/bull weights are ANALYST-SET scenario weights (default
25/50/25), not calibrated probabilities: W(...) columns and P10/P90
are scenario-weighted figures, to be read as stress labels.

## Data Freshness

- Expected market data date: **2026-12-18**
- Fresh price coverage: **100.0%** (0 stale tickers)

## Funnel

| Step | Input | Output | Top rejections |
|---|---|---|---|
| step1_universe | 0 | 514 | - |
| step2_hard_filters | 514 | 302 | adr_excluded: 32, persistent_negative_fcf: 22, interest_coverage: 19 |
| step3_standardize | 302 | 302 | - |
| step4_specialist_models | 95 | 59 | asset_management_model_not_supported: 17, consumer_finance_model_not_supported: 8, financial_sector_model_not_supported: 8 |
| step4_normalized_model | 302 | 294 | no_normalized_earnings: 8 |
| step5_quality_risk | 294 | 293 | - |
| step6_scenario_valuation | 293 | 270 | insufficient_post_valuation_model_confidence: 17, roic_not_meaningful:meaningless_capital: 4, invalid_valuation_output: 1 |
| step7_risk_adjusted_ranking | 329 | 329 | - |

## Eligible Candidates (11)

The only names presented as actionable research — finite valuation, robust_return > 0, median IRR > hurdle.

## Eligible — risk-adjusted

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 14.2% | 30.2% | 13.8% | 38.9% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 10.4% | 33.7% | 24.1% | 33.7% | 0.0% | 0% | 0.69 | 0.48 |
| 3 | VICI | 10.0% | 32.9% | 16.3% | 32.9% | 0.0% | 0% | 0.51 | 0.48 |
| 4 | CF | 8.3% | 36.4% | 9.7% | 53.4% | 2.3% | 0% | 0.89 | 0.43 |
| 5 | UHS | 5.7% | 24.9% | 7.8% | 34.7% | 4.2% | 0% | 0.76 | 0.77 |
| 6 | CPT | 5.4% | 24.5% | 11.4% | 24.5% | 0.6% | 0% | 0.57 | 0.48 |
| 7 | BXP | 3.9% | 21.1% | 11.5% | 21.1% | 0.5% | 0% | 0.66 | 0.48 |
| 8 | ADBE | 2.2% | 19.2% | 8.9% | 25.1% | 3.1% | 0% | 0.98 | 0.73 |
| 9 | ELV | 0.6% | 14.4% | 11.0% | 20.3% | 1.0% | 0% | 0.84 | 0.67 |
| 10 | APA | 0.1% | 28.3% | 5.8% | 48.8% | 6.2% | 0% | 0.76 | 0.39 |
| 11 | DECK | 0.1% | 19.2% | 7.3% | 26.5% | 4.7% | 0% | 0.96 | 0.67 |

## Full Robust Ranking (audit — includes ineligible names)

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 14.2% | 30.2% | 13.8% | 38.9% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 10.4% | 33.7% | 24.1% | 33.7% | 0.0% | 0% | 0.69 | 0.48 |
| 3 | VICI | 10.0% | 32.9% | 16.3% | 32.9% | 0.0% | 0% | 0.51 | 0.48 |
| 4 | CF | 8.3% | 36.4% | 9.7% | 53.4% | 2.3% | 0% | 0.89 | 0.43 |
| 5 | UHS | 5.7% | 24.9% | 7.8% | 34.7% | 4.2% | 0% | 0.76 | 0.77 |
| 6 | CPT | 5.4% | 24.5% | 11.4% | 24.5% | 0.6% | 0% | 0.57 | 0.48 |
| 7 | BXP | 3.9% | 21.1% | 11.5% | 21.1% | 0.5% | 0% | 0.66 | 0.48 |
| 8 | ADBE | 2.2% | 19.2% | 8.9% | 25.1% | 3.1% | 0% | 0.98 | 0.73 |
| 9 | ELV | 0.6% | 14.4% | 11.0% | 20.3% | 1.0% | 0% | 0.84 | 0.67 |
| 10 | APA | 0.1% | 28.3% | 5.8% | 48.8% | 6.2% | 0% | 0.76 | 0.39 |
| 11 | DECK | 0.1% | 19.2% | 7.3% | 26.5% | 4.7% | 0% | 0.96 | 0.67 |
| 12 | CMCSA | -2.3% | 16.1% | 7.4% | 20.4% | 4.6% | 0% | 0.73 | 0.57 |
| 13 | HUM | -2.4% | 16.0% | 7.1% | 23.2% | 4.9% | 0% | 0.87 | 0.63 |
| 14 | UDR | -3.0% | 19.6% | 5.3% | 19.6% | 6.7% | 0% | 0.53 | 0.48 |
| 15 | EOG | -3.7% | 22.1% | 4.1% | 40.2% | 7.9% | 0% | 0.87 | 0.41 |
| 16 | CTSH | -4.0% | 14.3% | 5.9% | 20.0% | 6.1% | 0% | 0.86 | 0.88 |
| 17 | VMRK | -4.0% | 16.8% | 5.7% | 21.1% | 6.3% | 0% | 0.61 | 0.48 |
| 18 | INVH | -4.8% | 16.8% | 4.8% | 16.8% | 7.2% | 0% | 0.58 | 0.48 |
| 19 | OMC | -4.8% | 13.7% | 6.1% | 19.1% | 5.9% | 0% | 0.86 | 0.62 |
| 20 | O | -6.7% | 17.7% | 2.6% | 17.7% | 9.4% | 0% | 0.50 | 0.48 |

## Upside Ranking — high-dispersion RESEARCH QUEUE (not actionable)

| # | Ticker | E[IRR] | Median | P10 | P90 | W(IRR>hurdle) | Upside to base |
|---|---|---|---|---|---|---|---|
| 1 | CF | 34.0% | 36.4% | 9.7% | 53.4% | 75% | 183% |
| 2 | CI | 33.8% | 37.3% | -6.6% | 67.2% | 75% | 238% |
| 3 | ARE | 31.3% | 33.7% | 24.1% | 33.7% | 100% | 327% |
| 4 | VICI | 28.7% | 32.9% | 16.3% | 32.9% | 100% | 314% |
| 5 | FOX | 28.3% | 30.2% | 13.8% | 38.9% | 100% | 122% |
| 6 | APA | 27.8% | 28.3% | 5.8% | 48.8% | 75% | 172% |
| 7 | UHS | 23.1% | 24.9% | 7.8% | 34.7% | 75% | 75% |
| 8 | EOG | 22.1% | 22.1% | 4.1% | 40.2% | 75% | 91% |
| 9 | CPT | 21.2% | 24.5% | 11.4% | 24.5% | 75% | 199% |
| 10 | BXP | 18.7% | 21.1% | 11.5% | 21.1% | 75% | 161% |
| 11 | ADBE | 18.1% | 19.2% | 8.9% | 25.1% | 75% | 29% |
| 12 | DECK | 18.0% | 19.2% | 7.3% | 26.5% | 75% | 38% |
| 13 | FISV | 16.8% | 27.6% | -39.6% | 51.3% | 75% | 110% |
| 14 | UDR | 16.0% | 19.6% | 5.3% | 19.6% | 75% | 144% |
| 15 | HUM | 15.6% | 16.0% | 7.1% | 23.2% | 75% | 42% |
| 16 | VMRK | 15.1% | 16.8% | 5.7% | 21.1% | 75% | 117% |
| 17 | ELV | 15.0% | 14.4% | 11.0% | 20.3% | 75% | 40% |
| 18 | CMCSA | 15.0% | 16.1% | 7.4% | 20.4% | 75% | 44% |
| 19 | KDP | 14.3% | 16.6% | -6.8% | 31.0% | 75% | 54% |
| 20 | O | 13.9% | 17.7% | 2.6% | 17.7% | 75% | 126% |

## Week-over-week

Previous run: 2026-12-11

- Entered Robust Top: none
- Exited Robust Top: none
- Entered Upside Top: none
- Exited Upside Top: none

Largest robust-rank moves:

- ORCL: 209 → 249 (-40)
- JBL: 154 → 183 (-29)
- ATO: 288 → 313 (-25)
- BMY: 107 → 82 (+25)
- CDW: 73 → 96 (-23)

## Scenarios for Ranked Names (Bear / Base / Bull)

| Ticker | Scenario | P | Growth y1 | Margin | Terminal ROIC | Value/share | IRR 5y | Return 5y |
|---|---|---|---|---|---|---|---|---|
| FOX | bear | 25% | -1.0% | 19.8% | 7.4% | 77.54 | 13.8% | 75% |
| FOX | base | 50% | 4.4% | 22.2% | 47.7% | 135.67 | 30.2% | 245% |
| FOX | bull | 25% | 8.6% | 24.1% | 50.3% | 181.71 | 38.9% | 372% |
| CF | bear | 25% | -6.3% | 22.8% | 7.1% | 120.36 | 9.7% | 48% |
| CF | base | 50% | 10.9% | 31.1% | 18.7% | 308.86 | 36.4% | 343% |
| CF | bull | 25% | 24.6% | 38.4% | 20.1% | 573.19 | 53.4% | 721% |
| UHS | bear | 25% | 1.9% | 8.8% | 8.2% | 170.89 | 7.8% | 39% |
| UHS | base | 50% | 7.1% | 10.7% | 16.7% | 328.51 | 24.9% | 190% |
| UHS | bull | 25% | 11.3% | 12.1% | 18.9% | 470.10 | 34.7% | 322% |
| ADBE | bear | 25% | 8.8% | 30.5% | 11.4% | 185.76 | 8.9% | 45% |
| ADBE | base | 50% | 12.8% | 34.4% | 59.0% | 265.51 | 19.2% | 127% |
| ADBE | bull | 25% | 16.0% | 37.7% | 60.0% | 325.53 | 25.1% | 185% |
| ELV | bear | 25% | 0.5% | 4.9% | 7.3% | 436.28 | 11.0% | 63% |
| ELV | base | 50% | 6.3% | 5.9% | 7.3% | 518.17 | 14.4% | 99% |
| ELV | bull | 25% | 10.9% | 6.6% | 7.3% | 669.58 | 20.3% | 157% |
| APA | bear | 25% | -9.5% | 21.3% | 6.9% | 40.46 | 5.8% | 26% |
| APA | base | 50% | 14.0% | 31.8% | 8.5% | 109.71 | 28.3% | 254% |
| APA | bull | 25% | 32.7% | 40.8% | 8.9% | 242.34 | 48.8% | 679% |
| DECK | bear | 25% | 7.5% | 15.9% | 10.1% | 68.58 | 7.3% | 36% |
| DECK | base | 50% | 12.3% | 18.9% | 57.8% | 104.37 | 19.2% | 128% |
| DECK | bull | 25% | 16.2% | 21.4% | 60.0% | 134.18 | 26.5% | 202% |
| CMCSA | bear | 25% | -6.9% | 15.0% | 6.7% | 25.75 | 7.4% | 36% |
| CMCSA | base | 50% | 0.3% | 18.4% | 6.7% | 38.46 | 16.1% | 106% |
| CMCSA | bull | 25% | 6.2% | 20.7% | 6.7% | 49.98 | 20.4% | 174% |
| HUM | bear | 25% | 14.7% | 2.6% | 8.4% | 413.11 | 7.1% | 41% |
| HUM | base | 50% | 19.3% | 3.7% | 8.4% | 610.97 | 16.0% | 110% |
| HUM | bull | 25% | 23.0% | 4.8% | 8.4% | 827.41 | 23.2% | 186% |
| EOG | bear | 25% | -0.3% | 20.2% | 7.2% | 123.95 | 4.1% | 19% |
| EOG | base | 50% | 21.8% | 29.6% | 8.2% | 269.80 | 22.1% | 179% |
| EOG | bull | 25% | 39.5% | 38.1% | 8.3% | 553.23 | 40.2% | 466% |
| CTSH | bear | 25% | -0.5% | 12.9% | 8.8% | 53.13 | 5.9% | 28% |
| CTSH | base | 50% | 4.4% | 15.0% | 12.4% | 72.53 | 14.3% | 90% |
| CTSH | bull | 25% | 8.3% | 16.5% | 13.0% | 89.87 | 20.0% | 142% |
| OMC | bear | 25% | 18.8% | 12.9% | 7.2% | 119.63 | 6.1% | 37% |
| OMC | base | 50% | 25.0% | 14.6% | 7.2% | 173.32 | 13.7% | 97% |
| OMC | bull | 25% | 30.0% | 15.9% | 7.2% | 221.41 | 19.1% | 151% |

## Boundary Assumptions & Valuation Alerts

- FOX — bounds: share_change_floor_hit;intrinsic_2x_price
- ARE — bounds: specialist_model_v1
- VICI — bounds: specialist_model_v1
- CF — bounds: share_change_floor_hit;intrinsic_2x_price
- UHS — bounds: share_change_floor_hit
- CPT — bounds: specialist_model_v1
- BXP — bounds: specialist_model_v1
- ADBE — bounds: forward_roic_cap_hit;share_change_floor_hit
- ELV — bounds: forward_roic_floor_hit;reinvestment_cap_hit
- APA — bounds: reinvestment_cap_hit;intrinsic_2x_price
- DECK — bounds: forward_roic_cap_hit;share_change_floor_hit
- CMCSA — bounds: forward_roic_floor_hit;share_change_floor_hit;reinvestment_cap_hit
- HUM — bounds: forward_roic_floor_hit;reinvestment_cap_hit
- UDR — bounds: specialist_model_v1
- EOG — bounds: reinvestment_cap_hit
- VMRK — bounds: specialist_model_v1
- INVH — bounds: specialist_model_v1
- OMC — bounds: base_growth_cap_hit;share_change_cap_hit;reinvestment_cap_hit;intrinsic_2x_price
- O — bounds: specialist_model_v1

## Turnaround Watchlist (material events)

| Ticker | Triggers | Wk drop | Drawdown | Status | Evidence needed |
|---|---|---|---|---|---|
| NOW | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| TWLO | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| NVDA | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| LRCX | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| TER | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |

## Key Risks and Failure Conditions

- ARE: nan
- VICI: nan
- CF: cyclical_revenue
- CPT: nan
- BXP: nan
- ADBE: heavy_sbc
- ELV: incremental_roic_below_wacc
- APA: cyclical_revenue, incremental_roic_below_wacc
- CMCSA: thin_interest_coverage, incremental_roic_below_wacc
- HUM: thin_interest_coverage, incremental_roic_below_wacc
- UDR: nan
- EOG: cyclical_revenue, incremental_roic_below_wacc
- VMRK: nan
- INVH: nan
- OMC: ongoing_dilution, incremental_roic_below_wacc
- O: nan

## Watchlist (not rankable under the general model)

- V Visa Inc. — consumer_finance_model_not_supported
- MA Mastercard Incorporated — consumer_finance_model_not_supported
- MS Morgan Stanley — asset_management_model_not_supported
- GS The Goldman Sachs Group, Inc. — asset_management_model_not_supported
- AXP American Express Company — consumer_finance_model_not_supported
- BLK BlackRock, Inc. — asset_management_model_not_supported
- SCHW The Charles Schwab Corporation — asset_management_model_not_supported
- SPGI S&P Global Inc. — financial_sector_model_not_supported
- BX Blackstone Inc. — asset_management_model_not_supported
- COF Capital One Financial Corporation — consumer_finance_model_not_supported
- ICE Intercontinental Exchange, Inc. — financial_sector_model_not_supported
- KKR KKR & Co. Inc. — asset_management_model_not_supported
- MCO Moody's Corporation — financial_sector_model_not_supported
- APO Apollo Global Management, Inc. — asset_management_model_not_supported
- MSCI MSCI Inc. — financial_sector_model_not_supported
- RKT Rocket Companies, Inc. — consumer_finance_model_not_supported
- ARES Ares Management Corporation — asset_management_model_not_supported
- STT State Street Corporation — asset_management_model_not_supported
- AMP Ameriprise Financial, Inc. — asset_management_model_not_supported
- RJF Raymond James Financial, Inc. — asset_management_model_not_supported
- GPN Global Payments Inc. — consumer_finance_model_not_supported
- SYF Synchrony Financial — consumer_finance_model_not_supported
- BEN Franklin Resources, Inc. — asset_management_model_not_supported
- IVZ Invesco Ltd. — asset_management_model_not_supported
- FDS FactSet Research Systems Inc. — financial_sector_model_not_supported
- CME CME Group Inc. — financial_sector_model_not_supported
- MRNA Moderna, Inc. — preprofit_biotech_not_supported
- NDAQ Nasdaq, Inc. — financial_sector_model_not_supported
- HOOD Robinhood Markets, Inc. — asset_management_model_not_supported
- PYPL PayPal Holdings, Inc. — consumer_finance_model_not_supported
- NTRS Northern Trust Corporation — asset_management_model_not_supported
- COIN Coinbase Global, Inc. — financial_sector_model_not_supported
- ALNY Alnylam Pharmaceuticals, Inc. — preprofit_biotech_not_supported
- PFG Principal Financial Group, Inc. — asset_management_model_not_supported
- TROW T. Rowe Price Group, Inc. — asset_management_model_not_supported
- SBAC SBA Communications Corporation — specialist_missing_book_or_price
- NOW ServiceNow, Inc. — material_event_requires_reunderwriting
- TWLO Twilio Inc. — material_event_requires_reunderwriting
- NVDA NVIDIA Corporation — material_event_requires_reunderwriting
- LRCX Lam Research Corporation — material_event_requires_reunderwriting
- TER Teradyne, Inc. — material_event_requires_reunderwriting
- TSLA Tesla, Inc. — insufficient_model_confidence
- LHX L3Harris Technologies, Inc. — invalid_valuation_output
- IFF International Flavors & Fragrances Inc. — irr_below_solver_bound
- FTNT Fortinet, Inc. — roic_not_meaningful:meaningless_capital
- BKNG Booking Holdings Inc. — roic_not_meaningful:meaningless_capital
- ABNB Airbnb, Inc. — roic_not_meaningful:meaningless_capital
- VRSN VeriSign, Inc. — roic_not_meaningful:meaningless_capital
- XOM Exxonmobil Holdings Corporation — insufficient_post_valuation_model_confidence
- CVX Chevron Corporation — insufficient_post_valuation_model_confidence
- PSX Phillips 66 — insufficient_post_valuation_model_confidence
- RCL Royal Caribbean Cruises Ltd. — insufficient_post_valuation_model_confidence
- FCX Freeport-McMoRan Inc. — insufficient_post_valuation_model_confidence
- NUE Nucor Corporation — insufficient_post_valuation_model_confidence
- OXY Occidental Petroleum Corporation — insufficient_post_valuation_model_confidence
- DVN Devon Energy Corporation — insufficient_post_valuation_model_confidence
- XYZ Block, Inc. — insufficient_post_valuation_model_confidence
- IR Ingersoll Rand Inc. — insufficient_post_valuation_model_confidence
- MOS The Mosaic Company — insufficient_post_valuation_model_confidence
- MU Micron Technology, Inc. — insufficient_post_valuation_model_confidence
- AMD Advanced Micro Devices, Inc. — insufficient_post_valuation_model_confidence
- APP AppLovin Corporation — insufficient_post_valuation_model_confidence
- LITE Lumentum Holdings Inc. — insufficient_post_valuation_model_confidence
- STLD Steel Dynamics, Inc. — insufficient_post_valuation_model_confidence
- EXPE Expedia Group, Inc. — insufficient_post_valuation_model_confidence

## Data Gaps and Model Limitations

- Stocks missing core financials were rejected (fail closed), never estimated.
- Banks, insurers and REITs use conservative specialist models; rows with
  incomplete specialist inputs stay watchlisted instead of entering ranking.
- Asset managers, consumer-finance names, other financials and pre-profit
  biotech remain watchlisted until dedicated models exist.
- Scenario set is discrete (bear/base/bull); worst-case stress metrics are
  deterministic bear/base/bull stress labels, not calibrated CVaR.
- Ad-hoc market closures are not in the calendar; freshness checks catch them.
