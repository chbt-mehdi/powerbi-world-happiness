# World Happiness 2015-2022 Dashboard

> Power BI dashboard on eight years of World Happiness Report scores: family, health and economy correlate most strongly with happiness (coefficients above 0.86), and Finland, Denmark and Switzerland rank highest.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

<!-- TODO: add dashboard screenshot at images/dashboard.png -->

## Business Question

The World Happiness Report scores each country every year and breaks the score down into six factors. This dashboard looks at what sits behind the score and how it moved between 2015 and 2022, through four questions:

1. Which factor matters most for measuring world happiness?
2. Which years had the highest and the lowest happiness scores?
3. Which continent and region have the happiest people, and which are the top 3 and bottom 3 countries?
4. Which year had the highest score for each factor?

## Data

- **Source:** `world-happiness-report-2015-2022.csv`, a compilation of the yearly World Happiness Report tables, included in this repository.
- **Size:** 1,229 rows x 10 columns, one row per country and year, 2015 to 2022 (between 146 and 158 countries per year).
- **Key fields:** `Year`, `Happiness Rank`, `Country`, `Happiness Score`, and the six factors: `Economy (GDP per Capita)`, `Family (Social Support)`, `Health (Life Expectancy)`, `Freedom`, `Trust (Government Corruption)`, `Generosity`.
- The CSV has no continent or region column; those groupings are defined inside the Power BI file.

## Approach

1. Loaded the CSV into Power BI (the 2022 rows use a decimal comma, unlike the other years, so number formats have to be aligned on import).
2. Built one scatter plot per factor against the happiness score and read the correlation coefficient of each.
3. Compared years with two charts, the sum and the average of the happiness score, each with a trend line.
4. Ranked continents, regions and countries, and compared the yearly level of each factor.
5. Designed the page background in PowerPoint (`dashboard 2.3.pptx`) and imported it into Power BI.

## Key Results

- **Most important factors:** every factor is positively correlated with the happiness score, from strong to weak. Family, health and economy are very strongly correlated (coefficients above 0.86), freedom strongly (0.78), trust moderately (0.46) and generosity weakly (0.33). Family, health, economy and freedom are the factors that contribute most.
- **Highest and lowest years:** the summed score varies little between years. It is highest in 2015 and lowest in 2022, a gap of only about 40 points, with a negative trend and a decline over the last three years. This is partly because fewer countries are scored in recent years: the average score tells the opposite story, lowest in 2017 and highest in 2022, with a positive trend and an increase over the last five years.
- **Happiest places:** Europe is the continent with the largest share of the total happiness score (29.96%), followed by Asia (28.57%). The happiest region is Western Asia. The three countries with the highest scores are Finland, Denmark and Switzerland; the three with the lowest scores in the dashboard are Djibouti, Eswatini and Oman.
- **Best year per factor:** 2019 for family and health, 2022 for economy and freedom, 2017 for generosity and 2015 for trust.

## Repository Structure

```
powerbi-world-happiness/
├── world Happiness 2015-2022.pbix            Power BI report
├── world-happiness-report-2015-2022.csv      dataset, 1,229 rows
├── dashboard 2.3.pptx                        background designs drawn in PowerPoint (no data)
└── README.md
```

## How to Run

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download or clone this repository and open `world Happiness 2015-2022.pbix`.
3. The data is stored inside the report. To refresh it, point the data source to your local copy of `world-happiness-report-2015-2022.csv` (Transform data > Data source settings).

## Author

**Mehdi Chaibat** — Data Analyst

[Portfolio](https://c-mehdi.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/chaibat-mehdi-data-analyst/) · [GitHub](https://github.com/chbt-mehdi)
