# 📊 **Trader Behaviour Insights — Data Science Assignment**

This repository contains the full solution for the **Trader Behaviour Insights** task.  
It follows the *exact directory structure required* in the assignment instructions and is fully compatible with **Google Colab** execution.

---

# 📁 **Repository Structure**

```
ds_harshith/
│
├── notebook_1.ipynb          # Main Google Colab notebook
├── notebook_2.ipynb          # Optional (can be empty or unused)
│
├── csv_files/                # All processed / intermediate CSVs
│   ├── trades_cleaned.csv
│   ├── fear_greed_processed.csv
│   ├── merged_cleaned.csv
│   └── account_stats.csv
│
├── outputs/                  # All visualizations generated from Notebook
│   ├── winrate_fear_vs_greed.png
│   ├── avg_pnl_by_sentiment.png
│   ├── avg_size_by_sentiment.png
│   └── pnl_distribution.png
│
├── ds_report.pdf             # Final 1-page summary PDF
└── README.md                 # Project documentation (this file)
```

This structure is mirrored in **Google Drive**, **Google Colab**, and **GitHub**, exactly as the assignment requires.

---

# 🚀 **Project Overview**

This project explores the relationship between:

- **Cryptocurrency market sentiment** (Fear vs. Greed Index)  
- **Trader performance on Hyperliquid** (PnL, win-rate, trade size, behaviour)

The goal is to determine whether trader actions change during **Fear** or **Greed** dominated market phases, and what insights can be recovered from the trading patterns.

---

# 📘 **About `notebook_1.ipynb`**

The main analysis notebook includes:

### ✔ **1. Environment Setup**
- Mounts Google Drive  
- Creates folder structure  
- Loads required libraries  

### ✔ **2. Data Loading**
Loads datasets from:
```
MyDrive/ds_harshith/csv_files/
```
and gracefully falls back to local `/mnt/data/`.

### ✔ **3. Timestamp Cleanup**
- Fixes corrupted strings  
- Handles `IST → UTC` shift  
- Extracts clean `date` and `date_utc`  

### ✔ **4. Sentiment Data Cleanup**
- Normalizes labels  
- Filters valid rows  
- Extracts clean calendar-based sentiment  

### ✔ **5. Merging Logic**
Two merges:
- Direct merge (date vs date)  
- Shift merge (date_utc vs date)  

The notebook automatically chooses the **best match**.

### ✔ **6. Feature Engineering**
Adds:
- `isProfit`
- `risk_score`
- `isLong`
- `hour`
- `absPnL`
- cleaned PnL values

### ✔ **7. Outlier Removal**
Uses 0.5–99.5 percentile trimming.

### ✔ **8. EDA Outputs**
All charts are exported into:
```
outputs/
```

### ✔ **9. Processed Data Exports**
Clean CSVs stored in:
```
csv_files/
```

---

# 📊 **Key Insights (Summary)**

A high-level summary is available in:  
👉 **`ds_report.pdf`**

This includes:
- Problem statement  
- Methodology  
- Challenges encountered  
- Key findings  
- Future recommendations  

---

# 🔗 **Google Colab Link**

> Make sure link sharing is set to “Anyone with the link can view”.

Paste your Colab link here:

```
https://colab.research.google.com/drive/1bOXvJGtnozmZK7D50Rcyfqf712Xy0but?usp=sharing
```

---

# 🛠 **How to Run This Project**

### **1. Open Colab**
```
File → Upload Notebook → notebook_1.ipynb
```

### **2. Make sure this folder exists in Drive:**
```
MyDrive/ds_harshith/
   ├── csv_files/
   └── outputs/
```

### **3. Upload raw datasets into:**
```
MyDrive/ds_harshith/csv_files/
```

### **4. Run all cells (Runtime → Run all)**

Everything—processing, merging, EDA, exports—will reproduce automatically.

---

# 📬 **Submission Package**

This repo is ready for submission. It contains:
- Structured directory  
- Final notebook  
- Report PDF  
- Processed data  
- EDA outputs  

---

# 🙌 **Author**
**Harshith Reddy**
