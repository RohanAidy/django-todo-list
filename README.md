# Django To-Do List Application

A fully-featured To-Do List application built with Django with user authentication, rich text editing, and modern UI.

## Features

### Core Functionality
- ✅ Create, Read, Update, Delete tasks
- ✅ Mark tasks as complete/incomplete
- ✅ User-specific task management
- ✅ Task filtering by user
- ✅ Timestamps for created/updated tasks

### Authentication & Security
- 🔐 User registration and login system
- 🔐 Password-based authentication
- 🔐 User session management
- 🔐 Protected routes (login required)
- 🔐 User data isolation

### Enhanced UI/UX
- 🎨 Modern Bootstrap5 interface
- 🎨 Font Awesome icons throughout
- 🎨 Responsive design for all devices
- 🎨 Rich text editor for task descriptions
- 🎨 Crispy Forms for beautiful styling
- 🎨 Dynamic navigation with user context

### Technical Features
- 🚀 Django 6.0.3 framework
- 🚀 SQLite database
- 🚀 CKEditor for rich text editing
- 🚀 Django Bootstrap5 integration
- 🚀 Django Crispy Forms
- 🚀 Form validation and error handling
- 🚀 Django Admin integration

## Setup

1. **Activate virtual environment:**
   ```bash
   venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install django-bootstrap5 django-mptt django-ckeditor django-crispy-forms
   ```

3. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

4. **Start development server:**
   ```bash
   python manage.py runserver
   ```

5. **Visit the application:**
   - Main app: http://127.0.0.1:8000/
   - Register a new account to get started

## Project Structure

- `myproject/` - Main Django project directory
  - `settings.py` - Project configuration with all packages
  - `urls.py` - Main URL routing
- `myapp/` - Django To-Do List application
  - `models.py` - Task model with user relationships
  - `views.py` - CRUD operations and authentication views
  - `forms.py` - Task forms and user registration form
  - `admin.py` - Django admin configuration
  - `templates/myapp/` - HTML templates with Bootstrap5
- `manage.py` - Django management script
- `db.sqlite3` - SQLite database

## Authentication

### User Registration
- Visit `/register/` to create a new account
- Requires username, email, and password
- Automatic login after successful registration

### Login/Logout
- Visit `/login/` to sign in
- Visit `/logout/` to sign out
- All task operations require authentication

## URL Routes

### Task Management
- `/` - Task list (requires login)
- `/create/` - Create new task (requires login)
- `/update/<id>/` - Update existing task (requires login)
- `/delete/<id>/` - Delete task (requires login)
- `/toggle/<id>/` - Toggle task completion (requires login)

### Authentication
- `/register/` - User registration
- `/login/` - User login
- `/logout/` - User logout

### Admin
- `/admin/` - Django admin panel

## Admin Access

Create a superuser to access the admin panel:
```bash
python manage.py createsuperuser
```

Then visit http://127.0.0.1:8000/admin/ to manage users and tasks through the Django admin interface.

## User Experience

1. **New Users:** Register → Auto-login → Create tasks
2. **Returning Users:** Login → View/manage their tasks
3. **Task Management:** Create, edit, delete, mark complete
4. **Rich Descriptions:** Use CKEditor for formatted text
5. **Responsive Design:** Works on desktop, tablet, and mobile

## Security Features

- Password-based authentication
- CSRF protection on all forms
- User data isolation (users see only their tasks)
- Session management
- Protected routes with decorators

## Technologies Used

- **Backend:** Django 6.0.3
- **Frontend:** Bootstrap5, Font Awesome
- **Database:** SQLite
- **Rich Text:** CKEditor
- **Forms:** Django Crispy Forms
- **UI Framework:** Django Bootstrap5

## Development Notes

- Uses Django's built-in User model
- Tasks are linked to users via ForeignKey
- Migration handles adding user field to existing tasks
- All task views require authentication
- Responsive design works on all screen sizes
