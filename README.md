# 🎬 Content Type Prediction Model

## 📌 Project Overview

The **Content Type Prediction Model** is a Machine Learning classification project that predicts whether a Netflix title is a **Movie** or a **TV Show** based on its available attributes.

The project uses Netflix dataset information such as director, country, release year, content rating, genre, and date added to train and evaluate machine learning classification models.

The main objective is to understand the complete machine learning workflow, from data cleaning and preprocessing to model training, prediction, and performance evaluation.

## 🎯 Project Objectives

- Analyze the Netflix dataset.
- Perform data cleaning and preprocessing.
- Explore the dataset using data visualization.
- Select relevant features for prediction.
- Train multiple machine learning classification models.
- Compare model performance using evaluation metrics.
- Identify the best-performing model.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |

## 📂 Dataset Information

**Dataset:** Netflix Dataset (`Netflix_dataset.csv`)

The dataset contains information about Netflix movies and TV shows.

- Total records: 8,790
- Total columns: 10
- Prediction target: `type`
- Target categories: Movie and TV Show

### Important Dataset Features

| Feature | Description |
|---|---|
| show_id | Unique content ID |
| type | Movie or TV Show |
| title | Content title |
| director | Director's name |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating |
| duration | Content duration |
| listed_in | Genre/category |

## ⚙️ Project Workflow

1. **Data Collection:** Import the Netflix dataset.
2. **Data Exploration:** Examine dataset shape, columns, data types, and distributions.
3. **Data Cleaning:** Handle unknown values, duplicates, and date formatting.
4. **Exploratory Data Analysis (EDA):** Visualize content types and release-year distribution.
5. **Feature Selection:** Select relevant input features and the target variable.
6. **Data Preprocessing:** Apply One-Hot Encoding, imputation, and Standard Scaling.
7. **Model Training:** Train Logistic Regression and Random Forest classifiers.
8. **Model Evaluation:** Evaluate accuracy, precision, recall, F1-score, and confusion matrices.
9. **Model Comparison:** Compare both models and identify the best performer.

## 🤖 Machine Learning Models

Two classification algorithms were implemented:

**1. Logistic Regression**

A classification algorithm used to predict whether the content is a Movie or TV Show.

**2. Random Forest Classifier**

An ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

## 📊 Model Performance

The models were trained and tested using an 80:20 train-test split.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 96.08% | 97.50% |
| Precision | 0.8932 | 0.9639 |
| Recall | 0.9887 | 0.9531 |
| F1-Score | 0.9549 | 0.9703 |

### 🏆 Best Performing Model

**Random Forest Classifier**

- Accuracy: 97.50%
- Precision: 0.9639
- Recall: 0.9531
- F1-Score: 0.9703

Based on the evaluation results, Random Forest achieved the highest accuracy and F1-score among the two models.

## 📈 Visualizations

The project includes the following visualizations:

- Netflix Movie vs TV Show distribution.
- Release year distribution.
- Confusion matrix for Logistic Regression.
- Confusion matrix for Random Forest.
- Model accuracy comparison.
- Overall performance comparison using Accuracy, Precision, Recall, and F1-score.

## 🚀 How to Run the Project

**Step 1:** Clone this repository.

```bash
git clone https://github.com/YOUR-USERNAME/Content-Type-Prediction-Model.git
```

**Step 2:** Open the project folder.

**Step 3:** Install the required libraries.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

**Step 4:** Open the Jupyter Notebook in Google Colab.

**Step 5:** Upload the `Netflix_dataset.csv` dataset when prompted.

**Step 6:** Run all notebook cells sequentially to perform preprocessing, model training, predictions, and evaluation.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Python programming for Machine Learning.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature selection and feature engineering.
- Encoding categorical variables.
- Training classification models.
- Evaluating machine learning performance.
- Comparing different classification algorithms.
- Working with Google Colab and datasets.

## 🔮 Future Improvements

- Build an interactive web application using Flask or Streamlit.
- Allow users to enter content details and receive predictions.
- Experiment with additional classification algorithms.
- Improve model performance through hyperparameter tuning.
- Deploy the trained model online.

## 👩‍💻 Author

Dhanashri Wakudkar

Third-Year Engineering Student | Artificial Intelligence & Machine Learning

Interested in Artificial Intelligence, Machine Learning, Python, and Data Science.

⭐ If you find this project useful, feel free to star this repository!

Thank you for visiting my project!  
