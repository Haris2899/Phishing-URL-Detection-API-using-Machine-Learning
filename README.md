# 🛡️ Phishing URL Detection API

A **Machine Learning-powered** backend system that analyzes **URL structures** to detect **phishing** or **scam** links 🔍.  
The model evaluates URL features such as **length**, **special characters**, and **HTTPS usage** to classify links as **“Safe” ✅** or **“Phishing” 🚨**.  
The service is exposed as a **REST API** for easy integration into other applications.

---

## 🚀 Features
- 🔗 **URL Analysis** – Evaluates structure, patterns, and key attributes
- 🤖 **ML-based Classification** – Safe ✅ or Phishing 🚨
- 📊 **Feature Extraction** – URL length, special characters, HTTPS usage, domain age, etc.
- 🌐 **REST API** – Seamless integration with other apps
- 📝 **Response Includes** – Prediction & a short explanation

---

## 🛠 Tech Stack
- **Python 3.x**
- **Flask** / **FastAPI** – REST API framework
- **Scikit-learn** – Machine Learning
- **Pandas**, **NumPy** – Data processing
- **Pickle / Joblib** – Model serialization
- **Requests** – API testing


---

## ⚙️ Installation & Setup

1️⃣ **Clone the repository**  
```bash
git clone https://github.com/yourusername/phishing-url-detector.git
cd phishing-url-detector

curl -X POST http://127.0.0.1:5000/predict \
     -H "Content-Type: application/json" \
     -d '{"url": "http://example.com/login"}'

{
  "url": "http://example.com/login",
  "prediction": "Phishing 🚨",
  "explanation": "URL contains suspicious keywords and lacks HTTPS."
}

Model Workflow
Data Collection – Phishing & legitimate URLs dataset

Feature Extraction – Length, HTTPS, special chars, suspicious words

Model Training – Random Forest / Logistic Regression

Model Evaluation – Accuracy, precision, recall

Deployment – REST API for real-time predictions



