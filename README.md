# 🏠 House Price Prediction

## 📌 Project Overview
This project predicts house prices using Machine Learning based on various property features such as location, size, number of rooms, and other housing attributes. Multiple regression models were trained and compared to determine the best-performing model.

---

## 📂 Dataset
- Dataset: House Price Prediction Dataset (Ames Housing)
- Target Variable:
  - SalePrice

### Features
- Lot Area
- Overall Quality
- Overall Condition
- Year Built
- Year Remodeled
- Total Basement Area
- First Floor Area
- Second Floor Area
- Number of Bedrooms
- Number of Bathrooms
- Garage Area
- Garage Cars
- Neighborhood
- House Style
- and other housing-related features.

---

## 🛠 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📊 Data Preprocessing
- Handled missing values
- Dropped irrelevant features
- Encoded categorical variables
- Feature selection
- Split data into training and testing sets

---

## 🤖 Machine Learning Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## 📈 Model Performance

| Model | R² Score |
|--------|----------|
| Linear Regression | **0.8463** |
| Decision Tree Regressor | **0.7597** |
| Random Forest Regressor | **0.8927** |

---

## 📁 Project Structure

```
House-Price-Prediction/
│── House_Price_Prediction.ipynb
│── train.csv
│── README.md
│── requirements.txt
```

---

## 🚀 How to Run
1. Clone the repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run all cells to preprocess the data, train the models, and evaluate the results.

---

## 🎯 Conclusion
This project demonstrates how Machine Learning can accurately predict house prices using property-related features. Among the tested models, the **Random Forest Regressor** achieved the best performance with an **R² score of 0.8927**, making it the most effective model for this dataset.

---

## 👩‍💻 Author
**Shradha Muddappawar**
