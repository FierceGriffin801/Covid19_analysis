# COVID-19 Data Analysis and Visualization

This project analyzes global COVID-19 trends using data from the Johns Hopkins University CSSE COVID-19 dataset. The analysis is implemented in a Jupyter notebook that provides interactive visualizations and insights into the pandemic's progression worldwide.

## Project Overview

The analysis is contained in `covid19_analysis.ipynb` and covers various aspects of the COVID-19 pandemic:

1. **Data Loading and Preprocessing**
   - Sources data from Johns Hopkins CSSE GitHub repository
   - Handles data cleaning and formatting
   - Processes time series data for analysis

2. **Time Series Analysis**
   - Global trends over time
   - Daily new cases analysis
   - 7-day rolling averages
   - Cumulative case progression

3. **Country-wise Analysis**
   - Top 20 countries by confirmed cases
   - Death rates comparison
   - Regional statistics
   - Country-specific trends

4. **Geographic Visualization**
   - Global distribution of cases
   - Regional patterns
   - Interactive world map

5. **Growth Rate Analysis**
   - Weekly growth rate calculations
   - Comparative analysis of top countries
   - Trend identification

## Requirements

The following Python packages are required:
```
pandas
numpy
matplotlib
seaborn
plotly
```

To install the required packages:
```bash
pip install pandas numpy matplotlib seaborn plotly
```

## How to Use

1. Open the Jupyter notebook `covid19_analysis.ipynb` in VS Code
2. Make sure you have the required packages installed
3. Run the cells in sequence from top to bottom
4. Each section contains:
   - Explanatory markdown cells
   - Code cells for analysis
   - Visualization outputs
   - Statistical summaries

## Data Source

The analysis uses real-time data from the Johns Hopkins University CSSE COVID-19 dataset:
- [JHU CSSE COVID-19 Data Repository](https://github.com/CSSEGISandData/COVID-19)

## Visualizations

The notebook generates several types of visualizations:
- Interactive time series plots
- Bar charts of country-wise statistics
- World maps showing case distribution
- Growth rate comparisons
- Daily case trends

## Analysis Features

- Real-time data updates
- Interactive plots
- Comprehensive statistics
- Multiple analysis perspectives:
  - Global trends
  - Country comparisons
  - Regional patterns
  - Growth rate analysis

## Notes

- The data is automatically fetched from the JHU repository
- Visualizations are interactive when viewed in the notebook
- Analysis includes data up to the most recent available date
- Some visualizations use logarithmic scales for better trend visualization
