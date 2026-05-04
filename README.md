# IoT Network Intrusion Detection with Graph Centrality Metrics

An end-to-end machine learning pipeline that evaluates how incorporating complex network graph properties (centrality metrics) impacts the detection of cyberattacks in IoT networks.

## 📌 Project Overview
Traditional Network Intrusion Detection Systems (NIDS) rely heavily on isolated flow statistics (packet counts, bytes). This project explores whether adding **topological network context** improves the detection of highly imbalanced, sophisticated attack types. 

Using the **NF-UNSW-NB15-v3** dataset, we built baseline ML classifiers using raw NetFlow features, mapped the network topology using directed graphs, and evaluated model performance when graph centrality metrics were combined with the original data.

### Key Question Addressed
*Does graph structure improve detection, and why?*
Yes, but only when combined with raw flow features. While graph metrics alone cannot differentiate between high-volume benign traffic (e.g., DNS servers) and DoS attacks, merging topological data with flow statistics gives tree-based models a new dimension for decision splitting, resulting in improved Macro Recall for minority attack classes.

## 📊 Dataset
**NF-UNSW-NB15-v3**
- **Total Flows:** 2,365,424
- **Class Distribution:** 94.6% Benign / 5.4% Attack
- **Attack Categories (9):** Exploits, Fuzzers, Generic, Reconnaissance, DoS, Backdoor, Shellcode, Analysis, Worms.

## 🚀 Methodology
The project follows a 4-step experimental pipeline:
1. **Baseline ML Classification:** Training Decision Tree and Random Forest classifiers on raw numerical flow features using `class_weight='balanced'`.
2. **Graph Construction:** Building a directed network graph using `NetworkX`, where nodes are IP addresses and edges are flows.
3. **Centrality Extraction:** Computing In-Degree, Out-Degree, PageRank, and Betweenness Centrality for all network nodes.
4. **Merged Evaluation:** Retraining the classifiers on three feature sets (Baseline, Network Only, Merged) and comparing Accuracy, Macro F1, and Macro Recall.

## 📈 Results Summary
*Results based on the Random Forest Classifier*

| Feature Set | Accuracy | Macro F1 | Macro Precision | Macro Recall |
| :--- | :--- | :--- | :--- | :--- |
| **Baseline Data** | 0.9903 | 0.7821 | 0.7857 | 0.8256 |
| **Network Only** | 0.9500 | 0.1385 | 0.1275 | 0.2440 |
| **Merged Data** | **0.9905** | **0.7823** | 0.7843 | **0.8280** |

## 🛠️ Technologies & Libraries
- **Python 3.x**
- **Data Processing:** `pandas`, `numpy`
- **Machine Learning:** `scikit-learn` (RandomForest, DecisionTree, Metrics)
- **Graph Processing:** `NetworkX`
- **Visualization:** `matplotlib`, `seaborn`

## ⚙️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Nb-Richard/nids_graph_analysis.git
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas numpy scikit-learn networkx matplotlib seaborn
   ```
3. Download the [NF-UNSW-NB15-v3 dataset](https://staff.itee.uq.edu.au/marius/NIDS_datasets/) and place the CSV in the root directory.
4. Run the Jupyter Notebook `nids.ipynb`.