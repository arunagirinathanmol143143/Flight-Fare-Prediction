# ✈️ Flight Fare Prediction

## 📌 Project Overview
This Machine Learning project predicts flight ticket prices based on various travel-related features.

The objective is to estimate flight fares using airline, journey date, source, destination, route, departure time, arrival time, duration and number of stops.

## 📊 Dataset Information
- Dataset: `data_train.xlsx`
- Target Variable: `Price`

### Features
- Airline
- Date of Journey
- Source
- Destination
- Route
- Departure Time
- Arrival Time
- Duration
- Total Stops
- Additional Info

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Machine Learning Models
The following regression algorithms were evaluated:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## 📈 Model Performance

| Model | R² Score |
|---|---:|
| Linear Regression | 0.763 |
| Decision Tree | 0.855 |
| Random Forest | **0.879** |

### 🏆 Best Model
**Random Forest Regressor**

R² Score: **0.879**

## 🔍 Evaluation
Model performance was compared using the R² score to identify the best-performing regression algorithm.

## 📁 Project Files
- `flight fare pred.ipynb` – Jupyter Notebook containing the project implementation.
- `data_train.xlsx` – Dataset used for model development.

## 🏁 Conclusion
Among the three evaluated regression models, Random Forest Regressor achieved the highest R² score of 0.879, making it the best-performing model in this project.
