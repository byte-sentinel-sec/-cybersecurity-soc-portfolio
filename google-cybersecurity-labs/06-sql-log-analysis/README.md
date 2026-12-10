# Apply Filters to SQL Queries — Security Log Analysis

**Course:** Tools of the Trade: Linux and SQL · **Database:** MariaDB
**Skills:** SQL filtering (`AND`, `OR`, `NOT`, `LIKE`), login log analysis, asset segmentation

## Project Description
I investigated a potential security incident by analyzing organizational database records for suspicious behavior. Using MariaDB SQL syntax, I applied filtering techniques with the `AND`, `OR`, `NOT`, and `LIKE` operators to isolate specific subsets of data from the `log_in_attempts` and `employees` tables. This analysis identified unauthorized after-hours login attempts, narrowed activity to specific dates and regions, and isolated machines that needed security updates.

---

## 1. Retrieve After-Hours Failed Login Attempts
To investigate a potential insider threat or external brute-force attempt after business hours, the `log_in_attempts` table was filtered by time and status. The `WHERE` clause uses the greater-than operator (`>`) to isolate events after `18:00`, combined with `AND` to return only failed attempts (`success` = `0` / `FALSE`).

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = FALSE;
```

![After-hours failed logins](./images/01-after-hours-failed-logins.png)

## 2. Retrieve Login Attempts on Specific Dates
Following a confirmed security anomaly on **May 9, 2022**, the search window was expanded to include the previous day to check for preparatory reconnaissance activity. Because each side of an `OR` is evaluated as a separate condition, the `login_date` column is referenced twice so records matching either date are returned.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```

![Login attempts on specific dates](./images/02-specific-dates.png)

## 3. Retrieve Login Attempts Outside of Mexico
The threat intelligence team confirmed the malicious activity did not originate from the organization's Mexico offices. Because of inconsistent data formatting, Mexico appears as both `MEX` and `MEXICO`. The `LIKE` operator with the `%` wildcard (`'MEX%'`) matches both, and `NOT` excludes them, isolating all other traffic for review.

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

![Login attempts outside Mexico](./images/03-outside-mexico.png)

## 4. Retrieve Employees in Marketing (East Building)
To coordinate security updates for a specific set of workstations, employee records were filtered by department and location. `AND` enforces both conditions: the `Marketing` department and any office matching `East%`.

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

![Marketing employees in East building](./images/04-marketing-east.png)

**Result:** 7 rows returned.

## 5. Retrieve Employees in Finance or Sales
A security configuration change was required for all personnel in the Finance and Sales teams. `OR` links the two conditions so an employee matching either department is included.

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

![Finance or Sales employees](./images/05-finance-or-sales.png)

## 6. Retrieve All Employees Not in IT
After a rolling patch deployment, a compliance report was needed to identify staff who had not yet received a critical update. Because the Information Technology department was already patched, `NOT` excludes it.

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

![Employees not in IT](./images/06-not-it.png)

---

## Summary
Navigating large security datasets requires precise queries that cut noise and surface actionable data. With these queries I audited access logs, identified anomalous authentication timing, tracked geographic activity despite inconsistent data formats, and segmented corporate assets for remediation. These SQL filtering skills translate directly to faster triage during security incidents.

[← Back to labs](../README.md)
