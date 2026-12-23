# SQL-Driven-Log-Analysis-Anomaly-Detection
Project description
My organization is working to make their system more secure. It is my job to ensure the system is safe, investigate all potential security issues, and update employee computers as needed. The following steps provide examples of how I used SQL with filters to perform security-related tasks.
Retrieve after hours failed login attempts
There was a potential security incident that occurred after business hours (after 18:00). All after hours login attempts that failed need to be investigated.

The following code demonstrates how I created a SQL query to filter for failed login attempts that occurred after business hours.
<img width="637" height="399" alt="image" src="https://github.com/user-attachments/assets/51bdbe46-6af6-4d4b-b0ed-0aa64de306e7" />

The following code demonstrates how I created a SQL query to filter for login attempts that occurred on specific dates.
<img width="643" height="407" alt="image" src="https://github.com/user-attachments/assets/adc571a0-f6d9-4d83-b215-91f3ab5b5141" />

The following code demonstrates how I created a SQL query to filter for login attempts that occurred outside of Mexico. 
<img width="661" height="298" alt="image" src="https://github.com/user-attachments/assets/3c115613-3e26-47dd-ab19-5aad90583aee" />

Retrieve employees in Marketing
My team wants to update the computers for certain employees in the Marketing department. To do this, I have to get information on which employee machines to update.

The following code demonstrates how I created a SQL query to filter for employee machines from employees in the Marketing department in the East building.
<img width="648" height="386" alt="image" src="https://github.com/user-attachments/assets/a37d723b-bc82-4469-851e-de37d982bd38" />

Retrieve employees in Finance or Sales
The machines for employees in the Finance and Sales departments also need to be updated. Since a different security update is needed, I have to get information on employees only from these two departments.

The following code demonstrates how I created a SQL query to filter for employee machines from employees in the Finance or Sales departments.
<img width="663" height="208" alt="image" src="https://github.com/user-attachments/assets/854e54f2-6438-4605-8f1d-f075a3019617" />

The first part of the screenshot is my query, and the second part is a portion of the output. This query returns all employees in the Finance and Sales departments. First, I started by selecting all data from the employees table. Then, I used a WHERE clause with OR to filter for employees who are in the Finance and Sales departments. I used the OR operator instead of AND because I want all employees who are in either department. The first condition is department = 'Finance', which filters for employees from the Finance department. The second condition is department = 'Sales', which filters for employees from the Sales department.
Retrieve all employees not in IT
My team needs to make one more security update on employees who are not in the Information Technology department. To make the update, I first have to get information on these employees.

The following demonstrates how I created a SQL query to filter for employee machines from employees not in the  Information Technology department.
<img width="661" height="421" alt="image" src="https://github.com/user-attachments/assets/3d816a2f-09b7-4b35-b467-4e2a0d264890" />


