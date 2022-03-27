## START API ON PI POWERUP

Install pm2 by running the following commands

sudo reboot

npm install -g pm2

pm2 startup raspberry or

pm2 startup (if error encountered)

sudo env PATH=$PATH:/usr/local/bin pm2 startup raspberry -u pi

cd node-sonos-http-api

sudo pm2 start server.js -x --name "http-api" (you can change the name from http-api to anything you want, eg sonosapi)

pm2 save (save the pm2 config)

pm2 status (optional: show the current pm2 status to confirm the server started)

pm2 list (optional: list all currently running pm2 processes)

pm2 dump

Reboot Pi using

sudo reboot
Confirm service starts automatically by using browser commands above