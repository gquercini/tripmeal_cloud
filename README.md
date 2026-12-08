# TripMeal

TripMeal is a small recipe-sharing web application built with Flask and MySQL.
It lets users create an account, publish recipes, browse recipes by country, edit
or delete their own recipes, maintain favourites, and generate a random weekly
menu.
The original application is [available here](https://github.com/DanielAndreasen/TripMeal). 
This repository only contains a readapted version of the original application.

This repository is a cloud-computing practical-work scaffold. The MySQL
schema and application are provided, while [`docker-compose.yml`](docker-compose.yml)
and [`web/Dockerfile`](web/Dockerfile) have to be completed.

## Features

- User registration and login
- Recipe creation, browsing, editing, and deletion
- Country and ingredient information
- Favourite recipes
- Random weekly menu generation
- Per-user recipe statistics

## Project structure

```text
.
├── database/
│   ├── Dockerfile       # MySQL image definition
│   ├── init-db.sql      # TripMeal database and tables
│   └── mysqld.cnf       # MySQL bind-address configuration
├── web/
│   ├── app.py           # Flask application and routes
│   ├── dbconnect.py     # PyMySQL database connection
│   ├── requirements.txt # Python dependencies
│   ├── Dockerfile       # Exercise: web application image
│   ├── static/
│   └── templates/
├── docker-compose.yml   # Exercise: complete container orchestration
└── tripmeal.env         # Development environment variables
```

## Requirements

- Docker (for running MySQL in a container)

The pinned Python dependencies target older Flask/Werkzeug releases. For a
predictable environment, use Docker once the web Dockerfile is implemented.

## Environment variables

The provided [`tripmeal.env`](tripmeal.env) file is configured for local
development:

| Variable | Purpose | Example |
|---|---|---|
| `DATABASE_NAME` | Database name | `tripmealdb` |
| `DATABASE_USER` | Database user | `root` |
| `MYSQL_ROOT_PASSWORD` | MySQL root password | Development secret only |
| `DATABASE_HOST` | MySQL host name | `127.0.0.1` locally; `db` in Compose |
| `DATABASE_PORT` | MySQL port | `3306` |
| `TRIPMEAL_KEY` | Flask session secret | Development secret only |
| `SERVER_PORT` | Flask listening port | `5000` |

Do not use the example secrets in production. Copy the environment file to a
private location and use environment-specific secrets instead.

## Database schema

### `users`

- `uid`: auto-incrementing primary key
- `username`: login name
- `password`: Passlib SHA-256 crypt hash
- `email`: email address
- `favourites`: comma-separated recipe IDs

### `recipes`

- `rid`: auto-incrementing primary key
- `title`: recipe title
- `location`: country code
- `ingredients`: comma-separated ingredients
- `favourites`: reserved recipe field
- `user`: username of the creator
- `recipe`: recipe instructions
- `rate` and `votes`: reserved rating fields

## Useful routes

| Route | Purpose |
|---|---|
| `/` | Home page |
| `/register/` | Create an account |
| `/login/` | Sign in |
| `/recipes/` | List recipes |
| `/recipe?rid=<id>` | View a recipe |
| `/newrecipe/` | Submit a recipe |
| `/favourites/` | View favourite recipes |
| `/menu/` | Generate a weekly menu |
| `/user/` | View the current user's recipes |