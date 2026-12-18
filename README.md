# Revenue-data-and-building-a-dashboard
# Tesla and GameStop: Stock Price vs Revenue

A Jupyter notebook that pulls historical stock prices for Tesla (TSLA) and GameStop (GME), scrapes each company's quarterly revenue from a web page, and plots price against revenue to see how the two moved over time.

> Completed as part of IBM's *Python Project for Data Science* course. The revenue web pages are provided by IBM Skills Network.

## What the notebook does

| Step | Task | Tools |
|---|---|---|
| 1 | Download Tesla's full share price history | `yfinance` |
| 2 | Scrape Tesla's quarterly revenue from an HTML table | `requests`, `BeautifulSoup` |
| 3 | Download GameStop's full share price history | `yfinance` |
| 4 | Scrape GameStop's quarterly revenue from an HTML table | `requests`, `BeautifulSoup` |
| 5 | Plot Tesla share price and revenue | `matplotlib` |
| 6 | Plot GameStop share price and revenue | `matplotlib` |

## Data sources

- **Stock prices:** Yahoo Finance, accessed through the `yfinance` library (`Ticker.history(period="max")`). Because this is live data, the most recent rows change whenever you run the notebook.
- **Revenue:** quarterly revenue tables from two practice web pages hosted by IBM Skills Network. Revenue is in US dollars (millions).

## Method

1. **Stock data:** `yfinance` returns daily Open, High, Low, Close, Volume, Dividends, and Stock Splits. I reset the index so `Date` becomes a normal column.
2. **Web scraping:** `requests` downloads each page, and BeautifulSoup parses the HTML. I loop over the rows of the revenue table and collect the date and revenue from each one.
3. **Cleaning:** I remove `$` signs and commas from the revenue text, drop empty rows, and convert the dates and revenue to proper types so they can be plotted.
4. **Plotting:** a `make_graph` function draws two stacked charts that share an x-axis: share price on top, revenue underneath. To compare the same period for both companies, the charts only include data up to **June 2021** (share price) and **April 2021** (revenue).

## Results

*Add a screenshot of each graph here, for example:*

```
![Tesla price vs revenue](images/tesla_graph.png)
![GameStop price vs revenue](images/gme_graph.png)
```

**Key observations** *(write these in your own words after looking at your graphs, for example: how closely price followed revenue, and what stands out in early 2021 for GameStop)*:

- ...
- ...

## How to run

1. Install the libraries:

   ```
   pip install yfinance beautifulsoup4 requests pandas matplotlib
   ```

2. Open the notebook:

   ```
   jupyter notebook tesla_gamestop_analysis.ipynb
   ```

3. Choose **Kernel → Restart & Run All**. An internet connection is needed, because both the stock data and the revenue pages are downloaded when the notebook runs.

## Limitations

- Stock prices come from Yahoo Finance through an unofficial library, so the data format or availability can change.
- The revenue pages are static practice pages, not live financial statements.
- Price and revenue are plotted side by side only, so the charts show how they moved together but not what caused it.

## Possible next steps

- Add a third company and compare all three.
- Calculate quarter-over-quarter revenue growth and plot it as a percentage.
- Add a moving average to the share price chart.
- Build an interactive version with Plotly.

## Libraries

`yfinance` · `requests` · `beautifulsoup4` · `pandas` · `matplotlib`

