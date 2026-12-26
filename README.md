# 🌦️ Weather Data Analysis & Visualization Using Python

## 📌 Project Overview

This project focuses on analysing weather data using Python to understand
city-wise weather patterns, temperature variations, humidity levels,
rainfall and wind conditions.

The project uses Pandas, NumPy and Matplotlib for data exploration,
aggregation, statistical analysis and visualization.

## 🎯 Project Objectives

- Explore and understand weather datasets.
- Identify missing values and duplicate records.
- Find the maximum recorded temperature.
- Analyse city-wise maximum temperature.
- Calculate average humidity by city.
- Analyse total rainfall across cities.
- Compare weather conditions.
- Visualize weather statistics using different charts.

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Microsoft Excel

## 📊 Dataset Attributes

| Column | Description |
|--------|-------------|
| City | Name of the city |
| Temperature | Recorded temperature |
| Humidity | Humidity level |
| Rain | Recorded rainfall |
| Wind | Recorded wind value |
| Condition | Weather condition |

## 🔄 Project Workflow

1. Import Python libraries.
2. Load the weather dataset from Excel.
3. Explore dataset information and descriptive statistics.
4. Check missing values and duplicate records.
5. Perform city-wise data aggregation.
6. Analyse weather variables.
7. Create visualizations using Matplotlib.

## 📈 Data Analysis and Visualizations

### 1. Maximum Temperature Analysis
Identify the highest recorded temperature in the dataset.

### 2. City-wise Maximum Temperature and Average Humidity
Compare maximum temperature and average humidity across cities
using a grouped bar chart.

### 3. Weather Condition Analysis
Visualize the proportion of summed humidity across weather
conditions using a pie chart.

### 4. City-wise Total Rainfall
Compare total rainfall across cities using a line chart.

### 5. Temperature, Humidity and Wind Analysis
Use a box plot to examine the distribution of city-level minimum
temperature, average humidity and minimum wind values.

## 📂 Project Structure

```text
weather-data-analysis-python/
│
├── whproject.ipynb
├── forprj.xlsx
└── README.md
```

## 🚀 How to Run the Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Update the Excel dataset path.
5. Run all the notebook cells.

### Install Dependencies

```bash
pip install pandas numpy matplotlib openpyxl notebook
```

### Load the Dataset

```python
import pandas as pd

df = pd.read_excel("forprj.xlsx")
```

## 💡 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Quality Checking
- Data Aggregation
- Descriptive Statistics
- GroupBy Operations
- Data Visualization
- Python Programming
- Excel Data Import

## 🔮 Future Improvements

- Handle missing values and duplicate records.
- Add individual charts for different weather variables.
- Include correlation analysis.
- Build an interactive weather dashboard.
- Integrate real-time weather data using an API.

## 👨‍💻 Author

**Vicky Bhati**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

## ⭐ Support

If you found this project useful, consider giving it a star.
