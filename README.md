# Ex02 Django ORM Web Application
## Date:06.12.2026

## AIM
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).




## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
~~~
admin.py

from django.contrib import admin
from .models import student_DB,student_DBAdmin
admin.site.register(student_DB,student_DBAdmin)

models.py

from django.db import models
from django.contrib import admin
class student_DB(models.Model):
    Ref_No=models.IntegerField()
    Name=models.CharField(max_length=10)
    Dob=models.DateField()
    Email=models.EmailField()
    Percent=models.FloatField()
    Address=models.TextField()
    Hobbies=models.CharField(max_length=20)
class student_DBAdmin(admin.ModelAdmin):
    list_display=["Ref_No","Name","Dob"]

~~~


## OUTPUT

![alt text](<Screenshot 2026-12-06 232926.png>)


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
