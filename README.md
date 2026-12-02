# Cognevance — Student Performance Analysis

## Overview
This project analyzes student marks, attendance percentages, score distributions, and the relationship between attendance and academic performance across 19 students.

## Workflow
1. **Data Collection:** Prepared `students.xlsx` with student IDs, names, gender, class section, attendance percentage, and subject marks.
2. **Data Cleaning (Google Colab / Python / Pandas):** Removed non-data title/header rows and duplicate records, capped impossible attendance values above `100%` at `100%`, filled missing values with column averages, and added `average_marks`.
3. **Analysis & Visualization (Matplotlib / NumPy):** Computed summary statistics and created charts (`chart1.png`–`chart4.png`) covering student average marks, score distribution, attendance levels, and attendance vs. average marks (`r = 0.91`).
4. **Reporting:** Compiled key findings, insights, and recommendations into the project report (`Student_Performance_Analysis_project report.docx` and `student_performance_analysis_report_pdf.pdf`).

## Tools Used
- Microsoft Excel / Spreadsheets
- Google Colab (Python, Pandas, Matplotlib, NumPy)
- GitHub

## Deliverables
- Raw and cleaned datasets (`students.xlsx`, `students_clean.csv`)
- Google Colab notebook (`Student_performance_analysis.ipynb`)
- Visualization charts (`chart1.png`–`chart4.png`)
- Project report (`Student_Performance_Analysis_project report.docx`, `student_performance_analysis_report_pdf.pdf`)
- Root documentation (`README.md`)

## Key Outcomes
- Across 19 students, average marks are `74.99` (median `77.80`, range `50.00–90.40`) and average attendance is `80.84%` (median `85.00%`, range `55.00–100.00%`).
- Attendance percentage and average marks show a strong positive relationship (`r = 0.91`).
- Early check-ins for students with lower attendance and extra practice on the lowest-scoring subject (`subject_1`, average `72.37`) are recommended.
