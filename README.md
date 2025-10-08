# SQL and Tableau Employee Analysis

Objective:
- I will analyze historical employee data to uncover trends in hiring, management roles, and salary distribution by gender over time. SQL is used for data querying, and Tableau for visual storytelling with an interactive dashboards.

Data Source:
- `employees.sql` (93.4 MB)  
- A fictional employee dataset containing employee, salary, department, and manager records from 1985 to 2002

Tools Used:
- **SQL (MySQL)** – for querying and data preparation  
- **Tableau Public** – for building an interactive dashboards and visual analysis
--- 

### Task 1: How many workers were hired by the company in a given year by gender?
```sql
SELECT YEAR(d.from_date) AS calendar_year, e.gender, COUNT(e.emp_no) AS num_of_empoyees FROM t_employees e 
JOIN t_dept_emp d 
ON e.emp_no = d.emp_no
GROUP BY calendar_year, e.gender
HAVING calendar_year >= 1990;
```

- This task focused on analyzing how many employees were hired each year, separated by gender.
- The SQL query extracted the hiring year using the YEAR() function on the from_date column in the t_department_employees table, and named this field calendar_year.
- The query also selected the gender column from the t_employees table and used the COUNT() function to calculate the number of employees hired each year.
- The necessary data was obtained by joining t_employees and t_department_employees on the emp_no field, using table aliases for clarity.
- The results were grouped by calendar year and gender, and filtered to include only years from 1990 onwards using a HAVING clause.
- The SQL output was verified to contain one contract per employee, ensuring accurate hiring counts.
- This data was exported to a CSV file and imported into Tableau for visualization.
- A bar chart was created in Tableau showing total hires per year by gender, with color distinguishing male and female hires.
- Labels were added to display both the count and the male-to-female hiring ratio on each bar.


---

### Task 2: Active male employees vs active female employees for each year?
```sql
SELECT  
	d.dept_name,
	ee.gender,
	dm.emp_no,
	dm.from_date,
	dm.to_date,
	e.calendar_year,
	CASE
		WHEN YEAR(dm.to_date) >= e.calendar_year AND YEAR(dm.from_date) <= e.calendar_year THEN 1
		ELSE 0
	END AS active
FROM 
	(SELECT 
		YEAR(hire_date) AS calendar_year
    FROM t_employees
	GROUP BY calendar_year) e
		CROSS JOIN
t_dept_manager dm
	JOIN
t_departments d ON dm.dept_no = d.dept_no
	JOIN 
t_employees ee ON dm.emp_no = ee.emp_no
ORDER BY dm.emp_no, calendar_year;
```

- This task aimed to compare the number of active male and female employees over time.
- A SQL query was written to calculate active status for each employee in each calendar year using a CASE WHEN statement.
- The active field was set to 1 if the employee's contract start year was before the calendar year and the end year was after it; otherwise, it was set to 0.
- The necessary data was retrieved by joining multiple tables, including employees, departments, and department managers, through a subquery that ensured only valid calendar years were included.
- The final SQL output included department name, gender, employee number, contract dates, calendar year, and active status, and was ordered by employee number and year.
- This dataset was exported as a CSV and loaded into Tableau for visualization.
- An area chart was created to show the number of active employees by gender for each year.
- A department filter was added to allow users to view trends across all departments or isolate specific ones.

---

### Task 3: Average employee salary by gender over time?
```sql
SELECT  e.gender,
		d.dept_name, 
        ROUND(AVG(s.salary), 2) AS salary, YEAR(s.from_date) AS calendar_year
FROM 
	t_salaries s
		JOIN 
	t_employees e ON s.emp_no = e.emp_no
		JOIN 
	t_dept_emp de ON de.emp_no = e.emp_no
		JOIN
	t_departments d ON d.dept_no = de.dept_no
GROUP BY d.dept_no, e.gender, calendar_year
HAVING calendar_year <= 2002
ORDER BY d.dept_no;
```
- This task focused on visualizing the average salary of employees across different years, broken down by gender.
- A line chart was created in Tableau, with calendar year on the x-axis and average salary on the y-axis.
- The salary field was aggregated using the average function to ensure alignment with the SQL results.
- Gender was applied to both the color and detail marks to visually separate male and female salary trends.
- A department name filter was added to allow users to view data for specific departments or all departments at once.
- The final chart was verified against SQL output to confirm that the average salary values matched correctly.

---

### Final Tableau Dashboard

![Tableau Dashboard](https://github.com/philoooo/SQL-and-Tableau/blob/main/Dashboard%201.png)










