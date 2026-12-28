# Uncovering Academic Profiles via Dimensionality Reduction

## Project Overview & Problem Statement
Raw academic grade averages often mask important subject-level trade-offs—such as strong performance in STEM subjects paired with lower scores in Humanities. This project applies linear (**Principal Component Analysis - PCA**) and non-linear (**t-Distributed Stochastic Neighbor Embedding - t-SNE**) dimensionality reduction techniques to 8-dimensional student grade records. By projecting student grades into 2D and 3D spaces, academic advisors can identify distinct student learning profiles and provide targeted support.

## Dataset Description
The dataset (`dataset/student_grades.csv`) contains **100 student records** with **9 columns**:
- `student_id`: Unique student identifier
- `math`: Mathematics grade
- `science`: Science (Physics/Chemistry/Biology) grade
- `cs`: Computer Science grade
- `band`: Band / Music elective grade
- `english`: English Language & Literature grade
- `history`: History & Social Studies grade
- `spanish`: Spanish / Foreign Language grade
- `physed`: Physical Education grade

## Methodology
1. **Exploratory Data Analysis (EDA)**: Inspected grade distributions, missing values, duplicates, and subject-level correlations.
2. **Preprocessing**: Isolated `student_id` and standardized all 8 subject grades using `StandardScaler` ($\mu = 0, \sigma = 1$).
3. **Linear Dimensionality Reduction (PCA)**:
   - Evaluated explained variance ratios via Scree Plots and Cumulative Variance charts.
   - Analyzed component loadings (eigenvectors) to interpret latent academic axes.
   - Visualized 2D and 3D PCA projections alongside K-Means student archetypes.
4. **Non-Linear Manifold Learning (t-SNE)**:
   - Tuned `perplexity` (`5`, `15`, `30`, `45`) to balance local neighborhood preservation and global structure.
   - Compared 2D PCA and 2D t-SNE projections side-by-side.

## Repository Structure
```text
Dimentionality_Reduction_Academic_Profiles_TMP/
├── dataset/
│   └── student_grades.csv
├── pca_academic_profiles.ipynb
├── tsne_academic_profiles.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation & Usage
1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run the notebooks in Jupyter:
   ```bash
   jupyter notebook
   ```
   - Run `pca_academic_profiles.ipynb` for EDA, PCA variance analysis, loadings, and 2D/3D projections.
   - Run `tsne_academic_profiles.ipynb` for t-SNE perplexity tuning and PCA vs. t-SNE comparison.

## Key Findings & Conclusion
- **Standardization** ensures all 8 subjects contribute equally to distance and variance calculations.
- **PCA** provides interpretable linear axes (e.g., overall academic performance vs. STEM/Humanities orientation) and shows how many components are needed to retain 85–95% of dataset variance.
- **t-SNE** (`perplexity=15`) effectively separates students into distinct local clusters, complementing PCA's global variance view.
- Together, these techniques enable data-driven academic advising beyond simple GPA cutoffs.
