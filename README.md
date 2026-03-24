# Fuel Average and Monthly Fuel Cost Predictor (ML Project)

##  Overview

Fuel Average and Monthly Fuel Cost Predictor is a machine learning-based project that predicts a car’s fuel efficiency and estimates monthly fuel expenses based on user-defined inputs.

This project focuses on applying **regression techniques** to solve a real-world problem relevant to car users.

---

##  Features

*  Predict fuel average (km/l) using car specifications
*  Calculate monthly fuel cost
*  Machine Learning model using Random Forest
*  Simple and clean Python implementation

---

##  Machine Learning Model

* Algorithm: **Random Forest Regressor**
* Dataset: Auto MPG Dataset

### Features Used:

* Cylinders
* Displacement (Engine CC)
* Horsepower
* Weight
* Acceleration

---

##  Tech Stack

* Python 
* Pandas
* Matplot
* Seaborn
* Scikit-learn

---

##  How It Works

1. The dataset is loaded and cleaned
2. Features and target variable (mpg) are selected
3. A Random Forest model is trained
4. The model predicts fuel efficiency (MPG)
5. MPG is converted to km/l
6. Monthly fuel cost is calculated using:

Fuel Cost = (Distance / km/l) × Fuel Price

---

##  Example Output

* Predicted MPG: 22.5
* Fuel Average: 9.56 km/l
* Monthly Fuel Cost: 29,288 PKR

---

##  Future Improvements

* Add Streamlit web interface
* Car comparison feature
* Integration with real Pakistani car data
* Visualization and dashboards

---

##  Author

**Muhammad Bilal Ashraf**
* Computer Science Student
* Aspiring AI/ML Engineer

---

##  Support

If you found this project useful, consider giving it a ⭐ on GitHub!
