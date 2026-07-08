# Retinal OCT Disease Classification using MobileNetV3

A deep learning web application that classifies retinal Optical Coherence Tomography (OCT) images into four categories:

- CNV (Choroidal Neovascularization)
- DME (Diabetic Macular Edema)
- DRUSEN
- NORMAL Retina

The application is built using TensorFlow, MobileNetV3, and Streamlit, providing a simple interface for uploading OCT images and receiving disease predictions with confidence scores.

---

## Features

- MobileNetV3-based transfer learning model
- Streamlit web interface
- Upload OCT retinal images
- Real-time disease prediction
- Confidence score display
- Disease information panel
- Lightweight and easy to deploy

---

## Dataset

The model is trained on the publicly available OCT retinal image dataset.

Classes:

- CNV
- DME
- DRUSEN
- NORMAL

---

## Project Structure

```
Retinal-OCT-Disease-Classification/
│
├── app.py
├── recommendation.py
├── Trained_Model.h5
├── Training_MODEL.ipynb
├── requirements.txt
├── README.md
└── Images/
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Retinal-OCT-Disease-Classification.git
```

Move into the project directory

```bash
cd Retinal-OCT-Disease-Classification
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

Windows

```bash
venv\Scripts\activate
```

Linux/Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

## Model

Architecture:
- MobileNetV3
- Transfer Learning
- TensorFlow/Keras

Input Size:
- 224 × 224 × 3

Output Classes:

| Class | Disease |
|--------|---------|
| 0 | CNV |
| 1 | DME |
| 2 | DRUSEN |
| 3 | NORMAL |

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Streamlit
- NumPy
- Pandas
- Pillow
- OpenCV
- Scikit-learn

---

## Future Improvements

- Grad-CAM Visualization
- Multi-model comparison
- Deployment on Streamlit Cloud
- Explainable AI
- PDF report generation

---

## Author

Tirth Sanghavi

B.Sc. Computer Science
