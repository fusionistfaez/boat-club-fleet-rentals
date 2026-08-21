# 🚤 Boat Club Fleet Rentals Data Analysis & Dashboard

An end-to-end Exploratory Data Analysis (EDA) and business intelligence dashboard for a boat club fleet. This project analyzes rental performance across craft types, customer demand trends across marinas, and operational revenue patterns throughout the year.

---

## 📊 Dashboard & Visualizations

**Monthly Earnings Trend & Total Earnings by Boat Type**
![Dashboard Overview](images/dashboard_overview.png)

**Earnings Share by Marina & Average Earnings by Day of Week**
![Marina and Weekday Earnings](images/marina_and_weekday_earnings.png)

**Key Insights & Recommendations**
![Key Insights and Recommendations](images/key_insights_and_recommendations.png)

---

## 📁 Dataset & Features

The dataset (`boat_club_fleet_rentals.csv`) tracks rental records across 4 marinas:

| Column | Description | Data Type |
| :--- | :--- | :--- |
| `Date` | Timestamp of rental transaction | `datetime` |
| `WatercraftName` | Identifier for individual boat/craft | `string` |
| `BoatType` | Category (Cruiser, Speed Boat, Luxury Yacht, JetSki) | `string` |
| `Hours` | Total rental duration in hours | `float` |
| `Earnings_RS` | Revenue generated per booking (PKR) | `float` |
| `Marina` | Port of operation (Clifton, Harbor Point, Sea View, Sunset Bay) | `string` |

---

## 🔍 Key Findings & Business Insights

- **Top Performing Boat Type:** Cruiser
- **Best Performing Marina:** Sunset Bay
- **Highest Earning Month:** July
- **Busiest Day of Week:** Monday
- **Total Annual Rental Hours:** 9,042.0 hrs
- **Total Annual Fleet Revenue:** Rs 172,062,526.18
- **Average Revenue per Rental Hour:** Rs 19,029.26 / hr

**Revenue Yield per Hour by Boat Type**
- Cruiser: Rs 30,015.12 / hr
- Speed Boat: Rs 17,440.24 / hr
- Luxury Yacht: Rs 44,970.31 / hr
- JetSki: Rs 8,484.20 / hr

---

## 💡 Fleet Management & Business Recommendations

1. Prioritize maintenance & availability for the Cruiser category.
2. Maximize fleet allocation at Sunset Bay during peak tourist periods.
3. Implement weekend surge rates or special packages around Monday demand.
4. Optimize off-peak marketing discounts for weekdays and lower-demand watercrafts.
5. Monitor hourly rate per boat to optimize rental duration tier pricing.

---

## 🛠️ Tech Stack & Libraries

- **Language:** Python 3.10+
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Notebook Environment:** Jupyter Notebook / VS Code

---

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/fusionistfaez/boat-club-fleet-rentals.git
cd boat-club-fleet-rentals
```

### 2. Set Up Environment & Install Dependencies
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run Notebook
```bash
jupyter notebook boat_club_fleet_rentals.ipynb
```

---

## 👤 Author

**Muhammad Faez Salman** — [@fusionistfaez](https://github.com/fusionistfaez)
