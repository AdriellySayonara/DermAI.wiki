# System Architecture

DermAI uses a **modular hybrid pipeline** that decouples feature extraction from classification:

## Core Components

- **Feature Extractors**:  
  Pre-trained CNNs: `EfficientNetB0`, `InceptionV3`, `DenseNet201`

- **Classical Classifiers**:  
  `MLP`, `Random Forest`, `SVM`

- **Lesion Segmentation**:  
  U-Net with ResNet34 backbone to isolate skin lesions

- **Data Imbalance Handling**:  
  SMOTE applied in feature space + image augmentations (rotation, flipping, etc.)

- **Explainability**:  
  Grad-CAM heatmaps embedded in diagnostic reports

- **Backend**:  
  Django (Python ≥ 3.8)

- **Model Factory**:  
  Flexible framework to train, evaluate, and compare model combinations

This design enables reproducibility, experimentation, and clinical interpretability.