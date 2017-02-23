We now open a new terminal console window and start to work on generating an actual DAB multiplex.
The invocation of the ODR-DabMux program doesn't provide you with many options, If you issue
```
    $ odr-dabmux -h
```
you simply get a message that you need to provide a configuration file and an short explanation how a DAB multiplex is constructed of services that are based on service components which together fit into subchannels in the Common Interleaved Frame.

So you run the program with 
```
    $ odr-dabmux NAME_OF_CONFIGURATION.mux
```
