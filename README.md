# Linear Regression Project - Student Performance Analysis

## Project Overview
This project implements a linear regression model to predict student performance based on various study-related factors. The analysis explores the relationship between student study habits and their academic performance index.

## Student Information
- **Name:** Lưu Huy Hoàng
- **Student ID:** 23127047
- **Class:** 23CLC07

## Dataset Description
The project uses a dataset containing student performance data with the following features:
- **Hours Studied**: Number of hours spent studying
- **Previous Scores**: Previous academic scores
- **Extracurricular Activities**: Participation in extracurricular activities (0: No, 1: Yes)
- **Sleep Hours**: Number of hours of sleep
- **Sample Question Papers Practiced**: Number of sample papers practiced
- **Performance Index**: Target variable representing academic performance

## Key Features & Technologies Used

### Libraries & Tools
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Data visualization and plotting
- **Seaborn**: Statistical data visualization
- **Scikit-learn**: Machine learning implementation
  - LinearRegression: Model implementation
  - KFold: Cross-validation
  - StandardScaler: Feature scaling
  - mean_absolute_error: Model evaluation

### Data Analysis Techniques
- **Exploratory Data Analysis (EDA)**
- **Correlation Analysis**
- **Feature Engineering**

## Project Structure
```
├── 23127047.ipynb          # Main Jupyter notebook with analysis
├── 23127047.pdf            # Project report in PDF format
├── p03.train.csv           # Training dataset
├── p03.test.csv            # Testing dataset
├── EDA/                    # Exploratory Data Analysis visualizations
│   ├── box.png            # Box plots for categorical features
│   ├── corr.png           # Correlation heatmap
│   ├── heatmap.png        # 2D heatmap analysis
│   └── scatter.png        # Scatter plots for continuous features
└── README.md              # Project documentation
```

## Analysis Components

### 1. Exploratory Data Analysis (EDA)
- **Correlation Analysis**: Heatmap showing relationships between features and performance
- **Scatter Plots**: Visualization of continuous variables (Hours Studied, Previous Scores) vs Performance Index
- **Box Plots**: Analysis of categorical variables (Extracurricular Activities, Sleep Hours ranges, Sample Papers ranges)
- **2D Heatmap**: Combined analysis of Hours Studied and Previous Scores impact on performance

### 2. Machine Learning Implementation
- **Linear Regression Model**: Predicting student performance based on study factors
- **Cross-Validation**: K-Fold validation for robust model evaluation
- **Feature Scaling**: StandardScaler for normalized input features
- **Performance Metrics**: Mean Absolute Error for model assessment

### 3. Key Insights
The analysis reveals relationships between:
- Study hours and academic performance
- Previous academic scores and current performance
- Impact of extracurricular activities
- Sleep patterns and academic outcomes
- Practice with sample papers and performance improvement

## Skills Demonstrated
- **Data Science**: End-to-end data analysis workflow
- **Python Programming**: Proficient use of data science libraries
- **Statistical Analysis**: Correlation analysis and regression modeling
- **Data Visualization**: Creating meaningful plots and charts
- **Machine Learning**: Model implementation and evaluation
- **Documentation**: Clear project structure and reporting

## How to Run
1. Ensure you have the required libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open the Jupyter notebook: `23127047.ipynb`
3. Run all cells to reproduce the analysis
4. View generated visualizations in the EDA folder

## Results
The project successfully demonstrates the application of linear regression to predict student performance, providing insights into factors that influence academic success through comprehensive data analysis and visualization.