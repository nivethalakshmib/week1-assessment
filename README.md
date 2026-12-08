# CSV Data Practice Project

This repository contains sample CSV datasets for practicing Python, pandas, data cleaning, file handling, filtering, aggregation, and basic data analysis.

## Files

### `departments.csv`
Department reference data.

| Column | Description |
|---|---|
| `department` | Department name |
| `manager` | Department manager |
| `floor` | Office floor number |

### `employees.csv`
Employee details used for data-cleaning and analysis exercises.

| Column | Description |
|---|---|
| `emp_id` | Employee ID |
| `name` | Employee name |
| `department` | Employee department |
| `city` | Work location |
| `salary` | Employee salary |
| `join_date` | Joining date in `YYYY-MM-DD` format |

**Practice issues included in the data:**
- Inconsistent capitalization and extra spaces in department names
- A missing salary value
- A duplicate employee record

### `students.csv`
Student marks for three subjects.

| Column | Description |
|---|---|
| `student_id` | Student ID |
| `name` | Student name |
| `maths` | Mathematics mark |
| `science` | Science mark |
| `english` | English mark |

## Suggested Exercises

1. Read each CSV file using Python's built-in `csv` module.
2. Load the datasets using pandas.
3. Remove duplicate employee records.
4. Clean department names by removing spaces and standardizing capitalization.
5. Find and handle missing salary values.
6. Calculate the average salary by department.
7. Join employee data with department data.
8. Calculate each student's total and average marks.
9. Find the highest-scoring student.
10. Export cleaned results to new CSV files.

## Example: Read a CSV with pandas

```python
import pandas as pd

employees = pd.read_csv("employees.csv")
print(employees.head())
```

## Example: Clean Department Names

```python
employees["department"] = employees["department"].str.strip().str.title()
```

## Example: Student Total and Average

```python
import pandas as pd

students = pd.read_csv("students.csv")
subjects = ["maths", "science", "english"]

students["total"] = students[subjects].sum(axis=1)
students["average"] = students[subjects].mean(axis=1)

print(students)
```

## Requirements

- Python 3.x
- pandas, if you want to complete the pandas exercises

Install pandas with:

```bash
pip install pandas
```

## Repository Structure

```text
.
├── README.md
├── departments.csv
├── employees.csv
└── students.csv
```

## Purpose

This project is intended for beginner-level practice with CSV files, Python data structures, pandas, data cleaning, and simple analysis.

## License

This sample project is available for learning and practice. You may add a license file if you plan to distribute or reuse it publicly.
