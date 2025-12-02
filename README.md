# Vendor Performance Data Analytics Project

## 🚀 Project Overview

Efficient inventory and vendor management is essential for retail and wholesale businesses to maximize profitability. Poor inventory turnover, vendor dependency, and inconsistent pricing can lead to significant losses.

This project focuses on analyzing vendor and product performance to provide actionable insights that can help businesses:

* Identify underperforming brands for pricing or promotional adjustments.
* Determine top vendors driving sales and profit.
* Assess inventory turnover and reduce holding costs.
* Understand the impact of bulk purchasing on unit costs.
* Investigate profit differences between high-performing and low-performing vendors.

---

## 📊 Key Insights

Based on the analysis:

* Some vendors showed  **negative gross profit** , highlighting potential losses.
* Freight costs vary significantly, indicating  **logistics inefficiencies** .
* Purchase quantity is highly correlated with sales quantity.
* Items with zero sales point to  **dead stock** .
* Profit margin difference between top and bottom vendors is **statistically insignificant** (t-test confirms no significant difference).

> *Tip: Include a screenshot of your Power BI dashboard or key visualizations here for better clarity.*

---

## 🗂️ Project Structure

<pre class="overflow-visible!" data-start="1811" data-end="2423"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Vendor-Performance-Data-Analytics-Project/
├── data/
│   └── vendor_sales_summary.csv         </span><span># Raw vendor sales data</span><span>
├── notebooks/
│   ├── Exploratory Data Analysis.ipynb  </span><span># Initial data exploration</span><span>
│   └── Vendor Performance Analysis.ipynb </span><span># Detailed vendor analysis</span><span>
├── scripts/
│   ├── get_vendor_summary.py            </span><span># ETL script for vendor summary</span><span>
│   └── ingestion_db.py                  </span><span># Script to load data into SQLite</span><span>
├── dashboard/
│   └── vendor_performance.pbix          </span><span># Power BI dashboard</span><span>
├── reports/
│   └── Vendor Performance Report.pdf    </span><span># Final report with insights</span><span>
└── README.md
</span></span></code></div></div></pre>

---

## 🛠️ Tech Stack

* **Python** → pandas, numpy, matplotlib, seaborn, sqlalchemy
* **SQL (SQLite)** → Analytical data store for vendor information
* **Excel** → Raw data files
* **Jupyter Notebook** → EDA and detailed analysis
* **Power BI** → Dashboard for interactive visualization
* **Logging** → Monitoring ETL processes

---

## 💻 How to Use This Project

1. **Clone the repository**

<pre class="overflow-visible!" data-start="2832" data-end="2976"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span>clone</span><span> https://github.com/Hrutika243/Vendor-Performance-Data-Analytics-Project.git
</span><span>cd</span><span> Vendor-Performance-Data-Analytics-Project
</span></span></code></div></div></pre>

2. **Install dependencies** (if using Python scripts)

<pre class="overflow-visible!" data-start="3034" data-end="3077"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
</span></span></code></div></div></pre>

3. **Run Jupyter Notebooks**

* Open notebooks in `/notebooks` for exploratory data analysis and detailed vendor performance study.

4. **Generate Vendor Summary CSV**

<pre class="overflow-visible!" data-start="3250" data-end="3298"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python scripts/get_vendor_summary.py
</span></span></code></div></div></pre>

5. **View the Power BI Dashboard**

* Open `/dashboard/vendor_performance.pbix` for interactive visual insights.

6. **Review the Final Report**

* Check `/reports/Vendor Performance Report.pdf` for summarized insights.

---

## 📈 Outputs

* **Vendor Performance Summary CSV** → Cleaned and summarized vendor data
* **Power BI Dashboard** → Interactive visualizations for sales, profits, and inventory
* **PDF Report** → Key insights and recommendations for business decision-making
