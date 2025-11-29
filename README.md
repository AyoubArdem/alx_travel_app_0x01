
# ALX Travel App 0x01

This project provides REST API endpoints for Listings and Bookings using Django REST Framework.

## Features

- CRUD operations for Listings
- CRUD operations for Bookings
- Automatic URL routing using DRF routers
- Swagger API documentation
- Fully RESTful endpoints under `/api/`

## Endpoints

### Listings
- GET /api/listings/
- POST /api/listings/
- GET /api/listings/<id>/
- PUT /api/listings/<id>/
- DELETE /api/listings/<id>/

### Bookings
- GET /api/bookings/
- POST /api/bookings/
- GET /api/bookings/<id>/
- PUT /api/bookings/<id>/
- DELETE /api/bookings/<id>/

## Swagger Documentation
Open in browser:


[http://localhost:8000/swagger/]



## Setup

- python manage.py migrate
- python manage.py runserver
