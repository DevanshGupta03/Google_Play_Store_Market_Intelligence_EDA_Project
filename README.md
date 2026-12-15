# Google Play Store Market Intelligence & App Performance Analysis

<p align="center">
  <strong>Exploratory Data Analysis | Python | Data Analytics</strong>
</p>

## About the Project

The Google Play Store contains applications across multiple categories, with different ratings, installation counts, review volumes, and pricing models.

This project explores Google Play Store application data to understand market distribution, application performance, user engagement, and pricing patterns.

The project follows an end-to-end data analysis workflow, starting with raw data inspection and cleaning, followed by statistical analysis, visualization, and business insights.

## Project Objectives

- Understand the distribution of applications across categories.
- Analyse Free vs Paid application models.
- Explore application ratings and user engagement.
- Identify applications with high installation and review counts.
- Compare application performance across categories.
- Analyse pricing patterns among paid applications.
- Identify relationships between numerical variables.
- Generate meaningful business insights from the analysis.

## Technology Stack

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| NumPy | Numerical and statistical operations |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

## Dataset Overview

The project uses a Google Play Store dataset containing application-level information.

**Dataset files:**

- `Google_Play_Store_Messy.csv` – Original dataset.
- `Google_Play_Store_Cleaned.csv` – Cleaned dataset generated during the project.

**Key attributes include:**

| Column | Description |
|---|---|
| App Name | Application name |
| Category | Application category |
| Rating | Average user rating |
| Reviews | Number of user reviews |
| Size | Application size |
| Installs | Installation count |
| Type | Free or Paid |
| Price | Application price |
| Content Rating | Target audience classification |
| Genres | Application genre |
| Last Updated | Date of last update |

## Project Workflow

1. Data Loading and Initial Inspection
2. Data Understanding and Quality Assessment
3. Data Cleaning and Preparation
4. Numerical Analysis using NumPy
5. Exploratory Data Analysis
6. Data Visualization
7. Business Insights and Recommendations
8. Exporting the Cleaned Dataset

## Exploratory Data Analysis

The analysis explores the following areas:

- **Category Analysis:** Application distribution across different categories.
- **Application Type Analysis:** Comparison of Free and Paid applications.
- **Rating Analysis:** Distribution and patterns in application ratings.
- **Installation Analysis:** Application popularity and installation trends.
- **Category Performance:** Comparison of ratings and installations across categories.
- **Genre Analysis:** Distribution of applications across genres.
- **Pricing Analysis:** Price distribution among paid applications.
- **Correlation Analysis:** Relationships between numerical variables.

## Visualizations

The project uses different visualization techniques to identify patterns and communicate findings:

- Bar Charts
- Count Plots
- Histograms
- Scatter Plots
- Box Plots
- Pie and Donut Charts
- Correlation Heatmaps
- Pair Plots

## Repository Structure

```text
Google_Play_Store_Market_Intelligence_EDA_Project/
│
├── Data/
│   ├── Google_Play_Store_Messy.csv
│   └── Google_Play_Store_Cleaned.csv
│
├── Notebooks/
│   └── Google_Play_Store_EDA.ipynb
│
├── Visualizations/
│
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/DevanshGupta03/Google_Play_Store_Market_Intelligence_EDA_Project.git
```

**2. Navigate to the project directory**

```bash
cd Google_Play_Store_Market_Intelligence_EDA_Project
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Open the Jupyter Notebook**

Open `Notebooks/Google_Play_Store_EDA.ipynb` using Jupyter Notebook or VS Code and execute the cells sequentially.

## Key Deliverables

- Cleaned and analysis-ready dataset.
- Statistical analysis using NumPy.
- Exploratory data analysis using Pandas.
- Visual insights using Matplotlib and Seaborn.
- Business-oriented findings and recommendations.

## Project Limitations

- The dataset represents a snapshot and may not reflect current Google Play Store conditions.
- Installation counts are represented as ranges or thresholds rather than exact download counts.
- Missing values and data inconsistencies may affect certain analyses.
- Correlation does not imply causation.

## Author

**Devansh Gupta**

GitHub: [DevanshGupta03](https://github.com/DevanshGupta03)

---

<p align="center">
  <strong>Google Play Store Market Intelligence & App Performance Analysis</strong>
  <br>
  Python | Data Analytics | Exploratory Data Analysis
</p>
