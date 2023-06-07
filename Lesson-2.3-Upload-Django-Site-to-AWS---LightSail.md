
This lesson shows you how to publish a Django site on AWS LightSail

# Environment Setup

1. Create an AWS account

2. Choose LightSail

3. Create an Ubuntu Instance - OS only

4. Login in to terminal via ssh

# Setup A Firewall

```
sudo ufw app list 
sudo ufw allow OpenSSH
sudo ufw enable 
```

# Configuring Server

1. Update and Upgrade:

```
sudo apt-get update
sudo apt-get upgrade

sudo apt-get install python3-pip
sudo apt-get install nginx
sudo pip3 install virtualenv

sudo apt install python3-django

sudo pip install gunicorn
```

2. Create a new Django project:

```
django-admin startproject tutorial
```

3. Create a new gunicorn service by creating the following file:

```
sudo nano /etc/systemd/system/gunicorn.service
```

With:

 Note that `ExecStart` must be one line

```
[Unit]

Description=gunicorn daemon

After=network.target


[Service]

User=ubuntu

Group=www-data

WorkingDirectory=/home/ubuntu/tutorial

ExecStart=gunicorn --workers 3 --bind unix:/home/ubuntu/tutorial/tutorial.sock tutorial.wsgi:application


[Install]

WantedBy=multi-user.target
```

4. Go to `settings.py` and add IP address to ALLOWED_HOSTS

5. Start and enable gunicorn

```
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

6. Setup Nginx configuration:

Create a file:

```
sudo nano /etc/nginx/sites-available/tutorial
```

```
server {
    listen 80;
    server_name 3.111.214.53;


    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/tutorial/tutorial.sock;
    }
}
```

7. Do a symlink (Only once):

```
sudo ln -s /etc/nginx/sites-available/tutorial /etc/nginx/sites-enabled
```

8. Test Nginx:

```
sudo nginx -t
```

9. Restart Nginx 

```
sudo systemctl restart nginx
```

10. Allow Permissions (only once):

```
sudo ufw allow 'Nginx Full'
```

Run you IP address in your browser and you should now see the Django test project running.

# Upload Tropiko folder to server

Ref:

https://linuxhint.com/transfer-files-using-scp/

1. Upload the folder with the PEM key and SCP:

```
BBarsch@BBARSCH-NB1 MINGW64 ~/Downloads
$ scp -r -i LightsailDefaultKey-ap-south-1.pem tropiko2/ ubuntu@3.111.214.53:/home/ubuntu/
```

2. In the tropiko2 Django project update ALLOWED_HOSTS with IP address

3. Modify the gunicorn.service file to point to the new Django project:

```
[Unit]

Description=gunicorn daemon

After=network.target


[Service]

User=ubuntu

Group=www-data

WorkingDirectory=/home/ubuntu/tropiko2

ExecStart=gunicorn --workers 3 --bind unix:/home/ubuntu/tropiko2/tropiko2.sock tropiko2.wsgi:application


[Install]

WantedBy=multi-user.target
```

4. Modify the Nginx Site-Available `tutorial` file:

```
server {
    listen 80;
    server_name 3.111.214.53;

    location /static/ {
        root /home/ubuntu/tropiko2;
    }


    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/tropiko2/tropiko2.sock;
    }
}
```

5. Then do:

```
sudo systemctl stop gunicorn
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

6. Lastly:

```
sudo nginx -t
```

```
sudo systemctl restart nginx
```

Refresh your browser IP and check the site is running.


If static images do not show up do:

```
python3 manage.py collectstatic 
```


# Debugging


## 1 502 Error - Bad Gateway, NGinx does not have permissions:

Adjust permissions if necessary: If the permissions are incorrect, use sudo chown and sudo chmod commands to change the ownership and permissions accordingly. For example:

```
sudo chown ubuntu:www-data /home/ubuntu/tutorial/tutorial.sock to change the ownership of the socket file.
sudo chown -R ubuntu:ubuntu /home/ubuntu/tutorial to change the ownership of the directory and its contents.
sudo chmod g+x /home to add execute permissions for the group on the /home directory.

```

Check permissions

```
sudo ls -ld / /home /home/ubuntu /home/ubuntu/tutorial /home/ubuntu/tutorial/tutorial.sock
```

Final Fix:

```
ubuntu@ip-172-26-12-194:~$ sudo chmod 775 /home/ubuntu
ubuntu@ip-172-26-12-194:~$ sudo systemctl restart gunicorn
sudo systemctl restart nginx
```

## 2
https://serverfault.com/questions/892944/gunicorn-not-creating-socket-on-nginx

sudo systemctl status gunicorn

If NGINX is unable to communicate with Gunicorn for any of these reasons, it will respond with a 502 error, noting this in its access log (/var/log/nginx/access.log) as shown in this example:

# Change Default NGINX Page:

https://owlhowto.com/how-to-change-default-index-page-on-nginx/

# References:

https://www.youtube.com/watch?v=maEvGfJKWdU

https://www.skillsugar.com/how-to-deploy-django-with-nginx-gunicorn-to-live-server-ubuntu-2104
https://linuxhint.com/create_django_app_ubuntu/

http://www.learningaboutelectronics.com/Articles/How-to-run-a-django-website-on-a-live-server-with-linux.php


