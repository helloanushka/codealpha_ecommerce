CodeAlpha_Ecommerce - Quick start (for beginners)

1. Install Python 3.8+: https://www.python.org/downloads/
2. Open Command Prompt and go to this folder:
   cd path\to\CodeAlpha_Ecommerce_full
3. (Optional but recommended) create and activate a virtual environment:
   python -m venv venv
   venv\Scripts\activate
4. Install Django:
   python -m pip install django
5. Make migrations and migrate database:
   python manage.py makemigrations
   python manage.py migrate
6. Load sample products (so home page shows items):
   python manage.py loaddata store/fixtures/products.json
7. Create a superuser if you want to access admin (optional):
   python manage.py createsuperuser
8. Run the server:
   python manage.py runserver
9. Open your browser to http://127.0.0.1:8000/

If runserver exits immediately with no output, check that Django is installed and you ran the commands in this folder.
