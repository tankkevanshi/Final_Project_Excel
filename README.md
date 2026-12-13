# Final_Project_Excel
# Sales & Customer Data Intelligence Dashboard
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3000&pause=1000&color=2F80ED&center=true&vCenter=true&width=800&lines=Superstore+Analyzer+%E2%80%94+Sales+%26+Profit+Analytics;Data+Cleaning+%7C+Formulas+%7C+Pivot+Tables;Interactive+Excel+Business+Intelligence+Dashboard" alt="Typing SVG" />
<br/>

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-Pivot_%26_Dashboard-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Project_Status-Completed-2EA44F?style=for-the-badge)
![Records](https://img.shields.io/badge/Dataset-9,994_Rows-orange?style=for-the-badge)



## 1. Project Overview
This Microsoft Excel project analyzes retail sales and customer transaction data across multiple regions, product categories, and customer segments. Built using dynamic Excel formulas, statistical modeling, and interactive controls, the workbook transforms 250 raw transaction records (April 2024 – April 2025) into an interactive **Data Intelligence Dashboard**.

---

## 2. Workbook Structure
* **`README`** – Project documentation, key findings, and user guide.
* **`Raw Data`** – 250 transaction records across 14 fields (`Transaction_ID`, `Date`, `Customer_ID`, `Customer_Name`, `Product_ID`, `Product_Name`, `Category`, `Quantity`, `Unit_Price`, `Payment_Method`, `Region`, `Customer_Segment`, `Customer_Since`, `Total_Amount`).
* **`Analysis`** – Regional, product, category, and monthly trend breakdowns; customer GroupBy and ranking; dynamic lookups; What-If sensitivity analysis; linear regression forecasting; and an automated timestamp log.
* **`Visualizations`** – Summary tables and charts for Regional Sales by Category, Category Sales Share, and Monthly Sales Growth.
* **`Dashboard`** – Executive KPI cards, interactive dropdown filters, dynamic charts, and a Top 5 High-Value Customers leaderboard.

---

## 3. Key Metrics & Insights
| Metric | Result |
| :--- | :--- |
| **Total Revenue** | $229,192.47 |
| **Total Orders** | 250 |
| **Average Order Value (AOV)** | $916.77 |
| **Total Units Sold** | 753 |
| **Unique Customers** | 50 |
| **Top Region** | East ($59,288.39 — 25.87% share) |
| **Top Category** | Electronics ($171,756.05 — 74.94% share) |
| **Highest Revenue Product** | Laptop ($67,499.25 across 75 units) |
| **Highest Volume Product** | Bookshelf (102 units across 35 orders) |
| **Top Customer** | Mark Carter (`CUST025` — $15,659.65) |

---

## 4. Interactive & Visual Features
* **Dynamic Filter Transitions:** Changing the dropdown selectors on the `Dashboard` (`C24:C26` for Region, Category, and Month) dynamically recalculates metrics and animates linked chart transitions.
* **Data Bars & Sparklines:** Visual progress bars (Conditional Formatting) and inline trend sparklines highlight performance shifts across months and customer tiers.
* **What-If Sensitivity Model:** Adjusting **Price change %** and **Quantity change %** in `Analysis` (`AK5:AK6`) updates projected revenue and compares Best, Expected, and Worst Case scenarios.
* **Regression Forecasting:** Uses `SLOPE`, `INTERCEPT`, `RSQ`, and `FORECAST` on monthly revenue trends to project full-month performance.
* **Auto Timestamp Log:** Uses iterative calculation (`AO4:AP10`) to automatically record static timestamps whenever a new entry is logged.

---

## 5. How to Use This File
1. **Enable Iterative Calculation:** Go to **File > Options > Formulas** and check **Enable iterative calculation** so the Auto Timestamp table works without circular reference warnings.
2. **Enable Smooth Chart Transitions:** Go to **File > Options > Advanced > Display** and ensure **Disable hardware graphics acceleration** is unchecked.
3. **Explore Filters:** Use the dropdown menus in `Dashboard` (`C24:C26`) to filter revenue by Region, Category, or Month.
4. **Test Scenarios & Lookups:** Modify inputs in `Analysis` (`AK5:AK6` for What-If modeling, or `AB4` for customer order history lookup).

<div align="center">

### ⭐ Thank You for Visiting My Project!

**Built with Microsoft Excel | Data Analytics | Business Intelligence**

👤 *KEVANSHI TANK* · BCA First Year *** AI_ML&DATA_SCIENCE STUDENT ***
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=2F80ED&height=100&section=footer" width="100%" />

</div>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=2F80ED&center=true&vCenter=true&width=600&lines=Turning+Data+into+Decisions+%F0%9F%93%8A;If+you+liked+it%2C+give+it+a+%E2%AD%90" alt="Typing SVG" />

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=venom&color=gradient&customColorList=6,11,20&height=220&section=footer&text=Thank%20You!&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=65&desc=Superstore%20Analyzer%20%7C%20Excel%20%7C%20Data%20Analytics&descAlignY=85&descSize=18" width="100%" />

</div>
