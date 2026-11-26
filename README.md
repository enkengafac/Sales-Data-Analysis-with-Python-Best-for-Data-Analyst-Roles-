# Sales-Data-Analysis-with-Python-Best-for-Data-Analyst-Roles-
import pandas as pd
import matplotlib.pyplot as plt

# Load dataset
df = pd.read_csv("sales_data.csv")

# Total Sales
total_sales = df["Sales"].sum()
print(f"Total Sales: ${total_sales:,.2f}")

# Sales by Category
sales_by_category = df.groupby("Category")["Sales"].sum().sort_values(ascending=False)

# Visualization
sales_by_category.plot(kind="bar", figsize=(8,5))
plt.title("Sales by Product Category")
plt.xlabel("Category")
plt.ylabel("Sales")
plt.tight_layout()
plt.show()

## Skills demonstrated:
Pandas
Data Cleaning
Aggregation
Data Visualization
Business Analytics
