# Installation
## Create GraphenePHP Project

```bash
git clone https://github.com/imradhe/GraphenePHP.git
```

# Configuration

## Copy config.php file
```bash
cp config_example.php config.php
```

## Setup your app with config.php
Modify `config.php` file and start your server to run the app.

if you are testing it on localhost, 

APP_URL = http://localhost/

APP_SLUG = [Directory name]

> i.e. if directory path is C:\xampp\htdocs\MyCoolApp <br>
Then <br>
> APP_SLUG = MyCoolApp

## Directory Structure
```
.
├── ...
├── assets   
│   ├── audio                 
│   ├── css   
│   ├── fonts         
│   ├── img
│   ├── jquery
│   ├── js   
│   ├── video
│   └──      
├── controllers
│   ├── api      
├── models       
├── views   
│   ├── api
│   ├── auth
│   ├── errors
│   ├── partials 
├── .htaccess 
├── config.php 
├── db.php   
├── functions.php
├── headers.php
├── index.php
├── robots.txt
├── router.php
├── routes.json
├── sitemap.xml
└── ...
```


