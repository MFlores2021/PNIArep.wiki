## Starting and monitoring with Supervisor
For make sure that it starts automatically with the system and that it can automatically restart if for some reason it exits unexpectedly. These tasks can easily be handled by a service called supervisord. 
For our application we will create a file named `/etc/supervisor/conf.d/pnia-cip-conf` with this content:

```
[program:pnia-cip]
command=python manage.py runserver 8000
directory=/var/apps/pnia-cip/pathogen
stdout_logfile=/var/log/supervisor/pnia-cip.log
redirect_stderr=true
user=root
```

## Start, stop or restart
For check the status of your app or start, stop or restart it using supervisor.

```
sudo supervisorctl status pnia-cip
sudo supervisorctl stop pnia-cip
sudo supervisorctl start pnia-cip
sudo supervisorctl restart pnia-cip
```

source:http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/