If your existing Sonos API installation is not working, or if you wish to do a full re-install, then use the method shown here.

## ReInstalling the Sonos API

The following 6 commands will:
1. Change to the home folder
2. Delete any existing pm2 service, the example uses service name sonos-api
3. Delete any existing node-sonos-http-api folder. WARNING: this will also delete any custom settings.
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
pm2 delete sonos-api
sudo rm node-sonos-http-api -r
sudo git clone https://github.com/jsiegenthaler/node-sonos-http-api.git
cd node-sonos-http-api
sudo npm install --production
sudo npm start
```

Once started, you should see references to Sonos rooms, etc.

The last line should show:

```
INFO http server listening on 0.0.0.0 port 5005
```

If you wish to use TTS (text-to-speech), you need to execute at leas one text to speech command. the Sonos API will write a static/tts folder when the command is executed. This is why you must start it at lease once.

To stop the Sonos API and return to the command prompt, enter Ctrl-C

## ReInstalling the Sonos API together pm2 to keep it running

Run the pm2 startup:
```
pm2 startup
sudo env PATH=$PATH:/usr/local/bin /usr/local/lib/node_modules/pm2/bin/pm2 startup systemd -u pi --hp /home/pi
pm2 start server.js -x --name "sonos-api"
```
pm2 should now be running.

Now reboot the pi:
```
sudo reboot
```

