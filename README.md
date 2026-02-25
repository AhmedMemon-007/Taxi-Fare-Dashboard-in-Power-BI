# 🚖 Taxi Fare Dashboard -- Power BI Project

## 📌 Project Overview

The Taxi Fare Dashboard is an interactive Power BI report built to
analyze ride booking data and generate meaningful business insights.

This project focuses on: - Revenue analysis - Ride volume trends - Fare
and distance patterns - Peak booking hours - Location-based insights

The dashboard is built using Power BI Desktop and powered by a CSV
dataset (rideBookings.csv).

------------------------------------------------------------------------

## 📂 Project Files

Taxi-Fare-Dashboard/ │ ├── Taxi Fare Dashboard.pbix \# Power BI report
file ├── rideBookings.csv \# Dataset used for analysis └── README.md \#
Project documentation

------------------------------------------------------------------------

## 📊 Dataset Description

File Name: rideBookings.csv

The dataset contains ride-level booking information, including: - Ride
ID - Pickup location - Drop-off location - Booking date & time - Fare
amount - Distance traveled - Payment type

------------------------------------------------------------------------

## 🛠 Tools & Technologies Used

-   Power BI Desktop
-   DAX (Data Analysis Expressions)
-   Power Query Editor
-   CSV Data Source

------------------------------------------------------------------------

## 📈 Dashboard Features

### Key Performance Indicators (KPIs)

-   Total Revenue
-   Total Rides
-   Average Fare
-   Average Distance

### Time-Based Analysis

-   Ride trends by day/month
-   Peak booking hours
-   Revenue trends over time

### Fare & Distance Insights

-   Fare distribution
-   Distance vs Fare relationship
-   Revenue breakdown by category

### Location Analysis

-   Most popular pickup locations
-   Most frequent drop-off locations

### Interactive Filters

-   Date slicers
-   Location filters
-   Payment type filters

------------------------------------------------------------------------

## 🔄 Data Preparation Process

1.  Imported rideBookings.csv into Power BI.
2.  Cleaned and transformed data using Power Query:
    -   Fixed data types
    -   Removed null values
    -   Handled duplicates
3.  Created calculated columns and measures using DAX.
4.  Built interactive visuals and KPI cards.

------------------------------------------------------------------------

## 🧮 Sample DAX Measures

``` dax
Total Revenue = SUM(rideBookings[fare_amount])

Total Rides = COUNT(rideBookings[ride_id])

Average Fare = AVERAGE(rideBookings[fare_amount])

Average Distance = AVERAGE(rideBookings[distance])
```

------------------------------------------------------------------------

## ▶️ How to Run This Project

1.  Download or clone this repository.
2.  Open Taxi Fare Dashboard.pbix using Power BI Desktop.
3.  If required, update the data source path:
    -   Go to Transform Data → Data Source Settings
    -   Reconnect to rideBookings.csv
4.  Click Refresh to load data.

------------------------------------------------------------------------

## 🚀 Future Improvements

-   Add predictive fare forecasting.
-   Deploy to Power BI Service.
-   Integrate real-time ride data.
-   Add customer segmentation dashboard.

------------------------------------------------------------------------

## 👤 Author

Your Name\
Data Analyst \| Power BI Developer

------------------------------------------------------------------------

## 📄 License

This project is created for educational and portfolio purposes.
