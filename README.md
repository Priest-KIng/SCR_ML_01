# House Price Prediction Using Linear Regression

This project implements a simple linear regression model to predict house prices based on three key features:

1. Square footage of the house (`GrLivArea`)
2. Number of bedrooms (`BedroomAbvGr`)
3. Number of bathrooms (calculated as `TotalBaths = FullBath + 0.5 * HalfBath`)

## Project Structure

- `HousePrediction.ipynb`: Jupyter notebook containing the analysis and model
- `train.csv`: Dataset containing house features and sale prices

## Implementation Details

The notebook implements the following workflow:

### 1. Data Loading and Exploration
- Loads housing data from 'train.csv'
- Displays first few rows to understand the dataset structure

### 2. Feature Engineering
- Creates a `TotalBaths` feature by combining full and half bathrooms
- Selects the key features for prediction (`GrLivArea`, `BedroomAbvGr`, `TotalBaths`)
- Sets the target variable as `SalePrice`

### 3. Model Training
- Splits data into training (80%) and testing (20%) sets
- Initializes and trains a Linear Regression model

### 4. Model Evaluation
- Prints the model's intercept and coefficients:
  - Intercept: 56,862.58
  - Coefficients: 
    - GrLivArea: 100.64 (each additional square foot adds ~$100 to price)
    - BedroomAbvGr: -26,645.53 (negative impact when controlling for space)
    - TotalBaths: 27,083.21 (each bathroom adds ~$27,000 to price)
- Evaluates model performance:
  ```markdown
    Intercept (b): 56862.57751607975
    Coefficients (w): [ 100.63689525 -26645.53251638  27083.20771296]
    Feature Names: ['GrLivArea', 'BedroomAbvGr', 'TotalBaths']
  ```
  - RMSE: $53,371.56 (average prediction error)
  - R² Score: 0.6286 (model explains ~63% of price variance)

### 5. Visualization
- Creates a scatter plot comparing actual vs. predicted house prices
- Includes a diagonal reference line to show perfect predictions
  
![Actual vs Predicted Prices](./images/scatter_plot.png)

## Key Findings

1. **Model Performance**: The R² score of 0.63 indicates that our three selected features explain about 63% of the variance in house prices, which is reasonable for a simple model.

2. **Feature Importance**:
   - Square footage has a positive impact on price
   - Adding bathrooms significantly increases property value
   - Interestingly, adding bedrooms (while keeping square footage constant) appears to decrease value, suggesting that quality of space matters more than number of divided rooms

3. **Prediction Error**: The RMSE of $53,371 gives us the average error in our predictions. This is substantial but expected given the limited features used.
