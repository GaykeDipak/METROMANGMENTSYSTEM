# Metro Management System (SQL Project)

A relational database system designed to manage metro operations including stations, trains, routes, passengers, ticketing, and payments.

---

## 📌 Project Overview
The **Metro Management System** database is designed using MySQL to handle day-to-day operations of an urban metro transit network. It provides a structured schema and SQL scripts for:
- Managing metro stations, train schedules, capacities, and transit routes.
- Storing passenger details with validation and constraints.
- Issuing tickets and processing payment transactions across multiple payment modes (UPI, Cash, GPay, BhimPay).
- Tracking transaction history via audit triggers.
- Analyzing transit metrics through queries, views, stored procedures, and custom functions.

---

## 🗄️ Database Schema & Entities

### 1. `STATION`
Stores details of metro stations within the city network.
- `STATION_ID` (INT, Primary Key, Auto-increment)
- `STATION_NAME` (VARCHAR(100), Not Null)
- `CITY` (VARCHAR(100), Not Null)

### 2. `TRAIN`
Stores metro train fleet details and specifications.
- `TRAIN_ID` (INT, Primary Key)
- `TRAIN_NAME` (VARCHAR(100))
- `TRAIN_CAPACITY` (INT, Not Null)
- `TRAIN_TYPE` (VARCHAR(100)) — *AC / NON-AC*

### 3. `ROUTE`
Maps routes between source and destination stations.
- `ROUTE_ID` (INT, Primary Key)
- `ROUTE_NAME` (VARCHAR(100), Not Null)
- `SOURCE_STATION_ID` (INT, Foreign Key -> `STATION.STATION_ID`)
- `DESTINATION_STATION_ID` (INT, Foreign Key -> `STATION.STATION_ID`)

### 4. `PASSENGER`
Stores registered passenger profiles and contact records.
- `PASSENGER_ID` (INT, Primary Key, Auto-increment)
- `PASSENGER_NAME` (VARCHAR(100), Not Null)
- `AGE` (INT, Not Null)
- `GENDER` (VARCHAR(100))
- `PHONE` (VARCHAR(50), Unique)

### 5. `TICKET`
Maintains booked journey tickets, fare details, and travel dates.
- `TICKET_ID` (INT, Primary Key, Auto-increment)
- `PASSENGER_ID` (INT, Foreign Key -> `PASSENGER.PASSENGER_ID`)
- `TRAIN_ID` (INT, Foreign Key -> `TRAIN.TRAIN_ID`)
- `SOURCE_STATION_ID` (INT, Foreign Key -> `STATION.STATION_ID`)
- `DESTINATION_STATION_ID` (INT, Foreign Key -> `STATION.STATION_ID`)
- `JOURNEY_DATE` (DATE)
- `FARE` (DECIMAL(10,2))

### 6. `PAYMENT`
Records payment transactions for booked tickets.
- `PAYMENT_ID` (INT, Primary Key, Auto-increment)
- `TICKET_ID` (INT, Foreign Key -> `TICKET.TICKET_ID`)
- `PAYMENT_DATE` (DATE)
- `AMOUNT` (DECIMAL(10,2), Not Null)
- `PAYMENT_MODE` (VARCHAR(50)) — *UPI, CASH, GPAY, BHIMPAY*
- `PAYMENT_STATUS` (VARCHAR(50)) — *SUCCESS, UNSUCCESS*

### 7. `PAYMENT_LOG` (Audit Table)
Audit log automatically updated by triggers when a payment is processed.
- `LOG_ID` (INT, Primary Key, Auto-increment)
- `MESSAGE` (VARCHAR(50))

---

## ⚡ Advanced Database Features Implemented

1. **Joins & Analytical Queries**:
   - `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` across passengers, tickets, trains, and routes.
   - Aggregate statistics: `SUM()`, `AVG()`, `MIN()`, `MAX()`, `COUNT()`.
   - `GROUP BY` and `ORDER BY` operations for passenger demographics and train capacity analysis.

2. **Database View (`PASSENGER_DETATILS`)**:
   - Simplifies passenger journey and train information retrieval into a unified view.

3. **Stored Procedure (`GETPASSENGER`)**:
   - Reusable routine to fetch all passenger records quickly.

4. **User-Defined Function (`DOUBLEDOUBLE`)**:
   - Custom scalar function calculating numeric multiples for fare computation.

5. **Triggers (`PAYMENT_TRIGGER`)**:
   - `AFTER INSERT` trigger on `PAYMENT` table that automatically writes log entries into `PAYMENT_LOG`.

---

## 🚀 How to Run the SQL Script

1. Open **MySQL Workbench**, **DBeaver**, or MySQL CLI.
2. Execute the `PROJECT.sql` script:
   ```sql
   SOURCE path/to/PROJECT.sql;
   ```
3. Verify that the database `METRO_MANAGEMENT` and all corresponding tables, views, procedures, and triggers are created.

---

## 👤 Author
- **Dipak Gayke** ([@GaykeDipak](https://github.com/GaykeDipak))
