# Python-Data-Analysis-Using-NumPy-and-Pandas
Data analysis and manipulation using Python, NumPy, and Pandas, covering numerical computations, array operations, data exploration, and data manipulation.

# Overview

This repository demonstrates data analysis and manipulation using Python, NumPy, and Pandas. It covers numerical computations, array operations, data exploration, and data manipulation techniques.

# Technologies Used

- Python

- NumPy

- Pandas

- Jupyter Notebook

# Topics Covered

# I. NumPy
- 1D and 2D arrays
- Array properties and operations
- Temperature conversion
- Maximum, minimum, and mean
- Array slicing and indexing

# Code
import numpy as np

# 1. Create a 1D NumPy Array
temperatures_w1 = np.array([22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9])

print("Week 1 Temperatures:")
print(temperatures_w1)


# 2. Inspection and Properties
print("\nShape:", temperatures_w1.shape)
print("Data Type:", temperatures_w1.dtype)
print("Number of Elements:", temperatures_w1.size)


# 3. Array Operations

# Convert Celsius to Fahrenheit
fahrenheit = (temperatures_w1 * 9/5) + 32

print("\nTemperatures in Fahrenheit:")
print(fahrenheit)

# Maximum, Minimum and Mean
print("\nMaximum Temperature:", np.max(temperatures_w1))
print("Minimum Temperature:", np.min(temperatures_w1))
print("Mean Temperature:", np.mean(temperatures_w1))


# 4. Array Slicing and Indexing

# First three days
print("\nFirst Three Days:")
print(temperatures_w1[:3])

# Weekend (last two days)
print("\nWeekend Temperatures:")
print(temperatures_w1[-2:])

# Middle three days
print("\nMiddle Three Days:")

print(temperatures_w1[2:5])


# 5. Create a 2D Array
temperatures = np.array([
    [22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9],
    [19.2, 22.5, 21.3, 24.0, 23.5, 22.8, 20.1]
])

print("\n2D Temperature Array:")
print(temperatures)


# 6. Inspect and Slice the 2D Array

print("\nShape:", temperatures.shape)
print("Data Type:", temperatures.dtype)
print("Total Elements:", temperatures.size)

# Week 1
print("\nWeek 1 Temperatures:")
print(temperatures[0])

# Week 2
print("\nWeek 2 Temperatures:")
print(temperatures[1])

# Week 1 Weekend
print("\nWeek 1 Weekend:")
print(temperatures[0, -2:])

# Week 2 Weekend
print("\nWeek 2 Weekend:")
print(temperatures[1, -2:])

# II. Pandas Series
- Series creation
- Custom indexing
- loc and iloc
- Boolean filtering
- Data manipulation
- CGPA calculation

# Code

  import pandas as pd

# 1. Creating Pandas Series

marks = pd.Series(
    [95, 92, 89, 85, 80],
    index=['Rank1', 'Rank2', 'Rank3', 'Rank4', 'Rank5']
)

print("Original Marks Series:")
print(marks)


# 2. Indexing and Slicing

# Access first rank using integer position
print("\nFirst Rank Mark:")
print(marks.iloc[0])

# Retrieve top 3 ranks using loc
print("\nTop 3 Ranks:")
print(marks.loc[['Rank1', 'Rank2', 'Rank3']])

# Retrieve third rank using iloc
print("\nThird Rank Mark:")
print(marks.iloc[2])

# Boolean masking: Marks greater than 90
print("\nMarks Greater Than 90:")
print(marks[marks > 90])


# 3. Manipulating Series

# Modify first rank mark to 100
marks.loc['Rank1'] = 100

print("\nAfter Modifying First Rank:")
print(marks)

# Remove last rank
marks = marks.drop('Rank5')

print("\nAfter Removing Last Rank:")
print(marks)

# Calculate CGPA
cgpa = marks / 10

print("\nCGPA:")
print(cgpa)


# III. Pandas DataFrame
- DataFrame creation
- Data exploration
- Column selection
- Data filtering
- Value counts and unique values
- Grouping and aggregation
- Adding, updating, and deleting data

# Code 

import pandas as pd

# 1. Creating Pandas DataFrame

data = {
    'TransactionID': [101, 102, 103, 104, 105, 106, 107, 108, 109, 110],

    'ProductCategory': [
        'Electronics', 'Clothing', 'Electronics', 'Furniture',
        'Clothing', 'Electronics', 'Furniture', 'Clothing',
        'Furniture', 'Electronics'
    ],

    'Region': [
        'North', 'South', 'North', 'East', 'West',
        'North', 'East', 'West', 'South', 'North'
    ],

    'Amount': [200, 150, 300, 450, 200, 250, 300, 180, 350, 400]
}

transactions = pd.DataFrame(data)

print("Transactions DataFrame:")
print(transactions)


# 2. Data Exploration

# Display first 5 rows
print("\nHead:")
print(transactions.head())

# Display last 5 rows
print("\nTail:")
print(transactions.tail())

# Shape
print("\nShape:")
print(transactions.shape)

# Column Names
print("\nColumn Names:")
print(transactions.columns)

# Data Types
print("\nData Types:")
print(transactions.dtypes)

# Display ProductCategory and Amount columns
print("\nProduct Category and Amount:")
print(transactions[['ProductCategory', 'Amount']])

# Retrieve last 3 columns
print("\nLast 3 Columns:")
print(transactions.iloc[:, -3:])

# Filter North region and Amount greater than 200
print("\nNorth Region with Amount Greater Than 200:")
print(transactions[
    (transactions['Region'] == 'North') &
    (transactions['Amount'] > 200)
])

# Value counts of ProductCategory
print("\nProduct Category Value Counts:")
print(transactions['ProductCategory'].value_counts())

# Unique Regions
print("\nUnique Regions:")
print(transactions['Region'].unique())

# Group by Region and calculate mean Amount
print("\nAverage Amount by Region:")
print(transactions.groupby('Region')['Amount'].mean())


# 3. Manipulating the DataFrame

# Modify Amount for TransactionID 102 to 165
transactions.loc[
    transactions['TransactionID'] == 102, 'Amount'
] = 165

print("\nAfter Updating Transaction 102:")
print(transactions)

# Add Discount column (10% of Amount)
transactions['Discount'] = transactions['Amount'] * 0.10

print("\nAfter Adding Discount Column:")
print(transactions)

# Remove TransactionID 109
transactions = transactions[
    transactions['TransactionID'] != 109
]

print("\nAfter Removing Transaction 109:")
print(transactions)

# Delete Discount column
transactions.drop(columns=['Discount'], inplace=True)

print("\nFinal Transactions DataFrame:")
print(transactions)

