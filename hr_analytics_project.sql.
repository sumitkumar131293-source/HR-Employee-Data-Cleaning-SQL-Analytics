
-- =====================================================================
-- PROJECT: HR & EMPLOYEE DATA CLEANING AND ANALYTICS
-- DATABASE: hr_analytics_db
-- =====================================================================

-- ---------------------------------------------------------------------
-- 0. SCHEMA SETUP & RAW DATA INGESTION
-- ---------------------------------------------------------------------
drop table if exists raw_departments;

CREATE TABLE raw_departments (
    dept_id INT,
    dept_name VARCHAR(50),
    location VARCHAR(50),
    annual_budget DECIMAL(12, 2)
);

CREATE TABLE raw_employees (
    emp_id INT,
    emp_name VARCHAR(50),
    job_title VARCHAR(50),
    email VARCHAR(60),
    phone VARCHAR(20),
    manager_id INT,
    hire_date DATE,
    dept_id INT
);
drop table if exists raw_salaries; 
CREATE TABLE raw_salaries (
    emp_id INT,
    base_salary DECIMAL(10, 2),
    bonus DECIMAL(10, 2),
    total_pay DECIMAL(10, 2),
    sales_generated DECIMAL(12, 2)
);

INSERT INTO raw_departments VALUES
(10, '  Engineering  ', 'Bangalore ', 5000000.00),
(20, 'Sales', '  Mumbai', 3500000.00),
(30, 'Marketing  ', 'Delhi  ', 2000000.00),
(40, '  HR ', '  Pune  ', 1200000.00),
(10, '  Engineering  ', 'Bangalore ', 5000000.00),
(50, 'Finance', NULL, NULL);

INSERT INTO raw_employees VALUES
(1, '  Vikram Rathore ', 'VP Engineering', 'vikram@company.com', '9876543210', NULL, '2021-03-15', 10),
(2, 'Neha Sharma  ', '  Engineering Manager', NULL, '9876500001', 1, '2022-01-10', 10),
(3, '  Aarav Verma', 'Senior Developer  ', 'aarav@company.com', NULL, 2, '2023-06-20', 10),
(4, 'Priya Nair', 'Software Developer', NULL, NULL, 2, '2024-08-01', 10),
(5, '  Rohan Mehta  ', 'Sales Director', 'rohan@company.com', '9876500005', NULL, '2021-05-12', 20),
(6, 'Sneha Kapoor', '  Sales Executive ', NULL, '9876500006', 5, '2025-02-14', 20),
(6, 'Sneha Kapoor', '  Sales Executive ', NULL, '9876500006', 5, '2025-02-14', 20),
(7, NULL, 'Sales Executive', NULL, NULL, 5, '2025-09-05', 20),
(8, '  Ananya Roy ', 'Marketing Lead', 'ananya@company.com', NULL, NULL, '2023-09-18', 30),
(9, 'Amit Joshi', 'Content Strategist', NULL, '9876500009', 8, '2026-01-22', 30),
(10, '  Pooja Hegde  ', 'HR Manager', 'pooja@company.com', '9876500010', NULL, '2022-04-10', 40);

INSERT INTO raw_salaries VALUES
(1, 180000.00, 30000.00, NULL, 0.00),
(2, 130000.00, 20000.00, NULL, 150000.00),
(3, 95000.00, 10000.00, NULL, 80000.00),
(4, 70000.00, NULL, NULL, 50000.00),
(5, 160000.00, 35000.00, NULL, 950000.00),
(6, 65000.00, 15000.00, NULL, 420000.00),
(7, 55000.00, NULL, NULL, 310000.00),
(8, 110000.00, 12000.00, NULL, 250000.00),
(9, NULL, 5000.00, NULL, 120000.00),
(10, 90000.00, 8000.00, NULL, NULL),
(10, 90000.00, 8000.00, NULL, NULL);


-- =====================================================================
-- PHASE 1: DEPARTMENTS DATA CLEANING & BUDGET ANALYSIS
-- =====================================================================
select*from raw_departments;
-- 1.1 Check duplicate department records using CTE
select dept_id ,count(*)from raw_departments
group by dept_id
having count(*)>1;

with cte as(
select ctid,dept_id ,dept_name,location,annual_budget,
row_number()over(partition by dept_id ,dept_name,location,annual_budget order by ctid)as
duplicates from raw_departments)
select *from cte where duplicates>1;

         --Department(dept_id) =10 is completely duplicate*****

-- 1.2 Audit NULL counts across all columns in raw_departments
select count(*)-count(dept_id)as dept_id_nulls,count(*)-count(dept_name)as dept_name_nulls,
count(*)-count(location)as locations_nulls,count(*)-count(annual_budget)as annual_budget_nulls from 
raw_departments;

         -- (Found null values in location column and annual_budget column only)*****

-- 1.3 Deduplicate using ctid and trim whitespace (Transaction: BEGIN/COMMIT)
begin;
 with cte as(
 select ctid, dept_id,dept_name,location,annual_budget,
 row_number()over(partition by dept_id,dept_name,location,annual_budget order by ctid)as
 completely_duplicate from raw_departments)
 delete from raw_departments
 where ctid in(select ctid from cte  where completely_duplicate >1);

 update raw_departments
 set dept_name=trim(replace(dept_name,'  ',' ')),
     location=trim(replace(location,'  ',' '));
commit;
          -- Duplicates have been completely deleted, extra whitespace has been trimed****

-- 1.4 Standardize missing locations ('Not Assigned') and budgets (0)
begin;
update raw_departments
set location=coalesce(location,'Not Assigned'),
    annual_budget=coalesce(annual_budget,0);
commit;

         -- Replaced missing (NULL) Location with 'Not Assigned' and missing budgets with (0)****

-- 1.5 Format department label ('HR' -> 'Human Resources') for reporting
select replace(dept_name,'HR','Human Resources') as dept_name from raw_departments;

         -- Replaced 'HR' with 'Human Resources'in the report output****

-- 1.6 Overall department budget summary (Total, Average, Maximum)

select sum(annual_budget)as Total_annual_budget,
round(avg(annual_budget),2)as Avg_annual_budget, 
max(annual_budget)as max_annul_budget from raw_departments;

         -- Calculated overall total,avgerage,and maximum department budgets.****


-- 1.7 Departments exceeding company-wide average budget
with cte  as(
select *,round(avg(annual_budget)over(),2)as avg_annual_budget  from  raw_departments where dept_name is not null)
select * from cte where annual_budget>avg_annual_budget;

         -- Engineering and Sales department exceed the company_wide average annual  budget.****

-- 1.8 Second highest budgeted department
with cte as(
select*,
dense_rank()over(order by annual_budget desc)as ranking from raw_departments where annual_budget is not null)
select* from cte where ranking=2;

         -- Identified Sales as the second highest budgeted department with an annual budget of 3,500,000.****

-- 1.9 Cumulative budget allocation ordered by dept_id
select *,sum(annual_budget)over(order by dept_id ,ctid)as cumulative_budget 
from raw_departments where annual_budget is not null;

         -- Calculated Cumulative annual budget allocation ordered by department ID, 
		 -- reaching a total  of 11,700,000.****

-- 1.10 Department budget tier classification (High / Medium / Low)

select *,
case
when annual_budget is null then 'Not Assigned'
when annual_budget >4500000 then 'High annual budget'
when annual_budget between 3000000 and 4500000 then 'Medium annual budget'
else 'Low annual budget'
end as annual_budget_classification
from raw_departments;
        -- Classified departments into High,Medium,Low budget tier
        -- based on annual budget, labeling null values as 'Not Assigned'.****

		
=====================================================================
-- PHASE 2: EMPLOYEES DATA CLEANING & WORKFORCE ANALYTICS
-- =====================================================================

-- 2.1 Check duplicate employee 

select emp_id ,emp_name,job_title,email,phone,manager_id,hire_date,dept_id,count(*)from raw_employees
group by  emp_id ,emp_name,job_title,email,phone,manager_id,hire_date,dept_id
having count(*)>1;

          -- Employee (emp_id = 6, Sneha Kapoor) is a complete duplicate record.****

-- 2.2 Audit NULL counts across all columns in raw_employees
select count(*)-count(emp_id)as null_emp_id,count(*)-count(emp_name)as null_emp_name,
count(*)-count(job_title)as null_job_title,
count(*)-count(email)as null_email,count(*)-count(phone)as null_phone,count(*)-count(manager_id)as null_manager_id,
count(*)-count(hire_date)as null_hire_date,count(*)-count(dept_id)as null_dept_id from raw_employees;

          -- Found NULL values in emp_name (1), email (6), phone (5), and manager_id (4) columns.****

-- 2.3 Deduplicate using ctid(self-join), trim text fields, and handle NULL names (Transaction)
begin;
delete from raw_employees a
using raw_employees b
 where a.ctid>b.ctid
 and a.emp_id is not distinct from b.emp_id
 and a.emp_name is not distinct from b.emp_name
 and a.job_title is not distinct from b.job_title
 and a.email is not distinct from b.email
 and a.phone is not distinct from b.phone
 and a.manager_id is not distinct from b.manager_id
 and a.hire_date  is not distinct from b.hire_date 
 and a.dept_id is not distinct from b.dept_id;

UPDATE raw_employees
SET 
    emp_name = COALESCE(TRIM(REPLACE(emp_name, '  ', ' ')), 'Unknown Employee'),
    job_title = TRIM(REPLACE(job_title, '  ', ' ')),
    email = TRIM(email),
    phone = TRIM(phone);

COMMIT;
              
            -- Data Cleanup & Deduplication Task:
             -- Executed a safe PostgreSQL transaction script to identify and remove exact duplicate
			 -- employee records from the 'raw_employees' table while retaining the original entries. 
			 -- Used NULL-safe column comparisons (IS NOT DISTINCT FROM) 
			 -- across all employee attributes to ensure data accuracy and integrity without losing valid
			 -- records.***

 -- 2.4 Primary employee contact fallback (Email -> Phone -> 'No Contact Available')
select email,phone,coalesce(email,phone,'No Contact Available') as Primary_emp_contact from raw_employees;

			 -- Primary Contact Fallback Logic:
             -- Used the COALESCE function on the 'raw_employees'
			 -- table to retrieve each employee's primary contact information.
			 -- It selects the email address first, falls back to the
			 -- phone number if the email is NULL, and displays 'No Contact Available'
			 -- when both fields are empty.

-- 2.5 Year-over-year hiring count and recent joiners list (2025-2026)

select extract(year from hire_date) ,count(*)from raw_employees
where extract(year from hire_date) in(2025,2026)
group by extract(year from hire_date)
order by extract(year from hire_date) desc;

			  -- Year-over-Year Hiring Count (2025–2026):
              -- Aggregated annual employee hiring totals from the
			  -- 'raw_employees' table for 2025 and 2026 by extracting the year from hire_date
			  -- and grouping the results in descending chronological order.


-- 2.6 Post-2021 department headcount (filtering departments with > 1 hire)

select dept_id ,count(*) as post_2021_hires  from raw_employees
where  extract(year from hire_date)>2021 
group by dept_id 
having count(*)>1;
            
			-- Post-2021 Department Headcount Analysis:
            -- Queried the 'raw_employees' table to calculate department-wise hiring totals 
			-- for employees who joined after 2021. Grouped the records by department ID and applied 
			-- a HAVING clause to filter for departments with more than one hire.

-- 2.7 Employee-Manager reporting hierarchy (Self-Join)
SELECT 
    e.emp_id AS employee_id,                                
    e.emp_name AS employee_name,                            
    e.job_title AS employee_role,                           
    COALESCE(m.emp_name, 'No Manager (Top Level)') AS manager_name 
FROM raw_employees e
LEFT JOIN raw_employees m 
    ON e.manager_id = m.emp_id                              
ORDER BY manager_name, e.emp_name;                       

	          -- Employee-Manager Reporting Hierarchy (Self-Join):
              -- Performed a LEFT SELF-JOIN on the 'raw_employees'
			  -- table by matching each employee's 'manager_id' to their respective manager's 
			  -- 'emp_id'. Applied COALESCE to label top-level leaders without a manager as 'No Manager 
			  -- '(Top Level)' and sorted the results alphabetically.****

-- 2.8 Direct report headcount per manager
SELECT 
    m.emp_id AS manager_id,
    TRIM(m.emp_name) AS manager_name,
    TRIM(m.job_title) AS manager_role,
    COUNT(e.emp_id) AS direct_reports_count
FROM raw_employees m
LEFT JOIN raw_employees e 
    ON m.emp_id = e.manager_id
GROUP BY 
    m.emp_id, 
    m.emp_name, 
    m.job_title
ORDER BY 
    direct_reports_count DESC, 
    manager_name;

               -- Direct Report Headcount per Manager:
              -- Executed a LEFT SELF-JOIN on the 'raw_employees' 
			  -- table to calculate the total number of direct reports for each manager. 
			  -- Applied TRIM to clean text fields, used COUNT(e.emp_id) with GROUP BY to accurately
			  -- include zero-report counts, and ordered the output by team size descending.*****

-- 2.9 Top 3 longest-tenured employees
select trim(replace(emp_name,'  ',' '))as emp_name,trim(replace(job_title,'  ',' '))as job_title,
age(current_date,hire_date)
,dept_id from raw_employees order by hire_date asc limit 3;

			  -- Top 3 Longest-Tenured Employees:
              -- Queried the 'raw_employees' table to retrieve the top 3 longest-serving employees
			  -- by sorting records in ascending order of 'hire_date' and applying LIMIT 3. 
			  -- Standardized text formatting using TRIM and REPLACE, and calculated exact tenure duration
			  -- with PostgreSQL's AGE() function.****

-- 2.10 Sequence behavior check: TRUNCATE vs TRUNCATE RESTART IDENTITY (test_emp)

begin;

DROP TABLE IF EXISTS test_emp;

CREATE TABLE test_emp (
    emp_id SERIAL PRIMARY KEY,
    emp_name VARCHAR(50)
);

INSERT INTO test_emp (emp_name) VALUES ('Aarav'), ('Neha');
SELECT * FROM test_emp;

TRUNCATE TABLE test_emp;

INSERT INTO test_emp (emp_name) VALUES ('Rohan');
SELECT * FROM test_emp;

TRUNCATE TABLE test_emp RESTART IDENTITY;

INSERT INTO test_emp (emp_name) VALUES ('Priya');
SELECT * FROM test_emp;
commit;

                -- Sequence Behavior Check (TRUNCATE vs. TRUNCATE RESTART IDENTITY):
               -- Verified sequence behavior on the 'test_emp' table inside a transaction block.
			   -- Demonstrated that a standard TRUNCATE removes table rows while maintaining 
			   -- the current SERIAL counter (continuing IDs at 3), whereas TRUNCATE RESTART IDENTITY 
			   -- clears all rows and resets the auto-increment sequence back to 1.*****

					
-- =====================================================================
-- PHASE 3: SALARIES DATA CLEANING & COMPENSATION ANALYTICS
-- =====================================================================

-- 3.1 Check duplicate salary records using CTE
alter table raw_salaries
add column if not exists temp_id serial  primary key;
with cte as(
select temp_id,emp_id,base_salary,bonus,total_pay ,sales_generated,
row_number()over(partition by   emp_id,base_salary,bonus,total_pay ,sales_generated order by temp_id )as
duplicate_rows from raw_salaries)
select* from cte where duplicate_rows>1;

				-- Duplicate Salary Records Audit (Using CTE):
                -- Added a temporary primary key ('temp_id') to the 'raw_salaries' table and
				-- used a Common Table Expression (CTE) with the ROW_NUMBER() window function partitioned 
				-- across all salary attributes (emp_id, base_salary, bonus, total_pay, sales_generated) to
				-- identify exact duplicate entries where duplicate_rows > 1.****

			 
-- 3.2 Audit NULL counts across all columns in raw_salaries

select count(*)-count(emp_id)as emp_id ,count(*)-count(base_salary)as base_salary
,count(*)-count(bonus)as bonus,count(*)-count(total_pay)as total_pay ,
count(*)-count(sales_generated)as sales_generated from raw_salaries;

				-- NULL Value Audit (raw_salaries):
                -- Audited all columns in the 'raw_salaries' table by subtracting non-null column counts
				-- from the total row count (COUNT(*) - COUNT(column))
				-- to identify missing data across employee ID, base salary, bonus, total pay, 
				-- and sales generated fields.****

-- 3.3 Deduplicate using ctid and replace NULL financial metrics with 0 (Transaction)

begin;
with cte as(
 select  temp_id,emp_id,base_salary,bonus,total_pay ,sales_generated,
 row_number()over(partition by emp_id,base_salary,bonus,total_pay ,sales_generated order by temp_id)
 as duplicate_records
 from raw_salaries)
 delete from raw_salaries
 where temp_id in(select temp_id from cte where  duplicate_records>1 );

 update raw_salaries
 set base_salary=coalesce(base_salary,0),
     bonus=coalesce(bonus,0),
	 total_pay=coalesce(total_pay,0),
	 sales_generated=coalesce(sales_generated,0);
commit;	 

alter table raw_salaries
drop column temp_id;

				-- Salary Deduplication & NULL Standardization (Transaction):
                -- Executed a safe PostgreSQL transaction on the 'raw_salaries' 
				-- table to remove exact duplicate salary records using a CTE and temporary key,
				-- standardized all NULL financial metrics (base_salary, bonus, total_pay, sales_generated)
				-- to 0 with COALESCE, and dropped the temporary helper column to restore the original table 
				-- structure.****
				
-- 3.4 Populate total_pay column permanently (base_salary + bonus)

update raw_salaries
set total_pay=base_salary+bonus;
select * from raw_salaries;

		   -- Populate Total Pay Column:
           -- Executed an UPDATE query on the 'raw_salaries' table to permanently calculate 
		   -- and store 'total_pay' as the sum of 'base_salary' and 'bonus' across
		   -- all employee salary records.****

-- 3.5 find max,min,avg,total from raw_salaries

select  max(total_pay) as  max_total_pay, min(total_pay) as min_total_pay, round(avg(total_pay),2)as average_total_pay ,
sum(total_pay)as sum_total_pay from raw_salaries;

               -- Payroll Summary Statistics (Max, Min, Avg, Total):
               -- Queried the 'raw_salaries' table using aggregate functions 
			   -- (MAX, MIN, ROUND(AVG), and SUM) on the 'total_pay' column to calculate 
			   -- the highest, lowest, average, and overall total employee compensation.****

-- 3.6 2nd and 3rd highest-paid employees (DENSE_RANK)

with cte as(
select *,
dense_rank()over(order by total_pay desc )as ranking from raw_salaries where total_pay is not null)
select* from cte where ranking in(2,3);

               -- 2nd and 3rd Highest-Paid Employees (DENSE_RANK):
               -- Used a Common Table Expression (CTE) with the DENSE_RANK()
			   -- window function ordered by 'total_pay' descending on the 'raw_salaries'
			   -- table to accurately identify the 2nd and 3rd highest-paid employees while handling
			   -- potential salary ties without rank gaps.****

-- 3.7 Cumulative sales generated ordered by emp_id
select *,sum (sales_generated)over(order by emp_id ,ctid)as cumulative_sales from raw_salaries;

			  -- Cumulative Sales Analysis:
              -- Calculated a running total of 'sales_generated' across the 
			  -- 'raw_salaries' table using the SUM() window function ordered by 
			  -- 'emp_id' (with 'ctid' as a deterministic tie-breaker) to track cumulative sales
			  -- contribution sequentially.****

-- 3.8 Employee-to-employee total_pay variance (LAG)
SELECT 
    emp_id,
    total_pay,
    LAG(total_pay) OVER (ORDER BY emp_id) AS previous_emp_pay,
    total_pay - LAG(total_pay) OVER (ORDER BY emp_id) AS pay_variance
FROM raw_salaries;

				-- Employee-to-Employee Total Pay Variance (LAG):
				-- Used the LAG() window function ordered by 'emp_id' on
				-- the 'raw_salaries' table to retrieve each preceding employee's 'total_pay' 
				-- and calculate the row-by-row compensation variance across the workforce.****
  

-- 3.9 High-base earners (> 60,000) generating > 100,000 in sales

select*from raw_salaries
where base_salary>60000 and sales_generated>100000;

				-- High-Base Earners & Top Sales Performers:
                -- Queried the 'raw_salaries' table with a compound 
				-- WHERE filter (base_salary > 60,000 AND sales_generated > 100,000)
				-- to identify employees earning high base salaries while generating over 100,000 
				-- in sales revenue.****


-- 3.10 Sales performance tier segmentation (Star / Average / Needs Improvement)

select*,
case
when sales_generated>400000 then 'Star'
when sales_generated between 235000 and 400000 then 'Average'
else 'Needs Improvement'
end as Sales_performance_tier
from raw_salaries;

			-- Sales Performance Tier Segmentation:
            -- Categorized employees in the 'raw_salaries' table into three performance tiers 
			-- ('Star' for sales > 400,000, 'Average' for sales between 235,000 and 400,000, and 
			-- 'Needs Improvement' for sales below 235,000) using a CASE statement to 
			-- evaluate revenue contribution across the workforce.****


 -- =====================================================================
-- PHASE 4: CONSOLIDATED MULTI-TABLE BUSINESS REPORTS (JOINS)
-- =====================================================================

-- 4.1 Master employee compensation & sales directory (3-Table INNER JOIN)
SELECT 
    e.emp_id,
    e.emp_name,
    e.job_title,
    d.dept_id,
    d.dept_name,
    e.hire_date,
    s.base_salary,
    s.bonus,
    s.total_pay,
    s.sales_generated
FROM raw_employees e
INNER JOIN raw_departments d 
    ON e.dept_id = d.dept_id
INNER JOIN raw_salaries s 
    ON e.emp_id = s.emp_id
ORDER BY e.emp_id;

-- Master Employee Compensation & Sales Directory:
-- Combined 'raw_employees', 'raw_departments', and 'raw_salaries' using a 3-table INNER JOIN 
-- to build a unified directory displaying each employee's profile, department details, 
-- compensation breakdown, and sales performance.


-- 4.2 Employees earning above their respective department's average total_pay
WITH dept_avg AS (
    SELECT 
        e.emp_id,
        e.emp_name,
        e.job_title,
        d.dept_name,
        s.total_pay,
        ROUND(AVG(s.total_pay) OVER (PARTITION BY e.dept_id), 2) AS dept_avg_pay
    FROM raw_employees e
    INNER JOIN raw_salaries s 
        ON e.emp_id = s.emp_id
    INNER JOIN raw_departments d 
        ON e.dept_id = d.dept_id
)
SELECT 
    emp_id,
    emp_name,
    job_title,
    dept_name,
    total_pay,
    dept_avg_pay,
    (total_pay - dept_avg_pay) AS above_avg_by
FROM dept_avg
WHERE total_pay > dept_avg_pay
ORDER BY dept_name, total_pay DESC;

-- Above-Average Department Earners:
-- Used a CTE with the AVG() window function partitioned by 'dept_id' to compute each department's 
-- average total_pay, and filtered for employees whose compensation exceeds their respective 
-- departmental average.


-- 4.3 Dual running total analysis: Department-wise vs Company-wide total_pay
SELECT 
    e.emp_id,
    e.emp_name,
    d.dept_name,
    s.total_pay,
    SUM(s.total_pay) OVER (
        PARTITION BY e.dept_id 
        ORDER BY e.emp_id
    ) AS dept_running_total_pay,
    SUM(s.total_pay) OVER (
        ORDER BY e.dept_id, e.emp_id
    ) AS company_running_total_pay
FROM raw_employees e
INNER JOIN raw_salaries s 
    ON e.emp_id = s.emp_id
INNER JOIN raw_departments d 
    ON e.dept_id = d.dept_id
ORDER BY e.dept_id, e.emp_id;

-- Dual Running Total Analysis (Department vs. Company-Wide):
-- Calculated two cumulative SUM() window metrics across 'total_pay': a department-level running 
-- total partitioned by 'dept_id' and an overall company-wide cumulative payroll total ordered 
-- sequentially by department and employee ID.


-- 4.4 Department-level headcount, payroll expense, sales, and remaining budget (LEFT JOIN)
SELECT 
    d.dept_id,
    d.dept_name,
    d.budget AS total_budget,
    COUNT(e.emp_id) AS employee_headcount,
    COALESCE(SUM(s.total_pay), 0) AS total_payroll_expense,
    COALESCE(SUM(s.sales_generated), 0) AS total_sales_generated,
    (d.budget - COALESCE(SUM(s.total_pay), 0)) AS remaining_budget
FROM raw_departments d
LEFT JOIN raw_employees e 
    ON d.dept_id = e.dept_id
LEFT JOIN raw_salaries s 
    ON e.emp_id = s.emp_id
GROUP BY 
    d.dept_id, 
    d.dept_name, 
    d.budget
ORDER BY d.dept_id;

-- Department Financial & Workforce Summary (LEFT JOIN):
-- Joined 'raw_departments' with 'raw_employees' and 'raw_salaries' using LEFT JOINs to preserve 
-- all departments (even those with zero staff), aggregating headcount, total payroll expense, 
-- total sales generated, and calculating remaining departmental budget.

-- 4.5 Post-2021 workforce sales performance by department (Filtering > 200,000)

-- 4.5 Post-2021 workforce sales performance by department (Filtering > 200,000)
SELECT 
    d.dept_id,
    d.dept_name,
    COUNT(e.emp_id) AS post_2021_hires,
    SUM(s.sales_generated) AS post_2021_total_sales
FROM raw_employees e
INNER JOIN raw_departments d 
    ON e.dept_id = d.dept_id
INNER JOIN raw_salaries s 
    ON e.emp_id = s.emp_id
WHERE EXTRACT(YEAR FROM e.hire_date) > 2021
GROUP BY 
    d.dept_id, 
    d.dept_name
HAVING SUM(s.sales_generated) > 200000
ORDER BY post_2021_total_sales DESC;

-- Post-2021 Department Sales Performance (> 200,000):
-- Filtered employees hired after 2021 and joined 'raw_employees', 'raw_departments', and 
-- 'raw_salaries' to aggregate sales performance by department, using a HAVING clause to 
-- retain only departments exceeding 200,000 in post-2021 sales.

            -- end ofproject***
