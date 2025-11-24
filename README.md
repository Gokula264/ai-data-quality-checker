 AI Data Quality Checker

A complete automated data-quality inspection and cleaning pipeline built in Python.  
This project identifies common data issues (missing values, invalid emails, outliers, unknown categories, duplicates)  
and generates a structured report + a cleaned dataset.


 🚀 Features

 ✔ Data Profiling  
- Missing values (% and count)  
- Column data types  
- Unique values  
- Duplicate rows  
- Primary-key candidates  

 ✔ Data Quality Checks  
- Email validation  
- IQR-based outlier detection  
- Region validation against expected categories  
- Date parsing  
- Intelligent missing-value imputation  
- Safe correction with audit flags  

 ✔ Automated Report Generation  
- JSON report  
- HTML formatted report (rendered with Jinja2)

✔ Cleaning Function  
The project generates an offline, safe `clean_data()` function that:  
- Flags invalid values  
- Imputes numeric and categorical columns  
- Normalizes categories  
- Flags outliers  
- Optionally removes outliers  
- Produces an audit summary  



 📁 Files in This Repository

- **ai_data_quality_checker.py** – main script containing:
  - profiling functions  
  - quality-check functions  
  - HTML and JSON report builders  
  - safe `clean_data(df)` function  

- **sample_data.csv** – example dataset used in the demo  
- **data_quality_report.html** – auto-generated sample report  
- **requirements.txt** – dependencies list  



 
