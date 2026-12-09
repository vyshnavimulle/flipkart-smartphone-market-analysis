# Flipkart Smartphone Market Analysis

End-to-end data analytics project: web scraping with **Requests + BeautifulSoup**, data cleaning with **Pandas + Regular Expressions**, feature engineering, **exploratory data analysis**, business questions, insights and recommendations.

## Business Problem
Which smartphones, brands and price segments dominate the online market, and what drives price, discount and rating? The goal is to turn raw Flipkart listings into insights that a seller or brand can act on.

## Objectives
- Scrape smartphone listings from Flipkart across many pages by changing the page number in the URL.
- Clean unstructured text into numbers (price, RAM, storage, battery, camera, rating).
- Create new features and run univariate, bivariate and multivariate EDA with 10 charts.
- Answer 10 business questions, write 8 insights and give 5 recommendations.

## Data Source
Flipkart mobile search pages: `https://www.flipkart.com/search?q=mobiles&page=N` (pages 1 to 20). This project is for learning purposes only. The data is a snapshot of search listings on the day of scraping.

## Tech Stack
Python, Requests, BeautifulSoup, Regex (`re`), Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Workflow
1. **Data collection:** `requests.get()` with browser headers, page number changed dynamically, 3 seconds wait between pages.
2. **Scraping:** every phone card is found through its product link (`/p/`), and the text of each card is parsed with regex.
3. **Cleaning:** currency symbols and commas removed, text converted to numbers, RAM and storage converted to GB, non-smartphone rows and duplicates removed, display unit fixed (cm to inches).
4. **Feature engineering:** six new columns (see below).
5. **EDA:** 10 charts.
6. **Business questions, insights, recommendations and limitations.**

## Dataset Overview
| Item | Value |
|---|---|
| Pages scraped | 20 |
| Raw dataset | 580 rows x 14 columns (`flipkart_smartphones_raw.csv`) |
| Rows with no RAM or display | 116 (100 numbered promotional cards, 16 real phone rows) |
| Non-smartphone rows removed | 157 (missing specs and keypad phones) |
| Duplicate listings removed | 218 |
| Cleaned dataset | 205 rows x 24 columns (`flipkart_smartphones_cleaned.csv`) |
| Brands | 18 (12 brands with 5 or more phones) |

**Raw columns:** name, rating, ratings_count, reviews_count, ram, storage, display, rear_camera, front_camera, battery, price, original_price, discount, link.

## Data Cleaning (regex tasks)
- Price: remove the rupee sign and commas (`[₹,]`).
- RAM and storage: extract `(\d+ (?:GB|MB)) RAM` and `(\d+ (?:GB|MB|TB)) ROM`, then convert to GB.
- Battery: extract `(\d+) mAh`.
- Rear camera: extract the main camera MP with `^([\d.]+)MP` and count the cameras.
- Brand, model and colour from the name (`^(\S+)`, removing the bracket part, `\(([^,]+),`).
- Missing discount filled with 0 (no original price shown means no discount); missing ratings left blank.
- Display values above 10 were in cm (4 Samsung A07 rows) and were converted to inches.

## Feature Engineering
| New column | Meaning |
|---|---|
| `price_category` | Budget (below 15,000), Mid-range (15,000 to 25,000), Upper-mid (25,000 to 40,000), Premium (above 40,000) |
| `battery_category` | Standard (5,000 mAh or less), Large (5,001 to 6,000), Very large (above 6,000) |
| `storage_category` | 64 GB or less, 128 GB, 256 GB, 512 GB or more |
| `ram_per_10k` | RAM in GB per Rs 10,000 (value for money) |
| `discount_amount` | Original price minus selling price |
| `on_discount` | Yes or No |

Price segments: Mid-range 80, Upper-mid 57, Budget 36, Premium 32 phones.

## Exploratory Data Analysis
| | |
|---|---|
| ![Price distribution](charts/01_price_distribution.png) | ![Phones per brand](charts/02_brand_count.png) |
| ![Price segments](charts/03_price_segment.png) | ![Average price by brand](charts/04_avg_price_brand.png) |
| ![Price by RAM](charts/05_ram_vs_price.png) | ![Discount by brand](charts/06_discount_brand.png) |
| ![Rating by segment](charts/07_rating_segment.png) | ![Battery vs price](charts/08_battery_vs_price.png) |
| ![Correlation heatmap](charts/09_correlation_heatmap.png) | ![Brand and RAM](charts/10_brand_ram_price.png) |

## Key Insights
1. About 67% of phones are priced between Rs 15,000 and Rs 40,000; the price peak is near Rs 18,000.
2. Samsung has the most listings (42, variants counted separately), followed by Redmi (23), OnePlus (21) and Realme (19).
3. Price depends mainly on RAM (correlation 0.82) and storage (0.77); battery (0.14) and discount (-0.11) are barely linked to price.
4. Going from 128 GB to 256 GB almost doubles the average price (Rs 23,685 to Rs 46,895).
5. 94.1% of phones show a discount, averaging 28.0%.
6. Discount strategies differ: Motorola 37.7%, Vivo 35.8% and Poco 35.7% against OnePlus 16.0%.
7. Average rating rises from 4.08 (Budget) to 4.50 (Premium); the Samsung Galaxy S25 series and Nothing Phone are top rated at 4.6.
8. Battery size is almost unrelated to price; half of all phones (102 of 205) have a battery above 6,000 mAh.

The full list of 10 business questions with answers, and the 5 recommendations, is in `Business_Questions_Insights_Recommendations.md` and inside the notebook.

## Limitations
- Snapshot of the first 20 search pages on the scraping day, not actual sales.
- 16 real phone rows (including Apple iPhones, which show no RAM) were removed because RAM was missing, so Apple is not in the data.
- Colour and seller variants with different prices are counted separately, so 205 means 205 listings, not 205 models.
- The discount is the percentage shown by Flipkart against the listed original price.

## Project Structure
```
Flipkart_Smartphone_Market_Analysis/
├── Flipkart_Smartphone_Market_Analysis_Final_Project.ipynb
├── flipkart_smartphones_raw.csv
├── flipkart_smartphones_cleaned.csv
├── Business_Questions_Insights_Recommendations.md
├── README.md
└── charts/   (10 chart images)
```

## How to Run
```bash
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn jupyter
jupyter notebook Flipkart_Smartphone_Market_Analysis_Final_Project.ipynb
```
Run the cells from top to bottom (**Kernel → Restart & Run All**). The scraping cells in section 1 download live pages from Flipkart and take about two minutes, so the phones they show can differ slightly from the original run. The analysis in sections 2 to 8 uses the saved `flipkart_smartphones_raw.csv`, and the scraping cell never overwrites that file, so the results stay the same.

## Future Improvements
Add Apple and other websites, track prices over time, and add sales data to measure real demand.

## Author
`Mulle Vyshnavi` | Innomatics Research Labs | LinkedIn: `https://www.linkedin.com/in/vyshnavi-mulle/`
