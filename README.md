#  Adversarial-ML Based Zero-Day Attack Detection

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Status](https://img.shields.io/badge/Project-Active-success)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity-critical)
![Model](https://img.shields.io/badge/Model-GAN%20\(FlowGAN\)-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

This project presents an advanced **Adversarial Machine Learning approach** to detect **Zero-Day Cyber Attacks** using **Generative Adversarial Networks (GANs)**.

Unlike traditional intrusion detection systems that rely on known attack signatures, this system learns the underlying patterns of normal network traffic and identifies **previously unseen (zero-day) attacks** as anomalies.

Built using the **CICIDS2017 dataset**, this project simulates real-world cybersecurity threats and provides a scalable AI-driven defense mechanism.

---

## Problem Statement

Traditional security systems fail to detect:

* Unknown attacks (Zero-Day)
* Evolving attack patterns
* Sophisticated adversarial behavior

👉 This project solves it using **GAN-based anomaly detection**, enabling detection of attacks never seen during training.

---

## 🎯 Key Features

*  **Adversarial Learning using FlowGAN architecture**
*  **Zero-Day Attack Detection**
*  Works on real-world **CICIDS2017 dataset**
*  Binary Classification: **BENIGN vs ATTACK**
*  Advanced data preprocessing pipeline
*  Attack-specific extraction:

  * DoS Hulk
  * DDoS
  * PortScan
  * Web Attacks (Brute Force)
*  Structured dataset generation (Train/Test split)
*  Efficient training using **PyTorch**

---



## Tech Stack

* **Language:** Python
* **Frameworks:** PyTorch
* **Libraries:** Pandas, NumPy, Scikit-learn
* **Tools:** Jupyter Notebook, Git
* **Dataset:** CICIDS2017

---

## 🔄 Project Workflow

### 1️ Data Collection

* Import multiple CSV files from CICIDS2017 dataset

### 2️ Data Preprocessing

* Merge datasets
* Clean feature names
* Convert labels → `BENIGN` / `ATTACK`
* Remove NaN & invalid values

### 3️ Data Splitting

* 70% Training / 30% Testing

```bash
prepared/
 ├── train/
 └── test/
```

### 4️ Attack Extraction

* Separate datasets for:

  * DoS Hulk
  * DDoS
  * PortScan
  * Web Attack – Brute Force

### 5️ Model Training (FlowGAN)

* Generator learns normal traffic distribution
* Discriminator identifies anomalies
* Unknown traffic → flagged as **zero-day attack**

---

##  Model Insight

This system uses **Generative Adversarial Networks (GANs)**:

* **Generator →** Learns normal network behavior
* **Discriminator →** Detects deviations
* **Output →** Anomaly score for intrusion detection

👉 This enables detection of **unseen attacks without prior labels**

---

## 📊 Use Cases

*  Intrusion Detection Systems (IDS)
*  Enterprise Network Security
*  Cloud Infrastructure Protection
*  Zero-Day Threat Monitoring

---

## 🌟 Why This Project Matters

Zero-day attacks are one of the biggest threats in cybersecurity.

This project demonstrates how **Adversarial Machine Learning** can:

* Detect unknown threats
* Adapt to evolving attack patterns
* Reduce dependency on signature-based systems

👉 Making cybersecurity systems more **intelligent and future-ready**

---

## 📌 Future Enhancements

* Multi-class attack classification
* Real-time intrusion detection system
* Web-based dashboard for monitoring
* Integration with SIEM tools
* Model optimization for faster inference

---

## Contributing

Contributions are welcome!
Feel free to fork the repo and submit pull requests 🚀

---

## Contact

If you're interested in collaborating or discussing this project, feel free to connect!
