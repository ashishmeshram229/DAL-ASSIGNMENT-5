# 🌐 DA5401 A5: Visualizing Data Veracity Challenges in Multi-Label Classification

**Student Name:** Ashish Rajhans Meshram  
**Roll No:** DA25M016  

---

## 📖 Overview
This assignment investigates the **Yeast Multi-Label Classification Dataset** using **manifold visualization techniques**.  
The primary objective is to identify **data veracity issues** such as:

- 🟦 Noisy Labels  
- 🟦 Outliers  
- 🟦 Ambiguous Instances  

We apply **t-SNE** and **Isomap** embeddings to uncover hidden structures, overlaps, and problematic regions that affect classification performance.

---

## 📌 Notebook Outline

### 🔹 Part A: Preprocessing
- Load dataset: `X` (86 features) and `Y` (14 binary labels)  
- Report dataset dimensions (`X.shape`, `Y.shape`)  
- Construct simplified categorical coloring:
  - Top 2 most frequent single-label classes  
  - Most frequent multi-label combination  
  - All other cases grouped as **"Other"**  
- Standardize features using **StandardScaler**

---

### 🔹 Part B: t-SNE & Veracity Analysis
- Generate 2D **t-SNE embeddings** with perplexities: 5, 30, 50  
- Visualize scatter plots by simplified categories  
- Identify **noisy labels** (mismatched cluster placement)  
- Detect **outliers** using neighborhood-based analysis  
- Mark **ambiguous instances** (low label purity)  
- Discuss classification challenges from veracity issues  

---

### 🔹 Part C: Isomap & Manifold Structure
- Compute **Isomap embeddings** with `n_neighbors` = 5, 10, 20  
- Visualize manifold-preserving projections  
- Compare **Isomap vs t-SNE** (global vs local structure)  
- Highlight insights from manifold connectivity and geometry  

---

### 🔹 Part D: Conclusion & Recommendations
- Summarized identified **noisy labels, outliers, and ambiguous samples**  
- Compared strengths & limitations of **t-SNE vs Isomap**  
- Recommendations:
  - 🧹 Data cleaning & preprocessing  
  - 🛡️ Robust handling of veracity issues  
  - 🔍 Careful choice of visualization techniques for inspection  

---

## 📂 Deliverables
- ✅ **Jupyter Notebook** with all code, plots, and explanations  
- ✅ **Visualizations** for t-SNE and Isomap embeddings  
- ✅ **Interpretation & Analysis** of veracity issues  
- ✅ **Final Report** (this README)  

---

## 📊 Key Takeaways
- **t-SNE** excels at capturing local neighborhood structures and highlighting noisy labels/ambiguous instances.  
- **Isomap** preserves global manifold geometry and helps detect structural connectivity issues.  
- Combining both methods provides deeper insights into **data veracity challenges** for multi-label classification tasks.  

