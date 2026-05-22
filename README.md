# Cryptocurrency Price Prediction using LSTM
## Overview

This project focuses on predicting cryptocurrency prices using a Long Short-Term Memory (LSTM) deep learning model. The system is designed to analyze historical Bitcoin price trends and forecast future closing prices using time-series forecasting techniques.

The model was developed using Python and deep learning libraries such as TensorFlow and Keras, along with data preprocessing and visualization tools including Pandas, NumPy, Matplotlib, and yfinance.

---

## Project Objective

Cryptocurrency markets are highly volatile and difficult to predict using traditional statistical methods. This project aims to:

* Analyze historical cryptocurrency price data
* Preprocess and normalize large-scale time-series data
* Train an LSTM neural network for sequential learning
* Predict future Bitcoin closing prices
* Evaluate prediction accuracy using regression metrics
* Visualize actual vs predicted price trends

---

## Problem Statement

Traditional machine learning algorithms struggle to capture long-term dependencies in sequential financial data due to the highly dynamic and temporal nature of cryptocurrency markets.

The objective of this project is to build a deep learning-based forecasting model capable of learning historical price patterns and generating reliable future price predictions using LSTM networks.

---

## Technologies Used

| Category                 | Technologies            |
| ------------------------ | ----------------------- |
| Programming Language     | Python                  |
| Deep Learning            | TensorFlow, Keras       |
| Data Processing          | Pandas, NumPy           |
| Data Visualization       | Matplotlib              |
| Data Collection          | yfinance                |
| Machine Learning Concept | Time Series Forecasting |

---

## Dataset Information

The dataset consists of historical Bitcoin market data collected over more than 5 years.

### Features Used

* Open Price
* High Price
* Low Price
* Close Price
* Adjusted Close Price
* Volume

### Dataset Statistics

* Total Records: 2674+
* Time Span: 5+ Years
* Training Split: 80%
* Testing Split: 20%

The project primarily uses the **Close Price** feature for forecasting.

---

## Project Workflow

### 1. Data Collection

Historical Bitcoin price data is collected using the `yfinance` library.

### 2. Data Preprocessing

The preprocessing pipeline includes:

* Filtering relevant features
* Handling sequential data
* Feature normalization using MinMaxScaler
* Creating sliding window sequences
* Splitting data into training and testing sets

### 3. Sequence Generation

The model uses the previous 60 days of Bitcoin closing prices to predict the next day's price.

### 4. Model Architecture

The project uses a stacked LSTM architecture consisting of:

* LSTM Layer (50 Units)
* Dropout Layer
* Second LSTM Layer
* Dense Layer
* Output Layer

The model is compiled using:

* Optimizer: Adam
* Loss Function: Mean Squared Error (MSE)

### 5. Model Training

The model is trained using:

* Early stopping for preventing overfitting
* Multiple epochs for convergence optimization
* Batch learning for efficient training

### 6. Prediction & Evaluation

The trained model predicts future Bitcoin prices and compares predictions against actual values.

---

## LSTM Architecture


LSTM (Long Short-Term Memory) networks are a type of Recurrent Neural Network (RNN) designed to learn long-term dependencies in sequential data.

In this project, LSTM helps the model understand historical price movements and temporal dependencies in cryptocurrency market behavior.

---

## Model Performance

### Achieved Results

| Metric                  | Value               |
| ----------------------- | ------------------- |
| MAE                     | 1.8%                |
| RMSE                    | 0.021               |
| Data Processed          | 10,000+ Data Points |
| Training Loss Reduction | 18%                 |

The model demonstrated reliable prediction capability on unseen testing data.

---

## Notebook Outputs

### Close Price Visualization

The notebook visualizes Bitcoin closing prices over time to identify market trends and volatility.

<img width="967" height="513" alt="close price" src="https://github.com/user-attachments/assets/e4e58301-de5e-422a-bddb-fd9903aacf0b" />


### Training Loss Graph

The model training process includes plotting epoch-wise loss curves to analyze convergence behavior.
<img width="417" height="262" alt="image" src="https://github.com/user-attachments/assets/36dbe08d-a304-44e4-9285-4bc829c659bc" />


### Actual vs Predicted Prices

The notebook compares:

* Actual Bitcoin prices
* Predicted Bitcoin prices

This helps evaluate how closely the model follows real market trends.
<img width="880" height="332" alt="train vs test1" src="https://github.com/user-attachments/assets/d357b161-1c3b-4e20-ab85-0d2902dc0e72" />


### Future Price Prediction

The model predicts the next day's Bitcoin closing price using the previous 60 days of market data.

Example notebook prediction output:

```python
[[42736.152]]
```
Actual price today:
<img width="878" height="602" alt="download" src="https://github.com/user-attachments/assets/dd38e94e-aa2e-4134-af2b-f719a5024f8d" />

---

## Key Learning Outcomes

Through this project, the following concepts were implemented and understood:

* Time Series Forecasting
* Deep Learning for Sequential Data
* LSTM Neural Networks
* Data Normalization
* Sequence Windowing
* Model Evaluation Metrics
* Financial Data Visualization
* Real-world AI Model Deployment Workflow

---

## Required Libraries

```
python
tensorflow
keras
numpy
pandas
matplotlib
yfinance
scikit-learn
```

---

## Future Improvements

Potential enhancements for this project include:

* Integration of sentiment analysis from social media/news
* Hyperparameter optimization
* Real-time prediction dashboard
* Transformer-based forecasting models
* Deployment using Flask or Streamlit

---


## Conclusion

This project demonstrates the practical application of deep learning and LSTM networks in financial time-series forecasting. By leveraging historical cryptocurrency data and sequential learning techniques, the model successfully captures market patterns and predicts future Bitcoin prices with promising accuracy.

The project also highlights essential machine learning workflow stages including data preprocessing, model development, training optimization, evaluation, and visualization.

---

## Author

**Cheedu Krishna Sathvik Reddy**
* B.Tech CSE (AI & ML)
* VNR Vignana Jyothi Institute of Engineering and Technology
* Hyderabad, India
