# Ritik Kumar

Data Analyst · Operations & E-Commerce · SQL, Python, Power BI, dbt · Berlin, Germany

One month's notice · English fluent, German A2

M.Sc. in Data Science (2025). I work part-time in a Berlin fulfilment centre that ships for other companies, where I build the Metabase SQL that managers plan with: a weekly order forecast for daily headcount (about 95% accurate outside unannounced merchant campaigns) and monthly productivity benchmarks for hiring and training. Open to Data Analyst roles in Germany and Europe.

## Projects

![Power BI dashboard of e-commerce revenue, delivery performance, review scores and payments](https://raw.githubusercontent.com/ritikk079/Ecommerce-operations-analytics/main/Screenshots/dashboard_overview.png)

*From the e-commerce project below: late orders got much worse reviews, so delivery dates are worth watching.*

**[Stock Priority](https://github.com/ritikk079/stock-priority)**: which products to count and restock first? I ranked 4,706 products from 1.07 million invoice lines by sales value and by how steady demand is (ABC-XYZ). 110 products with high value and steady demand bring 14.7% of sales, so they are first in line to count and restock. pandas and dbt on BigQuery give identical results. [Tableau Public](https://public.tableau.com/app/profile/ritik.kumar1567/viz/Stockpriority/Stockpriority) · [Dashboard](https://ritikk079.github.io/stock-priority/)

**[Deutsche Bahn Arrival Reliability](https://github.com/ritikk079/db-delays)**: 16.4 million planned arrivals at 100 large German stations, analysed in DuckDB. 23.5% ran 6+ minutes late (48.8% in long distance), and the monthly results track Deutsche Bahn's own figures (correlation 0.99). Python, DuckDB, scikit-learn. [Live page](https://ritikk079.github.io/db-delays/)

**[E-Commerce Operations Analytics](https://github.com/ritikk079/Ecommerce-operations-analytics)**: about 100,000 Olist orders in SQL and Power BI. Late orders were rated 2.27 out of 5 against 4.29 for on-time or early orders; the data shows a correlation and cannot prove the cause. 5 DAX measures are checked against the SQL results.

**[Trusted Metrics](https://github.com/ritikk079/trusted-metrics)**: an AI analyst that answers only through 12 tested metric definitions and refuses the rest. In one run of 40 test questions on 360,129 real (obfuscated) Google Merchandise Store sessions, it scored 39, against 22 for a Gemini model writing its own SQL. The comparison is not like for like: that model did not see the metric definitions. 14 automated tests run in GitHub Actions. Python, SQL, Gemini API. [Live dashboard](https://ritikk079.github.io/trusted-metrics/dashboard.html)

**[German Electricity Demand Forecasting](https://github.com/ritikk079/german-load-forecast)**: day-ahead demand for Germany, tested over 365 days. Amazon's pretrained Chronos-2 reached 2.97% average error, against 3.45% for LightGBM and 4.05% for the official SMARD forecast, which may use different information. Python, Chronos-2, LightGBM.

**[Returns Flow](https://github.com/ritikk079/returns-flow)**: 12,000 synthetic returns. SQL data checks found all 150 planted scan errors with no false alarms. SQL, Python, SQLite. [Live dashboard](https://ritikk079.github.io/returns-flow/dashboard.html)

Also: [EEG-MultiScale-CNN-SHAP](https://github.com/ritikk079/EEG-MultiScale-CNN-SHAP), an academic exercise on EEG signals with a 1D CNN and SHAP.

## Skills

- Analysis and BI: SQL (joins, aggregations, window functions), Power BI (DAX), Tableau, Metabase, Excel
- Data modelling and pipelines: dbt, BigQuery, DuckDB, SQLite
- Python: pandas, NumPy, scikit-learn, Matplotlib, LightGBM, time series forecasting
- AI and engineering: Gemini API, AI evaluation, A/B test analysis, Git, GitHub Actions

## Contact

[LinkedIn](https://linkedin.com/in/ritik-kumar-229857364)
