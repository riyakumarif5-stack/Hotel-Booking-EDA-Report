# Hotel-Booking-EDA-Report
End-to-end hotel booking EDA in Python (Pandas/Matplotlib/Seaborn) with an executive-ready report on cancellation risk, pricing, and revenue.
# 🏨 Executive Hotel Booking — Exploratory Data Analysis

End-to-end EDA of a large hotel booking dataset, turning raw reservation data into an executive-ready report on cancellation risk, pricing, and revenue performance.

> **Headline finding:** 72.2% of bookings are canceled or result in a no-show, putting an estimated **$9.59M of $13.37M** in booked revenue at risk.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-EDA-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Methodology](#methodology)
- [Sample Visualizations](#sample-visualizations)
- [Key Business Insights](#key-business-insights)
- [Recommendations](#recommendations)
- [How to Run](#how-to-run)
- [Tech Stack](#tech-stack)
- [Limitations](#limitations)
- [License](#license)

---

## Overview

This project analyzes **25,180 hotel booking records** across City and Resort hotels in 10 global destinations to uncover the business drivers of cancellation, pricing, and revenue performance. It follows a full data science workflow — data quality assessment, cleaning, univariate/bivariate/group-wise/correlation analysis, visualization, and business storytelling — and produces both a reproducible notebook and a polished executive report.

## Repository Structure

```
.
├── Hotel_Booking_EDA_Notebook.ipynb          # Full reproducible analysis (Jupyter/Colab)
├── Hotel_Booking_Executive_EDA_Report.docx   # Executive-ready written report
├── clean_hotel_bookings.csv                  # Cleaned, analysis-ready dataset (25,000 x 43)
├── Day15_Executive_Hotel_Booking_EDA_Dataset.csv  # Original raw dataset (25,180 x 35)
├── assets/                                   # Chart images used in this README
├── README.md
└── DESCRIPTION.md
```

## Methodology

1. **Understand the dataset** — structure, field types, and business meaning of each column.
2. **Assess data quality** — missing values, duplicate records, inconsistent categorical labels, incorrect data types, invalid values, and outliers.
3. **Clean & preprocess** — business-logic-driven fixes (deduplication, standardized categories, datetime conversion, targeted imputation, IQR-based outlier capping) rather than blanket deletion.
4. **Analyze** — univariate distributions, bivariate relationships, group-wise breakdowns, and a correlation matrix across 17 numeric features.
5. **Visualize** — 12 Matplotlib/Seaborn charts covering cancellation, pricing, seasonality, and revenue.
6. **Synthesize** — key business insights and prioritized, actionable recommendations.

## Sample Visualizations

| Cancellation by Hotel Type | Cancellation by Lead-Time Bucket |
|:---:|:---:|
| ![Cancellation by hotel type](assets/01_cancel_by_hotel.png) | ![Cancellation by lead time](assets/08_leadbucket_cancel.png) |

| Cancellation by Deposit Type | Correlation Heatmap |
|:---:|:---:|
| ![Cancellation by deposit type](assets/07_deposit_cancel.png) | ![Correlation heatmap](assets/06_corr_heatmap.png) |

## Key Business Insights

1. **Cancellations are the dominant business problem.** 72.2% of all bookings are ultimately canceled or a no-show — not an edge case, but the modal outcome.
2. **Lead time is the strongest predictor of cancellation** (r ≈ 0.34). Bookings made 6–12 months ahead cancel 85.8% of the time vs. 43.2% for bookings made within a week.
3. **Non-Refundable bookings cancel the most (93.0%)** — counter to the policy's intent, and worth investigating as a possible process or data issue.
4. **Online TA is the largest and riskiest channel** (75.1% cancellation), while Corporate bookings are the most reliable (67.5%).
5. **City-centre business destinations churn more** (London, Dubai, Barcelona) than leisure destinations (Goa, Phuket); City Hotels overall cancel more than Resort Hotels.

## Recommendations

1. Redesign the deposit/cancellation policy and investigate the Non-Refundable anomaly.
2. Build lead-time-based overbooking and forecasting models.
3. Rebalance channel mix toward Corporate and Direct bookings.
4. Deploy lead-time-triggered confirmation campaigns (90/30/7-day reminders).
5. Prioritize retention programs at high-risk properties (City Hotels, London/Dubai/Barcelona).
6. Fix upstream data capture (standardized categories, enforced unique Booking_IDs, required location fields).
7. Track ADR by channel alongside cancellation rate in commercial reviews.

## How to Run

```bash
git clone <this-repo-url>
cd <repo-folder>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Hotel_Booking_EDA_Notebook.ipynb
```

Or open `Hotel_Booking_EDA_Notebook.ipynb` directly in **Google Colab** and upload `Day15_Executive_Hotel_Booking_EDA_Dataset.csv` when prompted (update `RAW_PATH` in the first code cell if your file lives elsewhere, e.g. Google Drive). Run all cells top to bottom.

## Tech Stack

- **Python 3.10**
- **Pandas / NumPy** — data manipulation and cleaning
- **Matplotlib / Seaborn** — visualization
- **Jupyter Notebook** — reproducible analysis
- **python-docx (docx-js)** — executive report generation

## Limitations

- This is a **descriptive** analysis — it surfaces correlations and patterns, not causal proof. Recommendations should be validated with pilots or A/B tests before portfolio-wide rollout.
- Outliers in `ADR`, `Lead_Time_Days`, and `Estimated_Revenue` were capped (not removed) using the IQR method to preserve genuine business signal from extreme-but-valid bookings.
- `Agent_ID` and `Company_ID` nulls represent a valid business state (no agent / not corporate-booked), not missing data, and are preserved as `Has_Agent` / `Has_Company` flags rather than imputed.

## License

This project is released under the [MIT License](LICENSE).
