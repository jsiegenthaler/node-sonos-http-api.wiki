Steps to install the sonos-http-api on a Raspberry Pi 4

**INSTALL SONOS HTTP API**

The following 4 steps will clone the http api files to your raspberry pi, change directory to the new folder, install the node modules and then start the sonos http api service. 

If you have created your own repo of the sonos http api, then adapt the github path to point to your own repo:

`sudo git clone https://github.com/jsiegenthaler/node-sonos-http-api.git`

`cd node-sonos-http-api`

`sudo npm install --production`

`sudo npm start`

You should see references to sonos rooms, etc.

The last line should show

`INFO http server listening on 0.0.0.0 port 5005`



**FULL REINSTALL SONOS HTTP API**

The following 5 steps will delete the existing installation, and do a full re-install. It is the same as above, but deletes the node-sonos-http-api folder before doing a new install. Use this if your sonos api is broken and you do not know why. WARNING: it will of course also delete any custom settings you may have stored!

`sudo rm node-sonos-http-api -r`

`sudo git clone https://github.com/jsiegenthaler/node-sonos-http-api.git`

`cd node-sonos-http-api`

`sudo npm install --production`

`sudo npm start`

**TEST SONOS HTTP API**

Now open a browser and open the following url, where ip_address is the ip address of your raspberry pi:

http://ip_address:5005/

If all is working, you will see the Sonos API screen.

Other urls to test the api:

http://ip_address:5005/status   show the status of the sonos system

http://ip_address:5005/zones   show the sonos zones

http://ip_address:5005/favorites   show the sonos stored favorites (if any are stored)





**START API ON PI POWERUP**

Install pm2 by running the following commands
* sudo reboot
* npm install -g pm2 

* pm2 startup raspberry 
or 
* pm2 startup (if error encountered)

* sudo env PATH=$PATH:/usr/local/bin pm2 startup raspberry -u pi
* cd node-sonos-http-api
* sudo pm2 start server.js -x --name "http-api"  (you can change the name from http-api to anything you want, eg sonosapi)
* pm2 save (save the pm2 config)
* pm2 status (optional: show the current pm2 status to confirm the server started)
* pm2 list (optional: list all currently running pm2 processes)
* pm2 dump

Reboot Pi using 
* sudo reboot



Confirm service starts automatically by using browser commands above


**CONFIGURE TTS (TEXTTOSPEECH) FUNCTIONS OF THE SONOS API**

If you want to use TTS, add a config
* cd node-sonos-http-api
* sudo nano settings.json

Amend as you need - I use AWS Polly and these are my settings

{
      "aws": {
        "credentials": {
          "region": "eu-west-1",
          "accessKeyId": "XXXXXXXXXXXXXXXXXXXXX",
          "secretAccessKey": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
        },
        "name": "Emma"
      }
    }


Reboot Pi using 
* sudo reboot




**BOOT FROM FLASH DRIVE**

If you have a Pi3 you can get your Pi to boot from a Flash Drive/Memory Stick by the following method
For this you will need both an SD Card and a Flash Drive/Memory Stick, both with a Raspbian image burned on
Add the SSH file in the root of both the SD Card and Flash Drive/Memory as described above to enable SSH access from each to the Pi 

Boot up the PI with the SD card
SSH in the Pi
Enter the following commands (one per line)
* sudo apt-get update && sudo apt-get upgrade
* echo program_usb_boot_mode=1 | sudo tee -a /boot/config.txt
* vcgencmd otp_dump | grep 17:

The last command should give a result like 
* 17:3020000a
If not then repeat the above steps

(taken from https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/msd.md)

Power off pi
Remove the SD Card and insert the Flash Drive/Memory Stick into one USB port
Add power and ethernet and let it boot

It can take up to 30 seconds to boot up
SSH in as normal