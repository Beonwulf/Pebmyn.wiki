# !!!UNDER CONSTRUCTION!!!
## sudo
    sudo visudo -f /etc/sudoers.d/pebmyn
**insert**

    #Runas-Alias specification
    Runas_Alias WEB = www-data, apache

    # User-Alias specification
    User_Alias  WEBMASTER1 = pebmyn
    User_Alias  APTITUDE = pebmyn
    # Comand-Alias specification
    Cmnd_Alias  APACHE_RSS = systemctl reload apache2, systemctl start apache2, systemctl stop apache2
    Cmnd_Alias  CMD_APT = /usr/bin/apt-get
    # User privilege specification
    #pebmyn       ALL=(ALL:ALL) ALL
    WEBMASTER1  ALL = (WEB) NOPASSWD: APACHE_RSS
    APTITUDE    ALL = NOPASSWD: CMD_APT