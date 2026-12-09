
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

## Logistic Regression Analysis
The Logistic Regression analysis evaluates the predictive contribution of different factor groups and examines methods for addressing class imbalance.

The initial model demonstrated that high overall accuracy can be misleading when the outcome is uncommon.

Class-weighted models improved the identification of positive stroke-history cases, although this improvement came at the cost of additional false positives and reduced precision.

The analysis compares clinical/lifestyle, demographic/socioeconomic/healthcare-access, and combined predictor groups.

It also examines how different class-balancing approaches affect model performance.

The complete analysis is available in:

`Log_Regress_2.ipynb`

Final results should be interpreted alongside the Decision Tree and Random Forest analyses before drawing overall conclusions.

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

## Study Limitations
Several limitations should be considered when interpreting the findings:

- BRFSS data are self-reported and may contain recall or reporting bias.
- The dataset represents information collected in 2015.
- The cross-sectional design cannot establish causal relationships.
- The analysis cannot determine whether measured characteristics preceded a stroke.
- The outcome is reported stroke history rather than future stroke occurrence.
- The dataset is highly imbalanced, which may affect model performance.
- Findings may not generalize equally across all populations.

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
