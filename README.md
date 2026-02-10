#  Gaming Anxiety Risk Prediction System

**Full-Stack Machine Learning Web Application**  
Predicts anxiety risk among gamers based on their habits, lifestyle, and demographic factors.

---

## 📝 Project Overview
This project is a production-ready web application that leverages machine learning to provide mental health insights to gamers. Users can assess their anxiety risk and receive personalized recommendations.  

The system combines a **React.js frontend**, **FastAPI backend**, and a **Random Forest ML model** for real-time predictions.

---

## 🎯 Problem Statement
The gaming industry is growing rapidly, but excessive gaming can affect mental health. This project provides an accessible tool to monitor anxiety risk and promotes awareness of psychological well-being among gamers.

---

## 🛠️ Tech Stack

**Frontend:**  
- React.js 19.2.4  
- React Router v7  
- Context API (AuthContext)  
- Axios, CSS3  

**Backend:**  
- FastAPI  
- Uvicorn  
- SQLite with SQLAlchemy ORM  
- JWT Authentication (python-jose)  
- bcrypt password hashing  

**Machine Learning:**  
- Python (pandas, NumPy)  
- scikit-learn (RandomForestClassifier)  
- StandardScaler, SelectKBest, RandomizedSearchCV  
- joblib for model serialization  

**Other Tools:**  
- Git, npm, pip  
- openpyxl (for Excel data processing)

---

## 📊 ML Model Details
- **Algorithm:** RandomForestClassifier  
- **Performance:** 88.93% ROC-AUC, 81.55% accuracy  
- **Prediction Features (7):**  
  1. Gaming Hours  
  2. Sleep Hours  
  3. Age  
  4. Gender  
  5. Competitive Gaming  
  6. Social Interaction  
  7. Stress Level  

- **Pipeline:** StandardScaler → SelectKBest → RandomForestClassifier  
- **Hyperparameter Tuning:** RandomizedSearchCV with 5-fold CV  

---

## 💡 Key Features
- Secure registration & JWT authentication  
- Real-time anxiety risk prediction  
- Risk level categorization: Low, Moderate, High, Very High  
- Prediction history tracking  
- Personalized recommendations  
- Responsive frontend UI  
- RESTful API architecture  

---


## 📈 Learning Outcomes
- Full-stack development with Python (FastAPI) and JavaScript (React.js)  
- ML model development, evaluation, and deployment  
- API design and integration  
- Database design and ORM usage  
- JWT authentication and secure sessions  
- Responsive web design principles  


## 📚 References
- scikit-learn documentation: https://scikit-learn.org/  
- FastAPI documentation: https://fastapi.tiangolo.com/  
- React.js documentation: https://reactjs.org/  

---

## ⚡ Author
**Abdul Wahab** – Data Science & Full-Stack ML Enthusiast  
