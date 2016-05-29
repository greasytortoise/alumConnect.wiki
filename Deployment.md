# Deployment

The following instructions will walk you through deployment of alumConnect on your own Linux server. This guide is written for Ubuntu 14.04(Trusty Tahr).

### Version
1.0.0

### Installation

Start by SSHing into your linux server:

```sh
$ ssh root@*YOUR SERVER IP HERE*
```

### Install Basic dependencies:

```sh
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install build-essentials
$ sudo apt-get install git
```

### Update Node to version 6.*
  Update NodeJS using this [guide]

### Install local databases

alumConnect uses mySQL and Redis as data persistence technologies.

[Redis Setup]

MySQL installation:
```sh
$ sudo apt-get install mysql-server
$ sudo mysql_secure_installation
```

### Downloading and Running the app
```sh
$ git clone https://github.com/greasytortoise/alumConnect
$ cd alumConnect
$ git checkout production
$ npm install
```

At this point, you'll need to grab the login data for the initial admin(s). alumConnect relies on github ID and handle for authentication.

Use the Github API to grab ID and Handle
```sh
$ curl https://api.github.com/users/*YOUR GITHUB HANDLE*
```

Open schema in vim and insert admin values into schema near the bottom
```sh
$ vim server/schema.sql
```
Once inserted, you can create the database and prepopulate with starter data using
```sh
$ mysql -u root -p < server/schema.sql
```

At this point, you'll want to setup your environment variables.
```sh
export sessionSecret=*YOUR SESSION SECRET*
export githubID=*YOUR GITHUB REGISTERED APP ID*
export githubSecret=*YOUR GITHUB REGISTERED APP SECRET*
export githubCallbackUrl=*YOUR GITHUB REGISTERED APP CALLBACK URL*
export NODE_ENV=production
```
Alternatively, you can save your environment varaibles in your .bashrc file.

Start the database servers:
```sh
$ redis-server
$ service mysql start
```

Getting the app running:
```sh
$ npm install -g pm2
$ pm2 start server/app.js -i 0
```

You should now have the app running on ports 3000(unsecured), 1337(secured), and 5001(secured). That pm2 command runs an instance of the application on each of your servers cores. 

### Setting up SSL/TLS and Nginx/Apache
Follow these guides for instructions on setting up SSL and Nginx/Apache on the server. Note that the letsencrypt client has since been renamed 'certbot'. 

[Nginx] and [Apache]


License
----

MIT



[//]: 
   [Nginx]: <https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04>
   [Apache]: <https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-14-04>
   [Redis Setup]: <https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis>
   [guide]: <https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04>
  