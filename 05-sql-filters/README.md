# Applying filters to SQL queries

**Status:** Complete

## Scenario
My organization is working to keep its systems secure. My role is to help keep the system safe, look into possible security issues, and update employee computers as needed.

## What I did
- Queried the `log_in_attempts` table for failed login attempts after 18:00, login attempts on 2022-05-09 or 2022-05-08, and login attempts from outside Mexico.
- Queried the `employees` table for Marketing employees in the East building, employees in Finance or Sales, and employees who are not in Information Technology.
- Used the `AND`, `OR`, and `NOT` operators, plus `LIKE` with the `%` wildcard, to filter each result.

## Results
- After-hours failed logins: `login_time > '18:00' AND success = 0`
- Specific dates: `login_date = '2022-05-09' OR login_date = '2022-05-08'`
- Outside Mexico: `NOT country LIKE 'MEX%'`
- Marketing in the East building: `department = 'Marketing' AND office LIKE 'East%'`
- Finance or Sales: `department = 'Finance' OR department = 'Sales'`
- Not in IT: `NOT department = 'Information Technology'`

## Skills demonstrated
- Filtering SQL queries with `WHERE`
- Combining conditions with `AND`, `OR`, and `NOT`
- Pattern matching with `LIKE` and the `%` wildcard
- Investigating login attempts and identifying employee machines for security updates

## Files
- [Apply filters to SQL queries write-up](Apply-filters-to-SQL-queries.md) ([Word version](Apply-filters-to-SQL-queries.docx))
