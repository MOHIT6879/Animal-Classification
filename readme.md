# 🦁 Animal Image Classification with MobileNetV2

This project builds a deep learning model to classify animal images into 15 classes using transfer learning with MobileNetV2.

---

## 🧠 Model Summary

- **Base Model**: MobileNetV2 (`imagenet` weights)
- **Input Shape**: 224x224 RGB
- **Classes**: 15 animals
- **Frozen Base Layers**: Yes
- **New Layers**: GlobalAveragePooling + Dense(128) + Softmax(15)
- **Optimizer**: Adam
- **Loss**: Categorical Crossentropy
- **Metrics**: Accuracy

---

## 📁 Dataset Structure

Each class folder contains `.jpg` images:

dataset/
│
├── Bear/
├── Bird/
├── Cat/
├── ...
└── Zebra/



- Total: **~2000 images**
- 80% training / 20% validation split using `ImageDataGenerator`.

---

## 📊 Data Analysis

### Class Distribution

Bar plots and pie charts visualize the number of images per class before training.

---

## 🔁 Training Details

- Epochs: 10  
- Batch size: 32  
- Augmentation: Horizontal flip, rotation, etc. (optional)  
- Rescaling: Images rescaled to [0, 1]

---

## 📈 Results

### Training Curve

Plots of:
- Accuracy (Train vs. Validation)
- Loss (Train vs. Validation)

### Performance Metrics

Evaluated on the validation set:
- Accuracy
- Precision, Recall, F1-score (per class)
- Confusion Matrix


---

## 🧪 Sample Prediction

Predicted Class: Dog (Confidence: 0.72)
📦 Model Export
Model saved as:

model.h5 
✅ Recommended: model.save("model.keras") for newer Keras format

🛠️ Requirements

tensorflow
matplotlib
numpy
scikit-learn
seaborn

Install via:

pip install -r requirements.txt