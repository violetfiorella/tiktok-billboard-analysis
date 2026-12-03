# TikTok Virality & Billboard Chart Success

An end-to-end data analysis project in Python and SQL. It combines 874
TikTok hits, real TikTok view counts for 3,531 streaming hits, and every
weekly Billboard Hot 100 chart since 1958 to test whether TikTok
virality predicts chart success, then models which songs chart.

![Summary figure](docs/summary.png)

## Tech stack
- **Languages:** Python, SQL
- **Database:** SQLite (in-memory)
- **Python packages:** pandas, NumPy, scikit-learn, SciPy, seaborn,
  matplotlib, fuzzywuzzy, KaggleHub

## How it works

### 1. Clean
The notebook downloads all three sources on its own, merges four years
of TikTok data, and removes duplicates, missing values, and outliers
with the three-standard-deviation rule, logging the row count after
every step (968 songs down to 874).

### 2. Match
The sources share no ID, so a cleaning function standardizes casing,
punctuation, accents, version tags, and featured artists before an
exact join on song and artist (163 matches). A fuzzy fallback compares
titles only within the same artist at 90% similarity (104 more
matches), and row-count checks confirm every song appears exactly once.

### 3. Analyze
A time-lag analysis compares each song's TikTok year to its Hot 100
appearances across the full chart history. A chi-square test and 95%
confidence intervals compare charting rates for viral and non-viral
songs, and real TikTok view counts are tested against chart success and
Spotify streams.

### 4. Query
The cleaned tables load into SQLite for follow-up questions, using
joins, GROUP BY and HAVING, CASE logic, a reusable view built from two
CTEs, and a ROW_NUMBER window function.

### 5. Model
Logistic regression and a grid-searched random forest predict whether
a song charts, using audio features and popularity with balanced class
weights. Evaluation covers five-fold cross-validation, F1, precision,
recall, ROC and precision-recall curves, decision thresholds, and
cumulative gains.

## Key findings
- TikTok works mostly as a rediscovery tool. Of 326 chart matches, 178
  came before the song's TikTok year, and only 4 of 195 songs charted
  for the first time after going viral.
- Viral songs charted at 50.9%, 3.58 times the 14.2% rate for
  non-viral songs (p < 0.001).
- Among streaming hits, real TikTok views barely change the odds of
  charting (43% to 49% across every views quartile), and they track
  Spotify streams (Spearman 0.33).
- The tuned random forest reached 0.86 accuracy and an F1 of 0.76 on
  charting songs, and the top 10% of songs by predicted probability
  held 32% of all charting songs.

## Project structure
    ├── tiktok_billboard_analysis.ipynb     # Full analysis notebook
    ├── requirements.txt                    # Python dependencies
    └── docs/                               # Summary figure

## Running it yourself
1. Clone this repository.
2. Install the dependencies with `pip install -r requirements.txt`.
3. Open `tiktok_billboard_analysis.ipynb` in Jupyter and run all
   cells.

The data downloads automatically on the first run. KaggleHub may ask
you to sign in with a free Kaggle account.

## Data
- [TikTok Popular Songs 2019-2022](https://www.kaggle.com/sveta151/datasets)
  on Kaggle
- [Most Streamed Spotify Songs 2024](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024)
  on Kaggle
- [Billboard Hot 100 archive](https://github.com/mhollingshead/billboard-hot-100),
  every weekly chart from 1958 to the present

## Author
**Violet Fiorella** · [LinkedIn](https://linkedin.com/in/violetfiorella)
