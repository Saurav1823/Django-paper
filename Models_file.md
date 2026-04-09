

# Django Technical Paper

## Introduction

This document discusses the fundamentals of Django models, different `on_delete` behaviors, field types, validators, and basic Python concepts such as modules and classes. These concepts form the foundation of backend development using Django.

---

## 1. Django Models File

In Django, the `models.py` file is used to define how data is structured and stored in the database. Each model corresponds to a database table, and its attributes define the table’s columns.

### Example

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
```

### Key Points

* Each model represents a table in the database
* Model fields correspond to table columns
* Models are defined as Python classes
* Django ORM handles database interactions

---

## 2. Understanding `on_delete=CASCADE`

The `on_delete` parameter specifies how Django should handle the deletion of related objects.

### CASCADE Behavior

When a parent record is removed, all dependent child records are automatically deleted as well.

### Example

```python
class Course(models.Model):
    name = models.CharField(max_length=100)

class Student(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
```

### Explanation

* Deleting a `Course` instance
* Will also remove all `Student` records linked to that course

### Other `on_delete` Options

* `CASCADE` → Removes related records
* `PROTECT` → Blocks deletion if related objects exist
* `SET_NULL` → Assigns NULL to the field
* `SET_DEFAULT` → Assigns a default value
* `DO_NOTHING` → No automatic action is taken

---

## 3. Django Fields

Fields define the type of data stored for each column in a database table.

### Common Field Types

* `CharField` → Used for short text
* `TextField` → Suitable for long text
* `IntegerField` → Stores integer values
* `FloatField` → Stores decimal numbers
* `BooleanField` → Stores True/False values
* `DateField` → Stores date
* `DateTimeField` → Stores date and time
* `EmailField` → Validates email format
* `URLField` → Validates URLs
* `FileField` → Handles file uploads
* `ImageField` → Handles image uploads
* `ForeignKey` → Defines one-to-many relationships
* `OneToOneField` → Defines one-to-one relationships
* `ManyToManyField` → Defines many-to-many relationships

### Example

```python
name = models.CharField(max_length=100)
email = models.EmailField()
created_at = models.DateTimeField(auto_now_add=True)
```

---

## 4. Validators in Django

Validators are used to enforce specific rules on data before it is stored in the database.

### Built-in Validators

* `MaxValueValidator` → Restricts maximum value
* `MinValueValidator` → Restricts minimum value
* `MaxLengthValidator` → Limits maximum length
* `MinLengthValidator` → Ensures minimum length
* `EmailValidator` → Checks valid email format
* `URLValidator` → Checks valid URL format
* `RegexValidator` → Validates custom patterns

### Example

```python
from django.core.validators import MinValueValidator, MaxValueValidator

age = models.IntegerField(validators=[MinValueValidator(18), MaxValueValidator(60)])
```

### Purpose

* Maintain data accuracy
* Prevent invalid inputs
* Improve overall data quality

---

## 5. Python Module vs Python Class

### What is a Python Module?

A module is simply a Python file that contains reusable code such as functions, variables, or classes.

#### Example

```python
# file: math_utils.py
def add(a, b):
    return a + b
```

### Key Points

* A module is a `.py` file
* Helps in organizing code logically
* Can be imported into other programs

---

### What is a Python Class?

A class is a structure used to create objects and define their properties and behavior.

#### Example

```python
class Car:
    def __init__(self, name):
        self.name = name
```

### Key Points

* Acts as a blueprint for objects
* Encapsulates data and behavior
* Supports object-oriented programming

---

## Difference Between Module and Class

* Module → A file that contains Python code
* Class → A template used to create objects
* Modules help in organizing code
* Classes help in implementing object-oriented design
* A module can contain multiple classes
* A class exists inside a module

---
