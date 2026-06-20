# ✍️ Urdu-English Handwriting Recognition System

A bilingual deep learning system that recognizes handwritten **Urdu and English characters and digits** — with a live interactive demo deployed on Hugging Face Spaces.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=flat&logo=gradio&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)

---

## 🚀 Live Demo

**Try it instantly — no setup needed:**

[![Hugging Face Spaces](https://img.shields.io/badge/🤗%20Live%20Demo-Hugging%20Face%20Spaces-FFD21E?style=for-the-badge)](https://huggingface.co/spaces/HasnainSherazi/urdu-english-hwr)

Upload a handwritten character image and get an instant prediction with a confidence score!

---

## 📌 Overview

Handwriting recognition for Latin scripts is well-studied — but support for non-Latin scripts like **Urdu** remains limited. This system tackles both at once:

- Upload a handwritten character image
- The model detects whether it's **Urdu or English**
- Predicts the exact **character or digit**
- Returns the result with a **confidence score**

Built with a CNN-based PyTorch model and deployed as an interactive Gradio app on Hugging Face Spaces.

---

## ✨ Features

- ✅ Bilingual recognition — **Urdu & English** scripts
- ✅ Recognizes both **characters and digits**
- ✅ Returns prediction with **confidence score**
- ✅ Interactive **Gradio web demo** — live on Hugging Face
- ✅ Supports image upload input
- ✅ CNN-based model trained with **PyTorch**

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| PyTorch | CNN model training & inference |
| OpenCV | Image preprocessing |
| Gradio | Interactive web interface |
| Hugging Face Spaces | Model deployment & hosting |
| Jupyter Notebook | Model training & experimentation |

---

## 📂 Project Structure

```
Urdu-English-HWR/
│
├── app.py                                        # Gradio web app — runs the live demo
├── ml-project-handwritten-language-detection.ipynb  # Full training notebook
├── model.pt                                      # Trained PyTorch model weights
├── config.json                                   # Model configuration file
├── requirements.txt                              # Python dependencies
└── README.md
```

---

## 🧠 How It Works

```
Input Image (handwritten character)
         │
         ▼
  Image Preprocessing (OpenCV)
  - Grayscale conversion
  - Resize & normalize
         │
         ▼
  CNN Model Inference (PyTorch)
  - Language detection (Urdu / English)
  - Character classification
         │
         ▼
  Output: Predicted Character + Confidence Score
```

---

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/HasnainSherazi/Urdu-English-HWR.git
cd Urdu-English-HWR
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install torch opencv-python gradio numpy
```

### 3. Launch the app

```bash
python app.py
```

Then open your browser at `http://localhost:7860` to use the interface.

> Or skip all setup and use the **[live demo on Hugging Face](https://huggingface.co/spaces/HasnainSherazi/urdu-english-hwr)** directly!

---

## 📓 Training Notebook

The full model training process — dataset preparation, CNN architecture, training loop, and evaluation — is in:

📒 [`ml-project-handwritten-language-detection.ipynb`](./ml-project-handwritten-language-detection.ipynb)

Also available on Kaggle:

[![Kaggle](https://img.shields.io/badge/View%20on%20Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/ssyyeedd14)

---

## 🔮 Future Improvements

- [ ] Extend to full **word and sentence** recognition
- [ ] Add more handwriting styles to improve robustness
- [ ] Support additional scripts (**Arabic**, **Punjabi**)
- [ ] Improve accuracy with larger and more diverse datasets
- [ ] Add real-time webcam input support

---

## 👤 Author

**Syed Muhammad Hasnain Sherazi**
AI Undergraduate @ CUST, Islamabad

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/syed-muhammad-hasnain-sherazi)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/HasnainSherazi)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/ssyyeedd14)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/HasnainSherazi)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
