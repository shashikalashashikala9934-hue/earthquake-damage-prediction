# Earthquake Damage Prediction Using Machine Learning

## Project Overview

Earthquakes can cause severe damage to buildings and infrastructure, affecting human safety and communities. Identifying buildings that are more vulnerable to earthquake damage is important for disaster preparedness, structural safety assessment, and risk reduction.

This project, **Earthquake Damage Prediction Using Machine Learning**, develops a classification model to predict the damage grade of buildings based on their structural characteristics and geographical information.

The project uses Python and machine learning techniques to analyze building-related data, compare different classification algorithms, and identify a model with better predictive performance.

## Project Objectives

- Analyze earthquake-related building damage data using Exploratory Data Analysis (EDA).
- Understand the relationship between building characteristics and damage grades.
- Perform data preprocessing and feature transformation.
- Develop and compare multiple machine learning classification models.
- Optimize model performance using hyperparameter tuning.
- Evaluate model performance using appropriate classification metrics.
- Perform geographical validation to examine model performance across different geographical groups.
- Provide recommendations for reducing earthquake-related building damage.

## Dataset Description

The project uses a dataset containing **260,601 building records**.

The original training data is provided in two CSV files:

| Dataset File | Description |
|---|---|
| `train_values.csv` | Building characteristics and geographical information |
| `train_labels.csv` | Building damage grade for each building |

After combining these files using `building_id`, the final dataset contains:

- **260,601 records**
- **40 columns**, including the target variable
- **38 input features** after excluding the target and identifier/helper columns

The dataset includes information such as building age, number of floors, building area, height, foundation type, roof type, ground-floor type, and geographical identifiers.

### Target Variable

The target variable is `damage_grade`, which represents the level of building damage:

- **Grade 1:** Low damage
- **Grade 2:** Medium damage
- **Grade 3:** Severe damage, including buildings that are almost completely destroyed

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Machine learning and model evaluation |
| Joblib | Saving and loading the trained model |

## Project Workflow

### 1. Data Loading and Integration

Loaded the training features and target labels from CSV files and combined them using `building_id`.

### 2. Data Cleaning and Preprocessing

Checked the dataset for missing values, duplicate records, data types, and other data quality issues.

Prepared numerical and categorical features for machine learning.

### 3. Exploratory Data Analysis (EDA)

Performed exploratory data analysis to understand:

- Damage grade distribution.
- Numerical feature distributions.
- Categorical feature relationships with damage grades.
- Correlations between numerical features.
- Building and geographical characteristics associated with different damage grades.

### 4. Feature Preparation

Separated input features (`X`) and target variable (`y`).

Removed identifier and helper columns from model input.

Applied One-Hot Encoding to categorical features and used appropriate preprocessing for numerical features.

### 5. Train-Test Split

Divided the dataset into training and testing sets using an 80:20 split with stratification to preserve the target-class distribution.

### 6. Machine Learning Model Development

Developed and evaluated the following classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Optimized Random Forest Classifier

### 7. Hyperparameter Tuning

Used `RandomizedSearchCV` with 3-fold cross-validation and Macro F1-score as the optimization metric to identify suitable Random Forest hyperparameters.

### 8. Model Evaluation

Evaluated model performance using:

- Accuracy
- Macro F1-score
- Precision
- Recall
- Classification Report
- Confusion Matrix

### 9. Geographical Validation

Used geographical group-based splitting to examine model performance on separate geographical groups rather than relying only on a random train-test split.

### 10. Final Model Saving

Created a final machine learning pipeline containing preprocessing and the optimized Random Forest classifier.

Saved the trained model using Joblib for future loading and prediction.

## Model Performance and Comparison

The following table presents the results obtained from the random test split.

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 50.72% | 0.5043 |
| Decision Tree | 64.22% | 0.6152 |
| Random Forest | 66.37% | 0.6418 |
| **Optimized Random Forest** | **69.66%** | **0.6685** |

### Best Performing Model

The **Optimized Random Forest Classifier** achieved the highest accuracy and Macro F1-score among the four evaluated models.

- Accuracy: **69.66%**
- Macro F1-score: **0.6685**
- Cross-validation Macro F1-score during hyperparameter tuning: **0.657**

Based on these results, the Optimized Random Forest was selected as the final model.

These results represent the random test-split evaluation. Geographical validation should be considered separately when assessing the model's ability to generalize across regions.

## Project Recommendations

The analysis and predictive model can support building damage risk assessment and disaster preparedness.

Recommended actions include:

- Identifying potentially vulnerable geographical areas.
- Promoting earthquake-resistant building construction.
- Conducting regular structural inspections.
- Strengthening older and vulnerable buildings through suitable retrofitting.
- Considering soil conditions and foundation requirements during construction.
- Improving public awareness and emergency preparedness.
- Using data-driven risk assessment to prioritize building inspections.

Earthquakes themselves cannot be prevented, but appropriate engineering, planning, and preparedness can help reduce their impact.

## Project Structure

```text
Earthquake-Damage-Prediction/
│
├── Data/
│   ├── train_values.csv
│   └── train_labels.csv
│
├── notebooks/
│   └── Earthquake_Damage_Prediction.ipynb
│
├── earthquake_damage_prediction_model.pkl
│
├── README.md
│
└── requirements.txt
```

*Note: The folder structure is a recommended organization. Adjust filenames and folders to match the files actually uploaded to your repository.*

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/earthquake-damage-prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd earthquake-damage-prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open the project notebook and execute the cells in sequence.

**Dataset requirement:** Place `train_values.csv` and `train_labels.csv` inside the `Data` folder, using the file paths expected by the notebook.

## Model Usage

The saved model can be loaded using Joblib:

```python
import joblib

# Load the trained model pipeline
model = joblib.load(
    "earthquake_damage_prediction_model.pkl"
)

# Predict the damage grade for new building data
prediction = model.predict(new_building_data)

print("Predicted Damage Grade:", prediction)
```

The input data must contain the same feature columns and compatible data types used during model training.

## Challenges Faced

Some of the key challenges addressed during the project include:

- Handling a large dataset containing more than 260,000 records.
- Understanding and analyzing numerical and categorical features.
- Selecting suitable preprocessing and encoding techniques.
- Comparing multiple machine learning algorithms.
- Improving model performance through hyperparameter tuning.
- Evaluating performance across different geographical groups.
- Understanding misclassification between damage grades.

These challenges were addressed through data analysis, appropriate preprocessing, model comparison, cross-validation, and geographical validation.

## Limitations

- The model predicts building damage grades; it does not predict when or where an earthquake will occur.
- Prediction quality depends on the quality and representativeness of the available training data.
- The model's performance on unseen geographical regions may differ from its random test-split performance.
- Machine learning predictions cannot replace professional structural inspections or engineering assessments.
- Further external validation is necessary before considering real-world deployment.

## Future Scope

Future improvements may include:

- Evaluating additional machine learning algorithms.
- Exploring advanced ensemble techniques.
- Improving model performance through further feature engineering and tuning.
- Using additional geological and environmental information.
- Developing a user-friendly web application for building damage assessment.
- Conducting further validation using independent geographical datasets.

## Conclusion

The **Earthquake Damage Prediction Using Machine Learning** project demonstrates the application of data analysis and machine learning techniques to building damage classification.

By analyzing structural and geographical characteristics, comparing multiple classification algorithms, and optimizing the Random Forest model, the project developed a model that can classify buildings into different damage grades.

The Optimized Random Forest achieved 69.66% accuracy and a Macro F1-score of 0.6685 on the random test split.

This project highlights the potential of machine learning as a supporting tool for earthquake-related building damage assessment, risk reduction, and disaster preparedness.

---

## Author

**Project:** Earthquake Damage Prediction Using Machine Learning  
**Capstone:** PRCP-1015 – Earthquake Damage Prediction  
**Technology:** Python, Machine Learning, Data Analysis  
**Development Environment:** Jupyter Notebook

