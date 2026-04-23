# 🛒 BigBasket Products — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-4C72B0)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> **An end-to-end Exploratory Data Analysis of 27,000+ products listed on BigBasket — India's largest online grocery supermarket — uncovering pricing patterns, discount strategies, brand competition, and category-level insights.**

---

## 📌 Project Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the BigBasket Products dataset — a rich catalogue of over **27,555 grocery and lifestyle products** across 11 major categories and 90 sub-categories, spanning **2,313 unique brands**.

The analysis is structured to answer real business questions a **Category Manager**, **Pricing Analyst**, or **E-Commerce Data Analyst** at BigBasket would investigate:

- Which categories and brands dominate the platform?
- Where are the biggest discounts, and who offers them?
- What does the pricing distribution look like across segments?
- How do customer ratings vary by category, brand, and price tier?
- Which sub-categories are underserved or over-saturated?

---

## 🎯 Objectives

| # | Objective |
|---|-----------|
| 1 | Understand the **product catalogue structure** — categories, sub-categories, brands |
| 2 | Analyse **pricing patterns** — sale price vs market price distributions |
| 3 | Identify **discount strategies** — which categories/brands discount the most |
| 4 | Explore **customer ratings** — distribution, nulls, and what drives high scores |
| 5 | Find **brand-level insights** — top brands by listing count, avg price, avg rating |
| 6 | Detect **outliers** in pricing and ratings |
| 7 | Surface **actionable business recommendations** from the data |

---

## 📂 Repository Structure

```
bigbasket-eda/
│
├── 📓 notebooks/
│   └── BigBasket_eda.ipynb          # Main analysis notebook (fully documented)
│
├── 📊 output/                       # All charts saved here
│   ├── top_brands_by_listing.png
│   ├── category_distribution.png
│   ├── rating_distribution.png
│   ├── price_distribution.png
│   ├── top_brands_by_price.png
│   ├── price_vs_ratings.png
│   ├── sales_price.png
│   ├── best_seller.png
│   └── Visualization_of_every_numeric_value.png
│
├── 🗃️ data/
│   └── BigBasket_Products.csv       # Raw dataset (download link below)
│
├── 📋 requirements.txt
├── 🚫 .gitignore
└── 📖 README.md
```

---

## 🗃️ Dataset Description

| Field | Description |
|-------|-------------|
| `index` | Row identifier |
| `product` | Full product name |
| `category` | Top-level category (11 unique) |
| `sub_category` | Sub-category (90 unique) |
| `brand` | Brand name (2,313 unique) |
| `sale_price` | Discounted / current selling price (₹) |
| `market_price` | Original MRP — Maximum Retail Price (₹) |
| `type` | Product type / variant tag |
| `rating` | Customer rating (1.0 – 5.0) |
| `description` | Full product description text |

### 📐 Quick Stats

| Metric | Value |
|--------|-------|
| Total Products | 27,555 |
| Categories | 11 |
| Sub-categories | 90 |
| Unique Brands | 2,313 |
| Avg Sale Price | ₹322.51 |
| Avg Market Price | ₹382.06 |
| Avg Discount | ~11.8% |
| Max Discount | 83.7% |
| Avg Rating | 3.94 / 5.0 |
| Missing Ratings | ~31.3% |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python 3.9+** | Core language |
| **Pandas** | Data loading, cleaning, aggregation |
| **NumPy** | Numerical operations, derived metrics |
| **Matplotlib** | Base plotting |
| **Seaborn** | Statistical visualizations |
| **Jupyter Notebook** | Interactive analysis environment |

---

## 📊 Analysis Sections

```
1.  Introduction & Setup
2.  Data Loading
3.  Data Cleaning
      - Handling missing values (rating: 31.3%, description: 0.4%)
      - Stripping whitespace in brand names
      - Engineering: discount_pct, price_tier, discount_flag
4.  Univariate Analysis
      - Category & sub-category distribution
      - Price distributions (sale vs market)
      - Rating distribution
5.  Bivariate Analysis
      - Discount % by category
      - Rating vs price tier
      - Brand count per category
6.  Brand Analysis
      - Top 20 brands by listing count
      - Top brands by avg rating
      - Premium vs budget brand segmentation
7.  Pricing & Discount Analysis
      - Price tier bucketing (Budget / Mid-range / Premium / Luxury)
      - Most discounted categories and sub-categories
      - Products with 0% discount vs deep discount
8.  Rating Analysis
      - Missing rating patterns by category
      - Rating distribution by category and brand
      - Low-rated product clusters
9.  Text Feature — Description
      - Description length distribution
      - Products with missing descriptions
10. Key Insights & Business Recommendations
```

---

## 💡 Key Insights

### 🏷️ Catalogue Composition
- **Beauty & Hygiene** is the largest category with **7,867 products (~28.5%)**, followed by Gourmet & World Food (4,690) and Kitchen, Garden & Pets (3,580).
- The catalogue is heavily skewed toward personal care and specialty food — a clear strategic positioning for BigBasket beyond just groceries.
- **90 sub-categories** under 11 parent categories indicates a deep, granular taxonomy designed for precise search and filtering.

### 💰 Pricing & Discounts
- Median sale price is **₹190**, but the distribution is heavily right-skewed with products priced up to **₹12,500**.
- Average discount across all products is **~11.8%**, but the top quartile of discounted products sees **>20% off MRP**.
- Maximum observed discount is **83.7%** — deep discounting concentrated in Cleaning & Household and Snacks categories.
- **~50% of products carry zero discount** — sold at full MRP, signalling strong price integrity in certain categories.

### ⭐ Customer Ratings
- Average rating of **3.94 / 5.0** reflects strong overall customer satisfaction.
- **31.3% of products have no rating** — likely newer or low-traffic listings that need a promotional push or review incentive.
- Fresh categories (Eggs, Meat & Fish / Fruits & Vegetables) tend to score higher — areas where BigBasket differentiates on quality.

### 🏢 Brand Landscape
- **2,313 unique brands** signal a long-tail catalogue strategy with low concentration risk.
- Premium brands (market price > ₹500) cluster in Beauty & Hygiene and Gourmet segments.
- A small set of top-10 brands accounts for a disproportionate share of total listings — Pareto principle at play.

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
https://github.com/veer-bajpai/BigBasket-Exploratory-Data-Analysis-EDA-
```

### 2. Add the Dataset
Place `BigBasket_Products.csv` inside the `data/` folder.

> 📥 **Download:** [BigBasket Products on Kaggle](https://www.kaggle.com/datasets/surajjha101/bigbasket-entire-product-list-28k-datapoints)

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the Notebook
```bash
jupyter notebook notebooks/bigbasket_eda.ipynb
```

Run all cells via `Kernel → Restart & Run All`.

---

## 📦 requirements.txt

```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
jupyter>=1.0.0
notebook>=7.0.0
```

---

## 🔮 Potential Next Steps

| Extension | Description |
|-----------|-------------|
| 🤖 **Price Prediction** | Predict sale price from category, brand, rating, and description features |
| 📝 **NLP on Descriptions** | Topic modelling / keyword clustering to auto-tag or summarise products |
| 📊 **Discount Optimisation** | Build a model to recommend optimal discount % per category |
| 🔍 **Anomaly Detection** | Flag products with suspicious ratings or extreme discount outliers |
| 📈 **Time-Series Pricing** | Track price changes over snapshots if historical data is available |

---

## 📄 License

This project is licensed under the **MIT License**.  
Dataset sourced from [Kaggle](https://www.kaggle.com/datasets/surajjha101/bigbasket-entire-product-list-28k-datapoints) for educational and portfolio purposes.

---

## 🙋 Author

**Veer Bajpai**
Data Engineer | Data Analyst | Python & SQL

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/veer-bajpai/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/veer-bajpai)

---

> ⭐ *If you found this project useful or insightful, consider giving it a star — it helps others discover it too.*

Built as a professional data analytics portfolio project.  
*Feel free to fork, star ⭐, or raise issues for improvements.*
