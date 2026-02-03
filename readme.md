# Aviation Accident Analysis – Phase 1

## Project Overview
This project analyzes global aviation accident and incident data to uncover
patterns related to accident frequency, aircraft involvement, damage severity,
fatalities, and temporal trends.

The objective is to support data-driven safety insights by answering key
business questions around operational risk and accident severity.

---

## Business Problems Addressed
1. Which operators are associated with higher accident frequency?
2. What aircraft types are most involved in incidents?
3. Do certain damage levels correlate with fatalities?
4. Are there geographic accident hotspots?

---

## Dataset Description
The dataset contains aviation accident records with the following key fields:

- `acc.date` – Date of the accident
- `operator` – Airline or operator involved
- `type` – Aircraft type/model
- `reg` – Aircraft registration
- `dmg` – Damage severity category
- `fat` – Number of fatalities
- `location` – Accident location description

---

## Data Preparation
The dataset underwent several cleaning and preparation steps:
- Removal of non-informative index columns
- Conversion of date and numeric fields into appropriate formats
- Handling of missing values
- Standardization of categorical values
- Removal of duplicate records
- Validation of fatality values

---

## Analysis & Visualizations
The notebook includes:
- Operator-level accident frequency analysis
- Aircraft-type involvement analysis
- Damage severity vs fatality analysis
- Exploratory geographic hotspot identification

---

## Key Insights (Summary)
- Accident frequency is dominated by private and unknown operators.
- Certain aircraft types appear frequently due to high operational exposure.
- Write-off accidents are strongly associated with fatalities.
- Most incidents are non-fatal, but a small number of events account for most deaths.
- Accident frequency varies over time with noticeable trend shifts.

## Tableue Link
https://public.tableau.com/authoring/FlightDataDashboard_17701481509660/Dashboard#1

# Data-Science-project-P1
