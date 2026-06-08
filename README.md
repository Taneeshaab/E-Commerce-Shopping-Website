# E-Commerce Shopping Website

A full-stack e-commerce web application built using **Django**, **Python**, **SQLite**, **HTML**, **CSS**, and **JavaScript**. The platform provides a complete online shopping experience, including user authentication, product discovery, shopping cart management, checkout workflows, address management, and order processing.

## Features

### User Management
- User registration and login
- Secure session-based authentication
- Profile management
- Password reset and account recovery

### Product Catalog
- Browse products by category
- Product detail pages
- Search and filtering functionality
- Dynamic product listings

### Shopping Experience
- Add-to-cart and remove-from-cart functionality
- Quantity management
- Persistent shopping cart
- Real-time cart updates

### Checkout & Orders
- Address management
- Billing and checkout workflows
- Order creation and processing
- Order tracking and management

## Tech Stack

| Layer | Technology |
|---------|------------|
| Backend | Django, Python |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Authentication | Django Authentication System |
| ORM | Django ORM |

## Architecture

```text
Client Browser
      |
      v
Frontend (HTML/CSS/JavaScript)
      |
      v
Django Views & Business Logic
      |
      v
Django ORM
      |
      v
SQLite Database
```

## Core Modules

```text
accounts/     -> Authentication & User Management
products/     -> Product Catalog Management
carts/        -> Shopping Cart Functionality
orders/       -> Order Processing
billing/      -> Billing Management
addresses/    -> User Address Management
search/       -> Product Search Functionality
```

## Installation

### Prerequisites

- Python 3.8+
- pip

### Clone the Repository

```bash
git clone <repository-url>
cd E-Commerce-Shopping-Website
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Run the Development Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

## Key Functionalities

- User Registration & Login
- Product Browsing & Search
- Shopping Cart Management
- Address Management
- Billing & Checkout
- Order Processing
- Session Management
- Database-Driven Product Catalog

## Highlights

- Built using a modular Django application architecture.
- Implements secure authentication and session management.
- Uses relational database models for products, users, orders, billing, and addresses.
- Demonstrates full-stack web development principles and scalable backend design.
- Leverages Django ORM for efficient database interactions and CRUD operations.

## Future Enhancements

- Payment Gateway Integration
- Product Reviews & Ratings
- Wishlist Functionality
- Admin Analytics Dashboard
- Inventory Management System
- Email Notifications
- REST API Support

## Learning Outcomes

This project demonstrates:

- Full-Stack Development
- Backend Engineering
- Database Design
- Authentication & Authorization
- CRUD Operations
- Django Framework Development
- Software Architecture & Design Patterns

## License

This project is intended for educational and learning purposes.
