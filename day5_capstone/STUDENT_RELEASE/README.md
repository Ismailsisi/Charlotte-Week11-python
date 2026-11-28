\# Week 11 Class 5 Capstone — Student Submission



\## Environment and exact commands



\*\*Environment\*\*

\- Operating system: Windows 11

\- Python: 3.11.9

\- pandas: 3.1.1

\- NumPy: 2.4.6

\- scikit-learn: 1.9.1

\- lasio: 0.34

\- pytest: 9.2.0



\*\*Install dependencies\*\* (from the repository root):



```bash

python -m pip install -r day5\_capstone/STUDENT\_RELEASE/starter/requirements.txt

```



\*\*Run the feature pipeline\*\* (from the repository root):



```bash

python day5\_capstone/STUDENT\_RELEASE/starter/feature\_pipeline.py

```



\*\*Run automated tests\*\* (from the repository root):



```bash

cd day5\_capstone/STUDENT\_RELEASE/starter

python -m pytest -v

```



\## Data provenance



This capstone uses two datasets.



\*\*General measurements dataset\*\*



The general measurements CSV is derived from the scikit-learn Wisconsin Diagnostic Breast Cancer dataset. The instructional version contains 180 records and four numerical measurement columns: mean radius, mean texture, mean perimeter and mean area.



The original diagnosis labels are not included. The `sample\_id`, `lab\_site` and `instrument` fields were created for this exercise. Some missing and implausible values were introduced for data-quality practice.



Site metadata is supplied separately in a synthetic JSON file.



Reference: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load\_breast\_cancer.html



See `data/DATASET\_CARD.md` for further source and usage information.



\*\*Industrial dataset\*\*



The LAS well-log file and SCADA CSV are fully synthetic instructional datasets. They represent well-log and sensor readings for `DEMO\_WELL\_11`. Controlled missing values and unmatched depths are included for quality-control exercises.



Neither dataset represents actual field operations or real operational measurements.



\## Data-quality decisions



\*\*General dataset\*\*



\- Required columns were checked before processing.

\- Numerical columns were converted to numeric types. Values that could not be converted were treated as missing.

\- Missing numerical values were handled using median imputation.

\- Missing categorical values were handled using most-frequent-value imputation.

\- Zero or negative `mean\_area` values were considered invalid and excluded from modelling.

\- The invalid record was retained in the quality report with an exclusion flag and reason.

\- Potential outliers were identified using the Interquartile Range (IQR) method.

\- Outlier candidates were flagged rather than automatically deleted because an unusual measurement is not necessarily an invalid measurement.

\- Missing values and unmatched metadata were recorded in the quality report.

\- Metadata was joined using `lab\_site` with a left join. Unmatched metadata records were retained and flagged.



\*\*Industrial dataset\*\*



\- Required SCADA columns and LAS depth and temperature curves were checked.

\- LAS null values were treated as missing.

\- SCADA pressure, temperature and flow values were checked for missing data.

\- SCADA readings without matching LAS depths were reported in the industrial quality report.

\- Unmatched depths were excluded from the matched industrial feature output but retained in the quality report.



\## General track



The general pipeline creates two engineered numerical features:



1\. `area\_per\_radius\_sq`: mean area divided by the square of mean radius.

2\. `texture\_perimeter\_ratio`: mean texture divided by mean perimeter.



Calculations are guarded against non-positive denominators. Invalid calculations are set to missing and handled during preprocessing.



The valid observations were divided into training and testing sets using an 80/20 split with `random\_state=42`.



Numerical preprocessing uses median imputation and standard scaling. Categorical preprocessing uses most-frequent-value imputation and one-hot encoding.



The preprocessing pipelines were fitted using training data only. The fitted transformations were then applied to the test data to prevent data leakage.



The general pipeline produces:



\- `general\_train\_features.csv`

\- `general\_test\_features.csv`

\- `general\_quality\_report.csv`

\- `general\_feature\_schema.json`



The generated dataset contains 143 training records and 36 testing records, giving 179 valid records after excluding one invalid observation.



The engineered features are for data analysis and learning purposes. They do not establish clinical validity or support medical diagnosis.



\## Industrial track



The industrial pipeline reads the synthetic LAS file using `lasio` and the SCADA CSV using pandas.



SCADA records are matched to LAS readings using `well\_id` and depth (`depth\_m` matched to `DEPT`). The join uses a left join and allows multiple SCADA readings to match one LAS depth.



The following calculations are performed:



\- Pressure conversion: psi to kPa.

\- Temperature conversion: degrees Fahrenheit to degrees Celsius.

\- Temperature difference: SCADA temperature in Celsius minus LAS temperature in Celsius.

\- Rolling pressure variance: three-record rolling window with a minimum of two observations. The variance is the sample variance and is expressed in kPa².

\- Cumulative sampled flow: cumulative sum of the sampled `flow\_bpd` readings, calculated in timestamp order.



The cumulative sampled flow is an indicator based on summed sensor readings. It is not a physical total volume of produced barrels. Calculating actual production volume would require time integration using the sampling intervals.



Rolling pressure variance and cumulative sampled flow are calculated on the timestamp-sorted SCADA records before the LAS depth join, preserving the SCADA time-series sequence.



The industrial pipeline produces:



\- `industrial\_features.csv`

\- `industrial\_quality\_report.csv`



The synthetic dataset contains 18 SCADA records. Seventeen depths match the LAS file, while one unmatched depth (1499 m) is reported in the quality report.



\## How to reproduce / test



1\. Install the dependencies listed in `starter/requirements.txt`.

2\. Run `starter/feature\_pipeline.py` to execute both data pipelines.

3\. Check the generated CSV and JSON files in the `outputs` directory.

4\. Run the automated tests using `python -m pytest -v` from the starter directory.



Six automated tests were executed successfully. They check output generation, train/test consistency, missing-value handling, invalid area exclusion, unmatched industrial depth reporting and engineered industrial features.



Latest test result: \*\*6 passed\*\*.



\## Limitations and next improvements



\- The datasets are instructional and synthetic or public-derived; they should not be treated as real clinical or operational data.

\- IQR flags identify potential outliers but do not establish that a measurement is erroneous.

\- Exact depth matching is suitable for this controlled synthetic example. Real well-log and SCADA data may require depth alignment, tolerance-based matching or interpolation.

\- The cumulative sampled flow indicator is not a physical production volume.

\- Further work could include additional data validation, more robust depth alignment, expanded automated tests and improved visualisation of the engineered features.



\## AI assistance disclosure



AI assistance was used to support implementation, debugging, code review and documentation. The implementation was tested against the supplied datasets, and the student is responsible for understanding and explaining the code, assumptions, calculations and results.



\## GitHub PR link



\[Insert the URL of the individual GitHub Pull Request after creating it.]



