## Apache with PHP
    sudo apt update  
    sudo apt upgrade  
    sudo apt install apache2 libapache2-mod-php7.4 php7.4

### Edit security.conf
    sudo a2enmod headers
    sudo nano /etc/apache2/conf-available/security.conf
**set**

    ServerTokens Prod
    ServerSignature Off
    Header set X-Content-Type-Options: "nosniff"
    Header set X-Frame-Options: "sameorigin"

### Deny .git .svn
    sudo a2enconf cvs-deny
    sudo nano /etc/apache2/conf-available/cvs-deny.conf
**add**

    RedirectMatch 403 (?i)\.git
    RedirectMatch 403 (?i)\.svn

### hidden-deny
    sudo nano /etc/apache2/conf-available/hidden-deny.conf
**add**

    RedirectMatch 404 (?i)/\..+

### SSL
    sudo apt install libapache2-mod-security2
    sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf

### mod wsgi
    sudo apt install libapache2-mod-wsgi-py3
    sudo a2enmod wsgi 
    sudo touch /etc/apache2/sites-available/pebmyn.conf
    sudo nano /etc/apache2/sites-available/pebmyn.conf
**insert**

    Listen 2402
    NameVirtualHost *:2402
    <VirtualHost *:2402>
            ServerAdmin webmaster@your.domain
            ServerAlias your.domain
            ServerName www.your.domain
            ErrorLog /home/pebmyn/www/logs/error.log
            CustomLog /home/pebmyn/www/logs/access.log combined

            WSGIDaemonProcess pebmyn user=pebmyn group=www-data threads=5
            WSGIProcessGroup pebmyn
            WSGIScriptAlias / /home/pebmyn/www/py/main.wsgi
            Alias /static/ /home/pebmyn/www/py/static

            <Directory /home/pebmyn/www/py>
                    Require all granted
            </Directory>
    </VirtualHost>
**Enable VirtualHost**

    sudo a2ensite pebmyn.conf


