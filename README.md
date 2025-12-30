# Django Expense Tracker

A simple full-stack web application built with **Django**, **Django REST Framework**, and **PostgreSQL (Supabase)**.  
The application provides full **CRUD (Create, Read, Update, Delete)** functionality via REST APIs and a lightweight **HTML + JavaScript client**.

---

## 🚀 Features

- Full CRUD REST APIs for expenses
- PostgreSQL database hosted on Supabase
- Environment-based configuration using `.env`
- Frontend client built with plain HTML, CSS, and JavaScript
- CORS enabled for frontend-backend communication

---

## 🧰 Tech Stack

- **Backend**: Django, Django REST Framework
- **Database**: PostgreSQL (Supabase)
- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Other**: dj-database-url, python-dotenv, django-cors-headers

---

## 📁 Project Structure

# Django Expense Tracker

A simple full-stack web application built with **Django**, **Django REST Framework**, and **PostgreSQL (Supabase)**.  
The application provides full **CRUD (Create, Read, Update, Delete)** functionality via REST APIs and a lightweight **HTML + JavaScript client**.

---

## 🚀 Features

- Full CRUD REST APIs for expenses
- PostgreSQL database hosted on Supabase
- Environment-based configuration using `.env`
- Frontend client built with plain HTML, CSS, and JavaScript
- CORS enabled for frontend-backend communication

---

## 🧰 Tech Stack

- **Backend**: Django, Django REST Framework
- **Database**: PostgreSQL (Supabase)
- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Other**: dj-database-url, python-dotenv, django-cors-headers

---

## 📁 Project Structure

django-expense-tracker/
│
├── backend/
│ ├── backend/ # Django project settings
│ ├── expenses/ # Django app (models, views, serializers)
│ ├── venv/ # Python virtual environment (ignored)
│ ├── manage.py
│ ├── requirements.txt
│ └── .env # Environment variables (ignored)
│
├── client/
│ ├── index.html
│ ├── app.js
│ └── style.css
│
└── README.md








---

## ⚙️ Prerequisites

- Python **3.10+**
- Git
- Supabase account (for PostgreSQL)

---

## 🛠️ Backend Installation & Setup

### 1️⃣ Clone the Repository
2️⃣ Create & Activate Virtual Environment

Windows (PowerShell)

python -m venv venv
venv\Scripts\Activate

3️⃣ Install Dependencies
venv\Scripts\python.exe -m pip install -r requirements.txt

4️⃣ Environment Variables Setup

Create a .env file inside the backend/ folder:

DEBUG=True
SECRET_KEY=django-insecure-change-this
DATABASE_URL=postgresql://postgres:<PASSWORD>@<PROJECT_REF>.supabase.co:5432/postgres


Replace <PASSWORD> and <PROJECT_REF> with your Supabase credentials.

5️⃣ Apply Migrations
venv\Scripts\python.exe manage.py migrate

6️⃣ Run Django Development Server
venv\Scripts\python.exe manage.py runserver


Backend will run at:

http://127.0.0.1:8000/

🌐 API Endpoints
Method	Endpoint	Description
GET	/api/expenses/	List expenses
POST	/api/expenses/	Create expense
PUT	/api/expenses/{id}/	Update expense
DELETE	/api/expenses/{id}/	Delete expense
🖥️ Frontend (Client) Setup
1️⃣ Open Client Folder
cd ../client

2️⃣ Run Local Static Server
python -m http.server 5500

3️⃣ Open in Browser
http://127.0.0.1:5500


The frontend will connect to the Django backend and perform full CRUD operations.

🔐 CORS Configuration

CORS is enabled using django-cors-headers:

CORS_ALLOW_ALL_ORIGINS = True