 <div align="center">

<img src="assets/netsense-banner.svg" alt="NetSense AI — Network Traffic Forecasting and Anomaly Detection" width="100%" />

### Network Traffic Forecasting & Anomaly Detection

**An applied deep-learning project for learning network traffic patterns, forecasting KPI time series, and exploring residual-based anomaly detection.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow%2FKeras-Deep%20Learning-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Time Series](https://img.shields.io/badge/Time%20Series-Forecasting-0B8F87?style=flat-square)](#methodology)
[![Status](https://img.shields.io/badge/Project-Academic%20Research-536DFE?style=flat-square)](#project-overview)

**[Explore the repository](#repository-structure) · [Visit the live website](#interactive-project-website) · [Run the notebook](#run-the-machine-learning-notebook)**

</div>

---

## Project overview

**NetSense AI** investigates how deep learning can be used to understand network-operator Key Performance Indicator (KPI) time series. The workflow trains separate **Long Short-Term Memory (LSTM)** forecasting models, evaluates their predictions, and studies whether forecasting errors (residuals) can help reveal unusual behavior.

The submission combines the original research notebook, dataset package and access notes, trained Keras models, evaluation tables, result visualizations, presentation materials, and a bilingual project website.

> **Scope:** This is an offline research and demonstration project. It does not connect to a live telecom network, stream live traffic, or run the trained models from the website.

## At a glance

| Component | Project implementation |
|---|---|
| Problem area | Network KPI time-series analysis |
| Forecasting approach | LSTM neural networks |
| Forecast targets | Internet traffic, downstream traffic, active sessions, and VPN traffic |
| Sampling interval | Five minutes (dataset description) |
| Input sequence | 24 time steps |
| Data split | Chronological 70% / 15% / 15% |
| Anomaly analysis | Forecast-residual-based strategies |
| Deliverables | Notebook, trained models, CSV results, plots, presentation, bilingual website |

## Workflow and architecture

```mermaid
flowchart TD
    A[Network KPI time-series data] --> B[Data inspection and preprocessing]
    B --> C[Chronological train / validation / test split]
    C --> D[Normalization using training data]
    D --> E[Sliding windows: 24 time steps]
    E --> F[Four KPI-specific LSTM forecasting models]
    F --> G[Predicted KPI values]
    G --> H[Residual calculation]
    H --> I[Experimental anomaly strategies]
    I --> J[Evaluation tables and visualizations]
    J --> K[Bilingual results website]
```

## Dataset

The project uses the **Network Operator KPIs Time Series Dataset** hosted on Zenodo.

- **Source:** [Zenodo record 8147768](https://zenodo.org/records/8147768)
- **License:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)
- **Sampling interval:** Five minutes, as described in the project dataset documentation.
- **Project KPI series:** Internet traffic, active client sessions, VPN traffic, and downstream traffic.

The dataset archive and its access information are included under `01_Source_Code/data/`. Please review `DATA_ACCESS.md` and the dataset's license before reusing or redistributing the data.

## Methodology

### 1. Data preparation

The notebook loads and inspects the KPI time series, prepares the data for temporal modelling, and creates chronological training, validation, and test partitions (70% / 15% / 15%). Normalization statistics are derived from the training data to avoid using future partitions when fitting the scaler. Sliding windows provide the historical context for each forecast.

### 2. LSTM forecasting

Four separate forecasting models are used, one for each KPI series. The documented model configuration is:

| Setting | Value |
|---|---:|
| Input window | 24 time steps |
| LSTM units | 32 |
| Dropout | 0.1 |
| Output | Dense layer |
| Optimizer | Adam |
| Learning rate | 0.0005 |
| Loss | Mean Squared Error (MSE) |

The notebook also evaluates forecasting against a persistence baseline. The saved `.keras` files are provided in `01_Source_Code/models/`.

### 3. Residual-based anomaly experiments

Forecast residuals represent the difference between observed and predicted values. The project explores three approaches for flagging unusual residual behavior:

1. **Point-based detection** — flags individual residual observations according to a thresholding rule.
2. **Moving-average strategy** — uses a moving-average residual signal to identify unusual behavior.
3. **Consecutive-anomaly filtering** — applies a five-point consecutive-condition rule to reduce isolated flags.

These are experimental approaches evaluated in the notebook; they should not be interpreted as a production-ready network intrusion detection system.

## Results and visual analysis

The figures below are the original plots included in the repository. They provide a visual view of the data, forecasting behavior, and anomaly-strategy comparisons.

### Dataset overview

<div align="center">
  <img src="01_Source_Code/results/plots/dataset_overview_r1_s1.png" alt="Dataset overview" width="92%" />
  <br/><sub>Overview of the dataset series used in the experiments.</sub>
</div>

### Forecasting: actual vs. predicted

<table>
  <tr>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/internet_actual_vs_predicted.png" alt="Internet traffic actual versus predicted" width="100%"/><br/><sub>Internet traffic</sub></td>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/downstream_actual_vs_predicted.png" alt="Downstream traffic actual versus predicted" width="100%"/><br/><sub>Downstream traffic</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/sessions_actual_vs_predicted.png" alt="Active sessions actual versus predicted" width="100%"/><br/><sub>Active sessions</sub></td>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/vpn_actual_vs_predicted.png" alt="VPN traffic actual versus predicted" width="100%"/><br/><sub>VPN traffic</sub></td>
  </tr>
</table>

### Forecasting error metrics

<table>
  <tr>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/forecasting_mae.png" alt="Forecasting MAE" width="100%"/><br/><sub>Mean Absolute Error (MAE)</sub></td>
    <td align="center" width="50%"><img src="01_Source_Code/results/plots/forecasting_rmse.png" alt="Forecasting RMSE" width="100%"/><br/><sub>Root Mean Squared Error (RMSE)</sub></td>
  </tr>
</table>

### Anomaly strategy comparison

<div align="center">
  <img src="01_Source_Code/results/plots/anomaly_strategy_f1.png" alt="Anomaly strategy F1 comparison" width="82%" />
  <br/><sub>F1-score comparison across the evaluated anomaly strategies.</sub>
</div>

<div align="center">
  <img src="01_Source_Code/results/plots/anomaly_precision_recall.png" alt="Anomaly precision and recall comparison" width="82%" />
  <br/><sub>Precision and recall comparison.</sub>
</div>

For the underlying numerical results, see the CSV files in `01_Source_Code/results/`, including the test forecasting results and anomaly strategy comparisons.

## Interactive project website

The `02_Website/` directory contains a responsive, bilingual (Arabic/English) website for presenting the project, methodology, model configuration, and experimental outputs. It includes result tables, the original plots, and a small educational residual-threshold demonstration.

### 🌐 Live Website

Explore the deployed bilingual website:

**[NetSense AI – Live Website](https://zingy-faloodeh-5678d0.netlify.app)**

The website presents the project overview, methodology, forecasting results, anomaly detection strategies, and an interactive educational demonstration.

### Run locally

Python 3 is required. Open a terminal and run:

```bash
cd 02_Website
python -m http.server 8000
```

Then open **http://localhost:8000** in your browser. Keep the terminal open while browsing; stop the server with `Ctrl + C`.

**Website limitation:** The website is a static front end. Its demonstration is educational and does not load the `.keras` models, perform real model inference, or monitor live network traffic.

## Run the machine-learning notebook

### Environment setup

```bash
cd 01_Source_Code
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install the listed dependencies:

```bash
pip install -r requirements.txt
```

Open `NetSense_AI.ipynb` in Jupyter Notebook or Visual Studio Code and execute the cells in order. Depending on the TensorFlow version, operating system, and available hardware, environment adjustments may be required to load or retrain the saved models.

## Repository structure

```text
NetSense-AI/
├── assets/
│   └── netsense-banner.svg
├── 01_Source_Code/
│   ├── NetSense_AI.ipynb
│   ├── README.md
│   ├── requirements.txt
│   ├── data/
│   │   ├── DATA_ACCESS.md
│   │   └── network_operator_KPIs_time_series_dataset.zip
│   ├── models/
│   │   ├── internet_lstm.keras
│   │   ├── downstream_lstm.keras
│   │   ├── sessions_lstm.keras
│   │   └── vpn_lstm.keras
│   ├── results/
│   │   ├── plots/
│   │   ├── NetSense_AI_Test_Results.csv
│   │   ├── NetSense_AI_Anomaly_Strategy_Comparison.csv
│   │   └── additional evaluation files
│   └── presentation/
│       ├── NetSense_AI_Final_Presentation.pptx
│       └── NetSense_AI_Final_Presentation202311057.pdf
├── 02_Website/
│   ├── index.html
│   └── README.md
└── README.md
```

## Evaluation notes and limitations

- KPI values are normalized for modelling; they should not automatically be interpreted as physical network units.
- Forecasting quality may differ between KPI series and should be assessed using the supplied test results and plots.
- For the exploratory anomaly experiments, the first 10% of each real series was treated as a normal calibration segment.
- Labeled real-series data were also used during anomaly-strategy parameter experimentation. Consequently, the anomaly results are exploratory and are **not an independent, leakage-free final evaluation**.
- An anomaly interval with an unknown endpoint was excluded from binary evaluation, as documented in the source project.
- Deployment for live monitoring would require a separate data-ingestion pipeline, backend/API, model-inference service, operational validation, and an authorized live data source.

## Reproducibility and responsible use

Use the notebook, dependency list, saved model files, result CSVs, and dataset access notes together when reviewing or reproducing the experiments. Dataset reuse is subject to the original CC BY-NC 4.0 terms. The models and experimental outputs are provided for academic and research demonstration, not as a guarantee of operational network security or service quality.

## Project deliverables

- **Source notebook:** `01_Source_Code/NetSense_AI.ipynb`
- **Trained models:** `01_Source_Code/models/`
- **Evaluation outputs:** `01_Source_Code/results/`
- **Dataset information:** `01_Source_Code/data/DATA_ACCESS.md`
- **Presentation:** `01_Source_Code/presentation/`
- **Bilingual website:** `02_Website/`
- **Live website:** [NetSense AI on Netlify](https://zingy-faloodeh-5678d0.netlify.app)

---

<div align="center">

**NetSense AI**  
*Turning network time series into actionable analytical insight.*

</div>
