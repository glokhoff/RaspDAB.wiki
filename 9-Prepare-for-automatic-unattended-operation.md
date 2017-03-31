# Installing Supervisor #

It is time to make the operation automatic, such that when you power up the Raspberry Pi it will start the encoders and the multiplexer and deliver a multiplexed stream to the EasyDAB board.

To do so we use a software package called supervisor (extended information can be found at http://supervisord.org).
We first need to install it with

```
   sudo apt-get install supervisor
```

This will probably also install python-meld3 as it needs that package to function correctly.

_Instructions on how to install supervisor and use it will follow here_