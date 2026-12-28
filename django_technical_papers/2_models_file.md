# Technical Paper 2: Django Models File

## Introduction

The `models.py` file describes the data of an application.
A model is a Python class.

| Python | Database |
|---|---|
| Model class | Table |
| Field | Column |
| Object | Row |

---

## 1. Creating a Model

```python
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()

    def __str__(self):
        return self.name
```

This creates a student table with `id`, `name` and `age` columns.
Django adds the `id` column automatically.
The `__str__` method shows the name instead of an unclear object label.

After writing a model, run:

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 2. Relationships

### 2.1 Many-to-one

Many books can belong to one author.

```python
class Author(models.Model):
    name = models.CharField(max_length=100)


class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

### 2.2 One-to-one

One person has one passport.

```python
class Person(models.Model):
    name = models.CharField(max_length=100)


class Passport(models.Model):
    person = models.OneToOneField(Person, on_delete=models.CASCADE)
    number = models.CharField(max_length=20, unique=True)
```

### 2.3 Many-to-many

One course has many students, and one student joins many courses.

```python
class Course(models.Model):
    title = models.CharField(max_length=100)
    students = models.ManyToManyField(Student)
```

---

## 3. on_delete=CASCADE

`on_delete` tells Django what to do when the parent record is deleted.

`CASCADE` means delete the child records also.

```python
author = Author.objects.create(name="Ravi")
Book.objects.create(title="Python", author=author)
Book.objects.create(title="Django", author=author)

author.delete()
```

Result: the author and both books are deleted.

### Other options

| Option | What happens |
|---|---|
| `CASCADE` | Child records are deleted |
| `PROTECT` | Parent cannot be deleted |
| `RESTRICT` | Deletion is blocked, with some cascade exceptions |
| `SET_NULL` | Link becomes empty |
| `SET_DEFAULT` | Link gets the default value |
| `DO_NOTHING` | Django takes no action |

### SET_NULL example

```python
author = models.ForeignKey(
    Author,
    on_delete=models.SET_NULL,
    null=True,
)
```

`null=True` is required here.

---

## 4. Fields

A field decides what type of data a column can store.

### Text fields

```python
name = models.CharField(max_length=100)
about = models.TextField()
email = models.EmailField(unique=True)
website = models.URLField(blank=True)
```

### Number fields

```python
quantity = models.IntegerField()
rating = models.FloatField()
price = models.DecimalField(max_digits=8, decimal_places=2)
```

Use `DecimalField` for money because it is exact.

### Date and other fields

```python
birth_date = models.DateField()
created_at = models.DateTimeField(auto_now_add=True)
updated_at = models.DateTimeField(auto_now=True)
is_active = models.BooleanField(default=True)
photo = models.ImageField(upload_to="photos/")
resume = models.FileField(upload_to="files/")
```

`ImageField` needs the Pillow library.

### Common field options

| Option | Meaning |
|---|---|
| `null` | Database can store NULL |
| `blank` | Form field can be empty |
| `default` | Value used if none is given |
| `unique` | No two rows can have the same value |
| `choices` | Allowed list of values |

---

## 5. Validators

A validator is a check on a value.
If the value is wrong, it raises `ValidationError`.

### Built-in validators

```python
from django.core.validators import (
    MaxValueValidator,
    MinLengthValidator,
    MinValueValidator,
)


class Employee(models.Model):
    name = models.CharField(
        max_length=50,
        validators=[MinLengthValidator(3)],
    )
    age = models.IntegerField(
        validators=[MinValueValidator(18), MaxValueValidator(60)],
    )
```

### Custom validator

```python
from django.core.exceptions import ValidationError


def validate_even(value):
    if value % 2 != 0:
        raise ValidationError("Enter an even number.")


class Seat(models.Model):
    number = models.IntegerField(validators=[validate_even])
```

### Running validators

```python
seat = Seat(number=3)
seat.full_clean()  # raises ValidationError
```

`save()` does not call validators automatically.
Model forms call them during `is_valid()`.

---

## 6. Python Module and Class

### Module

A module is a Python file ending in `.py`.

```python
# calculator.py
def add(a, b):
    return a + b
```

```python
# main.py
import calculator

print(calculator.add(2, 3))  # 5
```

### Class

A class is a blueprint for creating objects.

```python
class Car:
    def __init__(self, colour):
        self.colour = colour


my_car = Car("red")
print(my_car.colour)  # red
```

### Difference

| Module | Class |
|---|---|
| Is a file | Is defined with `class` |
| Loaded using `import` | Used to create objects |
| Groups related code | Groups data and behaviour |
| Usually loaded once per program | Can create many objects |

---

## References

- https://docs.djangoproject.com/en/stable/ref/models/fields/
- https://docs.djangoproject.com/en/stable/ref/validators/
