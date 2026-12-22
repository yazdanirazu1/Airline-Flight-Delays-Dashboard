<div align="center">

# US Flight Delays 2015

### An interactive Power BI dashboard on flight volume, delays and cancellations

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0B5394)
![Data](https://img.shields.io/badge/Data-US%20Flights%202015-2E7D32)

</div>

![Overview page](UF1.png)

---

## Contents

- [Project overview](#project-overview)
- [Headline figures](#headline-figures)
- [Business questions and answers](#business-questions-and-answers)
- [Dashboard pages](#dashboard-pages)
- [Method](#method)
- [Data source](#data-source)
- [Author](#author)

---

## Project overview

This four-page report examines how US flights performed in 2015. It shows when delays happen, which airlines are most reliable, which busy airports have the most delays, and why flights are delayed or cancelled.

## Headline figures

| Total flights | On-time departures | Delayed departures | Average delay* | Cancellation rate |
|:---:|:---:|:---:|:---:|:---:|
| **5,819,079** | **62.9%** | **37.1%** | **32.7 min** | **1.5%** |

\* Average across delayed departures only.

## Business questions and answers

### 1. How does the overall flight volume vary by month? By day of week?

**July** has the most flights (520,718) and **February** the fewest (429,191). **Saturday** has the fewest flights of any weekday.

### 2. What percentage of flights experienced a departure delay in 2015? Among those flights, what was the average delay time, in minutes?

**37.1%** of departed flights left late, by **32.7 minutes** on average.

### 3. How does the % of delayed flights vary throughout the year? What about flights leaving from Boston (BOS)?

| Departure delay rate | All airports | Boston (BOS) |
|---|:---:|:---:|
| Full year | 37.1% | 36.7% |
| Highest month | June (43.5%) | February (56.2%) |
| Lowest month | September (28.6%) | November (29.0%) |

### 4. How many flights were cancelled in 2015? What % of cancellations were due to weather? What % were due to the Airline/Carrier?

About **90,000** flights were cancelled. **Weather** caused **54.35%** of cancellations and the **airline/carrier** caused **28.11%**.

### 5. Which airlines seem to be most and least reliable, in terms of on-time departure?

| Most reliable | Delayed departures | Least reliable | Delayed departures |
|---|:---:|---|:---:|
| Alaska Airlines | 25.3% | United Air Lines | 50.3% |
| Hawaiian Airlines | 26.5% | Southwest Airlines | 45.5% |
| SkyWest Airlines | 29.6% | Spirit Air Lines | 45.1% |

## Dashboard pages

### Overview

Key figures and trends by month, weekday and hour, with filters for month, airline and origin airport. The screenshot is at the top of this page.

### Airline performance

Departure delay and cancellation rates by airline. **American Eagle** has the highest cancellation rate (5.1%).

![Airline performance page](UF2.png)

### Airports

Flight volume on a map and arrival delay rates at busy airports. **LaGuardia** has the highest rate among them (23.4%).

![Airports page](UF3.png)

### Delay causes and cancellations

**Late aircraft** (39.84%) and **airline** issues (32.2%) account for most arrival delay minutes. Cancellations peak in **February**.

![Delay causes and cancellations page](UF4.png)

## Method

**Tools:** Power BI Desktop, DAX and Parquet (converted from the original CSV files).

**Delay definitions**

| Pages | A flight counts as delayed when it |
|---|---|
| Overview, Airline performance | departed more than 0 minutes late |
| Airports, Delay causes | arrived 15 or more minutes late |

<details>
<summary><b>Key DAX measures</b></summary>

```
Departure Delay % =
DIVIDE(
    CALCULATE(COUNTROWS(flights), flights[DEPARTURE_DELAY] > 0),
    CALCULATE(COUNTROWS(flights), NOT ISBLANK(flights[DEPARTURE_DELAY]))
)

Avg Departure Delay =
CALCULATE(AVERAGE(flights[DEPARTURE_DELAY]), flights[DEPARTURE_DELAY] > 0)

On-Time Departure % = 1 - [Departure Delay %]
```

</details>

## Data source

I took the data from the [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground). It covers US flights in 2015.

## Author

**Mohammad Asrafuzzaman Yazdani Razu**
M.A. International Management & Information Systems, South Westphalia University of Applied Sciences
