# PythonAnywhere Deployment Guide for ProjectHub

This guide will help you deploy your Django ProjectHub application to PythonAnywhere.

## Prerequisites

- A PythonAnywhere account (free or paid)
- Your project files uploaded to PythonAnywhere
- Basic knowledge of Django and Git

## Step 1: Upload Your Project to PythonAnywhere

### Option A: Using Git (Recommended)
1. Push your project to a Git repository (GitHub, GitLab, etc.)
2. On PythonAnywhere, go to the "Consoles" tab and open a "Bash" console
3. Clone your repository:
   ```bash
   git clone https://github.com/yourusername/your-repo.git
   cd your-repo
   ```

### Option B: Using Upload/Download
1. Go to the "Files" tab on PythonAnywhere
2. Upload your project files (you can upload a zip file and extract it)

## Step 2: Set Up Virtual Environment

1. In your Bash console, create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Step 3: Configure Environment Variables

1. Create a `.env` file in your project root:
   ```bash
   nano .env
   ```

2. Add the following configuration (replace values with your actual settings):
   ```
   SECRET_KEY=your-secret-key-here-generate-a-new-one
   DEBUG=False
   ALLOWED_HOSTS=your-username.pythonanywhere.com
   ```

3. Generate a secure SECRET_KEY:
   ```python
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

## Step 4: Set Up Database

### Option A: Use SQLite (Simplest)
Your project is already configured to use SQLite by default. No additional setup needed.

### Option B: Use PostgreSQL (Recommended for Production)
1. On PythonAnywhere, go to the "Databases" tab
2. Create a new PostgreSQL database
3. Note the database name, username, and password
4. Update your `.env` file with the DATABASE_URL:
   ```
   DATABASE_URL=postgresql://yourusername:yourpassword@yourusername.pythonanywhere.com/yourdbname
   ```

## Step 5: Run Migrations

1. Activate your virtual environment (if not already active)
2. Run migrations:
   ```bash
   python manage.py migrate
   ```

## Step 6: Collect Static Files

1. Run the collectstatic command:
   ```bash
   python manage.py collectstatic --noinput
   ```

## Step 7: Configure Web App

1. Go to the "Web" tab on PythonAnywhere
2. Click "Add a new web app"
3. Choose "Manual Configuration" (recommended) or "Django"
4. Select Python version (3.10 or higher recommended)
5. Configure the web app:

### WSGI Configuration File
Edit the WSGI configuration file (usually at `/var/www/your-username_pythonanywhere_com_wsgi.py`):

```python
import os
import sys

# Add your project directory to the Python path
path = '/home/yourusername/your-project-folder'
if path not in sys.path:
    sys.path.append(path)

# Set the Django settings module
os.environ['DJANGO_SETTINGS_MODULE'] = 'projecthub.settings'

# Import Django and get the WSGI application
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

### Virtual Environment Path
Set the virtual environment path to:
```
/home/yourusername/your-project-folder/venv
```

### Working Directory
Set the working directory to:
```
/home/yourusername/your-project-folder
```

### Static Files
Configure static files in the "Static files" section:
- URL: `/static/`
- Directory: `/home/yourusername/your-project-folder/staticfiles`

## Step 8: Configure Allowed Hosts

Make sure your `.env` file includes your PythonAnywhere domain:
```
ALLOWED_HOSTS=your-username.pythonanywhere.com
```

Or update it in the PythonAnywhere web app configuration under "Environment variables".

## Step 9: Reload Your Web App

1. Go to the "Web" tab
2. Click the "Reload" button
3. Check the error logs if there are any issues

## Step 10: Test Your Application

Visit your PythonAnywhere URL:
```
https://your-username.pythonanywhere.com
```

## Troubleshooting

### 500 Internal Server Error
- Check the error logs in the "Web" tab
- Ensure all dependencies are installed
- Verify the `.env` file is configured correctly
- Check that migrations have been run

### Static Files Not Loading
- Ensure `collectstatic` was run successfully
- Check the static files configuration in the web app settings
- Verify the STATIC_ROOT directory exists

### Database Connection Issues
- Verify the DATABASE_URL in your `.env` file
- Check that the database exists in the "Databases" tab
- Ensure psycopg2-binary is installed

### Permission Errors
- Make sure the `.env` file is in the correct location
- Check file permissions on the project directory

## Additional Configuration

### Email Configuration (Optional)
If you need email functionality, add these to your `.env`:
```
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-specific-password
DEFAULT_FROM_EMAIL=your-email@gmail.com
```

### Media Files
If your app uses media files (user uploads), configure them in the web app:
- URL: `/media/`
- Directory: `/home/yourusername/your-project-folder/media`

## Security Best Practices

1. Never commit `.env` file to version control
2. Use a strong, randomly generated SECRET_KEY
3. Keep DEBUG=False in production
4. Use HTTPS (PythonAnywhere provides this by default)
5. Regularly update dependencies
6. Use PostgreSQL instead of SQLite for production

## Updating Your Application

After making changes to your code:

1. Pull the latest changes (if using Git):
   ```bash
   git pull
   ```

2. Activate virtual environment:
   ```bash
   source venv/bin/activate
   ```

3. Install new dependencies (if any):
   ```bash
   pip install -r requirements.txt
   ```

4. Run migrations:
   ```bash
   python manage.py migrate
   ```

5. Collect static files:
   ```bash
   python manage.py collectstatic --noinput
   ```

6. Reload your web app from the "Web" tab

## Support

If you encounter issues:
- Check PythonAnywhere's official documentation: https://help.pythonanywhere.com/
- Review Django deployment docs: https://docs.djangoproject.com/en/stable/howto/deployment/
- Check the error logs in the "Web" tab for specific error messages
