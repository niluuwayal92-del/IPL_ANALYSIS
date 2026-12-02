 <div align="center">

# IPL Data Analysis – Exploratory Data Analysis (EDA)

![IPL EDA Banner](ipl-eda-banner.png)

**Explore • Analyse • Visualise**

A Python-based exploratory data analysis project on Indian Premier League (IPL) match and ball-by-ball data.

</div>

---

## About the Project

This mini project explores IPL match and delivery data to understand team performance, player statistics, toss decisions, match results, and scoring patterns across seasons.

The analysis uses Python to clean, explore, summarise, and visualise the datasets, answering 35 questions from the project assignment.

## Objectives

- Analyse the number of matches and runs scored in each season.
- Explore toss decisions and their relationship with match results.
- Identify IPL tournament winners and successful teams.
- Compare team performance across innings and venues.
- Analyse batsmen, bowlers, runs, wickets, fours, and sixes.
- Explore scoring patterns in the powerplay (first 6 overs) and death overs (last 4 overs).
- Create charts to communicate useful findings.

## Dataset Information

The project uses two CSV datasets:

| Dataset | Description |
|---|---|
| Matches | Match details such as season/date, teams, venue, toss decision, winner, and Player of the Match |
| Deliveries | Ball-by-ball details such as batting team, bowling team, runs, extras, and wickets |

### Download the datasets

- [Matches Dataset](https://drive.google.com/file/d/1tfdKTH39s8bhpRbY_Sz5FYO6IRPoFoeG/view?usp=sharing)
- [Deliveries Dataset](https://drive.google.com/file/d/1O6E5DBDSFYSK4D9kandO-ELgFV23GVyi/view?usp=sharing)

After downloading, place both CSV files in the same folder as the Python script and use these filenames:

- `matches.csv`
- `deliveries.csv`

## Tools and Technologies

- **Python** – programming language
- **Pandas** – data loading, cleaning, grouping, and analysis
- **Matplotlib** – data visualisation
- **Jupyter Notebook / VS Code** – development environment
- **GitHub** – project hosting and version control

## Installation

Install the required libraries:

```bash
pip install pandas matplotlib
```

## Project Files

```text
IPL_ANALYSIS/
│
├── README.md
├── ipl-eda-banner.png
├── matches.csv
├── deliveries.csv
└── ipl_eda_simple_code.py
```

The banner image is stored in the repository's root folder. If you put it in a different folder, update the image path in this README.

## How to Run

1. Clone or download this repository.
2. Download the two CSV datasets using the links above.
3. Put `matches.csv`, `deliveries.csv`, and the Python script in the same folder.
4. Open a terminal in the project folder.
5. Install the required libraries using the command shown above.
6. Run the script:

```bash
python ipl_eda_simple_code.py
```

You can also open the Python file in Jupyter Notebook or VS Code and run it there.

## Analysis Questions

The project investigates 35 questions, including:

1. Matches played in each season.
2. Total runs scored in each season.
3. Runs scored per match across seasons.
4. Umpire with the most appearances.
5. Team that has won the most tosses.
6. Toss decisions made by teams.
7. Toss decision patterns across seasons.
8. Whether winning the toss is associated with winning the match.
9. Number of matches won by the chasing team.
10. IPL tournament winners.
11. Team that has played the most matches.
12. Team with the most match wins.
13. Team with the highest winning percentage.
14. Lucky venues for individual teams.
15. Innings-wise comparison between teams.
16. Teams with the most 200+ scores.
17. Teams that have conceded the most 200+ scores.
18. Highest team score in a match.
19. Biggest victory by run margin.
20. Batsmen who have faced the most balls.
21. Leading run-scorers.
22. Players with the most fours.
23. Players with the most sixes.
24. Highest batting strike rate.
25. Leading wicket-taker.
26. Stadium that has hosted the most matches.
27. Player with the most Player of the Match awards.
28–31. Season-wise fours, sixes, boundary runs, and boundary-run contribution.
32–35. Team runs and run rates in the powerplay and death overs.

## Visualisations

Charts are used to make patterns easier to understand, such as:

- Season-wise match and run comparisons.
- Toss decision patterns.
- Team and player performance.
- Boundary and over-wise scoring trends.

## Conclusion

This project uses exploratory data analysis to discover patterns in IPL matches and player performances. It demonstrates how Python, Pandas, and Matplotlib can be used to work with real-world sports data and communicate findings through simple visualisations.

---

## Author

**Your Name**

If you found this project useful, feel free to ⭐ the repository.
