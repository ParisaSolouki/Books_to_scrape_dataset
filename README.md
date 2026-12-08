# 📚 Books to Scrape – Multi-Page Web Scraper

## 📌 Project Overview

This mini project focuses on extracting, cleaning, and structuring book catalog data from multiple pages of [Books to Scrape](https://books.toscrape.com/) using Python, BeautifulSoup, and pandas.

The project implements a multi-page web scraping workflow that transforms unstructured HTML content into a structured CSV dataset.

---

## 🧠 Key Techniques

- Multi-page web scraping
- HTTP requests
- HTML parsing
- Pagination handling
- Structured data extraction
- Data cleaning and transformation
- CSV export

---

## 🔍 Data Source

- **Website:** [Books to Scrape](https://books.toscrape.com/)
- **Data format:** HTML
- **Collection method:** Multi-page web scraping

The scraper supports a configurable page range, allowing data collection across multiple catalog pages.

---

## 📊 Data Extracted

For each book, the following fields are collected:

| Field | Description |
|---|---|
| Title | Full book title |
| Price | Book price with the currency symbol removed |
| Star Rating | Book rating from one to five stars |
| Availability | Stock availability status |
| Image | Full image URL |
| Link | Full book detail page URL |

---

## 🛠 Tools & Technologies

- **Python** — Data extraction and processing
- **requests** — HTTP requests
- **BeautifulSoup** — HTML parsing and data extraction
- **pandas** — Data preparation and CSV export

---

## 🔄 Project Workflow

### 1. Page Range Configuration

Specify the start and end pages for data collection.

### 2. Data Collection

- Generate URLs for the selected catalog pages
- Send HTTP requests to retrieve HTML content
- Iterate through multiple pages

### 3. HTML Parsing and Data Extraction

- Parse HTML content using BeautifulSoup
- Identify individual book elements
- Extract book titles, prices, ratings, availability, and URLs

### 4. Data Preparation

- Clean extracted text fields
- Remove currency symbols from prices
- Construct complete image and product URLs
- Convert extracted records into a pandas DataFrame

### 5. Data Export

Export the structured dataset to `books_multi_page.csv` for further analysis or processing.

---

## 📋 Project Summary

This project demonstrates a multi-page web scraping workflow, from retrieving and parsing HTML content to preparing and exporting structured data.

The resulting dataset can support further analysis of book pricing, ratings, and stock availability.

---

## 📄 License

This project is licensed under the MIT License.

