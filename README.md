#  DNA-Based Cryptographic Model for Lung Cancer Data Security & Biomedical Image Authentication

An AI-powered healthcare security system that combines **Deep Learning, Medical Image Processing, and Cryptography** to detect lung cancer from CT scan images while ensuring secure storage and authentication of biomedical images.

The project uses **MobileNetV2 Transfer Learning** for cancer classification and a custom **DNA-based encryption mechanism with SHA-256 hashing** for medical image security.

---

##  Project Overview

Medical imaging data contains highly sensitive patient information that requires both:

- Accurate disease detection using Artificial Intelligence
- Strong security mechanisms to prevent unauthorized access and data tampering

This project addresses both challenges by developing an end-to-end healthcare application that:

Classifies lung CT scan images into different cancer categories  
Encrypts medical images using DNA-based cryptography  
Verifies image integrity using SHA-256 hashing  
Provides prediction analytics through an interactive dashboard  

---

#  System Workflow

```
CT Image Upload
        |
        ↓
DNA-Based Encryption
(Binary → DNA Sequence)
        |
        ↓
Secure Storage
(SHA-256 Integrity Verification)
        |
        ↓
MobileNetV2 Deep Learning Model
        |
        ↓
Cancer Prediction
        |
        ↓
Analytics Dashboard
```

---

#  Features

##  AI-Based Lung Cancer Detection

- Deep learning classification using **MobileNetV2 Transfer Learning**
- Detects:
  - Adenocarcinoma
  - Large Cell Carcinoma
  - Squamous Cell Carcinoma
  - Normal Tissue

- Includes:
  - Image preprocessing
  - Data augmentation
  - Model evaluation
  - Confidence-based prediction

---

## Biomedical Image Security

Implemented a custom DNA-based cryptographic system:

### Encryption Process

```
Image Bytes
     ↓
Binary Conversion
     ↓
DNA Encoding (A,T,C,G)
     ↓
Key-Based DNA Shuffling
     ↓
SHA-256 Hash Generation
```

### Security Features

- DNA nucleotide-based encryption
- Key-driven sequence permutation
- SHA-256 integrity verification
- Tamper detection mechanism

---

##  Healthcare Analytics Dashboard

Provides:

- Prediction history
- Confidence visualization
- Cancer class distribution
- Model performance graphs

Built with interactive charts for better data interpretation.

---

#  Tech Stack

## Artificial Intelligence / Machine Learning

- Python
- TensorFlow
- Keras
- MobileNetV2
- Scikit-learn
- Google Colab (GPU Training)

## Backend

- Flask
- SQLite

## Frontend

- HTML5
- Tailwind CSS
- JavaScript
- Chart.js

## Security

- DNA Cryptography
- SHA-256 Hashing
- Secure Image Authentication

---

#  Project Structure

```
dna-based-cryptographic-model/

│
├── app.py                  # Flask application
├── dna_crypto.py           # DNA encryption module
├── prepare_dataset.py      # Dataset preprocessing
├── train_local.py          # Local training verification
├── requirements.txt
│
├── model/
│   └── lung_model.h5       # Trained MobileNetV2 model
│
├── colab/
│   └── train_colab.ipynb   # GPU training notebook
│
├── templates/
│   ├── home.html
│   ├── predict.html
│   ├── result.html
│   └── dashboard.html
│
└── static/
    ├── uploads/
    └── charts/
```

---

#  Installation & Setup

## Clone Repository

```bash
git clone https://github.com/your-username/dna-based-cryptographic-model.git

cd dna-based-cryptographic-model
```

---

## Create Virtual Environment

```bash
python -m venv venv

venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Application

```bash
python app.py
```

Open:

```
http://127.0.0.1:5000
```

---

#  Application Routes

| Route | Description |
|---|---|
| `/` | Project dashboard |
| `/predict` | Upload CT image for prediction |
| `/result` | Display prediction results |
| `/dashboard` | View analytics |

---

#  Model Training

Training pipeline includes:

- Dataset balancing
- Image resizing (224×224)
- Data augmentation
- MobileNetV2 fine-tuning
- Performance evaluation

Training was performed using:

```
Google Colab + GPU Runtime
```

---

#  Future Enhancements

- DICOM medical image support
- Multi-modal cancer analysis
- Role-based healthcare authentication
- PDF medical report generation
- Cloud deployment with healthcare compliance
- Federated learning integration

---

#  Screenshots

Coming soon:

- Home Dashboard
- CT Image Upload Page
- Cancer Prediction Result
- Analytics Dashboard

---

#  Author

**Your Name**

AI | Machine Learning | Full Stack Development | Cybersecurity

---
 If you find this project interesting, consider giving it a star!# DNA-based-cryptograpic-tool
An AI-powered healthcare security system for lung cancer detection from CT scan images using MobileNetV2, integrated with DNA-based cryptography and SHA-256 hashing for secure biomedical image authentication. Built with Python, Flask, TensorFlow, Keras, Scikit-learn, SQLite, Tailwind CSS, JavaScript, and Chart.js.
