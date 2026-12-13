# Key Insights and Analysis – European Football Analytics

## 1. Project Overview

This document summarizes the key findings obtained from the three Tableau dashboards developed for the European Football Analytics project.

The analysis covers five major European football leagues across six seasons, from 2014–2015 to 2019–2020.

The dashboards explore overall football performance, individual player contributions, and league-level comparisons.

---

## 2. Overview Dashboard – Key Insights

### Overall Performance

The analysis covers the following aggregated statistics:

| KPI | Total |
|---|---:|
| Total Goals | 28,757 |
| Total Assists | 20,167 |
| Total Players | 5,816 |
| Total Matches | 15,835 |

### Goals by League and Season

- Serie A recorded its highest visible seasonal goal total of 1,122 in 2019–2020.
- Serie A and La Liga both recorded 1,096 goals in 2016–2017.
- Bundesliga recorded 822 goals in 2014–2015.
- Ligue 1 recorded its lowest visible seasonal total of 681 in 2019–2020.

### Top Goal Contributors

The dashboard highlights the leading goal contributors across the five leagues.

Some notable players in the displayed ranking include:

- Lionel Messi: 201 goals and 88 assists.
- Cristiano Ronaldo: 186 goals and 51 assists.
- Luis Suárez: 147 goals and 69 assists.
- Robert Lewandowski: 162 goals and 25 assists.

### Total Assists by League

| League | Total Assists |
|---|---:|
| EPL | 4,260 |
| Serie A | 4,202 |
| La Liga | 4,179 |
| Ligue 1 | 3,766 |
| Bundesliga | 3,760 |

The Premier League recorded the highest total assists, while Bundesliga recorded the lowest.

### Key Takeaway

The Overview Dashboard provides a comprehensive picture of attacking contributions across the five European leagues, highlighting seasonal goal trends, leading players, and differences in league-level performance.

---

## 3. Player Analysis Dashboard – Key Insights

The Player Analysis Dashboard provides an in-depth evaluation of individual player performance. Users can select different players to explore their goal-scoring ability, creative contribution, finishing efficiency, and involvement in attacking buildup.

### 3.1 Overall Performance

The dashboard presents key performance indicators for the selected player:

- Matches Played
- Goals Scored
- Assists Provided
- Minutes Played

**Key Insights:**

- Evaluates the selected player's goal-scoring contribution relative to matches played.
- Highlights the player's creative contribution through assists.
- Examines playing time to understand the player's involvement throughout the season or selected period.
- Allows comparisons between players based on their overall attacking performance.

**Interpretation:**

These indicators provide an overview of an individual player's contribution, combining goal scoring, playmaking, and playing time.

### 3.2 xG vs Goals

This visualization compares the selected player's actual goals with Expected Goals (xG).

**Key Insights:**

- Compares actual goals against expected goals to evaluate finishing performance.
- Observations above the expected goals reference indicate goals scored exceeding the xG estimate.
- Observations below the reference indicate fewer goals scored than expected.
- Differences between actual goals and xG highlight variations in finishing performance across the selected observations.

**Interpretation:**

The comparison helps evaluate how effectively a player converts scoring opportunities relative to their expected goal values.

### 3.3 xA vs Key Passes

This visualization examines the relationship between Expected Assists (xA) and key passes for the selected player.

**Key Insights:**

- Evaluates the player's creative contribution through expected assists and key passes.
- Higher values indicate greater involvement in creating goal-scoring opportunities.
- The relationship between the two metrics provides insight into the player's chance-creation ability.
- Allows creative contributions to be examined across the selected observations.

**Interpretation:**

This analysis highlights the player's playmaking ability and contribution to attacking opportunities beyond direct goal scoring.

### 3.4 Shot Quality Trend

This visualization examines changes in the displayed shot-quality measure across seasons.

**Key Insights:**

- Identifies seasons with relatively higher and lower values.
- Highlights changes in the displayed measure over time.
- Reveals fluctuations in shot-quality trends across consecutive seasons.
- Helps evaluate changes in the player's shooting-related performance.

**Interpretation:**

The visualization provides a seasonal perspective on changes in the selected player's shooting performance.

**Note:** The horizontal axis does not display a visible metric label. Therefore, the exact meaning and units of this measure cannot be confirmed.

### 3.5 Buildup Contribution

This visualization examines the selected player's contribution to attacking buildup across seasons.

**Key Insights:**

- Highlights variations in buildup contribution across seasons.
- Identifies periods of increasing or decreasing involvement.
- Helps identify seasons with relatively higher or lower buildup contribution.
- Provides insight into the player's involvement in attacking movements beyond direct goals and assists.

**Interpretation:**

Buildup contribution helps evaluate how a player participates in the development of attacking possessions and contributes to team attacking play.

### Player Analysis – Overall Conclusion

| Performance Area | Analysis Focus |
|---|---|
| Goal Scoring | Goals scored and scoring consistency |
| Finishing | Actual goals compared with expected goals |
| Playmaking | Expected assists and key passes |
| Shot Quality | Seasonal changes in the displayed shooting metric |
| Buildup | Contribution to attacking buildup across seasons |

Overall, the Player Analysis Dashboard provides a comprehensive view of individual attacking performance. It enables users to explore different players through traditional statistics and advanced performance metrics.

---

## 4. League Analysis Dashboard – Key Insights

### 4.1 Goals per 90 by League

| League | Average Goals per 90 |
|---|---:|
| Bundesliga | 0.13623 |
| Ligue 1 | 0.11583 |
| Serie A | 0.11061 |
| EPL | 0.10860 |
| La Liga | 0.10744 |

**Key Insights:**

- Bundesliga records the highest average goals per 90.
- Ligue 1 ranks second.
- La Liga records the lowest average among the five leagues.

**Interpretation:**

Bundesliga demonstrates the highest scoring rate based on the displayed goals-per-90 metric.

### 4.2 Expected Assists per 90 by League

| League | Average xA90 |
|---|---:|
| Bundesliga | 0.09931 |
| Serie A | 0.09804 |
| EPL | 0.09588 |
| La Liga | 0.08910 |
| Ligue 1 | 0.08253 |

**Key Insights:**

- Bundesliga records the highest expected assists per 90.
- Serie A follows closely.
- Ligue 1 records the lowest value.

**Interpretation:**

The comparison highlights differences in expected creative contribution across the five leagues.

### 4.3 Discipline Across Leagues

**Key Insights:**

- La Liga records the highest average yellow cards per match.
- Serie A records the highest average red cards per match.
- The Premier League records the lowest average red-card value.

**Interpretation:**

Disciplinary patterns vary across the five leagues, with differences in yellow and red card averages.

### 4.4 Workload Comparison

| League | Average Minutes Played |
|---|---:|
| EPL | 1,435.5 |
| La Liga | 1,387.1 |
| Serie A | 1,350.7 |
| Ligue 1 | 1,306.8 |
| Bundesliga | 1,284.1 |

**Key Insights:**

- EPL records the highest average minutes played.
- La Liga ranks second.
- Bundesliga records the lowest average minutes played.

**Interpretation:**

The Premier League has the highest average player workload based on minutes played, while Bundesliga has the lowest.

---

## 5. Overall Project Conclusions

The analysis across the three dashboards highlights several important findings:

1. The project covers 28,757 goals and 20,167 assists across five major European leagues and six seasons.
2. The Overview Dashboard identifies leading goal contributors and highlights differences in league-level performance.
3. The Player Analysis Dashboard enables detailed evaluation of individual players using traditional and advanced football metrics.
4. Bundesliga records the highest average goals per 90 and expected assists per 90.
5. The Premier League leads in total assists and average minutes played.
6. League-level disciplinary patterns differ across competitions.

## 6. Final Interpretation

This project demonstrates how Tableau can transform historical football statistics into meaningful visual insights.

By combining overall performance analysis, individual player evaluation, and league-level comparisons, the dashboards provide different perspectives on European football between 2014 and 2020.

The analysis highlights the importance of considering traditional performance indicators alongside advanced metrics such as Expected Goals (xG), Expected Assists (xA), and buildup contribution.

The interactive player analysis also allows users to explore and compare individual players, making the dashboard useful for examining different attacking profiles and performance patterns.

---

**Project:** European Football Analytics – Tableau

**Coverage:** Five European Leagues | Six Seasons (2014–2020)

**Visualization Tool:** Tableau

**Project Category:** Sports Analytics | Data Visualization