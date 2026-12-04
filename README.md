# Namma Oota 🍛 – Online Food Ordering System

A Django-based online food ordering web application where users can browse restaurants, view menus, add items to the cart, and place orders.

## Features

- User signup, login and logout
- Restaurant list with search
- Restaurant detail page with menu items and products
- Add to cart for menu items
- Checkout and order placement
- Order history
- Admin panel to manage restaurants, menu items, products and orders

## Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Bootstrap

## Project Structure

```
Online-Food-Ordering/
├── food_project/
│   ├── food_project/    # project settings and urls
│   ├── orders/          # main app (models, views, cart, templates)
│   └── manage.py
└── README.md
```

## Installation and Setup

1. Clone the repository
   ```bash
   git clone https://github.com/praveennkarthi/Online-Food-Ordering.git
   cd Online-Food-Ordering/food_project
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install Django
   ```bash
   pip install django
   ```

4. Run migrations
   ```bash
   python manage.py migrate
   ```

5. Create a superuser for the admin panel
   ```bash
   python manage.py createsuperuser
   ```

6. Start the server
   ```bash
   python manage.py runserver
   ```

7. Open `http://127.0.0.1:8000/` in your browser

## Admin Panel

Go to `http://127.0.0.1:8000/admin/` and log in with the superuser account to add restaurants, menu items and products.


## Author

Praveen K – Bangalore
GitHub: [praveennkarthi](https://github.com/praveennkarthi)
