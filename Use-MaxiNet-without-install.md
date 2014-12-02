In some cases it might be more convenient to use MaxiNet without installing it as a python package. 

To use MaxiNet without installing it as a python module follow these steps: 

1. the MaxiNet package has to be in the python package path. This can be achieved by placing the MaxiNet folder in the same folder as the calling python module (e.g. your script where you import MaxiNet).
2. The server.py file has to be callable under the name "MaxiNetServer" on all Workers. This can be achieved by creating a symlink from (for example) /usr/local/bin/MaxiNetServer to the server.py file. As an alternative one can alter his $PATH variable to contain the symlink.
3. The file share/MaxiNet-cfg-sample is an example MaxiNet configuration file. Edit this file and copy it to ~/.MaxiNet