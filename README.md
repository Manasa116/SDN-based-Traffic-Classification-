# SDN Traffic Classification using Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)](https://tensorflow.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An advanced deep learning framework for classifying **Software-Defined Networking (SDN)** traffic. This project implements and compares three powerful neural network architectures—**Standard LSTM**, **CNN-LSTM**, and an **Optimized ADMM-LSTM (Alternating Direction Method of Multipliers)**—to predict network traffic categories and evaluate performance across accuracy, training speed, latency, and packet loss.

---

##  Project Overview
Software-Defined Networking (SDN) centralizes network control, making traffic classification critical for resource allocation, security, and Quality of Service (QoS) management. 

This repository evaluates:
* **Standard LSTM**: captures temporal dependencies in traffic flows.
* **CNN-LSTM Hybrid**: extracts spatial/local features through 1D Convolutional layers before sequential modeling with LSTM.
* **ADMM-LSTM (Optimized)**: incorporates Alternating Direction Method of Multipliers (ADMM) optimization for extremely rapid and stable convergence with minimal error.

---

##  Dataset Structure
The models are trained on the `sdn_dataset_2022.csv` dataset, which contains flow-level statistical parameters:
* **Features**: Statistical measurements of forward and reverse traffic flows, including:
  * Mean packet length (`forward_pl_mean`, `reverse_pl_mean`)
  * Packet Inter-Arrival Time (PIAT) statistics (`forward_piat_mean`, `reverse_piat_max`)
  * Packets per second (PPS) and Bytes per second (BPS) variances and quartiles.
* **Target Categories**: Class labels for the network traffic type (e.g., `FILE-SKYPE`, etc.).

---

##  Model Architectures

### 1. Standard LSTM
A classic sequential model featuring:
* Deep LSTM layers (128, 64, and 32 units) with L2 regularization
* Dropout layers for overfit prevention
* Fully connected dense layers culminating in a Softmax output

### 2. CNN-LSTM Hybrid
A spatial-temporal architecture comprising:
* Conv1D layers (128, 64, and 32 filters) with MaxPooling
* A Flatten and Reshape layer feeding into dual LSTM layers (64 and 32 units)
* Designed to automatically extract high-level feature representations from raw flow statistics

### 3. Optimized ADMM-LSTM (Recommended)
An state-of-the-art implementation featuring:
* Alternating Direction Method of Multipliers (ADMM) optimizer wrapper
* Batch Normalization for feature stabilization
* Custom proximal updates and momentum scaling for **faster training times** and **superior overall validation accuracy**

---

##  Performance & Results
The models are compared on multiple dimensions:
* **Accuracy**: Overall classification correctness.
* **Errors**: Mean Squared Error (MSE), Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).
* **R² Score**: Goodness-of-fit evaluation.
* **Resource Cost**: Training execution times, simulated latency, and packet loss rate.

Visualizations comparing these factors are saved in the `Results/` directory:
* **Training curves**: Accuracy & Loss
* **Error metrics comparison**: Error Metrics
* **Goodness-of-fit**: R² Score
* **Overhead comparisons**: Training Time & Latency

---

##  Repository Structure
```
CN/
├── sdn_dataset_2022.csv/      # Project dataset directory
│   └── sdn_dataset_2022.csv
├── Results/                   # Evaluation plots and comparison tables
├── Research papers/           # Reference literature and PDFs
├── Report template/           # LaTeX source templates for academic reporting
├── computer_networks (4).py   # Main ML pipeline (training, optimization, comparison)
├── cn_update.py               # Auxiliary updates and utilities
├── CN.ipynb                   # Jupyter notebook execution environment
└── README.md                  # Project documentation (this file)
```

---

##  Getting Started

### Prerequisites
Install the required packages using pip:
```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn scipy
```

### Running the Project
1. **Execute the Python Script**:
   Run the ML pipeline from terminal:
   ```bash
   python "computer_networks (4).py"
   ```
2. **Execute the Jupyter Notebook**:
   Open the interactive environment:
   ```bash
   jupyter notebook CN.ipynb
   ```

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
