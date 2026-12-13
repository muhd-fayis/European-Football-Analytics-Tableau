# ⚽ European Football Analytics – Tableau

An interactive football analytics project exploring player performance, league comparisons, and attacking trends across Europe's Top 5 football leagues over six seasons (2014–2020), developed using Tableau.

## 📊 Dashboard Preview

### 1. Overview Dashboard

Provides a comprehensive overview of European football, highlighting key performance indicators, seasonal goal trends, top goal contributors, and league-level statistics.

![Overview Dashboard](Assets/Overview.png)

### 2. Player Analysis Dashboard

An interactive player-level analysis dashboard that allows users to explore individual performances through goals, assists, expected goals (xG), expected assists (xA), key passes, shot quality, and buildup contribution.

![Player Analysis Dashboard](Assets/Player_Analysis.png)

### 3. League Analysis Dashboard

Compares the five major European leagues using goals per 90, expected assists per 90, disciplinary statistics, and average playing time.

![League Analysis Dashboard](Assets/League_Analysis.png)

## 🎯 Project Objectives

- Analyze football performance across Europe's five major leagues.
- Evaluate individual player performance using traditional and advanced metrics.
- Compare league-level statistics across six seasons.
- Explore attacking contributions through goals, assists, xG, and xA.
- Identify performance patterns and generate meaningful insights through interactive visualizations.

## 🏆 Leagues Covered

| League | Country |
|---|---|
| English Premier League (EPL) | England |
| La Liga | Spain |
| Bundesliga | Germany |
| Serie A | Italy |
| Ligue 1 | France |

**Analysis Period:** 2014–2015 to 2019–2020 (6 Seasons)

## 📁 Dataset Description

The project uses six individual CSV datasets, with each dataset representing one football season.

The datasets contain player-level statistics, including:

- Player information and playing positions
- Matches played and minutes played
- Goals, non-penalty goals, and assists
- Expected Goals (xG) and Expected Assists (xA)
- Non-Penalty Expected Goals (npxG)
- Shooting and passing statistics
- Key passes and attacking buildup metrics

**Total Records:** 2,691 rows in the inspected 2015–2016 dataset.

## 🛠️ Tools & Technologies

- **Tableau:** Interactive dashboards and data visualization.
- **Microsoft Excel:** Data inspection and preparation.
- **CSV:** Dataset storage and management.

## 📈 Key Insights

- The project covers 28,757 goals and 20,167 assists across the five leagues and six seasons.
- Lionel Messi leads the displayed goal-contributor ranking with 201 goals and 88 assists.
- Bundesliga records the highest average goals per 90.
- Bundesliga also records the highest expected assists per 90.
- The Premier League leads in total assists and average minutes played.
- Player-level analysis provides insights into finishing efficiency, creative contribution, and attacking buildup.

## 📂 Repository Structure

```text
European-Football-Analytics-Tableau/
│
├── Assets/
│   ├── Overview.png
│   ├── Player_Analysis.png
│   └── League_Analysis.png
│
├── Dashboard/
│   └── European_Football_Analytics.twbx
│
├── Data/
│   ├── 2014-2015.csv
│   ├── 2015-2016.csv
│   ├── 2016-2017.csv
│   ├── 2017-2018.csv
│   ├── 2018-2019.csv
│   └── 2019-2020.csv
│
├── Documentation/
│   ├── Project_Overview.md
│   ├── Data_Dictionary.md
│   └── Key_Insights.md
│
├── Presentation/
│   ├── European_Football_Analytics_Presentation.pptx
│   └── European_Football_Analytics_Presentation.pdf
│
├── .gitignore
├── LICENSE
└── README.md
```

## 📚 Documentation

Detailed project documentation is available below:

- [Project Overview](Documentation/Project_Overview.md)
- [Data Dictionary](Documentation/Data_Dictionary.md)
- [Key Insights and Analysis](Documentation/Key_Insights.md)

## 📽️ Project Presentation

The complete project presentation is available in the [Presentation](Presentation/) folder.

## 👨‍💻 Author

**Muhammed Fayis**

MSc Statistics | Aspiring Data Scientist

- [GitHub](https://github.com/muhd-fayis)

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.