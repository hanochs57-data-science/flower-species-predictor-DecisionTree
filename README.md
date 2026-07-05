# 🌸 Iris Flower Classification using Decision Tree & FastAPI

A machine learning web application that predicts the species of an Iris flower using a **Decision Tree Classifier**. The application is built with **FastAPI**, **Jinja2**, HTML, and CSS, providing a clean and interactive web interface.

---

##  Project Overview

This project demonstrates the complete deployment pipeline of a machine learning model:

- Train a Decision Tree model on the Iris dataset
- Save the trained model using Joblib
- Load the model in a FastAPI backend
- Create a responsive web interface
- Predict Iris species from user input

The application predicts one of the following species:

- Setosa
- Versicolor
- Virginica

---

##  Features

- Decision Tree Classification
- FastAPI Backend
- Interactive HTML Form
- Responsive CSS UI
- Model loading using Joblib
- Jinja2 Template Rendering
- Easy deployment-ready project structure

---

##  Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| FastAPI | Backend Framework |
| Scikit-learn | Machine Learning |
| Joblib | Model Serialization |
| Jinja2 | HTML Template Engine |
| HTML5 | User Interface |
| CSS3 | Styling |
| Uvicorn | ASGI Server |

---

##  Project Structure

```text
iris_classification/
│
├── app.py
├── model.pkl
├── requirements.txt
├── README.md
│
├── templates/
│     └── index.html
│
└── static/
      └── style.css
```

---

##  Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/iris-classification-fastapi.git

cd iris-classification-fastapi
```

### Create a Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

##  Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install fastapi uvicorn scikit-learn joblib jinja2 python-multipart
```

---

## Run the Application

```bash
uvicorn app:app --reload
```

Open your browser:

```
http://127.0.0.1:8000
```

---

##  Application Workflow

```
User Input

↓

HTML Form

↓

FastAPI Backend

↓

Load model.pkl

↓

Decision Tree Prediction

↓

Predicted Species

↓

Display Result
```

---

##  Input Features

The model expects four numerical inputs:

| Feature | Description |
|----------|-------------|
| Sepal Length | Length of sepal (cm) |
| Sepal Width | Width of sepal (cm) |
| Petal Length | Length of petal (cm) |
| Petal Width | Width of petal (cm) |

---

## 🌼 Output

The application predicts one of:

- Setosa
- Versicolor
- Virginica

---

## 📖 API Endpoints

### Home Page

```
GET /
```

Returns the prediction interface.

---

### Predict Species

```
POST /predict
```

Accepts:

- sepal_length
- sepal_width
- petal_length
- petal_width

Returns the predicted Iris species.

---

##  Learning Outcomes

This project helped demonstrate:

- Machine Learning model deployment
- FastAPI fundamentals
- Model serialization with Joblib
- HTML form handling
- Template rendering using Jinja2
- Static file serving
- Building production-ready project structures

---

##  Future Improvements

- Display prediction confidence
- Feature importance visualization
- Decision Tree visualization
- REST API returning JSON responses
- React frontend integration
- Docker containerization
- Cloud deployment (Render/Railway/Hugging Face Spaces)
- Input validation and error handling
- Dark/Light mode

---

## 📸 Preview

![alt text](<interface.png>)
```

---

##  License

This project is intended for educational and portfolio purposes.

---

##  Author

**Hanoch Shetty**

B.Sc. Information Technology Student

Interested in Machine Learning, Data Science, AI Engineering, and Full-Stack ML Deployment.

---

 If you found this project useful, consider giving it a star!