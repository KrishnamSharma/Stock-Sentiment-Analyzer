# Stock-Sentiment-Analyzer

A Python-based Jupyter Notebook that combines historical stock market data with Natural Language Processing (NLP) to generate sentiment-driven trading signals.

By pulling real-time financial news and analyzing it with **FinBERT** (a pre-trained NLP model specifically designed for the finance sector), this tool assigns sentiment scores to news headlines, merges them with stock price action, and outputs basic trend predictions and trading signals.

## Key Features

* **Historical Data Retrieval:** Fetches daily stock price data (Open, High, Low, Close, Volume) using the `yfinance` API.
* **Financial News Scraping:** Automatically retrieves the latest news articles and headlines related to the specified stock ticker.
* **Advanced Sentiment Analysis:** Uses Hugging Face's `transformers` library to run the `ProsusAI/finbert` model, accurately classifying financial news as Positive, Negative, or Neutral.
* **Signal Generation:** Calculates average daily sentiment and momentum (sentiment change) to generate actionable tags (`BUY`, `SELL`, `HOLD`) and trend predictions (`IMPROVING`, `DEGRADING`, `STABLE`).
* **Data Visualization:** Plots historical stock closing prices and color-coded sentiment bar charts to easily visualize market mood.

## Tech Stack & Dependencies

This project is built using Python. To run the notebook, you will need the following libraries installed:

* `pandas` (Data manipulation)
* `numpy` (Numerical operations)
* `yfinance` (Stock data & news API)
* `matplotlib` (Data visualization)
* `transformers` (Hugging Face NLP pipelines)
* `torch` (PyTorch backend for the transformer model)

You can install the required dependencies using pip:

```bash
pip install pandas numpy yfinance matplotlib transformers torch

```

## How to Use

1. **Clone the repository** and open `main.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. **Run the cells sequentially.** 3. **Enter a Stock Ticker:** When prompted, enter a valid stock ticker symbol (e.g., `AAPL` for Apple, `TSLA` for Tesla, `JNJ` for Johnson & Johnson).
3. **View the Output:** The notebook will download the data, download the FinBERT model weights (if running for the first time), and display the charts and final dataframes.

## How the Trading Logic Works

The notebook maps NLP text classifications to numeric scores to create a daily average:

* **Positive** = `1`
* **Neutral** = `0`
* **Negative** = `-1`

Based on the **Average Sentiment Score** for the day, the script generates a **Signal**:

*  **BUY:** Score > `0.01`
*  **SELL:** Score < `-0.01`
*  **HOLD:** Score between `-0.01` and `0.01`

Based on the **Sentiment Change** (the difference in sentiment from the previous recorded day), the script generates a **Prediction Trend**:

*  **IMPROVING:** Sentiment change > `0.02`
*  **DEGRADING:** Sentiment change < `-0.02`
*  **STABLE:** Sentiment change between `-0.02` and `0.02`


##  Disclaimer

**For Educational Purposes Only.** This project is not financial advice. The stock market is highly volatile, and sentiment analysis of news headlines is just one of many factors that influence stock prices. Always do your own research or consult with a licensed financial advisor before making real investment decisions.
