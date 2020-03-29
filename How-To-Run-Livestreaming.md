How To Use Livestreaming

NodeTube’s livestreaming uses nginx-rtmp to create .hls files which are served via the backend and compiled on the fly using hls.js, which leverages the browser’s Media Source Extension functionality.

To test livestreaming locally, you can do the following.

First, install nginx-rtmp. You can navigate to docs/nginx-livestream-local.conf for an example configuration you can use to test the functionality locally. The relevant lines that you will need to change will be line 130 and 139 where you will have to accurately set it to the directory where NodeTube is being run from.

From this point, assuming you have installed `nginx-rtmp` properly and setup your configuration file, when you boot nginx you will have the capacity to livestream to the port specified on line 122 (port 1935). While you livestream to this endpoint nginx will handle the stream and save it as 10 second .hls clips, which the frontend will use. It will also save the stream as a recording when it is completed, which will we examine at a later point.

 



