# Renewable Energy and Grid Carbon Intensity Analysis Using Python | Great Britain

## Business Problem

Electricity consumption at different times of the day can result in significantly different carbon emissions. Businesses with flexible electricity demand need to identify when electricity consumption has the lowest environmental impact.

## Research Questions

- How is renewable electricity share associated with grid carbon intensity?
- Which renewable energy source contributes the most to the reported electricity mix?
- When is electricity consumption associated with the lowest carbon intensity?
- Can optimising electricity consumption schedules reduce forecast CO₂ emissions?

## Data Source and Scope

The analysis uses public data from the National Energy System Operator (NESO) Carbon Intensity API. The historical dataset covers 26 September to 2 October 2026 inclusive, comprising 336 half-hourly generation observations across Great Britain. Estimated actual carbon intensity was available for all 336 observations. The data was retrieved on 3 October 2026 at 07:58:55 UTC. The latest analysis uses the saved API responses in sample mode, including the forecast retrieved at that time.

## Methodology

- Extracted electricity generation mix and grid carbon intensity data using the NESO REST API.
- Processed JSON responses and structured the dataset using Python and Pandas.
- Performed data cleaning, timestamp alignment, data validation and time-series analysis.
- Calculated renewable electricity shares, descriptive statistics and Pearson correlation.
- Developed visualisations using Matplotlib to identify generation trends and the relationship between renewable share and carbon intensity.
- Compared estimated emissions for the same 1 kWh of electricity consumption at the lowest and highest recorded carbon intensities. A rolling-window scheduling analysis evaluated continuous two-hour operating schedules using the saved carbon intensity forecast.

## Key Findings

| Performance indicator | Result |
| --- | ---: |
| Complete half-hourly generation observations | 336 |
| Matched observations for correlation | 336 |
| Observations missing estimated actual carbon intensity | 0 |
| Average renewable electricity share | 51.98% |
| Average wind contribution | 35.73% |
| Average solar contribution | 6.37% |
| Peak renewable contribution | 73.6% |
| Minimum estimated actual carbon intensity | 47 g CO₂/kWh |
| Maximum estimated actual carbon intensity | 235 g CO₂/kWh |
| Pearson correlation | −0.923 |
| Difference in estimated emissions between historical extremes | 80.0% lower |

Renewables include wind, solar, hydro and biomass. The average share weights every half-hour equally.

## Solution Obtained

The analysis identified a strong negative relationship between renewable electricity share and grid carbon intensity (Pearson r = −0.923), using 336 matched observations. Wind was the largest renewable contributor, averaging 35.73% of the reported electricity mix.

To explore a practical scheduling solution, the estimated emissions associated with consuming 1 kWh of electricity during the lowest- and highest-carbon half-hourly intervals were compared. Both scenarios use the same amount of electricity. A forecast-based rolling-window analysis also assessed 44 possible two-hour operating schedules for a constant 7 kW electrical load.

## Scheduling Results

| Historical operating interval | Time (UTC) | Estimated emissions for 1 kWh |
| --- | --- | ---: |
| Highest-carbon interval | 28 Sep, 17:00–17:30 | 0.235 kg CO₂ |
| Lowest-carbon interval | 27 Sep, 13:30–14:00 | 0.047 kg CO₂ |
| Difference | Same electricity consumption | 0.188 kg CO₂ (80.0% lower) |

This comparison uses historical estimated actual carbon intensity. The forecast-based analysis additionally evaluates 44 possible two-hour operating schedules for a 7 kW electrical load, consuming 14 kWh in each schedule.

| Forecast operating schedule | Time (UTC) | Estimated emissions for 14 kWh |
| --- | --- | ---: |
| Earliest feasible schedule | 3 Oct, 08:00–10:00 | 2.184 kg CO₂ |
| Optimal low-carbon schedule | 4 Oct, 05:30–07:30 | 1.610 kg CO₂ |
| Difference | Same electricity consumption | 0.574 kg CO₂ (26.3% lower) |

The optimal forecast mean carbon intensity was 115 g CO₂/kWh, compared with 156 g CO₂/kWh for the earliest feasible schedule. The candidate count, earliest schedule and percentage difference were calculated from the same saved forecast used in the notebook. These results relate to the forecast retrieved on 3 October 2026.

## Conclusion

The analysis of 336 complete half-hourly electricity generation records identified an average renewable electricity share of 51.98%, with wind making the largest contribution at 35.73%. Across all 336 matched observations, a strong negative correlation (r = −0.923) showed that higher renewable electricity shares generally coincided with lower grid carbon intensity.

For example, consuming 1 kWh during the lowest-carbon interval would have been associated with estimated emissions of 0.047 kg CO₂, compared with 0.235 kg CO₂ during the highest-carbon interval. This represents an 80.0% lower emissions estimate for the same electricity consumption.

The forecast-based scheduling model evaluated 44 possible two-hour operating schedules for the same 14 kWh of electricity consumption. Selecting the optimal schedule reduced estimated forecast emissions from 2.184 kg CO₂ to 1.610 kg CO₂, representing a potential reduction of 26.3% compared with the earliest feasible schedule. These findings demonstrate how businesses could use carbon intensity data to identify opportunities for lower-carbon electricity consumption and support informed sustainability decisions. The 80.0% figure compares historical extremes, while the 26.3% figure compares two schedules using the saved forecast from 3 October 2026. Both are estimated emissions differences, and actual emissions avoided by shifting demand may differ.

## Technologies Used

Python, Pandas, Matplotlib, Jupyter Notebook, REST APIs, JSON, time-series analysis, statistical analysis, data visualisation and rolling-window optimisation.

## Data Attribution

NESO Carbon Intensity API — https://carbonintensity.org.uk/
API reference — https://carbon-intensity.github.io/api-definitions/
Source data licensed under CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/

