# 28 Pandas Projects (Session 24 Task)

This repository has my solutions for the 28 Pandas projects of Session 24.
Every project is a Jupyter Notebook with the questions, the code and the output.

## Repository structure

Every project has its own folder:

```
01_Chipotle_Overview/
    01_Chipotle_Overview.ipynb    the solution
    data/                         the dataset
    outputs/                      tables (csv) and charts (png) saved by the notebook
02_Occupation_Overview/
...
28_Chipotle_Indexing/
README.md                         this file
requirements.txt                  the libraries you need
```

Some projects don't have a `data` folder (the data is written inside the notebook)
or an `outputs` folder (the results are only shown in the notebook).

## Completed projects

| No. | Project | Topic |
|---:|---|---|
| 01 | [Chipotle Overview](01_Chipotle_Overview/01_Chipotle_Overview.ipynb) | Getting & Knowing Data |
| 02 | [Occupation Overview](02_Occupation_Overview/02_Occupation_Overview.ipynb) | Getting & Knowing Data |
| 03 | [World Food Facts](03_World_Food_Facts/03_World_Food_Facts.ipynb) | Getting & Knowing Data |
| 04 | [Chipotle Filtering](04_Chipotle_Filtering/04_Chipotle_Filtering.ipynb) | Filtering & Sorting |
| 05 | [Euro 2012](05_Euro_2012/05_Euro_2012.ipynb) | Filtering & Sorting |
| 06 | [Fictional Army](06_Fictional_Army/06_Fictional_Army.ipynb) | Filtering & Sorting |
| 07 | [Alcohol Consumption](07_Alcohol_Consumption/07_Alcohol_Consumption.ipynb) | Grouping |
| 08 | [Occupation Grouping](08_Occupation_Grouping/08_Occupation_Grouping.ipynb) | Grouping |
| 09 | [Regiment](09_Regiment/09_Regiment.ipynb) | Grouping |
| 10 | [Student Alcohol Consumption](10_Student_Alcohol_Consumption/10_Student_Alcohol_Consumption.ipynb) | Apply |
| 11 | [US Crime Rates](11_US_Crime_Rates/11_US_Crime_Rates.ipynb) | Apply |
| 12 | [Auto MPG](12_Auto_MPG/12_Auto_MPG.ipynb) | Merge |
| 13 | [Fictitious Names](13_Fictitious_Names/13_Fictitious_Names.ipynb) | Merge |
| 14 | [Housing Market](14_Housing_Market/14_Housing_Market.ipynb) | Merge |
| 15 | [US Baby Names](15_US_Baby_Names/15_US_Baby_Names.ipynb) | Stats |
| 16 | [Wind Statistics](16_Wind_Statistics/16_Wind_Statistics.ipynb) | Stats |
| 17 | [Chipotle Visualization](17_Chipotle_Visualization/17_Chipotle_Visualization.ipynb) | Visualization |
| 18 | [Online Retail](18_Online_Retail/18_Online_Retail.ipynb) | Visualization |
| 19 | [Scores](19_Scores/19_Scores.ipynb) | Visualization |
| 20 | [Tips](20_Tips/20_Tips.ipynb) | Visualization |
| 21 | [Titanic](21_Titanic/21_Titanic.ipynb) | Visualization |
| 22 | [Pokemon](22_Pokemon/22_Pokemon.ipynb) | Creating DataFrames |
| 23 | [Apple Stock](23_Apple_Stock/23_Apple_Stock.ipynb) | Time Series |
| 24 | [Getting Financial Data](24_Getting_Financial_Data/24_Getting_Financial_Data.ipynb) | Time Series |
| 25 | [Investor Flow of Funds](25_Investor_Flow_of_Funds/25_Investor_Flow_of_Funds.ipynb) | Time Series |
| 26 | [Iris](26_Iris/26_Iris.ipynb) | Deleting |
| 27 | [Wine](27_Wine/27_Wine.ipynb) | Deleting |
| 28 | [Chipotle Indexing](28_Chipotle_Indexing/28_Chipotle_Indexing.ipynb) | Indexing |

## How to run

1. Download or clone the repository.
2. Install the libraries:

   ```
   pip install -r requirements.txt
   ```

3. Open Jupyter:

   ```
   jupyter notebook
   ```

4. Open the notebook of any project and choose **Run All**.

Keep every notebook in its own folder, because it reads the files from `data` and saves the results in `outputs`.

## Notes

- **Project 03:** the food file is very big, so it is split into 4 compressed parts. I load the first rows
  and only one full column to count the rows.
- **Projects 12, 14 and 27:** they use random numbers. I used a seed so the result is the same every time.
- **Projects 15 and 18:** the csv files are zipped because they are big. Pandas can read them without extracting.
- **Project 24:** I used saved csv files for the 4 stocks (2 January 2015 to 9 December 2026) and not a live API.
  `pandas_datareader` removed the AlphaVantage reader in version 0.11, and the free key gives only the last 100 days.
  Step 3 shows the last 100 days of Apple directly from AlphaVantage. To run it, put your own key in `api_key`.
  The files come from two sources (see the `source` column). Before 9 December 2016 the numbers are adjusted for
  dividends, so the 2015 volumes are a little different from AlphaVantage (IBM is about 10% higher). After this date
  the Apple and Tesla numbers are adjusted for later stock splits, so the two periods can't be compared.
- **Project 25:** some weeks are missing in the file, so the year totals are not for the full year.
- **Project 28:** steps 4 to 16 are empty in the original exercise, so I used the indexing questions
  from the other projects (01, 05, 06, 09 and 26) on the Chipotle data.

## Data sources

- The exercises are from [pandas_exercises by Guilherme Samora](https://github.com/guipsamora/pandas_exercises)
- Chipotle, Occupation and Drinks: [DAT8 by Justin Markham](https://github.com/justmarkham/DAT8/tree/master/data)
- Iris and Wine: UCI Machine Learning Repository ([Iris](https://archive.ics.uci.edu/dataset/53/iris), [Wine](https://archive.ics.uci.edu/dataset/109/wine))
- World Food Facts: [Kaggle](https://www.kaggle.com/datasets/openfoodfacts/world-food-facts)
- Investor flows: [investor-flow-of-funds-us](https://github.com/datasets/investor-flow-of-funds-us)
- Stocks: [Kaggle stock data](https://www.kaggle.com/datasets/borismarjanovic/price-volume-data-for-all-us-stocks-etfs) until 8 December 2016, then [Nasdaq](https://www.nasdaq.com/market-activity/stocks/aapl/historical)
