# INFO-I501: BRFSS Stroke Analysis

## Project Title
Factors Associated with Reported Stroke History:
A Comparative Machine-Learning Analysis Using BRFSS Data

## Project Overview
This project uses data derived from the 2015 Behavioral Risk Factor Surveillance System (BRFSS) to examine relationships between clinical, lifestyle, demographic, socioeconomic, and healthcare-access factors and self-reported stroke history.

The dataset contains 253,680 respondents and 14 selected variables, including 13 predictors and one outcome variable. Of these respondents, 10,292 reported a history of stroke (approximately 4.1%).

The study uses statistical analysis and machine-learning classification models to identify factors associated with reported stroke history and compare different approaches to classifying stroke status.

The project focuses on reported prior stroke history, not predicting future strokes.

## Research Objectives
1. Identify variables most strongly associated with reported stroke history.
2. Compare the classification performance of traditional clinical and lifestyle factors with demographic, socioeconomic, and healthcare-access factors.
3. Determine whether combining predictor groups improves classification performance.
4. Explore how the findings may inform population-level understanding of stroke and future prevention efforts.

## Research Hypotheses
The study proposes two hypotheses:

1. Clinical and lifestyle factors will have stronger associations with reported stroke history than demographic, socioeconomic, and healthcare-access factors.
2. Combining all selected predictor groups will improve classification performance compared with using either group independently.

These hypotheses will be evaluated through statistical analysis and machine-learning comparisons.

## Dataset
- **Source:** 2015 BRFSS-derived dataset
- **Original survey:** Centers for Disease Control and Prevention (CDC)
- **Dataset provider:** Alex Teboul, Kaggle
- **Records:** 253,680
- **Selected variables:** 14
- **Dependent variable:** Stroke (0 = no reported history, 1 = reported history)

### Predictor Categories

**Clinical Factors**
- High blood pressure
- High cholesterol
- Body mass index (BMI)
- Heart disease or heart attack
- Diabetes

**Lifestyle Factors**
- Smoking history
- Physical activity

**Demographic Factors**
- Sex
- Age

**Socioeconomic Factors**
- Education
- Income

**Healthcare-Access Factors**
- Healthcare coverage
- Inability to see a doctor because of cost

### Dataset Source
https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset

## Research Methods
This project uses a quantitative, cross-sectional research design involving secondary analysis of an existing dataset.

### Data Cleaning and Preparation
The dataset is examined for missing values, duplicate records, inconsistent values, and potential outliers.

Selected variables are prepared for statistical analysis and machine-learning classification.

The team uses a common cleaned dataset to maintain consistency across analyses.

### Descriptive Statistics
Descriptive statistics and visualizations summarize the characteristics of the study population.

These analyses include:
- Frequency distributions
- Percentages
- Health and demographic characteristics
- Stroke-history prevalence
- Comparisons across variable categories

### Statistical and Association Analysis
Chi-square testing is used to examine associations between categorical variables and reported stroke history.

BMI is categorized for association analysis, while its original numerical values are preserved for machine-learning analysis.

These analyses help identify variables associated with the outcome.

### Machine-Learning Models
Three classification algorithms are included in the project:

1. Logistic Regression
2. Decision Tree
3. Random Forest

Models are compared using:
- Clinical and lifestyle predictors
- Demographic, socioeconomic, and healthcare-access predictors
- All selected predictors combined

### Model Evaluation
Performance is evaluated using:
- Accuracy
- Precision
- Recall (sensitivity)
- F1-score
- Confusion matrices

Because reported stroke history represents approximately 4.1% of the dataset, class imbalance is an important consideration.

Class weighting, undersampling, and oversampling are investigated to improve the identification of respondents reporting stroke history.

## Data Cleansing and Validation

The data cleansing process was performed using Python, Pandas, and MySQL to ensure data quality and prepare a consistent dataset for the team's statistical and machine-learning analyses.

The original BRFSS-derived dataset contained 253,680 records and 22 variables. The raw dataset was uploaded to the team's MySQL database and retrieved into a Pandas DataFrame for further examination.

### Data Quality Assessment

The following steps were performed:

- Verified the number of records and variables.
- Examined missing values and data types.
- Identified identical records.
- Reviewed unique values and variable ranges.
- Examined potential BMI outliers.
- Selected 13 predictors and one outcome variable.
- Validated the final dataset and stroke outcome distribution.

### Data Cleansing Results

| Quality Measure | Result |
|---|---:|
| Original records | 253,680 |
| Original variables | 22 |
| Missing values | 0 |
| Identical rows identified | 24,206 |
| Percentage of identical rows | 9.54% |
| Minimum BMI | 12 |
| Maximum BMI | 98 |
| Mean BMI | 28.38 |
| Final selected variables | 14 |
| Final records | 253,680 |

### Duplicate Assessment

A total of 24,206 identical rows were identified in the original dataset.

These records were retained because the dataset contains survey responses without unique respondent identifiers. Different respondents may have identical recorded health, lifestyle, and demographic characteristics.

Removing identical records without confirming respondent-level duplication could potentially exclude valid observations and introduce selection bias.

However, it was not possible to independently verify whether all identical records represented different respondents. This remains a limitation of the dataset.

### BMI and Outlier Assessment

BMI values were examined using descriptive statistics and range checks.

The dataset contained 68 observations with BMI values below 15 and 805 observations with BMI values above 60.

These observations were retained because extreme BMI values may represent genuine health characteristics. No independent evidence was available to establish that these values were recording errors.

The original numerical BMI values were preserved for machine-learning analysis.

### Final Dataset Preparation

The original dataset was reduced from 22 variables to 14 variables based on the project's research objectives.

The final dataset contained 253,680 records, 13 predictors, one outcome variable, and no missing values.

| Stroke Outcome | Records | Percentage |
|---|---:|---:|
| No reported stroke history (0) | 243,388 | 95.94% |
| Reported stroke history (1) | 10,292 | 4.06% |
| Total | 253,680 | 100% |

The final cleaned dataset was exported as a CSV file and stored in the team's MySQL database for use across the project.

The complete data cleansing analysis is available in:

`Stroke_Data_Cleansing_final.ipynb`

## Logistic Regression Analysis
The Logistic Regression analysis evaluates the predictive contribution of different factor groups and examines methods for addressing class imbalance.

The initial model demonstrated that high overall accuracy can be misleading when the outcome is uncommon.

Class-weighted models improved the identification of positive stroke-history cases, although this improvement came at the cost of additional false positives and reduced precision.

The analysis compares clinical/lifestyle, demographic/socioeconomic/healthcare-access, and combined predictor groups.

It also examines how different class-balancing approaches affect model performance.

The complete analysis is available in:

`Log_Regress_2.ipynb`

Final results should be interpreted alongside the Decision Tree and Random Forest analyses before drawing overall conclusions.

## Random Forest Analysis

Random Forest is an ensemble machine-learning classification algorithm that combines multiple decision trees to improve classification performance (Breiman, 2001).

The Random Forest analysis was performed using all 13 selected predictors to classify respondents based on their reported stroke history.

The model uses random sampling of training observations and random subsets of predictors when constructing decision trees. The final classification is determined by combining the predictions of individual trees.

### Model Development

The cleaned dataset was divided into training and testing datasets using an 80:20 stratified split.

Stratification was used to maintain approximately the same stroke outcome distribution in both datasets.

| Dataset | Records | Percentage |
|---|---:|---:|
| Training dataset | 202,944 | 80% |
| Testing dataset | 50,736 | 20% |
| Total | 253,680 | 100% |

### Model Configuration

The final Random Forest model was developed using the following parameters:

- Number of decision trees: 100
- Maximum tree depth: 10
- Class weight: Balanced
- Random state: 42
- Test size: 20%
- Stratified sampling based on stroke status

Class weighting was applied to address the imbalance between stroke and non-stroke observations.

Maximum tree depth was limited to control model complexity and reduce the potential for overfitting.

### Random Forest Model Performance

The final model was evaluated using accuracy, precision, recall, F1-score, ROC-AUC, average precision, and a confusion matrix.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 72.38% |
| Precision | 10.07% |
| Recall (Sensitivity) | 73.27% |
| Specificity | 72.35% |
| F1-score | 0.18 |
| ROC-AUC | 0.8050 |
| Average Precision | 0.1564 |

Precision, recall, and F1-score refer to the positive stroke-history class.

The model demonstrated good discrimination between respondents with and without reported stroke history, as indicated by its ROC-AUC score.

However, low precision indicates that many respondents without reported stroke history were incorrectly classified as positive.

### Confusion Matrix

| Actual Outcome | Predicted No Stroke | Predicted Stroke |
|---|---:|---:|
| No reported stroke history | 35,217 | 13,461 |
| Reported stroke history | 550 | 1,508 |

The model correctly identified 1,508 of the 2,058 respondents with reported stroke history in the testing dataset.

Although the model identified approximately 73% of positive cases, it also produced a substantial number of false positives.

These findings demonstrate the importance of evaluating multiple performance metrics rather than relying solely on accuracy when working with imbalanced healthcare datasets.

### Feature Importance Analysis

Feature importance analysis was performed to identify the variables that contributed most to Random Forest classification.

| Predictor | Feature Importance |
|---|---:|
| Heart disease or heart attack | 25.97% |
| Age | 18.63% |
| High blood pressure | 17.24% |
| Income | 13.85% |
| High cholesterol | 6.05% |
| Diabetes | 4.89% |
| BMI | 3.94% |
| Education | 2.73% |
| Physical activity | 2.40% |
| Smoking history | 1.96% |
| Inability to see a doctor because of cost | 0.98% |
| Sex | 0.77% |
| Healthcare coverage | 0.59% |

Heart disease, age, and high blood pressure were the three most influential predictors, accounting for approximately 61.84% of the total model feature importance.

Income also contributed substantially to model classification, highlighting the potential relevance of socioeconomic characteristics alongside clinical factors.

Feature importance represents the contribution of variables to model decisions and does not establish causal relationships.

### Random Forest Key Findings

- The model achieved a recall of 73.27%, identifying a substantial proportion of respondents with reported stroke history.
- ROC-AUC of 0.8050 indicated good discrimination between the two outcome groups.
- Heart disease, age, and high blood pressure were the most influential predictors.
- Income was the fourth most influential predictor, suggesting that socioeconomic factors may also contribute to classification.
- Class imbalance, low precision, and false-positive classifications remained important challenges.
- Further model optimization and independent validation are required before considering practical clinical applications.

The Random Forest results should be interpreted alongside the Logistic Regression, Decision Tree, and statistical association analyses before drawing conclusions regarding the research hypotheses.

The complete Random Forest analysis is available in:

`stroke_data_random_forest_final.ipynb`

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SQL / phpMyAdmin for dataset storage and management

## Project Files
- `Log_Regress_2.ipynb` - Logistic Regression analysis using the team's cleaned dataset.
- `Stroke_Data_Cleansing_final.ipynb` - Data quality assessment, duplicate examination, BMI assessment, feature selection, database storage, and final dataset validation.
- `stroke_data_random_forest_final.ipynb` - Random Forest classification, model evaluation, confusion matrix, ROC curve, precision-recall curve, and feature importance analysis.
- `BRFSS_Stroke_Cleaned.csv` - Cleaned dataset exported from the data cleansing notebook.
- `stroke_data_cleaned_restored.csv` - Restored cleaned dataset used as input for the Random Forest analysis.

Additional project files will be added as the remaining analyses are finalized.

These will include work related to:
- Data cleaning and validation
- Descriptive statistics and visualizations
- Correlation and association analysis
- Decision Tree classification
- Random Forest classification

## Running the Code
The analyses were developed using Python and Jupyter Notebook.

To reproduce the analyses:

1. Download the project notebooks from this repository.
2. Install the required Python packages.
3. Obtain the BRFSS-derived dataset from the source linked above.
4. Prepare the selected variables according to the project's data-cleaning procedures.
5. Update dataset paths or database connections in the notebooks as needed.
6. Run the notebook cells in order.

The notebooks require access to the appropriate cleaned dataset.

Any necessary database credentials should be configured locally and must not be committed to this public repository.

### Additional Execution Notes

The data cleansing notebook should be used to prepare and validate the dataset before running the machine-learning notebooks.

The Random Forest notebook requires the cleaned dataset containing all 14 selected variables. The CSV filename or path should be updated if necessary.

Database insertion cells should not be executed repeatedly on populated tables because this may create additional duplicate records. Existing database tables and record counts should be verified before uploading data.

## Study Limitations
Several limitations should be considered when interpreting the findings:

- BRFSS data are self-reported and may contain recall or reporting bias.
- The dataset represents information collected in 2015.
- The cross-sectional design cannot establish causal relationships.
- The analysis cannot determine whether measured characteristics preceded a stroke.
- The outcome is reported stroke history rather than future stroke occurrence.
- The dataset is highly imbalanced, which may affect model performance.
- Findings may not generalize equally across all populations.
- Identical survey records could not be independently verified because unique respondent identifiers were unavailable.
- Identical predictor profiles may appear in both training and testing datasets, potentially affecting model evaluation.
- Random Forest feature importance does not establish the direction or causal nature of associations.
- Low precision and a substantial number of false positives limit the practical application of the Random Forest model.
- Independent external validation was not performed for the reported Random Forest model.

The models are intended for educational research and population-level analysis, not individual clinical diagnosis or prediction of future strokes.

## Project Deliverables
The final project includes:
- Research proposal
- Python analysis code and Jupyter notebooks
- Statistical analysis and visualizations
- Machine-learning model comparisons
- Written research report
- PowerPoint presentation

## Team Members
**INFO-I501 - Group 6**

- Triveni Annam
- Aniyah Gibson
- Samuel Marthakis
- Anna Thorp

Project development and analysis are collaborative, with individual members contributing to different research and analytical components.

## Course Information
Indiana University Indianapolis

INFO-I501 - Introduction to Informatics

Fall 2026

## References and Data Sources
Centers for Disease Control and Prevention. (2024).
About BRFSS.
https://www.cdc.gov/brfss/about/index.htm

Pickens, C. M., Pierannunzi, C., Garvin, W., & Town, M.
(2018). Surveillance for certain health behaviors and
conditions among states and selected local areas—
Behavioral Risk Factor Surveillance System, United States,
2015. MMWR Surveillance Summaries, 67(9), 1–90.
https://doi.org/10.15585/mmwr.ss6709a1

Teboul, A. (n.d.). Diabetes health indicators dataset
[Data set]. Kaggle.
https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset

Breiman, L. (2001). Random forests. *Machine Learning, 45*, 5–32.
https://doi.org/10.1023/A:1010933404324

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
https://jmlr.org/papers/v12/pedregosa11a.html

Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLOS
