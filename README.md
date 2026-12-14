# Housing Affordability in Catalonia

## Project Overview

This project analyzes housing affordability across 47 municipalities in Catalonia with more than 30,000 inhabitants.

The analysis explores the relationship between housing prices, rental costs, household income, demographic characteristics, and housing market activity.

The project aims to identify territorial differences and understand how housing costs have evolved over time, providing insights into the affordability challenges faced by residents across the region.

## Project Scope

The analysis covers several dimensions:

- **Housing Sales:** Purchase prices and market evolution.
- **Rental Market:** Rental prices and rental market activity.
- **Income:** Gross household income.
- **Population:** Population trends across municipalities.
- **Demographics:** Demographic characteristics.
- **Housing Affordability:** Indicators combining housing costs and income.
- **Market Activity:** Contracts and mortgage activity.
- **Geographical Context:** Distance-related indicators.

The main analysis covers the period from 2013 to 2023, with some source datasets containing additional years depending on availability.

## Repository Structure

```text
housing-affordability-catalonia/
│
├── data/
│   ├── raw/
│   │   └── Sales/
│   │
│   └── processed/
│       ├── analysis_universe.csv
│       ├── population_analysis.csv
│       ├── sales_analysis.csv
│       ├── rent_analysis.csv
│       ├── income_analysis.csv
│       ├── demographic_analysis.csv
│       ├── activity_analysis.csv
│       ├── distance_analysis.csv
│       ├── contracts_by_year.csv
│       ├── mortgages_by_year.csv
│       └── metricas_affordability_csv/
│           └── metricas_municipales_completo.csv
│
├── notebooks/
│   ├── 1-Data exploration.ipynb
│   └── 2 - EDA_Final_project.ipynb
│
├── sql/
│   ├── Housing_project_SQL.sql
│   └── SQL_SCHEMA.mwb
│
├── tableau/
│
└── documentation/
```

## Data Sources

The project uses public statistical and administrative datasets, including information from:

- IDESCAT — Statistical Institute of Catalonia.
- Generalitat de Catalunya.
- INCASÒL — Catalan Land Institute.

The raw data includes information on housing sales, rental prices, rental contracts, income, mortgages, and population.

Source files are stored separately from processed datasets to preserve the original data and maintain traceability.

## Technical Stack

| Tool | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| Jupyter Notebook | Exploratory analysis and data preparation |
| MySQL | Relational database and SQL analysis |
| MySQL Workbench | Database management and SQL execution |
| Tableau | Data visualization |

## Project Workflow

The project is organized into two main notebooks.

### 1. Data Exploration

`notebooks/1-Data exploration.ipynb`

This notebook contains the initial data exploration, preparation, cleaning, and export of processed datasets.

Main activities include:

- Loading original source files.
- Exploring data structures and formats.
- Cleaning and transforming datasets.
- Standardizing municipality identifiers.
- Preparing analytical datasets.
- Exporting processed CSV files.

### 2. Exploratory Data Analysis

`notebooks/2 - EDA_Final_project.ipynb`

This notebook uses the processed datasets to perform the exploratory analysis and calculate housing affordability indicators.

### 3. SQL Database

`sql/Housing_project_SQL.sql`

The SQL script defines the database structure and contains the data loading instructions for the processed CSV files.

The project uses MySQL tables to organize the analytical datasets and support further querying.

The MySQL Workbench schema is stored in `sql/SQL_SCHEMA.mwb`.

## Data Validation

The processed municipal datasets were checked for:

- Expected record counts.
- Municipality coverage.
- Unique municipality identifiers.
- Valid five-digit municipality codes.

The validation covered the following datasets:

| Dataset | Records | Municipalities |
|---|---:|---:|
| analysis_universe | 47 | 47 |
| population_analysis | 564 | 47 |
| sales_analysis | 564 | 47 |
| rent_analysis | 564 | 47 |
| income_analysis | 517 | 47 |
| demographic_analysis | 235 | 47 |
| activity_analysis | 235 | 47 |
| distance_analysis | 47 | 47 |

The aggregate datasets `contracts_by_year` and `mortgages_by_year` were reviewed separately because they do not contain municipality-level identifiers.

The consolidated affordability dataset contains 517 records and 14 columns.

## Reproducibility

The notebooks use relative project paths instead of machine-specific absolute paths.

The project root is determined from the notebook working directory, allowing the project to be executed from its repository structure without depending on the original local directory.

### Requirements

- Python 3
- Jupyter Notebook or Jupyter support in Visual Studio Code
- Pandas and the libraries imported by the notebooks
- MySQL Server
- MySQL Workbench (for database execution)

The notebooks include the project path configuration and directory validation.

### Running the notebooks

1. Clone or download the repository.
2. Ensure the raw source files are located in `data/raw/` and `data/raw/Sales/`.
3. Open the repository in Visual Studio Code or Jupyter.
4. Open the notebooks in the `notebooks/` directory.
5. Execute the notebooks in sequence, starting with `1-Data exploration.ipynb`.
6. Run `2 - EDA_Final_project.ipynb` after the processed datasets have been generated.

### SQL execution

1. Open `sql/Housing_project_SQL.sql` in MySQL Workbench.
2. Select the appropriate database.
3. Ensure that MySQL and the client connection allow `LOCAL INFILE` operations.
4. Verify that the CSV paths in the script point to the local repository's `data/processed/` directory.
5. Execute the required SQL statements.

**Note:** The SQL script uses local file paths that may need to be adjusted depending on the machine where the repository is executed.

## Current Project Status

The repository has undergone a technical adaptation to a professional GitHub structure.

Completed:

- Repository organization.
- Separation of raw and processed data.
- Notebook path adaptation.
- Successful execution of both notebooks from a clean kernel.
- SQL file path updates.
- Initial validation of processed datasets.
- Verification of a test CSV load through MySQL Workbench.
- Synchronization of project changes with the professional GitHub repository.

The existing Tableau work has been preserved without modifications.

Further analytical validation, documentation improvements, and visualization review may be performed in subsequent project development stages.

## Repository

GitHub: [jejocportfolio/housing-affordability-catalonia](https://github.com/jejocportfolio/housing-affordability-catalonia)

---

**JejoC — Data & Business Solutions**  
Business & Data Analytics
