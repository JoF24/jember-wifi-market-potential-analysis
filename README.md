# Jember Wi-Fi Market Potential Analysis

This repository contains the source code for analyzing the home Wi-Fi (fixed broadband) market potential in Jember Regency, East Java, Indonesia.

The research utilizes socioeconomic characteristics to identify potential market segments and evaluate the affordability of home Wi-Fi packages across 248 villages and urban villages.

## Research Overview

The analysis consists of three main components:

### 1. Small Area Estimation (SAE)

Small Area Estimation (SAE) is used to estimate per-capita expenditure at the village level. Principal Component Analysis (PCA) is utilized to construct a Composite Socioeconomic Index (CSI) as part of the estimation process.

### 2. K-Medoids Clustering

K-Medoids clustering is applied to segment 248 villages and urban villages based on socioeconomic characteristics.

The clustering process includes:

- Data preprocessing and integration.
- Min-Max Scaling.
- Manhattan distance.
- Partitioning Around Medoids (PAM).
- K-Medoids++ initialization.
- Cluster evaluation using the Silhouette Score.
- PCA-based cluster visualization.

The number of clusters is evaluated for k = 2 to 5.

### 3. Wi-Fi Package Affordability Analysis

This analysis evaluates the affordability of home Wi-Fi packages by comparing estimated household internet expenditure with available package prices.

The results are used to identify areas where estimated internet expenditure may be insufficient to afford the lowest available Wi-Fi package.

## Dataset

The research uses data from the following sources:

- **Badan Pusat Statistik (BPS):** Socioeconomic data from *Kecamatan dalam Angka 2025* and *Kabupaten Jember dalam Angka 2025*.
- **Wi-Fi Package Data:** Home Wi-Fi package prices and internet speeds collected in 2025.

The study covers 248 villages and urban villages in Jember Regency.

*Note: The original datasets are not included in this repository.*

## Repository Contents

| File | Description |
|---|---|
| `jember-wifi-market-potential-analysis.ipynb` | Main Jupyter Notebook containing data preprocessing, SAE, K-Medoids clustering, visualization, and Wi-Fi package affordability analysis. |

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Scikit-learn-extra
- Matplotlib
- Seaborn
- OpenPyXL

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Prepare the datasets required by the notebook.
4. Open the `.ipynb` file using Jupyter Notebook or Google Colab.
5. Adjust the dataset file paths according to your environment.
6. Run the notebook cells sequentially.

## Research Scope

- **Study Area:** Jember Regency, East Java, Indonesia.
- **Geographical Units:** 248 villages and urban villages.
- **Estimation Method:** Small Area Estimation (SAE).
- **Clustering Algorithm:** K-Medoids.
- **Distance Metric:** Manhattan.
- **Clustering Method:** Partitioning Around Medoids (PAM).
- **Cluster Evaluation:** Silhouette Score.
- **Dimensionality Reduction:** Principal Component Analysis (PCA).

## Author

Developed as part of an undergraduate thesis research project on home Wi-Fi market potential analysis in Jember Regency, Indonesia.
