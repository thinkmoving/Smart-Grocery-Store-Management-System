Smart Grocery Store Management System

1. Project Overview
The Smart Grocery Store Management System is a menu-driven application developed in Python to manage the daily operations of a grocery store.

The main purpose of this project is to help a store owner manage product details, maintain available stock, search for products, process customer purchases, record sales, and generate a complete store report.

The program uses Python lists and dictionaries to organize product and sales information. It provides eight menu options, allowing the user to perform different operations until they choose to exit.

2. Program Description and Working
The program starts by creating two separate lists: products and sales.

2.1 Product Management
A list named products stores all grocery products. Each product is represented by a dictionary containing five keys:

id: Unique identification number of the product.
name: Name of the product.
category: Category to which the product belongs.
price: Price of one unit.
stock: Available quantity of the product.
Example:

products = [
    {
        "id": 101,
        "name": "Milk",
        "category": "Dairy",
        "price": 250,
        "stock": 20
    }
]
Each dictionary represents one product, while the list stores multiple product dictionaries. This structure makes it easier to add, search, display, and update product information.

2.2 Adding New Products
When the user selects option 1, the add_product() function is called.

The program asks the user to enter the product ID, name, category, price, and available stock.

Before adding a product, the program checks all existing product IDs using a for loop. If the entered ID already exists, the product is not added.

If the ID is unique, the program creates a new dictionary containing the entered information and uses the append() method to add it to the products list.

The program also checks that the name and category are not empty, the price is greater than zero, and the stock is not negative.

2.3 Displaying All Products
When option 2 is selected, the view_products() function displays all products stored in the products list.

The function uses a for loop to access each product dictionary and retrieve its values through dictionary keys.

It displays the product ID, name, category, price, and available stock in a formatted table.

If the products list is empty, the program displays a message indicating that no products are available.

2.4 Searching Products
When the user selects option 3, the search_product() function allows searching by product ID or product name.

The program takes the search value from the user and compares it with the ID and name of each product.

For ID searches, it checks numeric input and compares the converted integer with the product ID. For name searches, it uses the lower() method so that searches are not affected by uppercase or lowercase letters.

If a match is found, the program displays all details of that product. Otherwise, it displays a Product Not Found message.

2.5 Updating Product Stock
When option 4 is selected, the update_stock() function asks the user to enter a product ID.

The program searches for the product in the products list.

If the product exists, the user gets two options:

Add Stock: The entered quantity is added to the existing stock using the += operator.
Set New Stock: The existing stock quantity is replaced with a new quantity using the assignment operator.
For example, if the current stock is 20 and the user adds 10 units, the new stock becomes 30.

The program does not allow negative stock quantities and displays the updated stock after a successful operation.

2.6 Processing Customer Sales
When option 5 is selected, the process_sale() function handles customer purchases.

The program asks for the product ID and purchase quantity.

First, it searches for the product. If the product exists, it checks whether the available stock is sufficient for the requested quantity.

If sufficient stock is available, the program:

Calculates the total amount by multiplying the product price by the purchase quantity.
Deducts the purchased quantity from available stock.
Creates a sales dictionary containing the product ID, product name, quantity sold, and total amount.
Adds the sales dictionary to the sales list using append().
Displays the purchase summary, including the total amount and remaining stock.
For example:

Product: Milk
Price per unit: 250
Quantity purchased: 2
Total amount: 250 × 2 = 500
If the requested quantity exceeds available stock, the sale is rejected and the program displays an insufficient stock message.

A sale record is created only when a purchase is completed successfully.

2.7 Maintaining Sales Records
The program uses a separate list named sales to store completed customer transactions.

Each sale is stored as a dictionary containing four keys:

id: Product ID.
name: Product name.
quantity: Quantity sold.
total: Total amount of the sale.
When the user selects option 6, the view_sales() function uses a for loop to display all recorded transactions.

This allows the store owner to review completed sales separately from product inventory.

2.8 Generating Store Report
When option 7 is selected, the generate_report() function calculates and displays the overall store information.

The function performs the following calculations:

Total Number of Products: Uses len(products) to count all products.
Total Available Stock: Uses a for loop to add the stock quantities of all products.
Total Sales Transactions: Uses len(sales) to count completed sales.
Total Revenue: Uses a for loop to add the total amount of every sales record.
Low-Stock Products: Checks each product and displays those having fewer than 5 units.
Highest-Priced Product: Uses max() with a lambda function to identify the product with the highest price.
Lowest-Priced Product: Uses min() with a lambda function to identify the product with the lowest price.
The final report provides a summary of inventory, sales, revenue, and product prices.

2.9 Exiting the Program
When the user selects option 8, the program displays a thank-you message and uses the break statement to terminate the while loop.

The application then stops running.

3. Python Concepts and Functions Used
Python Concept	How It Is Used
Lists	Store multiple product and sales dictionaries.
Dictionaries	Store individual product and sales details as key-value pairs.
append()	Add new products and completed sales records to their respective lists.
Functions	Divide the program into separate operations.
for Loop	Search, display, and calculate information from product and sales records.
while Loop	Repeatedly display the main menu until the user exits.
if-elif-else	Execute operations according to the selected menu option.
try-except	Handle invalid numerical input without crashing the program.
return	End a function after completing an operation or handling an error.
break	Stop the main menu loop when the user exits.
len()	Count products and sales transactions.
max()	Find the highest-priced product.
min()	Find the lowest-priced product.
lambda	Specify the price key when comparing products.
lower()	Make product name searches case-insensitive.
strip()	Remove unnecessary spaces from user input.
isdigit()	Check whether search input contains digits.
f-strings	Display product and sales information in a formatted manner.
Custom Functions
The program contains seven custom functions:

Function Name	Explanation
add_product()	Takes product information, validates input, checks duplicate IDs, and adds a new product.
view_products()	Displays all stored products in a formatted table.
search_product()	Searches products using their IDs or names.
update_stock()	Allows users to add stock or replace the existing stock quantity.
process_sale()	Checks stock, calculates purchase amounts, updates inventory, and records completed sales.
view_sales()	Displays all completed customer transactions.
generate_report()	Calculates and displays product, stock, transaction, and revenue summaries.
4. How to Run the Program
Requirements: Python 3.x and a Python-compatible editor such as IDLE, VS Code, or PyCharm.

Follow these steps:

Install Python 3 on your computer.
Create a Python file named grocery_store.py.
Copy the complete program code into the file.
Save the file.
Open the terminal in the project folder.
Execute the following command:
python grocery_store.py
The main menu will appear. Enter a number from 1 to 8 to perform an operation.
5. Sample Input and Output
Example 1: Adding a Product
Input:

Enter your choice: 1
Enter Product ID: 105
Enter Product Name: Sugar
Enter Product Category: Grocery
Enter Product Price: 180
Enter Available Stock: 25
Output:

Product added successfully!
Example 2: Processing a Customer Sale
Input:

Enter your choice: 5
Enter Product ID: 101
Enter Purchase Quantity: 2
Output:

========== PURCHASE SUMMARY ==========
Product Name: Milk
Product ID: 101
Quantity Purchased: 2
Price Per Unit: 250
Total Amount: 500
Remaining Stock: 18
Sale completed successfully!
Example 3: Generating Store Report
Input:

Enter your choice: 7
Output:

========== STORE REPORT ==========

Products with Stock Below 5:
Eggs - Stock: 4

---------- SUMMARY ----------
Total Number of Products: 4
Total Available Stock: 47
Total Sales Transactions: 1
Total Revenue Generated: 500

Highest Priced Product:
Name: Rice
Price: 300

Lowest Priced Product:
Name: Eggs
Price: 30
6. Test Cases and Results
The following test cases are designed to check the functionality and input validation of the program.

Test Case	Test Input / Condition	Expected Result
TC-01	Add a product with valid details	Product added successfully.
TC-02	Enter an existing product ID	Duplicate ID error displayed.
TC-03	Enter an empty product name	Validation error displayed.
TC-04	Enter a negative product price	Validation error displayed.
TC-05	Enter negative stock	Validation error displayed.
TC-06	Display all products	All product details displayed.
TC-07	Search using valid product ID	Matching product details displayed.
TC-08	Search using valid product name	Matching product details displayed.
TC-09	Search for a nonexistent product	Product not found message displayed.
TC-10	Add 10 units to Milk stock (20)	Updated stock becomes 30.
TC-11	Set Milk stock to 50	Updated stock becomes 50.
TC-12	Enter negative stock quantity	Validation error displayed.
TC-13	Sell 2 units of Milk (stock 20)	Sale completed, total 500, remaining stock 18.
TC-14	Sell 5 Eggs when stock is 4	Insufficient stock message displayed.
TC-15	Enter a nonexistent product ID during sale	Product not found message displayed.
TC-16	Enter zero purchase quantity	Validation error displayed.
TC-17	View completed sales	Sales records displayed.
TC-18	Generate store report	Complete store summary displayed.
TC-19	Enter menu choice 9	Invalid choice message displayed.
TC-20	Enter menu choice 8	Program terminates successfully.
Test Results: These test cases represent the expected results according to the implemented program logic. They should be executed to verify actual results.

7. Conclusion
The Smart Grocery Store Management System provides a simple way to manage grocery store products, inventory, and sales using Python.

Through this project, lists, dictionaries, functions, loops, conditional statements, and exception handling are applied to solve a practical real-world problem.

The project demonstrates how basic Python programming concepts can be combined to create an organized and functional management system.
