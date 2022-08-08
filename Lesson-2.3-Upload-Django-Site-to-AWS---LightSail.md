
This lesson shows you how to publish a Django site on AWS LightSail

# Environment Setup

1. Create an AWS account

2. Choose LightSail

3. Create an Ubuntu Instance - OS only

4. Login in to terminal via ssh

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

3. Create a new gunicorn service:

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

# Debugging

https://serverfault.com/questions/892944/gunicorn-not-creating-socket-on-nginx

sudo systemctl status gunicorn

If NGINX is unable to communicate with Gunicorn for any of these reasons, it will respond with a 502 error, noting this in its access log (/var/log/nginx/access.log) as shown in this example:

# Change Default NGINX Page:

https://owlhowto.com/how-to-change-default-index-page-on-nginx/

# Transfer Files With SCP pem

https://linuxhint.com/transfer-files-using-scp/

BBarsch@BBARSCH-NB1 MINGW64 ~/Downloads
$ scp -r -i LightsailDefaultKey-ap-south-1.pem tropiko2/ ubuntu@3.111.214.53:/home/ubuntu/

