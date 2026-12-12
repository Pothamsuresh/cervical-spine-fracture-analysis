# Cervical Spine Fracture Analysis (EDA and Modelling)

Exploratory analysis and simple modelling of the **RSNA 2022 Cervical Spine Fracture Detection** dataset: how often each vertebra (C1-C7) is fractured, which vertebrae fracture together, how the bounding-box annotations are distributed, and how well one vertebra's fracture can be predicted from the others.

> **Scope:** the CSV files contain only labels and annotations, not the CT images. This project describes the data and studies how fractures cluster. It does **not** detect fractures from scans and is **not** a clinical tool.

## Dataset

- **Source:** [RSNA 2022 Cervical Spine Fracture Detection (Kaggle)](https://www.kaggle.com/competitions/rsna-2022-cervical-spine-fracture-detection)
- **Files used:** `train.csv`, `train_bounding_boxes.csv`, `test.csv`, `sample_submission.csv`
- **Size:** 2,019 patients with per-vertebra fracture labels (C1-C7), and 7,217 bounding boxes

> **Download the CSV files from Kaggle and place them in the same folder as the notebook.**
> The data is not included in this repository.

## What the notebook does

1. Checks data quality (missing values, duplicate patients)
2. Analyses fracture frequency overall and per vertebra
3. Studies the number of fractured vertebrae per patient, correlations and the most common pairs of fractured vertebrae
4. Analyses bounding boxes (size, location, boxes per patient, slice range) and links them to the fracture labels
5. Models each vertebra's fracture from the other six with Logistic Regression and Random Forest (balanced class weights, stratified 80/20 split)
6. Summarises the key findings and limitations

## Key findings

- **47.6%** of the 2,019 patients have at least one cervical spine fracture.
- The most frequently fractured vertebrae are **C7 (19.5%), C2 (14.1%) and C6 (13.7%)**. C3 is the least (3.6%).
- Most fractured patients have one fractured vertebra (623), but some have up to six.
- Fractures cluster in adjacent vertebrae. The most common pairs are **C6 + C7 (130 patients), C5 + C6 (90) and C1 + C2 (56)**.
- Only 235 of the 961 fractured patients have bounding box annotations. Patients with more fractured vertebrae have more annotated slices (about 17 for one fracture, 166 for six).

## Modelling results

Each vertebra is predicted from the fracture labels of the other six. ROC-AUC on the held-out test split (0.5 is random guessing):

| Vertebra | Logistic Regression | Random Forest |
|---|---|---|
| C1 | 0.617 | 0.631 |
| C2 | 0.648 | 0.659 |
| C3 | 0.850 | **0.863** |
| C4 | 0.734 | 0.772 |
| C5 | **0.795** | 0.781 |
| C6 | 0.739 | 0.741 |
| C7 | 0.644 | 0.625 |

- C3, C5 and C4 are the most predictable from the other vertebrae. C1, C2 and C7 are the least.
- This is an **association model**: it uses other vertebrae's labels, which would not be known in practice, so it shows how strongly fractures cluster and is not a clinical predictor.
- The test splits are small (for example, roughly 15 C3 fractures), so treat the scores as indicative.

## Limitations and next steps

- No CT images are used, so fractures cannot be detected from scans.
- **Next steps:** train a CNN on the CT slices to detect fractures per vertebra, use the bounding boxes for fracture localization, and handle the imbalance between vertebrae.

## How to Run

1. Clone this repository.
2. Download the CSV files from the Kaggle link above and place them in the same folder as the notebook.
3. Install the requirements:
   ```
   pip install -r requirements.txt
   ```
4. Open `Cervical_Spine_Fracture_Analysis.ipynb` and run **Kernel > Restart & Run All**.

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Author

**Pothamsetty Suresh Babu**
Email: pothamsuresh02@gmail.com
