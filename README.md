# 🍕 Pizza Sales Analysis | Power BI

A two-page Power BI report analysing **one year of sales (2015)** from a pizza restaurant, to find peak trading times, best- and worst-selling pizzas, and opportunities to improve the menu.

---

## 📊 Page 1: Overview
![Overview](Overview.png)

## 🏆 Page 2: Pizza Performance
![Pizza Performance](Performance.png)

---

## 🎯 Business Questions
1. How much revenue did the restaurant make, and how much does each customer spend?
2. What are the busiest hours and days?
3. Which pizza categories and sizes sell best?
4. Which pizzas are the best and worst performers by revenue and by quantity?

---

## 📈 Key Metrics (2015)
| Total Revenue | Total Orders | Pizzas Sold | Avg Order Value | Avg Pizzas per Order |
|---|---|---|---|---|
| **$817.86K** | **21,350** | **49,574** | **$38.31** | **2.32** |

---

## 🔍 Key Insights
**⏰ Peak times**
- Two clear rushes: **lunch (12:00–13:00)** is the busiest, then **dinner (17:00–18:00)**.
- **Friday** is the busiest day; **Sunday** and **Monday** are the quietest.

**🍕 Categories & sizes**
- Revenue is **evenly split** across categories: Classic 26.9%, Supreme 25.5%, Chicken 24.0%, Veggie 23.7%.
- **Large** is the most popular size (18,956 sold). **XL (552)** and **XXL (only 28)** hardly sell.

**🏆 Best & worst pizzas**
- **Top by revenue:** Thai Chicken, Barbecue Chicken and California Chicken. **3 of the top 5 are chicken pizzas.**
- **Top by quantity:** Classic Deluxe, Barbecue Chicken and Hawaiian.
- **Thai Chicken** is #1 for revenue but #5 for quantity, so it earns more per pizza.
- **Hawaiian and Pepperoni** sell in high volumes but are cheaper, so they don't make the revenue top 5.
- **The Brie Carre Pizza** is **last on both lists**: ~$11.6K revenue and only **490 sold**, about half of the next-lowest pizza.

## 💡 Recommendations
- **Staffing:** schedule extra staff for the **lunch and dinner rushes**, especially on **Fridays**.
- **Slow days:** run promotions on **Sundays and Mondays**.
- **Menu:** consider **removing XL/XXL sizes** and **reviewing or removing the Brie Carre Pizza** to simplify the kitchen and reduce waste.
- **Promote** high-value chicken pizzas.

---

## 🛠️ What I Built
**Power Query (data cleaning)**
- Loaded and checked 4 related CSV tables using column quality and profiling
- Fixed headers that didn't promote automatically
- Replaced size codes (S, M, L, XL, XXL) with readable names
- Added an **Hour** column from the order time
- Renamed tables with business-friendly names

**Data model**
- Connected 4 tables: **Orders → OrderDetails ← Pizzas ← PizzaTypes** (fact and dimension tables)
- Added **Weekday** columns, sorted Monday → Sunday

**DAX measures**
```DAX
Total Revenue        = SUMX(OrderDetails, OrderDetails[quantity] * RELATED(Pizzas[price]))
Total Orders         = DISTINCTCOUNT(OrderDetails[order_id])
Pizzas Sold          = SUM(OrderDetails[quantity])
Avg Order Value      = DIVIDE([Total Revenue], [Total Orders])
Avg Pizzas per Order = DIVIDE([Pizzas Sold], [Total Orders])
```

**Report**
- 5 KPI cards
- Orders by hour and by weekday (column charts)
- Revenue by category (donut chart)
- Pizzas sold by size (bar chart)
- **Top 5 / Bottom 5** pizzas by revenue and quantity, using **Top N filtering**

---

## 🧰 Tools & Skills
Power BI Desktop · Power Query · Data Cleaning · Data Modelling · DAX (SUMX, RELATED, DISTINCTCOUNT) · Top N Analysis · Data Visualisation · Business Insights

## 📁 Files
| File | Description |
|---|---|
| `Pizza_Sales_Analysis.pbix` | Power BI report file |
| `Overview.png` | Screenshot of Page 1 |
| `Performance.png` | Screenshot of Page 2 |

## ▶️ How to Use
1. Download `Pizza_Sales_Analysis.pbix`
2. Open it in **Power BI Desktop** (free from the Microsoft Store)

## 📂 Dataset
Pizza Place Sales dataset from Kaggle: https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales

---

👤 **Intaj Tamang**, MSc Computer Science · London, UK
