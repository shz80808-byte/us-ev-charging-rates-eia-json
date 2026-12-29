# US 50-State EV Charging Electricity Rates & 20 Popular EV Models (2026 Reference)

Clean, machine-readable JSON & CSV datasets covering **50 US state residential electricity rate references (¢/kWh)** and **20 popular 2025–2026 EVs** (usable battery kWh, EPA combined range, kWh/mi).

- **States Dataset**: [`data/us_50_states_eia_rates_2026.json`](data/us_50_states_eia_rates_2026.json) · [`data/us_50_states_eia_rates_2026.csv`](data/us_50_states_eia_rates_2026.csv)
- **EV Models Dataset**: [`data/ev_models_2025_2026.json`](data/ev_models_2025_2026.json) · [`data/ev_models_2025_2026.csv`](data/ev_models_2025_2026.csv)
- **Interactive Calculator**: [EVCostHQ — 2026 EV Charging Cost Calculator](https://evcosthq.com/) · [EV vs Gas Calculator](https://evcosthq.com/ev-vs-gas-calculator) · [Tesla Charging Cost](https://evcosthq.com/tesla-charging-cost-calculator)
- **License**: CC0 1.0 Universal

## Charging Loss Formula

Multiplying usable battery kWh by your utility rate understates real home Level 2 electricity usage by **~8%–12%** due to AC-to-DC onboard inverter and thermal losses:

```text
wall_kwh_home = (battery_kwh * (end_pct - start_pct) / 100) / (1 - charging_loss)   # default charging_loss = 0.10
session_cost  = wall_kwh_home * rate_usd_per_kwh
cost_per_mile = ((battery_kwh / epa_range_miles) / (1 - charging_loss)) * rate_usd_per_kwh
```

## Snapshot Highlights (50-State Simple Avg: 17.9¢/kWh)

| Lowest Reference States | Rate | Highest Reference States | Rate |
|---|---:|---|---:|
| Idaho (ID) | 11.9¢/kWh | Hawaii (HI) | 48.3¢/kWh |
| North Dakota (ND) | 12.1¢/kWh | California (CA) | 30.9¢/kWh |
| Utah (UT) | 12.2¢/kWh | Massachusetts (MA) | 30.1¢/kWh |
| Nebraska (NE) | 12.4¢/kWh | Connecticut (CT) | 29.8¢/kWh |
| Louisiana (LA) | 12.6¢/kWh | Rhode Island (RI) | 28.9¢/kWh |

> **Note**: Values are statewide residential average references (2025–2026 EIA baseline). Off-peak Time-of-Use (TOU) utility plans can reduce home charging cost substantially — customize your exact utility rate on [EVCostHQ](https://evcosthq.com/).
