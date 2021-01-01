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

