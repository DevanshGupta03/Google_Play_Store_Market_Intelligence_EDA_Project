# Google Play Store Market Intelligence & App Performance Analysis

An exploratory data analysis project focused on understanding the Google Play Store app ecosystem through application categories, ratings, installs, pricing, and free-versus-paid distribution.

The project uses Python-based data analysis and visualizations to identify patterns in app performance and explore how different app attributes relate to user engagement.

---

## Project Overview

The Google Play Store contains applications across a wide range of categories, genres, pricing models, and audience groups. This project explores the dataset to understand how apps are distributed across the marketplace and how they perform based on ratings, installs, and other available attributes.

The analysis covers data cleaning, exploratory analysis, and visual storytelling through charts.

## Objectives

- Explore the distribution of applications across categories and genres.
- Analyze application ratings and rating ranges.
- Examine app installation patterns and identify highly installed applications.
- Compare free and paid applications.
- Explore paid application pricing.
- Identify categories with high average ratings and total installs.
- Study relationships between numerical variables using correlation analysis.

---

## Visual Analysis

The following charts are generated as part of the exploratory data analysis. Keep the image files inside the repository's `Visualizations` folder using the exact filenames shown below.

### 1. Application Distribution

**Applications by Category**

![Number of Applications by Category](Visualizations/Number%20of%20Applications%20by%20Category.png)

**Free vs Paid Application Distribution**

![Free vs Paid Application Distribution](Visualizations/Free%20vs%20Paid%20Application%20Distribution.png)

**Free vs Paid Applications**

![Free vs Paid Applications](Visualizations/Free%20vs%20Paid%20Applications.png)

### 2. Rating Analysis

**Distribution of Application Ratings**

![Distribution of Application Ratings](Visualizations/Distribution%20of%20Application%20Ratings.png)

**Applications by Rating Range**

![Applications by Rating Range](Visualizations/Applications%20by%20Rating%20Range.png)

**Top 10 Categories by Average Rating**

![Top 10 Categories by Average Rating](Visualizations/Top%2010%20Categories%20by%20Average%20Rating.png)

### 3. Installation Analysis

**Distribution of Application Installs**

![Distribution of Application Installs](Visualizations/Distribution%20of%20Application%20Installs.png)

**Top 10 Most Installed Applications**

![Top 10 Most Installed Applications](Visualizations/Top%2010%20Most%20Installed%20Applications.png)

**Top 10 Categories by Total Installs**

![Top 10 Categories by Total Installs](Visualizations/Top%2010%20Categories%20by%20Total%20Installs.png)

### 4. Genre Analysis

**Top 15 Application Genres**

![Top 15 Application Genres](Visualizations/Top%2015%20Application%20Genres.png)

### 5. Pricing Analysis

**Distribution of Paid Application Prices**

![Distribution of Paid Application Prices](Visualizations/Distribution%20of%20Paid%20Application%20Prices.png)

**Top 10 Most Expensive Paid Applications**

![Top 10 Most Expensive Paid Applications](Visualizations/Top%2010%20Most%20Expensive%20Paid%20Applications.png)

### 6. Correlation Analysis

**Correlation Heatmap**

![Correlation Heatmap](Visualizations/Correlation%20Heatmap.png)

---

## Dataset

The analysis uses a Google Play Store applications dataset containing app-level information such as:

- Application name
- Category and genre
- Rating and review count
- Application size
- Number of installs
- Application type (Free or Paid)
- Price
- Content rating
- Last updated date
- Current version
- Required Android version

### Data Preparation

The raw data was cleaned and prepared before analysis. The cleaning process included:

- Handling missing and inconsistent values.
- Converting relevant columns into suitable data types.
- Cleaning numeric fields such as installs, reviews, size, and price.
- Removing a malformed row where the record fields were shifted.
- Preserving missing update dates rather than assigning unsupported dates.
- Retaining unknown application-type values instead of guessing whether they were free or paid.
- Creating helper columns for further analysis.

The cleaned dataset contains **10,571 rows and 15 columns**.

> Dataset figures and analysis are based on the cleaned dataset included with this project. Missing or unknown values were not treated as confirmed facts.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| NumPy | Numerical operations |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis workflow |

---

## Repository Structure

```text
Google_Play_Store_Market_Intelligence_EDA_Project/
│
├── Data/
│   └── Google_Play_Store_Cleaned.csv
│
├── Notebooks/
│   └── EDA notebook
│
├── Visualizations/
│   ├── Applications by Rating Range.png
│   ├── Correlation Heatmap.png
│   ├── Distribution of Application Installs.png
│   ├── Distribution of Application Ratings.png
│   ├── Distribution of Paid Application Prices.png
│   ├── Free vs Paid Application Distribution.png
│   ├── Free vs Paid Applications.png
│   ├── Number of Applications by Category.png
│   ├── Top 10 Categories by Average Rating.png
│   ├── Top 10 Categories by Total Installs.png
│   ├── Top 10 Most Expensive Paid Applications.png
│   ├── Top 10 Most Installed Applications.png
│   └── Top 15 Application Genres.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/DevanshGupta03/Google_Play_Store_Market_Intelligence_EDA_Project.git
   ```

2. Open the project folder:

   ```bash
   cd Google_Play_Store_Market_Intelligence_EDA_Project
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the EDA notebook from the `Notebooks` folder and run the cells.

---

## Key Dataset Observations

- The cleaned dataset contains **10,571 applications**.
- **9,779** applications are marked Free, **786** are marked Paid, and **6** have an Unknown type.
- The average application rating is approximately **4.22**.
- The median application rating is **4.3**.
- FAMILY, GAME, and TOOLS are the three largest categories by application count.
- The correlation between reviews and installs is approximately **0.53**.

These are descriptive observations from this dataset; they should not be interpreted as proof that one app attribute causes another.

---

## Limitations

- The dataset represents a snapshot and may not reflect the current Google Play Store.
- Install counts are represented in ranges in the source data, so they are not exact download totals.
- Missing values and unknown entries can affect comparisons.
- Correlation indicates association, not causation.
- Results describe the available dataset and should not be generalized to every app or time period.

---

## Author

**Devansh Gupta**

- GitHub: [DevanshGupta03](https://github.com/DevanshGupta03)

---

If you find this project useful, feel free to explore the notebook and visualizations.
