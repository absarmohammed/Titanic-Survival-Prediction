# Titanic ML Project - README

## Project Overview
This project predicts Titanic passenger survival using both from-scratch (NumPy-only) and library-based (scikit-learn, XGBoost) machine learning models. All code and analysis are provided in Jupyter notebooks.

## Folder Structure
- `A_minimal_prep_and_split.ipynb`: Data loading and preprocessing
- `B_from_scratch_models.ipynb`: NumPy-only model implementations
- `C_library_models.ipynb`: Library-based model implementations
- `D_report_analysis.pdf`: Analysis and reporting
- `dataset/`: Contains Titanic-Dataset.csv

## How to Run
1. **Install Required Packages**
   - Python 3.9 or later recommended
   - Install dependencies:
     ```bash
     pip install numpy pandas matplotlib seaborn scikit-learn xgboost
     ```
2. **Open Notebooks**
   - Use JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension.
   - Run each notebook in order: A → B → C → D.

3. **Data**
   - Ensure `dataset/Titanic-Dataset.csv` is present in the `dataset/` folder.

## Package Versions Used
- numpy >= 1.21
- pandas >= 1.3
- matplotlib >= 3.4
- seaborn >= 0.11
- scikit-learn >= 1.0
- xgboost >= 1.5 (optional, for boosting)

## Notes
- All code is in notebooks; no .py files are used.
- Section B uses only NumPy (no scikit-learn models or metrics).
- Section C uses scikit-learn and xgboost for library implementations.
- For reproducibility, random seeds are set where possible.

## Contact
For questions, contact: AbsarMMM
