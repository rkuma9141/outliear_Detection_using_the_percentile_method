# Outlier Detection using the Percentile Method

## Introduction
Outliers are unusual data points that differ significantly from other observations.  
Detecting and handling outliers is an important preprocessing step in **Machine Learning** because they can:
- Skew statistical measures (mean, variance, etc.)
- Negatively affect model performance
- Lead to incorrect conclusions

The **Percentile Method** is one of the simplest ways to detect outliers.

---

## Steps of Percentile Method

1. **Choose Percentile Range**  
   - Commonly, the **5th percentile** and **95th percentile** (or **1st and 99th**) are used.  
   - This creates a range of "acceptable" values.

2. **Calculate Percentile Thresholds**  
   - For a dataset, compute the lower threshold (`lower_bound`) and upper threshold (`upper_bound`).

   Example:

