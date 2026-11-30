# EDS-Project-Insight-Architects
# Rating–Sentiment Mismatch Analysis of Google Play Store Reviews

## Project Overview

This project analyzes user reviews from the Google Play Store to identify mismatches between the star ratings given by users and the sentiment expressed in their written reviews.

For example, a user may give an app a 1-star rating but write a positive review, or give a 5-star rating while expressing negative opinions. The project uses sentiment analysis to identify such cases.

## Objectives

- Analyze Google Play Store user reviews.
- Perform text preprocessing and cleaning.
- Calculate sentiment scores using VADER.
- Compare review sentiment with user star ratings.
- Identify and classify rating–sentiment mismatches.
- Visualize the results and understand the mismatch patterns.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK (VADER Sentiment Analyzer)
- Google Play Store review data

## Dataset

The project uses Google Play Store reviews collected from 25 applications belonging to 10 different categories.

The expanded dataset contains approximately 55,000 raw reviews. After preprocessing and analysis, 54,992 reviews were retained.

## Methodology

1. **Data Collection:** Reviews were collected from selected Google Play Store applications.
2. **Data Preprocessing:** Review text was cleaned and processed for sentiment analysis.
3. **Sentiment Analysis:** VADER was used to calculate sentiment scores for each review.
4. **Rating Comparison:** Sentiment scores were compared with the corresponding star ratings.
5. **Mismatch Classification:** Reviews were classified into consistent and mismatched categories.
6. **Visualization:** Graphs and statistical analysis were used to understand the results.

## Mismatch Categories

- **Consistent:** The sentiment expressed in the review generally agrees with the star rating.
- **Low-Star Positive Text:** The user gives a low star rating but writes a positive review.
- **High-Star Negative Text:** The user gives a high star rating but writes a negative review.

## Results

The expanded analyzed dataset contains 54,992 reviews.

| Category | Number of Reviews |
|---|---:|
| Consistent | 44,983 |
| Low-Star Positive Text | 8,828 |
| High-Star Negative Text | 1,181 |
| **Total** | **54,992** |

The results show that some reviews contain differences between the star rating and the sentiment expressed in the written text.

These classifications are rule-based indicators and should not be considered manually verified labels.

## How to Run the Project

1. Download or clone the project files.
2. Open the Jupyter Notebook (`Untitled13.ipynb`) using Google Colab.
3. Install the required Python libraries if they are not already available.
4. Upload the required dataset files.
5. Run the notebook cells in sequence to execute the analysis.

## References

- Google Play Store review data.
- Hutto, C. J., and Gilbert, E. (2014). *VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text.*
- NLTK Documentation: https://www.nltk.org/

## Conclusion

This project demonstrates how sentiment analysis can be used to identify differences between user ratings and written feedback. It helps highlight cases where star ratings alone may not fully represent the opinions expressed by users in their reviews.

## Project Demonstration

Demo Video: 
