# Methodology — FreshMart Customer Segmentation

## Scope
Exploratory, descriptive segmentation of transactional customers. The analysis identifies behavioral groups; it does not establish causal relationships.

## Data quality
Inspect schema, data types, missing values, duplicates, and date validity. Review cancellation records using the dataset's invoice convention. Preserve raw data. Investigate zero or negative values; do not remove them without evidence. Avoid removing customers solely because they are statistical outliers.

## Exploratory analysis
Review distributions, percentiles, extreme values, temporal trends, and relationships between numeric variables.

## RFM
- **Recency:** days since the customer's latest purchase.
- **Frequency:** number of distinct purchase invoices.
- **Monetary:** total purchase amount by customer.

Define the reference date transparently and keep decisions reproducible.

## Modeling
Compare candidate clustering settings and transformations. Scale features because their units and magnitudes differ. Select a solution using multiple metrics, interpretability, and segment usefulness—not one score.

## Evaluation
Silhouette, Davies–Bouldin, and Calinski–Harabasz are complementary diagnostics. They do not prove business value or stability.

## Segment profiling
Describe clusters using RFM distributions and customer counts. Cluster labels are identifiers; descriptive names should be assigned only after interpreting profiles.

## Business recommendations
For each segment, connect evidence to interpretation, proposed action, KPI, and caveat.

## Limitations
Document observation window, feature limitations, sensitivity to modeling choices, and need to validate actions.
