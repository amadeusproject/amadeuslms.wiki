## 1. Docker

Docker is a software container platform, which is a way to "package" software in a format that runs in isolation from the operating system, unlike virtual machines, that fit the entire operating system.

We use Docker to eliminate problems related to the famous case of "works on my machine", because its execution does not depend of the User's operating system, ensuring the system runs efficiently and the same way every time someone runs it


## 1.1 Docker Installation:

Docker has a Daemon to manage containers. It's installation has an official documentation and can be checked on these pages:

[Installing Docker on Windows](https://docs.docker.com/docker-for-windows/)

[Installing Docker on  Mac OSX](https://docs.docker.com/docker-for-mac/)

[Installing Docker on  Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)

## 2. Importing AmadeusLMS Docker container 

With Docker installed, it's possible to import a pre-configured AmadeusLMS image with the following commands:

Download the image directly from the AmadeusLMS repository:
 
**In case that you're using Windows, it's not necessary to use the 'sudo' command** 
``` bash
sudo docker pull filipecmedeiros/amadeus:1.0
```
Run the container:
``` bash
sudo docker run -itp 8000:80 filipecmedeiros/amadeus:1.0
```
Start the Postgres database and the Nginx webserver: 
``` bash
/etc/init.d/postgresql start
/etc/init.d/nginx start
``` 

Obs.: Wait until the server starts.

Run the Amadeus:
``` bash
cd /home/amadeuslms/
gunicorn amadeus.wsgi:application
```

To leave Docker and continue with the AmadeusLMS running in the container, press `ctrl + p + q`.

## 3. Exporting the Docker container with the Amadeus 

To generate your own image of the Amadeus, we provide an example using Ubuntu 16.04 LTS + Postgres + Nginx:

### 3.1 Preparing the container
Download an Ubuntu image:
``` bash
sudo docker pull ubuntu:16.04
```
Run the container from the Ubuntu image that have just been downloaded:

``` bash
sudo docker run -itp 8000:80 ubuntu:16.04
```
Before downloading any software, it's necessary to update the Ubuntu: 

``` bash
apt-get update
```
The default language used is ASCII, so, do the migration to UTF-8:
``` bash
export LANG=C.UTF-8
```
After these steps, the container is ready to download the dependencies: 
``` bash
apt-get install nano gettext nginx python3 python3-pip git postgresql postgresql-contrib libpq-dev
python3-dev
```
When the installation is finished, start the Postgres database:
``` bash
/etc/init.d/postgresql start
```
Start the Nginx webserver:
``` bash
/etc/init.d/nginx start
```
### 3.2 Preparating the Postgres database

Log in as Postgres admin user:
``` bash
su postgres
```
Create a database:
``` bash
createdb amadeus
```
In order to run SQL commands, use the command: 
```bash
psql
```
Then run the command to create an Amadeus user in the database: 
``` sql
CREATE ROLE amadeus_admin WITH LOGIN SUPERUSER PASSWORD 'amadeus';
```
To leave, type:
``` sql
/q
```
Next, to log out of the Postgres user:
``` bash
exit
```
### 3.3 Preparating the Amadeus

Download Amadeus from github trough it's repository:
``` bash
git clone https://github.com/amadeusproject/amadeuslms.git
```
Create a file named local_settings.py at the directory /amadeuslms/amadeus/ :
```bash
nano /amadeuslms/amadeus/local_settings.py
```
And add the values of the database that have just been created: 

``` python
import os
DEBUG = True
DATABASES = {
	'default': {
	'ENGINE': 'django.db.backends.postgresql',
	'NAME': 'amadeus',
	'USER': 'amadeus_admin',
	'PASSWORD': 'amadeus',
	'HOST': '127.0.0.1',
	'PORT': '5432',
	}
}
 ```
Apply the Amadeus database migrations: 
```bash
cd amadeuslms/
python3 manage.py migrate
```
Activate the Amadeus translations: 
```bash 
python3 manage.py compilemessages
```
Create the Admin user of Amadeus:
``` bash
python3 manage.py createsuperuser
```
### 3.4 Preparating the Nginx
To do the setup of Nginx, edit the default file localized at /etc/nginx/sitesavaliables and add the configurations:

``` bash
nano /etc/nginx/sites-avaliables/default
```
``` bash
upstream backend {
 server localhost:8000;
}
server {
 listen 80 default_server;
 listen 443 ssl;
 server_name _;

 root /home/amadeuslms;
 index index.html;
 charset utf-8;
 location / {
 try_files $uri @proxy_to_app;
 }
 location /uploads {
 autoindex on;
 alias /home/amadeuslms/amadeus/uploads/;
 }
 location @proxy_to_app {
 proxy_pass http://backend;
 proxy_http_version 1.1;
 proxy_set_header Upgrade $http_upgrade;
 proxy_set_header Connection "upgrade";
 proxy_set_header Host $http_host;
 }
}
```

In order to run the Amadeus LMS:
``` bash
cd /home/amadeuslms/
gunicorn amadeus.wsgi:application
```

To leave Docker and continue with the AmadeusLMS running in the container, press `ctrl + p + q`.