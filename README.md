# Cookie Cats Mobile Game A/B Test Analysis

## Project Overview
*Cookie Cats* is a mobile puzzle game where players encounter "gates" (forced waiting roadblocks) as they progress through levels. To keep playing without waiting, players must either wait a set amount of time or make an in-app purchase.

In this A/B test of **90,189 players**, the game developers moved the first gate from **Level 30** (`gate_30` — Control) to **Level 40** (`gate_40` — Treatment) to test how it affects player retention and overall gameplay.

---

## Business Question
**Should the game team move the first progression gate from Level 30 to Level 40?**

To answer this, the analysis evaluates:
1. **Player Retention:** Do more players return 1 day (`retention_1`) and 7 days (`retention_7`) after installing the game?
2. **Player Engagement:** Do players play more total game rounds (`sum_gamerounds`) when given 10 extra levels before the first gate?

---

## Key Results & Summary

| Metric | Gate at Level 30 (Control) | Gate at Level 40 (Treatment) | Difference | Statistical Result |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1 Retention** | 44.82% | 44.23% | -0.59% | Tie ($p = 0.0739$) |
| **Day 7 Retention** | **19.02%** | 18.20% | **-0.82%** | **Gate 30 Wins** ($p = 0.0016$) |
| **Average Rounds Played** | 51.34 | 51.30 | -0.04 rounds | Tie |
| **Median Rounds Played** | 17 | 16 | -1 round | Tie |

---

## Main Insights & Recommendation

### Final Recommendation: **Keep the Gate at Level 30 (Do Not Ship `gate_40`)**

1. **Moving the gate to Level 40 hurts 7-day retention:** Players who hit the gate at Level 30 were significantly more likely to return a week later (`19.02%` vs. `18.20%`). Forced breaks prevent player burnout—stopping players while they are still enjoying the game keeps them coming back later, whereas letting them binge-play uninterrupted leads to earlier fatigue.
2. **No increase in total gameplay:** Giving players 10 extra levels before the first roadblock did not increase total rounds played. Both groups averaged ~51 rounds, and over 60% of players stopped playing before even reaching Level 30.
3. **Better monetization opportunity:** Keeping the gate at Level 30 stops players earlier (when more players are still active) and retains more players by Day 7, creating more opportunities for in-app purchases without hurting user engagement.

---

## Methodology & Data Cleaning
* **Data Cleaning:** Checked for missing values and duplicate user IDs (none found). Removed one extreme outlier in `gate_30` (`49,854` rounds played in 14 days, representing a bot or QA account) so average gameplay metrics were not skewed.
* **Statistical Testing:** Used Two-Proportion Z-Tests ($\alpha = 0.05$) to verify whether differences in Day 1 and Day 7 retention rates were statistically significant or due to random chance.
* **Visualizations:** Built bar and line charts comparing retention rates, average rounds played, and player drop-off across level milestones (Levels 10–50).

---

## Tools & Libraries Used
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Statistical Testing:** Statsmodels, SciPy
* **Data Visualization:** Matplotlib

---

## Dataset Source
The dataset (`cookie_cats.csv`) was provided by Tactile Entertainment and is publicly available on [Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing).
