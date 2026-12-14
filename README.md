# Fly Early, Miss Fewer Meetings

A flight-delay playbook that tests booking rules on every 2025 U.S. flight, so companies can cut missed meetings without spending more on travel.

[![Slides](https://img.shields.io/badge/Slides-PDF-red?logo=adobeacrobatreader)](slides/flight-delay-playbook-slides.pdf) [![Notebook](https://img.shields.io/badge/Notebook-PDF-blue?logo=jupyter)](docs/flight-delay-playbook-notebook.pdf)

---

## Executive Summary

**When you fly matters more than anything else a traveler controls. Evening flights are far worse than morning ones, even on the same route with the same airline.**

| **23.5%** | **97%** | **2.2x** |
|:----------|:--------|:---------|
| Share of 2025 flights that were late, cancelled or diverted | Share of same-route, same-airline comparisons where evening was worse | Times more likely to lose the day on a May to July evening flight (21.6%) than a morning one (5.3%) |

- **Rules:** All four booking rules survived tests we wrote down before running them, each designed to kill the rule.
- **Other factors:** Region, hub size and weather move lateness far less than the hour of day does.

---

## Key Insights

### 1. Delay risk climbs all day

Early flights are late about 9 to 13% of the time. By the early evening it is about one in three, even though the airlines and network are the same all day.

![Late rate by scheduled departure hour](images/1_late_rate_by_hour.png)

*Figure 1. Share of flights that landed 15+ minutes late, by scheduled departure hour.*

### 2. The evening penalty survives matching

Comparing the same airline on the same route, evening flights are still 19.8 points more likely to be late than morning ones, against 19.2 points across all flights. The gap does not shrink.

![Evening minus morning late rate, all flights and matched flights](images/2_matched_gap.png)

*Figure 2. Evening minus morning late rate, for all flights and for the same route and airline.*

### 3. Evenings lose the day more often in every month

In May to July, 21.6% of evening flights lose the day (cancelled, diverted or 1+ hour late), against 5.3% of morning flights. Evenings are above mornings in every month.

![Share of flights that lose the day, by month](images/4_lost_day_by_month.png)

*Figure 3. Share of flights that lose the day, by month, for evening and morning flights.*

### 4. Summer evenings need the biggest buffer

A buffer of 15 to 45 minutes covers 9 in 10 early-morning arrivals, while July evenings need 135 minutes.

![Policy card: Minutes of buffer that cover 9 in 10 arrivals, by month and departure time](images/5_buffer_card.png)

*Figure 4. Policy card showing the minutes of buffer that cover 9 in 10 arrivals, by month and departure time.*

---

## Caveats

- **One year of data.** All results are 2025, so they are not a forecast of future years.
- **Assumed values.** $60 an hour, 4 hours per cancellation, the 3-hour cap and the $200 hotel are assumptions, not data.
- **Association, not causation.** Matching on route and airline removes route mix, not every possible confounder.
- **Not in the data.** Fares, missed connections, the value of a meeting, and what happens if many travelers move to mornings.

---

## Team

Team 10: Chenxi Wu, Shihan Huang, Jingyu Zhang, and Tobey Fung
