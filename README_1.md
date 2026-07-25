# Capstone Project: What Drives a House's Value?

A complete end-to-end statistical analysis of residential property prices, completed as the Week 8 Capstone for **The Developers Arena** internship program.

## Business Problem

What factors most influence a house's sale price, and can we build a statistical model to estimate value based on those factors?

**Objectives:**
- Identify which features (size, location, age, etc.) most strongly affect price
- Quantify those relationships statistically
- Build a simple predictive model for home value

**Success Metrics:**
- A regression model with a meaningfully high R-squared
- Statistically significant relationships (p < 0.05) identified for at least 2-3 key features

## Dataset

`house_price.csv` — 300 property records, 8 columns, tab-separated.

| Column | Type | Description |
|--------|------|--------------|
| Property_ID | Text | Unique identifier per property |
| Area | Numeric | Property size |
| Bedrooms | Numeric | Number of bedrooms |
| Bathrooms | Numeric | Number of bathrooms |
| Age | Numeric | Age of the property (years) |
| Location | Category | Rural / Suburb / City Center |
| Property_Type | Category | House / Villa / Apartment |
| Price | Numeric | Sale price (target variable) |

Data quality: all 300 rows returned non-null counts across every column — no missing-value cleanup was required.

## Repository Structure

```
├── capstone_analysis.ipynb        # Main notebook - all 5 phases
├── data/
│   ├── raw_data.csv               # Original, unmodified dataset
│   └── cleaned_data.csv           # Post-cleaning dataset used for analysis
├── reports/
│   ├── executive_summary.pdf      # 1-page, non-technical findings
│   └── technical_report.pdf       # Full methodology & results
├── presentation/
│   └── business_presentation.pptx # 10-15 slide stakeholder deck
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

## Setup Instructions

1. Clone this repository
   ```
   git clone https://github.com/yashikaads/[repo-name].git
   ```
2. Install dependencies
   ```
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook
   ```
   jupyter notebook capstone_analysis.ipynb
   ```
4. Run all cells in order — the notebook is organized by phase (see below)

## Methodology

| Phase | Days | Focus | Techniques |
|-------|------|-------|------------|
| 1 | 1-3 | Project Planning | Problem framing, objectives, success metrics |
| 2 | 4-6 | Data Collection & Preparation | Load, inspect (`.info()`, `.shape()`, `.head()`, `.tail()`), check for missing values |
| 3 | 7-9 | Exploratory Data Analysis | Correlation matrix + heatmap, distribution plots, scatter plots, boxplots |
| 4 | 10-12 | Advanced Analysis | Independent t-test, 95% confidence interval, linear regression |
| 5 | 13-14 | Insights & Recommendations | Executive summary, technical report, presentation deck |

## Key Findings

- **Area is the strongest driver of price** — correlation of 0.796, and alone explains **63.4% (R² = 0.634)** of price variation
- **Location has a statistically significant effect** — Suburb vs. Rural price difference: t = 7.264, p = 8.11 × 10⁻¹² (p < 0.001)
- **Average price: ₹24,883,658**, with 95% confidence interval of ₹23,444,651 – ₹26,322,665 (margin of error: ±₹1,439,007)
- **Regression equation:** Price = 7,771.69 × Area + 3,436,118.79 (p = 5.11 × 10⁻⁶⁷)
- Bedrooms show a weak positive correlation (0.202); Bathrooms (-0.030) and Age (-0.131) show negligible-to-weak relationships with price

## Recommendations

- Weight **Area** heavily in any pricing or valuation model — it is the single strongest predictor available
- Apply **location-based pricing adjustments** — the Location effect on price is statistically significant, not incidental
- Treat the current single-variable regression as a baseline — incorporating Location and Property_Type is likely to improve predictive accuracy beyond R² = 0.634
- Investigate further before deprioritizing Bathrooms or Age as pricing factors — their weak correlation here may be specific to this 300-row sample

## Limitations

- Sample size (300 rows) is below the commonly recommended 500+ threshold — results should be interpreted with appropriate caution
- The regression model uses only one predictor (Area); ~36.6% of price variation remains unexplained
- Weak correlations for Bathrooms and Age may reflect this dataset specifically rather than the broader market

## Visualizations

*(Add screenshots of your charts below: correlation heatmap, Location distribution, Property_Type vs. Price scatter, Area vs. Age boxplot, Price bar chart, and the regression fit line)*

## Tech Stack

- Python 3
- pandas, numpy — data handling
- scipy — statistical tests
- matplotlib, seaborn — visualization

## Author

Yashika — The Developers Arena Internship Program
