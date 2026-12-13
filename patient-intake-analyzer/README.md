* Patient Records / Intake Analyzer 

An interactive Python dashboard that checks patient intake data for quality problems and summarizes basic healthcare operations metrics.

What it does:

* Validates patient records and flags missing or inconsistent fields
* Classifies reported symptoms by category
* Calculates operational metrics, such as average patient age and triage processing time
* Presents the results in an interactive Streamlit dashboard
  
Why it matters:

Incomplete or inconsistent records cause errors in healthcare settings and make data harder to protect and audit. This project shows the kind of validation checks that keep patient data accurate and handled responsibly, and how raw intake data can become clear metrics for operations reporting.

DATA NOTE:
All data in this project is synthetic. No real patient information (PHI) is used or stored.

How to Run:

1. Clone this repo and open the patient-intake-analyzer folder
2. Install the dependencies: pip install -r requirements.txt
3. Start the app: streamlit run patient_intake_analyzer.py

Tools:
Python, pandas, Streamlit

What I Learned:

* How to build validation checks that catch missing and inconsistent data before it is used for reporting
* How to turn cleaned data into metrics and an interactive dashboard that non-technical users can read
Possible next steps
* Log which records failed validation and why
* Add more validation rules (formats, ranges, required fields)
