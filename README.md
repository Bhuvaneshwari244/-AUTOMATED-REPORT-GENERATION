# 📊 Automated Report Generation Using Python

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Library-Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/PDF-FPDF-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data-CSV-orange?style=for-the-badge" />
</p>
  
<p align="center">
  <img src="https://img.shields.io/badge/Technique-Data%20Processing-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Method-Descriptive%20Statistics-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/Concept-File%20Handling-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Concept-Exception%20Handling-yellow?style=flat-square" />
  <img src="https://img.shields.io/badge/Automation-PDF%20Generation-red?style=flat-square" />
</p>

**Key Skills:** Python Programming | CSV Processing | Data Analysis | Statistical Summarization | PDF Automation | File Handling | Error Handling

---

## 🏢 Internship Information

| Field | Details |
|---|---|
| **Company** | CODETECH IT SOLUTIONS |
| **Name** | BHUVANESHWARI REBBA |
| **Intern ID** | CT04WTP |
| **Domain** | PYTHON PROGRAMMING |
| **Duration** | 4 WEEKS |
| **Mentor** | NEELA SANTHOSH |

**Internship Task:** Task 2 – Automated Report Generation

---

## 📌 1. Project Overview

Automated Report Generation is a Python programming project designed to simplify the process of converting raw data into a structured and readable report.

The program:
1. Reads data from a CSV file.
2. Uses Pandas to analyze the dataset.
3. Calculates descriptive statistical summaries.
4. Generates a formatted PDF document using FPDF.
5. Saves the generated report as `report.pdf`.

## 🎯 2. Project Objective

The main objective is to develop a Python script that reads data from a file, analyzes it, and generates a formatted PDF report.

### Key Goals
- Automate basic data analysis.
- Read structured CSV data using Python.
- Generate descriptive statistics.
- Convert analytical results into a PDF document.
- Reduce manual effort in report preparation.

## 🛠️ 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Reading CSV data and performing statistical analysis |
| FPDF | Creating and formatting PDF reports |
| OS Module | Checking whether the input file exists |
| IDLE | Python development and execution |
| Command Prompt | Running the Python script |

## 🧠 4. Techniques and Methods Used

| Technique / Method | Explanation |
|---|---|
| CSV File Handling | Reading structured data from a CSV file |
| Data Processing | Loading and organizing data using Pandas |
| Descriptive Statistics | Summarizing numerical data using `describe()` |
| Statistical Summarization | Calculating count, mean, standard deviation, quartiles, minimum, and maximum |
| File Existence Checking | Verifying input file availability using `os.path.exists()` |
| Exception Handling | Managing errors using `try-except` |
| Modular Programming | Separating analysis and PDF generation into functions |
| PDF Automation | Creating and saving reports using FPDF |

## 📚 5. Concepts Explained

### 5.1 Python

Python is a high-level, interpreted programming language widely used for automation, data analysis, machine learning, and application development.

### 5.2 CSV File Handling

CSV stands for Comma-Separated Values. It stores tabular data in rows and columns.

```csv
Name,Age,Salary,Department
Alice,25,50000,HR
Bob,30,60000,IT
```

### 5.3 Pandas

Pandas is a Python library used for data manipulation and analysis.

**Reading a CSV file:**

```python
import pandas as pd

df = pd.read_csv("clean_data.csv")
```

**Generating descriptive statistics:**

```python
summary = df.describe()
```

The `describe()` method calculates:

| Statistic | Meaning |
|---|---|
| `count` | Number of non-missing values |
| `mean` | Average value |
| `std` | Standard deviation |
| `min` | Minimum value |
| `25%` | First quartile |
| `50%` | Median |
| `75%` | Third quartile |
| `max` | Maximum value |

### 5.4 FPDF

FPDF is a Python library used to create PDF documents programmatically.

```python
from fpdf import FPDF

pdf = FPDF()
pdf.add_page()

pdf.set_font("Arial", style="B", size=16)
pdf.cell(200, 10, "Automated Data Analysis Report",
         ln=True, align="C")

pdf.output("report.pdf")
```

### 5.5 Exception Handling

Exception handling helps manage runtime errors using `try-except` blocks.

```python
try:
    df = pd.read_csv("clean_data.csv")
except Exception as e:
    print("Error reading the file:", e)
```

### 5.6 OS Module

The OS module provides functions for interacting with the operating system.

```python
import os

if os.path.exists("clean_data.csv"):
    print("File exists")
else:
    print("File not found")
```

## ⚙️ 6. Project Workflow

```text
       CSV Input File
              |
              v
       Read CSV using Pandas
              |
              v
       Analyze Dataset
         df.describe()
              |
              v
       Generate Statistical Summary
              |
              v
       Create PDF using FPDF
              |
              v
       Format Report
              |
              v
       Save as report.pdf
```

| Step | Process | Description |
|---|---|---|
| 1 | Input | Load the `clean_data.csv` file |
| 2 | Data Reading | Read CSV using `pd.read_csv()` |
| 3 | Analysis | Calculate statistics using `df.describe()` |
| 4 | PDF Creation | Create a PDF using FPDF |
| 5 | Formatting | Add headings and statistical values |
| 6 | Output | Save the document as `report.pdf` |

## 💻 7. Implementation

**Main Python script:** `AUTOMATED_REPORT_GENERATOR.py`

### Required Libraries

```python
import pandas as pd
from fpdf import FPDF
import os
```

### Main Functions

**1. `analyze_data(file_path)`**
- Reads the input CSV file.
- Converts the file contents into a Pandas DataFrame.
- Generates descriptive statistics using `df.describe()`.
- Returns the statistical summary.
- Handles errors during file reading.

**2. `generate_pdf(summary, output_file)`**
- Creates a PDF document.
- Adds a report title.
- Displays statistical summaries.
- Saves the generated PDF file.
- Handles PDF generation errors.

**3. Main Execution Block**

```python
if __name__ == "__main__":
```

This block controls execution when the script is run directly.

## 📁 8. Repository Structure

```text
-AUTOMATED-REPORT-GENERATION/
│
├── AUTOMATED_REPORT_GENERATOR.py
├── data.csv
├── clean_data.csv
├── report.pdf
└── README.md
```

## 🚀 9. Installation and Execution

### Step 1: Install Python

```bash
python --version
```

### Step 2: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/-AUTOMATED-REPORT-GENERATION.git
```

### Step 3: Navigate to the Project Folder

```bash
cd -AUTOMATED-REPORT-GENERATION
```

### Step 4: Install Required Libraries

```bash
pip install pandas fpdf
```

### Step 5: Run the Python Script

```bash
python AUTOMATED_REPORT_GENERATOR.py
```

The script checks for `clean_data.csv`, analyzes the available data, and generates the PDF output.

**Important:** Keep `clean_data.csv` in the working directory from which the script is executed because the script uses a relative file path.

## 📄 10. Project Output

**Generated file:** `report.pdf`

The PDF report contains:
- Automated Data Analysis Report title.
- Statistical summaries for numerical columns.
- Count, mean, standard deviation, minimum, quartiles, and maximum values.
- Organized headings for individual columns.

## 🌟 11. Key Features

- Automated CSV data reading.
- Statistical analysis using Pandas.
- Descriptive statistics using `describe()`.
- PDF report generation using FPDF.
- Formatted headings and statistical information.
- Input-file existence verification.
- Basic error handling.
- Reusable Python functions.

## 💡 12. Practical Applications

| Domain | Example Application |
|---|---|
| Education | Student performance summaries |
| Business | Sales and revenue reports |
| Finance | Financial data summaries |
| Human Resources | Employee information reports |
| Data Analytics | Statistical summaries of datasets |
| Operations | Routine operational reports |

These are potential applications of the demonstrated workflow, not additional features implemented in this project.

## 📖 13. Learning Outcomes

Through this internship task, I gained practical experience in:

- Python programming and library usage.
- Reading and processing CSV files.
- Working with Pandas DataFrames.
- Performing descriptive statistical analysis.
- Creating PDF documents using FPDF.
- Organizing code into reusable functions.
- Handling file-related errors and exceptions.
- Automating repetitive reporting tasks.
- Executing Python scripts using IDLE and Command Prompt.

## 🔮 14. Future Enhancements

- Adding graphical charts and visualizations.
- Supporting Excel and JSON input files.
- Adding customized PDF templates.
- Including additional statistical analysis.
- Adding date, time, and report metadata.
- Supporting automated report scheduling.
- Providing a web interface for report generation.

## 🙏 15. Acknowledgement

I would like to thank **CODETECH IT SOLUTIONS** for providing this internship opportunity.

I sincerely thank my mentor, **NEELA SANTHOSH**, for the guidance and support throughout the internship.

This project helped me strengthen my Python programming skills and understand how automation can simplify data processing and reporting tasks.

---

## 👩‍💻 Author

**BHUVANESHWARI REBBA**

- **Company:** CODETECH IT SOLUTIONS
- **Intern ID:** CT04WTP
- **Domain:** PYTHON PROGRAMMING
- **Task:** Automated Report Generation

⭐ If you find this project useful, feel free to explore the repository!
