# Python Data Structures at Mama Le General Shop

One week of sales and stock data from a small shop in Kayole, Nairobi, turned into a clear weekly report using core Python. No external libraries are needed.

Read the article: [From Stock Sheets to Smart Reports: Python Data Structures at Mama Le General Shop](https://dev.to/makorinyachaki/from-stock-sheets-to-smart-reports-python-data-structures-at-mama-le-general-shop-5ahe)

![Weekly report produced by the notebook](images/final_look.png)

## Repository structure

```
python_data_structures_mama_le_general_shop/
│
├── python_data_structures_exercise.ipynb    Data, questions and solutions
├── .gitignore                               Files Git should skip
│
└── images/                                  Screenshots used in the article
    ├── final_look.png                       Target weekly report
    ├── summary_report.png                   Report printed by the notebook
    ├── for.png                              First sale over KES 500
    ├── sold_once.png                        Products sold at least once
    ├── stock_status_dict.png                Restock or OK status
    ├── add_vat.png                          VAT function output
    ├── total_for_day.png                    Daily sales output
    └── customer_spend.png                   Customer spending output
```

## Data

* `products`: nested dictionary of 9 products with `category`, `buy_price`, `sell_price` and `stock`
* `sales`: list of 18 sales, each with `id`, `day`, `product`, `qty`, `payment` and `customer`
* `week_days`: tuple from Monday to Saturday
* `shop_name`, `location`, `opening_float` and `vat_rate`: shop details

## Notebook parts

* **A:** variables, strings and numbers
* **B:** lists and tuples, including tuple immutability
* **C:** dictionaries and sets, such as customers on both Monday and Saturday
* **D:** loops and conditionals, such as weekly totals and price labels
* **E:** list, dictionary and set comprehensions
* **F:** functions
* **G:** the weekly report

## Questions answered

* How many products does the shop sell? 9 at the start, 10 after Salt 1kg is added.
* How many items were sold? 47, with a biggest single quantity of 6.
* How many different customers bought? 6.
* Who shopped on both Monday and Saturday? Otieno and Akinyi. Wanjiru shopped on Monday and not Saturday.
* How were payments split? 9 Cash and 9 Mpesa.
* What was the first sale above KES 500? Sale 4, Wanjiru, KES 525.
* Which product was never sold? Salt 1kg.
* Which products are low on stock? Eggs (tray), Soap Bar and Tea Leaves 250g.
* What were the daily totals? Monday KES 685 and Saturday KES 1,750, among others.
* How much did Wanjiru spend? KES 2,175.

## Functions

* `cleaning_values`: cleans text input
* `sales_amount`: amount for one sale
* `add_vat`: adds VAT to an amount
* `total_for_day`: sales total for a day
* `customer_spend`: total spent by a customer
* `is_low_stock`: checks stock against a limit
* `record_sale`: checks stock for a sale and updates the stock.

## Key results

* Week total: KES 7,590
* Week profit: KES 1,210
* Best day: Saturday, KES 1,750
* Top product: Milk 500ml, 13 units
* Top customer: Wanjiru, KES 2,175
* Restock: Eggs (tray), Soap Bar and Tea Leaves 250g

## How to run

Open `python_data_structures_exercise.ipynb` in Jupyter. Run the data cell first, then the rest in order. Use Python 3.12 or later.

## Author

Makori Nyachaki on [DEV Community](https://dev.to/makorinyachaki)
