# 📊 AdventureWorks HR & Sales Analytics — Power BI Project

## 📖 Overview

An interactive Power BI report built with the AdventureWorks sample dataset. The report combines sales and HR data to track sales trends, compare salesperson performance, and monitor headcount, work hours, and employee leave.

## 🎯 Objectives

- Compare sales across years and against sales targets.
- Analyze orders, commissions, and bonuses by salesperson.
- Track workforce metrics such as headcount, salary, work hours, and leave.
- Control access to report data using row-level security (RLS).

## 🧰 Tools Used

- **Power BI Desktop** — Data modeling, interactive report design, and row-level security
- **DAX** — Sales, workforce, and time intelligence measures

## 🛠️ Data Modeling

The model connects sales orders and salesperson records with employee profiles, departments, and department history. A dedicated date table supports year-based filtering and time intelligence calculations.

## 📐 Key DAX Measures

- Year-to-date sales and prior-year sales
- Profit, total orders, and sales target attainment
- Total commissions and bonuses
- Employee headcount and average sick leave hours
- Monthly salary and work hours

## 🔐 Row-Level Security

Configured roles for Sales Manager, VP, HR, and Employee to control which records each audience can view.

## 📸 Full Project

### Report Home

The landing page introduces the portal and links to the Overview and Performance pages.

<img width="1327" height="740" alt="Screenshot 2026-07-19 151553" src="https://github.com/user-attachments/assets/8b810d3a-f274-47dd-86d4-f3c39ec2378c" />

### Overview 1 — Sales KPIs

A summary of sales, profit, targets, headcount, orders, commissions, and bonuses.

<img width="1304" height="737" alt="Screenshot 2026-07-18 193056" src="https://github.com/user-attachments/assets/360b25f0-1f73-4d02-9187-f7d7b7102bd7" />

### Overview 2 — Sales Trends & Employee Leave

Yearly sales trends alongside vacation and sick leave metrics, with a weekday and weekend filter.

<img width="1304" height="737" alt="Screenshot 2026-07-18 193056" src="https://github.com/user-attachments/assets/4af3b672-f87d-45e6-91dd-019b14c4fc7f" />

### Overview 3 — Workforce & Orders

Monthly salary and work hours alongside order counts by employee and a breakdown by order value category.

<img width="1302" height="732" alt="Screenshot 2026-07-18 193135" src="https://github.com/user-attachments/assets/ea4be014-a306-4a0c-b97d-52de806c9db2" />

### Salesperson Performance

Compare sales, targets, orders, commissions, and bonuses by salesperson. Filter the results by year, weekday or weekend, and order value category.

<img width="1302" height="732" alt="Screenshot 2026-07-18 193135" src="https://github.com/user-attachments/assets/8a0bfd4e-ae51-47d4-bb66-25234953cbf3" />

### Data Model

<img width="1261" height="720" alt="Screenshot 2026-07-18 193245" src="https://github.com/user-attachments/assets/b2d4b94d-a5bf-43e5-b247-ad54d0d9c198" />
