# Life-Expectancy-Exploratory-Data-Analysis
What actually moves life expectancy up or down across the world over a decade and a half? This notebook walks through an exploratory data analysis (EDA) of the Life Expectancy Data dataset (2,938 rows and 22 columns spanning 193 countries from 2000 to 2015), focusing on careful data hygiene before drawing conclusions.

# Global Life Expectancy Exploratory Data Analysis (2000–2015)

An exploratory data analysis (EDA) of the WHO **Life Expectancy Data** dataset (`2,938` rows across `193` countries and `22` indicators from `2000` to `2015`) using Python (`pandas`, `numpy`, `matplotlib`, `seaborn`).

## Key Highlights
- **Data Cleaning & Quality Checks:** Standardized column names, verified zero duplicate records, and diagnosed extreme values using the `1.5 * IQR` rule.
- **Two-Stage Median Imputation:** Addressed high missingness in `Population` (`22.19%`), `Hepatitis_B` (`18.82%`), and `GDP` (`15.25%`) by imputing medians first by `Country` and then by development `Status`.
- **Global Trends & Disparities:**
  - **Development Split:** Compared `161` Developing countries (`83.42%`) against `32` Developed countries (`16.58%`).
  - **16-Year Progress:** Tracked global average life expectancy rising from `66.75` years in `2000` to `71.62` years in `2015` (`+4.87` years overall).
  - **Country Extremes:** Contrasted top-performing nations (such as Japan at `~82.5` years) with lagging regions (such as Sierra Leone at `~46.1` years) to highlight a `~36`-year gap.

## Tech Tools 
- **Language:** Python
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook
