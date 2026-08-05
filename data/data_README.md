# Dataset

This project uses the **Plant Disease Recognition Dataset**, containing labeled leaf images across 3 classes: `Healthy`, `Powdery`, `Rust`.

The dataset is not included in this repository due to size. To reproduce this project:

1. Download the dataset (search "Plant Disease Recognition Dataset" on Kaggle, or use your original source).
2. Place it in this folder with the following structure:

```
data/
└── plant-disease-recognition-dataset/
    ├── Train/Train/
    ├── Validation/Validation/
    └── Test/Test/
```

3. Update the paths in the notebook if your folder names differ:

```python
train_path = "plant-disease-recognition-dataset/Train/Train"
valid_path = "plant-disease-recognition-dataset/Validation/Validation"
test_path = "plant-disease-recognition-dataset/Test/Test"
```
