<div align="center">

# 📱 SMS Spam Detection

### TF-IDF vs Sentence-BERT on Misspelled and Obfuscated Spam

<a href="https://colab.research.google.com/github/H7modi77/Project-NLP/blob/main/Notebook/SMS_Spam_Detection_Group9.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg"/></a>
<img src="https://img.shields.io/badge/ARTI_404-NLP-1F3A5F"/>
<img src="https://img.shields.io/badge/Group-9-E07A1F"/>
<img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white"/>

**Imam Abdulrahman Bin Faisal University** · Section 7MA2 · Dr. Mohammed Mosuily

</div>

---

> **Question:** Which method detects misspelled or obfuscated spam (`fr33`, `cl4im`) more reliably?

<div align="center">

| | TF-IDF + LR | Sentence-BERT + LR |
|:--|:--:|:--:|
| Macro F1 · full test | **0.964** | 0.950 |
| Macro F1 · challenge subset | 0.954 | **0.969** |
| Spam recall · heavy obfuscation | 0.823 | **0.969** |

<img src="Results/leet_spam_recall.png" width="70%"/>

</div>

**Answer:** it depends on the obfuscation. On real messages TF-IDF is slightly better with fewer false alarms; under heavy obfuscation Sentence-BERT catches clearly more spam (McNemar p = 0.001).

## 📂 Contents

| | |
|:--|:--|
| 📄 [Report](Report) | Report with team appendix (PDF · Word) |
| 📊 [Presentation](Presentation) | Slides (PowerPoint · PDF) |
| 💻 [Notebook](Notebook) | Colab notebook with outputs |
| 🗂️ [Data](Data) | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) |
| 🧪 [Test](Test) · 📈 [Results](Results) · 👥 [Appendix](Appendix) | Test messages · figures · team details |

## ▶️ Run

Open in Colab → **Runtime › Run all** → type a message in the **Try it** cell.

**Demo app:** [open the demo notebook in Colab](https://colab.research.google.com/github/H7modi77/Project-NLP/blob/main/Notebook/SMS_Spam_Detection_Group9_Demo.ipynb), run all, and use the app at the end.

## 👥 Team

**Mohammed Nasser Almarhoon** (team leader) · **Ali Zuhair Alsaffar**
