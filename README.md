# CIFAR-10 Connected Pipeline — 24AI636 Deep Learning

A complete, connected deep learning pipeline for CIFAR-10 image classification,
implemented as an MTech course project (24AI636). Each stage passes learned
artifacts to the next — forming a genuine end-to-end system.

## Pipeline
| Stage | Component | Key Output |
|-------|-----------|------------|
| Review 1 | MLP + CNN Classification | CNN backbone weights → R2 |
| Review 2 | Feature Extraction + LSTM + Attention | LSTM hidden states → R3 |
| Review 3 | Autoencoder + DCGAN | 5K synthetic images → Final |
| Final | ViT + Knowledge Distillation + ONNX + Gradio | 0.24MB edge model, 1.79ms |

## Results
| Model | Accuracy | Size | Latency |
|-------|----------|------|---------|
| ResNet18 fine-tuned | 94.55% | 45 MB | 8.4 ms |
| R1 CNN | 87.04% | 5.4 MB | 4.2 ms |
| ViT Teacher | 80.12% | 24.2 MB | 17.3 ms |
| TinyViT Student (KD) | 77.67% | 3.2 MB | 3.7 ms |
| **TinyViT ONNX** | **77.67%** | **0.24 MB** | **1.79 ms** |

## Setup
```bash
pip install -r requirements.txt
```
Open `DL_ScaffoldedProject_FinalNotebook.ipynb` in Google Colab.

## Tech Stack
PyTorch · torchvision · ONNX Runtime · Gradio · scikit-learn · scikit-image

## Course
24AI636 — Deep Learning | MTech
