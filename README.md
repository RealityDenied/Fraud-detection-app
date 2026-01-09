# Fraud Detection App

A Streamlit-based web application for detecting fraudulent transactions using machine learning.

## Features

- Upload CSV files with transaction data
- Real-time fraud prediction using a trained ML model
- Download predictions with fraud probability scores
- Docker support for easy deployment

## Requirements

- Python 3.10+
- See `requirements.txt` for Python dependencies

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd Fraud-detection-app-main
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the Streamlit app:
```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

## Docker Deployment

Build and run with Docker:
```bash
docker build -t fraud-detection-app .
docker run -p 10000:10000 fraud-detection-app
```

The app will be available at `http://localhost:10000`

## Project Structure

- `app.py` - Main Streamlit application
- `fraud_model1.pkl` - Trained fraud detection model
- `fraud_detection_model.ipynb` - Jupyter notebook for model training
- `requirements.txt` - Python dependencies
- `Dockerfile` - Docker configuration

## Model

The app uses a pre-trained machine learning model (`fraud_model1.pkl`) to predict fraud probability for each transaction. Predictions are made with a threshold of 0.5.

## License

[Add your license here]

