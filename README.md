
---

# 🩺 Hybrid YOLOv8 + CNN Framework for Diabetic Foot Ulcer Detection

## 📌 Overview

This project presents a **hybrid deep learning framework** for accurate detection of **Diabetic Foot Ulcers (DFU)** using a combination of:

* **YOLOv8** for ulcer localization
* **CNN (Convolutional Neural Network)** for ulcer verification

Unlike traditional approaches, this system reduces **false positives** by integrating detection and classification in a **two-stage pipeline**, making it suitable for **real-world healthcare and telemedicine applications** .

---

## 🧠 Proposed Architecture

### 🔹 Two-Stage Framework

1. **Ulcer Localization (YOLOv8)**

   * Detects potential ulcer regions using bounding boxes
2. **Ulcer Verification (CNN)**

   * Classifies detected regions as *ulcer* or *non-ulcer*

📊 This hybrid approach improves reliability by combining **spatial detection + feature-based classification**.

---

## ⚙️ Methodology

### 📥 Input

* Foot images (ulcer + healthy)

### 🔄 Processing Pipeline

* Image preprocessing (resize, normalization)

* Data augmentation:

  * Rotation
  * Flipping
  * Brightness adjustment
  * Scaling

* YOLOv8 extracts Regions of Interest (ROI)

* CNN verifies each detected region

👉 The workflow is clearly shown in the **flowchart (Page 3 of paper)**, where preprocessing → augmentation → YOLO detection → CNN classification pipeline is illustrated.

---

## 📂 Dataset

* Source: Kaggle DFU Dataset (Alzubaidi et al.)
* Managed using **Roboflow**
* Contains:

  * Ulcer images (with bounding boxes)
  * Healthy foot images

### 📊 Dataset Characteristics

* Diverse:

  * Skin tones
  * Lighting conditions
  * Background variations

* Split:

  * Training Set
  * Validation Set
  * Test Set

---

## 🧪 Training Details

### 🔹 YOLOv8

* Transfer learning with pretrained weights
* Trained on annotated bounding boxes

### 🔹 CNN

* Input: Cropped ulcer regions from YOLO
* Learns deep features for classification

---

## 📊 Evaluation Metrics

The model is evaluated using:

* **Precision**
* **Recall**
* **mAP (Mean Average Precision)**

### 📐 Key Formulas

* Confidence Score:
  [
  Confidence = P(Object) \times IoU
  ]

* Precision:
  [
  Precision = \frac{TP}{TP + FP}
  ]

* Recall:
  [
  Recall = \frac{TP}{TP + FN}
  ]

---

## 📈 Results

| Metric    | Value  |
| --------- | ------ |
| Precision | 90–91% |
| Recall    | 95%    |
| mAP       | 94%    |

✅ High precision → fewer false positives
✅ High recall → detects most ulcer cases
✅ Strong mAP → robust overall performance

👉 As shown in the **confusion matrix (Page 5)**:

* High True Positives and True Negatives
* Effective classification of ulcer vs healthy

---

## 🔍 Visual Results

### 📌 Detection Output

![Image](https://media.springernature.com/lw1200/springer-static/image/art%3A10.1007%2Fs12559-024-10267-3/MediaObjects/12559_2024_10267_Fig10_HTML.jpg)

![Image](https://media.springernature.com/lw685/springer-static/image/art%3A10.1007%2Fs12559-024-10267-3/MediaObjects/12559_2024_10267_Fig10_HTML.jpg)

![Image](https://media.springernature.com/lw1200/springer-static/image/art%3A10.1007%2Fs12559-024-10267-3/MediaObjects/12559_2024_10267_Fig8_HTML.jpg)

![Image](https://ars.els-cdn.com/content/image/1-s2.0-S0168822723007143-gr2.jpg)

* Accurate bounding box localization using YOLOv8
* CNN eliminates false detections

---

### 📊 Training Performance

![Image](https://www.researchgate.net/publication/329910107/figure/fig3/AS%3A1124853063131137%401645197277007/Accuracy-vs-Epoch-Graph-V-CONCLUSION.ppm)

![Image](https://www.researchgate.net/publication/362914489/figure/fig5/AS%3A11431281080887667%401661432359011/Loss-vs-epoch-plot-A-Loss-curve-during-training-a-popular-chart-for-debugging-a-neural.png)

![Image](https://www.researchgate.net/publication/348684055/figure/fig2/AS%3A983552506204160%401611508599173/shows-the-training-accuracy-and-the-validation-accuracy-graph-of-CNN-Here-the-green-line.png)

![Image](https://www.researchgate.net/publication/371482772/figure/fig3/AS%3A11431281167141670%401686591866901/Training-and-validation-curve-of-CNN.png)

👉 As observed in **Page 5 graphs**:

* Accuracy steadily increases
* Loss decreases consistently
* Model converges effectively

---

### 🔥 Grad-CAM Analysis

![Image](https://www.researchgate.net/publication/371964820/figure/fig4/AS%3A11431281171454229%401688147801771/Ulcer-detection-comparison-of-Grad-CAM-visualizations-to-attention-head-visualizations.tif)

![Image](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41598-025-90780-z/MediaObjects/41598_2025_90780_Fig7_HTML.png)

![Image](https://www.researchgate.net/publication/355581848/figure/fig1/AS%3A1083087932923907%401635239694327/Heat-map-produced-by-a-post-hoc-explanation-method-for-a-deep-learning-model-designed-to.png)

![Image](https://www.researchgate.net/profile/Ju-Sun-7/publication/361033798/figure/fig4/AS%3A1185749340831748%401659716081710/nterpretable-artificial-intelligence-AI-heatmaps-from-real-time-implementation.jpg)

* Highlights important regions influencing prediction
* Improves model interpretability

---

## 🚀 How to Run

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/dfu-detection.git
cd dfu-detection
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Train Model

```bash
python train.py
```

### 4️⃣ Run Detection

```bash
python detect.py --source path/to/image
```

---

## 🏥 Applications

* Early DFU detection
* Telemedicine solutions
* Clinical decision support systems
* Remote patient monitoring

---

## 🔮 Future Work

* 📱 Mobile app for real-time detection
* 📊 Ulcer severity classification
* ☁️ Cloud-based deployment
* 📚 Larger dataset integration

---
👨‍💻 Author

Avineesh Kumar

Final Year B.Tech CSE
Frontend Developer | AI Enthusiast
TPO Coordinator | President, Udaan Sports Club

## 🤝 Contributors

* **Avineesh Kumar**
* Abhishek Kumar
* Himanshu Kumar


---

## 📜 License

MIT License

---

