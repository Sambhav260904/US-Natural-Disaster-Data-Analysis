# 🇺🇸 US Natural Disaster Data Analysis

## 📌 Project Overview

This project focuses on analyzing historical natural disaster declarations across the United States using **Python, NumPy, Pandas, and Matplotlib**.

The analysis explores disaster trends over time, identifies the most frequently declared disaster types, compares disaster declarations across states, and examines monthly and decade-wise patterns.

The goal is to transform raw disaster declaration data into meaningful statistical insights and visualizations.

## 🎯 Objectives

- Explore and understand historical US natural disaster declaration data.
- Clean and preprocess the dataset for accurate analysis.
- Perform statistical analysis using NumPy.
- Analyze disaster trends using Pandas.
- Identify the states and disaster types with the highest declaration counts.
- Study monthly, yearly, and decade-wise disaster patterns.
- Create meaningful visualizations using Matplotlib.
- Draw conclusions from historical disaster declaration trends.

## 🗂️ Dataset

**Dataset Name:** US Natural Disaster Declarations

**Source:** Kaggle

🔗 [US Natural Disaster Declarations Dataset](https://www.kaggle.com/datasets/headsortails/us-natural-disaster-declarations)

The dataset contains historical disaster declaration records across the United States, including information about:

- Disaster types
- State locations
- Declaration dates
- Incident beginning and ending dates
- Disaster-related administrative information

The primary dataset used in this project contains **68,485 rows and 27 columns** before cleaning.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| NumPy | Numerical and statistical computations |
| Pandas | Data cleaning, manipulation, and aggregation |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis and documentation |

## 🔍 Project Workflow

### 1. Data Exploration
- Load the original CSV dataset.
- Display the first and last 10 records.
- Examine dataset dimensions, column names, and data types.
- Identify missing values and duplicate records.
- Explore unique disaster types and state names.
- Generate descriptive statistics.

### 2. Data Cleaning and Preprocessing
- Remove duplicate records.
- Convert date columns into appropriate datetime formats.
- Extract declaration year and month.
- Extract incident year and month.
- Remove unnecessary columns where appropriate.
- Prepare the cleaned dataset for further analysis.
- Export the cleaned data to a CSV file.

### 3. NumPy Statistical Analysis
- Calculate annual mean, median, and standard deviation.
- Identify maximum and minimum annual declaration counts.
- Calculate disaster type percentage distributions.
- Find the top five states by disaster declarations.
- Compute quartiles.
- Apply Min-Max normalization.

### 4. Pandas Data Analysis
- Perform year-wise disaster declaration analysis.
- Analyze state-wise declaration counts.
- Identify the most frequent disaster types.
- Examine monthly disaster distributions.
- Compare disaster declarations across decades.
- Analyze disaster types across different states.

### 5. Data Visualization
The project includes six visualizations:

1. Year-wise disaster declaration trends using a line chart.
2. Top 10 disaster types using a horizontal bar chart.
3. Top 10 disaster-affected states using a horizontal bar chart.
4. Monthly disaster distribution using a bar chart.
5. Disaster type percentage distribution using a pie chart.
6. Decade-wise disaster declaration comparison using a bar chart.

## 📊 Key Findings

| Analysis | Result |
|---|---|
| State with highest declarations | Texas (TX) |
| Total declarations in Texas | 5,386 |
| Most frequent disaster type | Severe Storm |
| Severe Storm declarations | 19,267 |
| Month with highest disaster activity | September |
| September declarations | 11,721 |
| Decade with highest declarations | 2000s |
| Declarations during 2000s | 17,613 |

### Observed Patterns

- Severe Storm is the most frequently recorded disaster type in the dataset.
- Texas has the highest number of disaster declarations among the states.
- September records the highest monthly disaster declaration activity.
- Disaster declaration activity varies considerably across years and decades.

## 📁 Project Deliverables

- Jupyter Notebook containing the complete analysis.
- Cleaned dataset in CSV format.
- Six PNG visualization files.
- Short PDF report containing observations and conclusions.

## ▶️ How to Run the Project

### Prerequisites

Install Python and Jupyter Notebook on your system.

### Install Required Libraries

```bash
pip install numpy pandas matplotlib jupyter
```

### Steps

1. Clone the repository:

```bash
git clone https://github.com/Sambhav260904/US-Natural-Disaster-Data-Analysis.git
```

2. Navigate to the project directory:

```bash
cd US-Natural-Disaster-Data-Analysis
```

3. Download the dataset from Kaggle and place the CSV file in the project directory, or update the notebook's file path to match your dataset location.

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook and execute the cells sequentially.

## 📝 Conclusion

This project demonstrates how data analysis techniques can be used to investigate historical natural disaster declaration patterns across the United States.

By combining data preprocessing, numerical computations, statistical summaries, and visualizations, the analysis identifies major disaster categories, affected states, and temporal patterns.

The findings provide a useful overview of disaster declaration activity and demonstrate the practical application of Python-based data analysis tools.

**Note:** Disaster declaration counts represent administrative declarations in the dataset and should not be interpreted as a direct count of all physical disaster events.

## 👨‍💻 Author

**Sambhav Rawani Kumar**

B.Tech – Computer Science and Engineering

GitHub: [Sambhav260904](https://github.com/Sambhav260904)

---

⭐ If you find this project useful, feel free to explore the repository and its analysis.
