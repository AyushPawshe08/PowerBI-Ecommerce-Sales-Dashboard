# 📊 Patel Ecommerce Sales Dashboard

An interactive **Power BI Dashboard** that tracks and analyzes online sales data for Patel Ecommerce across India. The dashboard provides actionable insights into sales performance, profit trends, customer behavior, and payment preferences.

![Main Dashboard](MainDashboard.png)

---

## 🚀 Project Overview

This project delivers a comprehensive e-commerce sales analytics dashboard built using **Microsoft Power BI**. The dashboard enables stakeholders to monitor key business metrics, identify trends, and make data-driven decisions through interactive visualizations and dynamic filtering capabilities.

### Key Highlights

- 📈 **438K** Total Sales Amount  
- 💰 **37K** Total Profit  
- 📦 **5,615** Total Items Sold  
- 🛒 **121.01K** Average Order Value (AOV)

---

## 🎯 Key Features

| Feature | Description |
|---------|-------------|
| **KPI Cards** | At-a-glance metrics for Sum of Amount, Sum of Profit, Sum of Quantity, and Sum of AOV |
| **Profit-Loss by Month** | Bar chart showing monthly profit/loss trends to identify seasonal patterns |
| **Top States** | Horizontal bar chart ranking states by sales volume (Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi) |
| **Quantity by Category** | Donut chart breaking down order quantities across Clothing (63%), Electronics (21%), and Furniture (17%) |
| **Top Customers** | Bar chart highlighting the highest-value customers (Harivansh, Madhav, Madan Mohan, Shiva) |
| **Payment Mode Distribution** | Donut chart showing payment preferences — COD (44%), UPI (21%), Debit Card (13%), Credit Card (12%), EMI (10%) |
| **Profit by Sub-Category** | Horizontal bar chart analyzing profitability across sub-categories (Printers, Bookcases, Saree, Accessories, Tables) |
| **Interactive Filters** | Quarter-based filtering (Q1–Q4) and State-based filtering for drill-down analysis |

---

## 🖼️ Dashboard Views

### Main Dashboard (All Data)
![Main Dashboard](MainDashboard.png)

### Quarterly Filtering (Q1 — Jan to Mar)
![Quarterly Filtering](QuaterlyBasedFiltering.png)

### State-Based Filtering (Maharashtra)
![State Filtering](StateBasedFiltering.png)

---

## 📁 Project Structure

```
PowerBI Dashboard/
│
├── 📊 MainDashboard.png           # Full dashboard screenshot (all data)
├── 📊 QuaterlyBasedFiltering.png   # Dashboard filtered by Q1
├── 📊 StateBasedFiltering.png      # Dashboard filtered by Maharashtra
├── 🖼️ bg.jpg                       # Dashboard background image
├── 📄 Details.csv                  # Order details dataset (1,501 records)
├── 📄 Orders.csv                   # Orders dataset (501 records)
├── 🎥 Screen Recording *.mp4      # Dashboard walkthrough video
└── 📖 README.md                    # Project documentation
```

---

## 📂 Dataset Description

### `Orders.csv` — Order Information

| Column | Description | Example |
|--------|-------------|---------|
| `Order ID` | Unique identifier for each order | B-26055 |
| `Order Date` | Date the order was placed (DD-MM-YYYY) | 10-03-2018 |
| `CustomerName` | Name of the customer | Harivansh |
| `State` | Indian state where the order was delivered | Uttar Pradesh |
| `City` | City where the order was delivered | Mathura |

- **Records**: 501 orders
- **Time Period**: January 2018 – March 2018 (across all quarters)
- **Geographic Coverage**: 19+ Indian states including Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi, Gujarat, Karnataka, and more

### `Details.csv` — Order Line Items

| Column | Description | Example |
|--------|-------------|---------|
| `Order ID` | Links to Orders table | B-25681 |
| `Amount` | Sale amount (₹) | 1096 |
| `Profit` | Profit earned (₹, can be negative) | 658 |
| `Quantity` | Number of items | 7 |
| `Category` | Product category | Electronics |
| `Sub-Category` | Product sub-category | Electronic Games |
| `PaymentMode` | Payment method used | COD |

- **Records**: 1,501 line items
- **Categories**: Electronics, Furniture, Clothing
- **Sub-Categories**: 17 types including Printers, Phones, Bookcases, Saree, Tables, Accessories, etc.
- **Payment Modes**: COD, UPI, Credit Card, Debit Card, EMI

---

## 📊 Key Insights from the Dashboard

### 📍 Geographic Insights
- **Maharashtra** leads in sales volume, followed by **Madhya Pradesh** and **Uttar Pradesh**
- Sales are concentrated in major metros: Mumbai, Pune, Indore, Delhi, Bhopal

### 📦 Category Performance
- **Clothing** dominates with **63%** of total quantity sold
- **Electronics** accounts for **21%**, and **Furniture** for **17%**

### 💳 Payment Preferences
- **Cash on Delivery (COD)** is the most preferred payment method at **44%**
- **UPI** follows at **21%**, indicating growing digital payment adoption
- **Credit Card (12%)**, **Debit Card (13%)**, and **EMI (10%)** make up the rest

### 💹 Profitability
- **Printers** are the most profitable sub-category
- **Bookcases** and **Saree** also contribute significantly to profits
- Some months show negative profit (loss), indicating seasonal challenges

### 👤 Top Customers
- **Harivansh** (₹9.9K), **Madhav** (₹9.4K), **Madan Mohan** (₹7.8K), and **Shiva** (₹6.3K) are top revenue contributors

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Dashboard creation, data modeling, and visualization |
| **Microsoft Excel / CSV** | Data source and preprocessing |
| **DAX (Data Analysis Expressions)** | Calculated measures and KPIs |
| **Power Query** | Data transformation and cleaning |

---

## ⚙️ How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/PowerBI-Ecommerce-Sales-Dashboard.git
   ```

2. **Open Power BI Desktop**
   - Download [Power BI Desktop](https://powerbi.microsoft.com/desktop/) if you don't have it

3. **Import the data**
   - Load `Orders.csv` and `Details.csv` into Power BI
   - Create relationships between the tables using `Order ID`

4. **Build the dashboard**
   - Recreate the visualizations using the screenshots as reference
   - Apply the custom background (`bg.jpg`)

5. **Interact with filters**
   - Use Quarter buttons (Q1–Q4) to filter by time period
   - Use State dropdown to drill down by geography

---

## 📈 Dashboard Interactions

- **Quarter Slicer**: Click Q1, Q2, Q3, or Q4 to filter all visuals by quarter
- **State Dropdown**: Select a specific state to view state-level analytics
- **Cross-Filtering**: Click on any chart element (e.g., a state bar, a category slice) to cross-filter all other visuals

---

## 🎥 Demo

A screen recording walkthrough of the dashboard is included in this repository. It demonstrates:
- Overall dashboard overview  
- Quarter-based filtering
- State-based drill-down
- Cross-filtering interactions between visuals

> 📹 **[Watch the Dashboard Demo](Screen%20Recording%202026-02-20%20004930.mp4)**

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for improving the dashboard or adding new features:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Ayush Pawshe**

- GitHub: [@ayushpawshe](https://github.com/ayushpawshe)

---

## ⭐ Show Your Support

Give a ⭐ if this project helped you or if you found it interesting!

---

<p align="center">
  <i>Built with ❤️ using Microsoft Power BI</i>
</p>
