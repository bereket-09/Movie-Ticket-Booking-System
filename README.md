# Online Movie Ticket Booking System (PHP and MySQL)

**A web app for booking cinema tickets, written in plain PHP with a MySQL database. Customers register, browse and search movies, and book seats at a cinema for a date and showtime; administrators manage movies, cinemas, bookings and users from a dashboard.**

> No screenshots yet: this app needs a MySQL server, which could not be started in the environment used to write this README.

## Features

**Customers**
- Register and log in (PHP sessions).
- Landing page, a list of all movies with cover, description, duration and trailer link, and movie search by name.
- Book tickets: pick a cinema, number of seats, date and showtime. A booking is accepted only if the cinema has enough free seats, and the cinema's seat count is updated.
- "My tickets" profile page listing your bookings and whether each one is paid or unpaid.

**Administrators**
- Dashboard with a list of users; change a user's role (normal user or administrator) or delete them.
- Movies: add (with cover image upload), edit and delete.
- Cinemas: add, edit and delete, with name, city, capacity, current bookings and free seats.
- Bookings: list all bookings, mark them paid or unpaid, edit or delete them.

## Tech stack

PHP (mysqli), MySQL or MariaDB, HTML, CSS, JavaScript and DataTables styling.

## Run it locally

You need PHP 7.4+ with the `mysqli` extension and a MySQL or MariaDB server (XAMPP, MAMP or Docker all work).

```bash
# 1. Create the database and tables from the included dump
mysql -u root -e "CREATE DATABASE movie_ticket_booking"
mysql -u root movie_ticket_booking < movie_ticket_booking.sql

# 2. Set your database host, user and password in crud/includes/db.php (see .env.example)

# 3. Serve the project folder
php -S localhost:8000
```

Then open http://localhost:8000. The app links to some pages with absolute paths under `/movie/`, so for full navigation serve it from a folder named `movie` (for example `http://localhost/movie/` in XAMPP). Replace the sample rows in the SQL dump with your own test data, and give an account `role = 1` to use the admin pages.

## Project layout

```
index.php                 landing page
movie.php, search.php     movie list and search
book.php                  booking form and seat check
profile.php               the signed-in user's tickets
login/                    login, register and logout
crud/index.php            admin dashboard (users)
crud/movies/              add, list, update and delete movies; cover images in crud/movies/images/
crud/cinema/              add, list, update and delete cinemas
crud/book/                booking list, mark paid or unpaid, update and delete
crud/includes/db.php      MySQL connection
crud/includes/functions.php  database helpers
movie_ticket_booking.sql  database schema and sample data
```
