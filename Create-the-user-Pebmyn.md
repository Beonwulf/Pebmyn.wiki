## Make the pebmyn user
    sudo useradd pebmyn
    sudo usermod -a -G www-data pebmyn
    sudo passwd -l pebmyn
**add folders**

    sudo mkdir /home/pebmyn/www
    sudo mkdir /home/pebmyn/www/logs
    sudo mkdir /home/pebmyn/www/py
    sudo chown -R pebmyn /home/pebmyn