<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#BreastCancer"><img src=".github/assets/banner.svg" width="100%" alt="Breast Cancer ML: Four classifiers, tuned and compared on the Wisconsin diagnostic data."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Run the notebook"></a>
  <a href="#-how-it-works"><img src=".github/assets/btn-how.svg" height="48" alt="Approach"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/BreastCancer?style=flat-square&color=F472B6&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/BreastCancer?style=flat-square&color=F472B6&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/BreastCancer?style=flat-square&color=F472B6&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/BreastCancer?style=flat-square&color=F472B6&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Benign or malignant? Four classic classifiers, tuned and compared on the Wisconsin breast-cancer data.</h3>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#F472B6','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#FB7185','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#F472B6','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  D[("Wisconsin diagnostic<br/>569 samples · 30 features")] --> E["Explore<br/>shape · correlations"]
  E --> S["Scale + split<br/>train / test"]
  S --> LR["Logistic<br/>Regression"]
  S --> KNN["KNN<br/>k swept 1…n"]
  S --> SVM["SVM<br/>linear kernel"]
  S --> DT["Decision<br/>Tree"]
  LR & KNN & SVM & DT --> M["Compare<br/>accuracy · F1 · confusion matrix"]
```

- Loads the dataset straight from `sklearn.datasets.load_breast_cancer` (also included as `data1.csv`).
- Sweeps **k** for KNN and plots accuracy against it to pick the best neighbourhood size.
- Compares models on accuracy, weighted F1, classification reports and confusion matrices.
- Then shrinks the training set to see how little data the best model needs.

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/BreastCancer.git && cd BreastCancer
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook breast_cancer.ipynb      # or: python breast_cancer.py
```

<details>
<summary><b>📖 Why this problem</b></summary>
<br>

Breast cancer is the most common cancer among women, and early, accurate classification of a breast mass as benign or malignant shapes everything that follows. This project asks how far well-tuned classical models can go on the features computed from a fine-needle aspirate image, and which one is the most reliable.

</details>

> [!IMPORTANT]
> A learning project, not a clinical tool.

**License:** [MIT](LICENSE).

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
