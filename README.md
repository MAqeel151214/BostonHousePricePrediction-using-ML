# 🏡 Boston House Price Prediction

![Python Version](https://img.shields.io/badge/Python-3.7-blue)
![Framework](https://img.shields.io/badge/Framework-Flask-red)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![UI](https://img.shields.io/badge/UI-Modern%20Glassmorphism-brightgreen)

An end-to-end Machine Learning web application designed to predict the median value of houses in Boston suburbs based on various neighborhood features. This project leverages a **Linear Regression** model trained on the classic Boston Housing Dataset.

## 🚀 Features

The application provides a sleek, modern UI built with CSS glassmorphism, where users can input the following 13 features to get an instant, accurate house price prediction:

1. **CRIM**: Per capita crime rate by town
2. **ZN**: Proportion of residential land zoned for lots over 25,000 sq.ft.
3. **INDUS**: Proportion of non-retail business acres per town
4. **CHAS**: Charles River dummy variable (1 if tract bounds river; 0 otherwise)
5. **NOX**: Nitric oxides concentration (parts per 10 million)
6. **RM**: Average number of rooms per dwelling
7. **AGE**: Proportion of owner-occupied units built prior to 1940
8. **DIS**: Weighted distances to five Boston employment centers
9. **RAD**: Index of accessibility to radial highways
10. **TAX**: Full-value property-tax rate per $10,000
11. **PTRATIO**: Pupil-teacher ratio by town
12. **B**: 1000(Bk - 0.63)^2 where Bk is the proportion of Black residents by town
13. **LSTAT**: % lower status of the population

## 🛠️ Tech Stack

- **Data Science/Machine Learning**: `Pandas`, `NumPy`, `Scikit-Learn`
- **Backend Web Framework**: `Flask`
- **Frontend**: HTML5, CSS3 (Modern Glassmorphism Design, Google Fonts)
- **Deployment Platform**: Heroku (Optional)

## 📁 Project Structure

```text
├── E2E_ML_Project.ipynb  # Jupyter notebook containing EDA and Model Training
├── app.py                # Main Flask application entry point
├── requirments.txt       # Python dependencies
├── Reg_model.pkl         # Pickled Linear Regression Model
├── scaling.pkl           # Pickled StandardScaler for feature scaling
└── templates/            
    └── home.html         # Frontend HTML/CSS UI
```

## ⚙️ Installation & Local Setup

### Prerequisites
- Python 3.7+
- Conda (Miniconda or Anaconda)
- Git

### 1. Clone the Repository
```bash
git clone <your-github-repo-url>
cd Boston-House-Price-Prediction
```

### 2. Create and Activate the Conda Environment
```bash
conda create -p venv python=3.7 -y
conda activate ./venv
```

### 3. Install Dependencies
```bash
pip install -r requirments.txt
```

### 4. Run the Application
Start the Flask development server:
```bash
python app.py
```
*Note: If you run into port conflicts, ensure no other instance is running on port 5000.*

The application will now be running on [http://127.0.0.1:5000/](http://127.0.0.1:5000/). Open this address in your browser to interact with the UI.

## 🌐 Deployment (Heroku)

This project is structured perfectly for deployment on Heroku. To deploy:
1. Create a `Procfile` containing `web: gunicorn app:app`.
2. Ensure `gunicorn` is listed in your `requirments.txt`.
3. Use the Heroku CLI to push your repository to your Heroku app.

---
**Happy Coding & Predicting! 🎉**
