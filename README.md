# microplastics-data-analysis
python-based analysis and visualization of global microplastic contamination data

# Microplastic Concentrations in Drinking Water

## Project Overview

This project explores global microplastic contamination in drinking water through Python-based data analysis and visualization. The objective is to identify geographical differences in observed microplastic concentrations across countries.

Developed as part of ENGR 118: Engineering Modeling and Analysis at the University of California, Riverside.

## Methodology

- Imported and processed environmental data using Pandas.
- Filtered measurements to maintain consistent concentration units (particles/L).
- Handled missing values and non-numerical data.
- Calculated average microplastic concentrations by country.
- Generated a horizontal bar chart comparing the ten highest observed country averages.

## Tools and Libraries

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Repository Contents

- `microplastics_analysis.ipynb` - Data processing, analysis, and visualization.
- `MicroplasticsSampleData.csv` - Environmental dataset used for analysis.
- `requirements.txt` - Required Python libraries.

## Running the Analysis

Install the required dependencies:

    pip install -r requirements.txt

Open `microplastics_analysis.ipynb` in Jupyter Notebook and run all cells.

## Limitations

Differences in sampling methods, geographical coverage, and water sources may influence the calculated averages. The results represent observed measurements within the dataset rather than definitive national water quality rankings.
