# Data Science Intern - Data Zenix Solutions

This project is a part of my **Data Science Internship** at **Data Zenix Solutions**, Karachi.

## Internship Details

- **Company:** Data Zenix Solutions, Karachi 🇵🇰
- **Internship Period:** September 2025

# Pakistan Unemployment Analysis (2000-2023)

## Objective of the Task

This project conducts a comprehensive analysis of unemployment trends in Pakistan from 2000 to 2023, with particular emphasis on understanding the impact of COVID-19 and the relationships between unemployment and various economic indicators. The primary objectives include:

- **Analyzing unemployment rate trends** over a 24-year period to identify patterns and cycles
- **Quantifying the COVID-19 impact** on Pakistan's unemployment landscape
- **Investigating correlations** between unemployment and economic factors (GDP growth, inflation, poverty, etc.)
- **Identifying key economic periods** and their distinct unemployment characteristics
- **Providing data-driven policy recommendations** for unemployment reduction strategies

## Methodology / Approach

### Data Source
- **Dataset**: Pakistan Poverty Dataset (2000-2023) - [Kaggle](https://www.kaggle.com/datasets/ak0212/pakistan-poverty?select=Pakistan_Poverty_Dataset_2000_2023.csv)
- **Time Period**: 24 years of annual data
- **Key Variables**: Unemployment Rate, GDP Growth, Inflation Rate, Population, Poverty Headcount Ratio, Agriculture Growth Rate, Government Social Spending, External Debt, Climate Disasters

### Analytical Framework

#### 1. **Exploratory Data Analysis**
- Statistical summary and data quality assessment
- Missing value analysis and data validation
- Basic unemployment rate statistics (mean, median, range, volatility)

#### 2. **Time Series Analysis**
- Comprehensive trend visualization with trend line fitting
- Year-over-year change analysis
- Moving averages (3-year and 5-year) for smoothing
- Linear regression analysis for overall trend assessment

#### 3. **COVID-19 Impact Assessment**
- Pre-COVID average (2000-2019) vs COVID period average (2020-2023)
- Statistical significance testing using t-tests
- Year-by-year breakdown during the pandemic period
- Multi-indicator comparison (unemployment, GDP, inflation)

#### 4. **Correlation Analysis**
- Pearson correlation coefficients with significance testing
- Correlation heatmap visualization
- Identification of strongest economic relationships
- Scatter plot analysis with trend lines

#### 5. **Period-wise Economic Analysis**
- **Early 2000s (2000-2007)**: Economic stability period
- **Financial Crisis (2008-2012)**: Global recession impact
- **Recovery Period (2013-2019)**: Post-crisis stabilization
- **COVID-19 Era (2020-2023)**: Pandemic impact assessment

#### 6. **Volatility and Trend Analysis**
- Coefficient of variation calculation
- Trend significance testing
- Economic resilience assessment

#### 7. **Policy Analysis and Recommendations**
- Evidence-based policy recommendations
- Future outlook considerations
- Risk factor identification

### Tools and Libraries Used
- **Python** for data analysis and visualization
- **Pandas** for data manipulation
- **Matplotlib & Seaborn** for comprehensive visualizations
- **SciPy** for statistical testing and correlation analysis
- **NumPy** for numerical computations

## Key Results and Observations

### Statistical Summary
- **Average Unemployment Rate**: 5.80% over 24 years
- **Unemployment Range**: 5.2% - 6.5%
- **Peak Unemployment Years**: 2001, 2002, 2010, 2011, 2020, 2021

### Major Findings

#### 1. **Overall Trend Stability**
- Pakistan's unemployment rate has remained **relatively stable** with cyclical fluctuations
- No significant long-term increasing or decreasing trend observed
- Unemployment shows resilience to major economic shocks

#### 2. **COVID-19 Impact Assessment**
- **Modest Impact**: +0.18 percentage points increase during COVID period
- Pre-COVID average: 5.77% vs COVID period average: 5.95%
- **Not statistically significant** (p-value: 0.384)
- Pakistan showed better unemployment resilience compared to global standards

#### 3. **Economic Correlations**
- **Strongest Relationship**: GDP Growth Rate (r = -0.594, highly significant)
- **Agriculture Growth Rate**: Significant negative correlation (r = -0.561)
- **Inflation and Poverty**: Weak correlations, suggesting complex relationships
- **External Debt**: No significant relationship with unemployment

#### 4. **Period-wise Analysis**
- **Early 2000s**: Higher unemployment (avg 5.88%), economic development phase
- **Financial Crisis**: Most volatile period, unemployment peaked at 6.3%
- **Recovery Period**: Stabilization with declining trend (avg 5.70%)
- **COVID Era**: Moderate impact with quick recovery

#### 5. **Recent Trends (2019-2023)**
- **Declining unemployment** in recent years indicating economic improvement
- Strong recovery post-2021 despite pandemic challenges
- Unemployment rate returned to pre-pandemic levels by 2022-2023

### Policy Implications

#### Evidence-Based Recommendations:
1. **Economic Growth Focus**: Strong GDP-unemployment correlation suggests growth-oriented policies are effective
2. **Agricultural Investment**: Significant agriculture-unemployment relationship indicates potential for job creation
3. **Skills Development**: Comprehensive programs aligned with market needs
4. **Industrial Policy**: Promote labor-intensive industries
5. **Digital Economy**: Leverage technology for modern job creation
6. **Monitoring Systems**: Establish real-time unemployment tracking

#### Future Considerations:
- **Demographic Dividend**: Pakistan's young population presents opportunities and challenges
- **Climate Resilience**: Increasing climate disasters may affect employment stability
- **Technological Disruption**: Automation may reshape job markets
- **Global Integration**: International economic integration affects employment dynamics

### Statistical Confidence
- All major correlations tested for statistical significance
- Robust trend analysis using multiple methodologies
- Comprehensive period-wise validation of findings
- Conservative interpretation of COVID-19 impact based on statistical testing

## Conclusion

This analysis reveals that Pakistan has maintained **remarkable unemployment stability** over two decades, showing resilience during major economic crises including the 2008 financial crisis and COVID-19 pandemic. The **strong negative correlation with GDP growth** provides clear policy direction, while the **moderate COVID-19 impact** suggests effective economic management during the crisis.

The findings support a **growth-oriented policy approach** combined with targeted interventions in agriculture and skills development to further reduce unemployment and enhance economic resilience.