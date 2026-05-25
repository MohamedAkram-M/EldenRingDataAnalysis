<div align="center">

```
███████╗██╗      ██████╗  ███████╗███╗   ██╗    ██████╗ ██╗ ███╗   ██╗ ██████╗ 
██╔════╝██║     ██╔══██╗ ██╔════╝████╗  ██║    ██╔══██╗ ██║ ████╗  ██║██╔════╝ 
█████╗  ██║     ██║  ██║ █████╗  ██╔██╗ ██║    ██████╔╝ ██║ ██╔██╗ ██║██║  ███╗
██╔══╝  ██║     ██║  ██║ ██╔══╝  ██║╚██╗██║    ██╔══██╗ ██║ ██║╚██╗██║██║   ██║
███████╗███████╗╚██████╔╝ ███████╗██║ ╚████║    ██║  ██║██║ ██║ ╚████║╚██████╔╝
╚══════╝╚══════╝ ╚═════╝  ╚══════╝╚═╝  ╚═══╝    ╚═╝  ╚═╝╚═╝ ╚═╝  ╚═══╝ ╚═════╝ 
```

# ⚔️ Elden Ring — Data Analysis Project

### *A data-driven answer to gaming's greatest debate*

---

[![Python](https://img.shields.io/badge/Python-3.13-gold?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![SQL Server](https://img.shields.io/badge/SQL_Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Status](https://img.shields.io/badge/Status-In_Progress-orange?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)]()

</div>

---

## 🗡️ The Central Question

> **Does Elden Ring need an easy mode — or do players just need to git gud?**

This is one of the most debated questions in modern gaming. Game journalists, developers, and players have argued both sides for years — but always based on intuition and personal experience.

**This project answers it with data.**

By analyzing weapon scaling, boss health pools, rune economy, and world difficulty distribution, this project builds the analytical case that a game design team at FromSoftware or Bandai Namco would actually use to make that decision.

---

## 🎯 Analytical Angles

This project is structured around **three analytical angles**, each contributing a different piece of the answer:

### ⚔️ Angle 1 — Build Fairness
> *Is there a viable weapon scaling path that keeps players competitive with boss HP as the game progresses?*

A player who invests correctly in stats should see their damage output keep pace with boss health. If certain weapon categories are systematically underpowered, the game punishes build diversity — not player skill.

### 🗺️ Angle 2 — World Design & Difficulty Gradient
> *Is difficulty distributed in a way that naturally guides players, or are there punishing spikes with no warning?*

Elden Ring's open world is its greatest freedom and potentially its greatest design flaw. A player who wanders into Caelid at level 20 isn't bad — they were sent to a level 60 area with no signposting. This angle maps difficulty across regions to visualize where those spikes are.

### 💰 Angle 3 — Rune Economy
> *Are boss rune drops sufficient for players to level up adequately before the next difficulty spike?*

If the rune economy forces grinding between major bosses, the game's difficulty is not a design choice — it's a progression bottleneck.

---

## 🛠️ Tech Stack

| Layer | Tool | Purpose |
|:---:|:---:|:---|
| 🐍 | **Python + pandas** | Data cleaning, feature engineering, EDA |
| 🗄️ | **SQL Server** | Analytical queries, aggregations, cross-table analysis |
| 📊 | **Power BI** | Interactive dashboard, storytelling layer |
| 📓 | **Jupyter Notebooks** | Exploratory analysis, documented thinking |

---

## 📁 Project Structure

```
EldenRingDataAnalysis/
│
├── 📂 elden-ring-data/              ← Raw CSVs — never modified
│   ├── weapons.csv
│   ├── bosses.csv
│   ├── armors.csv
│   ├── incantations.csv
│   ├── sorceries.csv
│   └── ...
│
├── 📂 data/
│   └── clean/                       ← Cleaned outputs from Python
│       ├── bosses_clean.csv
│       ├── weapons_clean.csv
│       └── ...
│
├── 📂 notebooks/
│   ├── 01_exploration.ipynb         ← Initial data inspection
│   ├── 02_cleaning.ipynb            ← Full cleaning pipeline
│   └── 03_eda.ipynb                 ← Exploratory analysis & insights
│
├── 📂 sql/
│   └── queries.sql                  ← All analytical SQL queries
│
├── 📂 powerbi/
│   └── elden_ring.pbix              ← Final dashboard
│
└── 📄 README.md
```

---

## 🧹 Data Cleaning — Key Decisions

The dataset was sourced from [Kaggle — Elden Ring Ultimate Dataset](https://www.kaggle.com/datasets/robikscube/elden-ring-ultimate-dataset), scraped from community wikis. It came with significant quality issues that required deliberate cleaning decisions.

### Bosses CSV — Problems Found

| Problem | Example | Decision |
|:---|:---|:---|
| `???` values in `healthPoints` | 30 out of 106 rows | Manually verified from Elden Ring wiki |
| Garbage text in HP column | `"6000 Runes, Meat Peddler's Bell Bearing"` | Regex extraction + flag unparseable |
| `≈` prefix on approximate values | `≈26,651` | Strip prefix, treat as best estimate |
| Comma-formatted numbers | `"25,376"` | Strip commas, cast to integer |
| Multi-phase boss duplicates | Hoarah Loux / Godfrey | Merged into single record, summed HP |
| Inconsistent location formatting | `"Ringleader's Evergoal, Liurnia of the Lakes"` | Split on `,`, keep location only |
| Rykard HP recorded as `1,000,000` | Wiki error | Corrected to `38,000` from source |

### Assumptions Documented

> ⚠️ **Scaling Multiplier Approximation:**
> Weapon scaling ranks (E/D/C/B/A/S) were mapped to approximate multipliers for numerical analysis. These are community-verified estimates, not exact in-engine values, as actual AR bonus varies per weapon. This is acknowledged as an approximation throughout the analysis.

| Rank | Approx. Multiplier |
|:---:|:---:|
| E | 0.10 |
| D | 0.25 |
| C | 0.50 |
| B | 0.75 |
| A | 1.00 |
| S | 1.25 |

---

## 📊 Dashboard Overview

The Power BI dashboard tells the story across **3 report pages:**

```
┌─────────────────────────────────────────────────────────┐
│  PAGE 1 — Build Fairness                                │
│  Weapon damage × scaling vs Boss HP by category        │
│  → Can a well-built character keep up?                  │
├─────────────────────────────────────────────────────────┤
│  PAGE 2 — World Difficulty Gradient                     │
│  Boss HP and damage distribution by region              │
│  → Where are the difficulty spikes?                     │
├─────────────────────────────────────────────────────────┤
│  PAGE 3 — Rune Economy                                  │
│  Boss rune drops vs level-up cost curve                 │
│  → Does the game force grinding?                        │
└─────────────────────────────────────────────────────────┘
```

---

## 🚧 Project Status

- [x] Dataset sourced and loaded
- [x] Bosses CSV — cleaned and validated
- [ ] Weapons CSV — scaling normalization in progress
- [ ] Armors CSV — damage negation parsing
- [ ] Incantations & Sorceries — cost/damage analysis
- [ ] SQL Server schema designed and loaded
- [ ] Analytical queries written
- [ ] Power BI dashboard built
- [ ] README finalized

---

## 💡 Key Insights *(Updated as analysis progresses)*

> *This section will be filled as findings emerge from the data.*

---

## 👤 About

**Mohamed Akram**
Data Analyst | Cairo University — Computers & AI (IS Dept.)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/mohamed-akram-71a3b831b/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ma6858349@gmail.com)

---

<div align="center">

*"The only maiden that never tarnished was the one who never played."*

**⚔️ May the data guide thee ⚔️**

</div>
