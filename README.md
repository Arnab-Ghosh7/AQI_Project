# Air Quality Index (AQI) Prediction

## Overview
This project focuses on predicting the Air Quality Index (AQI), specifically PM 2.5 levels, using meteorological data. It employs various machine learning regression techniques to analyze and predict air quality based on historical weather patterns. The workflow includes scraping weather data, combining it with AQI records, and training models to find the best predictor.

## Features
-   **Data Collection**: Automated scraping of meteorological data (Temperature, Pressure, Humidity, Wind, etc.) from HTML reports.
-   **Data Processing**: Cleaning and merging weather data with historical AQI CSV datasets.
-   **Data Visualization**: Plotting AQI trends over different years (2013-2018).
-   **Machine Learning Models**: Implementation of multiple regression algorithms to compare performance:
    -   Linear Regression
    -   Lasso Regression
    -   Decision Tree Regressor
    -   KNN Regressor
    -   Random Forest Regressor
    -   XGBoost Regressor
    -   Artificial Neural Network (ANN)

## Technologies Used
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-blue?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-%23EB4034.svg?style=for-the-badge)

## Dataset
The dataset consists of independent meteorological features and a dependent target variable (PM 2.5).

### Independent Features
-   **T**: Average Temperature (°C)
-   **TM**: Maximum temperature (°C)
-   **Tm**: Minimum temperature (°C)
-   **SLP**: Atmospheric pressure at sea level (hPa)
-   **H**: Average relative humidity (%)
-   **VV**: Average visibility (Km)
-   **V**: Average wind speed (Km/h)
-   **VM**: Maximum sustained wind speed (Km/h)

### Dependent Feature
-   **PM 2.5**: Particulate Matter 2.5 (Target Variable)

## Project Structure
```
AQI_Project/
├── Data/
│   ├── AQI/                # Historical AQI CSV files
│   ├── Html_Data/          # Scraped HTML weather reports
│   └── Real-Data/          # Processed and combined datasets
├── Extract_combine.py      # Script to scrape, clean, and combine data
├── Plot_AQI.py             # Helper module for plotting and data averaging
├── LinearRegression.ipynb  # Linear Regression model implementation
├── LassoRegression.ipynb   # Lasso Regression model implementation
├── DecisionTreeRegressor.ipynb # Decision Tree model implementation
├── RandomForestRegressor.ipynb # Random Forest model implementation
├── XgboostRegressor.ipynb  # XGBoost model implementation
├── ANN.ipynb               # Artificial Neural Network implementation
└── ...
```

## Setup and Installation
1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Arnab-Ghosh7/AQI_Project
    cd AQI_Project
    ```

2.  **Install dependencies**:
    Ensure you have Python installed. Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn beautifulsoup4 scikit-learn xgboost tensorflow
    ```

## Usage

### 1. Data Collection & Processing
To scrape fresh data or regenerate the combined dataset, run the `Extract_combine.py` script.
```bash
python Extract_combine.py
```
This will:
-   Read HTML files from `Data/Html_Data/`.
-   Combine them with AQI data from `Data/AQI/`.
-   Save the processed data to `Data/Real-Data/Real_Combine.csv`.

### 2. Visualization
You can use `Plot_AQI.py` to view trends or explore the `Plot_AQI.py` functions within the notebooks to see how AQI varies over the years.

### 3. Model Training
Open any of the Jupyter Notebooks (e.g., `LinearRegression.ipynb`) to view the model training process.
```bash
jupyter notebook LinearRegression.ipynb
```
Run the cells to:
-   Load the processed dataset (`Real_Combine.csv`).
-   Visualize data correlations and distributions.
-   Train the model.
-   Evaluate performance metrics.

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## License
This project is open-source and available under the [MIT License](LICENSE).

##👤 Author
Arnab Ghosh
