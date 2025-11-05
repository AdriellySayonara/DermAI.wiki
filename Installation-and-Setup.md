
---

## 📄 Page: **Installation-and-Setup**


# Installation and Setup

## Requirements
```
- Python ≥ 11.7

## Step-by-Step

git clone https://github.com/AdriellySayonara/DermAI.git
cd DermAI
python -m venv venv
source venv/bin/activate      # Linux/macOS
# or
venv\Scripts\activate         # Windows

pip install -r requirements.txt
```
## Launch the App
```
python manage.py migrate
python manage.py createsuperuser  # create admin account
python manage.py runserver
```

Open your browser at: http://127.0.0.1:8000/

## First Steps
- Go to /admin to activate models and manage users
- Register physicians and patients as needed
- Assign diagnostic scenarios to active models