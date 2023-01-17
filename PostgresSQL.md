# PostgreSQL

## Open SQL Shell

1. Server [localhost]: enter the URL if connecting to a remote server, or hit enter for local installation. 
1. Database [postgres]: hit enter
1. Port[5432]: default port - defined at installation
1. Username [postgres]: hit enter
1. Password for user Postgres: Enter admin password - defined at installation

## Helpful commands

 - \? help
 - \q quit
 - \l list all databases
 - \c change database
 - \d describe (i.e. see what tables exist within a database)

## COMMANDS

 - create database <- CREATE DATABASE database1;
 - delete database <- DROP DATABASE database1;

 - create table <- CREATE TABLE table name(
Column name + data type + constraints if any)

 - DROP TABLE database1
 - ALTER TABLE database1
   ADD email VARCHAR(150);

 - INSERT INTO person (first_name, last_name, gender, date_of_birth)
VALUES("Anne", "smith", "FEMALE", DATE "YYYY-MM-DD");


## Selection commands

 - display table <- SELECT * FROM person
 - limit observations <- SELECT * FROM field_biomass LIMIT 10;
 - limit and offset observations <- SELECT * FROM field_biomass OFFSET 5 LIMIT 5;
 - OR
 - SELECT * FROM field_biomass OFFSET 5 FETCH FIRST 5 ROW ONLY;
 - SELECT * FROM person WHERE count_of_birth('Chine', 'Brazil', 'Australia') ORDER BY count_of_birth;
 - SELECT MAX(price) FROM car; 
- SELECT ROUND(AVG(price))FROM car;
- SELECT make, model, MIN(price) FROM car GROUP BY make, model;
 - SELECT make, MAX(price) FROM car GROUP BY make;
 - SELECT make, MAX(price), MIN(price) FROM car GROUP BY make;
 - SELECT id, make, model, price, ROUND(price *.10, 2), ROUND(price - (price*0.10), 2) FROM car;
 - SELECT id, make, model, price AS orig_price, ROUND(price *.10, 2) AS ten_percent, ROUND(price - (price*0.10), 2) AS dis_price FROM car;
 - SELECT COALESCE(email, 'Email not provided') FROM person;
 - handle division by 0 <- SELECT COALESCE(10 / NULLIF (0, 0), 0);

## Date and time stamps

 - get timestamp < - SELECT NOW();
 - get date only <- SELECT NOW()::DATE;
 - get time only <- SELECT NOW()::TIME;
 - subtract a year <- SELECT NOW() - interval '1 year';
 - subtract 10 months <- SELECT NOW() - interval '10 months';
 - extract the year from date <- SELECT EXTRACT(YEAR FROM NOW);
 - extract the day of the week from date <- SELECT EXTRACT(DOW FROM NOW);








