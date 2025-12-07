# 🌍 African Stock Markets: Data Scraper & Volatility Analyzer

This project is a Python-based tool designed to extract, analyze, and visualize stock market data from three major African exchanges: **Johannesburg (JSE)**, **Nigeria (NGX)**, and **Nairobi (NSE)**.

The script attempts to scrape live data to calculate **Log Returns** and **Annualized Volatility**. If live data cannot be accessed (due to website structure changes or connectivity issues), the system automatically generates synthetic "dummy" data to ensure the visualization pipeline remains functional.

## 🚀 Features

*   **Multi-Source Scraping:** Targeted functions for JSE (South Africa), NGX (Nigeria), and NSE (Kenya).
*   **Financial Analysis:**
    *   Calculates **Logarithmic Returns** for accurate financial modeling.
    *   Computes **20-Day Rolling Volatility**, annualized (assuming 252 trading days).
*   **Resilient Design:** Includes a `generate_dummy_data()` fallback mechanism. If scraping fails, the simulation takes over so the user still sees a result.
*   **Visualization:** Generates dual-subplot charts comparing **Close Prices** vs. **Volatility** over time.

## 🛠️ Dependencies

To run this script, you need Python installed along with the following libraries:

*   **Pandas:** Data manipulation and time-series analysis.
*   **NumPy:** Mathematical calculations (logarithms, square roots).
*   **Matplotlib:** Plotting and visualization.
*   **BeautifulSoup4 (bs4):** HTML parsing for web scraping.
*   **Requests:** Handling HTTP requests to websites.
*   **yfinance:** (Imported for potential future API integration).

### Installation

Install the required packages using pip:

```bash
pip install pandas numpy matplotlib beautifulsoup4 requests yfinance
```

## 💻 Usage

1.  **Save the script:** Save the code to a file named `african_markets.py`.
2.  **Run the script:**
    ```bash
    python african_markets.py
    ```
3.  **View Results:**
    *   The script will attempt to connect to the JSE, NGX, and NSE websites.
    *   It will output status messages to the console (e.g., "Fetching data...", "No data available... Using dummy data").
    *   Interactive matplotlib windows will appear displaying the price and volatility trends for each country.

## 📊 Methodology

### Volatility Calculation
The script uses the standard industry approach for historical volatility:
1.  **Log Returns:** $R_t = \ln(P_t / P_{t-1})$
2.  **Rolling Standard Deviation:** Calculated over a 20-day window.
3.  **Annualization:** $\sigma_{annual} = \sigma_{daily} \times \sqrt{252}$

### Web Scraping Logic
The script looks for HTML tables with specific classes (e.g., `class="market-data"`). It parses rows (`<tr>`) and columns (`<td>`) to extract Date and Close Price information.

## ⚠️ Important Disclaimer: Web Scraping

**Please Note:** The web scraping functions in this script (`scrape_nairobi...`, `scrape_nigerian...`, `scrape_johannesburg...`) contain **placeholder CSS selectors**.

Stock exchange websites frequently update their layout, class names, and anti-scraping technologies (like Cloudflare or CAPTCHAs).
*   **Current State:** The script is likely to trigger the `Exception` block and fall back to `generate_dummy_data()` by default.
*   **To Make It Live:** You must inspect the *current* source code of the target websites (Right-click -> Inspect) and update the `soup.find()` parameters to match the actual table classes and row structures of the websites at the time of use.

## 📂 Project Structure

```text
african_markets.py   # Main executable script
README.md            # Project documentation
```

## 🤝 Contributing

Contributions are welcome! Specifically, if you can identify stable APIs or updated HTML structures for the JSE, NGX, or NSE websites, please submit a pull request to update the scraping logic.

## 🏷️ Tags

`python` `finance` `web-scraping` `data-visualization` `stock-market` `volatility-analysis` `pandas` `matplotlib` `african-markets` `jse` `ngx` `nse`
