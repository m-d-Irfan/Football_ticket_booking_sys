# Football Ticket Booking System - Database Design & SQL Queries

Welcome to the **Football Ticket Booking System** database design and SQL project. This system is designed to manage football fan registrations, match fixture details, ticket inventories, and booking transactions.

---

## 1. Database Schema Design

The system is designed with three core tables: **Users**, **Matches**, and **Bookings**. Below is the detailed breakdown of the fields, types, and constraints applied to enforce data integrity.

### 1.1 Users Table
This table tracks all administrative staff and customers who use the platform.

| **Field Name** | **Data Type** | **Constraints** | **Description** |
| :--- | :--- | :--- | :--- |
| `user_id` | `INT` | `PRIMARY KEY` | Unique identifier for each registered user. |
| `full_name` | `VARCHAR(100)` | `NOT NULL` | First and last name of the user. |
| `email` | `VARCHAR(100)` | `UNIQUE`, `NOT NULL` | The user's email address used for login. |
| `role` | `VARCHAR(20)` | `NOT NULL`, `CHECK(role IN ('Ticket Manager', 'Football Fan'))` | Defines access permissions. |
| `phone_number` | `VARCHAR(20)` | None (Nullable) | Contact mobile number of the fan. |

### 1.2 Matches Table
This table catalogs the tournament events, stadium logistics, and baseline ticket pricing.

| **Field Name** | **Data Type** | **Constraints** | **Description** |
| :--- | :--- | :--- | :--- |
| `match_id` | `INT` | `PRIMARY KEY` | Unique identifier for each football match. |
| `fixture` | `VARCHAR(255)` | `NOT NULL` | Competing teams (e.g., *Real Madrid vs Barcelona*). |
| `tournament_category`| `VARCHAR(100)` | `NOT NULL` | Tournament/league name (e.g., *Champions League*). |
| `base_ticket_price` | `NUMERIC(10, 2)` | `NOT NULL`, `CHECK(base_ticket_price >= 0)` | Base price for a single standard entry seat. |
| `match_status` | `VARCHAR(50)` | `NOT NULL`, `CHECK(match_status IN ('Available', 'Selling Fast', 'Sold Out', 'Postponed'))` | Current ticket availability state. |

### 1.3 Bookings Table
This transactional table records individual ticket purchases by linking users to their chosen matches.

| **Field Name** | **Data Type** | **Constraints** | **Description** |
| :--- | :--- | :--- | :--- |
| `booking_id` | `INT` | `PRIMARY KEY` | Unique transaction number for the ticket purchase. |
| `user_id` | `INT` | `FOREIGN KEY REFERENCES Users(user_id) ON DELETE CASCADE` | Links the booking directly to the purchasing user. |
| `match_id` | `INT` | `FOREIGN KEY REFERENCES Matches(match_id) ON DELETE CASCADE` | Links the booking directly to the specific match. |
| `seat_number` | `VARCHAR(50)` | None (Nullable) | Allocated seat identifier in the stadium (e.g., `A-12`). |
| `payment_status` | `VARCHAR(50)` | `CHECK(payment_status IN ('Pending', 'Confirmed', 'Cancelled', 'Refunded'))` | Tracks financial resolution. |
| `total_cost` | `NUMERIC(10, 2)` | `NOT NULL`, `CHECK(total_cost >= 0)` | Final invoice price (base price * quantity). |

---

## 2. Entity-Relationship Diagram (ERD)

The database schema models the following relationships:
*   **One-to-Many (Users → Bookings):** One User can place many Bookings over time.
*   **Many-to-One (Bookings → Matches):** Many Bookings can belong to a single match.
*   **One-to-One (Logical Relationship):** Each row in the bookings table uniquely mapping a user to a match for a specific seat.

### Mermaid ERD Visualization
Below is the ERD representation with primary/foreign keys and constraint notations:

```mermaid
erDiagram
    Users ||--o{ Bookings : "places"
    Matches ||--o{ Bookings : "has"
    
    Users {
        int user_id PK
        varchar full_name NOT_NULL
        varchar email UNIQUE-NOT_NULL
        varchar role CHECK-NOT_NULL
        varchar phone_number NULL
    }
    
    Matches {
        int match_id PK
        varchar fixture NOT_NULL
        varchar tournament_category NOT_NULL
        numeric base_ticket_price CHECK-NOT_NULL
        varchar match_status CHECK-NOT_NULL
    }
    
    Bookings {
        int booking_id PK
        int user_id FK
        int match_id FK
        varchar seat_number NULL
        varchar payment_status CHECK-NULL
        numeric total_cost CHECK-NOT_NULL
    }
```

---

## 3. Seeding Sample Data

### 3.1 Users Data
| `user_id` | `full_name` | `email` | `role` | `phone_number` |
| --- | --- | --- | --- | --- |
| 1 | Tanvir Rahman | tanvir@mail.com | Football Fan | +8801711111111 |
| 2 | Asif Haque | asif@mail.com | Football Fan | +8801722222222 |
| 3 | Sajjad Rahman | sajjad@mail.com | Ticket Manager | +8801733333333 |
| 4 | Jannat Ara | jannat@mail.com | Football Fan | NULL |

### 3.2 Matches Data
| `match_id` | `fixture` | `tournament_category` | `base_ticket_price` | `match_status` |
| --- | --- | --- | --- | --- |
| 101 | Real Madrid vs Barcelona | Champions League | 150.00 | Available |
| 102 | Man City vs Liverpool | Premier League | 120.00 | Selling Fast |
| 103 | Bayern Munich vs PSG | Champions League | 130.00 | Available |
| 104 | AC Milan vs Inter Milan | Serie A | 90.00 | Sold Out |
| 105 | Juventus vs Roma | Serie A | 80.00 | Available |

### 3.3 Bookings Data
| `booking_id` | `user_id` | `match_id` | `seat_number` | `payment_status` | `total_cost` |
| --- | --- | --- | --- | --- | --- |
| 501 | 1 | 101 | A-12 | Confirmed | 150.00 |
| 502 | 1 | 102 | B-04 | Confirmed | 120.00 |
| 503 | 2 | 101 | A-13 | Confirmed | 150.00 |
| 504 | 2 | 101 | NULL | NULL | 150.00 |
| 505 | 3 | 102 | C-20 | Pending | 120.00 |

---

## 4. SQL Queries & Requirements Analysis

The `QUERY.sql` file contains the queries answering the seven database requirements:

### **Query 1: Available Champions League Matches**
*   **Objective:** Retrieve all upcoming football matches belonging to the 'Champions League' where the match status is 'Available'.
*   **SQL Statement:**
    ```sql
    SELECT match_id, fixture, base_ticket_price
    FROM Matches
    WHERE tournament_category = 'Champions League'
      AND match_status = 'Available';
    ```

### **Query 2: Case-Insensitive User Search**
*   **Objective:** Search for all users whose full names start with 'Tanvir' or contain 'Haque' (case-insensitive).
*   **SQL Statement:**
    ```sql
    SELECT user_id, full_name, email
    FROM Users
    WHERE full_name ILIKE 'Tanvir%'
       OR full_name ILIKE '%Haque%';
    ```

### **Query 3: Handle NULL Payment Status**
*   **Objective:** Retrieve all booking records where the payment status is missing (`NULL`), replacing the empty result with the text `'Action Required'`.
*   **SQL Statement:**
    ```sql
    SELECT booking_id, user_id, match_id,
           COALESCE(payment_status, 'Action Required') AS systematic_status
    FROM Bookings
    WHERE payment_status IS NULL;
    ```

### **Query 4: Join Bookings, Users, and Matches**
*   **Objective:** Retrieve match booking details along with the User's full name and the scheduled Match fixture teams.
*   **SQL Statement:**
    ```sql
    SELECT b.booking_id, u.full_name, m.fixture, b.total_cost
    FROM Bookings b
    INNER JOIN Users u ON b.user_id = u.user_id
    INNER JOIN Matches m ON b.match_id = m.match_id;
    ```

### **Query 5: Comprehensive User Bookings List**
*   **Objective:** Display a comprehensive list of all users and their booking IDs, ensuring that fans who have never bought a ticket are still listed.
*   **SQL Statement:**
    ```sql
    SELECT u.user_id, u.full_name, b.booking_id
    FROM Users u
    LEFT JOIN Bookings b ON u.user_id = b.user_id;
    ```

### **Query 6: Filter Bookings Above Average Cost**
*   **Objective:** Find all ticket bookings where the total cost is strictly higher than the average cost of all ticket bookings.
*   **SQL Statement:**
    ```sql
    SELECT booking_id, match_id, total_cost
    FROM Bookings
    WHERE total_cost > (SELECT AVG(total_cost) FROM Bookings);
    ```

### **Query 7: Premium Matches Paging & Sorting**
*   **Objective:** Retrieve the top 2 most expensive matches sorted by base ticket price, skipping the absolute highest premium match.
*   **SQL Statement:**
    ```sql
    SELECT match_id, fixture, base_ticket_price
    FROM Matches
    ORDER BY base_ticket_price DESC
    LIMIT 2 OFFSET 1;
    ```
