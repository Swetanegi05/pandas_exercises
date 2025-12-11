# Exercise 01 – Example Solution

This file contains a simple example solution for the pandas_exercises project.

## Create a sample DataFrame

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["A", "B", "C"],
    "Age": [21, 25, 30]
})

print(df.head())
