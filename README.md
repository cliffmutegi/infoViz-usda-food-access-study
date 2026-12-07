# USDA Food Access Design Study (CIS 671 – Module 3)

**Visualization Tool for Exploring Historical Patterns in U.S. Food Access**

**Student Designer:** Cliff K. Mutegi  
**Course:** CIS 671 – Information Visualization  
**Date:** December 2026  

**Live Portfolio:** [https://cliffmutegi.github.io/infoViz-usda-food-access-study/](https://cliffmutegi.github.io/infoViz-usda-food-access-study/)

---

## Overview

This repository contains a *Design Study Lite* completed for CIS 671. The study follows the design-study methodology (precondition → core → analysis) to design, implement, and evaluate a visualization tool that helps USDA stakeholders explore historical patterns of low food access, with particular attention to **children**, **low-income populations**, and **vehicle-access barriers**.

The work uses the publicly available CORGIS Food Access dataset (derived from the USDA Economic Research Service Food Access Research Atlas, ~2010 baseline).

## Key Deliverable

- **[Module3_DesignStudy_FoodAccess_Final.pdf](Module3_DesignStudy_FoodAccess_Final.pdf)** – Complete stakeholder report covering all nine required components (Learning, Winnowing, Discover/5Ws, Design, Implement, Deploy, Iterate, Reflect Pt. 1 & Pt. 2).

## Visualizations

All figures used in the report are available in the [`figures/`](figures/) directory:

| Figure | Description | Supports |
|-------|-------------|---------| 
| [prototype_sketch.jpg](figures/prototype_sketch.jpg) | Low-fidelity dashboard sketch | Design phase |
| [fig1_top_states_low_access.png](figures/fig1_top_states_low_access.png) | Top 15 states by % population with low food access (1-mile) | Task A |
| [fig2_vehicle_vs_access.png](figures/fig2_vehicle_vs_access.png) | County scatter: vehicle barriers vs. low-access rate (color = low-income share) | Task B |
| [fig3_subgroup_comparison.png](figures/fig3_subgroup_comparison.png) | Subgroup rates (All / Children / Low-Income) in high-need Southern states | Task A |
| [fig4_distributions.png](figures/fig4_distributions.png) | County-level rate distributions (1-mile vs. 10-mile) | Context |
| [fig5_top_child_counties.png](figures/fig5_top_child_counties.png) | Highest child low-access rates among counties >50k population | Task A |

## Target Problem

> Where and for whom is low food access most severe when measured against vehicle barriers, and what state- and county-level patterns can guide targeted interventions (mobile markets, store-incentive programs, last-mile delivery support)?

Focus: children and low-income populations under both urban-proximate (½- / 1-mile) and rural (10- / 20-mile) distance thresholds.

## Tasks (5Ws Characterization)

**Task A – Identify High-Burden Geographies & Subgroups**  
Explore which states and counties concentrate low food access among children and low-income residents so resources can be prioritized.

**Task B – Characterize the Role of Vehicle Barriers**  
Explore & confirm whether lack of vehicle access co-occurs with high spatial low-access rates, informing mobility vs. store-siting policy mixes.

## Key Findings (from Deploy phase)

- Highest 1-mile low-access rates concentrate in the South, Appalachia, and parts of New England.
- Clear positive association between vehicle non-ownership and low-access rates; high-need counties cluster in the upper-right of the bivariate view.
- Policies focused only on store siting miss the mobility dimension; mobility-only programs under-serve the most isolated rural counties.
- Child-focused nutrition programs should target populous counties that simultaneously show elevated child low-access rates (maximizing absolute impact).

## Data

- Source: [CORGIS Food Access](https://corgis-edu.github.io/corgis/csv/food_access/) (USDA ERS Food Access Research Atlas)
- Level: County (n ≈ 3,142)
- Key attributes used: Population, Low Access Numbers (People / Children / Low Income / Seniors) at multiple distance thresholds, Vehicle Access counts, Housing Units.

## Repository Structure

```
├── Module3_DesignStudy_FoodAccess_Final.pdf   # Full stakeholder report
├── README.md
├── figures/                                   # All visualization assets
├── data/                                      # (optional) processed data notes
└── index.html                                 # GitHub Pages landing page
```

## License & Attribution

Academic submission for CIS 671. Data remain under the original USDA / CORGIS terms of use. Visualizations and report text © 2026 Cliff K. Mutegi.

---

*This design study was produced as part of the Information Visualization curriculum. Feedback and collaboration welcome via GitHub Issues.*
