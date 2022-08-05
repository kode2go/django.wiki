In this lesson we are going to upload our website to the cloud so anyone can access it

# Create an account on PythonAnywhere

1. Go to pythonanywhere and create a free beginner account: https://www.pythonanywhere.com/registration/register/beginner/

![image](https://user-images.githubusercontent.com/29664888/183083540-22930f85-52b3-4280-9b3f-cd8d2a031d06.png)

2. Once you have created an account you can do the introductory tour. Then you will see your dashboard:

![image](https://user-images.githubusercontent.com/29664888/183083843-ba90644b-d519-40cf-9a8e-a427fad6cc27.png)

3. Go to `Open Web tab`

![image](https://user-images.githubusercontent.com/29664888/183083932-d3f5e40a-1c9f-408f-a9d4-c92301c0fec6.png)

4. Then click on `Add a new web app`:

![image](https://user-images.githubusercontent.com/29664888/183084011-5bd0c4c1-cbcb-4eee-ad51-7004c630f59f.png)

5. Click `Next`:

![image](https://user-images.githubusercontent.com/29664888/183084096-0c0ce347-200a-49d5-86c7-3baa3a8b8c1f.png)

6. Then click on `Django`:

![image](https://user-images.githubusercontent.com/29664888/183084196-540a4373-965f-42c8-bbb6-f9f357d2657a.png)

7. Then click on `Python 3.9 (Django 3.2.3)`:

![image](https://user-images.githubusercontent.com/29664888/183084288-0018dc0f-1e26-40f7-860f-ec6a0504e2e7.png)

8. Choose your `Project Name` and `Directory`:

![image](https://user-images.githubusercontent.com/29664888/183084422-50e09e90-15b4-40b8-8bc6-15ae73ce2291.png)

Then wait for your new Django environment to be created.

9. Now open as a new window the `djangoninja41.pythonanywhere.com` link on the page to see the new Django site running:

![image](https://user-images.githubusercontent.com/29664888/183084730-8fc8cc48-24a3-44a2-8b85-04544f69228e.png)

Website running live on the cloud:

![image](https://user-images.githubusercontent.com/29664888/183084824-6135e904-601d-4e1c-a8c8-26f70d1526f7.png)

10. Now go back to the `Web tab`:

![image](https://user-images.githubusercontent.com/29664888/183084922-ce3c0e2d-6267-4180-a106-07cff97a5df3.png)

11. And then go to `Files`:

![image](https://user-images.githubusercontent.com/29664888/183084974-e504eb9a-6a96-4198-8367-94cba4824a3f.png)

12. Then click on `mysite/`:

![image](https://user-images.githubusercontent.com/29664888/183085068-285b0fca-5147-4ca1-999b-0bef57207837.png)

![image](https://user-images.githubusercontent.com/29664888/183085089-839743c1-430e-451d-8bb9-fecef77c1068.png)

13. Click on the `mysite/` folder and then click on `settings.py`:

![image](https://user-images.githubusercontent.com/29664888/183085253-607e4847-51c2-43de-a046-76bb145f4581.png)

![image](https://user-images.githubusercontent.com/29664888/183085315-c2c2e009-1c47-4487-b28c-5b61d5daf4d9.png)

14. In `settings.py` add the following:

14.1 At the beginning of the file:

```python
import os
```

14.2 Under the `TEMPLATES = [...]` section update `DIRS : []` with:

```python
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
```

And then save the file:

![image](https://user-images.githubusercontent.com/29664888/183085915-8e52bb52-cfda-4e38-ba9b-a2f0821f1b10.png)


15. Click on `urls.py` and add the following code:

```python
"""tropika URL Configuration

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/3.2/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
"""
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

And then save the file:

![image](https://user-images.githubusercontent.com/29664888/183086170-b1a9a1fc-3ae5-424f-98c5-b970dbe9e63e.png)

16. Now on your local machine where you got your website working in lesson 2.1, zip the `static` and `templates` folders. Again, you can find the folders here:
https://github.com/kode2go/django/tree/main/lesson2/tropiko

17. Now go back to the `mysite/` folder and upload the `static.zip` file and `templates.zip`

![image](https://user-images.githubusercontent.com/29664888/183090656-f1e71849-4184-4236-99e7-5e7f754ab470.png)

18. Then click on `Open Bash console here` so you will see the following. Now type `unzip static.zip` so you will see:

![image](https://user-images.githubusercontent.com/29664888/183087723-328a9f44-7e89-4e51-ae70-040055f079d5.png)

19. Now type `unzip templates.zip` so you will see the following:

![image](https://user-images.githubusercontent.com/29664888/183091099-282bc603-fb4e-47c5-9c9a-0326caf133b7.png)

20. Now at the top right of the screen click on `Files`:

![image](https://user-images.githubusercontent.com/29664888/183091269-84f8ca93-406c-4baa-b4bf-235682dbe0ec.png)

21. Then click on `mysite/`:

![image](https://user-images.githubusercontent.com/29664888/183091353-9f39ac7b-0c82-4bfe-8f5e-d855a0cb7363.png)

22. Delete the `static.zip` and `templates.zip` files:

![image](https://user-images.githubusercontent.com/29664888/183091484-38625afa-1d9c-4e30-81ae-96159e43329c.png)

23. Now go to the `Web` tab:

![image](https://user-images.githubusercontent.com/29664888/183091551-9029b1d8-c2e0-42ec-a2ca-6e4c53386cc3.png)

24. Click on `Reload djangoninja41.pythonanywhere.com`:

![image](https://user-images.githubusercontent.com/29664888/183091642-dc6476f0-fa49-4fcd-8e8b-7fc29a1dd7da.png)

25. Then click on the link `djangoninja41.pythonanywhere.com` so you will see your live site:

![image](https://user-images.githubusercontent.com/29664888/183091827-d800c6c4-363f-4ce2-9571-afc485b8e1d2.png)

Well done if you got this far!

Note, that this a beginner account so your site will only be up for 3 months. If you upgrade your account to a paid one it will be live permanently. 





























