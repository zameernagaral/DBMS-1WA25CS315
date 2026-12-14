# DBMS Lab — 1WA25CS315

**Student:** Zameer Abdulkalam Nagaral  
**USN:** 1WA25CS315  
**Course:** Database Management System (26CS3IPDBM) — BMSCE  

## Execution Screenshots

### Program 1: Insurance Database

**DESC person**
![DESC person](screenshots/Week01_Insurance_DB/01_desc_person.png)

**DESC car**
![DESC car](screenshots/Week01_Insurance_DB/02_desc_car.png)

**DESC accident**
![DESC accident](screenshots/Week01_Insurance_DB/03_desc_accident.png)

**DESC owns**
![DESC owns](screenshots/Week01_Insurance_DB/04_desc_owns.png)

**DESC participated**
![DESC participated](screenshots/Week01_Insurance_DB/05_desc_participated.png)

**Update damage_amount to 25000 and SELECT * FROM participated**
![Update damage_amount to 25000 and SELECT * FROM participated](screenshots/Week01_Insurance_DB/06_update_and_select_participated.png)

**Week 1 SQL execution script (update, insert accident, select)**
![Week 1 SQL execution script (update, insert accident, select)](screenshots/Week01_Insurance_DB/07_week1_queries_script.png)

**Display driver_id with damage_amount >= 25000**
![Display driver_id with damage_amount >= 25000](screenshots/Week01_Insurance_DB/08_driver_id_damage_gte_25000.png)

### Program 2: Additional Queries on Insurance Database

**Display CAR in ascending order of year**
![Display CAR in ascending order of year](screenshots/Week02_Insurance_Additional_Queries/01_car_order_by_year.png)

**Number of accidents involving Lancer cars**
![Number of accidents involving Lancer cars](screenshots/Week02_Insurance_Additional_Queries/02_lancer_accident_count.png)

**Total people who owned cars in 2008 accidents**
![Total people who owned cars in 2008 accidents](screenshots/Week02_Insurance_Additional_Queries/03_people_accidents_2008.png)

**Number of 2008 accidents involving Lancer**
![Number of 2008 accidents involving Lancer](screenshots/Week02_Insurance_Additional_Queries/04_lancer_accidents_2008.png)

**PARTICIPATED ordered by damage_amount DESC**
![PARTICIPATED ordered by damage_amount DESC](screenshots/Week02_Insurance_Additional_Queries/05_participated_damage_desc.png)

**Average damage amount**
![Average damage amount](screenshots/Week02_Insurance_Additional_Queries/06_avg_damage_amount.png)

**Drivers with damage > average damage**
![Drivers with damage > average damage](screenshots/Week02_Insurance_Additional_Queries/07_drivers_above_avg_damage.png)

**Maximum damage amount**
![Maximum damage amount](screenshots/Week02_Insurance_Additional_Queries/08_max_damage_amount.png)

### Program 3 & 4: Bank Database

**DESC BRANCH**
![DESC BRANCH](screenshots/Week03_04_Bank_DB/01_desc_branch.png)

**DESC account**
![DESC account](screenshots/Week03_04_Bank_DB/02_desc_account.png)

**DESC customer**
![DESC customer](screenshots/Week03_04_Bank_DB/03_desc_customer.png)

**DESC loan**
![DESC loan](screenshots/Week03_04_Bank_DB/04_desc_loan.png)

**DESC depositor**
![DESC depositor](screenshots/Week03_04_Bank_DB/05_desc_depositor.png)

**Branch assets in lakhs**
![Branch assets in lakhs](screenshots/Week03_04_Bank_DB/06_assets_in_lakhs.png)

**Branch assets renamed to 'assets in lakhs'**
![Branch assets renamed to 'assets in lakhs'](screenshots/Week03_04_Bank_DB/07_assets_in_lakhs_alias.png)

**Customers with >= 2 accounts at same branch**
![Customers with >= 2 accounts at same branch](screenshots/Week03_04_Bank_DB/08_customers_two_accounts_same_branch.png)

### Program 5 & 6: Employee Database

**DESC dept**
![DESC dept](screenshots/Week05_06_Employee_DB/01_desc_dept.png)

**DESC employee**
![DESC employee](screenshots/Week05_06_Employee_DB/02_desc_employee.png)

**DESC incentives**
![DESC incentives](screenshots/Week05_06_Employee_DB/03_desc_incentives.png)

**DESC project**
![DESC project](screenshots/Week05_06_Employee_DB/04_desc_project.png)

**DESC works_on**
![DESC works_on](screenshots/Week05_06_Employee_DB/05_desc_works_on.png)

**Employees on projects in Bengaluru/Hyderabad/Mysuru**
![Employees on projects in Bengaluru/Hyderabad/Mysuru](screenshots/Week05_06_Employee_DB/06_week5_q3_project_locations.png)

**Employees who did not receive incentives**
![Employees who did not receive incentives](screenshots/Week05_06_Employee_DB/07_week5_q4_no_incentives.png)

**Employees with matching dept & project location**
![Employees with matching dept & project location](screenshots/Week05_06_Employee_DB/08_week5_q5_same_dept_proj_loc.png)

**Managers with the most employees**
![Managers with the most employees](screenshots/Week05_06_Employee_DB/09_week6_q1_manager_most_employees.png)

**Managers earning more than their employees' avg salary**
![Managers earning more than their employees' avg salary](screenshots/Week05_06_Employee_DB/10_week6_q2_manager_above_avg_sal.png)

**Top-level manager of each department**
![Top-level manager of each department](screenshots/Week05_06_Employee_DB/11_week6_q3_top_level_managers.png)

**Employee with 2nd max incentive in Feb 2019**
![Employee with 2nd max incentive in Feb 2019](screenshots/Week05_06_Employee_DB/12_week6_q4_second_max_incentive_feb2019.png)

**Employees in the same department as their manager**
![Employees in the same department as their manager](screenshots/Week05_06_Employee_DB/13_week6_q5_same_dept_as_manager.png)

### Program 7 & 8: Supplier Database

**DESC Suppliers**
![DESC Suppliers](screenshots/Week07_08_Supplier_DB/01_desc_suppliers.png)

**DESC Parts**
![DESC Parts](screenshots/Week07_08_Supplier_DB/02_desc_parts.png)

**DESC Catalog**
![DESC Catalog](screenshots/Week07_08_Supplier_DB/03_desc_catalog.png)

**Parts for which there is some supplier**
![Parts for which there is some supplier](screenshots/Week07_08_Supplier_DB/04_q1_parts_with_supplier.png)

**Suppliers who supply every part**
![Suppliers who supply every part](screenshots/Week07_08_Supplier_DB/05_q2_suppliers_every_part.png)

**Suppliers who supply every red part**
![Suppliers who supply every red part](screenshots/Week07_08_Supplier_DB/06_q3_suppliers_every_red_part.png)

**Parts supplied only by Acme Widget Suppliers**
![Parts supplied only by Acme Widget Suppliers](screenshots/Week07_08_Supplier_DB/07_q4_acme_exclusive_parts.png)

**Suppliers charging more than average cost**
![Suppliers charging more than average cost](screenshots/Week07_08_Supplier_DB/08_q5_above_avg_cost_suppliers.png)

**Highest-charging supplier for each part**
![Highest-charging supplier for each part](screenshots/Week07_08_Supplier_DB/09_q6_max_cost_supplier_per_part.png)

### Program 9: NoSQL Restaurant Database

**Create collection & insert 10 documents**
![Create collection & insert 10 documents](screenshots/Program09_NoSQL_Restaurant_DB/01_create_insert.png)

**Display all documents (Part 1)**
![Display all documents (Part 1)](screenshots/Program09_NoSQL_Restaurant_DB/02_find_all_part1.png)

**Display all documents (Part 2)**
![Display all documents (Part 2)](screenshots/Program09_NoSQL_Restaurant_DB/03_find_all_part2.png)

**Sort restaurant names descending (Part 1)**
![Sort restaurant names descending (Part 1)](screenshots/Program09_NoSQL_Restaurant_DB/04_sort_desc_part1.png)

**Sort restaurant names descending (Part 2)**
![Sort restaurant names descending (Part 2)](screenshots/Program09_NoSQL_Restaurant_DB/05_sort_desc_part2.png)

**Restaurants with score <= 10**
![Restaurants with score <= 10](screenshots/Program09_NoSQL_Restaurant_DB/06_score_lte_10.png)

**Average score per restaurant & zipcode starting with '10'**
![Average score per restaurant & zipcode starting with '10'](screenshots/Program09_NoSQL_Restaurant_DB/07_avg_score_and_zipcode_10.png)

### Program 10: NoSQL Customer Database

**Create Customers collection & insert documents**
![Create Customers collection & insert documents](screenshots/Program10_NoSQL_Customer_DB/01_create_insert_find.png)

**Aggregation output & drop collection**
![Aggregation output & drop collection](screenshots/Program10_NoSQL_Customer_DB/02_aggregate_and_drop.png)

### Program 11: NoSQL Student Database

**Create Student DB & insert documents**
![Create Student DB & insert documents](screenshots/Program11_NoSQL_Student_DB/01_create_insert_find.png)

**Drop students collection**
![Drop students collection](screenshots/Program11_NoSQL_Student_DB/02_drop_collection.png)

### Program 12: NoSQL Employee Database

**Create Employee DB & insert documents**
![Create Employee DB & insert documents](screenshots/Program12_NoSQL_Employee_DB/01_create_insert_find.png)

**Name & Dept projection and IT salary > 50000**
![Name & Dept projection and IT salary > 50000](screenshots/Program12_NoSQL_Employee_DB/02_projection_and_it_salary.png)

**Age 25-35 in IT/HR sorted by Salary DESC**
![Age 25-35 in IT/HR sorted by Salary DESC](screenshots/Program12_NoSQL_Employee_DB/03_age_dept_sort.png)

**Top 3 highest paid & update EmpId 10 email**
![Top 3 highest paid & update EmpId 10 email](screenshots/Program12_NoSQL_Employee_DB/04_top3_and_update_email.png)

**IT raise, rename ABC->FEM, delete <30000, aggregation & drop**
![IT raise, rename ABC->FEM, delete <30000, aggregation & drop](screenshots/Program12_NoSQL_Employee_DB/05_inc_rename_delete_agg_drop.png)
