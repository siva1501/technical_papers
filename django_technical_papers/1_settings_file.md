# Technical Paper 1: Django Settings File

## Introduction

Django is a free Python framework for building websites.
Every Django project has a file called `settings.py`.
It controls how the project works.

It stores details such as:

- Security keys
- Installed apps
- Middleware
- Database details
- Static file settings

---

## 1. Secret Key

`SECRET_KEY` is a long random value.
Django creates it when you start a new project.

### Why is it used?

- To sign password reset links
- To protect session data
- To sign cookies and messages

Signing means Django can find out if someone changed the data.

### Wrong way

```python
SECRET_KEY = "mysecret123"
```

This is weak, and anyone who reads the code can see it.

### Better way

```python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

The key is now kept outside the code.

---

## 2. Default Apps

An app is a part of a project that does one job.

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]
```

| App | Use |
|---|---|
| admin | Ready-made admin panel |
| auth | Users, login and permissions |
| contenttypes | Keeps track of models |
| sessions | Remembers users |
| messages | Shows one-time messages |
| staticfiles | Manages CSS, JavaScript and images |

### Are there more apps?

Yes. Some examples are:

- `django.contrib.sites` for running many sites
- `django.contrib.sitemaps` for search engines
- `django.contrib.humanize` for readable numbers and dates
- `django.contrib.redirects` for managing redirects
- `django.contrib.postgres` for PostgreSQL features

You can also create your own app:

```bash
python manage.py startapp library
```

Then add `"library"` to `INSTALLED_APPS`.

---

## 3. Middleware

Middleware is code that runs between the request and the response.

**Flow:**

Request → Middleware → View → Middleware → Response

### Default middleware

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

The order matters. Requests go from top to bottom.
Responses go from bottom to top.

| Middleware | Work |
|---|---|
| Security | Adds security protections |
| Session | Manages sessions |
| Common | Handles URL slashes and similar tasks |
| CSRF | Checks the CSRF token |
| Authentication | Adds `request.user` |
| Message | Handles messages |
| XFrameOptions | Stops clickjacking |

### Custom middleware example

```python
class LogMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        print("Request:", request.path)
        response = self.get_response(request)
        print("Status:", response.status_code)
        return response
```

Add its full path to the `MIDDLEWARE` list to use it.

---

## 4. Django Security

### 4.1 CSRF

CSRF means Cross-Site Request Forgery.
A bad website makes your browser send a request without your permission.

**Example:** You are logged in to your bank.
You open a bad site, and it secretly submits a money transfer form.

**Protection:**

```html
<form method="post">
  {% csrf_token %}
  <input type="text" name="amount">
  <button type="submit">Send</button>
</form>
```

The bad site does not know the token, so Django rejects its request.

### 4.2 XSS

XSS means Cross-Site Scripting.
An attacker adds harmful JavaScript to a page.

**Example comment:**

```html
<script>alert("Hacked")</script>
```

**Protection:**

```html
<p>{{ comment }}</p>
```

Django escapes the text, so it is shown and does not run.
Avoid `{{ comment|safe }}` for user input.

### 4.3 Clickjacking

A bad site puts your page inside a hidden frame.
The user thinks they are clicking one button but clicks another.

**Protection:**

```python
X_FRAME_OPTIONS = "DENY"
```

### 4.4 SQL Injection

An attacker types SQL code into an input box.

```python
# Safe
User.objects.filter(username=name)
```

Avoid joining user input into raw SQL strings.

### 4.5 HTTPS settings

```python
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
DEBUG = False
```

Use these on the live server.
`DEBUG = True` can show private details to visitors.

---

## 5. WSGI

WSGI means Web Server Gateway Interface.
It is a standard way for servers to talk to Python applications.

**Flow:**

Browser → Web server → WSGI server → Django

### Simple WSGI application

```python
def application(environ, start_response):
    start_response("200 OK", [("Content-Type", "text/plain")])
    return [b"Hello"]
```

### Django wsgi.py

```python
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "mysite.settings")
application = get_wsgi_application()
```

### Running with Gunicorn

```bash
gunicorn mysite.wsgi
```

---


## References

- https://docs.djangoproject.com/en/stable/topics/security/
- https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface
