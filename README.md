# 🧠 Facial Skin Condition Detection using CNNs and OpenCV

This project detects **Clear Skin**, **Puffy Eyes**, **Dark Spots**, and **Wrinkles** from facial images using **Computer Vision (OpenCV)** and **Deep Learning (PyTorch)**.  
It combines traditional image preprocessing (Haarcascade-based face extraction) with fine-tuned **CNN architectures**: `DenseNet121`, `MobileNetV2`, and `EfficientNet-B0`.

---

## 📁 Project Overview

The notebook implements a complete end-to-end pipeline:

1. **Face Detection & Preprocessing**
   - Used `OpenCV` Haarcascade classifier to isolate faces.
   - Applied image normalization, resizing, and augmentation (flip, rotation, normalization).
   - Ensured consistent color channels and contrast for better convergence.

2. **Model Training**
   - Fine-tuned pretrained CNN backbones from `torchvision.models`.
   - Trained on a labeled dataset of facial skin conditions.
   - Used early stopping & best-model checkpointing by validation accuracy.

3. **Evaluation**
   - Compared model performance on validation data.
   - Visualized accuracy/loss curves per model.
   - Tested an ensemble of all three models.

---

## ⚙️ Technologies Used

| Component | Library |
|------------|----------|
| Language | Python 3 |
| Deep Learning | PyTorch |
| Image Processing | OpenCV |
| Visualization | Matplotlib, Seaborn |
| Model Architectures | DenseNet121, MobileNetV2, EfficientNet-B0 |
| Environment | Jupyter Notebook / Google Colab |

---

## 📊 Results

| Model | **Training Accuracy (Final Epoch)** | **Validation Accuracy** |
|:------|:------------------------------------|:------------------------|
| **DenseNet121** | **0.9277** | **0.8734 (~87.3%)** |
| **MobileNetV2** | **0.9057** | **0.8608 (~86.1%)** |
| **EfficientNet-B0** | **0.9057** | **0.8354 (~83.5%)** |

**Ensemble Model:**  
Combining the three models showed no significant improvement (≈ 87–88%), indicating similar feature-space biases.

✅ **Best Model:** `DenseNet121` — highest validation accuracy and consistent generalization.

---

## 📊 Dataset Distribution

The dataset was balanced across the following classes:

| Class | Description |
|:------|:-------------|
| **Clear Skin** | Faces with visibly smooth and even texture |
| **Puffy Eyes** | Faces showing under-eye swelling or puffiness |
| **Dark Spots** | Faces with visible hyperpigmentation spots |
| **Wrinkles** | Faces with visible fine lines or creases |

Each category was preprocessed and augmented to ensure balanced representation and reduce class bias.

---

## 📈 Training & Validation Curves

Accuracy and loss plots for each model are included in the notebook (`Project.ipynb` / `Project.html`) for direct visualization.

---

## 💡 Observations

- **DenseNet121** performed best, achieving a good bias-variance trade-off.  
- **MobileNetV2** trained faster but slightly overfit small samples.  
- **EfficientNet-B0** was stable but underperformed due to reduced parameter capacity.  
- **Ensemble** was neutral — base models’ outputs were correlated.

---

## 🔬 Future Work

- Replace Haarcascade with **MTCNN** or **RetinaFace** for improved face cropping.  
- Experiment with **class-weighted loss** or **Focal Loss** to handle imbalance.  
- Add **Grad-CAM** visualizations to interpret focus regions.  
- Explore **stacking-based ensemble** instead of averaging.  
- Deploy using a lightweight **Flask / FastAPI** app for real-time inference.

---

## 📦 Repository Structure

```
├── Project.ipynb / Project.html      # Main notebook
├── data/                             # Dataset (faces)
├── models/                           # Saved model weights (.pth)
├── outputs/                          # Plots and validation results
├── README.md                         # Project documentation
└── requirements.txt                  # Environment dependencies
```

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/SkinCondition-Detection.git
   cd SkinCondition-Detection
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook Project.ipynb
   ```
   or view the static HTML version: `Project.html`.

4. Run all cells to preprocess, train, and evaluate models.

---

## ✍️ Author

**Your Name**  
[GitHub Profile](https://github.com/<your-username>)  
📧 your.email@example.com  

---

## 📜 License

This project is released under the **MIT License** — you’re free to modify and distribute it with attribution.

---

> *“Combining the precision of computer vision with the intuition of deep learning to make skincare analysis accessible and explainable.”*
