# Statistical Tests & Data Preprocessing Repository

A comprehensive collection of Jupyter Notebooks implementing statistical tests, data analysis, preprocessing techniques, and experimental design.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Statistical Tests](#statistical-tests)
- [Data Preprocessing](#data-preprocessing)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Notebooks Description](#notebooks-description)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This repository contains practical implementations of fundamental statistical tests, data preprocessing techniques, and analysis methods used in data science and research. Each notebook demonstrates theoretical concepts with practical applications and real-world examples.

**Key Features:**
- Clear explanations with code implementations
- Visualizations for better understanding
- Real-world datasets and examples
- Step-by-step walkthroughs of statistical tests and preprocessing
- Data cleaning and transformation techniques
- Feature engineering and encoding methods

---

## Project Structure

```
├── Hypothesis Testing
│   ├── Test-Z.ipynb
│   ├── Test-T.ipynb
│   ├── ANOVA.ipynb
│   ├── Test-Chi2.ipynb
│   ├── Test - CHI2.ipynb
│   ├── Test-Mann–Whitney U.ipynb
│   ├── Test-Shapiro.ipynb
│   └── Test - KS.ipynb (Kolmogorov-Smirnov)
│
├── A/B Testing
│   ├── Test - AB.ipynb
│   ├── Test - AB1.ipynb
│   └── Test-AB2.ipynb
│
├── Distributions & Divergence
│   ├── Distributions.ipynb
│   ├── Flights Distribution.ipynb
│   ├── KL Divergence.ipynb
│   ├── Test - Jenson Shanon.ipynb
│   └── PDF-CDF.txt
│
├── Data Preprocessing
│   ├── Data Preprocessing.ipynb
│   ├── Loan Preprocessing.ipynb
│   ├── Diabetes_Preprocessing.ipynb
│   └── Simple_imputer_LabelEncoder.ipynb
│
└── README.md
```

---

## Statistical Tests

### Hypothesis Testing

### 1. **Z-Test** (`Test-Z.ipynb`)
A statistical test used when the population standard deviation is known and sample size is large (n > 30).

**Use Cases:**
- Testing population means with large samples
- Proportion testing
- Quality control

**Key Formula:**
```
z = (X̄ - μ) / (σ / √n)
```

---

### 2. **T-Test** (`Test-T.ipynb`)
Used when data are normally distributed and represent a sample of the entire population. Ideal for small sample sizes (n < 30).

**Types:**
- **One-sample t-test**: Compare sample mean to population mean
- **Independent t-test**: Compare means of two independent groups
- **Paired t-test**: Compare means of two dependent groups

**When to Use:**
- Small sample sizes
- Population standard deviation unknown
- Data approximately normally distributed

---

### 3. **ANOVA** (`ANOVA.ipynb`)
Analysis of Variance - tests for differences among three or more group means.

**Key Concept:**
- Compares variance between groups to variance within groups
- F-statistic = Variance Between Groups / Variance Within Groups

**Assumptions:**
- Independent observations
- Normally distributed groups
- Equal variances across groups

**When to Use:**
- Testing three or more group means
- Comparing effects of multiple treatments

---

### 4. **Chi-Square Test** (`Test-Chi2.ipynb`)
Tests the association between categorical variables or goodness of fit.

**Types:**
- **Goodness of Fit**: Tests if observed distribution matches expected
- **Test of Independence**: Tests if two categorical variables are independent

**Formula:**
```
χ² = Σ[(O - E)² / E]
```
Where O = Observed frequency, E = Expected frequency

---

### 5. **Mann-Whitney U Test** (`Test-Mann–Whitney U.ipynb`)
A non-parametric test for comparing two independent samples when assumptions of t-test are violated.

**Advantages:**
- No assumption of normal distribution
- Works with ordinal data
- Robust to outliers

**When to Use:**
- Small sample sizes
- Non-normal distributions
- Ordinal or ranked data

---

### 6. **Shapiro-Wilk Test** (`Test-Shapiro.ipynb`)
Tests whether a data sample comes from a normally distributed population.

**Purpose:**
- Validates normality assumption before using parametric tests
- Checks if data transformation is needed

**Interpretation:**
- p-value > 0.05: Data is normally distributed
- p-value ≤ 0.05: Data is not normally distributed

---

### 7. **Kolmogorov-Smirnov Test** (`Test - KS.ipynb`)
Compares a sample distribution to a reference distribution or compares two sample distributions.

**Use Cases:**
- Goodness of fit testing
- Comparing two distributions
- Distribution validation

**Advantages:**
- Works with any continuous distribution
- Non-parametric approach
- Sensitive to differences in shape, center, and spread

---

### A/B Testing

### 8. **A/B Testing** (`Test - AB.ipynb`, `Test - AB1.ipynb`, `Test-AB2.ipynb`)
Experiments for comparing two variants (A and B) to determine which performs better.

**Applications:**
- Website conversion optimization
- Feature testing
- Marketing campaign effectiveness
- Product improvements

**Components:**
- Control group (Variant A)
- Treatment group (Variant B)
- Hypothesis testing to determine significance

**Key Metrics:**
- Sample means
- Statistical significance
- P-value
- Confidence intervals

---

## Data Preprocessing

Data preparation is a critical step before analysis. These notebooks demonstrate various preprocessing techniques essential for data cleaning, transformation, and feature engineering.

### 9. **Data Preprocessing** (`Data Preprocessing.ipynb`)
Comprehensive guide to data preprocessing techniques and best practices.

**Topics Covered:**
- Data loading and exploration
- Handling missing values
- Removing duplicates
- Data normalization and scaling
- Feature engineering
- Data type conversion

**Learning Outcomes:**
- Understand data quality issues
- Apply appropriate cleaning techniques
- Prepare data for analysis
- Handle edge cases

---

### 10. **Loan Preprocessing** (`Loan Preprocessing.ipynb`)
Real-world preprocessing of loan dataset with practical applications.

**Dataset Focus:**
- Loan application data
- Numerical and categorical features
- Missing value patterns
- Outlier detection

**Techniques:**
- EDA (Exploratory Data Analysis)
- Statistical imputation
- Feature scaling
- Categorical encoding
- Visualization of distributions

**Learning Outcomes:**
- Handle real financial datasets
- Identify and treat missing data
- Prepare data for machine learning
- Document preprocessing steps

---

### 11. **Diabetes Preprocessing** (`Diabetes_Preprocessing.ipynb`)
Preprocessing of medical/health dataset with domain-specific considerations.

**Dataset Focus:**
- Health metrics and medical measurements
- Numerical features with specific ranges
- Handling medical data
- Feature scaling for model compatibility

**Techniques:**
- Data validation
- Range checking
- Feature standardization
- Outlier treatment in medical data
- Statistical summaries

**Learning Outcomes:**
- Preprocess health/medical data
- Handle domain-specific constraints
- Prepare features for predictive models
- Maintain data integrity

---

### 12. **Simple Imputer and Label Encoder** (`Simple_imputer_LabelEncoder.ipynb`)
Focused demonstration of key preprocessing tools and their applications.

**Tools Covered:**
- **SimpleImputer**: Handle missing values
  - Mean imputation
  - Median imputation
  - Most frequent imputation
  - Constant imputation

- **LabelEncoder**: Convert categorical to numerical
  - Ordinal encoding
  - Binary encoding
  - Multi-class encoding

**Use Cases:**
- When to use each imputation strategy
- Encoding categorical variables
- Pipeline integration
- Data transformation for ML models

**Learning Outcomes:**
- Master SimpleImputer functionality
- Apply LabelEncoder correctly
- Choose appropriate encoding methods
- Automate preprocessing with pipelines

---

## Distributions & Divergence Analysis

### 13. **Probability Distributions** (`Distributions.ipynb`)
Comprehensive overview of probability distributions and their properties.

**Covered Distributions:**
- Normal (Gaussian) Distribution
- Binomial Distribution
- Poisson Distribution
- Uniform Distribution
- Exponential Distribution

**Key Concepts:**
- Probability Density Function (PDF)
- Cumulative Distribution Function (CDF)
- Mean and variance calculations
- Distribution parameters

---

### 14. **PDF and CDF** (`PDF-CDF.txt`)
Reference guide for Probability Density Functions and Cumulative Distribution Functions.

**Topics:**
- PDF fundamentals
- CDF properties
- Relationships between PDF and CDF
- Mathematical formulations
- Practical applications

---

### 15. **Flights Distribution Analysis** (`Flights Distribution.ipynb`)
Real-world analysis of flight data distributions.

**Analysis Includes:**
- Distribution fitting
- Pattern identification
- Outlier detection
- Visualization of flight data patterns

---

### 16. **KL Divergence** (`KL Divergence.ipynb`)
Kullback-Leibler Divergence measures how one probability distribution diverges from another.

**Formula:**
```
KL(P||Q) = Σ P(x) * log(P(x) / Q(x))
```

**Properties:**
- Non-symmetric: KL(P||Q) ≠ KL(Q||P)
- Always non-negative: KL(P||Q) ≥ 0
- Zero only when P = Q

**Applications:**
- Information theory
- Machine learning model comparison
- Distribution similarity measurement

---

### 17. **Jensen-Shannon Divergence** (`Test - Jenson Shanon.ipynb`)
Symmetric divergence measure based on KL divergence.

**Formula:**
```
JS(P||Q) = 0.5 * KL(P||M) + 0.5 * KL(Q||M)
where M = 0.5 * (P + Q)
```

**Advantages over KL Divergence:**
- Symmetric: JS(P||Q) = JS(Q||P)
- Always bounded between 0 and 1
- Smoother behavior
- Better for clustering and comparison

**Applications:**
- Distribution comparison
- Clustering analysis
- Similarity metrics for probability distributions

---

## Requirements

```
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
jupyter
```

---

## Installation

### Option 1: Using pip
```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

### Option 2: Using conda
```bash
conda install -c conda-forge numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

### Option 3: Using requirements file
```bash
pip install -r requirements.txt
```

---

## Usage

### Running Notebooks Locally

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter**
   ```bash
   jupyter notebook
   ```

4. **Open desired notebook**
   - Click on any `.ipynb` file to open it in the browser
   - Run cells sequentially using Shift+Enter

### Running in Google Colab

1. Upload notebooks to Google Drive or GitHub
2. Open in Google Colab
3. Install dependencies if needed:
   ```python
   !pip install numpy pandas matplotlib seaborn scipy
   ```
4. Run cells sequentially

---

## Notebooks Description

### Test-Z.ipynb
**Topics Covered:**
- Z-test fundamentals
- Population vs sample parameters
- Hypothesis testing workflow
- Real-world examples

**Learning Outcomes:**
- Understand when to use Z-tests
- Calculate z-scores
- Interpret p-values and confidence intervals

---

### Test-T.ipynb
**Topics Covered:**
- T-test theory and assumptions
- One-sample, two-sample, and paired t-tests
- Degrees of freedom
- Effect sizes

**Learning Outcomes:**
- Choose appropriate t-test type
- Validate t-test assumptions
- Interpret results and confidence intervals

---

### ANOVA.ipynb
**Topics Covered:**
- ANOVA principles
- F-statistics
- Post-hoc tests (if included)
- Multiple comparisons

**Learning Outcomes:**
- Understand variance decomposition
- Perform ANOVA analysis
- Interpret interaction effects (if applicable)

---

### Test-Chi2.ipynb
**Topics Covered:**
- Chi-square test mechanics
- Contingency tables
- Goodness of fit
- Test of independence

**Learning Outcomes:**
- Analyze categorical data
- Determine variable associations
- Calculate expected frequencies

---

### Test-Mann–Whitney U.ipynb
**Topics Covered:**
- Non-parametric statistics
- Rank-based testing
- Comparison with t-tests
- When assumptions fail

**Learning Outcomes:**
- Apply rank transformation
- Conduct Mann-Whitney U test
- Understand advantage over parametric tests

---

### Test-Shapiro.ipynb
**Topics Covered:**
- Normality testing
- Q-Q plots
- Distribution visualization
- Data transformation techniques

**Learning Outcomes:**
- Test for normality
- Visualize distributions
- Decide on data transformations
- Choose appropriate statistical tests

---

### Test - KS.ipynb
**Topics Covered:**
- Kolmogorov-Smirnov test theory
- Comparing distributions
- Goodness of fit assessment
- Empirical vs theoretical distributions

**Learning Outcomes:**
- Perform KS test
- Compare sample to reference distribution
- Compare two independent samples
- Interpret KS statistic and p-values

---

### Distributions.ipynb
**Topics Covered:**
- Probability distribution families
- PDF and CDF calculations
- Distribution parameters
- Statistical properties

**Learning Outcomes:**
- Understand major distributions
- Calculate probabilities
- Generate samples from distributions
- Visualize distribution characteristics

---

### Flights Distribution.ipynb
**Topics Covered:**
- Real-world dataset analysis
- Distribution fitting
- Practical pattern recognition
- Data-driven insights

**Learning Outcomes:**
- Apply distributions to real data
- Identify distribution patterns
- Extract meaningful statistics
- Visualize real-world distributions

---

### KL Divergence.ipynb
**Topics Covered:**
- KL divergence theory
- Divergence calculations
- Information theory basics
- Distribution comparison

**Learning Outcomes:**
- Calculate KL divergence
- Understand asymmetry
- Measure distribution differences
- Apply to practical problems

---

### Test - Jenson Shanon.ipynb
**Topics Covered:**
- Jensen-Shannon divergence
- Symmetric divergence measures
- Comparison with KL divergence
- Applications in data science

**Learning Outcomes:**
- Calculate Jensen-Shannon distance
- Compare distributions symmetrically
- Use in clustering and similarity
- Understand advantages over KL divergence

---

### Test - AB.ipynb
**Topics Covered:**
- A/B test design
- Randomization
- Sample size determination
- Statistical power

**Learning Outcomes:**
- Design controlled experiments
- Calculate sample differences
- Assess statistical significance

---

### Test - AB1.ipynb
**Topics Covered:**
- Advanced A/B testing
- Real dataset analysis
- Multiple metrics evaluation
- Practical considerations

**Learning Outcomes:**
- Analyze real-world A/B test data
- Handle multiple comparisons
- Draw business conclusions

---

### Test-AB2.ipynb
**Topics Covered:**
- Complex A/B test scenarios
- Effect size calculation
- Confidence intervals
- Decision rules

**Learning Outcomes:**
- Evaluate practical significance
- Calculate margins of error
- Make data-driven decisions

---

### Data Preprocessing.ipynb
**Topics Covered:**
- Data loading and exploration
- Handling missing values
- Removing duplicates
- Data normalization and scaling
- Feature engineering
- Data type conversion

**Learning Outcomes:**
- Understand data quality issues
- Apply appropriate cleaning techniques
- Prepare data for analysis
- Handle edge cases

---

### Loan Preprocessing.ipynb
**Topics Covered:**
- Real financial dataset analysis
- EDA (Exploratory Data Analysis)
- Statistical imputation techniques
- Feature scaling and normalization
- Categorical variable encoding
- Distribution visualization

**Learning Outcomes:**
- Handle real-world financial data
- Identify and treat missing values
- Prepare features for machine learning models
- Document preprocessing workflows

---

### Diabetes_Preprocessing.ipynb
**Topics Covered:**
- Medical/health dataset handling
- Data validation and range checking
- Feature standardization
- Outlier treatment in medical context
- Statistical summaries and profiling

**Learning Outcomes:**
- Preprocess health and medical datasets
- Handle domain-specific constraints
- Prepare features for predictive modeling
- Maintain data integrity in sensitive domains

---

### Simple_imputer_LabelEncoder.ipynb
**Topics Covered:**
- SimpleImputer strategies (mean, median, most frequent, constant)
- LabelEncoder for categorical variables
- Ordinal and binary encoding
- Pipeline integration
- When to use each strategy

**Learning Outcomes:**
- Master SimpleImputer functionality
- Apply LabelEncoder correctly
- Choose appropriate encoding methods
- Automate preprocessing with scikit-learn pipelines

---

### Test - CHI2.ipynb
**Topics Covered:**
- Alternative Chi-square implementation
- Categorical data analysis
- Contingency table variations
- Advanced chi-square applications

**Learning Outcomes:**
- Deeper understanding of chi-square mechanics
- Handle different data formats
- Compare implementation approaches

---

## Information Theory Concepts

### Divergence Measures
Divergence measures quantify how different two probability distributions are:

- **KL Divergence (Kullback-Leibler)**
  - Asymmetric measure
  - Information loss from approximating P with Q
  - Range: [0, ∞)

- **Jensen-Shannon Divergence**
  - Symmetric version of KL
  - Average information loss both directions
  - Range: [0, 1]
  - Better for metric spaces

- **Bhattacharyya Distance**
  - Measures similarity of distributions
  - Based on overlap
  - Range: [0, ∞)

### Use Cases
- Model comparison and selection
- Clustering and classification
- Distribution fitting validation
- Information retrieval and similarity

---

## Key Concepts

### Hypothesis Testing Workflow

1. **Formulate Hypotheses**
   - Null hypothesis (H₀): No effect exists
   - Alternative hypothesis (H₁): Effect exists

2. **Choose Significance Level**
   - Typically α = 0.05

3. **Select Appropriate Test**
   - Based on data type and assumptions

4. **Calculate Test Statistic**
   - Varies by test type

5. **Determine P-value**
   - Probability of observing result if H₀ is true

6. **Make Decision**
   - If p-value < α: Reject H₀
   - If p-value ≥ α: Fail to reject H₀

---

## Understanding Distributions in This Repository

### Discrete Distributions
- **Binomial**: Number of successes in n trials
- **Poisson**: Events occurring at constant rate

### Continuous Distributions
- **Normal (Gaussian)**: Bell-shaped, ubiquitous in nature
- **Uniform**: Constant probability over interval
- **Exponential**: Time between events

### Distribution Parameters
- **Mean (μ)**: Central tendency
- **Variance (σ²)**: Spread or dispersion
- **Standard Deviation (σ)**: Square root of variance
- **Skewness**: Asymmetry of distribution
- **Kurtosis**: Tail behavior

---

## Common Assumptions

### For Parametric Tests (Z, T, ANOVA):
- ✓ Data approximately normally distributed
- ✓ Independent observations
- ✓ Equal variances (for some tests)

### For Non-Parametric Tests:
- ✓ Fewer assumptions
- ✓ Work with ranks or categories
- ✓ More robust to outliers

---

## Visualization Techniques

Each notebook includes visualizations:
- **Histograms**: Distribution visualization
- **Box Plots**: Compare groups and identify outliers
- **Q-Q Plots**: Check normality assumptions
- **Scatter Plots**: Relationship between variables
- **Bar Charts**: Categorical comparisons

---

## Tips for Using These Notebooks

1. **Run sequentially**: Execute cells from top to bottom
2. **Modify examples**: Change parameters to explore behavior
3. **Check assumptions**: Always validate test assumptions before interpreting results
4. **Understand context**: Consider practical significance alongside statistical significance
5. **Document findings**: Add notes about what you learn

---

## Common Pitfalls to Avoid

- ❌ Ignoring test assumptions
- ❌ Using wrong test for data type
- ❌ P-hacking or multiple comparisons without correction
- ❌ Confusing correlation with causation
- ❌ Over-interpreting results with small sample sizes
- ❌ Ignoring practical significance

---

## Resources for Further Learning

### Books:
- "Statistical Rethinking" by Richard McElreath
- "The Book of Why" by Judea Pearl
- "Introduction to Statistical Learning" by James, Witten, Hastie, Tibshirani

### Online Courses:
- Khan Academy - Statistics and Probability
- Coursera - Statistics with R
- edX - Statistics Fundamentals

### Documentation:
- [SciPy Statistics](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit changes (`git commit -am 'Add improvement'`)
5. Push to branch (`git push origin feature/improvement`)
6. Create Pull Request

---

## License

This project is licensed under the MIT License - see LICENSE file for details.

---

## Author

Statistical Tests Repository

---

## Acknowledgments

- SciPy and NumPy communities
- Statistical methodology references
- Data science best practices

---

## Troubleshooting

### Common Issues:

**Issue**: Module not found error
```bash
Solution: pip install <module-name>
```

**Issue**: Google Colab drive mount fails
```bash
Solution: Rerun drive.mount() cell with valid authentication
```

**Issue**: Data file not found
```bash
Solution: Verify file path and ensure CSV is in correct location
```

**Issue**: KL/JS divergence calculation error
```bash
Solution: Ensure probability distributions sum to 1 and contain no zero values
```

---

## Contact & Support

For questions or issues:
- Open an issue on GitHub
- Review related notebooks for similar problems
- Check documentation links provided

---

**Last Updated**: 2024
**Version**: 2.1
**Notebooks**: 20 (Hypothesis Tests, A/B Tests, Data Preprocessing, Distributions & Divergence Analysis)
