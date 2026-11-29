<p align="center">
  <img src="https://img.shields.io/badge/ARTI%20404-Natural%20Language%20Processing-1F3A5F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Group-9-E07A1F?style=for-the-badge" />
  <a href="https://colab.research.google.com/github/H7modi77/Project-NLP/blob/main/Notebook/SMS_Spam_Detection_Group9.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" height="28"/></a>
</p>

<h1 align="center">SMS Spam Detection</h1>
<h3 align="center">TF-IDF vs Sentence-BERT on Misspelled and Obfuscated Spam</h3>

<p align="center">
Imam Abdulrahman Bin Faisal University · Section 7MA2 · Instructor: Dr. Mohammed Mosuily
</p>

---

## Research question

> **Which method detects misspelled or obfuscated spam more reliably: TF-IDF + Logistic Regression or Sentence-BERT + Logistic Regression?**

Spammers hide words by writing them differently (`fr33`, `cl4im`, `C@sh`) to get past filters. We train both methods on the same data, test them on the same messages, and check which one still catches the spam.

## Team

| Name | Student ID | Role |
|---|---|---|
| Mohammed Nasser Almarhoon | 2240005893 | Team leader · Data, Method 1 (TF-IDF), error analysis, GitHub |
| Ali Zuhair Alsaffar | 2240005706 | Method 2 (Sentence-BERT), evaluation, McNemar test, Try it, Colab |

## Repository structure

| Folder | Contents |
|---|---|
| 📄 [`Report/`](Report) | Project report with the team appendix (PDF and Word) |
| 📊 [`Presentation/`](Presentation) | Presentation slides (PowerPoint and PDF) |
| 👥 [`Appendix/`](Appendix) | Team details, contributions, dated work and skills |
| 💻 [`Notebook/`](Notebook) | Colab notebook with all outputs: Setup, Data, Method 1, Method 2, Results, Try it, Sources |
| 🗂️ [`Data/`](Data) | UCI SMS Spam Collection (the real dataset used) |
| 🧪 [`Test/`](Test) | `test_sms.csv`: 20 SMS messages for trying the models |
| 📈 [`Results/`](Results) | Result figures from the notebook |

## Data

**UCI SMS Spam Collection**: 5,574 English SMS messages (4,827 ham, 747 spam), CC BY 4.0.
Source: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

- 414 duplicates removed before splitting → **5,160 messages** (4,518 ham, 642 spam)
- Stratified split 70 / 15 / 15 (train / development / test), random seed 42

## Methods

| | Method 1 | Method 2 |
|---|---|---|
| Text representation | TF-IDF (words and word pairs) | Sentence-BERT `all-MiniLM-L6-v2` (frozen) |
| Classifier | Logistic Regression | Logistic Regression |
| Tuning | C chosen on the development set | C chosen on the development set |

Both methods use the same training, development and test messages.

## Results

**Full test set (774 messages):** accuracy 0.9845 (TF-IDF) vs 0.9780 (Sentence-BERT)

| Macro F1 | n | TF-IDF | Sentence-BERT | Errors (TF-IDF / SBERT) |
|---|---|---|---|---|
| Full test set | 774 | **0.9640** | 0.9501 | 12 / 17 |
| Challenge subset | 205 | 0.9538 | **0.9694** | 9 / 6 |
| Obfuscated only | 184 | 0.9598 | **0.9829** | 7 / 3 |

| Heavy obfuscation (spam recall) | TF-IDF | SBERT | McNemar p |
|---|---|---|---|
| 50% of letters changed | 0.823 | **0.969** | **0.001** |

<p align="center">
  <img src="Results/macro_f1_by_subset.png" width="48%" />
  <img src="Results/leet_spam_recall.png" width="48%" />
</p>

**Answer:** it depends on how strong the obfuscation is. On real messages neither method is significantly better, and TF-IDF gives fewer false alarms. Under heavy obfuscation Sentence-BERT catches clearly more spam.

## How to run

1. Click **Open in Colab** at the top of this page.
2. Choose **Runtime → Run all**. The notebook installs the packages and downloads the dataset from UCI.
3. Go to the **Try it** cell and type any SMS message. An empty line stops it.

Example to try: `hello, you win today, send number and password`
→ TF-IDF: Not spam (0.17) · Sentence-BERT: Spam (1.00)

## References

1. T. A. Almeida, J. M. G. Hidalgo, A. Yamakami, "Contributions to the study of SMS spam filtering: new collection and results," DocEng 2011.
2. N. Reimers, I. Gurevych, "Sentence-BERT: Sentence embeddings using Siamese BERT-networks," EMNLP-IJCNLP 2019.
3. F. Pedregosa et al., "Scikit-learn: Machine learning in Python," JMLR 12, 2011.
