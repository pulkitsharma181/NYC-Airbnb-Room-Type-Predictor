# 🏠 NYC Airbnb Room Type Predictor

### Machine Learning | Python | Scikit-learn | FastAPI | HTML | CSS | JavaScript

A Machine Learning project that predicts the room type of Airbnb listings in New York City based on property details, pricing, location, availability, and customer reviews.

The model classifies listings into three categories:
- Entire home/apt
- Private room
- Shared room

## 🚀 Project Overview

The objective of this project is to build a classification model that can predict Airbnb room types using listing-related features.

The project covers the complete Machine Learning lifecycle, from Exploratory Data Analysis (EDA) and data preprocessing to model training, evaluation, and deployment using FastAPI.

## 🎯 Key Features

- Exploratory Data Analysis (EDA)
- Data Cleaning and Feature Engineering
- Missing Value Handling
- Outlier Treatment
- Feature Scaling and Encoding
- Multiple Machine Learning Algorithms
- Hyperparameter Tuning
- Model Evaluation
- FastAPI Backend
- Interactive Web Interface
- Real-time Room Type Prediction with Class Probabilities

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Saving | Joblib |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Environment | Jupyter Notebook |

## 📊 Dataset

**NYC Airbnb Open Data (2019)**

Source: [Kaggle - New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)

The dataset contains Airbnb listing information, including:
- Latitude and Longitude
- Price
- Minimum Nights
- Number of Reviews
- Reviews Per Month
- Host Listings Count
- Availability
- Neighbourhood Group
- Neighbourhood

**Target Variable:** `room_type`

## ⚙️ Machine Learning Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis
3. Data Cleaning and Preprocessing
4. Feature Engineering
5. Train-Test Split
6. Feature Transformation using ColumnTransformer
7. Model Training and Comparison
8. Hyperparameter Tuning using RandomizedSearchCV
9. Model Evaluation
10. Model Serialization using Joblib
11. Deployment using FastAPI

## 🤖 Machine Learning Algorithms

The following algorithms were explored:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

**Model Optimization:**
- Stratified Cross-Validation
- Class Weight Balancing
- RandomizedSearchCV
- Macro F1-Score Evaluation

The final trained preprocessing and classification pipeline is saved as `Model_Pipeline.pkl`.

## 📁 Project Structure

```text
NYC-Airbnb-Room-Type-Predictor/
│
├── notebooks/
│   └── nyc_airbnb_room_type_classification.ipynb
│
├── backend/
│   ├── main.py
│   ├── Model_Pipeline.pkl
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/NYC-Airbnb-Room-Type-Predictor.git
```

### 2. Navigate to the Backend

```bash
cd NYC-Airbnb-Room-Type-Predictor/backend
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the FastAPI Server

```bash
uvicorn main:app --reload
```

The API will run at:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Run the Frontend

Open `frontend/index.html` in your browser.

Make sure the API URL in `frontend/script.js` points to your running backend.

## 🔮 API Prediction

**Endpoint:**

```text
POST /predict
```

**Example Input:**

```json
{
  "latitude": 40.7128,
  "longitude": -74.0060,
  "price": 150,
  "minimum_nights": 3,
  "number_of_reviews": 24,
  "reviews_per_month": 1.2,
  "calculated_host_listings_count": 1,
  "availability_365": 180,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Harlem"
}
```

**Response:**

The API returns:
- Predicted room type
- Probability scores for each room type

## 📈 Model Evaluation

The project uses the following evaluation techniques:

- Accuracy Score
- Macro F1-Score
- Confusion Matrix
- Stratified Cross-Validation

Macro F1-Score is used during model selection and hyperparameter tuning to account for class imbalance.

## 🌟 Future Improvements

- Improve model performance through additional feature engineering.
- Add interactive data visualizations.
- Explore advanced classification algorithms.
- Improve prediction accuracy for minority classes.
- Enhance frontend user experience.

## 👨‍💻 Author

**Pulkit Sharma**

Aspiring Data Analyst | AI & Machine Learning Enthusiast

Interested in Data Science, Machine Learning, Python, and Generative AI.

---

⭐ If you find this project useful, don't forget to star the repository!

**Turning Data into Insights with Machine Learning.**