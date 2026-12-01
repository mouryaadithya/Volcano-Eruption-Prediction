# 🌋 Forecasting Volcanic Eruptions and Impact Assessment Using Machine Learning

## 📌 About the Project

Volcanic eruptions can cause serious damage to human life, buildings, and the environment. Predicting when a volcano might erupt and understanding how strong the eruption could be is important for reducing these risks.

In this project, we use **Machine Learning regression techniques** to study volcanic activity and make predictions using sensor readings.

Since real-world volcanic eruption data is limited, this project uses a synthetic dataset generated using a mathematical model developed by researchers from NVIDIA and NTU Singapore.

Our main goal is to use historical sensor readings to:

- Predict the time remaining until a volcanic eruption.
- Predict future sensor readings, which can help estimate changes in volcanic activity and its intensity.

The project uses **XGBoost Regressor** to build prediction models.

## 🎯 Project Objectives

The main objectives of this project are:

1. Understand volcanic sensor readings and their patterns.
2. Prepare and process raw volcanic observation data.
3. Create useful features from time-series sensor readings.
4. Train machine learning regression models.
5. Predict the remaining time until an eruption.
6. Predict future sensor readings.
7. Evaluate model performance using suitable metrics.

## ⚙️ Technologies Used

The project is implemented using Python and Jupyter Notebook.

- **Python** – Main programming language.
- **Pandas** – Data handling and preprocessing.
- **NumPy** – Numerical operations.
- **Matplotlib & Seaborn** – Data visualization.
- **Plotly** – Interactive graphs and visualization.
- **Scikit-learn** – Feature scaling and model evaluation.
- **XGBoost** – Machine learning regression models.
- **Jupyter Notebook** – Project implementation.

## 📂 Project Structure

Organize your project files as follows:

```text
Volcanic-Eruption-Forecasting/
│
├── ABSTRACT.docx
├── HOW TO IMPLEMENT CODE.docx
├── final.ipynb
│
├── raw_train_data/
│   ├── Volcano1/
│   ├── Volcano2/
│   ├── Volcano3/
│   ├── Volcano4/
│   ├── Volcano5/
│   └── Volcano6/
│
├── raw_valid_data/
│   ├── Volcano7/
│   └── Volcano8/
│
├── raw_test_data/
│   └── Volcano10/
│
├── merged_data_train.csv
├── scaled_merged_data_train.csv
│
├── xgboost_model.json
├── lagged_xgboost_model.json
│
└── predictions_with_mae.csv
```

**Note:** The dataset and generated files may not be included in this repository. You need to arrange the original dataset in the folders mentioned above before running the notebook.

## 📊 Dataset Organization

Before running the notebook, divide the original `Volcano_Dataset` into three folders:

| Dataset | Volcano observations |
|---|---|
| Training | Volcano1 to Volcano6 |
| Validation | Volcano7 and Volcano8 |
| Testing | Volcano10 |

Keep the original observation files inside their respective volcano folders.

## 🔍 Project Workflow

The project follows these main steps:

### 1. Data Preprocessing

The raw `.txt` files are processed and separated into two types of information:

- Sensor readings (time-series data).
- Physics values.

The extracted information is then converted into CSV files for easier processing.

### 2. Data Visualization

Graphs are created to understand the relationship between sensor readings and time remaining until an eruption.

This helps us observe patterns and understand how sensor values change over time.

### 3. Feature Scaling

MinMaxScaler is used to scale sensor readings into a common range.

The scaler is fitted using training data and then applied to the validation and testing data.

### 4. Feature Engineering

Since sensor readings are time-series data, we create additional features to capture their patterns.

Some of the features include:

- Lag sensor values.
- Rolling mean.
- Rolling standard deviation.
- Rolling variance.
- Rolling median.
- Rolling minimum and maximum.
- Skewness.
- Kurtosis.
- Expanding quantiles.
- Expanding linear regression coefficient.

A rolling window size of 60 is used while generating these features.

These features help the model understand changes and trends in volcanic sensor readings.

### 5. Feature Analysis

Correlation heatmaps are generated to study relationships between different features.

Since feature correlations vary across different observations, the project considers the available features during model development.

### 6. Predicting Time Until Eruption

An XGBoost Regressor is trained to predict how much time is remaining before a volcanic eruption.

The model uses sensor-related features as input and `time_left` as the target variable.

### 7. Predicting Future Sensor Readings

A second XGBoost Regressor is developed to predict future sensor readings.

These predictions can help us understand changes in sensor activity and indirectly study volcanic intensity.

## 🤖 Model Details

Both prediction tasks use XGBoost with the following initial parameters:

| Parameter | Value |
|---|---|
| Objective | reg:squarederror |
| Maximum Depth | 6 |
| Learning Rate (eta) | 0.01 |
| Subsample | 0.8 |
| Column Sample by Tree | 0.8 |
| Boosting Rounds | 100 |

The trained models are saved in JSON format for later use.

- `xgboost_model.json` – Model for predicting time remaining until eruption.
- `lagged_xgboost_model.json` – Model for predicting sensor readings.

## 📈 Model Evaluation

The models are evaluated using regression performance metrics.

The project uses:

- **Mean Absolute Error (MAE):** Measures the average difference between actual and predicted values.
- **R-squared (R²):** Measures how well the model explains variations in the target values.

These metrics help us understand how accurately the models perform on unseen observations.

Prediction results are also saved as CSV files for further analysis.

## 🚀 How to Run the Project

Follow these steps to run the project on your system.

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### Step 2: Open the Project Folder

```bash
cd your-repository-name
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn xgboost kaleido jupyter
```

### Step 4: Prepare the Dataset

- Download or obtain the required Volcano Dataset.
- Create the `raw_train_data`, `raw_valid_data`, and `raw_test_data` folders.
- Place the corresponding volcano observation folders inside them as explained in the dataset organization section.

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `final.ipynb`.

### Step 6: Run the Notebook

Execute the notebook cells in the given order, starting from the first cell.

The notebook handles data preprocessing, visualization, feature engineering, model training, and evaluation.

**Important:** Make sure the dataset folders are correctly organized before executing the notebook.

## 📌 Results and Expected Output

After running the notebook, you will get:

- Processed CSV files containing sensor readings and physics values.
- Scaled sensor datasets.
- Time-series feature datasets.
- Visualization graphs.
- Trained XGBoost regression models.
- Predicted time remaining until eruption.
- Predicted future sensor readings.
- Model evaluation results using MAE and R².

The predictions can be compared with actual values to understand how well the models perform.

## 🔮 Future Improvements

There is still room to improve this project. Some possible future improvements include:

- Experimenting with other machine learning regression algorithms.
- Trying deep learning models such as LSTM for time-series forecasting.
- Improving feature engineering techniques.
- Tuning model parameters to achieve better predictions.
- Testing the models on more volcanic observations.
- Improving eruption magnitude estimation and impact assessment.

## ⚠️ Disclaimer

This project is developed for academic and research purposes using a synthetic volcanic sensor dataset.

The predictions are experimental and should not be treated as real-world volcanic eruption warnings or used for emergency decision-making.

## ❤️ Acknowledgement

We acknowledge the researchers from **NVIDIA and NTU Singapore** for developing the mathematical model used to generate the synthetic volcanic sensor data.

This project explores how machine learning can help us better understand volcanic activity and potentially support future research in eruption forecasting.

---

**If you find this project interesting, feel free to ⭐ star the repository!**
