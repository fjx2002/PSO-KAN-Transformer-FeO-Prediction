# Accurate Prediction of FeO Content in Sinter Using a Serial KAN-Transformer Model Optimized by Particle Swarm Optimization

This repository contains the official implementation and a sample dataset for the PSO-KAN-Transformer model[cite: 4].

## 📊 Dataset
The `sample_sinter_data.csv` includes 15 core sintering features selected by Maximum Information Coefficient (MIC), such as:
- Fan air volume
- 5# Wind-box negative pressure
- 9-roller speed, etc.[cite: 4]

All data are aligned at a 10-minute sampling frequency and Min-Max normalized[cite: 4].

## 🚀 Environment & Dependency
- OS: Windows 11 / Linux[cite: 4]
- Python 3.10[cite: 4]
- PyTorch 2.1 (CUDA 12.1)[cite: 4]

## 🛠️ Usage
To train the serial model with PSO optimization, run:
```bash
python train.py --window_size 12 --batch_size 32
```[cite: 4]

## 📈 Experimental Results
Our model achieves a high-precision prediction on the test set:
- RMSE: 0.1186
- R²: 0.9542[cite: 4]# PSO-KAN-Transformer-FeO-Prediction
