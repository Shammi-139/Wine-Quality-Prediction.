 Wine Quality Prediction using Machine Learning

Project Overview:
This project predicts the quality of red wine using machine learning classification algorithms. 
The dataset contains physicochemical properties of red wine samples, and the goal is to classify wines based on their quality. 
The project includes data exploration, feature engineering, model training, evaluation, and comparison of multiple machine learning algorithms.

Objectives:
* Load and inspect the Wine Quality dataset.
* Perform Exploratory Data Analysis (EDA).
* Analyze class distribution and class imbalance.
* Apply feature engineering by converting quality scores into binary classes.
* Train multiple machine learning models.
* Evaluate and compare model performance.
* Identify the most suitable model for deployment.

Dataset:
The dataset contains various chemical properties of red wine, including:
* Fixed Acidity
* Volatile Acidity
* Citric Acid
* Residual Sugar
* Chlorides
* Free Sulfur Dioxide
* Total Sulfur Dioxide
* Density
* pH
* Sulphates
* Alcohol
* Quality (Target Variable)

Technologies Used:
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

Exploratory Data Analysis (EDA):
* Dataset overview
* Missing value inspection
* Class distribution of wine quality
* Distribution plots of all numerical features
* Correlation heatmap
* Statistical summary

 Class Imbalance Analysis
The original dataset is imbalanced because most wine samples belong to quality scores 5 and 6, while higher and lower quality wines have fewer samples.

To simplify the classification task, the quality scores were converted into binary classes:

* **Good Wine:** Quality ≥ 7
* **Bad Wine:** Quality < 7

This transformation helps improve model performance and makes the prediction problem more practical.

Machine Learning Models:
Three classification algorithms were implemented:
1. Random Forest Classifier
2. Stochastic Gradient Descent (SGD) Classifier
3. Support Vector Classifier (SVC)

Model Evaluation:
Each model was evaluated using:
* Accuracy Score
* Classification Report
* Confusion Matrix
The Random Forest model was further analyzed using a Feature Importance chart to identify the most influential features affecting wine quality.

Model Comparison:
A comparison table summarizes the performance of all three models based on their accuracy.

| Model                     | Accuracy             |
| ------------------------- | -------------------- |
| Random Forest             | Best Performance     |
| SGD Classifier            | Moderate Performance |
| Support Vector Classifier | Good Performance     |

# (Actual accuracy values are generated after running the notebook.)#

Project Structure:
Wine-Quality-Prediction/
│
├── data/
│   └── winequality-red.csv
│
├── notebook/
│   └── Wine_Quality_Prediction.ipynb
│
├── images/
│   ├── class_distribution.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── rf_confusion_matrix.png
│   ├── sgd_confusion_matrix.png
│   └── svc_confusion_matrix.png
│
├── requirements.txt
├── README.md
└── LICENSE

Author:

Name: Shammi Ansari
Rungta College of Engineering and Technology Bhilai.
B.Tech (Artificial Intelligence & Machine Learning).
