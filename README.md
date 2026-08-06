# Explainable AI for Skin Lesion Detection

## Overview

Explainable AI for Skin Lesion Detection is a deep learning–based web application that assists in the early detection of skin lesions from dermoscopic images. The system classifies skin lesions using a trained deep learning model and provides visual explanations of its predictions to improve transparency and user trust.

This project combines image classification with Explainable AI (XAI) techniques, enabling users to understand why the model arrived at a particular prediction.

---

## Features

* Skin lesion image classification
* Explainable AI visualization for predictions
* User-friendly web interface
* Deep learning–based prediction engine
* Fast image inference
* Easy deployment and extension

---

## Tech Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* Flask

### AI & Machine Learning

* TensorFlow / Keras
* NumPy
* OpenCV
* Pillow

### Explainable AI

* Grad-CAM (or your chosen XAI method)

---

## Project Structure

```text
Explainable-AI-Skin-Lesion/
│
├── app.py
├── requirements.txt
├── README.md
├── models/
├── static/
├── templates/
├── uploads/
├── utils/
└── ...
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/balanarayanaa-k/AI-Skin-Detection.git
```

### Navigate to the project

```bash
cd AI-Skin-Detection
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Flask server:

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Model

The trained model file is **not included** in this repository because it exceeds GitHub's file size limit.

Place the trained model in:

```text
models/
```

Expected filename:

```text
skin_lesion_model.keras
```

---

## Dataset

This project is trained using publicly available skin lesion datasets (for example, ISIC/HAM10000). The dataset is not included in this repository due to its size.

---

## Future Improvements

* Support additional skin diseases
* Improve classification accuracy
* Deploy using Docker
* Cloud deployment
* Mobile application integration
* Real-time camera support
* Enhanced Explainable AI visualizations

---

## License

This project is licensed under the MIT License.

---

## Disclaimer

This application is intended for educational and research purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional for medical decisions.
