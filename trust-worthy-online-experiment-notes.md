# Chapter 6: 
[Measuring Metrics Pavel Dmitriev Xian Wu 2016](https://www.exp-platform.com/Documents/2016CIKM_MeasuringMetrics.pdf)

## Normalization:

- **Reduction in Variance:** 
  - Normalization helps in reducing the variance of the data, which directly increases the sensitivity of the metrics. When metrics are normalized, such as dividing queries with clicks by total queries to get the Query Click Rate, the values are bounded within a specific range (0 to 1 in this case). This bounded range reduces the influence of extreme values (outliers) and leads to a more consistent and sensitive measure.
- **Bounded Values:** 
  - Metrics like Queries per Session are more sensitive because the number of queries per session is naturally limited compared to the total number of queries per user, which can grow very large. By focusing on sessions, the metric becomes more stable and sensitive to changes within those smaller, bounded periods.
- **Example:** 
  - "Queries per Session" is more sensitive than "Queries per User" because sessions are smaller and more defined time periods, leading to less variability in the number of queries, thus making it easier to detect changes.

## Truncation:

- **Elimination of Outliers:** 
  - Truncation involves capping the values of a metric to remove extreme values that can distort the analysis. By eliminating these outliers, the overall variance of the metric is reduced, making the metric more sensitive to actual changes in the data.
- **Example:** 
  - The paper mentions capping the "Revenue per User" metric at $10. This means that any revenue amount above $10 is treated as $10. This cap reduces the variance caused by extremely high revenue values and makes it easier to detect smaller changes in user spending patterns.

## Variance Reduction:

- The primary reason these techniques increase sensitivity is that they reduce the noise in the data. High variance metrics are influenced by extreme values and outliers, making it difficult to detect genuine changes or trends. By normalizing or truncating the data, the variance is reduced, and the metric becomes more stable and sensitive to actual changes in user behavior or system performance.

