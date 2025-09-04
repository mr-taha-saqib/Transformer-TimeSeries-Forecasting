# Transformer-Based Time Series Forecasting

## 📌 Overview
This repository contains an implementation and experimentation notebook (`.ipynb`) for **time series forecasting using transformer-based architectures**. The project demonstrates how to preprocess time series data, build and train transformer models, and evaluate forecasting performance with state-of-the-art methods, including concepts inspired by **HYDRA**.

---

## 📂 Code Description
The uploaded Jupyter Notebook includes the following key sections:

1. **Data Preprocessing**
   - Handling raw time series datasets  
   - Normalization and sequence windowing  
   - Splitting into training, validation, and test sets  

2. **Model Definition**
   - Transformer-based forecasting models  
   - Configurations for **autoregressive (AR)** and **non-autoregressive (NAR)** transformers  
   - Distributional modeling techniques for robust predictions  

3. **Training**
   - Model training pipeline with logging  
   - Hyperparameter tuning (e.g., learning rate, batch size, number of layers)  
   - Loss functions for optimization (e.g., MSE, distributional losses)  

4. **Evaluation**
   - Metrics: **NRMSE**, **CRPS**, and others  
   - Visualization of predicted vs. actual values  
   - Comparative analysis of AR vs NAR performance  

5. **HYDRA Extensions (if applied)**
   - Hybrid decoding strategies  
   - Adaptive distributional reasoning for long-term and short-term accuracy  
   - Improved robustness in uncertainty modeling  

---

## 📊 Results & Visualizations
- Forecast plots comparing predicted vs. actual series  
- Error distribution and metric comparisons  
- Insights into model robustness under different configurations  

*(Screenshots or plots can be added here for quick reference)*

---

## ⚙️ Key Features
- Transformer-based forecasting pipeline  
- Autoregressive (AR) and non-autoregressive (NAR) models  
- Distributional modeling support  
- Flexible hyperparameter tuning  
- Advanced evaluation metrics (NRMSE, CRPS)  
- Potential integration with **HYDRA methods**  
