# FinalYearProject: Hi Potato - Your Grocery List and Pantry Management

## Project Description

Hi Potato is a web application designed to streamline your grocery shopping experience and help you manage your pantry effectively. It allows you to create and manage grocery lists, track pantry inventory, discover product availability in local stores, and even find nearby supermarkets using a map interface. This project was developed as a final year project and it nots fully completed yet as of now.

## Features and Functionality

*   **User Authentication:** Secure user registration and login system to personalize the experience.
*   **Grocery List Management:**
    *   Create, view, update, and delete grocery lists.
    *   Add items to lists, specifying quantity, notes, and category.
    *   Mark items as completed.
    *   Displays the total quantity of items in a list.
    *   Quickly save the content of a list to the pantry.
*   **Pantry Management:**
    *   Maintain an inventory of items in your pantry.
    *   Track quantity, unit, purchase date, and expiration date for each item.
    *   Receive notifications for expiring or out-of-stock items.
    *   Categorized Display to seperate view by categories
*   **Product Search:**
    *   Search for grocery products and their availability across different stores.
    *   Filter products by name and brand.
*   **Store Locator:**
    *   Find nearby grocery stores using the Google Maps API.
*   **Data Import:** Import product data from CSV files.
*   **Filtering:** Filter Grocery List Items by name, quantity, notes, and completion status.
<img width="2940" height="4122" alt="Grocery List" src="https://github.com/user-attachments/assets/1926b9dc-840a-48f9-9947-3884df1c166e" />

## Technology Stack

*   **Backend:**
    *   Python 3.x
    *   Django 3.1.12/Django 5
    *   Django REST framework
    *   Django Crispy Forms
    *   django-filter
    *   psycopg2
    *   inflect
    *   Faker
*   **Frontend:**
    *   HTML5
    *   CSS3
    *   JavaScript
    *   Bootstrap 4.x
    *   jQuery
*   **Database:**
    *   SQLite
*   **Other APIs/Services:**
    *   Google Maps API

## Prerequisites

Before you begin, ensure you have the following installed:

*   Python 3.x
*   pip (Python package installer)
*   SQLite (recommended)

## Installation Instructions

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/BlackRooks/FinalYearProject.git
    cd FinalYearProject
    ```

2.  **Create and activate a virtual environment:**

    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Linux/macOS
    venv\Scripts\activate  # On Windows
    ```

3.  **Install dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure the database:**

    *   Create a SQLite database.
    *   Update the `DATABASES` settings in `grocerylist/settings.py` with your database credentials:

    ```python
    DATABASES = {
        'default': {
             'ENGINE': 'django.db.backends.sqlite3',
             'NAME': BASE_DIR / 'db.sqlite3',
        }
    }
    ```
    *Note*: If you want to use other database or use dual database that is possible. However, please note that if you do then certain codes will broken. 
    *   For PostgreSQL
      
    ```python
    DATABASES = {
        'default': {
             'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'your_database_name',
            'USER': 'your_database_user',
            'PASSWORD': 'your_database_password',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }
    ```

6.  **Set up Google Maps API Key:**

    *   Obtain a Google Maps API key from the Google Cloud Console.
    *   Add the following line to your `grocerylist/settings.py` file:

    ```python
    GOOGLE_MAPS_API_KEY = "YOUR_GOOGLE_MAPS_API_KEY"
    ```

7.  **Run migrations:**

    ```bash
    python manage.py migrate
    ```

8.  **Create a superuser:**

    ```bash
    python manage.py createsuperuser
    ```
    *Note:* If you need to reset the password refer to
    https://www.geeksforgeeks.org/python/how-to-reset-django-admin-password/

9.  **Seed the database (optional):**

    ```bash
    python manage.py seed_db
    ```

    This command populates the database with sample grocery items, grocery lists, and pantry items.

10.  **Import initial supermarket data (optional):**
  *   Download the supermarket data CSV file (e.g., `supermarket_data.csv`).  (Note: Assumed file name, not present in existing repo files.) The files is too large.
  *   For the data used, checkout out:  [![View on Kaggle](https://img.shields.io/badge/Kaggle-View%20Dataset-blue?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/datasets/declanmcalinden/time-series-uk-supermarket-data) 

    ```bash
    python manage.py import_data <path_to_your_csv_file>
    ```
    
  Example:

    ```bash
    python manage.py import_data grocery/management/commands/supermarket_data.csv
    ```

11. **Start the development server:**

    ```bash
    python manage.py runserver
    ```

    Access the application in your browser at `http://localhost:8000/`.

## Usage Guide

1.  **Access the landing page:**

    *   Navigate to `http://localhost:8000/` in your browser.
    *   From here, you can login or register.

2.  **User Registration and Login:**

    *   Click on "Register" to create a new account.
    *   Fill in the required details (username, email, password).
    *   Click on "Login" to access your account.

3.  **Grocery List Management:**

    *   After logging in, you'll be redirected to the dashboard. If a list does not exist you can create your first list in the "Add New List" section, or if a list exist it'll be the most recent.
    *   The dashboard provides a view of the most recent list and pantry view.
    *   Click "Add List" to create a new grocery list.  Enter a name for the list and click "Add List".
    *   To add items to a list, enter the item name, quantity, and category in the provided fields. Click "Add Item".

    *   To view a specific list navigate to the "Lists" by click the navigation at the top to manage the list further. (http://localhost:8000/list/)
    *   Use the search filter to filter through your list. (Can filter by Item Name, Quantity, Note and/or Completed.)
    *   Click on an item to edit its details.
    *   Check the checkbox to mark the item as complete.

4.  **Pantry Management:**

    *   Navigate to the "Pantry" tab (http://localhost:8000/pantry/).
    *   To add items to your pantry, fill out the form providing details of the item, including name, quantity, unit, purchase date and expiration date.
    *   To update items, click pen icon to update the item in the pantry.
    *   To delete Items click the trash can icon.

5.  **Product Search:**

    *   Navigate to the "Grocery Products" tab (http://localhost:8000/grocery/).
    *   Select a store via the button, or fill out the search form to see available products, search by price and brand.
    *   Use the pagination controls to browse through the product list.

6.  **Store Locator:**

    *   Navigate to the "Map" tab (http://localhost:8000/map/).
    *   A map will display showing the address.


*   Author: Yoyo Piyaporn Srimanta -  (BlackRooks on Github -- PenName)
