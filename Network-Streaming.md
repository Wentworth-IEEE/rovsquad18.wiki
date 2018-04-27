# Overview
The ROV creates a network between the ROV and surface station over which information can be passed. One of those bits of information are two video streams over the network. There's one for each camera, and accessing them allows you to look in front or to look around in the dome. `mjpg_streamer` is used to make this happen.

# `mjpg_streamer`
`mjpg_streamer` is a tool that streams mjpg's. It also has the ability to run network streams and stuff like that, which is pretty helpful. It all happens with one command (per device). `mjpg_streamer` is used to access the data stream produced by the OS, do some conversion magic, and then spit it out over the network on a port that can be accessed by other devices on the network. 

# The magic command
```bash
mjpg_streamer -i 'input_uvc.so -softfps 15 -d /dev/video0 -q 100' -o 'output_http.so -p 8081'
```
That's it! `mjpg_streamer` is called with `-i 'input_uvc.so -softfps 15 -d /dev/video0 -q 100'` to set the input. This calls the `input_ucv.so` plugin (included when compiling `mjpg_streamer`). This plugin is told to limit the fps to 15 using `-softfps` in an attempt to reduce latency. The device is set as `/dev/video0` using the `-d` flag, as this is where the front-facing camera is located in the operating system. 

The final flag is `-q`, which is provided a value of 100. The `-q` flag takes an integer and controls the quality (according to mjpg's docs). To be honest, I have no idea what this actually does. Is it changing resolution? Framerate? I don't even know what the range it's looking for is, and since I could set it to values above 100 it doesn't seem to be a percentage. This number was produced through a 'guess-and-check' method.

The next plugin called is `output_http.so`. This handles opening a port (`-p 8081` sets that port as port 8081). It then ouputs the video stream onto that port.

# Using this command
A bash script contains this command (and will soon contain the command for the pi when I get that working). It's set as an executable. When run, navigate to the device running it with the extension ':8081/?action=stream'. Because the ROV is running an avahi zeroconf daemon and identifiable as 'spacenugget.local', the network stream can be accessed by navigating to 'spacenugget.local:8081/?action=stream'.