Welcome to the -olympics-data-analysis wiki!
## Project Directory Structure

Here is the directory structure for the `olympics-data-analysis` project:

```plaintext
olympics-data-analysis/
│
├── data/
│   ├── raw/
│   │   └── athlete_events.csv
│   │   └── noc_regions.xlsx
│   ├── processed/
│   │   └── cleaned_olympic_data.csv
│   │   └── transformed_countries_data.csv
│
├── scripts/
│   ├── data_cleaning.py
│   ├── data_transformation.sql
│   └── exploratory_analysis.ipynb
│
├── notebooks/
│   ├── eda_olympics.ipynb
│   ├── medal_analysis.ipynb
│   └── participation_trends.ipynb
│
├── reports/
│   ├── figures/
│   │   ├── medal_distribution.png
│   │   └── participation_trend.png
│   └── olympics_analysis_report.pdf
│
├── sql_queries/
│   ├── total_medals_per_country.sql
│   ├── top_athletes_by_medals.sql
│   └── sports_participation_by_year.sql
│
├── docs/
│   ├── project_proposal.md
│   ├── data_dictionary.md
│   └── methodology.md
│
├── tests/
│   ├── test_data_cleaning.py
│   └── test_sql_queries.sql
│
├── .gitignore
├── README.md
└── LICENSE
