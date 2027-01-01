# City Metro Transit System — SQL Insight Report

A year-end SQL portfolio project walking through **34 operational scenarios** across six teams (Ticket Counter, Revenue Desk, Calendar, Fleet Office, Help Desk, and Year-End Review) in **MySQL**, paired with an EER diagram, SQL script, and 18-page report.

## Dataset & Scope
- **Trains:** 20
- **Stations:** 25
- **Registered Passengers:** 465 (448 with bookings)
- **Ticket Bookings:** 1,490 (1 April – 20 July 2026; report framed as 31 December 2026)
- **Methodology:** Test inserts/deletes were rolled back during verification so insights reflect the original dataset; result tables in the PDF show initial rows only.

## Entity-Relationship (EER) Diagram
![City Metro EER Diagram](https://github.com/SubhashreeSS/City-Metro-Transit-System/blob/ace50b966e09f161ed154098fb351b2b0846d891/Train%20Data%20Schema.png)

- **Trains** (`train_id` PK) `1 ──<` **TicketBookings** (`train_id` FK)
- **Stations** (`station_id` PK) `1 ──<` **TicketBookings** (`boarding_station_id` FK, `destination_station_id` FK)
- **Passengers** (`passenger_id` PK) `1 ──<` **TicketBookings** (`passenger_id` FK)

## Repository Contents
- `sql/metro_transit_scenarios_34.sql` — Queries, constraints, views, transaction checks, and indexes for Scenarios 1–34.
- `docs/Metro_Transit_Scenario_Report.pdf` — 18-page scenario report with SQL, outputs, and takeaways.
- `assets/eer-diagram.png` — Database schema diagram.

## Key SQL Concepts Covered
- **Integrity & Constraints:** `FOREIGN KEY`, `UNIQUE`, `DEFAULT`, `CHECK` (`age >= 5`)
- **Aggregations, Dates & Joins:** `COUNT`, `AVG`, `SUM`, `UPPER`, `LENGTH`, `MONTH`/`YEAR`/`DAYNAME`/`DATEDIFF`/`DATE_ADD`, `INNER JOIN`, `LEFT JOIN`, `GROUP BY`, `HAVING`
- **CTEs, Views & Window Functions:** `WITH`, `CREATE VIEW`, `DENSE_RANK()`, `LAG()`, `LEAD()`, moving `SUM() OVER (... ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)`
- **Transactions & Indexing:** `START TRANSACTION` / `ROLLBACK`, `CREATE INDEX`, `SHOW INDEX`

## Executive Findings & Notes
- **Pricing & demand:** **290 of 1,490 bookings (19.5%)** are Premium, averaging **99.07** vs **97.80** for General (~1.3% difference overall).
- **Route concentration:** **Lines 3 and 5** carry **965 bookings (64.8%)**, and **19 of 20 trains** exceed 60 bookings (**Purple Line Local** and **Teal Line Express** lead at 84 each).
- **Stations & fare bands:** All 25 stations have boardings, with **Old Fort** leading fare totals (**7,235.30**). Across bookings, **High Fare** is **48.1%** (717), **Medium Fare** is **30.8%** (459), and **Low Fare** is **21.1%** (314); **Friday** is the quietest day.
- **Query & schema caveats:** Scenario 22 highlights a CTE alias bug (`ERROR 1054`) to fix before rewarding frequent riders, and `CURDATE()`-based age checks depend on the run date.
