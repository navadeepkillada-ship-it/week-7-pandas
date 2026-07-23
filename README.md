# week-7-pandas
# 📊 Pandas Data Export Project

## Overview

This project demonstrates the basics of using the **Pandas** library in Python to create, display, and export data using **CSV** and **Excel** file formats.

It includes two datasets:

* **Student Marks** → Exported to a CSV file.
* **Gadgets Sales** → Exported to an Excel file.

This project is ideal for beginners learning data manipulation with Pandas.

---

## Features

* Create DataFrames using Python dictionaries.
* Display DataFrames in the console.
* Export data to a **CSV** file.
* Export data to an **Excel (.xlsx)** file.
* Use meaningful variable names and clean code structure.

---

## Technologies Used

* Python 3
* Pandas
* OpenPyXL (required for Excel export)

---

## Installation

Install the required libraries before running the project:

```bash
pip install pandas openpyxl
```

---

## Project Structure

```
project-folder/
│
├── main.py
├── output_marks.csv
├── output_gadgets.xlsx
└── README.md
```

---

## Dataset 1 – Student Marks

The first dataset contains student information.

| Column   | Description    |
| -------- | -------------- |
| name     | Student name   |
| age      | Student age    |
| marks    | Marks obtained |
| subjects | Subject name   |

Example Output

```
   name  age  marks subjects
0  nova   18     90     math
1  bhai   90     80  science
2  fury   27     70  english
```

The DataFrame is exported as:

```
output_marks.csv
```

---

## Dataset 2 – Gadgets Sales

The second dataset stores electronics sales information.

| Column                 | Description  |
| ---------------------- | ------------ |
| electronics            | Product name |
| sales                  | Sales amount |
| yearly profit and loss | Profit/Loss  |
| year                   | Year         |

Example Output

```
   electronics  sales  yearly profit and loss  year
0       laptop   1000                   10000  2022
1           tv   2000                   20000  2023
2 refrigerator   3000                   30000  2024
3           ac   4000                   40000  2025
```

The DataFrame is exported as:

```
output_gadgets.xlsx
```

---

## Learning Outcomes

Through this project, I learned how to:

* Import and use the Pandas library.
* Create DataFrames from Python dictionaries.
* Print DataFrames.
* Save data to CSV files.
* Save data to Excel files.
* Organize Python code using comments and meaningful variable names.

---

## Future Improvements

* Read data from existing CSV and Excel files.
* Filter and sort DataFrames.
* Perform statistical analysis.
* Visualize data using Matplotlib.
* Handle missing values.
* Create multiple Excel sheets.

---

## Author

**Navadeep Killada**

This project was created as part of my journey to learn **Python** and **Pandas** for data analysis.
