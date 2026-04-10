# Chest X-Ray Classification using CNN

## Ojective
Build a CNN model to classify chest X-ray images into Pneumonia and Normal categories.

## Dataset
The dataset contains 5,863 X-ray images divided into:
- Train
- Validation
- Test

Each set includes two classes: Pneumonia and Normal. Images are collected from pediatric patients (1–5 years).

## Methodology
- Data preprocessing with rescaling and augmentation
- CNN model with Conv2D, MaxPooling, Dense, and Dropout layers
- Binary classification using sigmoid activation
- Model trained with Adam optimizer and binary crossentropy loss
- EarlyStopping used to reduce overfitting

## Results
- Test Accuracy: 83.01%
- Model performs well in distinguishing between Pneumonia and Normal cases

## Conclusion
The CNN model successfully classifies chest X-ray images and shows good potential for medical image analysis.

## Future Work
- Apply transfer learning (ResNet, VGG)
- Tune hyperparameters
- Improve dataset size