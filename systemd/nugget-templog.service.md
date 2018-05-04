# Overview
This runs the `/opt/templogs/logtemp.sh` script, which gets the temperature once a second since it starts. The temperature is output into /opt/templogs/logs/ folder, and the name of the file is based off of the date and time that the logging was started.

The output format is a .csv. Because it is started with `systemd`, it runs on startup and begins logging. As a result, we have a .csv displaying the temperature over time of every time the ROV is used. This allows us to get more data on our thermals, which is important because of our concerns regarding overheating.
