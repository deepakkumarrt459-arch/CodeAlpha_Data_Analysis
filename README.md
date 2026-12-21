
# CodeAlpha Internship – Task 2: Web Scraping

## Project Overview
This project uses Python web-scraping techniques to collect book information from [Books to Scrape](https://books.toscrape.com/), a website designed for practising web scraping.

The scraper automatically navigates through all available pages and collects information about 1,000 books.

## Objectives
- Understand HTML parsing and web scraping.
- Retrieve webpage content using Requests.
- Extract information using BeautifulSoup.
- Handle website pagination automatically.
- Store and organise extracted information using Pandas.
- Export the collected data into a CSV file.

## Technologies Used
- Python
- Requests
- BeautifulSoup4
- Pandas
- Google Colab

## Information Collected
The scraper extracts five fields:
1. Book Title
2. Price
3. Star Rating
4. Availability
5. Product URL

## Methodology
1. Sent HTTP GET requests to the Books to Scrape website.
2. Parsed HTML content using BeautifulSoup.
3. Identified book information using HTML tags, classes and attributes.
4. Extracted information from each book.
5. Implemented pagination to scrape all 50 pages.
6. Combined the collected information into a Pandas DataFrame.
7. Checked for missing values and duplicate records.
8. Exported the final dataset into CSV format.

## Results
- Total books collected: 1,000
- Total pages scraped: 50
- Total columns: 5
- Duplicate rows: 0
- Missing values: 0
- Average book price: £35.07
- Minimum book price: £10.00
- Maximum book price: £59.99

## Project Files
- `CodeAlpha_Day2_WebScraping.ipynb` – Complete Python notebook.
- `CodeAlpha_Day2_Books.csv` – Scraped dataset containing 1,000 books.

## How to Run
1. Open the notebook using Google Colab.
2. Install the required libraries.
3. Run the notebook cells in order.
4. The scraper collects the book information and exports the CSV dataset.

## Source Website
https://books.toscrape.com/

## Internship
CodeAlpha Python Programming Internship – Task 2: Web Scraping
