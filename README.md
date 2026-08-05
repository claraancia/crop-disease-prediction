# Crop Disease Prediction 🌱

A deep learning model that classifies plant leaf images into disease categories using transfer learning with MobileNetV2, aimed at helping identify crop health issues from a simple photo.

## 🔍 Overview

Crop diseases are a major cause of yield loss worldwide, and early identification is key to effective treatment. This project uses a convolutional neural network (transfer learning on MobileNetV2, pretrained on ImageNet) to classify leaf images into one of three categories: **Healthy**, **Powdery** (mildew), or **Rust**. The model achieves **96.7% accuracy** on a held-out test set.

## 📊 Dataset

- **Source:** Plant Disease Recognition Dataset
- **Classes (3):** Healthy, Powdery, Rust
- **Split:**
  - Train: 1,322 images
  - Validation: 60 images
  - Test: 150 images
- Images were resized to 224×224 to match MobileNetV2's expected input.

> Note: the dataset itself is not included in this repository. See `data/README.md` for download instructions.

## 🧠 Model / Approach

- **Base model:** MobileNetV2, pretrained on ImageNet, used as a frozen feature extractor (`include_top=False`)
- **Custom classification head:**
  - `GlobalAveragePooling2D`
  - `Dropout(0.3)`
  - `Dense(3, activation="softmax")`
- **Trainable parameters:** 3,843 (only the classification head — the MobileNetV2 base was frozen)
- **Data augmentation** (training set only): rotation, zoom, shear, horizontal flip — applied to reduce overfitting on a relatively small dataset
- **Optimizer:** Adam (learning rate = 0.001)
- **Loss:** Categorical cross-entropy
- **Epochs:** 10
- **Batch size:** 32

## 📈 Results

**Test accuracy: 96.67%**

| Class   | Precision | Recall | F1-score | Support |
|---------|-----------|--------|----------|---------|
| Healthy | 0.92      | 0.98   | 0.95     | 50      |
| Powdery | 0.98      | 0.94   | 0.96     | 50      |
| Rust    | 1.00      | 0.98   | 0.99     | 50      |
| **Accuracy** |     |        | **0.97** | 150     |

Training and validation accuracy/loss curves are available in `results/`.

## 🚀 How to Run

```bash
git clone https://github.com/yourusername/crop-disease-prediction.git
cd crop-disease-prediction
pip install -r requirements.txt
```

Download the dataset (see `data/README.md`), then open and run the notebook:

```bash
jupyter notebook notebooks/Crop_Disease_Prediction.ipynb
```

## 🛠️ Tech Stack

Python · TensorFlow / Keras · MobileNetV2 · NumPy · Matplotlib · scikit-learn · Seaborn

## 📁 Project Structure

```
crop-disease-prediction/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── Crop_Disease_Prediction.ipynb
├── models/
│   └── crop_disease_prediction_model.h5
├── results/
│   ├── accuracy_plot.png
│   └── loss_plot.png
└── data/
    └── README.md
```

## 🔮 Future Work

- Expand to more disease classes and crop types
- Fine-tune deeper MobileNetV2 layers (currently fully frozen) for potential accuracy gains
- Deploy as a simple web or mobile app for real-time prediction from a phone camera
- Test robustness on images taken in real field conditions (varying lighting, backgrounds)

## 📜 License

MIT License — see `LICENSE` file for details.
