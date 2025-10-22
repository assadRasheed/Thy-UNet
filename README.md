Thy-UNet: Thyroid Nodule Segmentation using Fuzzy Convolution and Hierarchical Attention
This repository provides a complete implementation of Thy-UNet, a deep learning model for thyroid nodule segmentation in ultrasound images.
Thy-UNet integrates Fuzzy Convolutional Blocks (FCB), Coordinate-Attentive Residual (CARes) modules, Hierarchical Relational Connections (HRC), and Diagonal Pooling (DP) to improve boundary precision and handle small nodules effectively.

This code was derived from the paper “Thy-UNet for Accurate Thyroid Nodule Segmentation” and re-implemented for TensorFlow/Keras in a practical, reproducible manner.
Complete training, validation, and testing pipeline
✅ Progressive resizing for stable learning
✅ Fuzzy Convolutional Block (FCB)
✅ Coordinate-Attentive Residual (CARes) module
✅ Hierarchical Relational Connection (HRC) with Diagonal Pooling
✅ Data augmentation (flip, rotation, brightness, contrast)
✅ Evaluation metrics: Dice, Jaccard, Precision, Recall
✅ Automatic visualization and prediction saving
Thy-UNet/
│
├── thy_unet_train.py        # Main training + testing code
├── README.md                # Documentation (this file)
├── predictions_final/       # Saved test predictions (auto-created)
│
└── dataset/
    ├── train/
    │   ├── images/
    │   └── masks/
    ├── val/
    │   ├── images/
    │   └── masks/
    └── test/
        ├── images/
        └── masks/
