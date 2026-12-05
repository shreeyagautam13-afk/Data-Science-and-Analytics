# Short notes on Normalization and standardization
# Normalization and Standardization

## 1. Normalization

Normalization is a data preprocessing technique used to scale numerical values into a specific range, usually between 0 and 1. It helps prevent features with larger values from dominating features with smaller values.

**Types of Normalization:**

1. **Min-Max Normalization:** Scales data into a fixed range, usually 0 to 1.
2. **Decimal Scaling Normalization:** Scales values by moving the decimal point based on the maximum absolute value.
3. **Max Absolute Scaling:** Divides each value by the maximum absolute value, keeping the range between -1 and 1.

**Example:** Converting student marks from a range of 0–100 into a range of 0–1.

## 2. Standardization

Standardization is a data preprocessing technique that transforms numerical data so that it has a mean of 0 and a standard deviation of 1. It helps bring different features to a comparable scale.

**Types of Standardization:**

1. **Z-Score Standardization:** Transforms data using its mean and standard deviation.
2. **Robust Scaling:** Uses the median and interquartile range (IQR), making it less affected by outliers.
3. **Mean Normalization:** Subtracts the mean from each value and divides by the range of the data.

**Example:** Transforming students' marks into values that show how far each student's marks are from the class average.

## 3. Difference Between Normalization and Standardization

| Normalization | Standardization |
|---|---|
| Scales data into a fixed range. | Transforms data based on mean and standard deviation. |
| Usually ranges from 0 to 1. | Has a mean of 0 and standard deviation of 1 (for Z-score). |
| Useful when a fixed range is required. | Useful when data follows different scales or contains varying distributions. |
| Can be sensitive to outliers. | Z-score is also affected by outliers, while Robust Scaling is less sensitive. |

**Conclusion:** Both normalization and standardization are important data preprocessing techniques. They help improve data consistency and make machine learning algorithms work more effectively.
