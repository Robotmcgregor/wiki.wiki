## Setting up a Django project
1. Create a virtual environment with Django and psycopg2
1. Activate environment
1. In the Conda Powershell:
   - cd to project folder
   - django-admin startproject biomass
   - python manage.py migrate - (You may not need to apply a migrate - migrating a database)
   - python manage.py runserver

## Create an app withinproject.

python manage.py startapp app_name

### create view 

1. app/views.py

from django.http import HttpResponse

2.  Create your views here.

def index(request):
    return HttpResponse('<em>My Response</em>')

3. Link views on project/urls.py
from app_two import views

urlpatterns = [path(r'', views.index, name='index'),
    path("admin/", admin.site.urls),
]

4. Add to project/settings/py
# Application definition

INSTALLED_APPS = [
    "app_two"
]

5. call python manage.py runaserver

### Conect to an HTML template

1. Create a template project/folder
2. Create an app folder  project/template/app_name
3. create an inxex.html file project/template/app_name/index.html
4. in project/settings.py import os
5. CREATE TEMPLATE DIR PATH <- TEMPLATE_DIR = os.path.join(BASE_DIR , 'templates')
6. Add TEMPLATE_DIR to TEMPLATES dictionary <- "DIRS": [TEMPLATE_DIR, ],
7. create app urls.pt <- project/app_name create urls.py
8. enter in new urls.py

from django.urls import path
from app_two import views

urlpatterns = [
    path(r"", views.help, name="help"),
               ]

9. update project urls.py
from django.contrib import admin
from django.urls import path
from django.conf.urls import include
from app_two import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path(r'', views.index, name='index'),
    path(r'help/',include('app_two.urls'))
]

### Add static images
1. create a project/static sub dir
2. create a project/static/images sub dir
3. tell Django about the new sub dirs in settings.py <- static_dir = os.path.join(BASE_DIR, "static")
4. Add a static files list to settings.py <- 
STATICFILES_DIRS = [
    static_dir,
    ]
5. Add.jpg file to images dir





### Configure PostgreSQL

1. Within the projects settings.py file update the DATABASE dictionary.

DATABASES = {
    
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        # 'NAME': 'postgres',
        'NAME': 'biomass',
        'USER':'postgres',
        'PASSWORD':'password',
        'HOST':'localhost',
        'PORT':'', #set to default
            
    }
}

2. python manage.py migrate - to migrate updates to the database 
3. python manage.py createsuperuser (admin)


### Create an app within the Django application

1. python manage.py startapp first_app


## Conda related errors

1. pip install postgres will install psycopg2 & psycopg2-binary if configuration fails


# Running app

python manage.py runserver

