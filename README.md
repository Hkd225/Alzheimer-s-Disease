# Alzheimer's Disease Diagnosis Classification using Machine Learning
## Comprehensive Comparison of 10 Machine Learning Models
### By Muhammad Auffa Hakim Aditya

This project presents a complete Machine Learning pipeline for predicting Alzheimer's Disease diagnosis based on clinical, demographic, and lifestyle data collected from Kaggle.

The project was developed by Muhammad Auffa Hakim Aditya to evaluate and compare the performance of 10 different Machine Learning algorithms in classifying Alzheimer's Disease using patient health metrics.

------------------------------------------------------------

PROJECT OBJECTIVES

1. Automatically fetch the Alzheimer's Disease dataset from Kaggle.
2. Perform structured data preprocessing for medical features.
3. Handle missing values and scale numerical data.
4. Compare performance among 10 different Machine Learning models:
   - Logistic Regression
   - Random Forest
   - XGBoost
   - Support Vector Machine (SVM)
   - Decision Tree
   - K-Nearest Neighbors (KNN)
   - Gradient Boosting
   - AdaBoost
   - Naive Bayes
   - MLP Neural Network
5. Determine the best-performing model based on accuracy.

------------------------------------------------------------

DATASET INFORMATION

Source        : Kaggle (rabieelkharoua/alzheimers-disease-dataset)
Domain        : Healthcare / Medical
Target Variable : Diagnosis

Features Used (32 variables):
- Demographics (Age, Gender, Ethnicity, EducationLevel)
- Lifestyle (BMI, Smoking, AlcoholConsumption, PhysicalActivity, DietQuality, SleepQuality)
- Medical History (FamilyHistoryAlzheimers, CardiovascularDisease, Diabetes, Depression, HeadInjury, Hypertension)
- Clinical Measurements (SystolicBP, DiastolicBP, Cholesterol levels)
- Cognitive & Functional Assessments (MMSE, FunctionalAssessment, MemoryComplaints, BehavioralProblems, ADL, Confusion, Disorientation, PersonalityChanges, DifficultyCompletingTasks, Forgetfulness)

------------------------------------------------------------

DATA PREPROCESSING PIPELINE

1. Data Splitting
   - 80% Training Data
   - 20% Testing Data
   - Random state fixed for reproducibility

2. Missing Value Handling
   - Implemented SimpleImputer
   - Strategy: Median imputation for numerical stability

3. Feature Scaling
   - Implemented MinMaxScaler
   - Normalized all features to a standard range to improve model convergence (especially for SVM, KNN, and MLP)

------------------------------------------------------------

MODEL EXPERIMENTS & EVALUATION

The project trains 10 different algorithms on the exact same scaled dataset to ensure a fair comparison. 

Evaluation Metric:
- Accuracy Score

After training, the pipeline automatically ranks the models from highest to lowest accuracy and outputs a consolidated performance dataframe.

------------------------------------------------------------

MODEL SAVING

All trained models and preprocessing objects are saved for reuse in the saved_models directory:

- 10 Model files: [model_name].joblib (e.g., random_forest.joblib, xgboost.joblib)
- Preprocessor file: scaler.joblib

This allows for easy deployment or immediate inference on new patient data without retraining.

------------------------------------------------------------

INSTALLATION

Install the required dependencies:

pip install pandas scikit-learn xgboost kagglehub joblib

------------------------------------------------------------

HOW TO RUN

1. Clone this repository:
   git clone https://github.com/YOUR_USERNAME/alzheimers-disease-classification.git

2. Install the required libraries.
3. Run the Python script or Jupyter Notebook. The script will automatically download the dataset via kagglehub, process it, train the models, and save the .joblib files locally.

------------------------------------------------------------

AUTHOR

Muhammad Auffa Hakim Aditya

This project was developed as an exploration of:
- Predictive Modeling in Healthcare
- Automated Data Preprocessing
- Supervised Machine Learning
- Multi-Model Performance Comparison
- Model Export and Deployment Readiness

------------------------------------------------------------

KEYWORDS 

- Muhammad Auffa Hakim Aditya
- Alzheimer's Disease Prediction
- Healthcare Machine Learning
- Kaggle Dataset
- Scikit-Learn Pipeline
- XGBoost Classification
- Medical Data Analysis
- ML Portfolio Project

------------------------------------------------------------

Note:
This project is intended for educational and research purposes. The predictions made by these models should not be used as actual medical diagnoses.
