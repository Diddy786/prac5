# Practical 5: Slice and Dice Operations in Python

## Aim
Perform slice and dice operations on a dataset.

## Requirements
- Python 3.x
- pandas library

## Code

```python
# Practical 7: Slice and Dice Operations
import pandas as pd

data = {
    'Student': ['Amit', 'Priya', 'Ravi', 'Neha', 'Amit', 'Priya', 'Ravi', 'Neha'],
    'Department': ['CS', 'CS', 'IT', 'IT', 'CS', 'CS', 'IT', 'IT'],
    'Subject': ['DBMS', 'DBMS', 'DBMS', 'DBMS', 'AI', 'AI', 'AI', 'AI'],
    'Semester': ['Sem1', 'Sem1', 'Sem1', 'Sem1', 'Sem2', 'Sem2', 'Sem2', 'Sem2'],
    'Marks': [85, 78, 82, 90, 88, 80, 84, 92]
}

df = pd.DataFrame(data)
print("=== Original Dataset ===")
print(df)

# Slice Operation
slice_df = df[df['Semester'] == 'Sem1']
print("\n=== Slice Operation (Semester = Sem1) ===")
print(slice_df)

# Dice Operation
dice_df = df[(df['Department'] == 'CS') & (df['Subject'] == 'AI')]
print("\n=== Dice Operation (Department = CS & Subject = AI) ===")
print(dice_df)
```

## Conclusion
Successfully performed slice operation (filtering data by single dimension - Semester) and dice operation (filtering data by multiple dimensions - Department and Subject) on the dataset.
