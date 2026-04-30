#  NoBroker Funnel Analysis

> Why do high-intent rental users drop off before converting on NoBroker — and where is the single highest-leverage fix?

![Python](https://img.shields.io/badge/Python-3.10-blue) ![MySQL](https://img.shields.io/badge/MySQL-8.0-orange) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

##  The Numbers

| Metric | Value |
|--------|-------|
| Users analysed | 50,000 |
| Paid conversions | 1,033 |
| End to end conversion | 2.07% |
| Signup wall abandonments | 11,000 |
| Potential monthly revenue recovery | ₹1,58,175 to ₹7,88,766 |

---

##  Repository Contents

| File | Description |
|------|-------------|
| `nobroker_data_analysis.ipynb` | Full analysis notebook — cleaning, SQL queries, visualisations, insights |
| `generate_data.py` | Simulation script — run this to reproduce the full dataset locally |
| `users.csv` | 50,000 simulated users with device, channel, city and acquisition data |
| `events.zip` | Compressed raw event data — 468,959 events across Jan to Mar 2026. Unzip before running notebook |

---

##  What This Analysis Covers

- Funnel drop identification across 50,000 users
- Branching path analysis — Path A mid browse wall vs Path B intent driven wall
- Trust erosion curve mapping across all funnel stages
- Five prioritised recommendations with effort and impact ratings
- A/B testing frameworks for each recommendation
- Success metrics and north star target

---

##  Tools Used

- **Python** — data simulation and cleaning
- **MySQL** — funnel analysis and SQL queries
- **Matplotlib and Seaborn** — visualisations
- **Jupyter Notebook** — analysis environment

---

##  Full Case Study

The complete write up including methodology, root cause analysis, recommendations, A/B testing frameworks, prioritised roadmap, mockups, and success metrics is documented here.

 [Read the Full Case Study](https://www.notion.so/NoBroker-Funnel-Analysis-340996855be480c79c5dfc041db398e0?source=copy_link)

---

## Reproducing the Dataset

The events.zip file contains the full simulated dataset. To regenerate it from scratch run the simulation script.

To run locally clone the repo, install pandas and numpy, then run generate_data.py. The script will output fresh users.csv and events.csv files based on the documented assumptions.

---

*Analysis scoped to Bangalore, NoBroker's home market. Data is simulated and modelled on real platform behaviour, industry benchmarks, and firsthand product observation. All assumptions are documented in the methodology section of the case study.*
