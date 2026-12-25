Tasks
1.
<p>Open 'kirana_basics.ipynb' and clean 4 messy item names stored in variables: " toor-DAL 1kg ", "SUGAR (loose)", " aashirvaad atta-10KG" and "tata-salt 1kg ". Use `strip()`, `replace()` and `title()` so each prints in title case with no extra spaces or hyphens, for example 'Toor Dal 1Kg'. Constraint: Do not use `re` or any import.</p>
2.
<p>Add a cell that splits the record string "Toor Dal|1|168|42" with `split("|")`, then reads item, pack_kg, price_inr and stock using index positions, converts the numbers with `int()`, and prints a one-line sentence using `upper()` for the item name and `lower()` for the unit 'KG'.</p>
3.
<p>`.</p>Add a cell that slices the SKU code "KIR-2025-GUJ-00123" to get the year, the state code and the serial number using indexing and slicing with at least one negative index, and prints the reversed SKU using `[::-1]
4.
<p>Finish by printing a 4-item receipt with f-strings: item name left-aligned in 15 characters, quantity in 6 characters, and amount right-aligned in 10 characters with `:,.2f`. Print a final total line using `str.format()`. Run Restart & Run All and submit the notebook.</p>


**solution**

1. # Kirana Store Project

## Task 1: Cleaning Grocery Item Names

In this task, I cleaned four grocery item names using Python string methods:

- strip()
- replace()
- title()

## Jupyter Notebook

[Open Kirana Basics Notebook](kirana_basics.ipynb)

2.
 # Original item names
item1 = " toor-DAL 1kg "
item2 = "SUGAR (loose)"
item3 = " aashirvaad atta-10KG"
item4 = "tata-salt 1kg "

# Clean the item names
item1 = item1.strip().replace("-", " ").title()
item2 = item2.strip().replace("-", " ").title()
item3 = item3.strip().replace("-", " ").title()
item4 = item4.strip().replace("-", " ").title()

# Print cleaned names
print(item1)
print(item2)
print(item3)
print(item4)

output: TOOR DAL: 1 kg pack costs ₹168, stock is 42 units.
[open kirana basics notebook](kirana_basics.ipynb)

3. ![alt text](image-2.png)

sku = "KIR-2025-GUJ-00123"

year = sku[4:8]
state = sku[9:12]
serial = sku[-5:]

print("Year:", year)
print("State Code:", state)
print("Serial Number:", serial)
print("Reversed SKU:", sku[::-1])

4. # Four items with quantities and prices
item1 = "Rice"
qty1 = 2
price1 = 60

item2 = "Sugar"
qty2 = 3
price2 = 45

item3 = "Milk"
qty3 = 2
price3 = 30

item4 = "Oil"
qty4 = 1
price4 = 150

# Calculate amounts
amount1 = qty1 * price1
amount2 = qty2 * price2
amount3 = qty3 * price3
amount4 = qty4 * price4

# Calculate total
total = amount1 + amount2 + amount3 + amount4

# Print receipt
print("MY SHOPPING RECEIPT")
print("-" * 34)

print(f"{'Item':<15}{'Qty':<6}{'Amount':>10}")
print("-" * 34)

print(f"{item1:<15}{qty1:<6}{amount1:>10,.2f}")
print(f"{item2:<15}{qty2:<6}{amount2:>10,.2f}")
print(f"{item3:<15}{qty3:<6}{amount3:>10,.2f}")
print(f"{item4:<15}{qty4:<6}{amount4:>10,.2f}")

print("-" * 34)

# Final total using str.format()
print("TOTAL: {:,.2f}".format(total))
