# ML Engineer’s Guide (Model Factory)

## Overview
The **Model Factory** (in the `ml/` directory) enables rapid prototyping of hybrid models by combining:
- Different CNN feature extractors
- Classical classifiers (SVM, RF, MLP)
- SMOTE for balancing in feature space
- Image augmentations
- Grad-CAM for post-hoc explanation

## Training a New Model
1. Organize your dataset under `dataset/scenario_X/`
2. Configure settings in `ml/config.py`
3. Run:
   ```bash
   python ml/train_model.py --scenario 1 --cnn EfficientNetB0 --clf svm