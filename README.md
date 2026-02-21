# Real Estate App

A modern Django-powered web application for browsing and managing real estate properties.

![Homepage](Screenshot%202026-02-21%20115937.png)

## Overview

This is a full-featured property listing platform that allows users to view available properties, edit details, and manage listings. Built with Django and Bootstrap.

## Screenshots

### Property Listings
![Properties](Screenshot%202026-02-21%20115959.png)

### Property Details & Edit
![Details](Screenshot%202026-02-21%20120017.png)

## Installation

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Features

- Browse available properties with images, area, and pricing
- View detailed property information
- Edit property details including name, location, area, price
- Delete properties from the database
- Mark properties as sold
- Responsive design for mobile and desktop
- Clean, modern Bootstrap-based UI

## Usage

1. Start the development server: `python manage.py runserver`
2. Open http://127.0.0.1:8000 in your browser
3. Browse the property listings on the homepage
4. Click "View Details" to edit or delete a property

## Tech Stack

- Django 5.2
- Python 3.11
- Bootstrap 5
- SQLite

