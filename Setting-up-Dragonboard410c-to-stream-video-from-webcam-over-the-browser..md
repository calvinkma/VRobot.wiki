Welcome to the VRobot wiki!

In order to stream the video from a usb webcam to your local network, follow these steps:

`sudo apt install motion`
`mkdir ~/.motion/`
`vim ~/.motion/motion.conf`

In the ~/.motion/motion.conf file, use the following configs:

`stream_port 8081`

`stream_localhost off`

`stream_auth_method 0`

`stream_maxrate 100`

`stream_preview_scale 100`

`stream_preview_method 4`

`stream_quality 50`

`height 480`

`width 640`

`videodevice /dev/video2`

`picture_output off`

`snapshot_interval 0`

`picture_filename %q`

For more information, visit the motion project's webpage:
[https://motion-project.github.io/](https://motion-project.github.io/)

After setting the config file, you can now run `motion` in the terminal. Make sure the /dev/videoX device that you have included in the config file points to the webcam you have already connected.
After running the motion command by knowing the local IP address of the Dragonboard, using a web browser in a different compute, you can type in [http://ip.of.the.dragonboard:8081](http://ip.of.the.dragonboard:8081) and start seeing the webcam stream on your web browser.

To get your local network IP on the Dragonboard, use `ip a` in the terminal.