# Movie Project

The React and Vite app lives in `frontend/`. The Django and Django REST Framework project lives in `backend/`, with `config/` for project settings and `movies/` for the Django app.

## Frontend

Use Node.js 24 LTS. From the repository root, run:

```powershell
cd frontend
npm ci
npm run dev
```

Open <http://localhost:5173>. Run `npm run lint` or `npm run build` from `frontend/` to check the app or build it for production.

## Backend

Use Python 3.10 or newer. In a separate PowerShell terminal at the repository root, run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\.venv\Scripts\python.exe backend/manage.py migrate
.\.venv\Scripts\python.exe backend/manage.py runserver
```

Django runs at <http://127.0.0.1:8000>. The admin is available at <http://127.0.0.1:8000/admin/>. Create an admin account with `.\.venv\Scripts\python.exe backend/manage.py createsuperuser`.
