# Boston Housing Price Prediction 🏠

A comprehensive machine learning project that predicts house prices in Boston using multivariable linear regression. This project demonstrates the complete data science workflow from exploration to model deployment.

## 📊 Project Overview

This project builds a predictive model for Boston housing prices using the famous Boston Housing Dataset from the 1970s. The model can estimate property values based on 13 key characteristics including location, size, neighborhood quality, and environmental factors.

## 🎯 Key Features

- **Complete Data Analysis Pipeline**: From raw data to predictions
- **Advanced Model Optimization**: Log transformation for improved accuracy
- **Interactive Visualizations**: Comprehensive charts and plots
- **Real-world Application**: Practical property valuation tool
- **Model Validation**: Rigorous testing on unseen data

## 📈 Model Performance

- **Final Accuracy**: ~80% R² score on test data
- **Model Type**: Multivariable Linear Regression with log-transformed target
- **Validation Method**: 80/20 train-test split with consistent random state

## 🗂️ Dataset Information

**Source**: Boston Housing Dataset (UCI ML Repository)
- **Properties**: 506 residential properties
- **Features**: 13 predictive variables
- **Target**: Median home value (in $1000s)

### Key Features:
- `RM`: Average number of rooms per dwelling
- `LSTAT`: % lower status of the population
- `NOX`: Nitric oxides concentration (pollution)
- `DIS`: Distance to employment centers
- `CHAS`: Charles River proximity (0/1)
- `PTRATIO`: Pupil-teacher ratio
- `CRIM`: Per capita crime rate
- And 6 additional features...

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy scikit-learn seaborn matplotlib plotly scipy jupyter
```

### Running the Project

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Py-Day81
   ```

2. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```
   Or if Jupyter isn't in PATH:
   ```bash
   python -m jupyter notebook
   ```

3. **Open the notebook**:
   - Navigate to `Multivariable_Regression_and_Valuation_Model.ipynb`
   - Run cells sequentially from top to bottom

4. **Alternative - Using Python directly**:
   ```bash
   python -m jupyter lab
   ```

### 📱 Running in Different Environments

**Google Colab**: 
- Upload the `.ipynb` file and `boston.csv` to Colab
- Uncomment the plotly upgrade line in the first cell

**Local Jupyter**:
- Ensure all dependencies are installed
- Run cells in order

**VS Code**:
- Install Python and Jupyter extensions
- Open the `.ipynb` file directly

## 📋 Project Structure

```
Py-Day81/
├── Multivariable_Regression_and_Valuation_Model.ipynb  # Main notebook
├── boston.csv                                          # Dataset
├── README.md                                           # This file
└── .gitignore                                         # Git ignore rules
```

## 🔍 What You'll Learn

1. **Data Exploration & Cleaning**
   - Missing value analysis
   - Duplicate detection
   - Descriptive statistics

2. **Exploratory Data Analysis**
   - Distribution analysis
   - Correlation exploration
   - Feature relationship visualization

3. **Machine Learning Pipeline**
   - Train-test splitting
   - Model training and evaluation
   - Performance metrics (R²)

4. **Model Optimization**
   - Data transformation techniques
   - Log transformation benefits
   - Residual analysis

5. **Practical Application**
   - Property valuation
   - Coefficient interpretation
   - Real-world predictions

## 📊 Key Insights Discovered

- **Room Count**: Strong positive predictor (+$3.8k per room)
- **Poverty Level**: Strong negative predictor (higher LSTAT = lower prices)
- **Pollution**: Negative impact on property values
- **School Quality**: Better schools (lower PTRATIO) = higher prices
- **River Proximity**: Premium for waterfront properties

## 🛠️ Technical Implementation

- **Language**: Python 3.7+
- **Libraries**: pandas, numpy, scikit-learn, seaborn, matplotlib, plotly, scipy
- **Model**: LinearRegression from sklearn
- **Validation**: Cross-validation with train-test split
- **Optimization**: Natural log transformation for improved normality

## 📈 Results Summary

The final model achieves:
- **Training R²**: 0.804
- **Test R²**: 0.799
- **Mean Residual**: ~0 (well-centered)
- **Residual Skewness**: Significantly reduced through log transformation

## 🎯 Use Cases

This model can be used for:
- **Real Estate Valuation**: Estimate property worth
- **Investment Analysis**: Identify undervalued properties
- **Market Research**: Understand price drivers
- **Urban Planning**: Assess neighborhood factors
- **Academic Research**: Study housing economics

## 🤝 Contributing

Feel free to fork this project and submit pull requests for:
- Additional feature engineering
- Alternative modeling approaches
- Enhanced visualizations
- Performance improvements

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Dataset: Harrison, D. and Rubinfeld, D.L. (UCI ML Repository)
- Inspiration: Real estate market analysis and predictive modeling
- Tools: Python data science ecosystem

---

**Ready to predict house prices? Open the notebook and start exploring!** 🚀