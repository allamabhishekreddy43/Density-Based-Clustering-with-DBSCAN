# Density-Based Clustering with DBSCAN  
Analysis of Arbitrary-Shaped Patterns and Noise

This repository contains the implementation and supporting files for a clustering study using DBSCAN (Density-Based Spatial Clustering of Applications with Noise). The project demonstrates how DBSCAN identifies clusters of arbitrary shape and isolates noise, and compares these results with a centroid-based clustering method (K-Means).

The accompanying report provides conceptual foundations, mathematical formulation, parameter sensitivity analysis, and comparative evaluation.

---

## 1. Project Overview

The objective is to analyse density-based clustering behaviour using DBSCAN and to highlight differences compared with K-Means.  
The dataset used consists of multiple non-linear geometric structures and irregularly distributed noise points. This design emphasises the strength of DBSCAN in recovering non-convex cluster shapes.

Key components include:

- Generating synthetic non-linear structures  
- Visualising raw distributions  
- Selecting DBSCAN parameters using a k-distance plot  
- Fitting DBSCAN and interpreting results  
- Comparing DBSCAN with K-Means on the same dataset  
- Analysing parameter sensitivity (eps variation)  
- Supporting the analysis with clear visual evidence  

---

## 2. Methods

### DBSCAN
A density-based clustering algorithm defined by two parameters:

- eps: neighbourhood radius  
- min_samples: minimum points required to form a dense region  

Points are categorised into core points, border points, or noise depending on local density. The algorithm does not require the number of clusters to be specified.

### K-Means
Used as a comparative method.  
K-Means partitions data into K clusters based on Euclidean distances from centroids and assumes spherical cluster shapes.

---

## 3. Repository Structure

project-root/
│
├── dbscan_clustering.ipynb      # Complete Jupyter Notebook
├── README.md                    # Documentation file
├── requirements.txt             # Required dependencies
├── report/                      # Contains the PDF report (optional)
│     └── DBSCAN_Report.pdf
├── figures/                     # Optional folder for exported plots
│     ├── raw_data.png
│     ├── k_distance.png
│     ├── dbscan.png
│     ├── kmeans.png
│     └── eps_variations.png
└── LICENSE                      # MIT License (optional)

---

## 4. How to Run the Notebook

1. Install the dependencies:

pip install -r requirements.txt

2. Start Jupyter:

jupyter notebook

3. Open the file:

dbscan_clustering.ipynb

4. Run all cells sequentially.  
All figures shown in the report will be generated automatically.

---

## 5. Reproducibility

- A fixed random seed ensures consistent clustering results.  
- All computations are performed using open-source Python libraries.  
- The notebook is self-contained and requires no external files.  
- The synthetic dataset is programmatically generated, ensuring identical reproduction.

---

## 6. References

Ester, M., Kriegel, H.P., Sander, J. & Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. Proceedings of the 2nd ACM SIGKDD.

Jain, A.K. (2010). Data clustering: 50 years beyond K-Means. Pattern Recognition Letters.

Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research.

---

## 7. License  
This project may optionally include an MIT License to clarify usage rights.
