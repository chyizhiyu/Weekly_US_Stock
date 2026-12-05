# Weekly US Stock Screen — 2026-12-04

Research output only. No trading instructions are generated. Screening
scores only narrow the pool; final ordering comes from scenario
valuation and risk-adjusted return, never from fixed factor weights.
Bear/base/bull weights are ANALYST-SET scenario weights (default
25/50/25), not calibrated probabilities: W(...) columns and P10/P90
are scenario-weighted figures, to be read as stress labels.

## Data Freshness

- Expected market data date: **2026-12-04**
- Fresh price coverage: **100.0%** (0 stale tickers)

## Funnel

| Step | Input | Output | Top rejections |
|---|---|---|---|
| step1_universe | 0 | 514 | - |
| step2_hard_filters | 514 | 301 | adr_excluded: 32, persistent_negative_fcf: 22, interest_coverage: 18 |
| step3_standardize | 301 | 301 | - |
| step4_specialist_models | 95 | 59 | asset_management_model_not_supported: 17, consumer_finance_model_not_supported: 8, financial_sector_model_not_supported: 8 |
| step4_normalized_model | 301 | 293 | no_normalized_earnings: 8 |
| step5_quality_risk | 293 | 291 | - |
| step6_scenario_valuation | 291 | 269 | insufficient_post_valuation_model_confidence: 16, roic_not_meaningful:meaningless_capital: 4, invalid_valuation_output: 1 |
| step7_risk_adjusted_ranking | 328 | 328 | - |

## Eligible Candidates (9)

The only names presented as actionable research — finite valuation, robust_return > 0, median IRR > hurdle.

## Eligible — risk-adjusted

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 14.0% | 29.9% | 13.6% | 38.6% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 9.3% | 31.4% | 22.3% | 31.4% | 0.0% | 0% | 0.70 | 0.48 |
| 3 | VICI | 8.9% | 30.6% | 14.7% | 30.6% | 0.0% | 0% | 0.52 | 0.48 |
| 4 | UHS | 7.7% | 26.2% | 8.9% | 36.0% | 3.1% | 0% | 0.76 | 0.77 |
| 5 | CF | 4.1% | 33.0% | 7.0% | 49.7% | 5.0% | 0% | 0.89 | 0.43 |
| 6 | CPT | 4.1% | 23.5% | 10.6% | 23.5% | 1.4% | 0% | 0.58 | 0.48 |
| 7 | BXP | 3.5% | 20.8% | 11.3% | 20.8% | 0.7% | 0% | 0.66 | 0.48 |
| 8 | HPQ | 3.1% | 22.0% | 7.1% | 31.1% | 4.9% | 0% | 0.96 | 0.80 |
| 9 | CMCSA | 1.5% | 18.5% | 9.8% | 22.5% | 2.2% | 0% | 0.73 | 0.57 |

## Full Robust Ranking (audit — includes ineligible names)

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 14.0% | 29.9% | 13.6% | 38.6% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 9.3% | 31.4% | 22.3% | 31.4% | 0.0% | 0% | 0.70 | 0.48 |
| 3 | VICI | 8.9% | 30.6% | 14.7% | 30.6% | 0.0% | 0% | 0.52 | 0.48 |
| 4 | UHS | 7.7% | 26.2% | 8.9% | 36.0% | 3.1% | 0% | 0.76 | 0.77 |
| 5 | CF | 4.1% | 33.0% | 7.0% | 49.7% | 5.0% | 0% | 0.89 | 0.43 |
| 6 | CPT | 4.1% | 23.5% | 10.6% | 23.5% | 1.4% | 0% | 0.58 | 0.48 |
| 7 | BXP | 3.5% | 20.8% | 11.3% | 20.8% | 0.7% | 0% | 0.66 | 0.48 |
| 8 | HPQ | 3.1% | 22.0% | 7.1% | 31.1% | 4.9% | 0% | 0.96 | 0.80 |
| 9 | CMCSA | 1.5% | 18.5% | 9.8% | 22.5% | 2.2% | 0% | 0.73 | 0.57 |
| 10 | ADBE | -2.1% | 16.5% | 6.3% | 22.6% | 5.7% | 0% | 0.98 | 0.79 |
| 11 | HUM | -2.3% | 16.0% | 7.2% | 23.2% | 4.8% | 0% | 0.87 | 0.63 |
| 12 | ELV | -2.7% | 12.4% | 9.1% | 18.2% | 2.9% | 0% | 0.84 | 0.67 |
| 13 | DECK | -2.9% | 17.2% | 5.6% | 24.4% | 6.4% | 0% | 0.96 | 0.67 |
| 14 | UDR | -4.4% | 18.2% | 4.6% | 18.2% | 7.4% | 0% | 0.54 | 0.48 |
| 15 | APA | -4.5% | 24.9% | 2.5% | 44.9% | 9.5% | 0% | 0.76 | 0.39 |
| 16 | VMRK | -4.6% | 16.3% | 5.3% | 20.6% | 6.7% | 0% | 0.61 | 0.48 |
| 17 | EOG | -6.3% | 20.1% | 2.4% | 37.9% | 9.6% | 0% | 0.87 | 0.41 |
| 18 | INVH | -6.9% | 15.0% | 3.7% | 15.0% | 8.3% | 0% | 0.59 | 0.48 |
| 19 | INTU | -8.0% | 14.0% | 2.3% | 20.7% | 9.7% | 0% | 0.97 | 0.83 |
| 20 | OMC | -8.4% | 11.2% | 3.6% | 16.5% | 8.4% | 0% | 0.86 | 0.62 |

## Upside Ranking — high-dispersion RESEARCH QUEUE (not actionable)

| # | Ticker | E[IRR] | Median | P10 | P90 | W(IRR>hurdle) | Upside to base |
|---|---|---|---|---|---|---|---|
| 1 | CI | 31.4% | 34.9% | -8.4% | 64.4% | 75% | 208% |
| 2 | CF | 30.7% | 33.0% | 7.0% | 49.7% | 75% | 153% |
| 3 | ARE | 29.1% | 31.4% | 22.3% | 31.4% | 100% | 292% |
| 4 | FOX | 28.0% | 29.9% | 13.6% | 38.6% | 100% | 120% |
| 5 | VICI | 26.6% | 30.6% | 14.7% | 30.6% | 100% | 279% |
| 6 | UHS | 24.3% | 26.2% | 8.9% | 36.0% | 75% | 82% |
| 7 | APA | 24.3% | 24.9% | 2.5% | 44.9% | 75% | 137% |
| 8 | HPQ | 20.6% | 22.0% | 7.1% | 31.1% | 75% | 51% |
| 9 | CPT | 20.2% | 23.5% | 10.6% | 23.5% | 75% | 187% |
| 10 | EOG | 20.2% | 20.1% | 2.4% | 37.9% | 75% | 75% |
| 11 | BXP | 18.4% | 20.8% | 11.3% | 20.8% | 75% | 158% |
| 12 | CMCSA | 17.3% | 18.5% | 9.8% | 22.5% | 75% | 60% |
| 13 | DECK | 16.1% | 17.2% | 5.6% | 24.4% | 75% | 28% |
| 14 | HUM | 15.6% | 16.0% | 7.2% | 23.2% | 75% | 42% |
| 15 | ADBE | 15.5% | 16.5% | 6.3% | 22.6% | 75% | 18% |
| 16 | UDR | 14.8% | 18.2% | 4.6% | 18.2% | 75% | 131% |
| 17 | VMRK | 14.6% | 16.3% | 5.3% | 20.6% | 75% | 113% |
| 18 | FISV | 13.4% | 24.5% | -43.1% | 47.7% | 75% | 87% |
| 19 | ELV | 13.0% | 12.4% | 9.1% | 18.2% | 75% | 26% |
| 20 | KDP | 13.0% | 15.2% | -7.9% | 29.5% | 75% | 45% |

## Week-over-week

Previous run: 2026-11-27

- Entered Robust Top: HPQ
- Exited Robust Top: CTSH
- Entered Upside Top: FISV, HPQ
- Exited Upside Top: INTU, INVH

Largest robust-rank moves:

- HPQ: 318 → 8 (+310)
- FFIV: 95 → 135 (-40)
- BIIB: 104 → 132 (-28)
- CSCO: 113 → 139 (-26)
- KR: 281 → 256 (+25)

## Scenarios for Ranked Names (Bear / Base / Bull)

| Ticker | Scenario | P | Growth y1 | Margin | Terminal ROIC | Value/share | IRR 5y | Return 5y |
|---|---|---|---|---|---|---|---|---|
| FOX | bear | 25% | -1.0% | 19.8% | 7.4% | 77.19 | 13.6% | 74% |
| FOX | base | 50% | 4.4% | 22.2% | 47.7% | 134.80 | 29.9% | 242% |
| FOX | bull | 25% | 8.6% | 24.1% | 50.3% | 180.45 | 38.6% | 368% |
| UHS | bear | 25% | 1.9% | 8.8% | 8.3% | 169.01 | 8.9% | 45% |
| UHS | base | 50% | 7.1% | 10.7% | 16.7% | 324.48 | 26.2% | 203% |
| UHS | bull | 25% | 11.3% | 12.1% | 18.9% | 464.12 | 36.0% | 341% |
| CF | bear | 25% | -6.3% | 22.8% | 7.1% | 119.41 | 7.0% | 34% |
| CF | base | 50% | 10.9% | 31.1% | 18.7% | 304.74 | 33.0% | 294% |
| CF | bull | 25% | 24.6% | 38.4% | 20.1% | 564.19 | 49.7% | 631% |
| HPQ | bear | 25% | -1.5% | 5.6% | 9.8% | 27.61 | 7.1% | 34% |
| HPQ | base | 50% | 4.4% | 6.6% | 48.9% | 47.50 | 22.0% | 152% |
| HPQ | bull | 25% | 9.1% | 7.4% | 50.6% | 65.17 | 31.1% | 254% |
| CMCSA | bear | 25% | -6.9% | 15.0% | 6.6% | 26.08 | 9.8% | 49% |
| CMCSA | base | 50% | 0.3% | 18.4% | 6.6% | 39.01 | 18.5% | 127% |
| CMCSA | bull | 25% | 6.1% | 20.7% | 6.6% | 50.60 | 22.5% | 200% |
| ADBE | bear | 25% | 9.1% | 29.7% | 11.5% | 177.62 | 6.3% | 30% |
| ADBE | base | 50% | 13.6% | 33.6% | 58.7% | 257.36 | 16.5% | 105% |
| ADBE | bull | 25% | 17.1% | 36.9% | 59.8% | 318.52 | 22.6% | 161% |
| HUM | bear | 25% | 14.7% | 2.6% | 8.4% | 411.86 | 7.2% | 41% |
| HUM | base | 50% | 19.3% | 3.7% | 8.4% | 608.89 | 16.0% | 111% |
| HUM | bull | 25% | 23.0% | 4.8% | 8.4% | 824.43 | 23.2% | 186% |
| ELV | bear | 25% | 0.4% | 4.9% | 7.6% | 417.40 | 9.1% | 50% |
| ELV | base | 50% | 6.2% | 5.9% | 7.6% | 489.46 | 12.4% | 82% |
| ELV | bull | 25% | 10.9% | 6.6% | 7.6% | 632.70 | 18.2% | 135% |
| DECK | bear | 25% | 7.5% | 15.9% | 10.3% | 67.74 | 5.6% | 27% |
| DECK | base | 50% | 12.3% | 18.9% | 57.8% | 102.66 | 17.2% | 110% |
| DECK | bull | 25% | 16.2% | 21.4% | 60.0% | 131.77 | 24.4% | 179% |
| APA | bear | 25% | -9.5% | 21.3% | 7.0% | 39.89 | 2.5% | 11% |
| APA | base | 50% | 13.9% | 31.8% | 8.5% | 107.32 | 24.9% | 208% |
| APA | bull | 25% | 32.7% | 40.8% | 8.9% | 236.31 | 44.9% | 578% |
| EOG | bear | 25% | -0.9% | 20.2% | 7.3% | 122.36 | 2.4% | 11% |
| EOG | base | 50% | 21.2% | 29.6% | 8.2% | 262.50 | 20.1% | 156% |
| EOG | bull | 25% | 38.8% | 38.1% | 8.3% | 538.36 | 37.9% | 421% |
| INTU | bear | 25% | 10.9% | 22.6% | 9.2% | 203.82 | 2.3% | 11% |
| INTU | base | 50% | 15.9% | 26.1% | 23.9% | 328.89 | 14.0% | 90% |
| INTU | bull | 25% | 19.9% | 29.1% | 24.4% | 424.68 | 20.7% | 151% |
| OMC | bear | 25% | 18.8% | 12.9% | 7.5% | 112.82 | 3.6% | 21% |
| OMC | base | 50% | 25.0% | 14.6% | 7.5% | 164.42 | 11.2% | 75% |
| OMC | bull | 25% | 30.0% | 15.9% | 7.5% | 210.53 | 16.5% | 123% |

## Boundary Assumptions & Valuation Alerts

- FOX — bounds: share_change_floor_hit;intrinsic_2x_price
- ARE — bounds: specialist_model_v1
- VICI — bounds: specialist_model_v1
- UHS — bounds: share_change_floor_hit
- CF — bounds: share_change_floor_hit;intrinsic_2x_price
- CPT — bounds: specialist_model_v1
- BXP — bounds: specialist_model_v1
- CMCSA — bounds: forward_roic_floor_hit;share_change_floor_hit;reinvestment_cap_hit
- ADBE — bounds: share_change_floor_hit
- HUM — bounds: forward_roic_floor_hit;reinvestment_cap_hit
- ELV — bounds: forward_roic_floor_hit;reinvestment_cap_hit
- DECK — bounds: forward_roic_cap_hit;share_change_floor_hit
- UDR — bounds: specialist_model_v1
- APA — bounds: reinvestment_cap_hit;intrinsic_2x_price
- VMRK — bounds: specialist_model_v1
- EOG — bounds: reinvestment_cap_hit
- INVH — bounds: specialist_model_v1
- OMC — bounds: base_growth_cap_hit;share_change_cap_hit;reinvestment_cap_hit

## Turnaround Watchlist (material events)

| Ticker | Triggers | Wk drop | Drawdown | Status | Evidence needed |
|---|---|---|---|---|---|
| NOW | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| NVDA | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| AMAT | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| LRCX | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| MRVL | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| SNDK | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| LITE | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| TER | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |

## Key Risks and Failure Conditions

- ARE: nan
- VICI: nan
- CF: cyclical_revenue
- CPT: nan
- BXP: nan
- CMCSA: thin_interest_coverage, incremental_roic_below_wacc
- ADBE: heavy_sbc
- HUM: thin_interest_coverage, incremental_roic_below_wacc
- ELV: incremental_roic_below_wacc
- UDR: nan
- APA: cyclical_revenue, incremental_roic_below_wacc
- VMRK: nan
- EOG: cyclical_revenue, incremental_roic_below_wacc
- INVH: nan
- INTU: heavy_sbc
- OMC: ongoing_dilution, incremental_roic_below_wacc

## Watchlist (not rankable under the general model)

- V Visa Inc. — consumer_finance_model_not_supported
- MA Mastercard Incorporated — consumer_finance_model_not_supported
- MS Morgan Stanley — asset_management_model_not_supported
- GS The Goldman Sachs Group, Inc. — asset_management_model_not_supported
- AXP American Express Company — consumer_finance_model_not_supported
- BLK BlackRock, Inc. — asset_management_model_not_supported
- SCHW The Charles Schwab Corporation — asset_management_model_not_supported
- BX Blackstone Inc. — asset_management_model_not_supported
- SPGI S&P Global Inc. — financial_sector_model_not_supported
- COF Capital One Financial Corporation — consumer_finance_model_not_supported
- ICE Intercontinental Exchange, Inc. — financial_sector_model_not_supported
- MCO Moody's Corporation — financial_sector_model_not_supported
- KKR KKR & Co. Inc. — asset_management_model_not_supported
- APO Apollo Global Management, Inc. — asset_management_model_not_supported
- MSCI MSCI Inc. — financial_sector_model_not_supported
- ARES Ares Management Corporation — asset_management_model_not_supported
- STT State Street Corporation — asset_management_model_not_supported
- AMP Ameriprise Financial, Inc. — asset_management_model_not_supported
- RKT Rocket Companies, Inc. — consumer_finance_model_not_supported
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
- NVDA NVIDIA Corporation — material_event_requires_reunderwriting
- AMAT Applied Materials, Inc. — material_event_requires_reunderwriting
- LRCX Lam Research Corporation — material_event_requires_reunderwriting
- MRVL Marvell Technology, Inc. — material_event_requires_reunderwriting
- SNDK Sandisk Corporation — material_event_requires_reunderwriting
- LITE Lumentum Holdings Inc. — material_event_requires_reunderwriting
- TER Teradyne, Inc. — material_event_requires_reunderwriting
- CCL Carnival Corporation & plc — insufficient_model_confidence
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
