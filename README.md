# Renewable Energy and Grid Carbon Intensity Analysis Using Python | Great Britain

## Business Problem

Electricity consumption at different times of the day can result in significantly different carbon emissions. Businesses with flexible electricity demand need to identify when electricity consumption has the lowest environmental impact.

## Research Questions

- How is renewable electricity share associated with grid carbon intensity?
- Which renewable energy source contributes the most to the reported electricity mix?
- When is electricity consumption associated with the lowest carbon intensity?
- Can optimising electricity consumption schedules reduce forecast CO₂ emissions?

## Data Source and Scope

The analysis uses public data from the National Energy System Operator (NESO) Carbon Intensity API. The historical dataset covers 12 December to 18 December 2026 inclusive, comprising 336 half-hourly generation observations across Great Britain. Estimated actual carbon intensity was available for 292 of these observations. The data was retrieved on 19 December 2026 at 21:50 UTC. Both the 24-hour and 48-hour forecast requests were unsuccessful, so the analysis uses historical observations.

## Methodology

- Extracted electricity generation mix and grid carbon intensity data using the NESO REST API.
- Processed JSON responses and structured the dataset using Python and Pandas.
- Performed data cleaning, timestamp alignment, data validation and time-series analysis.
- Calculated renewable electricity shares, descriptive statistics and Pearson correlation.
- Developed visualisations using Matplotlib to identify generation trends and the relationship between renewable share and carbon intensity.
- Compared estimated emissions for the same 1 kWh of electricity consumption at the lowest and highest recorded carbon intensities. A rolling-window scheduling analysis was prepared but could not be completed because forecast data was unavailable.

## Key Findings

| Performance indicator | Result |
| --- | ---: |
| Complete half-hourly generation observations | 336 |
| Matched observations for correlation | 292 |
| Observations missing estimated actual carbon intensity | 44 |
| Average renewable electricity share | 56.23% |
| Average wind contribution | 47.45% |
| Average solar contribution | 0.71% |
| Peak renewable contribution | 72.6% |
| Minimum estimated actual carbon intensity | 37 g CO₂/kWh |
| Maximum estimated actual carbon intensity | 215 g CO₂/kWh |
| Pearson correlation | −0.772 |
| Difference in estimated emissions between historical extremes | 82.8% lower |

Renewables include wind, solar, hydro and biomass. The average share weights every half-hour equally.

## Solution Obtained

The analysis identified a strong negative relationship between renewable electricity share and grid carbon intensity (Pearson r = −0.772), using 292 matched observations. Wind was the largest renewable contributor, averaging 47.45% of the reported electricity mix.

To explore a practical scheduling solution, the estimated emissions associated with consuming 1 kWh of electricity during the lowest- and highest-carbon half-hourly intervals were compared. Both scenarios use the same amount of electricity.

## Scheduling Results

| Historical operating interval | Time (UTC) | Estimated emissions for 1 kWh |
| --- | --- | ---: |
| Highest-carbon interval | 12 Dec, 04:30–05:00 | 0.215 kg CO₂ |
| Lowest-carbon interval | 18 Dec, 23:00–23:30 | 0.037 kg CO₂ |
| Difference | Same electricity consumption | 0.178 kg CO₂ (82.8% lower) |

This comparison uses historical estimated actual carbon intensity. A future operating schedule could not be evaluated because forecast data was unavailable.

## Conclusion

The analysis of 336 half-hourly electricity generation records identified an average renewable electricity share of 56.23%, with wind making the largest contribution. Across the 292 records with available carbon intensity values, a strong negative correlation (r = −0.772) showed that higher renewable electricity shares generally coincided with lower grid carbon intensity.

For example, consuming 1 kWh during the lowest-carbon interval would have been associated with estimated emissions of 0.037 kg CO₂, compared with 0.215 kg CO₂ during the highest-carbon interval. This represents an 82.8% lower emissions estimate for the same electricity consumption.

These findings demonstrate how businesses could use carbon intensity data to identify opportunities for lower-carbon electricity consumption and support informed sustainability decisions. The 82.8% figure is a comparison of historical extremes with available intensity data. Forecast-based scheduling and actual emissions savings were not established in this run because forecast data was unavailable.

## Technologies Used

Python, Pandas, Matplotlib, Jupyter Notebook, REST APIs, JSON, time-series analysis, statistical analysis, data visualisation and rolling-window optimisation.

## Data Attribution

NESO Carbon Intensity API — https://carbonintensity.org.uk/
API reference — https://carbon-intensity.github.io/api-definitions/
Source data licensed under CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/

