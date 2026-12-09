# Air Quality Prediction Using Machine Learning

**Author:** Salwa Hussain | Track A: Regression

Estimate PM2.5 concentrations from simultaneous weather and pollutant measurements using the Beijing Multi-Site Air Quality dataset.

## Dataset
420,768 hourly observations from 12 monitoring stations (March 2013–February 2017). After removing missing target labels, 412,029 observations remained.
Source: [UCI Machine Learning Repository](https://doi.org/10.24432/C5RK5G).

## Methodology
- Exploratory data analysis, missing values and outlier inspection.
- Time-based feature engineering and an 80/20 random train/test split.
- Median and most-frequent imputation, scaling and one-hot encoding in scikit-learn pipelines.
- Five-fold cross-validation of Dummy Regressor, Linear Regression and Random Forest.

## Results
| Model | CV MAE | CV RMSE | CV R² |
|---|---:|---:|---:|
| Dummy Regressor | 59.5208 | 80.8936 | ~0 |
| Linear Regression | 20.4492 | 31.2870 | 0.8504 |
| Random Forest | 11.6171 | 18.7499 | 0.9463 |

Random Forest was selected. Held-out test MAE: **11.4892 µg/m³**, RMSE: **18.5986 µg/m³**, R²: **0.9467**. Validation MAE improved by 80.48% relative to the baseline.

## Run
Install Python and Jupyter, then run:
```bash
pip install -r requirements.txt
jupyter notebook air_quality_prediction.ipynb
```
The notebook includes the original code and saved results. Internet access is needed to retrieve the dataset.

## Limitations
This experiment estimates simultaneous PM2.5 concentrations rather than forecasting future pollution. Random splitting of temporally related observations does not establish future forecasting performance; chronological validation is a future improvement.

## Publication status
Original notebook and its saved outputs are published. The [project report](Air_Quality_Complete_Report.docx) is also available. Demo audio is optional and not included. Results are from the submitted project, not an independent rerun.
