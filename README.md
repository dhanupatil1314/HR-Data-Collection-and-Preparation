# Week 1 – HR Data Collection & Preparation

## Project overview
This project demonstrates how to collect, inspect, clean, standardize, and validate an HR employee dataset. A simulated dataset is used to practice common data-quality challenges before carrying out HR analytics.

**Important:** The dataset is simulated for educational use. It does not contain real employee personal information.

## Objectives
- Import and inspect HR employee data.
- Identify missing values, duplicate employee records, inconsistent formats, and invalid values.
- Standardize text fields and correct data types.
- Handle missing values using documented methods.
- Validate the cleaned dataset and summarize key HR attributes.
- Export a structured Excel workbook and document the methodology.

## Dataset
The supplied workbook contains 512 raw rows, including intentionally introduced duplicate records and data-quality issues. The cleaned dataset contains 500 unique employee records.

Fields include:
- Employee ID and employee name
- Age and gender
- Department and job role
- Joining date
- Annual salary (INR)
- Attendance percentage
- Performance rating
- Location and employment status

## Cleaning methodology
1. **Text standardization:** Trimmed extra spaces and standardized names and categorical labels.
2. **Data type correction:** Parsed joining dates and converted numeric fields to numeric types. Unparseable values were treated as missing.
3. **Range checks:** Age was validated against 18–65 years, attendance against 0–100%, performance rating against 1–5, and salary was required to be positive.
4. **Duplicate handling:** Duplicate `Employee_ID` records were removed, keeping the first occurrence.
5. **Missing values:** Numeric fields were filled with the median, categorical fields with the mode, and joining dates with the median valid date.
6. **Validation:** Checked for missing values, duplicate IDs, and values outside the defined ranges.

See the Excel workbook's `Cleaning_Log`, `Imputation_Details`, and `Validation_Summary` worksheets for the recorded process and results.

## Repository files
- `Week_1_HR_Data_Collection_and_Preparation.xlsx` – Raw and cleaned HR data, cleaning log, imputation details, validation and summary worksheets.
- `Week_1_HR_Data_Preparation_Report.docx` – Written report describing the objective, methodology, data-quality issues, validation, and conclusion.
- `HR_Data_Cleaning.ipynb` – Reproducible Python/Pandas cleaning workflow.
- `README.md` – Project overview and instructions.

## Requirements
- Python 3.9 or later
- pandas
- numpy
- openpyxl
- Jupyter Notebook

Install dependencies:

```bash
pip install pandas numpy openpyxl jupyter
```

## How to run
1. Download or clone this repository.
2. Keep `Week_1_HR_Data_Collection_and_Preparation.xlsx` in the same folder as `HR_Data_Cleaning.ipynb`.
3. Install the dependencies listed above.
4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `HR_Data_Cleaning.ipynb` and run the cells from top to bottom.
6. The notebook exports `HR_Cleaned_Output.xlsx` with the cleaned dataset and audit/summary worksheets.

## Notes
The Excel workbook included in this repository is the prepared assignment deliverable. The notebook reads its `Raw_HR_Data` worksheet and independently performs the documented cleaning workflow. Imputation values can vary if the raw input data is changed.

## Learning outcomes
This assignment provides practice in data quality assessment, missing-value treatment, duplicate removal, data type conversion, categorical standardization, validation, descriptive statistics, and reproducible data preparation.

---
**Project:** Week 1 – HR Data Collection & Preparation  
**Dataset type:** Simulated HR data  
**Tools:** Microsoft Excel, Python, Pandas, NumPy, Jupyter Notebook
