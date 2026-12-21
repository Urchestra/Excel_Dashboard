# Excel_Sales_Dashboard
![Sales_Dashboard](https://docs.google.com/spreadsheets/d/1-4F7iKeQbbbKujnQCrwgsBxLBqPFWXYr/edit?usp=sharing&ouid=108191059156976576485&rtpof=true&sd=true)

## Introduction
This sales dashboard was created to help the owner of the store investigate its sales performance through data cleaning, analysis, and visualization and ensure raw data are turned into meaningful business insights.

### Dashboard File
My final dashboard is in .

### Excel Skills Used
The following Excel skills were utilized for this analysis:

- 📊 Pivot Tables
- 📈 Pivot Charts
- 🧮 DAX (Data Analysis Expressions)

### Data Jobs Dataset
The dataset used for this project is a simulated data, which provides a foundation in analyzing data. The data contains detailed information on products, regions, categories, and other essential data that are shown here.

The dataset is available on: ![Dataset](https://docs.google.com/spreadsheets/d/1-4F7iKeQbbbKujnQCrwgsBxLBqPFWXYr/edit?usp=sharing&ouid=108191059156976576485&rtpof=true&sd=true). It includes detailed information on:

- 👨‍💼 Customer Representative
- 💰 Cost Price
- 📍 Region
- 🏷️ Product e.t.c

## Dashboard Build

### 📊 Pivot Tables
#### Product_By_Profit
![Product_By_Profit](https://drive.google.com/file/d/1jrpzeSnWKjffKIfdlkaGvehelj_IQ86p/view?usp=sharing)

🔢 I created a PivotTable using the clean dataset I imported into power pivot.
📊 I moved the product to the rows area and profit into the values area.

### 📈 Pivot Charts
#### 📊 Monthly Customers - Line Chart
![Monthly_Customers](https://drive.google.com/file/d/16GjeyG8ijjAizUkFKduE-XnPKnX9rQkO/view?usp=sharing)

#### 🛠️ Excel Features: Utilized line chart feature (with formatted salary values) and optimized layout for clarity.
#### 🎨 Design Choice: Line chart to illustrate time-series analysis.
#### 📉 Data Organization: Sorted month by descending customer for improved readability.
#### 💡 Insights Gained: This enables quick identification of monthly trends, signifying a sharp drop in May monthly sales.

### 🧮 DAX (Data Analysis Expressions)
#### Revenue := REVENUE(
(quantity) * (unit_price)
)

#### Cost of Goods := COST_OF_GOODS(
(quantity) * (cost_price)
)

#### Profit := PROFIT(
(revenue) - (cost_of_goods)
)

## Conclusion
I created this dashboard to showcase insights into sales performance across various category and region. This dashboard allows the store owner to make informed decisions about the growth of their store. I explored different variables to understand the sales performance. Most especially, I noticed that the month of May recorded a significant drop in customers, Peter generated most sales, Lagos showcased a high cost of production, and Laptop A13 returned mouthwatering profit.
