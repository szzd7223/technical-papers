# Django Cheatsheet

## 1. Django Basics

Django follows the **MTV (Model-Template-View)** pattern:

- **Model (`models.py`)**: Your database tables and data logic.
- **Template (`.html`)**: What the user sees (HTML + Django template tags).
- **View (`views.py`)**: The Python logic that takes a request, talks to models, and returns a response (HTML or JSON).
- **URLs (`urls.py`)**: Maps URL paths to views.

### Project vs App

- **Project**: The whole website/config (`settings.py`, root `urls.py`, `wsgi.py`).
- **App**: A single feature module inside the project (e.g., `users`, `orders`, `blog`). A project holds many apps.

### Essential `manage.py` Commands

```bash
django-admin startproject myproject .     # Create project in current folder
python manage.py startapp blog            # Create a new app
python manage.py runserver                # Start local dev server (127.0.0.1:8000)
python manage.py makemigrations           # Generate migration files from model changes
python manage.py migrate                  # Apply migrations to the database
python manage.py createsuperuser          # Create an admin login
python manage.py shell                    # Open Python shell with Django loaded
```

### Minimal URL + View Flow

```python
# blog/views.py
from django.http import HttpResponse
from django.shortcuts import render

def home(request):
    return HttpResponse("Hello, Django")

def post_list(request):
    return render(request, "blog/post_list.html", {"title": "All Posts"})
```

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import path
from blog import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", views.home, name="home"),
    path("posts/", views.post_list, name="post-list"),
]
```

---

## 2. Django Project Structure

After running `startproject myproject .` and `startapp blog`, a standard Django layout looks like this:

```text
myproject_root/
├── manage.py              # CLI entry point (runserver, migrate, shell, etc.)
├── requirements.txt       # Python dependencies
├── .env                   # Local secrets / env vars (never commit to Git)
├── db.sqlite3             # Default local SQLite database
│
├── myproject/             # Project configuration package
│   ├── __init__.py
│   ├── settings.py        # Global config (DB, apps, middleware, secret key)
│   ├── urls.py            # Root URL router (delegates to app urls.py)
│   ├── wsgi.py            # Production WSGI entry point
│   └── asgi.py            # Async ASGI entry point
│
├── blog/                  # A Django app (one focused feature)
│   ├── migrations/        # Auto-generated DB schema history
│   ├── __init__.py
│   ├── admin.py           # Register models for the /admin/ UI
│   ├── apps.py            # App configuration class
│   ├── models.py          # Database tables (ORM models)
│   ├── urls.py            # App-specific routes (created manually)
│   ├── views.py           # Request handlers / business logic
│   └── tests.py           # Unit and integration tests
│
├── templates/             # Project-wide HTML templates (e.g., base.html)
└── static/                # Project-wide CSS, JS, and images
```

**Wiring app URLs into the project (`include`):**
Instead of putting every route in `myproject/urls.py`, each app usually gets its own `urls.py` and is included from the root:

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/", include("blog.urls")),
]
```

---

## 3. The Settings File (`settings.py`)

`settings.py` is the central configuration file for your Django project.

### Key Settings You Actually Touch

- `DEBUG = True`: Shows detailed error pages locally. **Must be `False` in production** (otherwise it leaks settings, env vars, and tracebacks).
- `ALLOWED_HOSTS = ["yourdomain.com"]`: List of domains/IPs Django is allowed to serve. Required when `DEBUG = False`.
- `DATABASES`: Database engine and credentials (defaults to SQLite).
- `ROOT_URLCONF`: Points to your main `urls.py`.
- `WSGI_APPLICATION`: Points to the WSGI callable used in production.

### What is `SECRET_KEY`?

`SECRET_KEY` is a random string used by Django for **cryptographic signing**—not for encrypting your database, but for proving data hasn't been tampered with. Django uses it to sign:

- Session cookies
- CSRF tokens
- Password reset tokens
- Signed messages / `django.core.signing`

**Rule:** Never commit your production `SECRET_KEY` to Git. Load it from an environment variable:

```python
import os
SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY")
```

If your `SECRET_KEY` leaks, an attacker can forge session cookies or password reset links.

### Default Apps in `INSTALLED_APPS`

When you start a project, Django includes 6 built-in apps:

| App                           | What it does                                                                   |
| :---------------------------- | :----------------------------------------------------------------------------- |
| `django.contrib.admin`        | The built-in admin dashboard (`/admin/`).                                      |
| `django.contrib.auth`         | User accounts, login/logout, groups, and permissions.                          |
| `django.contrib.contenttypes` | Tracks all models in your project (used by permissions and generic relations). |
| `django.contrib.sessions`     | Stores per-user session data (server-side DB/cache + session ID cookie).       |
| `django.contrib.messages`     | One-time flash notifications (e.g., `"Profile saved!"`).                       |
| `django.contrib.staticfiles`  | Collects and serves CSS, JS, and images (`collectstatic`).                     |

**Are there more?**
Yes. Django ships with extra `django.contrib` apps you can enable when needed:

- `django.contrib.sites` (manage multiple domains from one project)
- `django.contrib.sitemaps` (generate XML sitemaps)
- `django.contrib.humanize` (template filters like `2 days ago`, `1,000`)
- `django.contrib.postgres` (PostgreSQL-specific fields like `ArrayField`, `JSONField` lookups)
- `django.contrib.gis` (GeoDjango for spatial data)

Plus you add **your own apps** (e.g. `"blog"`) and **third-party apps** (e.g. `"rest_framework"`, `"corsheaders"`).

---

## 4. Middleware & Django Security

### What is Middleware?

Middleware is a chain of lightweight hooks that sit between the web server and your Django views. Every request passes through them **top-to-bottom**, hits your view, and the response passes back **bottom-to-top**.

```
Request  ──▶ [Security] ──▶ [Session] ──▶ [CSRF] ──▶ [Auth] ──▶ View

Response ◀── [Security] ◀── [Session] ◀── [CSRF] ◀── [Auth] ◀────┘
```

In `settings.py`, order matters because later middleware can depend on earlier ones (e.g., `AuthenticationMiddleware` needs `SessionMiddleware` to already be loaded).

### Security Issues & How Django Middleware Handles Them

#### 1. CSRF (Cross-Site Request Forgery)

- **The attack**: You're logged into `bank.com`. You visit `evil.com`, which silently submits a hidden `<form>` POST to `bank.com/transfer`. Your browser automatically attaches your `bank.com` session cookie, so the bank thinks _you_ made the request.
- **How Django stops it**: `CsrfViewMiddleware` requires a secret, unpredictable token on unsafe HTTP methods (`POST`, `PUT`, `PATCH`, `DELETE`).
  - In templates, add `{% csrf_token %}` inside every `<form method="post">`.
  - Django checks that the token in the form/header matches the `csrftoken` cookie. `evil.com` can't read that cookie due to Same-Origin Policy, so the forged request fails with `403 Forbidden`.

#### 2. XSS (Cross-Site Scripting)

- **The attack**: An attacker injects malicious `<script>` tags into user input (like a comment or username). When another user views the page, their browser executes that script and can steal cookies or act as them.
- **How Django stops it**:
  - **Auto-escaping in templates**: Characters like `<`, `>`, `&`, `"` are automatically converted to HTML entities (`&lt;`, `&gt;`, etc.), so scripts render as plain text instead of running.
  - **Watch out for**: `|safe` in templates or `mark_safe()` in Python—only use them on trusted, sanitized HTML.
  - **`HttpOnly` cookies**: Enabled by default on `SESSION_COOKIE_HTTPONLY = True`, blocking JavaScript (`document.cookie`) from reading session cookies.

#### 3. Clickjacking

- **The attack**: An attacker loads your site inside a transparent `<iframe>` on their page and positions a fake button over your real "Delete Account" or "Pay" button. The user thinks they are clicking the fake button, but they actually click yours.
- **How Django stops it**: `XFrameOptionsMiddleware` adds the HTTP response header:
  ```
  X-Frame-Options: DENY
  ```
  This tells the browser to refuse rendering your site inside any `<iframe>`. (You can set `X_FRAME_OPTIONS = "SAMEORIGIN"` if you need to embed your own pages).

#### 4. Other Built-in Middleware in `MIDDLEWARE`

- **`SecurityMiddleware`**: Enforces HTTPS (`SECURE_SSL_REDIRECT`), adds HSTS headers (`SECURE_HSTS_SECONDS`), sets `X-Content-Type-Options: nosniff` (prevents MIME-sniffing attacks), and enables browser XSS filtering headers.
- **`SessionMiddleware`**: Reads the session cookie and attaches `request.session`.
- **`CommonMiddleware`**: Handles URL normalization like `APPEND_SLASH` (redirecting `/posts` to `/posts/`) and blocks disallowed user agents.
- **`AuthenticationMiddleware`**: Attaches `request.user` to every incoming request using the session.
- **`MessageMiddleware`**: Enables cookie/session-based flash messages (`messages.success(request, ...)`).

### Writing Custom Middleware (Quick Example)

```python
class SimpleLogMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response  # Next middleware or view

    def __call__(self, request):
        # Runs BEFORE the view
        print(f"Incoming: {request.method} {request.path}")

        response = self.get_response(request)

        # Runs AFTER the view
        return response
```

---

## 5. What is WSGI?

**WSGI (Web Server Gateway Interface)** is the standard Python specification (PEP 3333) that defines how a web server talks to a Python web application.

Why does it matter?

- Web servers like **Nginx** are great at handling raw HTTP, TLS, and static files, but they don't know how to run Python code.
- Django's `python manage.py runserver` is a single-process dev server **never use it in production**.
- In production, a WSGI server like **Gunicorn** or **uWSGI** sits between Nginx and Django:
  ```
  Client ──▶ Nginx (reverse proxy) ──▶ Gunicorn (WSGI server) ──▶ Django (wsgi.py)
  ```
- Django's `wsgi.py` exposes a single `application` callable that Gunicorn imports and calls for each request:
  ```bash
  gunicorn myproject.wsgi:application
  ```

(Note: If you need WebSockets or async views, Django also provides `asgi.py` for **ASGI**, the async successor to WSGI, run with servers like Uvicorn.)

---

## 6. Models (`models.py`)

A model is a Python class that maps to a database table. Each attribute is a column; each instance is a row.

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    def __str__(self):
        return self.name


class Book(models.Model):
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")
    title = models.CharField(max_length=200)
    price = models.DecimalField(
        max_digits=6,
        decimal_places=2,
    )
    rating = models.IntegerField(
        default=5,
    )
    published_at = models.DateField(null=True, blank=True)
    is_active = models.BooleanField(default=True)
```

### What is `on_delete=models.CASCADE`?

When a referenced parent row (e.g., `Author`) is deleted, `on_delete` tells Django what to do with the child rows (`Book`).

- **`models.CASCADE`**: Delete the child rows too. If you delete an `Author`, all their `Book` rows are automatically deleted.
- **`models.PROTECT`**: Raises `ProtectedError` and blocks deleting the `Author` while any `Book` still points to them. (Safer for financial/order records).
- **`models.SET_NULL`**: Sets `author` to `NULL` on the `Book` (requires `null=True` on the field).
- **`models.SET_DEFAULT`**: Sets `author` to its `default` value.
- **`models.DO_NOTHING`**: Django does nothing (usually causes a database foreign-key error unless handled manually).

### Common Model Fields & Options

**Scalar Fields:**

- `CharField(max_length=...)`: Short strings. `max_length` is required.
- `TextField()`: Long text (no `max_length` required).
- `IntegerField()`, `FloatField()`, `DecimalField(max_digits=..., decimal_places=...)`: Use `DecimalField` for money, never `FloatField`.
- `BooleanField()`: `True` / `False`.
- `DateField()`, `DateTimeField()`: Use `auto_now_add=True` for creation timestamp, `auto_now=True` for last-updated timestamp.
- `EmailField()`, `URLField()`, `SlugField()`: Specialized `CharField`s with built-in validation.
- `JSONField()`: Stores JSON data natively.

**Relationship Fields:**

- `ForeignKey`: Many-to-one (many `Book`s → one `Author`).
- `ManyToManyField`: Many-to-many (e.g., `Book` ↔ `Tag`).
- `OneToOneField`: One-to-one (e.g., `User` ↔ `Profile`).

**Common Field Options:**

- `null=True`: Database column allows `NULL`. (Avoid on string fields; use `blank=True` with empty string `""` instead).
- `blank=True`: Form/serializer validation allows the field to be empty.
- `default=...`: Default value when creating a record.
- `unique=True`: Enforces uniqueness at the DB level.
- `choices=[("draft", "Draft"), ("pub", "Published")]`: Restricts allowed values.

### Validators

Validators are callables that check a field's value and raise `ValidationError` if it's invalid.

**Built-in (`django.core.validators`):**

- `MinValueValidator(limit)` / `MaxValueValidator(limit)`
- `MinLengthValidator(limit)` / `MaxLengthValidator(limit)`
- `RegexValidator(regex, message=...)`
- `EmailValidator()` / `URLValidator()`

**Custom Validator:**

```python
from django.core.exceptions import ValidationError

def validate_even(value):
    if value % 2 != 0:
        raise ValidationError(f"{value} is not an even number.")
```

---

## 7. Python Module vs Python Class

People often mix these up when reading Django imports:

- **Python Module**: A `.py` file (or a folder with `__init__.py`, which is a package) that groups related code—functions, classes, and variables.
- **Python Class**: A blueprint defined _inside_ a module using `class ...:` that you instantiate into objects.

**In Django:**

```python
from django.db import models
```

- `django.db.models` is a **module/package**.
- `models.Model` is a **class** inside that module.
- `models.CharField` is a **class** inside that module.
- When you write `class Book(models.Model):`, you are defining your own **class** inside your `blog/models.py` **module**, inheriting from Django's `Model` **class**.

---

## 8. Django ORM

The ORM (Object-Relational Mapper) lets you query and manipulate your database using Python instead of raw SQL.

### Using ORM Queries in Django Shell

Start the shell:

```bash
python manage.py shell
```

```python
from blog.models import Author, Book

# CREATE
author = Author.objects.create(name="Ada", email="ada@example.com")
book = Book(author=author, title="Intro to Engines", price=29.99, rating=5)
book.save()

# READ
Book.objects.all()                         # All books (returns a QuerySet)
Book.objects.get(id=1)                     # Single object (raises DoesNotExist / MultipleObjectsReturned)
Book.objects.filter(rating__gte=4)         # rating >= 4
Book.objects.filter(title__icontains="intro")  # Case-insensitive LIKE '%intro%'
Book.objects.exclude(is_active=False)      # WHERE NOT (is_active = False)
Book.objects.order_by("-price")            # ORDER BY price DESC
Book.objects.filter(author=author).exists() # Fast boolean check
Book.objects.count()                       # SELECT COUNT(*)

# UPDATE
book.price = 24.99
book.save()
Book.objects.filter(rating__lt=3).update(is_active=False)  # Bulk SQL UPDATE

# DELETE
book.delete()
```

### Turning ORM to SQL in Django Shell

Every `QuerySet` has a `.query` attribute you can print to see the exact SQL Django will run:

```python
qs = Book.objects.filter(rating__gte=4, is_active=True)
print(qs.query)
```

To see **all** SQL queries executed during a shell session (requires `DEBUG = True`):

```python
from django.db import connection
list(Book.objects.all())
print(connection.queries)
```

### Aggregations (`aggregate`)

`aggregate()` collapses the entire QuerySet into a **single summary dictionary**. Use it when you want one answer for the whole table/filter (e.g., total revenue, average price).

```python
from django.db.models import Avg, Count, Max, Min, Sum

stats = Book.objects.aggregate(
    total_books=Count("id"),
    avg_price=Avg("price"),
    max_price=Max("price"),
)
# {'total_books': 42, 'avg_price': Decimal('24.50'), 'max_price': Decimal('59.99')}
```

### Annotations (`annotate`)

`annotate()` adds a **calculated field to every object** in the QuerySet (equivalent to SQL `GROUP BY` per row). Use it when you want a summary value _per item_.

```python
from django.db.models import Count, Avg

authors = Author.objects.annotate(
    book_count=Count("books"),
    avg_book_price=Avg("books__price"),
)

for author in authors:
    print(author.name, author.book_count, author.avg_book_price)
```

You can also filter/order by annotated fields:

```python
Author.objects.annotate(book_count=Count("books")).filter(book_count__gte=5).order_by("-book_count")
```

---

## 9. Migrations

### What is a Migration File?

A migration file is an auto-generated Python file stored in `<app>/migrations/` (e.g., `0001_initial.py`, `0002_book_rating.py`). It contains a list of `operations` (`CreateModel`, `AddField`, `AlterField`, `DeleteModel`) that describe how to evolve the database schema.

### Why is it Needed?

- **Keeps DB and code in sync**: `models.py` only describes what your tables _should_ look like right now; migrations record _how to get there_ step by step.
- **Version control for your schema**: Team members and production servers can run `python manage.py migrate` and get the exact same table structure.
- **No manual `ALTER TABLE` scripts**: Django writes and tracks which migrations have already been applied in the `django_migrations` table.
- **Reversible**: You can roll back to an earlier migration if a deploy goes wrong.

### Key Migration Commands

```bash
python manage.py makemigrations          # Create migration files from models.py changes
python manage.py migrate                 # Apply pending migrations to the DB
python manage.py showmigrations          # List all migrations and [X] applied status
python manage.py sqlmigrate blog 0001    # Preview the raw SQL a migration will run
python manage.py migrate blog 0001       # Roll back blog app to migration 0001
```

---

## 10. SQL Transactions & Atomic Transactions

### What are SQL Transactions?

A **SQL transaction** is a sequence of one or more SQL operations treated as a single **all-or-nothing** unit of work. Either _all_ statements succeed and are saved (`COMMIT`), or if anything fails, _all_ of them are undone (`ROLLBACK`).

Classic example—transferring \$100 from Alice to Bob:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE name = 'Alice';
UPDATE accounts SET balance = balance + 100 WHERE name = 'Bob';
COMMIT;
```

If the server crashes or the second `UPDATE` fails, `ROLLBACK` ensures Alice doesn't lose \$100 without Bob receiving it.

Transactions follow **ACID** properties:

- **Atomicity**: All or nothing.
- **Consistency**: Database moves from one valid state to another (constraints respected).
- **Isolation**: Concurrent transactions don't corrupt each other's intermediate state.
- **Durability**: Once committed, changes survive crashes.

### What are Atomic Transactions in Django?

By default, Django runs in **autocommit** mode—every `.save()` or `.update()` is immediately committed as its own transaction.

`django.db.transaction.atomic` wraps multiple ORM operations into a single database transaction. If any exception is raised inside the block, Django **automatically rolls back** all DB changes made inside it.

**As a context manager:**

```python
from django.db import transaction

def transfer_funds(sender, receiver, amount):
    with transaction.atomic():
        sender.balance -= amount
        sender.save()

        receiver.balance += amount
        receiver.save()
```

**As a decorator (wraps the whole view/function):**

```python
@transaction.atomic
def create_order(request):
    ...
```

---

## 11. Django REST Framework (DRF)

Django by itself renders HTML templates. **Django REST Framework (DRF)** is the standard toolkit for building JSON REST APIs on top of Django.

### Setup

```bash
pip install djangorestframework
```

```python
# settings.py
INSTALLED_APPS = [
    ...
    "rest_framework",
]
```

### Core Building Blocks

1. **Serializers (`serializers.py`)**: Convert Django models/QuerySets into JSON (and validate incoming JSON back into Python/model instances).

```python
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ["id", "title", "author", "price", "rating"]
```

2. **Views (`views.py`)**: Handle API requests. Use `@api_view` for a simple function-based endpoint (or `ModelViewSet` for quick CRUD):

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from .models import Book
from .serializers import BookSerializer

@api_view(["GET"])
def book_list(request):
    books = Book.objects.all()
    serializer = BookSerializer(books, many=True)
    return Response(serializer.data)
```

Or with a `ModelViewSet` + router for automatic CRUD:

```python
from rest_framework import viewsets
from rest_framework.permissions import IsAuthenticatedOrReadOnly
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsAuthenticatedOrReadOnly]
```

3. **Routers (`urls.py`)**: Automatically generate REST URLs (`GET/POST /books/`, `GET/PUT/PATCH/DELETE /books/<id>/`) for ViewSets:

```python
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register("books", BookViewSet)

urlpatterns = router.urls
```

### Authentication & Permissions (Quick Config)

Configured globally in `settings.py` (or per-view via `permission_classes`):

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

- **Model validators + serializer validation**: Unlike `Model.save()`, DRF's `serializer.is_valid(raise_exception=True)` does run field and model validators automatically before saving.

---

## References

- [Django REST Framework Docs](https://www.django-rest-framework.org/)

- [Django Security Overview (4.0)](https://docs.djangoproject.com/en/4.0/topics/security/)
- [Django Model Field Reference (4.0)](https://docs.djangoproject.com/en/4.0/ref/models/fields/)
- [Django Validators Reference (4.0)](https://docs.djangoproject.com/en/4.0/ref/validators/)
- [Django Making Queries / ORM (4.0)](https://docs.djangoproject.com/en/4.0/topics/db/queries/)
- [Django Aggregation & Annotation (4.0)](https://docs.djangoproject.com/en/4.0/topics/db/aggregation/)
- [Django Migrations (4.0)](https://docs.djangoproject.com/en/4.0/topics/migrations/)
- [Django Database Transactions (4.0)](https://docs.djangoproject.com/en/4.0/topics/db/transactions/)
- [WSGI - Wikipedia](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface)
