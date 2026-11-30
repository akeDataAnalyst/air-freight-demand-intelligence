# **Air Freight Demand Intelligence: Trends, Seasonality & Forecasting with DuckDB**

## **Description**

This project transforms official U.S. Bureau of Transportation Statistics (BTS) T-100 Domestic Segment data into a clean, reliable freight demand dataset. Using DuckDB for dimensional modeling and advanced SQL, together with Python for forecasting, the project identifies where air freight volumes are growing or declining, quantifies seasonality, and produces planning-oriented insights.

The analytical approach emphasizes reproducibility, KPI discipline, and clear business recommendations — skills directly relevant to a Data Analyst role in the air cargo industry.

**Standard Dataset Used**
- BTS T-100 Domestic Segment (All Carriers)
- Monthly segment-level data including freight, mail, departures, carrier, airports, aircraft type, and service class
- Scope: 2022 – 2024

---

## **Problem**

Cargo and network planning teams need clear answers to critical questions:

- Where is freight demand growing or shrinking?
- Is growth driven by more flights or higher freight per departure?
- Which airports show strong seasonal peaks?
- How reliable are future volume expectations?

Without consistent data transformation, standardized KPIs, and transparent forecasting, different reports can produce conflicting answers and weak planning decisions.

**Key Analytical Question**  
*Which airports and traffic segments show material changes in freight demand, and what monthly planning adjustments should management investigate?*

---

## **Solution**

1. **Ingest & Standardize**  
   Built a reproducible Python pipeline that loads raw T-100 files, standardizes types and column names, and stores curated data in Parquet while preserving data lineage.

2. **Dimensional Model in DuckDB**  
   Created a clean analytical model with:
   - `fact_monthly_segment`
   - `dim_airport`, `dim_carrier`, `dim_month`
   - Reporting views for airport performance, growth, seasonality, routes, and carrier share

3. **Advanced SQL Analytics**  
   Developed production-style SQL using CTEs, window functions, LAG (for Year-over-Year growth), and proper handling of zero/missing periods.

4. **Demand Forecasting**  
   For selected high-volume airports:
   - Built complete monthly time series
   - Established a Seasonal Naive baseline
   - Compared with Holt-Winters Exponential Smoothing
   - Evaluated performance using MAE and WAPE

5. **Planning Insights**  
   Translated analytical findings into clear, evidence-based recommendations focused on volume trends, seasonality, concentration risk, and forecast confidence.

---

## **Tech Stack**

- **Python** – Data ingestion, validation, forecasting, and orchestration
- **Jupyter Notebooks** – Analysis and narrative
- **DuckDB** – SQL transformations, dimensional modeling, and KPI views
- **pandas + PyArrow** – Data handling and Parquet storage
- **statsmodels** – Seasonal Naive and Exponential Smoothing models
- **Matplotlib / Seaborn** – Visualizations

---

## **Recommendations**

- Prioritize capacity monitoring and planning resources on major cargo hubs (**ANC, MEM, SDF, CVG, LAX, IND**).
- Review medium-term resource readiness at airports showing strong growth (especially **MIA** and **ANC**).
- Account for stronger seasonality at airports such as **MIA, ONT, PHL, and RFD**.
- Use **airport-specific forecasting models** rather than a single method across the network.
- Monitor concentration risk arising from heavy dependence on a small number of hubs and routes.
- Treat this analysis as demand intelligence only — internal operational data (dwell time, productivity, staffing) is required before making detailed operational decisions.

---

## **Developed by Aklilu Abera | Data Anayst**