# Postgres-SQL-DVD-Rental-Analisis-Database 

This assignment is a continuation of the SQL Fundamentals & Query Basics, where students will apply advanced SQL techniques in PostgreSQL.

Students will explore and use techniques like subqueries, window functions, Common Table Expressions (CTE), and CASE WHEN to analyze more complex datasets. The focus of this assignment is to enhance the ability to retrieve and manipulate data efficiently, allowing for deeper and more insightful analysis.

<br>

# **1. Using Query Data**
 a. Display the first_name and last_name of actors whose first_name is "Jennifer", "Nick", or "Ed".

 ```sql
select a.first_name, a.last_name   
from actor a 
where a.first_name = 'Jennifer' 
	or a.first_name = 'Nick' 
	or a.first_name = 'Ed';
```
This query correctly retrieves 7 actors whose first name is "Jennifer", "Nick", or "Ed" from the actors dataset.

 b.Calculate the total payment (amount) for each payment_id whose total is more than 5.99.

```sql
select p.customer_id, p.payment_id,c.first_name,c.last_name,  sum(p.amount ) as total_pembayaran 
from payment p 
join customer c on p.customer_id = c.customer_id  
group by p.customer_id, p.payment_id,c.first_name,c.last_name
having sum(p.amount) > 5.99
order by total_pembayaran desc;
```
c. Calculate the amount with a total of more than 5.99

```sql
with jumlahamount_higher5 as 
	(select p.payment_id , sum(p.amount ) as jumlah_pembayaran 
from payment p 
group by p.payment_id
having sum(p.amount) > 5.99
order by jumlah_pembayaran desc)
select count(payment_id) as jumlah_payment from jumlahamount_higher5
;
```

This query calculates the total payment for each payment_id and filters only those with amounts greater than 5.99. The query results in 2,423 transactions out of 14,596 rows where the amount exceeds 5.99.

d. Group the films by duration into 4 categories:
-  Over 100 minutes
-  87-100 minutes
-  72-86 minutes
-  Under 72 minutes

```sql
select 
	f.film_id ,
	f.title,
	case 
		when f.length > 100 then 'over 100 minutes'
		when f.length between 87 and 100 then '87-100 minutes'
		when f.length between 72 and 86 then '72-86 minutes'
		when f.length < 72 then 'under 72 minutes'
	end as length_duration
from film f 
order by f.film_id asc
```

 E. To check the number of films in each category based on their duration
 ```sql
with length_category as (
    select 
        f.film_id,
        f.title,
        case 
            when f.length > 100 then 'over 100 minutes'
            when f.length between 87 and 100 then '87-100 minutes'
            when f.length between 72 and 86 then '72-86 minutes'
            when f.length < 72 then 'under 72 minutes'
        end as length_duration
    from film f
)
select 
    length_duration,
    count(*) as jumlah_film
from length_category
group by length_duration
order by jumlah_film  desc;
```
The SQL queries have grouped films based on their duration into four categories, with the number of films in each category as follows:
- Over 100 minutes: 610 rows
- Under 72 minutes: 180 rows
- 72-86 minutes: 124 rows
- 87-100 minutes: 86 rows

This classification effectively segments films based on their length, allowing for a better understanding of the film distribution across various durations.
 
 F. Join the data from the rental and payment tables to display rental_id, rental_date, payment_id, and amount, ordered by amount in ascending order.

 ```sql
select r.rental_id,r.rental_date, p.payment_id, p.amount from rental r 
join payment p 
	on r.rental_id = p.rental_id
group by r.rental_id,p.payment_id 
order by p.amount asc;
```
This query joins the rental and payment tables and sorts the results by amount in ascending order.

G.Use UNION to combine addresses with city_id = 42 and city_id = 300.
```sql
SELECT address_id, address, city_id
FROM address
WHERE city_id = 42
union 
SELECT address_id, address, city_id
FROM address
WHERE city_id = 300;
```
This query uses UNION to combine addresses with city_id = 42 and city_id = 300. The result shows 4 rows of data.

# **2. to use Subquery**

a. Display the names of customers who have made transactions with an amount greater than the average transaction in the payment table.
```sql
select 
	c.customer_id,
	concat(c.first_name, ' ', c.last_name )  as nama_pelanggan
from customer c  
where c.customer_id in (select p.customer_id 
		from payment p 
		group by p.customer_id 
		having avg(p.amount ) > (select avg(p2.amount ) from payment p2 ))
order by c.customer_id asc;
```
This query displays customers who have made transactions with an amount greater than the average payment. The insight mentions that the average transaction is 4.20.

b.Get a list of films that have a longer duration than the average duration of all films in the film table.
```sql
select f.film_id, f.title, f.length  from film f 
where f.length > (select avg(f2.length) from film f2 )
order by f.length asc;
```
This query returns films that have a longer duration than the average film duration, with the average duration being 115 minutes.

c. To display actors who have only starred in one film in the database,
```sql
SELECT a.actor_id, a.first_name, a.last_name
FROM actor a
WHERE a.actor_id in (
	select distinct fa.actor_id
	from film_actor fa 
	where fa.film_id = 1
);
```
This query displays actors who have starred in only one film. The result shows 10 actors in this category.

# **3. Using Window Functions**

a. Use RANK() to determine the ranking of films based on rental_rate.
```sql
SELECT 
	f.film_id,
	f.title, 
	f.rental_rate, 
RANK() OVER (ORDER BY f.rental_rate desc) AS rank
FROM film f;
```
This query ranks films based on their rental_rate. The ranking is determined as follows: films with the same rental rate receive the same rank. The insight mentions 3 rankings for values 4.99, 0.99, and 2.99, with 1000 films in the result.

b.Use DENSE_RANK() to determine the ranking of customers.

```sql
SELECT c.customer_id, c.first_name, c.last_name, 
       COUNT(p.payment_id) AS total_transactions,
       DENSE_RANK() OVER (ORDER BY COUNT(p.payment_id) DESC) AS rank
FROM customer c
JOIN payment p ON c.customer_id = p.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY rank;
```
This query ranks customers based on their total transactions. The top customer has 45 transactions, with the others following in order of transaction count.

C. Use ROW_NUMBER() to sequentially number a list of movies based on release_year.
```sql
select 
	f.film_id, 
	f.title,
	f.release_year,
	row_number () OVER(order by release_year desc) as rank
from film f;
```
This query assigns a row number to films based on their release year, starting from the most recent year (2006).

# **4. Using Common Table Expressions (CTE)**
a. Use CTE to create a list of customers who have made more than 10 transactions.
```sql
with customer_list as(
	select 
		c.customer_id,
		count(p.payment_id) as Total_Transaksi,
		c.first_name,
		c.last_name
	from customer c
	join payment p on c.customer_id = p.customer_id 
	group by c.customer_id, c.first_name ,c.last_name 
)
select *
from customer_list 
where total_transaksi >10;
```
This query uses CTE (Common Table Expression) to get a list of customers who have made more than 10 transactions. Result: 597 customers meet this criterion.

b. Use CTE to get a list of films with the highest number of rentals.
```sql
with film_rental_count as(
	select 
		f.film_id,
		f.title,
		sum(f.rental_duration ) as total_rental
	from film f 
	group by f.film_id , f.title
	order by sum(f.rental_duration) desc 
	limit 10
)
select film_id , title , total_rental   
from film_rental_count 
where total_rental = (select max(total_rental) from film_rental_count);
```
This Common Table Expression (CTE) is used to get a list of films with the most rentals. Based on the query, the highest value for total rentals is 7.

# **5. Using CASE WHEN for Data Classification**
a. Create a query that groups films based on their rental_rate:
- If rental_rate is greater than 4, categorize as "Premium"
- If rental_rate is between 2 and 4, categorize as "Regular"
- If rental_rate is less than 2, categorize as "Budget"
```sql
select 
	f.film_id, f.title, f.rental_rate,
	case 
		when f.rental_rate > 4 then 'Premium'
		when f.rental_rate between 2 and 4 then 'Regular'
		when f.rental_rate < 2 then 'Budget'
	end as film_rental_rate
from film f ;
```
The result of this query provides a clear view of how films are classified based on their rental rate (rental_rate) in the film table. Based on the rental rate categories defined in the query, films are grouped into three main categories: Premium, Regular, and Budget.

b.Create a query that groups customers based on their total transactions:
- Customers with total transactions over $100 are categorized as "High Value Customer"
- Customers with transactions between $50-$100 are categorized as "Medium Value Customer"
- Customers with transactions under $50 are categorized as "Low Value Customer"
```sql
select 
	c.customer_id ,
	p.payment_id, 
	concat(c.first_name,' ', c.last_name) as Customer_name,
	sum(p.amount) as total_transaksi,
	case
		when sum(p.amount) > 100 then 'High Value Customer'
		when sum(p.amount) between 50 and 100 then 'Medium Value Customer'
		when sum(p.amount) < 50 then 'Low Value Customer'
	end as customer_category
from customer c  
join payment p on  c.customer_id =  p.customer_id
group by c.customer_id, p.payment_id 
;
```
This query is used to group customers based on their total transactions. Based on the total transactions made by the customers.  

  
# INSIGHT

- Film portfolio is dominated by longer durations. Among the 4 duration categories, Over 100 minutes has the largest number of films with 610 entries, compared to the other categories (Under 72: 180; 72–86: 124; 87–100: 86). This indicates the catalog is more "long-form" than "short watch."

- Transactions above 5.99 make up a minor but significant portion. 2,423 transactions out of 14,596 rows have an amount greater than 5.99, which accounts for about 16-17% of the total transactions being "above 5.99."

- The average transaction amount in the payment table is 4.20, so transactions exceeding this value can be considered "above average" and more premium than most.

- There is a strong indication of repeat customers. There are 597 customers who have made more than 10 transactions. This shows a solid base of loyal/active customers for the dataset size.

- The transaction concentration per customer is also notable. The top customer has made 45 transactions (based on the DENSE_RANK output). This suggests there are “power users” contributing significantly to the activity.

- Rental demand seems evenly spread. The film with the most rentals has a rental count of 7. This indicates that rentals are fairly spread out among different films, rather than being concentrated on just a few.

- Pricing structure is simple. Ranking films based on rental_rate creates only 3 distinct price levels (4.99, 2.99, 0.99) in the 1000 film results, showing a clear price segmentation (low-medium-high).

- Release year ranking isn’t informative for time patterns. The output shows all films being released in 2006, so ranking by release year doesn’t give much insight into the temporal distribution of films.

# Recommendations
- Duration-based catalog strategy: Since long-duration films dominate, consider curating a "Quick Watch" section to highlight shorter films (Under 72) and make them more visible for customers seeking quicker options. The distribution of durations is currently imbalanced.

- Customer segmentation based on behavior: Use the finding that 597 customers > 10 transactions as a primary target for retention (loyalty programs, special promotions, personalized recommendations). This is typically more cost-effective than acquiring new customers.

- Treat “power users” as a special segment: Customers with 45 transactions (top rank) deserve exclusive offers/benefits (e.g., early access, premium tier discounts) because their contribution to activity is disproportionately high.

- Pricing & packaging: Since the rental_rate has only 3 levels (0.99/2.99/4.99), a strong recommendation would be to create bundles across categories (e.g., “2 Regular + 1 Premium”) to encourage customers to move from Regular to Premium.

- Improved film discovery/recommendation: Since the rental count is low (7 rentals for the top film), a recommendation engine or thematic categorization would likely have a bigger impact than promoting just 1 or 2 films.
