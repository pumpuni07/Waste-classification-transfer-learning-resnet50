# Waste Classification Using Transfer Learning and Fine-Tuning

**Course:** Deep Learning with Keras and TensorFlow  
**Certificate:** IBM AI Engineering Professional Certificate  
**Author:** Jack Pumpuni Frimpong-Manso  
**GitHub:** [github.com/pumpuni07](https://github.com/pumpuni07)

---

## Overview

Binary image classification of waste products into **Organic (O)** and **Recyclable (R)** categories using Transfer Learning and Fine-Tuning with ResNet50 pre-trained on ImageNet.

Two models are built, trained, and compared:
- **Extract Features Model** — ResNet50 base frozen, custom classification head trained only
- **Fine-Tuned Model** — Upper ResNet50 layers unfrozen and retrained at low learning rate

---

## Results

| Model | Strategy | Test Accuracy |
|---|---|---|
| Extract Features Model | Frozen ResNet50 base | ~90%+ |
| Fine-Tuned Model | Unfreeze from layer 143 | Higher than Extract |

---

## Project Structure

```
├── FinalProject_Classify_Waste_TL_FIXED.ipynb   # Main notebook
├── sample_images.png                             # Sample training images
├── extract_features_training_history.png         # Extract model training curves
├── fine_tuned_training_history.png               # Fine-tuned model training curves
├── extract_features_model.png                    # Task 9 prediction plot
├── finetuned_model.png                           # Task 10 prediction plot (submission)
├── model_comparison.png                          # Final accuracy comparison
└── README.md
```

---

## Tasks Completed

| Task | Description |
|---|---|
| 1 | Load and preprocess waste dataset with ResNet50 preprocessing |
| 2 | Visualize sample Organic and Recyclable training images |
| 3 | Build Extract Features Model (frozen ResNet50 + custom head) |
| 4 | Train Extract Features Model + plot training/validation accuracy and loss |
| 5 | Build Fine-Tuned Model (unfreeze upper ResNet50 layers) |
| 6 | Train Fine-Tuned Model + plot training/validation accuracy and loss |
| 7 | Generate predictions on test set from both models |
| 8 | Define `plot_image_with_title` utility function |
| 9 | Plot test image index=1 using Extract Features Model |
| 10 | Plot test image index=1 using Fine-Tuned Model |

---

## Key Concepts

- **Transfer Learning** — reuse ImageNet-trained ResNet50 weights for a new domain
- **Feature Extraction** — freeze the base model and train only the head
- **Fine-Tuning** — unfreeze upper layers for domain-specific adaptation at low LR
- **ResNet50** — 50-layer residual network with skip connections
- **ImageDataGenerator** — real-time data augmentation during training

---

## Setup

```bash
git clone https://github.com/pumpuni07/waste-classification-transfer-learning.git
cd waste-classification-transfer-learning

pip install tensorflow matplotlib numpy

jupyter notebook FinalProject_Classify_Waste_TL_FIXED.ipynb
```

The dataset downloads automatically when the notebook runs.

---

## Contact

**Jack Pumpuni Frimpong-Manso**  
M.Sc. ISATEC, Universität Bremen | DAAD EPOS Scholar  
Guest Scientist, ZMT Leibniz Centre for Tropical Marine Research  
📧 pumpuni07@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/jackpumpunifrimpongmanso) | [Portfolio](https://jackpumpunifrimpongmanso.base44.app)
