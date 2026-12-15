# Retaliatory tariffs playbook: CPI impact for Moody's scenarios

Dec 14, 2026 · @Xiaokai

## Key points

- **What is in force:** Canada taxes U.S. steel and aluminum at 50% and non-CUSMA autos at 25%, plus the Sept 8, 2026 round on C$27.6bn of U.S. goods at 15% to 50%. The broad 2025 counter-tariffs were removed on Sept 1, 2025.
- **Expected impact:** a one-time rise in the CPI level, not a permanent rise in inflation. For the tariffs in force: about 1.1 pp (dampened), 2.4 pp at full pass-through.
- **How costs reach prices:** directly through U.S. goods households buy, and through supply chains, which carry about two-thirds of the effect. Competition absorbs roughly half of a 25% tariff.
- **Evidence:** in 2025 retailers passed through about one-quarter of the tariff (about 0.3 pp of inflation), and prices reversed about three months after removal. The Bank of Canada saw a 0.4% peak in 2026Q1; our 0.64 pp for that quarter is the upper end of the range.
- **Model:** tariff by product group, then dampening (BoC SWP 2026-36), then the supply-chain network (SWP 2026-35), then CPI weights. It runs in `tariff_price_model` v5.
- **Moody's add-factor:** 0.70 pp is already in actual CPI at 2026Q3; add 0.41 pp to the CPI level by 2030Q4, at most 0.25 pp a year on CPI y/y. Increases phase in 75% within six quarters; decreases within one quarter.
- **Rules:** add to the level, not to inflation every year; don't count tariffs Moody's already carries; move the last actual quarter and the tariff schedule with each vintage; check the Finance Canada list before each update.

## Summary

Canada's counter-tariffs now in force raise the CPI level by about 1.1 pp in the long run (dampened estimate), and the forecast add-factor for Moody's CPI is about 0.4 pp, peaking at 0.25 pp a year on CPI y/y. These are the default results of `tariff_price_model` (version 5) with 2024 input-output data and 2024 trade, and the last actual CPI quarter set to 2026Q3.

This playbook is for anyone who updates the tariff layer of Moody's macro scenarios for Canadian credit risk (IFRS 9). It covers what the tariffs are, what they do to prices, how the model measures that, and how to run it and put the result into Moody's CPI.

| Package | Tariffs | CPI level effect, full pass-through (pp) | CPI level effect, dampened (pp) |
| --- | --- | --- | --- |
| Pre-Sept 2025 (Mar 4 to Aug 31, 2025) | C$96bn of U.S. goods at 25% | 2.81 | 1.51 |
| Post-Sept 2025 (in force) | C$50bn: steel, aluminum, autos at 25% | 1.41 | 0.75 |
| Sept 8, 2026 round (in force, increase only) | C$27.6bn at 15%, 25%, 50% | 0.98 | 0.37 |
| **In force now (post-Sept 2025 + Sept 2026)** |  | **2.39** | **1.12** |

Use the dampened column. Full pass-through is an upper bound.

## What retaliatory tariffs are

A retaliatory tariff (counter-tariff, or surtax) is a tax Canada charges on imports from the United States in response to U.S. tariffs on Canadian goods. The Canadian importer pays it at the border, as a percentage of the customs value. It is a cost to Canadian firms and households, not to the U.S. exporter, unless the exporter cuts its price.

What matters for prices is which U.S. goods are covered, at what rate, and for how long. Canadian goods sold to Canadians are not taxed, but they compete with taxed U.S. goods and are made with U.S. inputs, so their prices can rise too.

| Date | Canada's counter-tariffs on U.S. goods | Status |
| --- | --- | --- |
| Sept 8, 2026 | 15%, 25% and 50% on C$27.6bn (steel and aluminum, dairy, appliances, agricultural equipment, pulp and paper, plastics, electronics, furniture, clothing); steel and aluminum raised from 25% to 50% | In force |
| Sept 1, 2025 | All counter-tariffs removed except on steel, aluminum and autos (C$30.3bn of the March list removed) | In force: steel, aluminum, autos at 25% |
| Apr 9, 2025 | 25% on U.S. vehicles that are not CUSMA-compliant, and on the non-Canadian content of compliant ones | In force |
| Mar 13, 2025 | 25% on C$29.8bn: steel, aluminum and other goods | Steel and aluminum still in force; other goods removed Sept 1, 2025 |
| Mar 4, 2025 | 25% on C$30bn of consumer and other goods | Removed Sept 1, 2025 |

As of this playbook's date, the Finance Canada list was last modified on Oct 9, 2026, and the remission framework still allows relief case by case. Canada and the U.S. are negotiating, so check the [Finance Canada list](https://www.canada.ca/en/department-finance/programs/international-trade-finance-policy/canadas-response-us-tariffs/complete-list-us-products-subject-to-counter-tariffs.html) before every update. Sources: [Finance Canada, Aug 2026 announcement](https://www.canada.ca/en/department-finance/news/2026/08/canada-announces-targeted-countermeasures-and-substantive-support-for-workers-and-businesses-in-response-to-us-tariffs.html), [EY, Sept 2025 removal](https://www.ey.com/en_ca/technical/tax/tax-alerts/2025/tax-alert-2025-no-43), [Canada Gazette SOR/2025-181](https://gazette.gc.ca/rp-pr/p2/2025/2025-09-10/html/sor-dors181-eng.html).

## Expected impact

Counter-tariffs raise the CPI level once, by a fraction of a percentage point to about 1.5 pp, spread over several quarters; they do not raise inflation permanently. When a tariff is removed, prices come back down within about a quarter.

The cost reaches consumer prices through three channels:

- **Direct:** households buy U.S. goods (food, appliances, clothing, cars) that now cost more.
- **Supply chain:** Canadian firms buy U.S. inputs (steel, machinery, chemicals), and their higher costs pass along domestic supply chains to final prices. The Bank of Canada estimates that two-thirds of the total price response comes from this channel.
- **Competition (dampening):** U.S. sellers absorb part of the tariff, and Canadian and other competitors take market share. Only part of the cost reaches prices.

| Estimate | Package or episode | CPI effect | Source |
| --- | --- | --- | --- |
| Our model, dampened | Pre-Sept 2025 / post-Sept 2025 / in force now | 1.51 / 0.75 / 1.12 pp of the level, long run | `tariff_price_model` v5 |
| Our model, full pass-through | Same | 2.81 / 1.41 / 2.39 pp | `tariff_price_model` v5 |
| BoC network model, full pass-through | Pre-Sept / post-Sept 2025 | 1.56 / 0.72 pp of consumption prices | [SWP 2026-35](https://www.bankofcanada.ca/2026/10/staff-working-paper-2026-35/) |
| BoC market model | 25% on all U.S. imports | 0.66% of the price index, against 1.25% with full cost pass-through | [SWP 2026-36](https://econpapers.repec.org/RePEc:bca:bocawp:26-36) |
| Retail prices, 2025 episode | March 2025 counter-tariffs | Tariffed goods up about 6% (one-quarter of the 25% tariff) by mid-June 2025; about 0.3 pp added to inflation; back to normal about three months after removal | [Sparks at Bank, May 2026](https://bankofcanada.ca/2026/05/sparks-at-bank-article-2026-13/), [SWP 2026-22](https://publications.gc.ca/site/eng/9.965189/publication.html) |
| BoC projection | Counter-tariffs as of Oct 2025 | Peak about 0.4% of the CPI level in 2026Q1 | [MPR, October 2025](https://www.bankofcanada.ca/?p=248660) |
| 2018 steel and aluminum episode | Canada's 2018 counter-tariffs | High but incomplete pass-through; the BoC assumed 75% of costs reach consumer prices within six quarters | [SAN 2025-18](https://www.bankofcanada.ca/2025/06/staff-analytical-note-2025-18/) |

Our dampened estimates are long-run levels. With the six-quarter phase-in, the CPI layer puts the level effect at 0.64 pp in 2026Q1, above the Bank's 0.4% for the same quarter. The gap comes from two places: our model is calibrated to the papers' long-run structure, and retailers passed through less in 2025 because they expected the tariffs to be short-lived. Treat our numbers as the upper end of the range.

## How the model works

The model turns a list of tariffed U.S. products into a CPI level effect in four steps, combining two Bank of Canada staff papers: the network model of SWP 2026-35 and the market model of SWP 2026-36.

![A tariff list becomes a quarterly CPI add-factor in five steps](img/model_flow.png)

1. **Tariff by product group.** Each HS6 product on a Finance Canada list gets its tariff, weighted by Canada's 2024 imports from the U.S. (Statistics Canada CIMT). Each list is scaled to its official value. Products are grouped into the paper's 21 goods (the HS sections).
2. **Dampening (SWP 2026-36).** A market model of 11 firm types per industry (five U.S. and five rest-of-world size classes, plus Canadian firms) works out how much of a tariff reaches prices. With 25% tariffs about 55% does; at 50%, about 35%. The one calibrated number is N, the number of Canadian firms per industry (15.98), fitted to the paper's Table F.1.
3. **Supply-chain network (SWP 2026-35).** For 20 sectors, the share of each sector's costs that is U.S. inputs (aUS) and domestic inputs (aCA) comes from Statistics Canada's input-output table. The price change of every sector is solved at once: dp = (I − A\_CA Ω\_CA)⁻¹ A\_US Ω\_US τ.
4. **CPI.** Sector price changes are weighted by household spending on domestic output, plus households' direct purchases of U.S. goods (the consumer channel, our addition to the paper).

The result is a long-run change in the CPI level, in percentage points, for each package. The model is linear in the tariffs, so packages can be added.

|  | `tariff_price_model` (production) | `tariff_iot_model` (next version) |
| --- | --- | --- |
| Detail | 20 sectors, 21 goods (HS sections) | About 220 input-output industries, no goods sections |
| Input-output data | Public table 36-10-0001-01 (2024), or Statistics Canada's IOT workbook | IOT workbook only (Domestic and Import-from-US tables) |
| Product link | HS chapter to HS section | BS-HS8 file from Statistics Canada |
| U.S. input shares | Import proportionality, or the IOT tables | Measured in the IOT tables |
| CPI layer for Moody's | Yes (Step 4) | Not yet |
| Status | In use; v5 with the CPI layer | Tested on simulated files; needs the real IOT and BS-HS8 files |

## Implementation in Moody's scenarios

Moody's CPI equation has no tariff term, so the tariff effect goes on top of its baseline as a quarterly add-factor: about 0.4 pp to the CPI level by 2030Q4, or at most 0.25 pp a year on CPI y/y, with 2026Q3 as the last actual quarter. The CPI layer (Step 4 of `tariff_price_model`, tabs C1 and C2) does this in three steps.

**1. Target for each quarter.** The share of the quarter each package was in force, times its CPI effect (dampened by default). History: the pre-Sept 2025 package from March 2025 (0.35 of 2025Q1), two-thirds of 2025Q3 before the Sept 1 removal, then the post-Sept 2025 package, plus a quarter of the Sept 2026 round in 2026Q3. Forecast quarters assume the tariffs in force stay: 0.75 + 0.37 = 1.12 pp.

**2. Phase-in.** Each quarter, the CPI level closes a fixed share of the gap to its target:

```latex
L_t = L_{t-1} + \lambda \, (T_t - L_{t-1}), \qquad \lambda = 1 - (1 - 0.75)^{1/6} = 0.206
```

This puts 75% of an increase into prices within six quarters ([SAN 2025-18](https://www.bankofcanada.ca/2025/06/staff-analytical-note-2025-18/)). A decrease passes through in one quarter, because prices returned to normal about three months after the Sept 1, 2025 removal ([Sparks at Bank](https://bankofcanada.ca/2026/05/sparks-at-bank-article-2026-13/)).

**3. Add only what is not in the data yet.** Actual CPI already holds the tariff effect up to the last actual quarter (0.70 pp at 2026Q3). The add-factor is the level effect after that quarter minus the level at that quarter. Converted to y/y: add-factor(t) − add-factor(t − 4), added to Moody's baseline CPI y/y.

![The tariffs in force add about 0.4 pp to the CPI level after 2026Q3](img/cpi_layer_path.png)

*Source: tariff_price_model v5 CPI layer, dampened results, 75% within six quarters, 2025Q1 to 2030Q4.*

Rules that keep the add-factor right:

- **Add to the level, not to inflation every year.** A level effect raises inflation only while it phases in, then inflation returns to baseline. Adding the same number to inflation each year would make the gap grow forever.
- **Do not count tariffs twice.** If Moody's baseline already reflects tariffs (through PPI or import prices), set the share already in Moody's (C1 B11) above zero.
- **Move the last actual quarter with each Moody's vintage.** Effects up to that quarter are in the data.
- **Change the forecast shares when tariffs change.** A removal is a share of 0 from the quarter it takes effect.

## Runbook: updating the tariff layer

One update takes one run of `python run.py` once the inputs are current; the steps below are in the order to do them. The project is `tariff_price_model 5` (Python 3 with numpy and openpyxl only).

1. **Check the tariffs in force** on the [Finance Canada list](https://www.canada.ca/en/department-finance/programs/international-trade-finance-policy/canadas-response-us-tariffs/complete-list-us-products-subject-to-counter-tariffs.html). If a list changed, rebuild the product flags with `python -m tpm.tariff_lists` and look at the comparison it prints.
2. **Set the scenario**, if one is needed: rates and coverage by HS chapter in `data/scenario_hs2.csv`, rates for single products in `data/scenario_hs6_overrides.csv`.
3. **Update the CPI layer schedule** in `data/cpi_layer_quarters.csv`: the share of each quarter each package is in force, any target override, and Moody's baseline CPI y/y for the vintage.
4. **Run** `python run.py --last-actual 2026Q3` with the last quarter of actual CPI in the Moody's vintage. Options: `--trade-start 2025-01 --trade-end 2025-12` for newer trade, `--io-year`, `--iot <IOT workbook>` for Statistics Canada's domestic and imported tables, `--cpi-measure full`, `--passthrough-share 0.60` for a slower phase-in.
5. **Check** the printed results and the workbook's Checks tab: every row must say PASS (INFO rows are for reading). Then run `python tests/test_model.py`.
6. **Take the add-factor** from `output/cpi_layer_*.csv` or tab C2: column "y/y add-factor (pp)" for Moody's CPI y/y, or "Forecast level add (pp)" for the CPI level.
7. **Record** the run: the date, the Moody's vintage, the last actual quarter, the tariffs assumed in force, and the options used.

| Output | What is in it |
| --- | --- |
| `output/summary_*.csv` | CPI effect by package and specification; price change by sector |
| `output/cpi_layer_*.csv` | Quarterly target, level effect, add-factor, adjusted CPI y/y |
| `output/Tariff_Model_*.xlsx` | The whole calculation as live formulas: Results, Scenario, Settings, T1-T3 tariffs, D1-D12 market model, N1-N8 network, C1-C2 CPI layer, Checks, References |

In the workbook, yellow cells can be changed and everything recalculates: Settings (denominator in B5, IOT switches in B7-B9), the Scenario sheet, and C1-C2 for the CPI layer.

## Judgement calls and limitations

The estimate is a cost-push effect on the CPI level under the tariffs as listed; five choices move it most, and each should be stated with the scenario.

| Choice | Default | Alternative and its effect |
| --- | --- | --- |
| Pass-through | Dampened (market model) | Full pass-through roughly doubles the effect (2.39 against 1.12 pp for tariffs in force) |
| Phase-in speed | 75% within six quarters | 60% within six quarters (2018 evidence) lowers the near-term add-factor; the long-run level is unchanged |
| Denominator of input shares | Intermediate inputs | Total costs gives smaller input shares and a much smaller supply-chain multiplier |
| Input-output data | Public table, import proportionality | Statistics Canada's IOT tables measure who buys U.S. inputs instead of assuming it |
| Share already in Moody's CPI | 0 | Raise it if Moody's PPI or import prices already carry tariffs |

What the model leaves out:

- **Remissions.** Relief granted case by case lowers the tariffs actually paid. The BoC's average tariff rates include remissions; ours do not, so ours are higher.
- **Expectations of how long tariffs last.** In 2025 retailers passed through about one-quarter of the tariff, partly because they expected it to be short-lived. The model assumes the tariff lasts.
- **Macro feedback.** No exchange rate, no monetary policy response and no drop in demand. If Moody's model carries these, leave them to it.
- **Product-to-industry link.** Products are grouped by HS section, so a good's dampening comes from the industries listed for that section. Yogurt, for example, is HS section 1, but it is made by dairy manufacturing (NAICS 31), not agriculture. The `tariff_iot_model` project removes this with Statistics Canada's BS-HS8 file.
- **Lists at HS6.** Finance Canada lists 8-digit tariff items; trade data are HS6. Each list is scaled down to its official value.
- **Data vintage.** The 2023 and 2024 input-output tables are advanced (modelled) estimates. There is no 2025 table yet.

## Sources

- [Bustamante et al. (2026), The Production Network Amplification of Retaliatory Tariffs, BoC Staff Working Paper 2026-35](https://www.bankofcanada.ca/2026/10/staff-working-paper-2026-35/)
- [Bustamante et al. (2026), How Do Import Tariffs Affect Aggregate Prices? Theory and Evidence from Canada, BoC Staff Working Paper 2026-36](https://econpapers.repec.org/RePEc:bca:bocawp:26-36)
- [Cavallo, Kostyshyna, Kryvtsov and Vieyra (2026), How Canada's counter-tariffs impacted consumer prices, Sparks at Bank](https://bankofcanada.ca/2026/05/sparks-at-bank-article-2026-13/)
- [Cavallo, Kostyshyna, Kryvtsov and Vieyra (2026), The Price Impact of Canadian Retaliatory Tariffs, BoC Staff Working Paper 2026-22](https://publications.gc.ca/site/eng/9.965189/publication.html)
- [Lam (2025), Assessing tariff pass-through to consumer prices in Canada: Lessons from 2018, BoC Staff Analytical Note 2025-18](https://www.bankofcanada.ca/2025/06/staff-analytical-note-2025-18/)
- [Bank of Canada, Monetary Policy Report, October 2025: Shifts in cost pressures](https://www.bankofcanada.ca/?p=248660)
- [Bank of Canada, Monetary Policy Report, January 2026: Tariff and other assumptions](https://www.bankofcanada.ca/publications/mpr/mpr-2026-01-28/section-8/)
- [Department of Finance Canada, Complete list of U.S. products subject to counter tariffs](https://www.canada.ca/en/department-finance/programs/international-trade-finance-policy/canadas-response-us-tariffs/complete-list-us-products-subject-to-counter-tariffs.html)
- [Department of Finance Canada, Canada announces targeted countermeasures (August 2026)](https://www.canada.ca/en/department-finance/news/2026/08/canada-announces-targeted-countermeasures-and-substantive-support-for-workers-and-businesses-in-response-to-us-tariffs.html)
- [Canada Gazette, SOR/2025-181: removal of most counter-tariffs from Sept 1, 2025](https://gazette.gc.ca/rp-pr/p2/2025/2025-09-10/html/sor-dors181-eng.html)
- [EY Tax Alert 2025 No. 43: Canada removing tariffs on certain US goods](https://www.ey.com/en_ca/technical/tax/tax-alerts/2025/tax-alert-2025-no-43)
- Statistics Canada, Table 36-10-0001-01 (input-output tables, detail level) and Canadian International Merchandise Trade (CIMT) import files
