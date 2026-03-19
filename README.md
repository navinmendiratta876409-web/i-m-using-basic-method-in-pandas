# i-m-using-basic-method-in-pandas
import pandas as pd
import numpy as np

data = {
    'Order_ID': [101, 102, 103, 104, 105, 106, 107],
    'Customer': ['Rahul', 'Anjali', 'Vikram', 'Sonia', 'Arjun', 'Rahul', 'Anjali'],
    'Category': ['Electronics', 'Fashion', 'Electronics', 'Home', 'Fashion', 'Electronics', 'Fashion'],
    'Price': [25000, 1500, np.nan, 5000, 2000, 12000, np.nan],
    'City': ['Bharatpur', 'Jaipur', 'Delhi', 'Bharatpur', 'Delhi', 'Bharatpur', 'Jaipur']
}

df = pd.DataFrame(data)
print("Original Data:\n", df)

# i am using fillna method in pandas>>
filling_rows = df.fillna(0)
print('after using of filling method')
print(filling_rows)
# i'm using filtering method in panda>>
top_orders = df[df["Price"]>= 5000]
print("price greter products > 5000")
print(top_orders)

# i'm using sorting method in pandas >>
price_top_low = df.sort_values(by = "Price",ascending=False)
print("price of descending order...")
print(price_top_low)
# i'm using grouping method  in pandas>>>
groupby1 = df.groupby("Category")["Price"].sum()
print(groupby1)

groupby2 = df.groupby("City")["Customer"].count()
print(groupby2)
