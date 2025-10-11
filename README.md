Extracting and Visualizing Stock Data Overview

This project demonstrates how to extract, analyze, and visualize stock market data using Python. By fetching real-time or historical data from online sources (such as Yahoo Finance), users can explore trends in stock prices, trading volumes, and company revenue.

The project uses libraries like pandas, yfinance, and matplotlib to clean, process, and graph the data — making it easy to identify relationships and visualize financial performance over time.

Features

Fetches real-world stock data using the yfinance library.

Cleans and formats data using pandas.

Visualizes stock price and revenue trends with matplotlib.

Includes a reusable make_graph() function for combined data plotting.

Demonstrates handling of deprecated pandas warnings and date formats.

Technologies Used

Python 3.x

pandas – Data manipulation

yfinance – Fetching financial data

matplotlib / seaborn – Data visualization

Example function call:

make_graph(game_data, game_revenue, 'GameStop')

View the generated chart to analyze stock performance visually.

Example Output:

The script produces a line graph comparing a company’s stock prices and revenues over time — helping identify patterns and correlations between performance metrics.

Learning Outcome

This project provides a practical introduction to financial data analysis and visualization using Python. It’s ideal for beginners looking to combine programming and finance to derive meaningful insights from data.
