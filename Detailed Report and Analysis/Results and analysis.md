## Results and Analysis

The project was tested on an initial dataset of 5,000 Google Play Store reviews. After data cleaning, 4,998 reviews were used for analysis.

### Overall Results

| Result Category | Number of Reviews |
|---|---:|
| Consistent | 4,058 |
| Low-Star Positive Text | 801 |
| High-Star Negative Text | 139 |
| Total Mismatched Reviews | 940 |

A total of 940 reviews (18.81%) were identified as potential rating–sentiment mismatches.

### Statistical Analysis

The following statistical methods were used:

- **Spearman Correlation:** A correlation of 0.592 was observed between star ratings and sentiment scores.
- **Chi-Square Test:** The test showed an association between the application and mismatch occurrence (Chi-square = 28.32, p = 1.08 × 10⁻⁵).
- **Mann–Whitney U Test:** This test compared review lengths between flagged and unflagged reviews. Their median word counts were 62 and 52 respectively (p = 1.15 × 10⁻¹⁶).

### Graphs and Visualizations

The project includes visualizations showing:

- Rating and sentiment score relationships.
- Mismatch percentages across different applications.
- Comparison of review lengths between flagged and unflagged reviews.

### Key Observations

- Low-star reviews with positive text were more common than high-star reviews with negative text.
- Gmail showed the highest overall mismatch percentage among the five applications in the pilot dataset.
- Flagged reviews had a higher median word count than unflagged reviews.
- Star ratings and written review sentiment generally showed a positive relationship.

### Model Performance and Baseline Comparison

VADER was used as the rule-based sentiment analysis baseline. Fixed sentiment thresholds were applied to identify possible mismatches.

The project does not use a trained machine learning classifier or a manually labelled test dataset. Therefore, accuracy, precision, recall and F1-score were not calculated. The results represent rule-based mismatch detection rather than verified model predictions.

**Note:** The expanded dataset contains 55,000 reviews from 25 applications. It was collected and checked separately, but the completed sentiment and statistical analysis reported above is based on the initial 4,998-review dataset.