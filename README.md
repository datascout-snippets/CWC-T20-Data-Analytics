# T20 World Cup Player Analytics and Squad Selector

**Which players are best for each role, and what does the strongest Final 11 look like?**

A Power BI report built on web-scraped T20 World Cup player data, with an interactive squad selector.

![Dashboard page 1](Analytics%20Dashboard/Dashboard%20pg1.jpg)

![Dashboard page 2](Analytics%20Dashboard/Dashboard%20pg2.jpg)

## What it does

- **Player analytics:** batting and bowling performance by player and role.
- **Role-based segmentation:** players grouped by role so like can be compared with like.
- **Final 11 selector:** pick players and the team's batting average, strike rate and bowling average recalculate live using DAX.

## Approach

1. **Data collection:** scraped player data from the web with BrightData.
2. **Data preparation:** cleaned and structured the data in Python (`Pre-processing/t20_data_preprocessing.ipynb`).
3. **Modeling and measures:** built the data model in Power BI and documented the DAX measures in `DAX Measures and Calculations.xlsx`.
4. **Dashboard:** designed the report pages and the squad selector.

## Tools

Power BI (DAX), Python (Pandas), BrightData web scraping, Excel.

## Repository structure

```
Analytics Dashboard/
  Dashboard pg1.jpg, Dashboard pg2.jpg
  Dashboard/CWC22 Data Analytics.pbix    open in Power BI Desktop
  Dashboard/CWC22 Data Analytics.pdf     static export
  Pre-processing/t20_data_preprocessing.ipynb
Resources/
  DAX Measures and Calculations.xlsx
  Web Scraping using BrightData/
```

## Author

Gyan Prakash Patra · [LinkedIn](https://www.linkedin.com/in/gyan-prakash-patra-037671141/) · patra.gyanprakash@gmail.com
