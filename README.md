# Customer Segmentation Model 🎯

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-green.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

A **customer segmentation solution** using machine learning to help businesses identify and target specific customer groups. This project analyzes retail transaction data to discover customer segments, enabling data-driven marketing decisions and improved customer retention.

## Business Problem

Retailers often struggle to understand their diverse customer base. Without clear segmentation:
- Marketing budgets are wasted on one-size-fits-all campaigns
- High-value customers don't receive the attention they deserve
- At-risk customers churn before intervention

**This solution identifies 4 distinct customer segments**, allowing businesses to tailor their approach to each group.

## Key Results

| Metric | Value |
|--------|-------|
| Customers Analyzed | 4,338 |
| Total Revenue | £8.9M |
| Segments Identified | 4 |

### Customer Segments Discovered

| Segment | % of Customers | % of Revenue | Recommended Action |
|---------|---------------|--------------|-------------------|
| **Champions** | 16% | 65% | VIP treatment, exclusive offers |
| **Potential Loyalists** | 27% | 24% | Loyalty programs, upselling |
| **Recent Shoppers** | 19% | 5% | Welcome series, onboarding |
| **Lost/Hibernating** | 37% | 6% | Win-back campaigns, surveys |

> **Key Insight:** 16% of customers (Champions) generate 65% of revenue — focus retention efforts here.

## Dataset

**UCI Online Retail Dataset**
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Online+Retail)
- **Records:** 541,909 transactions from a UK online retailer
- **Period:** December 2010 - December 2011

## How It Works

### 1. RFM Analysis
Customers are scored on three dimensions:
- **Recency:** How recently did they purchase?
- **Frequency:** How often do they buy?
- **Monetary:** How much do they spend?

### 2. Machine Learning Clustering
Multiple algorithms tested to find the best fit:
- K-Means (selected as best performer)
- Hierarchical Clustering
- DBSCAN
- Gaussian Mixture Models

### 3. Segment Profiling
Each cluster is analyzed and translated into actionable business segments with clear marketing strategies.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/bluedays/customer-segmentation.git
cd customer-segmentation

# Install dependencies
pip install -r requirements.txt

# Run the analysis
jupyter notebook Customer_Segmentation_Portfolio.ipynb
```

## Using the Prediction Tool

Classify new customers into segments:

```python
# Example: Classify a new customer
new_customer = {
    'Recency': 5,      # Days since last purchase
    'Frequency': 25,   # Number of orders
    'Monetary': 5000   # Total spending (£)
}

segment = pipeline.predict_with_details(new_customer)
# Output: "Champions"
```

## Project Structure

```
customer-segmentation/
├── Customer_Segmentation_Portfolio.ipynb   # Main analysis
├── README.md                               # This file
├── requirements.txt                        # Dependencies
├── data/
│   ├── raw/                               # Original data
│   └── processed/                         # Segmented output
├── docs/                                  # Documentation
└── models/                                # Saved models
```

## Business Applications

✅ **Personalized Marketing** — Send the right message to the right customer  
✅ **Budget Optimization** — Allocate marketing spend by segment value  
✅ **Churn Prevention** — Identify at-risk customers before they leave  
✅ **Customer Journey** — Track progression between segments over time  

## Technologies Used

- **Python** — pandas, numpy, scikit-learn
- **Visualization** — matplotlib, seaborn
- **Notebook** — Jupyter

## Author

**Dereje Danie Meja**

- GitHub: [@bluedays](https://github.com/bluedays)
## License

MIT License — see [LICENSE](LICENSE) for details.

---

⭐ Found this useful? Give it a star!
