# Higher-level programming: Flask APIs, Jinja, and SQL in Python

My work from the higher-level programming track at Holberton School. The parts worth opening first are a Flask API with Basic and JWT authentication, a Flask site that renders the same product data from JSON, CSV, or SQLite with Jinja templates, and a set of MySQL scripts that go from raw `MySQLdb` queries to SQLAlchemy models.

## Features

**Authentication API** (`restful-api/task_05_basic_security.py`)

- `GET /basic-protected` checks HTTP Basic credentials against hashed passwords (Werkzeug).
- `POST /login` takes a JSON username and password and returns a JWT access token.
- `GET /jwt-protected` accepts any valid token.
- `GET /admin-only` reads the user from the token and returns 403 unless that user has the `admin` role.
- Missing, invalid, expired, and revoked tokens all return a 401 with the same `{"error": ...}` JSON shape.

**Server-side rendering** (`python-server_side_rendering/`)

- Jinja2 templates with a shared header and footer, loops, and conditionals.
- `/products?source=json|csv|sql` reads products from `products.json`, `products.csv`, or the SQLite file `products.db`, with an optional `&id=` filter and error messages for a wrong source or a missing product.

**Databases** (`python-object_relational_mapping/`)

- `MySQLdb` scripts that query a `states` and `cities` database, including one that passes user input as a query parameter instead of formatting it into the SQL string.
- SQLAlchemy `State` and `City` models with scripts to list, filter, insert, update, delete, and join.

**Also in this repo**

- `restful-api/`: fetching JSONPlaceholder posts with `requests` and saving them to CSV, a small JSON API built on `http.server`, and a first Flask API with in-memory users.
- `python-serialization/`: basic serialization, pickle, CSV, and XML.
- `javascript-warm_up/` and `javascript-dom_manipulation/`: Node.js and browser JavaScript exercises.

## How the auth flow works

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Flask API
    C->>A: POST /login with username and password
    A->>A: check_password_hash
    alt wrong credentials
        A-->>C: 401 Invalid credentials
    else correct
        A-->>C: 200 with access_token
    end
    C->>A: GET /admin-only with Bearer token
    A->>A: read identity from the token and look up its role
    alt role is admin
        A-->>C: 200 Admin Access: Granted
    else any other role
        A-->>C: 403 Admin access required
    end
```

A missing, invalid, expired, or revoked token stops the request before the route runs and returns a 401.

## Tech stack

- Python 3, Flask, Jinja2, Flask-HTTPAuth, Flask-JWT-Extended, Werkzeug
- SQLAlchemy, MySQLdb (`mysqlclient`), MySQL, SQLite
- `requests`, `http.server`
- JavaScript (Node.js and the browser DOM)

## Getting started

### Prerequisites

- Python 3 and `pip`
- MySQL running on `localhost:3306`, only for the database scripts
- The MySQL client headers that `mysqlclient` builds against. On Ubuntu:

```bash
sudo apt-get install python3-dev default-libmysqlclient-dev build-essential pkg-config
```

### Installation

```bash
git clone https://github.com/mnrx6/holbertonschool-higher_level_programming.git
cd holbertonschool-higher_level_programming
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run

Authentication API:

```bash
cd restful-api
export JWT_SECRET_KEY="change-me"
python3 task_05_basic_security.py
```

Server-side rendering (run it from its own folder so it finds the data files):

```bash
cd python-server_side_rendering
python3 task_04_db.py
```

Both start Flask on `http://127.0.0.1:5000`.

## Usage

The code has two demo accounts, `user1` and `admin1`, both with the password `password`.

```bash
# Basic auth
curl -u user1:password http://127.0.0.1:5000/basic-protected

# Log in as the admin and keep the token
TOKEN=$(curl -s -X POST http://127.0.0.1:5000/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin1", "password": "password"}' \
  | python3 -c 'import sys, json; print(json.load(sys.stdin)["access_token"])')

curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:5000/jwt-protected
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:5000/admin-only
```

Product pages, once `task_04_db.py` is running:

```text
http://127.0.0.1:5000/products?source=json
http://127.0.0.1:5000/products?source=csv
http://127.0.0.1:5000/products?source=sql&id=1
```

Database scripts take the MySQL user, password, and database name as arguments:

```bash
cd python-object_relational_mapping
python3 3-my_safe_filter_states.py <user> <password> <database> "<state name>"
python3 14-model_city_fetch_by_state.py <user> <password> <database>
```

## Project structure

```text
.
├── restful-api/                        # requests, http.server, Flask, Basic and JWT auth
├── python-server_side_rendering/       # Flask + Jinja2, JSON/CSV/SQLite product pages
│   └── templates/
├── python-object_relational_mapping/   # MySQLdb scripts and SQLAlchemy models
├── python-serialization/
├── javascript-warm_up/
├── javascript-dom_manipulation/
└── requirements.txt
```

## Challenges and what I learned

- **Basic auth vs. JWT.** Basic auth sends the username and password with every request. JWT checks them once at `/login` and hands back a signed token. The admin check happens inside the route: it reads the identity from the token and looks up that user's role.
- **Consistent errors.** Flask-JWT-Extended has its own error responses. I registered loaders for missing, invalid, expired, revoked, and non-fresh tokens so every auth failure returns the same JSON shape.
- **One page, three data sources.** The JSON, CSV, and SQLite readers all return a list of dictionaries, so a single template renders the products no matter where they came from.
- **SQL injection.** Passing user input as a parameter to `cursor.execute` lets the driver escape it, instead of building the query string by hand.

## Known limitations

- Users are hard-coded in memory with a demo password. In `task_04_flask.py`, added users disappear on restart.
- If `JWT_SECRET_KEY` is not set, a random key is generated at startup, so tokens stop working after a restart.
- `task_04_db.py` runs Flask with `debug=True`, which is for local use only.
- The SQL that creates the MySQL `states` and `cities` tables is not in the repo.
- `model_state.py` imports `declarative_base` from `sqlalchemy.ext.declarative`, which SQLAlchemy 2.0 marks as deprecated.
- There are no automated tests.

## Future improvements

- Add tests with `pytest` and Flask's test client for every auth route.
- Store users in a database instead of a dictionary.
- Add a SQL setup script for the database exercises.

## Author

Abdulrahman Alfahad ([@mnrx6](https://github.com/mnrx6))
