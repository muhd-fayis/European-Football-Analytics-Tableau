# Data Dictionary – European Football Analytics

## 1. Dataset Information

The project contains six individual CSV datasets representing six football seasons from 2014–2015 to 2019–2020.

Each dataset follows the same column structure and contains player-level performance statistics across Europe's five major football leagues.

- **Total Columns:** 22
- **Dataset Format:** CSV
- **Data Granularity:** Player-level statistics per season

## 2. Column Descriptions

### A. Player Information

| Column | Description |
|---|---|
| `Unnamed: 0` | Index column from the original dataset. |
| `player_name` | Name of the football player. |
| `teams_played_for` | Team or club represented by the player. |
| `league` | European league in which the player competed. |
| `position` | Playing position or combination of positions recorded for the player. |

### B. Match Statistics

| Column | Description |
|---|---|
| `games` | Number of matches played by the player. |
| `minutes_played` | Total minutes played during the season. |

### C. Goal Contributions

| Column | Description |
|---|---|
| `goals` | Total goals scored by the player, including penalties. |
| `npg` | Non-penalty goals scored by the player. |
| `assists` | Total assists recorded by the player. |

### D. Expected Performance Metrics

| Column | Description |
|---|---|
| `xG` | Expected Goals – measures the probability of a shot resulting in a goal. |
| `xA` | Expected Assists – measures the likelihood that a pass will lead to a goal. |
| `npxG` | Non-Penalty Expected Goals – expected goals excluding penalty attempts. |
| `xG90` | Expected Goals per 90 minutes played. |
| `xA90` | Expected Assists per 90 minutes played. |
| `npxG90` | Non-Penalty Expected Goals per 90 minutes played. |

### E. Shooting and Creativity

| Column | Description |
|---|---|
| `shots` | Total shots attempted by the player. |
| `key_passes` | Passes that directly lead to a teammate taking a shot. |

### F. Disciplinary Statistics

| Column | Description |
|---|---|
| `yellow_cards` | Total yellow cards received by the player. |
| `red_cards` | Total red cards received by the player. |

### G. Build-up Contribution Metrics

| Column | Description |
|---|---|
| `xGBuildup` | Expected Goals contribution from build-up play, excluding the player's shots and key passes. |
| `xGChain` | Total expected goals associated with attacking possessions in which the player was involved. |

## 3. Position Abbreviations

| Abbreviation | Meaning |
|---|---|
| `GK` | Goalkeeper |
| `D` | Defender |
| `M` | Midfielder |
| `F` | Forward |
| `S` | Substitute |

Some players have multiple position abbreviations because they can play in different positions.

## 4. League Abbreviations and Names

| Dataset Value | League |
|---|---|
| `EPL` | English Premier League |
| `La_liga` | Spanish La Liga |
| `Bundesliga` | German Bundesliga |
| `Serie_A` | Italian Serie A |
| `Ligue_1` | French Ligue 1 |

## 5. Important Metric Explanations

- **xG (Expected Goals):** Estimates the probability of a shot becoming a goal based on factors such as shot location and situation.
- **xA (Expected Assists):** Estimates the probability that a pass will result in an assist.
- **npxG (Non-Penalty Expected Goals):** Measures expected goals excluding penalties.
- **xG90:** Allows comparison of expected goal performance per 90 minutes.
- **xA90:** Measures expected assist performance per 90 minutes.
- **xGBuildup:** Evaluates a player's involvement in attacking build-up play.
- **xGChain:** Evaluates a player's involvement in attacking possessions that lead to shots.

## 6. Notes

- All six seasonal datasets use the same 22-column structure.
- The datasets