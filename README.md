# How do you turn raw data from files, a database, an API and a website into clean tables?

Assignment 2: data loading, storage, file formats, data cleaning. Notebook: `Assignment2_full.ipynb`.

- **Data:** Part 1: course e-commerce files in CSV, JSON, Excel, XML and HTML, a SQLite database with 6 tables (1,200 orders, 3,585 order items) and the Frankfurter exchange-rate API (8 currencies, 365 days, 2,920 rates). Part 2: Marwin.kz product cards: raw 621 rows x 15 columns, cleaned 100 rows x 21 columns.
- **Process:** load five formats -> SQL queries -> API requests -> web scraping -> cleaning with pandas and regular expressions -> price bands (Low / Medium / High).
- **Tools:** pandas, SQLite, requests, BeautifulSoup, regex.
- **Data ethics:** Part 1 is synthetic course data (fictional customers); Part 2 uses only public product names and prices; no real personal data.
