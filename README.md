# Renewable Energy and Grid Carbon Intensity Analysis Using Python | Great Britain

## Business Problem

The carbon intensity of electricity changes throughout the day as the generation mix varies. Businesses with flexible electricity demand can use grid carbon intensity forecasts to identify lower-emission operating periods while maintaining the same electricity consumption.

## Research Questions

- How is renewable electricity share associated with grid carbon intensity?
- Which renewable energy source contributes the most to the reported electricity mix?
- When is electricity consumption associated with the lowest carbon intensity?
- Can optimising electricity consumption schedules reduce forecast CO₂ emissions?

## Data Source and Scope

The analysis uses public data from the National Energy System Operator (NESO) Carbon Intensity API. The historical dataset covers 26 September to 2 October 2026 inclusive, comprising 336 matched half-hourly observations across Great Britain. The scheduling analysis uses a separate 24-hour forecast retrieved on 3 October 2026 at 07:58 UTC.

## Methodology

- Extracted electricity generation mix and grid carbon intensity data using the NESO REST API.
- Processed JSON responses and structured the dataset using Python and Pandas.
- Performed data cleaning, timestamp alignment, data validation and time-series analysis.
- Calculated renewable electricity shares, descriptive statistics and Pearson correlation.
- Developed visualisations using Matplotlib to identify generation trends and the relationship between renewable share and carbon intensity.
- Applied rolling-window analysis to evaluate 44 possible two-hour operating schedules.

## Key Findings

| Performance indicator | Result |
| --- | ---: |
| Matched half-hourly observations | 336 |
| Average renewable electricity share | 51.98% |
| Average wind contribution | 35.73% |
| Average solar contribution | 6.37% |
| Peak renewable contribution | 73.6% |
| Minimum estimated actual carbon intensity | 47 g CO₂/kWh |
| Maximum estimated actual carbon intensity | 235 g CO₂/kWh |
| Pearson correlation | −0.923 |
| Potential forecast emissions reduction | 26.3% |

Renewables include wind, solar, hydro and biomass. The average share weights every half-hour equally.

## Solution Obtained

The analysis identified a strong negative relationship between renewable electricity share and grid carbon intensity (Pearson r = −0.923). Wind was the largest renewable contributor, averaging 35.73% of the reported electricity mix.

To explore a practical scheduling solution, 44 possible operating windows were evaluated for a constant 7 kW electrical load running continuously for two hours. Each operating schedule consumes the same 14 kWh.

## Scheduling Results

| Operating schedule | Time (UTC) | Forecast emissions |
| --- | --- | ---: |
| Earliest available start | 3 Oct, 08:00–10:00 | 2.184 kg CO₂ |
| Best same-day schedule | 3 Oct, 11:30–13:30 | 1.708 kg CO₂ |
| Lowest-carbon schedule | 4 Oct, 05:30–07:30 | 1.610 kg CO₂ |

## Conclusion

The analysis of 336 half-hourly electricity records identified a strong negative correlation between renewable electricity share and grid carbon intensity (r = −0.923). Renewable sources accounted for an average of 51.98% of the reported electricity mix, with wind making the largest renewable contribution. By evaluating 44 operating windows for a 7 kW electrical load, the scheduling model identified an opportunity to reduce forecast CO₂ emissions by 26.3%, from 2.184 kg to 1.610 kg, while maintaining the same electricity consumption of 14 kWh.

These findings demonstrate how data-driven energy scheduling can support lower-carbon electricity consumption and informed sustainability decisions. The potential emissions reduction is based on a dated forecast scenario and would require updated forecasts and operational validation before real-world implementation.

## Technologies Used

Python, Pandas, Matplotlib, Jupyter Notebook, REST APIs, JSON, time-series analysis, statistical analysis, data visualisation and rolling-window optimisation.

## Data Attribution

NESO Carbon Intensity API — https://carbonintensity.org.uk/
API reference — https://carbon-intensity.github.io/api-definitions/
Source data licensed under CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/

