# Food Delivery Time Prediction

**Team 36 | Essentials of Data Science (EDS)**

## Project Overview

Our project aims to predict how much time a food order will take to reach the customer. Delivery time depends on several factors, such as traffic, weather, distance and delivery person ratings. We used different machine learning models to understand these factors and find which model gives better predictions.

## Dataset

- Dataset: Zomato Delivery Operations Analytics Dataset
- Source: [Kaggle](https://www.kaggle.com/datasets/saurabhbadole/zomato-delivery-operations-analytics-dataset)
- Size: 45,584 records and 20 original columns
- Target variable: `Time_taken (min)`
- Number of model input features: 15

We used an existing dataset from Kaggle rather than collecting new data.

## Research Paper

Our project was inspired by [A Comparative Analysis of Machine Learning Models for Time Prediction in Food Delivery Operations (2024)](https://dergipark.org.tr/en/download/article-file/3824849).

The paper compares different machine learning models for predicting food delivery time. XGBoost performed the best in their experiments. We followed a similar approach and also carried out feature importance, ablation and error analysis.

## Methodology

1. Cleaned the dataset and handled missing and invalid values.
2. Calculated delivery distance using the Haversine formula and extracted day, month, weekday and order hour. We also corrected the conversion of order times stored as decimal fractions.
3. Created graphs to understand the relationship between delivery time, traffic, weather, distance and other factors.
4. Used median imputation for numerical values, most frequent imputation for categorical values and one-hot encoding.
5. Divided the data into 60% training, 20% validation and 20% testing data using random state 42.
6. Trained and compared a mean baseline, Linear Regression, Decision Tree, Random Forest and XGBoost.
7. Tuned XGBoost using GridSearchCV with three-fold cross-validation and MAE scoring.
8. Performed feature importance, ablation and error analysis.
9. Retrained the selected model using the combined training and validation data and evaluated it on the reserved test partition.

## Model Performance

The following results were obtained on the validation dataset.

| Model | MAE (min) | RMSE (min) | R² |
| --- | ---: | ---: | ---: |
| Mean baseline | 7.5801 | 9.4027 | 0.0000 |
| Linear Regression | 4.8278 | 6.1129 | 0.5773 |
| Decision Tree | 4.4007 | 5.8215 | 0.6167 |
| Random Forest | 3.3341 | 4.2495 | 0.7957 |
| XGBoost | 3.3024 | 4.1759 | 0.8028 |
| Tuned XGBoost | 3.2677 | 4.1305 | 0.8070 |

XGBoost gave the best validation results. After tuning, its R² score improved from 0.8028 to 0.8070.

The selected parameters were 200 estimators, maximum depth of 6 and a learning rate of 0.05. The cross-validation MAE was approximately 3.2588 minutes.

## Final Test Results

| Metric | Tuned XGBoost |
| --- | ---: |
| MAE | 3.2692 minutes |
| RMSE | 4.1222 minutes |
| R² | 0.8074 |

On average, the predicted delivery time differed from the actual time by about 3.27 minutes. Around 79.02% of predictions were within five minutes of the actual delivery time.

## Feature Importance and Ablation Study

We removed selected features one at a time and retrained the model to understand how important each feature was.

| Experiment | Validation R² |
| --- | ---: |
| All features | 0.8070 |
| Without traffic density | 0.7825 |
| Without weather conditions | 0.6587 |
| Without distance | 0.7755 |

Removing weather conditions caused the largest drop in performance. Traffic and distance were also important factors in predicting delivery time.

## Key Findings

- Most deliveries take between 15 and 35 minutes.
- Delivery times are generally longer during traffic jams and foggy or cloudy weather.
- Delivery time generally increases with distance.
- Tuned XGBoost performed better than the other models in our validation experiments.
- The notebook contains graphs, model comparisons and prediction error analysis.

## Comparison with the Research Paper

| Metric | Research paper (XGBoost) | Our final tuned XGBoost |
| --- | ---: | ---: |
| MAE (min) | 3.16 | 3.2692 |
| RMSE (min) | 3.98 | 4.1222 |
| R² | 0.82 | 0.8074 |

Our results are close to those reported in the paper. Differences in dataset versions, preprocessing and model settings may explain the difference. This is not an exact reproduction of the paper.

## Tools and Libraries Used

- Python and Google Colab
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn and XGBoost
- Built-in Python modules: zipfile and os

## How to Run the Project

1. Download [fooddeliveryTimepredictions_36.ipynb](fooddeliveryTimepredictions_36.ipynb) and open it in [Google Colab](https://colab.research.google.com/).
2. Download the dataset ZIP from the Kaggle link above.
3. Upload the ZIP to Colab and rename it to `archive (1).zip` if needed. The notebook expects `/content/archive (1).zip` containing `Zomato Dataset.csv`.
4. If any libraries are missing, run this command in a new code cell:

   ```python
   %pip install pandas numpy matplotlib seaborn scikit-learn xgboost
   ```

5. Select **Runtime > Run all** to execute the notebook in order.
6. View the graphs, tables and model results. Model training and tuning may take a few minutes.

## Limitations

- The calculated distance is straight-line distance, not actual road distance.
- Some values in the dataset are missing or inconsistent.
- The dataset does not contain promised delivery times, so we predict delivery duration rather than actual lateness.
- The reserved test partition was examined in our earlier experiments, so the final test results are not a completely independent evaluation.

## Conclusion

Through this project, we understood how weather, traffic and distance affect food delivery time. Tuned XGBoost gave the best validation performance and achieved a final test R² score of 0.8074. The model predicts delivery time reasonably well, although there is still room for improvement.

## Project Demonstration Video

Video link: To be added after recording and uploading the demonstration.

## Project Files

- [fooddeliveryTimepredictions_36.ipynb](fooddeliveryTimepredictions_36.ipynb) — Complete code, graphs and experimental results.
- Final project report — Team36_Final_Project_Report.pdf
- ## Google Colab Notebook
- [requirements.txt](requirements.txt) — Required Python libraries.
https://colab.research.google.com/drive/1E_jTLLuYJG57v3KYbGX__7oolF_YTjiU?usp=sharing
[Watch our project demonstration](https://youtu.be/-cwjH2zU06w?si=KW0IlRcoK2XOu1Mw)



## References and Acknowledgements

- [Zomato Delivery Operations Analytics Dataset](https://www.kaggle.com/datasets/saurabhbadole/zomato-delivery-operations-analytics-dataset)
- [A Comparative Analysis of Machine Learning Models for Time Prediction in Food Delivery Operations (2024)](https://dergipark.org.tr/en/download/article-file/3824849)
- Python, scikit-learn and XGBoost libraries were used for implementation. ChatGPT was used for assistance with code development, explanations and documentation.

## Team Details

- University: Mahindra University
- Course: Essentials of Data Science (CS5113)
- Instructor: Dr. Nidhi Goyal
- Team: 36
- Dara Laasini - SE24UMCS102
- Bompally Aarthi - SE24UMCS104

  ## Individual Contributions

### Dara Laasini
- Data cleaning and preprocessing
- Data visualization
- Machine learning model implementation
- Research paper analysis and comparison

### Bompally Aarthi
- Dataset selection and exploratory data analysis
- Feature engineering
- Baseline model implementation
- Hyperparameter tuning and evaluation
- Feature importance, ablation study and error analysis

Both team members contributed to documentation, interpretation of results and demonstration preparation.
