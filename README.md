# MySQL-Assignment-2
DML Commands
Continuation of previous assignment 5  (DDL Commands and constraints.
inserted values to database EMPLOYEE 
executed DML COMMANDS,SORTING AND GROUPING AND JOINS TO DATA
RETRIEVED VALUES USING CLAUSEs ;
SELECT Clause:Used to specify which columns to retrieve. Eg:select distinct salary from employees ;
FROM Clause:Specifies the table from which to fetch data.eg select  age as Employee_Age, salary as Employee_Salary from employees;
WHERE Clause:Used to filter records based on a condition.eg:select * from employees where designation is null ;
DISTINCT statement is used to return only distinct (unique) values eg:select distinct salary from employees ;
ALIAS (AS):assigns a temporary name to a table or a column for the duration of a single query.eg:select  age as Employee_Age, salary as Employee_Salary from employees
WHERE : filters records so that your query only returns rows that meet a specific condition eg: select * from employees where designation is null ;
 update employees set designation = "Data Scientist" where designation is null;
 sorting organizes the order of your final output rows using the ORDER BY :ORDER BY sorts query results based on one or more columns eg; select * from employees order by department_id asc , salary desc ;
 LIMIT : restricts the maximum number of rows returned by a query. It is commonly paired with ORDER BY to fetch "Top N" results eg: select * from employees where year(hire_date)= 2018 limit 5 ;
 GROUP BY clause in SQL groups rows that have the same values in one or more columns into summary rows. It is almost always used together with aggregate functions (COUNT(), SUM(), AVG(), MIN(), MAX()) to calculate totals, averages, or counts for each specific category:eg; select department_id, count(*) as Employee_Count from employees group by department_id having count(*)< 3;
 HAVING clause in SQL filters grouped results created by the GROUP BY clause. It exists because the standard WHERE clause cannot be used with aggregate functions like SUM(), COUNT(), or AVG().eg: select department_id, count(*) as Employee_Count from employees group by department_id having count(*)< 3;
 JOIN clause combines rows from two or more tables based on a related column between them—usually a Primary Key in one table and a Foreign Key in another.
 
INNER JOIN	:Only rows where a match exists in both table eg: select employees.employee_id, employees.employee_name,employees.designation,departments.department_id,departments.department_name
 from employees
 inner join departments
 on employees.department_id=departments.department_id;

 
LEFT JOIN	All rows from the left table, plus matching rows from the right table (fills unmatched right columns with NULL eg:select departments.department_id,departments.department_name,count(employees.employee_id) as total_employees 
 from departments
 left join employees
 on departments.department_id= employees.department_id
 group by departments.department_id;

RIGHT JOIN	All rows from the right table, plus matching rows from the left table (fills unmatched left columns with NULL).eg;select location.location_id,location.location,employees.employee_name
from employees
right join location
on location.location_id =employees.location_id;

