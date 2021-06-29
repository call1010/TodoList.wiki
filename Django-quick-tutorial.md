- [Django documentation](https://docs.djangoproject.com/en/3.2/intro/tutorial01/)

# Getting started with Django

## Create a folder for your project
```
mkdir django_project
```
- then into the folder create a new folder backend
```
cd django_project
```
```
mkdir backend
```
## Create a django project
```
django-admin startproject backend
```
## Create the app called todo
```
python manage.py startapp todo
```
## Run django server
```
python manage.py runserver
```
## Database setup
### Create model (example)
```
from django.db import models

class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')

class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```
### Activate model
```
python manage.py makemigrations todo
```
```
python manage.py migrate
```
## Django Admin
### Create an admin user
```
python manage.py createsuperuser
```