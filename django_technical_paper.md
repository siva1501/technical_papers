# Django Review: A Technical Paper

**Name:** ____________  **Date:** ____________

## Abstract

Django is a free Python framework used to build websites quickly and safely. This paper explains its settings file, models file and ORM (Object Relational Mapper) in simple words with examples.

---

## 1. Settings File

`settings.py` holds the configuration of a Django project.

### 1.1 Secret Key

`SECRET_KEY` is a long random value. Django uses it to **sign** data, such as password reset links and session data, so that nobody can change it unnoticed. Never share it or upload it to GitHub.

```python
import os
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

### 1.2 Default Apps

These are listed in `INSTALLED_APPS`.

| App | Use |
|---|---|
| `django.contrib.admin` | Admin panel |
| `django.contrib.auth` | Users, login and permissions |
| `django.contrib.contenttypes` | Keeps track of all models |
| `django.contrib.sessions` | Remembers a user between requests |
| `django.contrib.messages` | One-time messages, such as "Saved" |
| `django.contrib.staticfiles` | CSS, JavaScript and images |

**Are there more?** Yes. For example, `sitemaps`, `humanize`, `postgres`, `sites` and `redirects`.

### 1.3 Middleware

Middleware is code that runs between the request and the response. It works like a security guard who checks everyone going in and out.

| Middleware | Work |
|---|---|
| `SecurityMiddleware` | Adds security settings, such as HTTPS redirect |
| `SessionMiddleware` | Manages sessions |
| `CommonMiddleware` | Handles common tasks, such as URL slashes |
| `CsrfViewMiddleware` | Protects against CSRF |
| `AuthenticationMiddleware` | Adds `request.user` |
| `MessageMiddleware` | Handles messages |
| `XFrameOptionsMiddleware` | Protects against clickjacking |

Other optional ones are `GZipMiddleware` (compresses responses) and `LocaleMiddleware` (selects the language).

### 1.4 Django Security

**CSRF (Cross-Site Request Forgery):** A bad website makes your browser send a request to a site where you are logged in.
*Example:* a hidden form sends money from your account.
*Protection:* add a CSRF token to forms.

```html
<form method="post">
  {% csrf_token %}
  <input type="text" name="amount">
</form>
```

**XSS (Cross-Site Scripting):** An attacker puts harmful JavaScript into a page that other users open.
*Example:* a comment containing `<script>...</script>`.
*Protection:* Django templates escape such characters automatically. Be careful with the `safe` filter.

**Clickjacking:** A bad site hides your page inside a frame and tricks the user into clicking it.
*Protection:* `XFrameOptionsMiddleware`.

```python
X_FRAME_OPTIONS = "DENY"
```

**SQL Injection:** An attacker types SQL code into an input box.
*Protection:* ORM queries send user values separately from the SQL.

### 1.5 WSGI

WSGI (Web Server Gateway Interface) is a standard way for a web server to talk to a Python application.

**Flow:** Browser → Web server → WSGI server (such as Gunicorn) → Django

Django provides this in the `wsgi.py` file.

---

## 2. Models File

`models.py` describes database tables as Python classes.

### 2.1 on_delete=CASCADE

When a parent record is deleted, its child records are deleted too.

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    price = models.IntegerField(default=0)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

If an author is deleted, all books by that author are also deleted. Other options are `PROTECT` and `SET_NULL`.

### 2.2 Fields

A field is a column in a table.

| Field | Stores |
|---|---|
| `CharField` | Short text |
| `TextField` | Long text |
| `IntegerField` | Whole numbers |
| `BooleanField` | True or False |
| `DateTimeField` | Date and time |
| `EmailField` | Email address |
| `ForeignKey` | Many-to-one link |
| `ManyToManyField` | Many-to-many link |

### 2.3 Validators

Validators check that data is correct.

```python
from django.core.validators import MinValueValidator, MaxValueValidator

age = models.IntegerField(
    validators=[MinValueValidator(18), MaxValueValidator(60)]
)
```

Validators run with `full_clean()` and in model forms. They do **not** run automatically on `save()`.

### 2.4 Module and Class

| Module | Class |
|---|---|
| A `.py` file | A blueprint for making objects |
| Used with `import` | Used by creating objects |
| Can contain many classes | Is written inside a module |

*Example:* `models.py` is a module, and `Book` is a class.

---

## 3. Django ORM

The ORM lets us work with the database using Python instead of SQL.

### 3.1 ORM Queries in Django Shell

Run `python manage.py shell`. Here the app name is `library`.

```python
from library.models import Author, Book

a = Author.objects.create(name="Ravi")             # create
Book.objects.create(title="Python", price=300, author=a)
Book.objects.all()                                 # read
Book.objects.filter(price__gt=200)                 # filter
Book.objects.filter(title="Python").update(price=350)  # update
Book.objects.filter(title="Python").delete()       # delete
```

### 3.2 ORM to SQL

```python
print(Book.objects.filter(price__gt=200).query)
```

This shows SQL similar to `SELECT ... FROM library_book WHERE price > 200`.

### 3.3 Aggregations

Aggregation gives **one summary result** for many rows.

```python
from django.db.models import Avg
Book.objects.aggregate(Avg("price"))   # {'price__avg': ...}
```

### 3.4 Annotations

Annotation adds a calculated value to **each row**.

```python
from django.db.models import Count
authors = Author.objects.annotate(total=Count("book"))
for a in authors:
    print(a.name, a.total)
```

### 3.5 Migration File

A migration file records changes made to models. It is needed to apply the same changes to the database and keep a history of them.

```bash
python manage.py makemigrations        # create the file
python manage.py migrate               # apply it
python manage.py sqlmigrate library 0001   # see its SQL
```

### 3.6 SQL Transactions

A transaction is a group of SQL statements treated as one unit. `COMMIT` saves the changes and `ROLLBACK` cancels them.

```sql
BEGIN;
UPDATE account SET balance = balance - 500 WHERE id = 1;
UPDATE account SET balance = balance + 500 WHERE id = 2;
COMMIT;
```

Transactions follow **ACID**: Atomicity, Consistency, Isolation and Durability.

### 3.7 Atomic Transactions

Atomic means **all or nothing**. If any step fails, every change is cancelled.

```python
from django.db import transaction
from django.db.models import F

# Account is a model with a balance field
with transaction.atomic():
    Account.objects.filter(id=1).update(balance=F("balance") - 500)
    Account.objects.filter(id=2).update(balance=F("balance") + 500)
```

---

## Conclusion

The settings file configures and secures a project, the models file defines the data, and the ORM lets us use the database with simple Python code. Together they make Django fast and safe for web development.

## References

- Django documentation: https://docs.djangoproject.com/en/stable/
- Django security: https://docs.djangoproject.com/en/stable/topics/security/
- Model fields: https://docs.djangoproject.com/en/stable/ref/models/fields/
- Validators: https://docs.djangoproject.com/en/stable/ref/validators/
- WSGI: https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface
