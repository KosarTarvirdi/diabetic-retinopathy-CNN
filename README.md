Deep Learning–Based Multiclass Classification of Diabetic Retinopathy Using EfficientNet-B2

This project implements a deep learning pipeline for five-class classification of diabetic retinopathy (DR) using EfficientNet-B2. The goal is to support automated DR screening by accurately differentiating normal, mild, moderate, severe, and proliferative stages from retinal fundus images. This work demonstrates the potential of transfer learning–based models to assist early detection and reduce clinical workload in ophthalmology.


---

 Dataset

Source: Kaggle Diabetic Retinopathy dataset

Size: 35,126 retinal fundus images

Classes: Normal, Mild, Moderate, Severe, Proliferative DR

Preprocessing:

Normalization

Resizing to 224×224

Data augmentation: random rotation, horizontal/vertical flips


Split: 60% train, 20% validation, 20% test



---

 Model Architecture

Multiple CNN architectures (VGG16, ResNet18, EfficientNet family) were evaluated.
EfficientNet-B2 was selected due to its balance of accuracy and computational efficiency.

Key Model Features

Transfer learning with ImageNet weights

Final layer modified for 5 output classes

Implemented in PyTorch

Trained using Google Colab GPU



---

 Training Details

Optimizer: Adam

Learning rates: 0.001 and 0.0001

Batch size: 32

Epochs: 15

Loss function: Cross-entropy



---

 Performance

The EfficientNet-B2 model achieved:

Learning Rate Validation Accuracy Test Accuracy

0.001 81.31% 81.76%
0.0001 80.19% 80.30%


Confusion Matrix Insights

Strong performance in moderate and severe DR

Most misclassification occurred between normal ↔️ mild DR

Overlap between adjacent classes mirrors real clinical ambiguity



---

 Key Findings

EfficientNet-B2 outperformed other pre-trained CNNs evaluated.

Results align with recent DR deep learning research but highlight challenges from:

image quality variability

class imbalance

Kaggle dataset limitations



Despite these constraints, the model demonstrates strong feasibility for automated DR screening.


---

 Future Work

External validation on clinical datasets

Integration of lesion-based attention mechanisms

Improved preprocessing and balancing strategies

Optimization for deployment in real-world screening workflows



---

 Author

Kosar Tarvirdizade, MD
Medical Doctor & AI Researcher
Focus: Ophthalmic imaging, deep learning diagnostics, and medical AI

