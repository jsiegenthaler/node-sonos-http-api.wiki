
## INSTALL SONOS API

The following 4 steps will clone the http api files to your raspberry pi, change directory to the new folder, install the node modules and then start the sonos http api service. 

If you have created your own repo of the sonos http api, then adapt the github path to point to your own repo:

`sudo git clone https://github.com/jsiegenthaler/node-sonos-http-api.git`

`cd node-sonos-http-api`

`sudo npm install --production`

`sudo npm start`

You should see references to sonos rooms, etc.

The last line should show

`INFO http server listening on 0.0.0.0 port 5005`