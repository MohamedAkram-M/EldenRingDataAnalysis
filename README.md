# Elden Ring Data Analysis Project

A comprehensive data analysis project exploring the balance, difficulty design, and economy of Elden Ring using the Ultimate Dataset.

**Research Question:** Is Elden Ring fairly balanced, or is it unfairly punishing?

---

## 📊 Project Overview

This project analyzes Elden Ring's game design through three interconnected analytical angles to understand whether the game's difficulty is fair and whether players have the resources to progress meaningfully.

### Three Core Analytical Angles

#### 1. 🗡️ Build Fairness
**Weapon Scaling vs Boss HP/Damage Reduction**
- How do different weapon types scale with player stats (Strength, Dexterity, Intelligence, Faith)?
- Do all scaling types (Physical, Fire, Lightning, Holy, etc.) provide competitive damage output?
- Are boss defenses (poise, resistances) equitable across difficulty regions?
- Can players realistically progress with diverse build types, or are certain weapons/spells mandatory?

**Key Questions:**
- What's the average DPS output across different scaling types at various player levels?
- Which weapon categories are most versatile?
- Are boss defenses balanced relative to available player damage output?

#### 2. 🗺️ World Design & Difficulty Gradient
**Is Progression Logical?**
- How does difficulty evolve across regions?
- Do boss HP, damage, and move complexity increase proportionally as you progress?
- Are mid-game bosses a fair step up from early game?
- Do late-game bosses feel punishing or just appropriately challenging?

**Key Questions:**
- What's the difficulty curve from Limgrave to the Mountaintops?
- Does boss HP scale proportionally with player leveling curves?
- Are there difficulty "cliffs" that feel unfair?

#### 3. 💰 Rune Economy
**Are Drops Enough to Keep Pace?**
- How many runes do players earn vs how many they need to level up?
- Do rune rewards scale appropriately with enemy/boss difficulty?
- Is the leveling cost curve sustainable for progression?
- Are there points where the grind feels excessive?

**Key Questions:**
- What's the average rune cost per level at different player ranges?
- Do enemy rune drops keep pace with leveling requirements?
- Are high-level runes (for reaching 150+) realistically farmable?
- What's the optimal leveling path from a resource efficiency standpoint?

---

## 📁 Dataset Structure

The project includes the following CSV files from the Elden Ring Ultimate Dataset:

| File | Description |
|------|-------------|
| `bosses.csv` | Boss stats (HP, damage, resistances, attack patterns) |
| `weapons.csv` | Weapon specs (scaling, damage type, reach, speed) |
| `armors.csv` | Armor stats (defense, resistances, poise) |
| `shields.csv` | Shield specifications and properties |
| `sorceries.csv` | Magic spells and their scaling/costs |
| `incantations.csv` | Faith spells and their scaling/costs |
| `ashes.csv` | Ash of War specifications |
| `spirits.csv` | Summoned spirit stats and scaling |
| `talismans.csv` | Talisman effects and bonuses |
| `items.csv` | Consumables, crafting materials, and misc items |
| `ammos.csv` | Arrows, bolts, and ranged ammunition |
| `creatures.csv` | Enemy/NPC stats and classifications |
| `npcs.csv` | NPC data and questlines |
| `locations.csv` | Map locations and regional data |
| `classes.csv` | Starting class stats and equipment |

---

## 🎯 Key Research Questions

### Build Fairness Analysis
- [ ] Which weapon scaling type provides the best DPS ceiling?
- [ ] How viable are non-standard builds (pure Intelligence, pure Faith, etc.)?
- [ ] Do boss resistances bias toward specific damage types?
- [ ] What's the AR (Attack Rating) distribution across weapon types?

### World Design Analysis
- [ ] How do boss stats correlate with player level recommendations?
- [ ] Is there a consistent difficulty gradient across regions?
- [ ] Which bosses are statistical outliers (too easy/hard)?
- [ ] How does poise scaling affect fight difficulty across the game?

### Rune Economy Analysis
- [ ] What's the optimal leveling path to reach key stat thresholds?
- [ ] Do late-game areas provide proportional rune rewards?
- [ ] What's the theoretical minimum playtime to reach max level?
- [ ] Are there rune drop cliffs where progression becomes tedious?

---

## 🔧 Getting Started

### Prerequisites
- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- scipy

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd EldenRingDataAnalysis

# Create virtual environment (optional but recommended)
python -m venv venv
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

### Running Analysis

```bash
# Generate all analyses
python main.py

# Generate specific analysis
python analysis/build_fairness.py
python analysis/world_design.py
python analysis/rune_economy.py
```

---

## 📊 Project Structure

```
EldenRingDataAnalysis/
├── README.md
├── requirements.txt
├── elden-ring-data/
│   ├── ammos.csv
│   ├── armors.csv
│   ├── ashes.csv
│   ├── bosses.csv
│   ├── classes.csv
│   ├── creatures.csv
│   ├── incantations.csv
│   ├── items.csv
│   ├── locations.csv
│   ├── npcs.csv
│   ├── shields.csv
│   ├── sorceries.csv
│   ├── spirits.csv
│   ├── talismans.csv
│   └── weapons.csv
├── analysis/
│   ├── build_fairness.py
│   ├── world_design.py
│   ├── rune_economy.py
│   └── utils.py
├── notebooks/
│   ├── eda.ipynb
│   ├── build_analysis.ipynb
│   ├── difficulty_analysis.ipynb
│   └── economy_analysis.ipynb
└── output/
    ├── visualizations/
    └── reports/
```

---

## 🔍 Analytical Methodology

### Build Fairness
1. **Scaling Calculations:** Use player stats (Str, Dex, Int, Faith) to calculate expected damage
2. **DPS Comparison:** Compare sustained damage output across weapon types
3. **Boss Resistance Analysis:** Calculate effective player damage after accounting for boss defenses
4. **Viability Assessment:** Determine if diverse builds can defeat endgame content

### World Design
1. **Regional Difficulty Index:** Aggregate boss HP, damage, and complexity per region
2. **Scaling Validation:** Check if progression aligns with recommended player levels
3. **Outlier Detection:** Identify unusually difficult or easy encounters
4. **Curve Fitting:** Model difficulty progression across the campaign

### Rune Economy
1. **Cost Analysis:** Calculate cumulative rune cost from level 1 to level cap
2. **Drop Rate Analysis:** Aggregate rune rewards from enemies and bosses
3. **Efficiency Metrics:** Identify runes/hour for different farming strategies
4. **Sustainability Check:** Determine if normal play provides sufficient progression speed

---

## 📈 Expected Insights

This analysis will reveal:
- **Whether all builds are viable** or if certain stat distributions are mandatory
- **If difficulty truly progresses logically** or if there are unfair difficulty spikes
- **Whether the grind is reasonable** or if late-game progression requires excessive farming
- **Design patterns** that make Elden Ring either fair or frustrating

---

## 📚 Data Source

**Elden Ring Ultimate Dataset**
- Comprehensive game data covering all weapons, spells, bosses, and mechanics
- Includes scaling formulas, damage calculations, and boss specifications
- Community-verified and regularly updated

---

## 🎮 Scope & Limitations

- **Base Game Focus:** Analysis covers base game content (DLC may be added later)
- **PvE Only:** Focus on single-player PvE balance (PvP balance is secondary)
- **Static Analysis:** Based on game data, not active playtesting (but informed by community feedback)
- **Build Assumptions:** Analysis assumes competent player execution and standard equipment setups

---

## 🚀 Future Work

- [ ] Integrate DLC content and boss data
- [ ] Interactive dashboard for build comparison
- [ ] Multiplayer/coop balance analysis
- [ ] Patch history impact analysis (how balance changed over time)
- [ ] Community data integration (playstyle statistics)
- [ ] Real-world playtest data validation

---

## 📝 Contributing

Contributions are welcome! Areas for collaboration:
- Adding new analytical angles
- Improving data visualization
- Cross-referencing with community statistics
- Identifying edge cases and outliers

---

## 📄 License

[Specify your license here - MIT, GPL, etc.]

---

## 👨‍💻 Author

Created as a comprehensive data analysis project exploring Elden Ring's game design philosophy and balance.

---

## 🔗 Resources

- [Elden Ring Wiki](https://eldenring.wiki.fextralife.com/)
- [Build Planners & Calculators](https://mugenmonkey.com/eldenring)
- Community Discord & Reddit discussions

---

**Last Updated:** May 2026
