These steps are for a brand new installation. If you wish to do a full re-install of the Sonos API, see the [ReInstallation](ReInstallation) Wiki page.

## Before you Start, Ensure your Raspberry Pi is Up-To-Date
Make sure your raspberry pi installation is up to date by running these global update commands:
```
cd $home
sudo apt-get update
sudo apt-get upgrade
```


## Installing the Sonos API

The following 5 commands will:
1. Change to the home folder
2. Clone the node-sonos-http-api project to your raspberry pi
3. Change directory to the new folder
4. Install the node modules
5. Give permissions to all users to read and write to the tts folder (needed for text-to-speech when using pm2 to manage the process)
6. Start the sonos http api service. 

If you have created your own repo of the sonos http api, then adapt the github path to point to your own repo.

Commands to execute:

```
cd $home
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