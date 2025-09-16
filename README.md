# Churn Predictor

This project is a machine learning pipeline for predicting customer churn using a neural network. It uses Python, pandas, scikit-learn, and TensorFlow/Keras.

## Project Structure

- `data/Churn.csv` — Dataset containing customer information and churn labels.
- `scripts/churn_predictor.py` — Main script for training and evaluating the churn prediction model.
- `Dockerfile` — Containerization setup for running the project in a Docker environment.
- `docker-compose.yaml` — (Optional) Compose file for multi-container setups.

## Features

- Loads and preprocesses customer churn data
- Encodes categorical variables
- Trains a neural network to predict churn
- Evaluates model accuracy

## Requirements

- Python 3.8+
- pandas
- scikit-learn
- tensorflow
        
## Setup

1. Clone the repository:

   ```bash
   git clone <repo-url>
   cd churn_predictor
   ```

2. Create and activate a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install pandas scikit-learn tensorflow
   ```

## Usage

Run the churn predictor script:

```bash
python scripts/churn_predictor.py
```

## Docker Usage

To build and run with Docker:

```bash
docker build -t churn-predictor .
docker run --rm churn-predictor
```

## License

MIT License
