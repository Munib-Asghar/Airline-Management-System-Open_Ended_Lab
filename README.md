# Airline-Management-System-Lab

**Student:** Muhammad Munib Asghar
**Course:** Information and Communication Technology / Spreadsheet Lab (Open-Ended Lab, 20 marks)
**GitHub repository:** https://github.com/Munib-Asghar/Airline-Management-System-Lab

## About this project

An Excel analysis of an airline's flights, bookings and expenses, written as a junior data analyst. The workbook turns the raw data into formulas, charts and recommendations for management.

## Files

| File | Description |
|---|---|
| `Airline-Management-System-Lab.xlsx` | Completed workbook |
| `README.md` | This file |

## Workbook sheets

| Sheet | Contents |
|---|---|
| Flights, Bookings, Expenses | The three original data sheets (formatted, filtered, heading row frozen). Flights has four extra calculated columns: load factor, estimated revenue, total expenses and operating result. |
| Analysis | Formula-based calculations: passengers, capacity, load factor, revenue, booking value by payment status, expenses by category, operating result, route/aircraft/class/channel comparisons, key findings, data quality checks and assumptions. |
| Charts | Four charts with a short interpretation under each. |
| Report | Data preparation notes, main findings and three recommendations. |

## Key results

- Total passengers: 3,830; load factor on operated flights: 82.7%
- Estimated flight revenue: PKR 103,892,600; total expenses: PKR 99,061,400; estimated operating result: PKR 4,831,200
- Busiest route: LHE-KHI (671 passengers); highest load factor: flight FL103 (98.9%)
- Most common booking channel: Mobile App; largest expense category: Fuel (58.9% of expenses)
- Concerns: 3 of 32 flights cancelled, four routes are loss-making (PEW-KHI, KHI-PEW, UET-KHI, KHI-UET), and 14 bookings have pending payment

## How cancelled flights and unpaid or refunded bookings are handled

- Cancelled flights are kept in the data with 0 passengers and 0 estimated revenue. Their seats are left out of the operated-seat capacity used for load factor, but their costs stay in total expenses.
- Delayed flights count as operated flights.
- Pending and refunded bookings are kept and reported separately by payment status. Refunded amounts are not counted as income, and pending amounts are shown as money still to collect.

The full list of assumptions is in section 10 of the Analysis sheet.

## Dataset note

The lab brief refers to an attached workbook, but no dataset was supplied. The three sheets are therefore a sample dataset created with the columns described in the brief. All airline data (flights, passengers, amounts) is fictional and used only for this lab.
