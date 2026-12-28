# Technical Paper 3: Django ORM

## Introduction

ORM means Object Relational Mapper.
It lets us work with a database using Python code.
Django turns that code into SQL.

---

## 1. Sample Models

The examples use an app called `library`.

```python
from django.db import models


class Author(models.Model):
    name = models.CharField(max_length=100)


class Book(models.Model):
    title = models.CharField(max_length=200)
    price = models.IntegerField()
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

Run the migrations before using them.

---

## 2. ORM Queries in Django Shell

Open the shell:

```bash
python manage.py shell
```

Import the models:

```python
from library.models import Author, Book
```

### 2.1 Create

```python
ravi = Author.objects.create(name="Ravi")
sita = Author.objects.create(name="Sita")

Book.objects.create(title="Python", price=300, author=ravi)
Book.objects.create(title="Django", price=500, author=ravi)
Book.objects.create(title="SQL", price=200, author=sita)
```

### 2.2 Read

```python
Book.objects.all()                    # all books
Book.objects.get(title="SQL")         # exactly one book
Book.objects.filter(price__gt=250)    # price above 250
Book.objects.exclude(price=500)       # all except price 500
Book.objects.order_by("-price")       # highest price first
Book.objects.count()                  # number of books
Book.objects.first()                  # first book
```

`get()` raises an error if it finds no record or more than one.

### 2.3 Lookups

```python
Book.objects.filter(title__icontains="py")
Book.objects.filter(title__startswith="D")
Book.objects.filter(price__range=(200, 400))
Book.objects.filter(author__name="Ravi")
```

### 2.4 Update

```python
book = Book.objects.get(title="SQL")
book.price = 250
book.save()
```

### 2.5 Delete

```python
book = Book.objects.get(title="SQL")
book.delete()
```

---

## 3. Turning ORM into SQL

Use the `query` attribute.

```python
books = Book.objects.filter(price__gt=250)
print(books.query)
```

Output is similar to:

```sql
SELECT id, title, price, author_id
FROM library_book
WHERE price > 250;
```

The real output shows full column names.
It is useful for learning and finding problems.

---

## 4. Aggregations

Aggregation calculates one summary from many rows.

```python
from django.db.models import Avg, Count, Max, Min, Sum

Book.objects.aggregate(total=Sum("price"))
Book.objects.aggregate(average=Avg("price"))
Book.objects.aggregate(highest=Max("price"), lowest=Min("price"))
Book.objects.aggregate(number=Count("id"))
```

The result is a dictionary.

```python
{"highest": 500, "lowest": 300}
```

---

## 5. Annotations

Annotation adds a calculated value to each object.

```python
authors = Author.objects.annotate(book_count=Count("book"))

for author in authors:
    print(author.name, author.book_count)
```

Total price of books for each author:

```python
authors = Author.objects.annotate(total=Sum("book__price"))
```

### Difference

| Aggregate | Annotate |
|---|---|
| Gives one summary | Gives a value per object |
| Returns a dictionary | Returns a QuerySet |

---

## 6. Migration Files

A migration file is a Python file that records database structure changes.

### Why is it needed?

- To create and change tables
- To keep a history of changes
- To share the same structure with a team
- To move back to an earlier version

### Commands

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
python manage.py sqlmigrate library 0001
```

### Example migration

```python
from django.db import migrations, models


class Migration(migrations.Migration):
    dependencies = [("library", "0001_initial")]

    operations = [
        migrations.AddField(
            model_name="book",
            name="pages",
            field=models.IntegerField(default=0),
        ),
    ]
```

This adds a `pages` column to the book table.

---

## 7. SQL Transactions

A transaction is a group of database operations treated as one unit.

| Command | Meaning |
|---|---|
| `BEGIN` | Start |
| `COMMIT` | Save changes |
| `ROLLBACK` | Cancel changes |

```sql
BEGIN;
UPDATE account SET balance = balance - 500 WHERE id = 1;
UPDATE account SET balance = balance + 500 WHERE id = 2;
COMMIT;
```

### ACID properties

- **Atomicity:** all steps happen or none happen.
- **Consistency:** database rules remain valid.
- **Isolation:** transactions are kept from interfering, based on the isolation level.
- **Durability:** saved changes remain after a crash.

---

## 8. Atomic Transactions

Atomic means all or nothing.
Django provides `transaction.atomic()`.

```python
from django.db import transaction


def transfer(sender_id, receiver_id, amount):
    if amount <= 0:
        raise ValueError("Amount must be positive")

    with transaction.atomic():
        sender = Account.objects.select_for_update().get(id=sender_id)

        if sender.balance < amount:
            raise ValueError("Not enough money")

        sender.balance -= amount
        sender.save()

        receiver = Account.objects.select_for_update().get(id=receiver_id)
        receiver.balance += amount
        receiver.save()
```

`Account` is a model with a `balance` field.
If any step raises an error, all changes are cancelled.
`select_for_update()` locks the row on databases that support it.

---

## Conclusion

Django ORM makes database work simple.
It supports queries, summaries, migrations and safe transactions.

## References

- https://docs.djangoproject.com/en/stable/topics/db/queries/
- https://docs.djangoproject.com/en/stable/topics/db/aggregation/
- https://docs.djangoproject.com/en/stable/topics/db/transactions/
