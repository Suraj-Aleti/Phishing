# ??? Phishing-Detector-API

An AI-powered cybersecurity tool that analyzes URLs to detect phishing attempts. This project uses a **Random Forest Classifier** to identify malicious patterns and **Fuzzy String Matching** to detect brand typosquatting.

## ?? Key Features

* **Machine Learning Detection:** Uses a Random Forest model trained on 10,000 samples to analyze URL structures.
* **Typosquatting Analysis:** Powered by \apidfuzz\ to detect URLs that are "near-misses" of famous brands (e.g., \walmrt.com\ vs \walmart.com\).
* **Flask API:** A lightweight REST API that allows other applications to send URLs for real-time analysis.
* **Feature Extraction:** Extracts 10 key indicators of phishing, including URL length, suspicious subdomains, and free hosting keywords.

## ??? Setup & Installation

1. **Clone the repository:**
   \\\ash
   git clone https://github.com/Suraj-Aleti/Phishing.git
   cd Phishing
   \\\

2. **Install dependencies:**
   \\\ash
   pip install -r requirements.txt
   \\\

3. **Run the API:**
   \\\ash
   python phishing_detector.py
   \\\

## ?? Testing the API
Once the server is running, use PowerShell to test a URL:

\\\powershell
Invoke-WebRequest -Uri http://127.0.0.1:5000/analyze \
    -Method POST \
    -ContentType "application/json" \
    -Body '{"url": "http://secure-login-walmrt.xyz"}'
\\\

---
Developed by [Suraj-Aleti](https://github.com/Suraj-Aleti)
