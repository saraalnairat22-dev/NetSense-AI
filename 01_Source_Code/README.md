# NetSense AI
## Network Traffic Forecasting and Anomaly Detection

### Project Overview
NetSense AI is a Deep Learning project designed to forecast
network Key Performance Indicators (KPIs) and identify unusual
patterns in network traffic.

The project uses LSTM (Long Short-Term Memory) neural networks
for time-series forecasting and residual-based methods for
anomaly detection.

### Dataset
Name: Network operator KPIs time series dataset
Source: https://zenodo.org/records/8147768
License: CC BY-NC 4.0

The dataset contains network measurements collected every
5 minutes, including:
- Internet traffic
- Active client sessions
- VPN traffic
- Downstream traffic

### Methodology
1. Data loading and preprocessing.
2. Chronological train/validation/test split (70/15/15).
3. Normalization using training data statistics.
4. Time-series window creation (24 time steps).
5. Training four separate LSTM forecasting models.
6. Evaluation against a persistence baseline.
7. Residual-based anomaly detection experiments.

### Model Architecture
- Input window: 24 time steps
- LSTM layer: 32 units
- Dropout: 0.1
- Dense residual output
- Optimizer: Adam
- Learning rate: 0.0005
- Loss: Mean Squared Error

### Forecasting Results
See:
- results/NetSense_AI_Test_Results.csv
- results/plots/

### Anomaly Detection
Three strategies were explored:
- Point-based detection
- Moving average
- Consecutive anomaly filtering (5 points)

The anomaly detection results are exploratory because the
labeled real-series data were also used during parameter
experimentation. Results should not be interpreted as an
independent final evaluation.

### Project Structure
- models/: Trained KPI models
- results/: Evaluation CSV files and plots
- report/: Project report
- NetSense_AI.ipynb: Source notebook

### Limitations
- KPI values are normalized, not physical network units.
- Anomaly detection performance varies across KPI types.
- The first 10% of each real series was assumed to be a
  normal calibration period in the exploratory experiments.
- The dataset contains an anomaly interval with an unknown
  endpoint, which was excluded from binary evaluation.

### Dataset Citation
Network operator KPIs time series dataset.
Zenodo. https://zenodo.org/records/8147768

License: Creative Commons Attribution-NonCommercial 4.0.