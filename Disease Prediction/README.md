# Disease Prediction Web Application

This project is a web-based application for predicting diseases based on user-reported symptoms using machine learning models. The application leverages three different models (Support Vector Machine, Naive Bayes, and Random Forest) to provide a prediction based on the symptoms entered by the user.

## Installation

To run this project locally, follow these steps:

1. **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/disease-prediction.git
    cd disease-prediction
    ```

2. **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3. **Download the trained models and data files:**
   - Ensure `final_svm_model.pkl`, `final_nb_model.pkl`, and `final_rf_model.pkl` are in the project directory.
   - Place `Training.csv` in the project directory.

4. **Run the Flask application:**
    ```bash
    python app.py
    ```

5. **Access the web application:**
   Open your web browser and navigate to `http://127.0.0.1:5000/`.

## Usage

- Navigate to the home page to see the welcome message.
- Go to the prediction page to enter symptoms and get a disease prediction.

## Project Structure

```
disease-prediction/
│
├── templates/
│   ├── index.html          # Home page template
│   └── prediction.html     # Prediction page template
│
├── app.py                  # Main Flask application
├── Training.csv            # Training data
├── final_svm_model.pkl     # Trained SVM model
├── final_nb_model.pkl      # Trained Naive Bayes model
├── final_rf_model.pkl      # Trained Random Forest model
├── encoder_classes.npy     # Encoder classes file
├── requirements.txt        # Project dependencies
└── README.md               # This file
```
