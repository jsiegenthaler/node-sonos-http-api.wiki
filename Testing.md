This page shows you how to easily test your Sonos API installaiton.

## Testing the Sonos API
Open a browser and go to the following url, replacing 192.168.0.100 with the ip address of your raspberry pi:

[http://192.168.0.100:5005/](http://192.168.0.100:5005/)

If all is working, you will see the Sonos API screen.

Other urls to easily test the api:

[http://192.168.0.100:5005/state](http://192.168.0.100:5005/state) - Show the state of the Sonos system in JSON format.

[http://192.168.0.100:5005/zones](http://192.168.0.100:5005/zones) - Show the Sonos zones in JSON format.

[http://192.168.0.100:5005/favorites](http://192.168.0.100:5005/favorites) - Show the Sonos stored favorites (if any are stored) in JSON format.

[http://192.168.0.100:5005/sayall/this%20is%20a%20test](http://192.168.0.100:5005/sayall/this%20is%20a%20test) - Say the phrase "this is a test" over all Sonos speakers.

