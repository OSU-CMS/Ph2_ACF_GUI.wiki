# Notes on Contributing
If you would like to contribute, and you are not at Ohio State there are a few things to keep in mind: 
1. This software uses Python 3.9 and is designed to work in an Alma Linux 9 environment.  If using the docker image in dev mode, this should be satisfied.  We are happy to give more detailed instructions for anyone interested.
2. Please ensure that you have tested your code with a module installed or if you do not have a module, that you ensure the GUI launches before making a pull request.

# Bug Fixes
1) If you can't launch the docker with error: Invalid MIT-MAGIC-COOKIE-1 keyqt.qpa.xcb: could not connect to display :0
run the command
```
xhost +local:Docker
```
2) If your computer can't connect to your Fc7 when trying to run a test after a restart, try running
```
/opt/cactus/bin/controlhub_start
```

