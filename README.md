# 🚢 Titanic Survival Prediction

A Machine Learning project that predicts whether a Titanic passenger survived or not based on their age, gender, ticket class, and other features.

## 🎯 Project Goal
The Titanic sank in 1912 killing 1502 out of 2224 passengers. Survival was not random — it depended on factors like gender, age, and passenger class. This project builds a Machine Learning model to learn those patterns and predict survival.

## 📊 Dataset
- Source: Kaggle Titanic Dataset
- 891 passengers, 12 features
- Target: Survived (0 = Died, 1 = Survived)

## 🛠️ Libraries Used
| Library | Purpose |
|---|---|
| Pandas | Data loading and cleaning |
| NumPy | Mathematical operations |
| Matplotlib | Data visualization |
| Seaborn | Heatmap and charts |
| Scikit-learn | ML model and evaluation |

## 🔍 My Approach
1. Loaded and explored the dataset
2. Found missing values in Age (177), Cabin (687), Embarked (2)
3. Fixed missing Age using median, Embarked using mode, dropped Cabin
4. Converted Sex and Embarked from text to numbers
5. Selected 7 features for training
6. Split data — 80% training, 20% testing
7. Trained Logistic Regression model
8. Evaluated using accuracy score and confusion matrix

## 📈 Results
| Metric | Score |
|---|---|
| Model Accuracy | 79.89% |
| Correct Predictions | 143 / 179 |
| Wrong Predictions | 36 / 179 |

## 🔢 Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

| | Predicted Died | Predicted Survived |
|---|---|---|
| **Actually Died** | 89 ✅ | 16 ❌ |
| **Actually Survived** | 20 ❌ | 54 ✅ |

## 💡 Key Insights
- **Gender** was the strongest predictor — females had much higher survival rate
- **Passenger class** mattered — 1st class passengers survived more
- **Age** played a role — children were given priority
- **Embarked port** indirectly indicated wealth and class

## 🚀 How to Run
1. Clone this repository
