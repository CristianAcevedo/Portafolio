# FreshMart — Customer Segmentation

> **Portfolio case study | Data Analytics · Customer Behavior · Unsupervised Machine Learning**

## Business context
Retail businesses serve customers with different purchasing patterns. This project explores transactional data to identify behavioral groups and translate findings into potential retention, loyalty, and engagement strategies.

## Business question
**Can purchasing behavior be summarized into meaningful segments that help FreshMart understand its customers and identify opportunities for retention and engagement?**

## Objectives
- Assess and prepare transactional data.
- Explore patterns, distributions, relationships, and trends.
- Build customer-level **RFM** features (Recency, Frequency, Monetary).
- Apply unsupervised clustering and compare candidate solutions.
- Profile segments and formulate evidence-based recommendations.

## Workflow
1. Data loading & quality assessment
2. Exploratory data analysis (EDA)
3. RFM feature engineering
4. Feature transformations and scaling
5. Clustering model selection
6. Model evaluation
7. Segment profiling & visualization
8. Business insights and recommendations

## Dataset
The source file `Retail_Invoices.xlsx` contains invoice-level data including invoice ID, date, customer ID, quantity, invoice amount, and stock-code information. See `data/README.md` for instructions.

## Tools
Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## Results
_To be completed after the notebook is executed and model selection is validated._
- Selected clustering approach:
- Number of segments:
- Main insight:
- Business implication:

## Repository structure
```text
.
├── README.md
├── data/README.md
├── notebooks/
├── reports/
│   ├── executive_summary.md
│   ├── methodology.md
│   └── segment_profiles.md
├── images/
├── requirements.txt
└── .gitignore
```

## Reproduce
1. Place `Retail_Invoices.xlsx` in the project root (or update the notebook path).
2. Install: `pip install -r requirements.txt`
3. Run `jupyter notebook`
4. Execute the notebook from top to bottom.

## Recommendations
Recommendations will be tied to validated segment profiles, not assumed in advance.

## Limitations
- Transactions alone do not explain customer motivations or demographics.
- RFM depends on the observation window and reference date.
- Clustering is sensitive to features, transformations, scaling, and parameters.
- Recommendations are hypotheses; business impact requires validation.

## Author
Portfolio project demonstrating data preparation, exploratory analysis, customer segmentation, evaluation, and business interpretation.
