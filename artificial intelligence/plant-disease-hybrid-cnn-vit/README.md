[🏠 Portfolio](../../) / [🧠 Artificial Intelligence](../) / **Plant Disease Hybrid CNN + ViT**

# 🌿 Hybrid MobileNetV2 + Vision Transformer — Plant Disease Classifier

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Mixed_Precision-float16-8A2BE2?style=for-the-badge" />
</p>

> Dual-branch deep learning pipeline combining **MobileNetV2** (local texture features) and **Vision Transformer** (global patch attention) to classify **38 plant disease classes** from the **PlantVillage** dataset.

## 🧠 Dual-Branch Architecture

```mermaid
flowchart LR
    I[Input 224x224x3] --> CNN[MobileNetV2<br/>Top 30 Layers Fine-Tuned]
    I --> PATCH[Conv2D Patch Embed 32x32<br/>49 Tokens + Pos Embed]
    PATCH --> VIT[Transformer Encoder<br/>Multi-Head Self-Attention]
    CNN --> FUSE[Concatenate + Dense 256/128<br/>L2 + BatchNorm + Dropout]
    VIT --> FUSE
    FUSE --> OUT[Softmax Output<br/>38 Classes]
```

## 🔬 Engineering Highlights
- **Balanced Data Strategy:** Stratified subsampling (**10,000 images** across 38 classes) paired with aggressive spatial & color augmentation.
- **Automated Tuning:** `KerasTuner` (`RandomSearch`) optimizing dropout, projection dimension, attention heads, transformer depth, and learning rate.
- **2-Phase Training:** 3-epoch frozen *Warmup* → *Fine-tuning* with `EarlyStopping` and `ReduceLROnPlateau`.
- **Rigorous Evaluation:** Stratified 3-Fold Cross-Validation, Bias–Variance gap plotting, Confusion Matrix, and `GradientTape` **Attention / Saliency Maps**.

> [!TIP]
> Designed for **Google Colab (GPU runtime)** with automatic PlantVillage dataset download and Google Drive checkpointing (`.keras`).

## 📁 Source Code
- [`hybrid_cnn_vit_plant_disease.py`](./hybrid_cnn_vit_plant_disease.py)
