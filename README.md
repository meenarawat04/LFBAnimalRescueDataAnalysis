# London Fire Brigade Animal Rescue Analysis (2009 – 2026)

An exploratory analysis of every animal rescue incident attended by the London Fire Brigade (LFB) since January 2009: which animals are rescued, how demand has changed over time, where incidents happen, and what they cost.

**Headline finding:** animal rescue incidents have grown 2.5x since 2009, but total notional cost has grown 4.1x, because the hourly cost of a fire engine has risen alongside the number of call-outs.

---
![Dashboard Overview](images/dashboard_overview.png)
---
## Contents

- [Questions explored](#questions-explored)
- [Dataset](#dataset)
- [Key findings](#key-findings)
- [Data cleaning](#data-cleaning)
- [Repository structure](#repository-structure)
- [Limitations](#limitations)
- [Data source and licence](#data-source-and-licence)

---

## Questions explored

1. **Which animals are rescued?** Breakdown of incidents by animal type.
2. **How many incidents per year?** Trend from 2009 to 2026.
3. **Which boroughs have the most incidents, and what do they cost?** Incident counts, total cost and average cost per incident by borough.
4. **How do cost and incident growth compare?** Year-on-year change in incidents, hourly national cost and total cost.

## Dataset

| | |
|---|---|
| **Records** | 14,361 animal rescue incidents |
| **Period** | January 2009 – 30 September 2026 |
| **Fields used** | `IncidentNumber`, `CalYear`, `AnimalGroupParent`, `Borough`, `IncidentNotionalCost(£)`, `HourlyNotionalCost(£)`|

## Key findings

### 1. Which animals are rescued

| Animal | Incidents | Share |
|---|---|---|
| Cat | 7,632 | 53% |
| Bird | 2,790 | 19% |
| Dog | 1,851 | 13% |
| Fox | 883 | 6% |

- Cats, birds, dogs and foxes make up about **91%** of all incidents.
- The remaining 24 categories are small (for example deer 250, horses 238, squirrels 116, snakes 22).

  ![Animal Rescued](images/AnimalRescueByLFB.png)

### 2. Incidents per year

- **2009–2019:** flat at roughly 540–620 incidents a year.
- **From 2020:** sharp growth, to 758 in 2020, 1,029 in 2022 and **1,414 in 2025**.
- 2026 shows 1,289 incidents but only covers January to September, so it is not comparable with full years.

  ![Incidents Per Year](images/TotalNoOfAnimalRescuedPerYear.png)

### 3. Boroughs

| Borough | Incidents | Notes |
|---|---|---|
| Enfield | 641 | Highest incidents and highest total cost (£279,708) |
| Southwark | 596 | |
| Croydon | 590 | |
| Barnet | 585 | |
| Tower Hamlets | 569 | Third-highest total cost (£249,006) |

- Total notional cost across all incidents is **£5.93m**
![Incidents Per Year](images/Top10BoroughByAnimalRescuedAndTotalCost.png)

### 4. Cost vs incident growth

**2009 to 2025 (last full year)**

| Measure | 2009 | 2025 | Increase |
|---|---|---|---|
| Incidents | 568 | 1,414 | +149% (2.5x) |
| Total notional cost | £176k | £730k | +315% (4.1x) |
![Cost vs Incident growth](images/IncidentsNationalCostChange.png)

## Data cleaning

The raw data needed a few fixes before counting:

- **Animal names:** `cat` (56 rows) merged into `Cat`.
- **Borough names:** the same borough appeared in both upper and mixed case (for example `ENFIELD` and `Enfield`), which split its counts. These were standardised.
- **Missing boroughs:** 16 incidents have no borough and are shown as "Not recorded".
- **Missing costs:** 106 incidents have no cost. They add £0 to totals.

## Repository structure

```
.
├── README.md
├── images
    └── dashboard_overview.png
├── docs
    └── LFB_Animal_Rescue_Analysis_2009-2026.xlsx              # analysis workbook
        ├── 1 Animal Rescue incidents data           # original data
        ├── 2 Cleaned Data                           # cleaned dataset that all formulas read from
        ├── 3 Animals                                # animal type table
        ├── 2 Per Year                               # incidents and cost per year
        ├── 3 Borough                                # incidents, total cost by borough 

```
## Limitations

- **2026 is a partial year** (to 30 September). Its incident count and total cost should not be compared with full years. Hourly cost and cost per incident are still comparable.
- **Notional cost is an estimate,** not actual spend, and the hourly rate is revised over time, which affects trends.
- **Counts reflect incidents attended,** not animals. One incident can involve more than one animal, and the data does not show why incidents rose from 2020.
- Borough counts depend on the borough recorded at the time of the call.

## Data source and licence

The data is published by the London Fire Brigade on the [London Datastore](https://data.london.gov.uk/). Check the dataset page there for the current licence and terms before reusing or redistributing the data.

The analysis in this repository is provided for exploration and learning.
