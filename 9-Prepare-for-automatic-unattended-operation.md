# Installing Supervisor #

It is time to make the operation automatic, such that when you power up the Raspberry Pi it will start the encoders and the multiplexer and deliver a multiplexed stream to the EasyDAB board.

To do so we use a software package called supervisor (extended information can be found at http://supervisord.org).
We first need to install it with

```
   sudo apt-get install supervisor
```

This will probably also install python-meld3 as it needs that package to function correctly.

# Creating symbolic links #

For each radio program that will be part of the multiplex ensemble you need to create a symbolic link into the  /etc/supervisor/conf.d/ folder. This is where the configuration file will be stored that will tell the supervisor program the parameters for the audio and PAD encoders and the multiplexer.





 and call supervisorctl to reread and update configuration. Please refer to the official supervisor documentation for details.

Example :

    sudo ln -s /home/odr/config/supervisor/f3.conf /etc/supervisor/conf.d/f3.conf
    sudo supervisorctl reread
    sudo supervisorctl update

All services are launched from supervisor.

To show status of all services :

    sudo supervisorctl status

To [stop|start|restart] a service :

    sudo supervisorctl [stop|start|restart] service-name

To apply change after change anything in /home/odr/config/supervisor/ file you need to call supervisor to reread and update configuration.

    sudo supervisorctl reread
    sudo supervisorctl update

Supervisor redirects all logs from the tools to files in /var/log/supervisor/ You may need to ensure yourself that this directory exists. The logs will get rotated according to the policy defined by your distribution. More details in the child logging section of the documentation.

_Instructions on how to install supervisor and use it will follow here_