## WSGI-File
    sudo touch /home/pebmyn/www/py/main.wsgi
    sudo nano /home/pebmyn/www/py/main.wsgi
**inseret**

    #!/usr/bin/python3.8
    import sys
    sys.path.insert(0,"/home/pebmyn/www/py/")
    from main import app as application