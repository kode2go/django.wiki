Now you must have seen that our site we created from lesson 2, is very basic. And we actually want something that looks like this:

![image](https://user-images.githubusercontent.com/29664888/183078352-27f69e4f-ada4-4149-8ca0-8c9672bb5f3a.png)

Here is the link to a live template of the site:

https://www.free-css.com/free-css-templates/page279/tropiko

Go ahead and download and unzip the folder so you should have the following files and folders:

https://www.free-css.com/assets/files/free-css-templates/download/page279/tropiko.zip

```
tropiko-html:
- css/
- images/
- js/
- contact.html
- fruit.html
- index.html
- service.html
```

If you click on `index.html` or any of the `html` files they will open up in a browser.

So this site is a free template website that is only made up of HTML, CSS, JS and images. It is not actually a site that works, we need Django to do that for us. This is what you will do in the real world, you won't be designing the HTML pages from scratch you will most likely use a template. So in this lesson we are going to focus on how to integrate this template into our Django project.

So we are going to follow the following steps:

## Building your HTML Front End Site

1. Create a new Django project called `tropiko`:

```python
django-admin startproject tropiko
```

2. Do a migrate:

```python
python manage.py migrate
```

3. In `settings.py`


3.1 Add `import os` at the top of the file:

```python
import os
```

3.2 Under the `TEMPLATES = [...]` section update `DIRS : []` with:

```python
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
```

3.3 At the bottom of the file add:

```python
STATIC_URL = '/static/'
STATICFILES_DIRS = [ os.path.join(BASE_DIR,'static')]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

5. Now go to `tropiko/urls.py` file and add the following:

```python
from django.contrib import admin
from django.urls import path
from django.shortcuts import render

def store(request):
    context = {}
    return render(request, 'index.html', context)

def fruit(request):
    context = {}
    return render(request, 'fruit.html', context)

def service(request):
    context = {}
    return render(request, 'service.html', context)

def contact(request):
    context = {}
    return render(request, 'contact.html', context)

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', store, name='store'),
    path('fruit/', fruit, name='fruit'),
    path('service/', service, name='service'),
    path('contact/', contact, name='contact'),
]
```

7. Create a `static` folder in the same directory as `manage.py`

- Copy all the `css`,`images`, and `js` folders into the static folder you just created.

8. Create a `templates` folder in the same directory as `manage.py`

- Copy the `html` files into this folder

9. Run your server and you should see this in your browser when you go to the url `http://127.0.0.1:8000/`:

![image](https://user-images.githubusercontent.com/29664888/183080059-4392643e-e707-4fa0-9411-aad0a433d806.png)

The site is there but the `html` files are not serving the `static` file correctly yet.

10. Go into `index.html` and do a find and replace for the following:

```
sed -i 's/js\//\/static\/js\//g; s/css\//\/static\/css\//g; s/images\//\/static\/images\//g' index.html
```

- Find: `js/` -> Replace: `/static/js/`
- Find: `css/` -> Replace: `/static/css/`
- Find: `images/` -> Replace: `/static/images/`

Now run your server again and you should see the CSS, JS, and Images appear.

![image](https://user-images.githubusercontent.com/29664888/183081998-9d9dafc5-2f48-45c5-98fb-869434f2204f.png)


Now do the same find and replace for the other `html` files.

11. If you click on the menu items you will noticed that they do not redirect correctly as you need to update them. Go to `index.html` and replace:

```html
                <li class="nav-item active">
                  <a class="nav-link" href="index.html">Home <span class="sr-only">(current)</span></a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="fruit.html"> Fruits</a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="service.html"> Services </a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="contact.html">Contact us</a>
                </li>
```

With

```html
                <li class="nav-item active">
                  <a class="nav-link" href="{% url 'store'  %}">Home <span class="sr-only">(current)</span></a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="/fruit/"> Fruits</a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="/service/"> Services </a>
                </li>
                <li class="nav-item">
                  <a class="nav-link" href="/contact/">Contact us</a>
                </li>
``` 

Do the same for the other `html` files.

And that is your site is now running locally...let us know put it on a cloud!

Enjoy!

The full working project can be found here:
https://github.com/kode2go/django/tree/main/lesson2

# Notes

## File Structure

The folder structure we proposed is not ideal as an app should have been created. But it can be complex for new students to understand that just yet so we went with the quickest and easiest way to create the site. See this site for references on best practices for folder structure:

https://learndjango.com/tutorials/template-structure

## Free HTML Templates

https://www.free-css.com/free-css-templates

https://www.tooplate.com/

https://startbootstrap.com/themes?showPro=false&showVue=false&showAngular=false



