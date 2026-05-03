# OULAD Early At-Risk Prediction - Execution Instructions

**Student ID:** 2710874  

This repository contains the Jupyter Notebook (`OULAD_Individual_2710874.ipynb`) for the Machine Learning Individual Project. 

### ⚠️ IMPORTANT: Missing Data Files ⚠️
Due to standard upload size limits, the required OULAD CSV files (specifically the 10+ million row `studentVle.csv`) **are not included** in this submission. 

**To execute this notebook, please follow these setup steps:**

### 1. Download the Data
Please download the original Open University Learning Analytics Dataset from the official portal:
🔗 [OULAD Dataset Download](https://analyse.kmi.open.ac.uk/open-dataset)

### 2. File Placement
Extract the archive and place the following **five CSV files** directly into the same local directory as the `.ipynb` notebook:
* `studentInfo.csv`
* `studentVle.csv`
* `vle.csv`
* `assessments.csv`
* `studentAssessment.csv`

### 3. Dependencies
The notebook requires the following Python libraries to run successfully. You can install them via pip:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn optuna
```

Once the data files are in the same folder as the notebook and dependencies are installed, you can execute the notebook from start to finish.
