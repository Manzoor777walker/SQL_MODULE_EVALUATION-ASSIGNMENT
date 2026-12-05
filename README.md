# SQL_MODULE_EVALUATION-ASSIGNMENT
This project analyzes historical e-commerce data to uncover customer churn drivers. By evaluating attributes like tenure, payment modes, satisfaction scores, and purchase behavior, it identifies attrition patterns. The goal is to provide actionable insights for targeted retention strategies, boosting customer satisfaction and profitability.
## Data Cleaning:  
1)Filling  Missing Values and Outliers by using mean,average.
2)Handle outliers in the 'WarehouseToHome' column by deleting rows where the values are greater than 100. 
3)Replace and correcting Inconsistencies:

## Data Transformation:
1)Column Renaming
2)Creating New Columns
3)Column Dropping

## Data Exploration and Analysis:
➢ Retrieve the count of churned and active customers from the dataset. 
➢ Display the average tenure and total cashback amount of customers who churned. 
➢ Determine the percentage of churned customers who complained. 
➢ Identify the city tier with the highest number of churned customers whose preferred order category is Laptop & Accessory. 
➢ Identify the most preferred payment mode among active customers. 
➢ Calculate the total order amount hike from last year for customers who are single and prefer mobile phones for ordering. 
➢ Find the average number of devices registered among customers who used UPI as their preferred payment mode. 
➢ Determine the city tier with the highest number of customers. 
➢ Identify the gender that utilized the highest number of coupons. 
➢ List the number of customers and the maximum hours spent on the app in each preferred order category. 
➢ Calculate the total order count for customers who prefer using credit cards and have the maximum satisfaction score. 
➢ What is the average satisfaction score of customers who have complained? 
➢ List the preferred order category among customers who used more than 5 coupons. 
➢ List the top 3 preferred order categories with the highest average cashback amount. 
➢ Find the preferred payment modes of customers whose average tenure is 10 months and have placed more than 500 orders. 
➢ Categorize customers based on their distance from the warehouse to home such as 'Very Close Distance' for distances <=5km, 'Close Distance' for <=10km, 
'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the churn status breakdown for each distance category. 
➢ List the customer’s order details who are married, live in City Tier-1, and their order counts are more than the average number of orders placed by all 
customers. 

       ➢Create a ‘customer_returns’ table in the ‘ecomm’ database and inserting the values
       ➢Display the return details along with the customer details of those who have churned and have made complaints.
