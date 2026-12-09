# Apply filters to SQL queries

## Project description

My organization is working to keep its systems secure. My role is to help keep the system safe, look into possible security issues, and update employee computers as needed. The steps below show how I used SQL filters to complete those security-related tasks.

## Retrieve after hours failed login attempts

There was a possible security incident after business hours, meaning after 18:00. All failed login attempts from after hours need to be investigated.

The following SQL query shows how I filtered for failed login attempts that occurred after business hours.

![After hours failed login attempts](screenshots/01-after-hours-failed-logins.png)

The screenshot shows my query first, followed by the output. This query finds failed login attempts that occurred after 18:00. I started by selecting all columns from the `log_in_attempts` table. Then I used a `WHERE` clause with the `AND` operator so the results include only login attempts that happened after 18:00 and were unsuccessful. The first condition, `login_time > '18:00'`, selects logins after 18:00. The second condition, `success = 0`, selects the failed login attempts. In this database, 0 means the login was not successful.

## Retrieve login attempts on specific dates

A suspicious event occurred on 2022-05-09. Login activity from that day, and from the day before it, needs to be investigated.

The following SQL query shows how I filtered for login attempts that occurred on those specific dates.

![Login attempts on specific dates](screenshots/02-login-attempts-specific-dates.png)

The screenshot shows my query, followed by part of the output. This query returns login attempts that occurred on 2022-05-09 or 2022-05-08. I started by selecting all columns from the `log_in_attempts` table. Then I used a `WHERE` clause with the `OR` operator so a row is returned when it matches either date. The first condition, `login_date = '2022-05-09'`, selects logins on 2022-05-09. The second condition, `login_date = '2022-05-08'`, selects logins on 2022-05-08.

## Retrieve login attempts outside of Mexico

After reviewing the organization's login data, I found that login attempts from outside Mexico should be investigated.

The following SQL query shows how I filtered for login attempts that occurred outside of Mexico.

![Login attempts outside of Mexico](screenshots/03-login-attempts-outside-mexico.png)

The screenshot shows my query, followed by part of the output. This query returns login attempts from countries other than Mexico. I started by selecting all columns from the `log_in_attempts` table. Then I used a `WHERE` clause with `NOT` to exclude Mexico. I used `LIKE` with the pattern `MEX%` because the country column stores Mexico as both MEX and MEXICO. The percentage sign (`%`) is a wildcard that matches any number of characters after MEX.

## Retrieve employees in Marketing

My team wants to update the computers for certain employees in the Marketing department. To do that, I need to find which employee machines should be updated.

The following SQL query shows how I filtered for employee machines in the Marketing department in the East building.

![Employees in Marketing in the East building](screenshots/04-employees-marketing-east.png)

The screenshot shows my query, followed by the output. This query returns employees who are in the Marketing department and work in the East building. I started by selecting all columns from the `employees` table. Then I used a `WHERE` clause with `AND` so both conditions have to be true. The first condition, `department = 'Marketing'`, selects employees in Marketing. The second condition, `office LIKE 'East%'`, selects offices in the East building, because the office column combines the building name with an office number.

## Retrieve employees in Finance or Sales

The machines for employees in the Finance and Sales departments also need to be updated. A different security update is needed for those two departments, so I have to get information only on employees in Finance or Sales.

The following SQL query shows how I filtered for employee machines in the Finance or Sales departments.

![Employees in Finance or Sales](screenshots/05-employees-finance-or-sales.png)

The screenshot shows my query, followed by part of the output. This query returns employees in the Finance or Sales departments. I started by selecting all columns from the `employees` table. Then I used a `WHERE` clause with `OR` so an employee is included if they are in either department. I used `OR` instead of `AND` because `AND` would require one employee to belong to both departments. The first condition, `department = 'Finance'`, selects Finance employees. The second condition, `department = 'Sales'`, selects Sales employees.

## Retrieve all employees not in IT

My team needs to make one more security update for employees who are not in the Information Technology department. Before that update, I have to get information on those employees.

The following SQL query shows how I filtered for employee machines belonging to employees who are not in the Information Technology department.

![Employees not in Information Technology](screenshots/06-employees-not-in-it.png)

The screenshot shows my query, followed by part of the output. This query returns all employees who are not in the Information Technology department. I started by selecting all columns from the `employees` table. Then I used a `WHERE` clause with `NOT` to exclude that department. The condition `NOT department = 'Information Technology'` removes Information Technology employees and keeps everyone else.

## Summary

I applied filters to SQL queries to get specific information about login attempts and employee machines. I used two tables, `log_in_attempts` and `employees`. I used the `AND`, `OR`, and `NOT` operators to narrow each result to the records needed for the task. I also used `LIKE` and the percentage sign (`%`) wildcard to match patterns, such as country names that start with MEX and offices that start with East.
