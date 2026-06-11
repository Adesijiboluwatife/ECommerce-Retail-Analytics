# ECommerce-Retail-Analytics
## 📌 Project Overview
This project establishes a robust end-to-end data engineering and analytics pipeline using Python to process, clean, and analyze over **500,000 rows** of raw transactional retail data. By isolating valid sales from operational noise, backend adjustments, and system glitches, this pipeline uncovers a clean baseline revenue footprint, identifies high-value wholesale customer segments, and maps retail purchase velocity.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn (Custom "Digital Electric" High-Contrast Palette)
* **Environment:** Google Colab / Jupyter Notebooks

---

## ⚡ The Data Rescue: Technical Challenges & Solutions

Raw transactional data is notoriously messy. Below are the key engineering hurdles overcome in this pipeline:

1. **Byte Order Mark (`ï»¿`) Corruption:** The primary key column header was corrupted by system encoding artifacts upon import. 
   * *Solution:* Programmatically scrubbed and renamed the column to a clean string format (`InvoiceNo`).
2. **Artificial Metric Inflation:** The dataset contained **5,268 exact duplicate records** caused by transactional double-posting. 
   * *Solution:* Dropped all duplicate rows to prevent skewed financial calculations.
3. **Extreme Outlier Anomalies:** Initial descriptive statistics revealed impossible negative values (Minimum Quantity: `-80,995`; Minimum UnitPrice: `-$11,062.06`) representing order cancellations and backend accounting errors.
   * *Solution:* Built strict conditional boolean masks (`Quantity > 0` and `UnitPrice > 0`) to isolate pure, positive sales transactions—resulting in a pristine dataset of **524,878 operational rows**.
4. **Excel Alignment & Type Mismatch:** Excel’s default engine misidentified purely numeric stock codes (e.g., `71053`) as integers while treating alphanumeric codes as text, creating broken visual alignments.
   * *Solution:* Explicitly cast the `StockCode` column into standard strings and stripped hidden trailing/leading spaces to force uniform layout rendering.

---

## 📊 Key Analytical Findings & Business Insights

By engineering a new feature, `TotalCost` ($Quantity \times UnitPrice$), the pipeline extracted business-critical metrics:

* **Severe Market Concentration:** Out of the global distribution footprint, the **United Kingdom single-handedly drove over $9 Million** in revenue, completely outscaling top international markets like the Netherlands ($285K$) and EIRE ($283K$).
* **The VIP Whale Dynamic:** Customer segmentation queries isolated a tiny cluster of high-volume wholesale buyers driving outsized revenue. A single account (`CustomerID: 14646.0`) contributed **$280,206.02** in purchases alone.
* **Q4 Revenue Peak:** High-velocity time-series tracking confirmed that transaction density heavily concentrated in **November 2011**, soaring to an explosive single-month record of **$1,503,866.78** due to holiday inventory stocking.

---

## 📈 Visualizations
The project features 5 vibrant, modern data visualizations using a high-contrast **"Digital Electric"** palette (Neon Pink, Bright Teal, and Electric Blue) tracking:
1. Top 5 Best-Selling Products by Quantity
2. Top 5 International Markets by Revenue
3. Monthly Total Revenue Growth Trend (Line Chart)
4. Top 5 Highest-Spending VIP Customers
5. Distribution of Product Unit Prices

## 🚀 How to Run the Project
1. Clone this repository.
2. Ensure you have `pandas`, `seaborn`, and `matplotlib` installed.
3. Run the notebook cell-by-cell to witness the transformation from raw logs to clean business dashboards!
