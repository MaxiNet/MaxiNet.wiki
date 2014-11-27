
## Enabling debug mode

The first thing you want to do when debugging MaxiNet problems is to edit your ~/.MaxiNet configuration file and set the logging level to DEBUG.

Content of _~/.MaxiNet_:  

    ...  
    [MaxiNet]  
    debugLevel = DEBUG  
    ...

## Retrieving worker output

In some situations you might want to inspect the output created by, for example, mininet on the worker machines. 

This can be done by connecting to the screen sessions in which the Worker processes are started. By default this sessions get closed whenever MaxiNet shuts down. You can prevent this by setting the _keepScreenOpenOnError_ flag in your ~/.MaxiNet configuration file. Be warned that you will need to shut down each screen session on every worker individually after each MaxiNet run. You can connect to a screen session on the Worker by logging into the Worker with the MaxiNet user and running `screen -r`. Use `Ctrl-a Esc` to enable scrolling in the screen window. You can close the screen with `Ctrl-d`.