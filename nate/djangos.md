### install django command
pip install django

### check version of django installed
python -m django --version

### the command-line utility for performing administrative tasks in the Django web framework
django-admin

### Create the directory structure for a new Django project
startproject == django-admin startproject project_name

### tree command to visualize the created project
cmd //c "cd %cd% && tree /F" (This converts your current Git Bash directory into something cmd understands.)

### run the server
python manage.py runserver

### create app inside your projec
python manage.py startapp app_name

### template inheritance
Template inheritance in Django is a feature that lets you build a base HTML layout and then reuse it across multiple pages, instead of rewriting the same structure over and over.
base.html

### passign urls in the template
dynamic routing
{% ulr 'blog-home' %}
<a class="nav-link active" href="{% url 'blog-home' %}">Home</a>