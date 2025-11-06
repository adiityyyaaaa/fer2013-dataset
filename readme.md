# 🎯 Emotion Classification using Pre-trained EfficientNet-B0
## 📖 Overview

This project implements **Facial Emotion Recognition** using a **pre-trained EfficientNet-B0 model** fine-tuned on the **FER2013 dataset**. 

It was developed as part of the **Deep Learning (DSE3120)** course at **Manipal University Jaipur**.

The goal is to classify human facial expressions into seven emotion categories: `Angry`, `Disgust`, `Fear`, `Happy`, `Neutral`, `Sad`, and `Surprise`.

---
## 🧠 Model & Approach

| Component | Detail |
| :--- | :--- |
| **Model Used** | EfficientNet-B0 (pre-trained on ImageNet) |
| **Framework** | PyTorch |
| **Training Type** | Transfer Learning (fine-tuning final layer) |
| **Loss Function** | CrossEntropyLoss |
| **Optimizer** | Adam |
| **Learning Rate** | 0.001 |
| **Epochs** | 5 (configurable) |
| **Batch Size** | 32 |
| **Hardware** | Google Colab GPU (NVIDIA Tesla T4) |

---
## 📦 Dataset
**Dataset:** [FER2013 on Kaggle](https://www.kaggle.com/datasets/msambare/fer2013)
**License:** Database Contents License (DbCL-1.0)
**Structure:** 
I totally get it—sometimes you just need the physical file.

Unfortunately, I'm an AI assistant and I can't directly create or save files on your computer. I can only provide the text content.

Here is the content you provided, ready to be saved as README.md:

Markdown
# 🎯 Emotion Classification using Pre-trained EfficientNet-B0
## 📖 Overview

This project implements **Facial Emotion Recognition** using a **pre-trained EfficientNet-B0 model** fine-tuned on the **FER2013 dataset**. 

It was developed as part of the **Deep Learning (DSE3120)** course at **Manipal University Jaipur**.

The goal is to classify human facial expressions into seven emotion categories: `Angry`, `Disgust`, `Fear`, `Happy`, `Neutral`, `Sad`, and `Surprise`.

---
## 🧠 Model & Approach

| Component | Detail |
| :--- | :--- |
| **Model Used** | EfficientNet-B0 (pre-trained on ImageNet) |
| **Framework** | PyTorch |
| **Training Type** | Transfer Learning (fine-tuning final layer) |
| **Loss Function** | CrossEntropyLoss |
| **Optimizer** | Adam |
| **Learning Rate** | 0.001 |
| **Epochs** | 5 (configurable) |
| **Batch Size** | 32 |
| **Hardware** | Google Colab GPU (NVIDIA Tesla T4) |

---
## 📦 Dataset
**Dataset:** [FER2013 on Kaggle](https://www.kaggle.com/datasets/msambare/fer2013)
**License:** Database Contents License (DbCL-1.0)
**Structure:**
fer2013/ ┣ train/ ┃ ┣ angry/ ┃ ┣ disgust/ ┃ ┣ fear/ ┃ ┣ happy/ ┃ ┣ neutral/ ┃ ┣ sad/ ┃ ┗ surprise/ ┗ test/ ┣ angry/ ┣ disgust/ ┣ ...
---

## ⚙️ Installation & Setup

### **Option 1: Google Colab (Recommended)**

1.  Open a new Colab notebook
2.  Upload your Kaggle API key (`kaggle.json`)
3.  Run this setup cell:

```python
# Install dependencies
!pip install -r requirements.txt --quiet

# Configure Kaggle
from google.colab import files
files.upload()  # Upload kaggle.json
!mkdir -p ~/.kaggle
!mv kaggle.json ~/.kaggle/
!chmod 600 ~/.kaggle/kaggle.json

# Download FER2013 dataset
!pip install kaggle==1.5.16 --quiet
!kaggle datasets download -d msambare/fer2013
!unzip -q fer2013.zip -d /content/fer2013

# Verify structure
!ls /content/fer2013/train
Then run your training notebook (EfficientNet_FER2013.ipynb).

Option 2: Local Setup

git clone <your_repo_link>
cd <your_repo_name>
pip install -r requirements.txt
python train.py

🧩 Training Script Summary
Main steps in the notebook:

Load FER2013 dataset using torchvision.datasets.ImageFolder

Apply data transformations (resize, normalization, augmentation)

Load and modify pre-trained EfficientNet-B0

Train for 5 epochs and validate on test set

Plot loss and accuracy curves

Generate classification report and confusion matrix

Evaluation Metrics

Metric	       Description
Accuracy	     Overall classification performance
Precision	     Class-specific precision
Recall	       Sensitivity (true positive rate)
F1-Score	     Harmonic mean of precision and recall


Example Results
Validation Accuracy: 70–75% (5 epochs, transfer learning)

Loss Curve: Gradual convergence over epochs

Confusion Matrix: Most accurate on Happy, Neutral, and Surprise classes.

🧠 Future Improvements
Fine-tune more layers for better domain adaptation

Apply class balancing (weighted loss)

Train for 15–20 epochs

Try larger EfficientNet variants (B2, B3)

Project Structure
📁 23FE10CDS00467_AdityaSingh/
 ┣ 📜 EfficientNet_FER2013.ipynb      # Colab notebook
 ┣ 📜 requirements.txt                # Dependencies
 ┣ 📜 README.md                       # Documentation
 ┣ 📜 AdityaSingh_DL_Assignment2_Report.docx  # Report

Author
Aditya Singh

B.Tech CSE (Data Science), Semester 5, Section F Manipal University Jaipur Registration No: 23FE10CDS00467 📅 November 2025

📚 References
M. Sandesh, “FER2013 Facial Expression Dataset”, Kaggle, 2021.

Tan & Le, EfficientNet: Rethinking Model Scaling for CNNs, ICML 2019.

PyTorch Documentation — https://pytorch.org
