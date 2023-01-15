# PostgreSQL

## Open SQL Shell

1. Server [localhost]: enter url if connecting to a remote server, or hit enter for local installation. 
1. Database [postgres]: hit enter
1. Port[5432]: default port - defined at installation
1. Username [postgres]: hit enter
1. Password for user postgres: Enter admin password - defined at installation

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
VALUES("Anne", "smith", "FEMALE", DATE "yyyy-MM-DD");



