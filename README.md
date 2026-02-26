# Track-1-IndiaAl-Impact-GenAI-Hackathon
# 🌾 AgriVision — AI-Powered Crop Classification

### *See from Space, Grow with Grace*

![AgriVision Logo](Logo%20design.png)

## 📌 Overview

**AgriVision** is an AI-powered agricultural intelligence system that uses multi-modal satellite imagery and machine learning to classify crop types across small and fragmented farms in Northern India. The platform enables data-driven decisions for farmers, policymakers, and agricultural stakeholders.

---

## 🎯 Problem Statement

Traditional crop monitoring is manual, slow, and inaccurate for fragmented landholdings. There is a need for an automated, scalable solution that can:

* Identify crop types accurately
* Monitor crop diversity and health
* Support policy, insurance, and advisory services

---

## 🚀 Solution

AgriVision leverages satellite imagery and AI models to generate **field-level crop classification maps** with confidence scores and explainable insights.

---

## 🛰️ Data Sources

* Sentinel-1 (SAR)
* Sentinel-2 (Multispectral)
* EOS-4
* ResourceSAT-2
* AgriFieldNet (Radiant Earth + IBM)

---

## 🧠 Methodology

### 🔹 Data Acquisition & Preprocessing

* Clip satellite data to farm boundaries using AgriFieldNet
* Extract vegetation indices:

  * NDVI
  * EVI
  * SAVI
* Normalize SAR backscatter values

### 🔹 Baseline Models

* Random Forest
* XGBoost

### 🔹 Advanced AI Models

* CNN + Transformer time-series models
* Multi-modal fusion of spectral & temporal features

### 🔹 Explainability

* SHAP (feature importance)
* Grad-CAM (visual explanations)

### 🔹 Visualization

* Interactive Streamlit dashboard
* Crop maps & confidence scores

---

## 🛠️ Tech Stack

### 👨‍💻 Languages

* Python
* SQL
* JavaScript / TypeScript (optional frontend)

### 🤖 AI & ML

* PyTorch
* TensorFlow
* fastai
* scikit-learn
* Hugging Face Transformers
* XGBoost

### 🛰️ Geospatial Tools

* GDAL
* Rasterio
* Google Earth Engine
* SentinelHub APIs

### 📊 Visualization

* Matplotlib
* Seaborn
* Plotly / Dash
* Streamlit

### ☁️ Cloud & DevOps

* AWS S3
* Google Cloud Functions
* Docker
* GitHub Actions (CI/CD)

---

## 📊 Expected Outcomes

✔ Field-level crop classification maps
✔ Confidence scores for predictions
✔ Explainable AI insights for stakeholders
✔ Interactive visualization dashboard
✔ Improved accuracy for minor crops

---

## 🌍 Impact

AgriVision supports:

* Precision agriculture
* Food security monitoring
* Crop insurance validation
* Government policy planning
* Sustainable farming practices

---

## 📂 Project Structure

```text
AgriVision/
│
├── data/
├── notebooks/
├── models/
├── dashboard/
├── Logo design.png
└── README.md
```

---

## 🚀 How to Run (Prototype)

### 🔹 Clone Repository

```bash
git clone https://github.com/yourusername/AgriVision.git
cd AgriVision
```

### 🔹 Install Requirements

```bash
pip install -r requirements.txt
```

### 🔹 Run Dashboard

```bash
streamlit run dashboard/app.py
```

---

## 🔮 Future Enhancements

* 🌦️ Real-time weather integration
* 📱 Mobile app for farmers
* 🌍 Pan-India deployment
* 🤖 Improved deep learning models
* 📡 Real-time satellite ingestion

---

## 🏷️ Tagline

**See from Space, Grow with Grace**
