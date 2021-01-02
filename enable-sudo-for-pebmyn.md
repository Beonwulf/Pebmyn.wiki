# !!!UNDER CONSTRUCTION!!!
## sudo
    sudo visudo -f /etc/sudoers.d/pebmyn
**insert**

    #Runas-Alias specification
    Runas_Alias WEB = www-data, apache

    # User-Alias specification
    User_Alias  WEBMASTER1 = pebmyn
    User_Alias  APTITUDE = pebmyn
    User_Alias  GAMEMASTER = pebmyn
    User_Alias  VOICEMASTER = pebmyn
    
    # Comand-Alias specification
    Cmnd_Alias  CMD_APACHE2 = /usr/sbin/apache2
    Cmnd_Alias  CMD_APACHE_EN = /usr/sbin/a2enconf, /usr/sbin/a2enmod, /usr/sbin/a2ensite
    Cmnd_Alias  CMD_APACHE_DIS = /usr/sbin/a2disconf, /usr/sbin/a2dismod, /usr/sbin/a2dissite
    Cmnd_Alias  CMD_APT = /usr/bin/apt-get
    
    # User privilege specification
    #pebmyn       ALL=(ALL:ALL) ALL
    WEBMASTER1  ALL = (WEB) NOPASSWD: CM_APACHE2, CMD_APACHE_EN, CMD_APACHE_DIS
    #APTITUDE    ALL = NOPASSWD: CMD_APT