# Childhood Malnutrition Classification - Peru 2024

## Overview

This project analyzes childhood malnutrition data from Peru using machine learning algorithms to classify nutritional status based on anthropometric measurements. The analysis uses the WHO growth standards to calculate Weight-for-Height Z-scores (WHZ) and classify children into different malnutrition categories.

## Data Source

Dataset extracted from: [SIEN - Sistema de Información del Estado Nutricional de Niños y Gestantes](https://www.datosabiertos.gob.pe/dataset/sien-sistema-de-informaci%C3%B3n-del-estado-nutricional-de-ni%C3%B1os-y-gestantes-per%C3%BA-inscenan)

The dataset contains nutritional information for children across all departments of Peru from the SIEN-HIS (Health Information System) for 2024.

## Installation

### Required Libraries

Install the required Python packages using pip:

```bash
pip install seaborn
pip install pandas
pip install numpy
pip install matplotlib
pip install scikit-learn
pip install geopandas
pip install skl2onnx
pip install onnxruntime
pip install lightgbm catboost xgboost
pip install imbalanced-learn
```

### Core Dependencies

- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn, geopandas
- **Machine Learning**: scikit-learn, xgboost, catboost, lightgbm
- **Model Export**: skl2onnx, onnxruntime
- **Imbalanced Data Handling**: imbalanced-learn

## Project Structure

```
CINTA MUAC/
├── notebook/
│   └── Notebook - Malnutrition.ipynb
├── BD SIEN-HIS Niños 2024/
│   └── Pt/                      # CSV files by department
├── Standards/
│   └── WHZ/                     # WHO Weight-for-Height tables
├── img/                         # Generated visualizations
├── modelos/                     # Trained models (ONNX format)
└── Departamental INEI 2023/     # Shapefiles for mapping
```

## Methodology

### 1. Data Preprocessing

- **Data Loading**: Consolidation of CSV files from all Peruvian departments
- **Duplicate Removal**: Identification and elimination of duplicate records
- **Feature Engineering**:
  - Age calculation from birth date and attention date
  - Gender encoding (F: 0, M: 1)
  - Height rounding to 0.5 cm intervals for WHO table matching

### 2. Anthropometric Classification

The project calculates the **Weight-for-Height Z-score (WHZ)** using WHO LMS parameters:

- For children 0-24 months: Weight-for-Length tables
- For children 2-5 years: Weight-for-Height tables
- Separate tables for boys and girls

**Classification Categories** (based on WHO standards):

| Category | Z-score Range | Label Code |
|----------|--------------|------------|
| Severe Acute Malnutrition | z < -3 | 0 |
| Moderate Acute Malnutrition | -3 ≤ z < -2 | 1 |
| Normal | -2 ≤ z ≤ 2 | 2 |
| Overweight | 2 < z ≤ 3 | 3 |
| Obesity | z > 3 | 4 |

### 3. Data Balancing

- **Technique**: RandomOverSampler
- **Applied to**: Training set only
- **Purpose**: Address class imbalance in malnutrition categories

### 4. Machine Learning Models

Four ensemble algorithms were trained and evaluated:

#### Random Forest
- Hyperparameter tuning via RandomizedSearchCV
- Optimized parameters: 500 estimators, max_depth=50, entropy criterion
- Cross-validation: Stratified K-Fold (3 splits)

#### XGBoost
- Multi-class classification with early stopping
- Optimized learning rate: 0.2
- Regularization: L1=0.1, L2=10
- Scale pos weight: 5 for imbalanced classes

#### CatBoost
- Gradient boosting with categorical features support
- 400 iterations, depth=10
- Bagging temperature: 1

#### LightGBM
- Gradient-based one-side sampling
- 200 estimators, learning rate=0.2
- Leaf-wise tree growth strategy

### 5. Model Evaluation

**Metrics Used**:
- Accuracy
- Precision (weighted)
- Recall (weighted)
- F1-Score (weighted)
- Jaccard Index
- Cohen's Kappa
- Balanced Accuracy
- Confusion Matrix

**Dataset Split**:
- Training: 70%
- Validation: 15%
- Testing: 15%

## Key Features

### Geographic Visualization

The project includes geographic analysis using geopandas to visualize malnutrition cases by department across Peru, with special handling for Lima and Callao regions.

### Feature Set

The final model uses four anthropometric features:
- **Weight** (Peso): in kilograms
- **Height** (Talla): in centimeters
- **Age** (Edad): in months
- **Gender** (Genero): binary encoding

### Model Export

Models are exported to ONNX format for deployment:
```python
# Example: Random Forest export
from skl2onnx import convert_sklearn
onnx_model = convert_sklearn(model_rf, initial_types=initial_type)
```

## Results

The notebook generates:
- Distribution analysis of malnutrition classes
- Confusion matrices for each model
- Geographic heat maps of cases by department
- Comparative performance metrics across algorithms

## Usage

1. **Data Preparation**: Ensure WHO standard tables are in `Standards/WHZ/` directory
2. **Run Notebook**: Execute cells sequentially in Jupyter
3. **View Visualizations**: Check `img/` folder for generated plots
4. **Access Models**: Trained models saved in `modelos/` as ONNX files

## WHO Standards Required

The project requires WHO growth standard tables:
- `wfl_boys_0-to-2-years_zscores.xlsx`
- `wfh_boys_2-to-5-years_zscores.xlsx`
- `wfl_girls_0-to-2-years_zscores.xlsx`
- `wfh_girls_2-to-5-years_zscores.xlsx`

## Notes

- All visualizations are saved at 300 DPI resolution
- The project handles missing values and outliers
- Geographic data uses INEI 2023 departmental boundaries
- Models are optimized for imbalanced multi-class classification

## License

This project uses open data from the Peruvian government (Datos Abiertos Peru) and follows WHO anthropometric standards for child growth assessment.
