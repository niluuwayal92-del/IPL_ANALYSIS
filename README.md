<div align="center">

# IPL Data Analysis – Exploratory Data Analysis (EDA)

![IPL EDA Banner](images/ipl-eda-banner.png)

**Explore • Analyse • Visualise**

A beginner-friendly exploratory data analysis project using Indian Premier League (IPL) match and ball-by-ball delivery data.

</div>

## Project Overview

This mini project explores IPL data to understand match trends, team performance, player statistics, toss decisions, scoring patterns, and more. Python is used to clean, analyse, and visualise the datasets.

## Objectives

- Analyse the number of matches played in each season.
- Calculate total runs and runs per match across seasons.
- Study toss decisions and their relationship with match results.
- Identify IPL tournament winners and successful teams.
- Compare team performance across innings and venues.
- Explore batsmen, bowlers, runs, wickets, and strike rates.
- Analyse fours, sixes, and boundary contributions.
- Compare scoring during powerplay and death overs.
- Present findings using simple visualisations.

## Dataset Information

This project uses two CSV datasets:

1. **Matches dataset** – match-level information such as season/date, teams, venue, toss decision, winner, and Player of the Match.
2. **Deliveries dataset** – ball-by-ball information such as batting team, bowling team, runs, overs, and wickets.

### Dataset links

- [Matches dataset (Google Drive)](https://drive.google.com/file/d/1tfdKTH39s8bhpRbY_Sz5FYO6IRPoFoeG/view?usp=sharing)
- [Deliveries dataset (Google Drive)](https://drive.google.com/file/d/1O6E5DBDSFYSK4D9kandO-ELgFV23GVyi/view?usp=sharing)

Download both files before running the analysis. Keep the CSV files in the project folder and name them `matches.csv` and `deliveries.csv`.

## Tools and Technologies

- **Python** – programming language
- **Pandas** – data loading, cleaning, grouping, and analysis
- **Matplotlib** – charts and visualisations
- **Jupyter Notebook / VS Code** – development environment

## Installation

Install the required libraries:

```bash
pip install pandas matplotlib
```

## Project Structure

```text
IPL-Data-Analysis/
├── images/
│   └── ipl-eda-banner.png
├── matches.csv
├── deliveries.csv
├── ipl_eda_simple_code.py
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Download the matches and deliveries CSV files from the links above.
3. Place both CSV files in the same folder as `ipl_eda_simple_code.py`.
4. Rename the files to `matches.csv` and `deliveries.csv`.
5. Install the required libraries using the command shown above.
6. Run the Python script from your IDE or terminal:

   ```bash
   python ipl_eda_simple_code.py
   ```

7. Review the printed analysis and generated charts.

## Analysis Questions

The project addresses 35 questions from the assignment, covering:

- Season-wise match counts, total runs, and runs per match
- Umpire and toss statistics
- Toss decisions by season and toss-win versus match-win comparison
- Chasing-team wins and IPL tournament winners
- Team appearances, wins, winning percentages, and venue performance
- Innings-wise team comparisons and 200-plus totals
- Highest team score and biggest win by run margin
- Batsmen's balls faced, runs, fours, sixes, and strike rates
- Leading wicket-takers and Player of the Match awards
- Season-wise boundaries and boundary-run contribution
- Powerplay and death-over scoring and run rates

## Conclusion

This project uses exploratory data analysis to find patterns in IPL matches and player performances. It demonstrates how Python, Pandas, and Matplotlib can turn raw cricket data into useful summaries and visual insights.

## Author

**Your Name**

