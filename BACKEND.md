# CINEMA
public routes: GET, GET/:id
admin private routes: POST, PUT, DELETE
## Schema:
country, city, street, email, working hours
## Removing causes: 
removal of halls, screenings, orders and tickets and user orders with these tickets

# CINEMA HALL
public routes: GET, GET/:id
admin private routes: POST, PUT, DELETE
## Schema:
name, rows, columns, id of the cinema
## Removing causes: 
removal of screenings, orders and tickets and user orders with these tickets
## Features
static methods to create seats

SEATS# 
public routes: GET, GET/:id
admin private routes: POST, PUT, DELETE
## Schema:
cinema hall reference, name
## Removing causes: 
removal of orders and tickets and user orders with these tickets

# FILM 
public routes: GET, GET/:id
admin private routes: POST, PUT, DELETE
## Schema:
title, duration, release date, description, image path, genre
## Removing causes: 
removal of screenings, orders and tickets and user orders with these tickets

SCREENING
public routes: GET, GET/:id
admin private routes: POST, PUT, DELETE
## Schema:
cinema hall reference, movie reference, prices, start date
## Removing causes: 
removal of orders and tickets and user orders with these tickets

ORDER
public routes: POST
admin private routes: GET, POST, DELETE
## Schema:
if user placed order - user ref, email, status, tickets
## Removing causes: 
removal of tickets and user orders with these tickets
## Features
method to create tickets and post remove automatic ticket removal

TICKET
public routes: POST
user or admin private routes: GET, PUT, DELETE
## Schema:
screening reference, order reference, seat reference
## Removing causes: 
removal of tickets in user orders with these tickets

# USER
public routes:
POST /signup - new user registration
POST /login - sign in  (with jwtoken kept in cookies)
GET /logout - log out
## /ADMIN:
GET i GET/:id - all users
DELETE user
## USER/me route
GET, DELETE, PUT - load user data, remove and update
GET, GET/me/orders:id - user orders
DELETE - removal of tickets in user orders with these tickets:
## Schema
name, surname, email, password (bcrypt), created time, is user admin, list of orders, phone