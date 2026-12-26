# Netflix Movies and TV Shows – Data Visualization

## Project Overview
This project analyzes the Netflix Movies and TV Shows dataset using Python. The goal is to explore content distribution, identify trends, and communicate findings through visualizations.

## Dataset
- **Source:** [Netflix Movies and TV Shows – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Records:** 8,807 titles
- **Features:** 12 columns
- **Dataset coverage:** Entries through 2021

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Analysis Performed
1. Initial dataset exploration
2. Movies vs TV Shows distribution
3. Content added over the years
4. Top 10 countries
5. Top 10 genres
6. Content rating distribution
7. Movie duration analysis
8. TV show season analysis
9. Correlation analysis

## Key Findings

- **Content distribution:** 6,131 movies and 2,676 TV shows. Movies represent approximately 69.6% of the dataset.
- **Yearly additions:** The highest number of titles was added in 2019 (2,016).
- **Top countries:** United States (3,690), India (1,046), and United Kingdom (806) had the highest country-title counts.
- **Popular genres:** International Movies (2,752), Dramas (2,427), and Comedies (1,674) were the most frequent categories.
- **Content ratings:** TV-MA was the most common rating, followed by TV-14.
- **Movie duration:** Average duration was approximately 100 minutes, with a median of 98 minutes.
- **TV show seasons:** Approximately 67% of TV shows had one season.
- **Correlation:** Release year showed weak negative correlations with movie duration and TV show seasons.

## Project Files

| File | Description |
|---|---|
| `CodeAlpha_Day4_Netflix_Visualization.ipynb` | Notebook containing Python code, analysis, and visualizations |
| `Netflix_Visualization_Dataset.csv` | Dataset used for the analysis |

## Important Notes
- Country and genre counts can include the same title under multiple categories.
- The dataset ends in 2021, so findings should not be treated as a representation of Netflix's current catalogue.
- Correlation does not imply causation.

## Conclusion
This project demonstrates how Python visualization libraries can be used to explore a real-world dataset, identify patterns, and present meaningful insights through charts and statistical summaries.
