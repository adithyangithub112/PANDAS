cleaning data with pandas
```python
import pandas as pd

df = pd.read_csv('sample-data.csv')

def menu():
    print("\nChoose an operation:")
    print("1. Detect missing values")
    print("2. Fill missing bytes with 0")
    print("3. Fill missing source_ip with '0.0.0.0'")
    print("4. Fill missing destination_ip with '0.0.0.0'")
    print("5. Drop rows with missing timestamps")
    print("6. Convert timestamp column to datetime")
    print("7. Show dataframe head")
    print("8. Show full dataset")
    print("0. Exit")

while True:
    menu()
    choice = input("Enter your choice: ")

    if choice == "1":
        print("\nMissing value count:\n")
        print(df.isna().sum())

    elif choice == "2":
        df["bytes"] = df["bytes"].fillna(0)
        print(df)
        print("\nMissing bytes filled with 0.")

    elif choice == "3":
        df["source_ip"] = df["source_ip"].fillna("0.0.0.0")
        print("\nMissing source_ip filled with 0.0.0.0")

    elif choice == "4":
        df["destination_ip"] = df["destination_ip"].fillna("0.0.0.0")
        print("\nMissing destination_ip filled with 0.0.0.0")

    elif choice == "5":
        before = len(df)
        df = df.dropna(subset=["timestamp"])
        after = len(df)
        print(f"\nDropped {before - after} rows with missing timestamps.")

    elif choice == "6":
        df["timestamp"] = pd.to_datetime(df["timestamp"], errors="coerce")
        print("\nTimestamp column converted to datetime.")

    elif choice == "7":
        print(df.head())
    
    elif choice == "8":
        print(df.to_string())

    elif choice == "0":
        print("Exiting...")
        break

    else:
        print("Invalid choice. Try again.")

```

## Output

```bash

Choose an operation:
1. Detect missing values
2. Fill missing bytes with 0
3. Fill missing source_ip with '0.0.0.0'
4. Fill missing destination_ip with '0.0.0.0'
5. Drop rows with missing timestamps
6. Convert timestamp column to datetime
7. Show dataframe head
8. Show full dataset
0. Exit
Enter your choice: 1

Missing value count:

timestamp          3
log_type           0
source_ip          5
destination_ip    29
port               1
action             0
status             0
bytes             16
dtype: int64
```
