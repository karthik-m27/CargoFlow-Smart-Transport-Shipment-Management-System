# CargoFlow — Smart Transport & Shipment Management System

CargoFlow is a full-stack transport and shipment management web application designed to help organize transport operations, driver and vehicle information, trip workflows, expenses, and financial transactions in one centralized platform.

The project combines a React-based frontend with a Python Django backend to provide a structured and maintainable application.

## Features

### Transport Operations
- Trip management and workflow status handling
- Driver management and profiles
- Vehicle management and assignments
- Business and transport-related information management

### Financial Management
- Expense tracking and expense claims
- Payment management
- Financial settlements and adjustments
- Financial activity audit records

### Dashboard
- Centralized dashboard for transport-related information
- Backend services for dashboard data

### Backend
- Django-based application
- REST API structure
- Organized backend modules
- Database models, serializers, views, and migrations
- Automated backend tests

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Frontend tooling | Vite |
| Backend | Python, Django |
| API | Django REST Framework |
| Database | Configured through Django settings |
| Version Control | Git |
| Repository Hosting | GitHub |

## Setup and Installation

### Prerequisites

Make sure the following tools are installed:

- Python
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the Repository

```powershell
git clone https://github.com/karthik-m27/CargoFlow-Smart-Transport-Shipment-Management-System.git
cd CargoFlow-Smart-Transport-Shipment-Management-System
```

### 2. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following configuration:

```env
DJANGO_SECRET_KEY=your-django-secret-key

DB_NAME=your-mysql-database-name
DB_USER=your-mysql-username
DB_PASSWORD=your-mysql-password
DB_HOST=localhost
DB_PORT=3306
```

Replace the placeholder values with your local MySQL database credentials.

**Important:** Never commit the `.env` file or expose secret values publicly.

### 3. Set Up the Backend

From the project root, create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the backend dependencies:

```powershell
cd backend
python -m pip install -r requirements.txt
```

Apply database migrations:

```powershell
python manage.py migrate
```

Start the Django development server:

```powershell
python manage.py runserver
```

The backend development server will be available at:

`http://127.0.0.1:8000/`

### 4. Set Up the Frontend

Open a separate terminal and navigate to the frontend directory:

```powershell
cd frontend
```

Install frontend dependencies:

```powershell
npm install
```

Start the Vite development server:

```powershell
npm run dev
```

The frontend development server will display its local URL in the terminal.

### 5. Run Tests and Checks

Backend tests:

```powershell
cd backend
python manage.py test
```

Frontend linting:

```powershell
cd frontend
npm run lint
```

Frontend production build:

```powershell
npm run build
```


## Project Structure

```text
CargoFlow/
├── backend/
│   ├── accounts/
│   ├── businesses/
│   ├── dashboard/
│   ├── drivers/
│   ├── expenses/
│   ├── financials/
│   ├── trips/
│   ├── vehicles/
│   ├── config/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Project Status

The project has a committed codebase containing frontend and backend modules.

Local testing and further development are ongoing. Deployment and production readiness will be documented separately when verified.

## Author

**Karthik**

GitHub: [karthik-m27](https://github.com/karthik-m27)

## License

A license has not yet been specified.
