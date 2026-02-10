# Weather Impact on Public Transit Ridership  
### New York, New Jersey, and Pennsylvania (2012–2025)

## Overview

This project analyzes the relationship between weather conditions and public transit ridership across New York, New Jersey, and Pennsylvania from January 2012 through November 2025. By integrating U.S. Department of Transportation (DOT) transit data with NOAA weather records, the analysis explores seasonal patterns, weather sensitivity, and data quality considerations across multiple states.

The goal of this project is to demonstrate end-to-end data analysis skills, including data acquisition, cleaning, validation, exploratory analysis, and insight communication.

---

## Problem Statement

Public transit usage is influenced by a variety of factors, including seasonality and weather conditions. Understanding how ridership changes across colder and warmer periods can help agencies plan resources, anticipate demand shifts, and identify vulnerabilities in transit systems.

This project investigates how weather patterns—particularly seasonal temperature changes—relate to transit ridership trends across three neighboring states with different transit infrastructures.

---

## Research Question

**How do weather patterns and seasonal temperature changes relate to public transit ridership across New York, New Jersey, and Pennsylvania?**

---

## Data Sources

### 1. Transit Ridership Data (DOT)
- **Source:** U.S. Department of Transportation Transit Database  
- **Scope:** Monthly ridership by agency and mode of transportation  
- **Time Range:** 2012–2025 (December 2025 not yet available)  
- **Key Variables:**
  - Agency and NTD ID  
  - State  
  - Mode / Type of Service  
  - Monthly traffic volume  

### 2. Weather Data (NOAA)
- **Source:** NOAA Climate Data Online (GHCND)  
- **Access Method:** API  
- **Scope:** Weather station observations aggregated to monthly state-level metrics  
- **Key Variables:**
  - Average minimum temperature  
  - Precipitation  
  - Snowfall  
  - Wind speed  

Both datasets contain well over 500 observations and were gathered using **different data acquisition methods** (manual/programmatic download and API access).

---

## Data Preparation & Cleaning

Key data preparation steps included:

- Reshaping transit data from wide (monthly columns) to long format for time-series analysis  
- Standardizing date formats and extracting year/month fields  
- Aggregating weather station data to state-level monthly values  
- Merging transit and weather datasets on state, year, and month  
- Identifying and addressing data quality issues, including:
  - Missing values  
  - Structural tidiness violations  
  - Anomalous negative traffic volume values (notably in New Jersey)  
- Removing unnecessary variables and saving both raw and cleaned datasets locally  

All cleaning decisions are documented and validated using both visual and programmatic checks.

---

## Exploratory Analysis

The analysis focuses on identifying seasonal and weather-related patterns in transit ridership:

- Comparison of ridership trends across states  
- Examination of seasonal fluctuations in colder vs. warmer months  
- Weighted analysis to account for differences in overall traffic volume  
- Cross-state comparison to identify shared patterns and notable deviations  

Visualizations are used to support each analytical step and to clearly link findings back to the research question.

---

## Key Findings

- Transit ridership follows a strong seasonal pattern across all three states, with higher usage during warmer months and declines during colder periods.  
- When weighted by traffic volume, colder periods account for a disproportionately large share of ridership decline, indicating that weather impacts are most significant during high-demand periods.  
- New York exhibits the largest seasonal ridership swings, reflecting higher overall usage and greater sensitivity to seasonal changes.  
- Pennsylvania shows comparatively more stable ridership trends, while New Jersey displays irregularities, including negative traffic values, suggesting data quality or reporting issues.  
- Despite similar regional climates, differences in magnitude across states highlight the role of transit dependence and infrastructure scale.

---

## Limitations

- Weather data is aggregated at a monthly level, limiting analysis of short-term or event-specific impacts such as individual storms.  
- Transit ridership data is self-reported by agencies and may contain inconsistencies, as evidenced by anomalous negative values.  
- Missing values were assumed to represent zero recorded ridership, which may understate actual usage if data was unreported rather than absent.  
- The analysis is limited to three states in the same geographic region, which may reduce generalizability to other regions.

---

## Next Steps

- Incorporate daily or event-level weather data to better capture the impact of extreme conditions.  
- Expand the analysis to additional states or regions for broader comparison.  
- Apply statistical modeling (e.g., regression analysis) to quantify the relationship between weather variables and ridership.  
- Further investigate agency-level reporting practices to address anomalous traffic values.

---

## Project Structure

├── project_notebook.ipynb
├── data/
│ ├── raw_transit_data.csv
│ ├── raw_weather_data.csv
│ └── cleaned_transit_weather.csv
├── README.md

---

## Tools & Technologies

- Python  
- pandas, numpy  
- matplotlib / seaborn  
- Jupyter Notebook  
- NOAA Climate Data Online API  

---

## Why This Project Matters

This project demonstrates:

- Real-world data wrangling with imperfect, multi-source datasets  
- Thoughtful handling of data quality and tidiness issues  
- Clear analytical reasoning and assumption documentation  
- The ability to communicate insights using visualizations and narrative  

It reflects the type of exploratory analysis commonly performed in data analyst roles when working with public-sector or operational datasets.