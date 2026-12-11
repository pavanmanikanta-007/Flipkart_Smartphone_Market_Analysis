# 📱 Flipkart Smartphone Data Analysis

An end-to-end **Data Analytics project** focused on collecting smartphone listing data from Flipkart through web scraping, cleaning and transforming the data, and performing Exploratory Data Analysis (EDA) to discover meaningful business insights.

The project uses **Python, Requests, BeautifulSoup, Pandas, NumPy, Matplotlib and Seaborn** to understand smartphone pricing, specifications, brand performance, customer ratings and discount patterns.

## 📌 Project Overview

E-commerce platforms contain large amounts of product information. Analysing this information can help businesses understand pricing strategies, customer preferences, product positioning and market competition.

In this project, smartphone listing data was scraped from Flipkart and analysed to answer important business questions.

**Project workflow:**

1. Web Scraping
2. Data Collection and Storage
3. Data Exploration
4. Data Cleaning
5. Feature Engineering
6. Exploratory Data Analysis
7. Business Insights and Recommendations

## 🎯 Project Objectives

- Collect smartphone listing data from Flipkart.
- Identify and handle duplicate records and missing values.
- Analyse smartphone pricing across different brands.
- Understand the relationship between smartphone specifications and prices.
- Explore customer ratings, popularity and discount patterns.
- Identify value-for-money smartphones across different price segments.
- Derive actionable business recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | Sending HTTP requests to retrieve webpage content |
| BeautifulSoup | Parsing HTML and extracting product information |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Development and analysis environment |

## 🕸️ Web Scraping

Smartphone listing information was collected from Flipkart using Python's Requests and BeautifulSoup libraries.

**Libraries used:**

- `Requests` – To send HTTP requests and retrieve webpage HTML.
- `BeautifulSoup` – To parse HTML content and extract relevant product information.

The scraped information included:

- Smartphone Brand
- Smartphone Name
- Price
- Discount Percentage
- Star Rating
- Number of Customer Ratings
- RAM
- Storage
- Battery Capacity
- Main Camera
- Front Camera

The collected information was stored in CSV format for further analysis.

## 🧹 Data Cleaning

The initial dataset contained **984 smartphone records**.

During data cleaning, duplicate records and missing values were identified and handled.

| Metric | Result |
|---|---:|
| Initial Records | 984 |
| Duplicate Records Removed | 547 |
| Final Unique Records | 437 |
| Remaining Missing Values | 0 |

**Data cleaning operations:**

- Identified and removed duplicate records.
- Analysed missing values in individual columns.
- Handled missing star ratings.
- Investigated missing prices and filled them using appropriate product information.
- Retrieved missing Apple RAM and battery specifications using model-specific information.
- Handled missing camera specifications using appropriate brand-based and price-based values.
- Corrected invalid storage values.
- Standardized brand names.
- Verified the final dataset for missing and duplicate records.

## ⚙️ Feature Engineering

Created additional features to make the analysis more meaningful.

| Feature | Description |
|---|---|
| Price Segment | Categorized smartphones into Budget, Mid, Upper-Mid and Premium |
| Original Price | Estimated original price using the selling price and discount |
| Discount Amount | Estimated amount saved through discounts |
| Popularity | Categorized smartphones based on customer rating counts |

**Price Segmentation:**

- Budget: Below ₹15,000
- Mid: ₹15,000–₹30,000
- Upper-Mid: ₹30,000–₹60,000
- Premium: ₹60,000 and above

## 📊 Exploratory Data Analysis

Performed univariate, bivariate and multivariate analysis to understand the dataset and identify relationships between different variables.

**1. Univariate Analysis**
- Smartphone price distribution.
- Brand-wise listing distribution.
- Price segment distribution.
- RAM and storage distribution.
- Battery and camera specifications.
- Identification of price outliers.

**2. Bivariate Analysis**
- Brand-wise pricing comparison.
- Price distribution across different price segments.
- RAM vs Price.
- Storage vs Price.
- Battery Capacity vs Price.
- Camera Specifications vs Price.
- Discounts vs Price Segments.
- Customer Ratings vs Discounts.

**3. Multivariate Analysis**
- Correlation heatmap.
- Pairplot analysis.
- Relationships between price, RAM, storage, battery, discounts and ratings.

## 💡 Key Business Insights

**1. Smartphone Market Distribution**

Mid-range smartphones (₹15,000–₹30,000) dominate the dataset, accounting for 203 out of 437 smartphone models.

**2. Brand Market Presence**

Samsung has the highest number of listed models (77), followed by Realme (51) and Redmi (48). Together, these three brands account for approximately 40% of the listings.

**3. RAM and Smartphone Pricing**

RAM has a strong positive correlation with smartphone prices (r ≈ 0.69).

Median prices increase from approximately ₹16,000 for 4 GB RAM smartphones to ₹62,500 for 12 GB RAM smartphones.

**4. Storage and Pricing**

128 GB is the most common storage configuration, appearing in 238 out of 437 smartphones.

Moving from 128 GB to 256 GB is associated with approximately an 81% increase in median price.

**5. Battery Capacity**

Battery capacity has almost no correlation with smartphone prices (r ≈ -0.08).

Upper-Mid smartphones have larger batteries on average than Premium smartphones.

**6. Discount Analysis**

Mid-range smartphones receive the highest average discounts (approximately 24%), whereas Premium smartphones receive approximately 10%.

**7. Customer Ratings**

Apple has the highest average brand rating (4.64 stars), while Poco leads in total customer ratings with approximately 1.05 million ratings.

**8. Price Drivers**

RAM and storage are the two specifications most strongly associated with smartphone prices, with correlation coefficients of approximately 0.69 and 0.66, respectively.

## 📈 Business Recommendations

Based on the analysis:

1. **Focus on the Mid-range Segment:** Businesses should prioritize the ₹15,000–₹30,000 price range because it has the highest number of smartphone listings.

2. **Optimize RAM-based Pricing:** Brands can use RAM configurations to differentiate products and establish appropriate price tiers.

3. **Promote Battery Capacity:** Since battery capacity is not strongly associated with higher prices, brands can use large batteries as a competitive selling point in budget and mid-range segments.

4. **Strategic Discounting:** Businesses can focus discounts on competitive mid-range products rather than applying similar discounts across all price segments.

5. **Improve Product Recommendations:** Platforms can highlight highly rated and value-for-money smartphones to improve customer purchasing decisions.

## 📂 Project Files

The main files used in this project include:

- `EDA_ANALYSIS.ipynb` – Jupyter Notebook containing data exploration, cleaning, feature engineering, visualizations and business insights.
- `actual_data.csv` – Raw scraped smartphone dataset.
- `cleaned_smartphones.csv` – Cleaned dataset.
- `cleaned_data_with_features.csv` – Dataset containing engineered features.

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd <repository-name>
```

**3. Install the required libraries**

```bash
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `EDA_ANALYSIS.ipynb` and execute the cells.

Make sure the required CSV files are available in the expected directory.

## 🔮 Future Improvements

- Develop a smartphone price prediction model using Machine Learning.
- Build an interactive dashboard for exploring smartphone specifications and pricing.
- Automate the data collection process.
- Expand the analysis with additional product and market data.

## 🙏 Acknowledgement

This project was completed as part of my Data Analytics learning journey at **Innomatics Research Labs**.

Special thanks to my trainer and mentors for their guidance and support throughout the project.

---

**If you find this project interesting, feel free to explore the notebook and share your feedback!**

⭐ If you like this project, consider giving the repository a star.
