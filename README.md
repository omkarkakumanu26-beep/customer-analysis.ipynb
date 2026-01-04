import pandas as pd

# -----------------------------
# 1. LOAD DATASETS
# -----------------------------
sales_df = pd.read_csv("sales_data (2).csv")
churn_df = pd.read_csv("customer_churn.csv")

# -----------------------------
# 2. DATA CLEANING
# -----------------------------
# Handle missing values
sales_df.fillna(0, inplace=True)
churn_df.fillna("Unknown", inplace=True)

# -----------------------------
# 3. AGGREGATIONS (3+ REQUIRED)
# -----------------------------

# 1️⃣ Total sales by customer
customer_sales = sales_df.groupby("Customer_ID")["Total_Sales"].sum().reset_index()

# 2️⃣ Total quantity purchased by customer
customer_quantity = sales_df.groupby("Customer_ID")["Quantity"].sum().reset_index()

# 3️⃣ Total sales by product
product_sales = sales_df.groupby("Product")["Total_Sales"].sum().reset_index()

# 4️⃣ Total sales by region
region_sales = sales_df.groupby("Region")["Total_Sales"].sum().reset_index()

# -----------------------------
# 4. DATA MERGING / JOINING
# -----------------------------
# Merge customer sales with churn data
merged_customer_data = pd.merge(
    customer_sales,
    churn_df,
    on="Customer_ID",
    how="left"
)

# -----------------------------
# 5. TOP CUSTOMERS
# -----------------------------
top_customers = customer_sales.sort_values(
    by="Total_Sales",
    ascending=False
).head(5)

# -----------------------------
# 6. ADDITIONAL METRICS
# -----------------------------

# Average order value
average_order_value = sales_df["Total_Sales"].mean()

# Total revenue
total_revenue = sales_df["Total_Sales"].sum()

# -----------------------------
# 7. OUTPUT RESULTS
# -----------------------------

print("\n===== TOTAL REVENUE =====")
print(total_revenue)

print("\n===== AVERAGE ORDER VALUE =====")
print(average_order_value)

print("\n===== TOP 5 CUSTOMERS =====")
print(top_customers)

print("\n===== SALES BY PRODUCT =====")
print(product_sales)

print("\n===== SALES BY REGION =====")
print(region_sales)

print("\n===== MERGED CUSTOMER DATA (Sales + Churn) =====")
print(merged_customer_data.head())
