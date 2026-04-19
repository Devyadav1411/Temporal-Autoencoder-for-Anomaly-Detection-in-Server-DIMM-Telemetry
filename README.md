DIMM Anomaly Detection using Temporal Autoencoder

Dissertation Project
End-to-end anomaly detection system for server DIMM telemetry using an LSTM-based Temporal Autoencoder.

--------------------------------------------------

OVERVIEW

This project detects anomalies in server memory (DIMM) telemetry data using a deep learning approach.
A Temporal Autoencoder learns normal behavior patterns and identifies anomalies based on reconstruction error.

--------------------------------------------------

ARCHITECTURE

Pipeline:
Synthetic Data Generator → Data Processing → Temporal Autoencoder → Anomaly Detection → Visualization

- Encoder: LSTM layers compress sequence into latent representation
- Decoder: Reconstructs original sequence
- Detection: Based on reconstruction error (MSE threshold)

--------------------------------------------------

PROJECT STRUCTURE

dissertation_project/

data/              Data generation & preprocessing
model/             LSTM autoencoder & training
detection/         Anomaly detection logic
visualization/     Plots & analysis
app/               Streamlit dashboard

config.py          Configuration file
main.py            Pipeline entry point
requirements.txt

--------------------------------------------------

INSTALLATION

git clone https://github.com/Devyadav1411/dissertation_project.git
cd dissertation_project

python -m venv venv
venv\Scripts\activate   (Windows)

pip install -r requirements.txt

--------------------------------------------------

USAGE

Run full pipeline:
python main.py

Output:
- Synthetic data generation
- Model training
- Anomaly detection
- Evaluation (Precision, Recall, F1-score)
- Visualizations saved in outputs/plots/

Run dashboard:
streamlit run app/app.py

--------------------------------------------------

KEY FEATURES

Synthetic Data Generation:
- 6 telemetry features
- Realistic patterns with noise
- Anomaly types: spike, drift, burst, sensor failure

Temporal Autoencoder:
- LSTM-based encoder-decoder architecture
- Learns temporal dependencies

Anomaly Detection:
- Reconstruction error (MSE)
- Statistical thresholding

Visualization:
- Reconstruction vs original signals
- Error trends
- Confusion matrix

--------------------------------------------------

RESULTS

The model detects anomalies using reconstruction error.

Evaluation Metrics:
- Precision
- Recall
- F1 Score

Outputs:
- Training loss curves
- Reconstruction error plots
- Anomaly-highlighted signals

--------------------------------------------------

TECH STACK

Python
PyTorch
NumPy, Pandas
Matplotlib, Seaborn
Streamlit

--------------------------------------------------
