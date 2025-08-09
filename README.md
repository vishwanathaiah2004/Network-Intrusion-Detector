<p align="center">
  <img src="https://img.icons8.com/fluency/96/hacker.png" width="80" alt="logo"/>
</p>

<h1 align="center">Network Intrusion Detector</h1>

<p align="center">
  🛡️ A machine learning-based system to detect network intrusions.<br>
  Developed for a PRML academic project using the KDD Cup 1999 dataset.
</p>

<p align="center">
  <img alt="Language" src="https://img.shields.io/badge/Python-3.8%2B-blue">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
  <img alt="Status" src="https://img.shields.io/badge/Project-Active-brightgreen">
</p>

---

## 🚀 Overview

This project implements and compares several machine learning models for intrusion detection, including:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Naive Bayes
- Random Forest
- XGBoost
- Artificial Neural Network (ANN)

Each model is implemented in a separate Jupyter notebook.

---

## 📊 Dataset

- **KDD Cup 1999** – [Download here](http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html)
- Place the file (e.g. `kddcup.data_10_percent.csv`) inside a `data/` folder.

---

## ⚙️ Setup Instructions

```bash
git clone https://github.com/Shivam2Goyal/Network-Intrusion-Detector.git
cd Network-Intrusion-Detector
pip install -r requirements.txt
If requirements.txt is missing:

bash
Copy
Edit
pip install numpy pandas scikit-learn matplotlib seaborn xgboost tensorflow
🧪 Running the Models
Use Jupyter to explore and run the models:

bash
Copy
Edit
jupyter notebook
Open any notebook from the /notebooks folder to train and evaluate individual models.

📈 Example Output
Typical metrics displayed:

✅ Accuracy

✅ Precision, Recall, F1-Score

✅ Confusion Matrix

Sample:

mathematica
Copy
Edit
Random Forest Accuracy: ~98%
🙌 Contributing
Pull requests are welcome! You can contribute by:

Improving preprocessing

Adding new models

Optimizing hyperparameters

Enhancing visualizations

📄 License
This project is licensed under the MIT License.

