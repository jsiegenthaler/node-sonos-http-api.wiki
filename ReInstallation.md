If your existing Sonos API installation is not working, or if you wish to do a full re-install, then use the method shown here.

## ReInstalling the Sonos API

The following 6 commands will:
1. Change to the home folder
2. Delete any existing node-sonos-http-api folder. WARNING: this will also delete any custom settings.
3. Clone the node-sonos-http-api project to your raspberry pi
4. Change directory to the new folder
5. Install the node modules
6. Give permissions to all users to read and write to the tts folder (needed for text-to-speech when using pm2 to manage the process)
7. Start the sonos http api service. 

These steps are to re-install an existing installation. If you wish to do a new install of the Sonos API, see the [Installation](Installation) Wiki page.

If you have created your own repo of the sonos http api, then adapt the github path to point to your own repo.

Commands to execute:

```
cd $home
sudo rm node-sonos-http-api -r
sudo git clone https://github.com/jsiegenthaler/node-sonos-http-api.git
cd node-sonos-http-api
sudo npm install --production
sudo chmod a+rw static/tts/
sudo npm start
```

Once started, you should see references to Sonos rooms, etc.

The last line should show:

```
INFO http server listening on 0.0.0.0 port 5005
```

To stop the Sonos API and return to the command prompt, enter Ctrl-C