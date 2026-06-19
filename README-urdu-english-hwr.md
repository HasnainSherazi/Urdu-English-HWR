# ✍️ Urdu-English Handwriting Recognition System

A bilingual handwriting detection tool that recognizes handwritten characters and digits in both **Urdu and English scripts**.

🚀 **[Live Demo on Hugging Face](https://huggingface.co/spaces/HasnainSherazi/urdu-english-hwr)**

---

## 📌 Overview

Handwriting recognition for Latin scripts is well-studied — but support for non-Latin scripts like Urdu remains limited. This system tackles both at once: upload a handwritten character and the model identifies whether it's Urdu or English, predicts the character, and returns a confidence score.

---

## 🎯 Features

- ✅ Bilingual recognition — Urdu & English
- ✅ Detects characters and digits
- ✅ Returns character prediction with confidence score
- ✅ Interactive web demo (Gradio on Hugging Face Spaces)
- ✅ Supports image upload input

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| OpenCV | Image preprocessing |
| Deep Learning (CNN) | Character classification |
| Gradio | Web interface |
| Hugging Face Spaces | Deployment |

---

## 🚀 How to Run Locally

```bash
# Clone the repository
git clone https://github.com/HasnainSherazi/urdu-english-hwr.git
cd urdu-english-hwr

# Install dependencies
pip install opencv-python gradio numpy

# Run the app
python app.py
```

Or just try the **[live demo](https://huggingface.co/spaces/HasnainSherazi/urdu-english-hwr)** — no setup needed.

---

## 📁 Project Structure

```
urdu-english-hwr/
│
├── app.py                  # Gradio web app
├── model/                  # Trained model weights
├── utils.py                # Preprocessing helpers
└── README.md
```

---

## 📓 Training Notebook

The model was trained on Kaggle. View the full training process here:  
[![Kaggle](https://img.shields.io/badge/View%20on%20Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/ssyyeedd14)

---

## 🔮 Future Improvements

- [ ] Support full word and sentence recognition
- [ ] Add more handwriting styles to training data
- [ ] Extend to other languages (Arabic, Punjabi)

---

## 👤 Author

**Syed Muhammad Hasnain Sherazi**  
AI Undergraduate @ CUST  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/syed-muhammad-hasnain-sherazi)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/ssyyeedd14)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-FFD21E?style=flat)](https://huggingface.co/HasnainSherazi)
