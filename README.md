# DS_4021_final

Final project for DS 4021 class.

Link to dataset: https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life

## What This Repository Contains

This repository contains the final project for DS 4021 by Raunak Hota (Ronny) and Luca Sambat. It holds the data, the Jupyter notebooks, the saved outputs, and the final report.

**Research question:** How accurately can a student's daily social media use, sleep, and stress level together predict their GPA?

**Task:** Regression. The target is `Academic_Performance_GPA`. Models are compared with 5-fold cross-validation on the training set, using R² and mean squared error (MSE). The data was split into a training set (3,600 students) and a held-out reporting set (900 students). The reporting set is used only once, for the final evaluation.

**Models:** ElasticNet regression and Random Forest regression (scikit-learn), and a neural network (PyTorch).

**Final result:** The ElasticNet that uses the 3 features from the research question was selected by cross-validation. On the held-out reporting set it scored R² = 0.5363 and MSE = 0.0723.

## 1. Software and Platform

- **Notebook format:** Jupyter notebooks (`.ipynb`).
- **Python packages:** pandas, numpy, scikit-learn, matplotlib, seaborn, and PyTorch (`torch`).
- **Operating systems:** Linux (UVA HPC and Google Colab) and Windows (local computer).

The notebooks were run in different environments, so the Python and package versions differ.

| Notebook | Where it was run | Operating system | Python | Package versions |
|---|---|---|---|---|
| `student1_ronnyh_elasticnet_randomforest.ipynb` | JupyterLab on UVA HPC | Linux | 3.12.3 | pandas 3.0.1, numpy 2.4.3, scikit-learn 1.8.0 |
| `final_reporting_set_evaluation.ipynb` | Google Colab | Linux | 3.13.18 | pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1, matplotlib 3.10.0 |
| `neural_networks.ipynb` | Local Python virtual environment | Windows | 3.13.14 | torch 2.15.0, pandas 3.1.2, numpy 2.5.5, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2 |
| `descriptive_analysis.ipynb` | Google Colab | Linux | 3.13.18 | pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2 |

The file `requirements.txt` lists the packages of the Windows environment. To recreate it, run `pip install -r requirements.txt`.

## 2. Map of the Documentation

```
DS_4021_final/
├── README.md
├── final_report.pdf
├── requirements.txt
├── .gitignore
├── Data/
│   ├── training_set.csv
│   └── reporting_set.csv
├── NOTEBOOKS/
│   ├── descriptive_analysis.ipynb
│   ├── student1_ronnyh_elasticnet_randomforest.ipynb
│   ├── neural_networks.ipynb
│   ├── final_reporting_set_evaluation.ipynb
│   └── nn_info/
│       ├── nn_comparison.csv
│       ├── nn_final_model.pt
│       ├── nn_results.csv
│       └── nn_results_3features.csv
└── OUTPUT/
    ├── student1_cv_summary.csv
    ├── student1_model_comparison.png
    ├── final_cv_comparison.csv
    ├── final_reporting_set_results.csv
    └── final_reporting_set_plots.png
```

| Location | File | What it contains |
|---|---|---|
| Top level | `README.md` | This file |
| Top level | `final_report.pdf` | Final report (1 to 2 pages) |
| Top level | `requirements.txt` | Python packages of the Windows environment |
| Top level | `.gitignore` | Files that git ignores (the virtual environment) |
| `Data/` | `training_set.csv` | 3,600 students, used for all tuning and cross-validation |
| `Data/` | `reporting_set.csv` | 900 students, held out and used once for the final evaluation |
| `NOTEBOOKS/` | `descriptive_analysis.ipynb` | Exploratory plots and summary statistics (training set) |
| `NOTEBOOKS/` | `student1_ronnyh_elasticnet_randomforest.ipynb` | Student 1: ElasticNet and Random Forest |
| `NOTEBOOKS/` | `neural_networks.ipynb` | Student 2: PyTorch neural network |
| `NOTEBOOKS/` | `final_reporting_set_evaluation.ipynb` | Model selection and final evaluation on the reporting set |
| `NOTEBOOKS/nn_info/` | `nn_comparison.csv` | Neural network cross-validation results next to the baseline |
| `NOTEBOOKS/nn_info/` | `nn_final_model.pt` | Saved weights of the final all-feature neural network |
| `NOTEBOOKS/nn_info/` | `nn_results.csv` | Tuning results for all 96 neural network settings (13 features) |
| `NOTEBOOKS/nn_info/` | `nn_results_3features.csv` | Tuning results for all 20 neural network settings (3 features) |
| `OUTPUT/` | `student1_cv_summary.csv` | Cross-validation results of the ElasticNet and Random Forest |
| `OUTPUT/` | `student1_model_comparison.png` | Figure comparing the ElasticNet and Random Forest results |
| `OUTPUT/` | `final_cv_comparison.csv` | Cross-validation results of all three models |
| `OUTPUT/` | `final_reporting_set_results.csv` | Final scores on the reporting set |
| `OUTPUT/` | `final_reporting_set_plots.png` | Predicted vs. actual GPA and residual plots on the reporting set |

## 3. Group Member Responsibilities

| Group member | Student | Assigned modeling task | Notebook |
|---|---|---|---|
| Raunak Hota (Ronny) | Student 1 | ElasticNet regression (a penalized linear model) and Random Forest regression (a bagging ensemble) | `NOTEBOOKS/student1_ronnyh_elasticnet_randomforest.ipynb` |
| Luca Sambat | Student 2 | One neural network, implemented and trained in PyTorch | `NOTEBOOKS/neural_networks.ipynb` |

Each group member has a different modeling task. The notebooks listed here are the same ones that were uploaded to Canvas for the individual component.
