## AMA 23rd Nov, 2026

### 1. Can Django work with databases other than SQLite3?

Yes. Django supports PostgreSQL, MySQL, Oracle and SQLite. We can configure the database in `settings.py` using the `DATABASES` setting. Django ORM allows us to interact with different databases using Python code.

### 2. What is CRUD?

CRUD stands for Create, Read, Update and Delete. These are the four basic operations performed on database records.

### 3. What is caching?

Caching is a technique of storing frequently accessed data temporarily so it can be retrieved faster without repeatedly processing the same request or querying the database.

### 4. What is the base class used for creating models in Django?

`django.db.models.Model` is the base class used to create Django models. Every model inherits from this class and represents a database table.

### 5. What is the difference between querySelector() and querySelectorAll() in JavaScript?

`querySelector()` returns the first matching element, whereas `querySelectorAll()` returns all matching elements as a static NodeList.

### 6. What is the purpose of include() in Django?

`include()` is used to include URL patterns from another application's `urls.py` file into the main URL configuration. It helps organize URLs app-wise.

### 7. Which architecture is used in Django?

Django follows the MVT (Model-View-Template) architecture. Model handles data, View handles application logic, and Template handles presentation.

### 8. How do we create database tables in Django?

First, define models by inheriting from `models.Model`. Then run `python manage.py makemigrations` to generate migration files and `python manage.py migrate` to apply them to the database.

### 9. What is the difference between a view and a template in Django?

A view contains Python logic, processes requests and prepares data. A template defines how that data is displayed to the user, usually through HTML.

### 10. How do we create dynamic URLs in HTML using Django?

We use Django's `{% url %}` template tag to generate URLs dynamically using URL names and parameters.

Example: `{% url 'polls:detail' question.id %}`

### 11. What is HttpResponse?

`HttpResponse` is a class from `django.http` used by views to return an HTTP response to the client. It can contain HTML, text or other response content.

### 12. What is a URL dispatcher in Django?

A URL dispatcher maps incoming URL requests to their corresponding view functions or classes using URL patterns defined in `urls.py`.

### 13. What is the purpose of settings.py in Django?

`settings.py` contains the project's configuration, including installed apps, database settings, middleware, templates, static files and security settings.

### 14. What is the difference between GET and POST methods?

GET is used to retrieve data from the server, with parameters generally passed through the URL. POST is used to send data to the server through the request body, commonly for form submissions.

In Django, we access them using `request.GET` and `request.POST`, respectively.
