<img width="1920" height="1243" alt="Screenshot 2026-12-28 at 23 15 58" src="https://github.com/user-attachments/assets/af34854f-e615-4275-8513-bc94e9ff2a73" /># 🧠 Student Mental Health Prediction – Machine Learning Project

An end-to-end Machine Learning web application that explores the relationship between students' social media usage, lifestyle habits, and mental well-being.

The application uses a trained Machine Learning model to predict a student's mental health score based on factors such as social media usage, sleep, study hours, physical activity, and stress level.

 🌐 Live Application

🚀 Live Website: https://mental-health-score-2-2umh.onrender.com

Backend: https://mental-health-score-1-h1sm.onrender.com


📌 Project Overview

Social media has become an important part of students' everyday lives. At the same time, lifestyle habits such as sleep, physical activity, study routines, and stress can be associated with mental well-being.

The goal of this project is to explore these relationships using data analysis and Machine Learning.

I built a regression-based prediction system that takes student information as input and estimates a mental health score. The model is integrated into a web application, allowing users to enter their details and view the prediction through a simple interface.

 ✨ Key Features

- Predicts student mental health scores using Machine Learning.
- Takes social media usage and lifestyle habits into consideration.
- Interactive and user-friendly web interface.
- Real-time communication between frontend and backend.
- REST API developed using FastAPI.
- Input validation and error handling.
- Deployed backend using Render.

 📊 Dataset and Features

The project uses the **Student Social Media And Mental Health Impact** dataset from kaggle.

The model considers the following information:

| Feature | Description |
|---|---|
| Age | Student's age |
| Gender | Gender |
| Country | Country of residence |
| Academic Level | Current academic level |
| Most Used Platform | Frequently used social media platform |
| Purpose of Use | Main purpose of social media usage |
| Average Daily Usage Hours | Daily time spent on social media |
| Daily Unlocks | Number of daily phone unlocks |
| Study Hours | Daily study duration |
| Physical Activity Hours | Daily physical activity |
| Sleep Hours per Night | Average sleep duration |
| Stress Level | Reported stress level |

## 🔍 Exploratory Data Analysis

Before training the model, I explored the dataset to understand patterns and relationships between different variables.

Some of the analysis included:

- Distribution of mental health scores.
- Social media platform usage among students.
- Relationship between stress levels and mental health scores.
- Relationship between physical activity and mental health.
- Correlation analysis between numerical features.
- Distribution of daily social media usage.

## ⚙️ Machine Learning Approach

The project follows a complete Machine Learning pipeline:

**1. Data Cleaning**
- Removed duplicate records.
- Handled data inconsistencies.
- Processed numerical and categorical features.

**2. Feature Engineering and Preprocessing**
- Applied log transformation to study hours.
- Used StandardScaler for numerical features.
- Applied One-Hot Encoding to nominal categorical features.
- Applied ordinal encoding to stress levels.
- Used a preprocessing pipeline to maintain consistent transformations.

**3. Model Training**

Experimented with the following regression algorithms:

- Linear Regression
- Random Forest Regressor

**4. Hyperparameter Tuning**

Used RandomizedSearchCV with cross-validation to explore suitable Random Forest hyperparameters.

**5. Model Evaluation**

Evaluated model performance using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## 🏗️ Application Architecture

The application follows a frontend–backend architecture:

1. Users access the website through the frontend.
2. The frontend is built using HTML, CSS, and JavaScript.
3. Users enter their lifestyle and social media usage details.
4. JavaScript sends the input data to the FastAPI backend through an HTTP POST request.
5. The backend validates the data and passes it to the saved Machine Learning model.
6. The model generates a predicted mental health score.
7. The prediction is returned as a JSON response and displayed on the website.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Frontend | HTML, CSS, JavaScript |
| Backend | FastAPI |
| Model Saving | Joblib |
| Deployment | Render |
| Notebook Environment | Jupyter Notebook |

## 📂 Project Structure

```text
Student-Mental-Health-Prediction/
│
├── ML_Project.ipynb
├── Mental_Health_Model.pkl
├── main.py
│
├── index.html
├── style.css
├── script.js
│
└── README.md
```

## 🚀 Running the Project Locally

**Step 1: Clone the repository**

```bash
git clone <your-github-repository-url>
cd <repository-name>
```

**Step 2: Install dependencies**

```bash
pip install fastapi uvicorn pandas numpy scikit-learn joblib
```

**Step 3: Start the backend**

```bash
uvicorn main:app --reload
```

**Step 4: Open the API documentation**

Visit:

```text
http://127.0.0.1:8000/docs
```

**Step 5: Run the frontend**

Open `index.html` in your browser. Make sure the frontend is configured to call the correct backend URL.

## 🔌 API Details

**Endpoint:** `POST /predict`

The API accepts student information and returns a predicted mental health score.

Example response:

```json
{
  "predicted_mental_health_score": 6.25
}
```

*The value is illustrative; the actual prediction depends on the submitted input.*

## ☁️ Deployment

The backend API and frontend is deployed using **Render**.

- Backend hosting: Render
- API framework: FastAPI
- Model loaded using Joblib
- Frontend communicates with the deployed API using JavaScript fetch requests.



## 🔮 Future Improvements

- Experiment with additional regression algorithms.
- Improve prediction performance through further feature engineering.
- Add model explainability to understand the influence of individual features.
- Expand the dataset to improve model generalisation.
- Improve the visualisation and presentation of prediction results.

## ⚠️ Disclaimer

This project is developed for educational and Machine Learning demonstration purposes. The predicted score is an estimate based on the trained model and is not a medical diagnosis or clinical mental health assessment.

---

**Built with Python, Machine Learning, FastAPI, HTML, CSS, and JavaScript.**
