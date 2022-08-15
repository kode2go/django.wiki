
This lesson shows you how to publish a Flast App on Ubuntu VM

![image](https://user-images.githubusercontent.com/29664888/184581149-b2a7c871-c6a0-4294-af99-12b8751fb3f5.png)

![image](https://user-images.githubusercontent.com/29664888/184581181-c646b604-392b-4214-b5c1-bf82aa2bbf69.png)

# Environment Setup

1. Download vm ware player

2. Download ubuntu OS for vmware

3. Create an Ubuntu VM in VMware
3.1 Switch to bridged networking mode, make that change in the Virtual Machine Control Panel (Edit > Virtual Machine Settings)

4. Run Ubuntu VM

5. Update and upgrade ubuntu:

5.1 Fetch update software list by running the `sudo apt-get update` command

5.2 Update Ubuntu software by running the `sudo apt-get upgrade` command

5.3 Finally, reboot the Ubuntu box by running the `sudo reboot` command.

See separate lesson on the environment setup here.

# Setup A Firewall

```
sudo apt-get install openssh-server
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
sudo apt install python3-venv

```

2. Setup Virtual Environment:

```
mkdir ~/myproject
cd ~/myproject
python -m venv myprojectenv
source myprojectenv/bin/activate
pip install wheel
pip install gunicorn flask
```

3. Create a new flask project:

```
nano ~/myproject/myproject.py
```

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "<h1 style='color:blue'>Hello There!</h1>"

if __name__ == "__main__":
    app.run(host='0.0.0.0')
```

You should have a UFW firewall enabled. To test the application, first you need to allow access to port 5000:

```
sudo ufw allow 5000
```

Then test your flask application:

```
python myproject.py
```

Get your vm IP with ip addr, now go to your host machine and open a browser and enter `ip_address:5000`

You should see:

![image](https://user-images.githubusercontent.com/29664888/184580397-a7141e13-ac54-4b03-b0a4-2c06f6c80eb1.png)


4. Create a WSGI Entry Point wiht gunicorn service:

Create a new file:

```
nano ~/myproject/wsgi.py
```

with:

```python
from myproject import app

if __name__ == "__main__":
    app.run()
```

Now try to serve the application with Gunicorn with:

```
gunicorn --bind 0.0.0.0:5000 wsgi:app
```

And test on your host machine again with the same IP.

Now `deactivate` the venv.

Now create a file:

```
sudo nano /etc/systemd/system/myproject.service
```

With:

```
[Unit]
Description=Gunicorn instance to serve myproject
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/myproject
Environment="PATH=/home/ubuntu/myproject/myprojectenv/bin"
ExecStart=/home/ubuntu/myproject/myprojectenv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app

[Install]
WantedBy=multi-user.target
```

Then start and enable gunicorn:

```
sudo systemctl start myproject
sudo systemctl enable myproject
sudo systemctl status myproject

```

 Note that `ExecStart` must be one line


6. Setup Nginx configuration:

Create a file:

```
sudo nano /etc/nginx/sites-available/myproject
```

With:

```
server {
    listen 80;
    server_name your_domain www.your_domain;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/myproject/myproject.sock;
    }
}
```

7. Do a symlink (Only once):

```
sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled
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

Run the IP address in the host browser without the 5000 port number and you should now see the Flask test project running.

# Ref

https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04

https://faun.pub/deploy-flask-app-with-nginx-using-gunicorn-7fda4f50066a

https://medium.com/ymedialabs-innovation/deploy-flask-app-with-nginx-using-gunicorn-and-supervisor-d7a93aa07c18

# Debugging:

    sudo less /var/log/nginx/error.log: checks the Nginx error logs.
    sudo less /var/log/nginx/access.log: checks the Nginx access logs.
    sudo journalctl -u nginx: checks the Nginx process logs.
    sudo journalctl -u myproject: checks your Flask app’s Gunicorn logs.


