# Student Performance Analyzer 📊

A professional data analysis project focused on exploring and analyzing student academic performance data. This project identifies key factors influencing student success, such as study habits, geographic location, and gender-based trends.

## 🚀 Overview

The **Student Performance Analyzer** processes a dataset of student records to provide actionable insights into academic outcomes. It performs end-to-end data processing—from initial cleaning to advanced visualization—to answer critical questions about educational efficiency.

## ✨ Key Features

- **🔍 Comprehensive Data Cleaning**: Automatic handling of missing values (imputation) and removal of duplicate records.
- **🛠️ Feature Engineering**: Calculation of performance metrics including `Total Score`, `Average Score`, `Pass/Fail` status, and letter `Grades`.
- **📈 Exploratory Data Analysis (EDA)**:
    - Subject-specific average performance analysis.
    - Correlation study between study hours and academic results.
    - City-wise performance benchmarking.
    - Gender-based performance comparison.
- **📊 Visual Insights**: High-quality charts generated using Matplotlib and Seaborn, including grade distributions and correlation scatter plots.

## 🛠️ Tech Stack

- **Language**: Python 3.x
- **Libraries**:
    - **Pandas**: For data manipulation and analysis.
    - **NumPy**: For numerical computations.
    - **Matplotlib/Seaborn**: For statistical data visualization.
- **Environment**: Jupyter Notebook

## 📂 Project Structure

```text
Student Performance Analyzer/
├── charts/                     # Generated visualization plots
├── student_performance_analyzer.ipynb  # Main analysis notebook
├── students_dataset.csv        # Raw dataset
├── cleaned_student_data.csv    # Processed data output
└── README.md                   # Project documentation
```

## ⚙️ Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/laiba09Saleem/Student-Performance-Analyzer.git
   cd Student-Performance-Analyzer
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. **Run the analysis**:
   Launch Jupyter Notebook and open `student_performance_analyzer.ipynb`:
   ```bash
   jupyter notebook
   ```

## 📊 Key Findings

- **Top Performers**: Identification of the top 3 students based on average scores.
- **City Leaderboard**: Insights into which cities host the most high-achieving students.
- **Subject Mastery**: Identification of subjects with the highest average difficulty vs. ease of scoring.

---
*Created as part of the ML-Journey by [Laiba Saleem](https://github.com/laiba09Saleem).*
