<div align="center">

# 🔍 Code AI Detector

**Detect AI-generated C code using unsupervised machine learning**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-clustering-F7931E?logo=scikit-learn)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 📖 Summary

Code AI Detector analyzes a directory of C source files (`.c` / `.h`) and classifies each file as **likely AI-generated** or **human-written** — no labeled training data required.

It extracts **9 structural and statistical features** from every file, then applies **K-Means clustering** to separate the two writing styles. The result is a per-file classification along with an overall AI-generated code percentage.

### Features Extracted

| # | Feature | What It Captures |
|---|---------|-----------------|
| 1 | **Keyword Usage** | Frequency of control-flow keywords (`if`, `for`, `while`, …) |
| 2 | **Cyclomatic Complexity** | Number of independent execution paths |
| 3 | **Halstead Effort** | Cognitive effort estimated from operators & operands |
| 4 | **Halstead Difficulty** | Program difficulty metric |
| 5 | **Identifier Redundancy** | Ratio of repeated variable/function names |
| 6 | **Boilerplate Count** | Common template patterns (`#include`, `int main`, …) |
| 7 | **Code Entropy** | Shannon entropy of character distribution |
| 8 | **Avg Function Length** | Mean lines per function |
| 9 | **Bracket Mismatch** | Unmatched `()`, `{}`, `[]` — a sign of generated code |

---

## 🏗️ How It Works

```
┌──────────────┐     ┌───────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Load C/H    │──▶  │  Extract 9        │──▶  │  StandardScale│──▶ │  K-Means (k=2)  │
│  source files│     │  code features     │     │  + normalize  │    │  + silhouette   │
└──────────────┘     └───────────────────┘     └──────────────┘     └─────────────────┘
                                                                           │
                                                                           ▼
                                                                  ┌─────────────────┐
                                                                  │  Classify each   │
                                                                  │  file as AI or   │
                                                                  │  human-written   │
                                                                  └─────────────────┘
```

---

## 🚀 How to Run Locally

### Prerequisites

- **Python 3.8+**
- **Jupyter Notebook** or **VS Code** with the Jupyter extension

### 1. Clone the repository

```bash
git clone https://github.com/happyananya/code_ai_detector.git
cd code_ai_detector
```

### 2. Install dependencies

```bash
pip install numpy pandas scikit-learn
```

### 3. Prepare your dataset

Place your `.c` and `.h` files in a single directory, e.g.:

```
dataset/
├── file1.c
├── file2.c
├── helper.h
└── ...
```

### 4. Run the notebook

Open `ai_detector.ipynb` in Jupyter or VS Code, update the path in the last cell:

```python
analyze("/path/to/your/dataset")
```

Then run all cells. You'll see output like:

```
   KeywordUsage  CyclomaticComplexity  ...  Cluster  LikelyAI
0            12                     5  ...        0     False
1            45                    18  ...        1      True
...

Silhouette Score: 0.6234
Estimated AI-generated code files: 8 out of 20
Percentage of AI-generated code: 40.00%
```

---

## 📊 Sample Output

| Filename | Cluster | Likely AI? |
|----------|:-------:|:----------:|
| `sort.c` | 0 | ❌ Human |
| `gen_tree.c` | 1 | ✅ AI |
| `utils.h` | 0 | ❌ Human |
| `solution.c` | 1 | ✅ AI |

> **Silhouette Score: 0.62** — higher scores (closer to 1.0) indicate better-separated clusters.

---

## 📁 Project Structure

```
code_ai_detector/
├── ai_detector.ipynb   # Main notebook — feature extraction + clustering
└── README.md           # You are here
```

---

## 🛠️ Tech Stack

- **NumPy** — numerical computation
- **Pandas** — tabular data handling
- **scikit-learn** — K-Means clustering & evaluation
- **re / math / collections** — feature extraction from source code

---

## 📝 License

This project is open-source under the [MIT License](LICENSE).

---

<div align="center">

Made with ☕ by [happyananya](https://github.com/happyananya)

</div>
