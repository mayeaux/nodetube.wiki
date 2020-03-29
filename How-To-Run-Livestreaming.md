How To Use Livestreaming

NodeTube’s livestreaming uses nginx-rtmp to create .hls files which are served via the backend and compiled on the fly using hls.js, which leverages the browser’s Media Source Extension functionality.

To test livestreaming locally, you can do the following.

First, install nginx-rtmp. You can navigate to docs/nginx-livestream-local.conf for an example configuration you can use to test the functionality locally. The relevant lines that you will need to change will be line 130 and 139 where you will have to accurately set it to the directory where NodeTube is being run from.





