# LittleLemonBackend

Coursera Back-End Developer Capstone project: a Django REST API for the Little Lemon restaurant, with a menu API, a table booking API, token authentication with Djoser, and a static home page.

## Setup

1. Clone the repository and go into it:
   ```
   git clone https://github.com/Wesley199712/LittleLemonBackend.git
   cd LittleLemonBackend
   ```
2. Create and activate a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```
3. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Create the MySQL database and user (MySQL Server must be running):
   ```sql
   CREATE DATABASE LittleLemon;
   CREATE USER 'djangoadmin'@'localhost' IDENTIFIED BY 'your-password';
   GRANT ALL PRIVILEGES ON LittleLemon.* TO 'djangoadmin'@'localhost';
   GRANT ALL PRIVILEGES ON test_LittleLemon.* TO 'djangoadmin'@'localhost';
   ```
5. Set the database password. The other settings have defaults and can be changed with the same kind of variable:

   | Variable | Default |
   |---|---|
   | `DB_NAME` | `LittleLemon` |
   | `DB_USER` | `djangoadmin` |
   | `DB_PASSWORD` | *(empty)* |
   | `DB_HOST` | `127.0.0.1` |
   | `DB_PORT` | `3306` |

   ```
   export DB_PASSWORD=your-password      # Windows PowerShell: $env:DB_PASSWORD="your-password"
   ```
6. Run the migrations and start the server. Run these from the `littlelemon` folder, where `manage.py` is:
   ```
   cd littlelemon
   python manage.py migrate
   python manage.py createsuperuser      # optional, for /admin/
   python manage.py runserver
   ```

## Running the tests

From the `littlelemon` folder:
```
python manage.py test
```
The tests are in `littlelemon/tests/test_models.py` and `littlelemon/tests/test_views.py`.

## API endpoints

Base URL: `http://127.0.0.1:8000`

### Home page
| Method | URL | Notes |
|---|---|---|
| GET | `/restaurant/` | Static HTML home page (`/` redirects here) |
| GET | `/admin/` | Django admin |

### Registration and tokens
| Method | URL | Body |
|---|---|---|
| POST | `/auth/users/` | `{"username": "...", "email": "...", "password": "..."}` |
| POST | `/restaurant/api-token-auth/` | `{"username": "...", "password": "..."}` returns `{"token": "..."}` |
| POST | `/auth/token/login/` | Same body as above; returns `{"auth_token": "..."}` (Djoser) |
| POST | `/auth/token/logout/` | Token required |
| GET | `/auth/users/me/` | Token required |

For endpoints that need a token, add this header (in Insomnia: the Headers tab):
```
Authorization: Token <your token>
```

### Menu
Anyone can read the menu. Adding, changing or deleting items needs a token.

| Method | URL | Token |
|---|---|---|
| GET | `/restaurant/menu/` | No |
| POST | `/restaurant/menu/` | Yes |
| GET | `/restaurant/menu/<id>/` | No |
| PUT / PATCH | `/restaurant/menu/<id>/` | Yes |
| DELETE | `/restaurant/menu/<id>/` | Yes |

Example body:
```json
{"title": "Greek salad", "price": "12.50", "inventory": 10}
```

### Bookings
All booking endpoints need a token.

| Method | URL |
|---|---|
| GET | `/restaurant/booking/tables/` |
| POST | `/restaurant/booking/tables/` |
| GET | `/restaurant/booking/tables/<id>/` |
| PUT / PATCH | `/restaurant/booking/tables/<id>/` |
| DELETE | `/restaurant/booking/tables/<id>/` |

Example body:
```json
{"name": "Anna", "no_of_guests": 2, "booking_date": "2026-12-24T19:00:00Z"}
```

The menu and booking URLs also open as Django REST Framework's browsable API in a web browser. Log in through `/admin/` first to try the endpoints that need authentication.
