
# 🧠 NetSense AI
### Network Traffic Forecasting & Anomaly Detection

<p align="center">
  <img src="https://img.shields.io/badge/AI-Deep%20Learning-8A2BE2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/TensorFlow-Keras-orange?style=for-the-badge&logo=tensorflow"/>
  <img src="https://img.shields.io/badge/Time%20Series-Analysis-success?style=for-the-badge"/>
</p>

<p align="center">
  <b>Turning Network Traffic Data into Intelligent Insights.</b>
</p>

---

## 🌐 About The Project

**NetSense AI** is an Artificial Intelligence and Deep Learning project designed to analyze network traffic time series, forecast network performance indicators, and explore anomaly detection techniques.

The project uses **Long Short-Term Memory (LSTM)** neural networks to learn historical network behavior and predict future KPI values.

By analyzing prediction residuals, the system explores different strategies for identifying unusual network patterns.

### 🎯 Main Objectives

- 📊 Analyze historical network traffic data.
- 🔮 Forecast future network KPIs.
- 🧠 Apply LSTM-based deep learning models.
- 🚨 Explore residual-based anomaly detection.
- 📈 Evaluate and visualize experimental results.
- 🌍 Present the project through a bilingual website.

---

## 🏗️ Project Architecture

```text
       Network KPI Dataset
                |
                v
        Data Preprocessing
                |
                v
      Time-Series Preparation
                |
                v
         LSTM Forecasting
                |
                v
       Predicted KPI Values
                |
                v
       Residual Calculation
                |
                v
       Anomaly Detection
                |
                v
      Evaluation & Results
                |
                v
       Interactive Website
```

---

## 📂 Dataset

The project uses the Network Operator KPIs Time Series Dataset.

🔗 **Dataset:** https://zenodo.org/records/8147768

The dataset provides historical network KPI measurements for time-series analysis and forecasting.

### Dataset Characteristics

- Time-series network measurements.
- Five-minute sampling intervals.
- Multiple network performance indicators.
- Real and generated time-series data included in the project.

---

## 🤖 Deep Learning Approach

### LSTM Forecasting

The project implements four separate LSTM forecasting models to learn temporal patterns in network KPI measurements.

| Parameter | Configuration |
|---|---|
| Model Architecture | LSTM |
| Input Window | 24 time steps |
| LSTM Units | 32 |
| Dropout | 0.1 |
| Optimizer | Adam |
| Learning Rate | 0.0005 |
| Loss Function | Mean Squared Error |

### Anomaly Detection

Anomaly detection is explored through forecasting residuals.

The following strategies are compared:

1. **Point-Based Detection**
2. **Moving Average Detection**
3. **Consecutive Anomaly Filtering**

The experiments evaluate anomaly detection using precision, recall, and F1-score.

---

## 📊 Results & Visualizations

The following figures are generated from the project's experimental results.

### 1. Dataset Overview

<p align="center">
  <img src="01_Source_Code/results/plots/dataset_overview_r1_s1.png" width="90%" alt="Dataset Overview"/>
</p>

### 2. Forecasting Results

<p align="center">
  <img src="01_Source_Code/results/plots/downstream_actual_vs_predicted.png" width="90%" alt="Downstream Forecasting"/>
</p>

<p align="center">
  <img src="01_Source_Code/results/plots/internet_actual_vs_predicted.png" width="90%" alt="Internet Traffic Forecasting"/>
</p>

### 3. Forecasting Evaluation

<p align="center">
  <img src="01_Source_Code/results/plots/forecasting_mae.png" width="80%" alt="Forecasting MAE"/>
</p>

<p align="center">
  <img src="01_Source_Code/results/plots/forecasting_rmse.png" width="80%" alt="Forecasting RMSE"/>
</p>

### 4. Anomaly Detection Evaluation

<p align="center">
  <img src="01_Source_Code/results/plots/anomaly_strategy_f1.png" width="85%" alt="Anomaly Detection F1 Score"/>
</p>

<p align="center">
  <img src="01_Source_Code/results/plots/anomaly_precision_recall.png" width="85%" alt="Precision and Recall"/>
</p>

---

## 🖥️ Interactive Website

The project includes a responsive bilingual website (Arabic & English) that presents the methodology, architecture, and experimental results.

### Website Features

- 🌐 Arabic and English language support.
- 📊 Experimental results dashboard.
- 📈 Data visualization.
- 🧠 Project methodology and architecture.
- 🎨 Responsive dark-themed interface.
- 🚨 Educational anomaly detection demonstration.

### Run Locally

Open the `02_Website` directory in Visual Studio Code.

Run the following command in the terminal:

```powershell
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Press `Ctrl + C` to stop the local server.

> **Note:** The website is a static presentation dashboard. It does not execute the trained TensorFlow/Keras models or provide live network monitoring.

---

## ⚙️ Installation & Usage

### Requirements

- Python 3.x
- Jupyter Notebook
- TensorFlow / Keras
- Libraries listed in `requirements.txt`

### Install Dependencies

```bash
cd 01_Source_Code
pip install -r requirements.txt
```

### Run the Notebook

Open:

```text
NetSense_AI.ipynb
```

Run the notebook cells to explore data preprocessing, forecasting, model evaluation, and anomaly detection experiments.

---

## 📁 Repository Structure

```text
NetSense-AI/
│
├── 01_Source_Code/
│   ├── NetSense_AI.ipynb
│   ├── requirements.txt
│   ├── models/
│   ├── data_real/
│   ├── data_series/
│   └── results/
│       └── plots/
│
├── 02_Website/
│   ├── index.html
│   └── assets/
│
└── README.md
```

---

## ⚠️ Limitations

- The website presents precomputed experimental results.
- The trained models are not executed directly by the website.
- Live network monitoring is not currently implemented.
- Anomaly detection results are experimental and depend on the evaluation methodology.
- Independent validation is necessary before real-world network deployment.

---

## 📚 References

**Dataset:** Network Operator KPIs Time Series Dataset.

**Source:** https://zenodo.org/records/8147768

**License:** CC BY-NC 4.0.

---

## 🇯🇴 Project Submission

NetSense AI is an academic Artificial Intelligence and Deep Learning project combining time-series forecasting, LSTM neural networks, anomaly detection experiments, and interactive visualization.

<p align="center">
  <b>NETSENSE AI</b><br/>
  <i>Intelligent Network Analysis Through Deep Learning 🧠</i>
</p>
