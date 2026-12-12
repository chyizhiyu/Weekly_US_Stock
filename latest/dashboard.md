# Weekly US Stock Screen — 2026-12-11

Research output only. No trading instructions are generated. Screening
scores only narrow the pool; final ordering comes from scenario
valuation and risk-adjusted return, never from fixed factor weights.
Bear/base/bull weights are ANALYST-SET scenario weights (default
25/50/25), not calibrated probabilities: W(...) columns and P10/P90
are scenario-weighted figures, to be read as stress labels.

## Data Freshness

- Expected market data date: **2026-12-11**
- Fresh price coverage: **100.0%** (0 stale tickers)

## Funnel

| Step | Input | Output | Top rejections |
|---|---|---|---|
| step1_universe | 0 | 514 | - |
| step2_hard_filters | 514 | 295 | adr_excluded: 32, persistent_negative_fcf: 22, interest_coverage: 19 |
| step3_standardize | 295 | 295 | - |
| step4_specialist_models | 95 | 59 | asset_management_model_not_supported: 17, consumer_finance_model_not_supported: 8, financial_sector_model_not_supported: 8 |
| step4_normalized_model | 295 | 289 | no_normalized_earnings: 6 |
| step5_quality_risk | 289 | 287 | - |
| step6_scenario_valuation | 287 | 265 | insufficient_post_valuation_model_confidence: 16, roic_not_meaningful:meaningless_capital: 4, invalid_valuation_output: 1 |
| step7_risk_adjusted_ranking | 324 | 324 | - |

## Eligible Candidates (11)

The only names presented as actionable research — finite valuation, robust_return > 0, median IRR > hurdle.

## Eligible — risk-adjusted

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 13.7% | 29.5% | 13.1% | 38.2% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 11.0% | 34.8% | 25.0% | 34.8% | 0.0% | 0% | 0.68 | 0.48 |
| 3 | VICI | 10.4% | 33.7% | 16.5% | 33.7% | 0.0% | 0% | 0.50 | 0.48 |
| 4 | CF | 9.6% | 37.5% | 10.5% | 54.7% | 1.5% | 0% | 0.89 | 0.43 |
| 5 | UHS | 9.3% | 27.3% | 9.7% | 37.2% | 2.3% | 0% | 0.76 | 0.77 |
| 6 | CPT | 6.4% | 25.5% | 11.9% | 25.5% | 0.1% | 0% | 0.56 | 0.48 |
| 7 | BXP | 4.4% | 21.6% | 11.8% | 21.6% | 0.2% | 0% | 0.66 | 0.48 |
| 8 | ADBE | 1.8% | 19.0% | 8.7% | 24.9% | 3.3% | 0% | 0.98 | 0.73 |
| 9 | ELV | 1.2% | 14.8% | 11.3% | 20.7% | 0.7% | 0% | 0.84 | 0.67 |
| 10 | APA | 0.8% | 29.0% | 6.3% | 49.7% | 5.7% | 0% | 0.76 | 0.39 |
| 11 | DECK | 0.4% | 19.5% | 7.4% | 26.8% | 4.6% | 0% | 0.96 | 0.67 |

## Full Robust Ranking (audit — includes ineligible names)

| # | Ticker | Robust | Med IRR | P10 | P90 | Worst Hurdle Gap | W(perm loss) | Quality | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | FOX | 13.7% | 29.5% | 13.1% | 38.2% | 0.0% | 0% | 0.94 | 0.78 |
| 2 | ARE | 11.0% | 34.8% | 25.0% | 34.8% | 0.0% | 0% | 0.68 | 0.48 |
| 3 | VICI | 10.4% | 33.7% | 16.5% | 33.7% | 0.0% | 0% | 0.50 | 0.48 |
| 4 | CF | 9.6% | 37.5% | 10.5% | 54.7% | 1.5% | 0% | 0.89 | 0.43 |
| 5 | UHS | 9.3% | 27.3% | 9.7% | 37.2% | 2.3% | 0% | 0.76 | 0.77 |
| 6 | CPT | 6.4% | 25.5% | 11.9% | 25.5% | 0.1% | 0% | 0.56 | 0.48 |
| 7 | BXP | 4.4% | 21.6% | 11.8% | 21.6% | 0.2% | 0% | 0.66 | 0.48 |
| 8 | ADBE | 1.8% | 19.0% | 8.7% | 24.9% | 3.3% | 0% | 0.98 | 0.73 |
| 9 | ELV | 1.2% | 14.8% | 11.3% | 20.7% | 0.7% | 0% | 0.84 | 0.67 |
| 10 | APA | 0.8% | 29.0% | 6.3% | 49.7% | 5.7% | 0% | 0.76 | 0.39 |
| 11 | DECK | 0.4% | 19.5% | 7.4% | 26.8% | 4.6% | 0% | 0.96 | 0.67 |
| 12 | HUM | -0.5% | 17.1% | 8.2% | 24.4% | 3.8% | 0% | 0.87 | 0.63 |
| 13 | CMCSA | -1.0% | 16.9% | 8.2% | 21.1% | 3.8% | 0% | 0.73 | 0.57 |
| 14 | UDR | -1.6% | 20.9% | 6.1% | 20.9% | 5.9% | 0% | 0.52 | 0.48 |
| 15 | EOG | -3.4% | 22.4% | 4.3% | 40.7% | 7.7% | 0% | 0.87 | 0.41 |
| 16 | VMRK | -3.5% | 17.4% | 5.9% | 21.8% | 6.1% | 0% | 0.60 | 0.48 |
| 17 | INVH | -4.2% | 17.5% | 5.2% | 17.5% | 6.8% | 0% | 0.57 | 0.48 |
| 18 | CTSH | -4.9% | 13.9% | 5.4% | 19.5% | 6.6% | 0% | 0.86 | 0.88 |
| 19 | OMC | -5.9% | 13.1% | 5.5% | 18.4% | 6.5% | 0% | 0.86 | 0.62 |
| 20 | O | -6.0% | 18.6% | 2.8% | 18.6% | 9.2% | 0% | 0.49 | 0.48 |

## Upside Ranking — high-dispersion RESEARCH QUEUE (not actionable)

| # | Ticker | E[IRR] | Median | P10 | P90 | W(IRR>hurdle) | Upside to base |
|---|---|---|---|---|---|---|---|
| 1 | CF | 35.1% | 37.5% | 10.5% | 54.7% | 75% | 196% |
| 2 | CI | 34.0% | 37.5% | -6.5% | 67.4% | 75% | 240% |
| 3 | ARE | 32.4% | 34.8% | 25.0% | 34.8% | 100% | 346% |
| 4 | VICI | 29.4% | 33.7% | 16.5% | 33.7% | 100% | 327% |
| 5 | APA | 28.5% | 29.0% | 6.3% | 49.7% | 75% | 181% |
| 6 | FOX | 27.6% | 29.5% | 13.1% | 38.2% | 100% | 118% |
| 7 | UHS | 25.3% | 27.3% | 9.7% | 37.2% | 75% | 91% |
| 8 | EOG | 22.5% | 22.4% | 4.3% | 40.7% | 75% | 94% |
| 9 | CPT | 22.1% | 25.5% | 11.9% | 25.5% | 75% | 211% |
| 10 | BXP | 19.2% | 21.6% | 11.8% | 21.6% | 75% | 166% |
| 11 | DECK | 18.3% | 19.5% | 7.4% | 26.8% | 75% | 40% |
| 12 | FISV | 18.1% | 28.4% | -36.7% | 52.1% | 75% | 116% |
| 13 | ADBE | 17.9% | 19.0% | 8.7% | 24.9% | 75% | 29% |
| 14 | UDR | 17.2% | 20.9% | 6.1% | 20.9% | 75% | 159% |
| 15 | HUM | 16.7% | 17.1% | 8.2% | 24.4% | 75% | 50% |
| 16 | CMCSA | 15.8% | 16.9% | 8.2% | 21.1% | 75% | 50% |
| 17 | VMRK | 15.6% | 17.4% | 5.9% | 21.8% | 75% | 123% |
| 18 | ELV | 15.4% | 14.8% | 11.3% | 20.7% | 75% | 42% |
| 19 | KDP | 15.2% | 17.4% | -6.1% | 32.0% | 75% | 61% |
| 20 | O | 14.6% | 18.6% | 2.8% | 18.6% | 75% | 134% |

## Week-over-week

Previous run: 2026-12-04

- Entered Robust Top: CTSH, O
- Exited Robust Top: HPQ, INTU
- Entered Upside Top: O
- Exited Upside Top: HPQ

Largest robust-rank moves:

- EFX: 313 → 286 (+27)
- BR: 107 → 132 (-25)
- ATO: 311 → 288 (+23)
- KR: 256 → 233 (+23)
- CSCO: 139 → 160 (-21)

## Scenarios for Ranked Names (Bear / Base / Bull)

| Ticker | Scenario | P | Growth y1 | Margin | Terminal ROIC | Value/share | IRR 5y | Return 5y |
|---|---|---|---|---|---|---|---|---|
| FOX | bear | 25% | -1.0% | 19.8% | 7.3% | 78.47 | 13.1% | 71% |
| FOX | base | 50% | 4.4% | 22.2% | 47.8% | 137.93 | 29.5% | 238% |
| FOX | bull | 25% | 8.6% | 24.1% | 50.3% | 185.02 | 38.2% | 363% |
| CF | bear | 25% | -6.3% | 22.8% | 7.0% | 122.21 | 10.5% | 53% |
| CF | base | 50% | 10.9% | 31.1% | 18.7% | 316.48 | 37.5% | 361% |
| CF | bull | 25% | 24.6% | 38.4% | 20.1% | 589.76 | 54.7% | 757% |
| UHS | bear | 25% | 1.9% | 8.8% | 8.1% | 176.58 | 9.7% | 49% |
| UHS | base | 50% | 7.1% | 10.7% | 16.7% | 340.91 | 27.3% | 216% |
| UHS | bull | 25% | 11.3% | 12.1% | 18.9% | 488.55 | 37.2% | 360% |
| ADBE | bear | 25% | 8.8% | 30.5% | 11.3% | 187.38 | 8.7% | 44% |
| ADBE | base | 50% | 12.8% | 34.4% | 59.0% | 268.42 | 19.0% | 125% |
| ADBE | bull | 25% | 16.0% | 37.7% | 60.0% | 329.35 | 24.9% | 183% |
| ELV | bear | 25% | 0.4% | 4.9% | 7.2% | 443.30 | 11.3% | 65% |
| ELV | base | 50% | 6.2% | 5.9% | 7.2% | 526.79 | 14.8% | 102% |
| ELV | bull | 25% | 10.9% | 6.6% | 7.2% | 680.66 | 20.7% | 161% |
| APA | bear | 25% | -9.6% | 21.3% | 6.8% | 40.99 | 6.3% | 28% |
| APA | base | 50% | 13.9% | 31.8% | 8.5% | 112.44 | 29.0% | 263% |
| APA | bull | 25% | 32.6% | 40.8% | 8.9% | 249.27 | 49.7% | 704% |
| DECK | bear | 25% | 7.5% | 15.9% | 10.0% | 69.22 | 7.4% | 36% |
| DECK | base | 50% | 12.3% | 18.9% | 57.8% | 105.71 | 19.5% | 130% |
| DECK | bull | 25% | 16.2% | 21.4% | 60.0% | 136.08 | 26.8% | 206% |
| HUM | bear | 25% | 14.7% | 2.6% | 8.3% | 418.93 | 8.2% | 48% |
| HUM | base | 50% | 19.3% | 3.7% | 8.3% | 620.59 | 17.1% | 121% |
| HUM | bull | 25% | 23.0% | 4.8% | 8.3% | 841.08 | 24.4% | 201% |
| CMCSA | bear | 25% | -6.9% | 15.0% | 6.6% | 26.50 | 8.2% | 40% |
| CMCSA | base | 50% | 0.3% | 18.4% | 6.6% | 39.56 | 16.9% | 113% |
| CMCSA | bull | 25% | 6.1% | 20.7% | 6.6% | 51.42 | 21.1% | 182% |
| EOG | bear | 25% | -1.0% | 20.2% | 7.1% | 124.68 | 4.3% | 20% |
| EOG | base | 50% | 21.1% | 29.6% | 8.2% | 271.45 | 22.4% | 182% |
| EOG | bull | 25% | 38.7% | 38.1% | 8.3% | 559.35 | 40.7% | 476% |
| CTSH | bear | 25% | -0.5% | 12.9% | 8.7% | 53.72 | 5.4% | 26% |
| CTSH | base | 50% | 4.4% | 15.0% | 12.4% | 73.62 | 13.9% | 87% |
| CTSH | bull | 25% | 8.3% | 16.5% | 13.0% | 91.37 | 19.5% | 138% |
| OMC | bear | 25% | 18.8% | 12.9% | 7.2% | 121.32 | 5.5% | 33% |
| OMC | base | 50% | 25.0% | 14.6% | 7.2% | 175.53 | 13.1% | 91% |
| OMC | bull | 25% | 30.0% | 15.9% | 7.2% | 224.10 | 18.4% | 143% |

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
- HUM — bounds: forward_roic_floor_hit;reinvestment_cap_hit
- CMCSA — bounds: forward_roic_floor_hit;share_change_floor_hit;reinvestment_cap_hit
- UDR — bounds: specialist_model_v1
- EOG — bounds: reinvestment_cap_hit
- VMRK — bounds: specialist_model_v1
- INVH — bounds: specialist_model_v1
- OMC — bounds: base_growth_cap_hit;share_change_cap_hit;reinvestment_cap_hit
- O — bounds: specialist_model_v1

## Turnaround Watchlist (material events)

| Ticker | Triggers | Wk drop | Drawdown | Status | Evidence needed |
|---|---|---|---|---|---|
| DELL | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| NOW | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| HPE | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| CIEN | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| TWLO | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| FIS | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| NVDA | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| AMAT | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| LRCX | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| MRVL | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| SNDK | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| DDOG | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| LITE | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| TER | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |
| FLEX | drawdown_from_high | - | - | awaiting_new_evidence | a post-event 10-Q/10-K or updated guidance reflecting the event |

## Key Risks and Failure Conditions

- ARE: nan
- VICI: nan
- CF: cyclical_revenue
- CPT: nan
- BXP: nan
- ADBE: heavy_sbc
- ELV: incremental_roic_below_wacc
- APA: cyclical_revenue, incremental_roic_below_wacc
- HUM: thin_interest_coverage, incremental_roic_below_wacc
- CMCSA: thin_interest_coverage, incremental_roic_below_wacc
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
- MCO Moody's Corporation — financial_sector_model_not_supported
- KKR KKR & Co. Inc. — asset_management_model_not_supported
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
- TROW T. Rowe Price Group, Inc. — asset_management_model_not_supported
- PFG Principal Financial Group, Inc. — asset_management_model_not_supported
- SBAC SBA Communications Corporation — specialist_missing_book_or_price
- DELL Dell Technologies Inc. — material_event_requires_reunderwriting
- NOW ServiceNow, Inc. — material_event_requires_reunderwriting
- HPE Hewlett Packard Enterprise Company — material_event_requires_reunderwriting
- CIEN Ciena Corporation — material_event_requires_reunderwriting
- TWLO Twilio Inc. — material_event_requires_reunderwriting
- FIS Fidelity National Information Services, Inc. — material_event_requires_reunderwriting
- NVDA NVIDIA Corporation — material_event_requires_reunderwriting
- AMAT Applied Materials, Inc. — material_event_requires_reunderwriting
- LRCX Lam Research Corporation — material_event_requires_reunderwriting
- MRVL Marvell Technology, Inc. — material_event_requires_reunderwriting
- SNDK Sandisk Corporation — material_event_requires_reunderwriting
- DDOG Datadog, Inc. — material_event_requires_reunderwriting
- LITE Lumentum Holdings Inc. — material_event_requires_reunderwriting
- TER Teradyne, Inc. — material_event_requires_reunderwriting
- FLEX Flex Ltd. — material_event_requires_reunderwriting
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
