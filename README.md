# Inventory System - Django Project

Django project with PostgreSQL database connection.

## Prerequisites
- Python 3.8 or higher
- PostgreSQL database installed and running
- pip (Python package installer)

## Installation

### Step 1: Check Python Installation

Verify Python is installed:
```bash
python --version
```

### Step 2: Create Virtual Environment (Recommended)

```bash
python -m venv venv
```

### Step 3: Activate Virtual Environment

**For PowerShell:**
```bash
.\venv\Scripts\Activate.ps1
```

**For Command Prompt:**
```bash
venv\Scripts\activate.bat
```

**Note:** If you get an execution policy error in PowerShell:
```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Verify Django Installation

```bash
python -m django --version
```

## Database Configuration

1. **Configure your database credentials:**
   - Create a `.env` file in the project root
   - Add your PostgreSQL credentials:
     ```
     DB_NAME=inventory_db
     DB_USER=postgres
     DB_PASSWORD=your_password_here
     DB_HOST=localhost
     DB_PORT=5432
     ```

2. **Create your PostgreSQL database:**
   ```sql
   CREATE DATABASE inventory_db;
   ```

3. **Database settings are configured in:** `InventorySystem/settings.py`

## Running the Project

1. **Run database migrations:**
   ```bash
   python manage.py migrate
   ```

2. **Create a superuser (optional, for admin panel):**
   ```bash
   python manage.py createsuperuser
   ```

3. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

4. **Access the application:**
   - Main site: http://127.0.0.1:8000/
   - Admin panel: http://127.0.0.1:8000/admin/

## Quick Start

```bash
# 1. Create and activate virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1  # PowerShell

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run migrations
python manage.py migrate

# 4. Run server
python manage.py runserver
```

## Troubleshooting

- **"python is not recognized"**: Use `py` instead of `python` or add Python to PATH
- **Database connection errors**: Verify PostgreSQL is running and credentials are correct
- **Port already in use**: Use a different port: `python manage.py runserver 8001`
