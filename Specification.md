# Concept

Must smoothly be added to the existing models the Django- and Pythonic way.

# Under the hood

Django [JSONField](https://docs.djangoproject.com/en/1.10/ref/contrib/postgres/fields/#jsonfield) uses Postgres jsonb that allows to implement and support even queries.

# How to add

**models.py**

```python
from django.db import models
from django.contrib.postgres.fields import JSONField


class Book(models.Model):
    name = models.CharField(max_length=255)
    data = JSONField()
```

**forms.py**

```python
from dynamic import forms


class BookForm(forms.ModelForm):
    """dynamic.forms.ModelForm knows how to render itself including fields
    """
    class Meta:
        model = Book
```

**admin.py**

```python
from django.contrib import admin
from dynamic.admin import DynamicModelAdmin
from books.models import Book

class BookAdmin(DynamicModelAdmin):
    pass


admin.site.register(BookAdmin, Book)
```

# Data structure for the JSONField

```json
{
    "fields": [
        {
            "name": "publisher",
            "type": "CharField",
            "value": "some text here",
            "max_length": 255
        },
    ]
}
```