# Bakehouse Customer Segmentation

An end-to-end machine learning project analyzing customer behavior and creating actionable customer segments using clustering algorithms on bakehouse franchise data.

## Project Overview

This project performs customer segmentation analysis for a bakehouse franchise business to:
- Identify distinct customer groups based on purchasing behavior
- Create detailed customer personas for targeted marketing
- Provide actionable insights for business strategy
- Demonstrate end-to-end ML workflow from data exploration to deployment

**Key Techniques:** RFM Analysis, K-Means Clustering, Hierarchical Clustering, PCA

## Dataset

**Source:** Databricks Sample Datasets (`samples.bakehouse` schema)

The dataset includes:
- **sales_customers**: Customer demographics (10K+ customers)
- **sales_transactions**: Purchase history with timestamps, products, and prices
- **sales_franchises**: Store location and characteristics
- **media_customer_reviews**: Customer feedback

**Features Used:**
- Recency: Days since last purchase
- Frequency: Number of transactions
- Monetary: Total spending
- Geographic location, product preferences, purchase patterns

## 🚀 Getting Started

### Prerequisites
- Databricks workspace account
- Access to `samples.bakehouse` dataset
- Python 3.9+

### Installation

1. Clone this repository:
```bash
git clone https://github.com/HariharaBharathy/bakehouse-customer-segmentation.git

pip install -r requirements.txt


## 🛠️ Technologies Used

- **Platform:** Databricks
- **Languages:** Python, SQL
- **Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, Plotly
- **ML Tracking:** MLflow
- **Version Control:** Git/GitHub

## 👤 Author

**Harihara Bharathy**
- GitHub: [@HariharaBharathy](https://github.com/HariharaBharathy)
- Email: hariharabharathy@gmail.com

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.