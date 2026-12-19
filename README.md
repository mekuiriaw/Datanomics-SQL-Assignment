# Datanomics-SQL-Assignment
Datanomics SQL Assignment

**===========================================================================**
***--Project one---***
===========================================================================
CREATE TEMPORARY TABLE new_customer (
    first_name VARCHAR(45) NOT NULL,
    last_name VARCHAR(45) NOT NULL,
    email VARCHAR(50),
    address_id INTEGER NOT NULL,
    active BOOLEAN DEFAULT TRUE,
    store_id INTEGER NOT NULL
);
SELECT *
FROM pg_temp.new_customer;

SELECT schemaname, tablename
FROM pg_tables
WHERE tablename = 'new_customer';

SELECT * FROM new_customer;

=====2.======
INSERT INTO new_customer (
    first_name,
    last_name,
    email,
    address_id,
	active,
    store_id
)
VALUES (
    'Mekuriaw',
    'Menberu',
    'mekuriaw@gmail.com',
    6,
	false,
    1
);

=========3============
INSERT INTO customer (
    store_id,
    first_name,
    last_name,
    email,
    address_id, 
    create_date
)
SELECT
    store_id,
    first_name,
    last_name,
    email,
    address_id,
    CURRENT_DATE
FROM new_customer
RETURNING customer_id,store_id,first_name,last_name,email;



===================================4=====================================
INSERT INTO rental (
    rental_date,
    inventory_id,
    customer_id,
    return_date,
    staff_id,
    last_update
)
VALUES (
    NOW(),
    369,
    600,
    NULL,
    1,
    NOW()
);

====result=====
SELECT *
FROM rental
WHERE customer_id = 369
ORDER BY rental_id DESC
LIMIT 1;


======5===========
INSERT INTO payment (
    customer_id,
    staff_id,
    rental_id,
    amount,
    payment_date
)
VALUES (
    599,
    1,
    (SELECT rental_id
     FROM rental
     WHERE customer_id = 599
     ORDER BY rental_id DESC
     LIMIT 1),
    500,
    NOW()
);

=====result====
SELECT *
FROM payment
WHERE customer_id = 599
ORDER BY payment_id DESC
LIMIT 1;

Or
SELECT
    r.rental_id,
    r.customer_id,
    r.rental_date,
    p.payment_id,
    p.amount,
    p.payment_date
FROM rental r
inner JOIN payment p
    ON r.rental_id = p.rental_id
WHERE r.customer_id = 599 and payment_id=32100
ORDER BY p.payment_id DESC;


======6=========


CREATE TEMPORARY TABLE new_film (
    title VARCHAR(255),
    description TEXT,
    release_year INTEGER,
    language_id SMALLINT,
    rental_duration SMALLINT,
    rental_rate NUMERIC(4,2),
    length SMALLINT,
    replacement_cost NUMERIC(5,2),
    rating VARCHAR(10)
);

====result===
SELECT *
FROM new_film;

===7====
INSERT INTO new_film (
    title,
    description,
    release_year,
    language_id,
    rental_duration,
    rental_rate,
    length,
    replacement_cost,
    rating
)
VALUES (
    'ETHIOPIAN ADVENTURE',
    'An adventure film about Ethiopian culture and history.',
    2026,
    1,
    5,
    4.99,
    120,
    19.99,
    'PG'
);


======8=====
INSERT INTO film (
    title,
    description,
    release_year,
    language_id,
    rental_duration,
    rental_rate,
    length,
    replacement_cost,
    rating
)
SELECT
    title,
    description,
    release_year,
    language_id,
    rental_duration,
    rental_rate,
    length,
    replacement_cost,
    rating::mpaa_rating
FROM new_film;


SELECT *
FROM film
WHERE title = 'ETHIOPIAN ADVENTURE';


======7========

INSERT INTO inventory (
    film_id,
    store_id,
    last_update
)
SELECT
    f.film_id,
    s.store_id,
    NOW()
FROM film f
CROSS JOIN (
    VALUES (1), (2), (1)
) AS s(store_id)
WHERE f.title = 'ETHIOPIAN ADVENTURE';


=========result====
SELECT
    i.inventory_id,
    f.title,
    i.store_id,
    i.last_update
FROM inventory i
JOIN film f
    ON i.film_id = f.film_id
WHERE f.title = 'ETHIOPIAN ADVENTURE';

=======8Section 2: DQL =====
SELECT
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(r.rental_id) AS total_rentals
FROM customer c
JOIN rental r
    ON c.customer_id = r.customer_id
GROUP BY
    c.customer_id,
    c.first_name,
    c.last_name
HAVING COUNT(r.rental_id) > 10
ORDER BY total_rentals DESC;

============9========================
SELECT
    rating,
    ROUND(AVG(rental_rate), 2) AS average_rental_rate
FROM film
GROUP BY rating
ORDER BY rating;

=========10========
-- Q10. Get the average rental rate for each movie rating
SELECT rating, ROUND(AVG(rental_rate), 2) AS avg_rental_rate
FROM film
GROUP BY rating
ORDER BY avg_rental_rate DESC;

-- Q11. Find the top 5 cities with the most customers
SELECT city.city, COUNT(customer.customer_id) AS number_of_customers
FROM customer
INNER JOIN address ON address.address_id = customer.address_id
INNER JOIN city    ON city.city_id       = address.city_id
GROUP BY city.city
ORDER BY number_of_customers DESC
LIMIT 5;

-- Q12. Show the total revenue collected by each staff member
SELECT staff.staff_id, staff.first_name, staff.last_name, SUM(payment.amount) AS total_revenue
FROM payment
INNER JOIN staff ON staff.staff_id = payment.staff_id
GROUP BY staff.staff_id, staff.first_name, staff.last_name
ORDER BY total_revenue DESC;

-- Q13. Retrieve the 10 most rented films and how many times each was rented
SELECT film.film_id, film.title, COUNT(rental.rental_id) AS times_rented
FROM rental
INNER JOIN inventory ON inventory.inventory_id = rental.inventory_id
INNER JOIN film  ON film.film_id = inventory.film_id
GROUP BY film.film_id, film.title
ORDER BY times_rented DESC
LIMIT 10;

-- Q14. Find the customer who has spent the most in total payments
SELECT customer.customer_id, customer.first_name, customer.last_name, SUM(payment.amount) AS total_spent
FROM payment
INNER JOIN customer ON customer.customer_id = payment.customer_id
GROUP BY customer.customer_id, customer.first_name, customer.last_name
ORDER BY total_spent DESC
LIMIT 1;

-- Q15. List all movies that have never been rented
SELECT DISTINCT film.film_id, film.title
FROM film
LEFT JOIN inventory ON inventory.film_id    = film.film_id
LEFT JOIN rental    ON rental.inventory_id  = inventory.inventory_id
WHERE rental.rental_id IS NULL
ORDER BY film.title;
--- JOINs and Subqueries ---
-- Q16. Show each rental with customer full name, film title, and rental date
SELECT rental.rental_id, customer.first_name || ' ' || customer.last_name AS customer_full_name, film.title AS film_title, rental.rental_date
FROM rental
INNER JOIN customer  ON customer.customer_id = rental.customer_id
INNER JOIN inventory ON inventory.inventory_id = rental.inventory_id
INNER JOIN film  ON film.film_id  = inventory.film_id
ORDER BY rental.rental_date;

-- Q17. Display customers who have rented a film categorized as Comedy
SELECT DISTINCT customer.customer_id, customer.first_name, customer.last_name
FROM customer
INNER JOIN rental ON rental.customer_id       = customer.customer_id
INNER JOIN inventory ON inventory.inventory_id   = rental.inventory_id
INNER JOIN film_category ON film_category.film_id    = inventory.film_id
INNER JOIN category ON category.category_id     = film_category.category_id
WHERE category.name = 'Comedy'
ORDER BY customer.last_name;

-- Q18. Find the names of staff members who processed rentals in 2006
SELECT DISTINCT staff.staff_id, staff.first_name, staff.last_name
FROM staff
INNER JOIN rental ON rental.staff_id = staff.staff_id
WHERE rental.rental_date >= '2006-01-01'
AND rental.rental_date < '2007-01-01'
ORDER BY staff.last_name;

-- Q19. Retrieve customers who rented a film with a rental rate above the average
SELECT DISTINCT customer.customer_id, customer.first_name, customer.last_name
FROM customer
INNER JOIN rental ON rental.customer_id  = customer.customer_id
INNER JOIN inventory ON inventory.inventory_id = rental.inventory_id
INNER JOIN film  ON film.film_id = inventory.film_id
WHERE film.rental_rate > (SELECT AVG(rental_rate) FROM film)
ORDER BY customer.last_name;

-- Q20. List all actors who have appeared in more than 20 films
SELECT actor.actor_id, actor.first_name, actor.last_name, COUNT(*) AS film_count
FROM film_actor
INNER JOIN actor ON actor.actor_id = film_actor.actor_id
GROUP BY actor.actor_id, actor.first_name, actor.last_name
HAVING COUNT(*) > 20
ORDER BY film_count DESC;