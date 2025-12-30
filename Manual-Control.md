Be able to connect the droid to a present WiFi network to allow a user on the same network to control it and get other useful information.

I need to develop an application that anyone could run on their computer that allows them to discover and then take control of the mouse droid.

## Repos
[User Application](https://github.com/EricApgar/user-application)  
[Droid Application](https://github.com/EricApgar/droid-application)  

## Hello World
Create two applications - one for the User and one for the Droid. The Droid application is run on the device and creates a small GUI that flashes an LED at some specified rate. It has an on/off button (for turning the LED on and off), a rate selector, an "LED", and a "Enable Remote" button (for enabling the system to be discoverable on a WiFi network and have an external application connect to and 

Create a GUI that allows you to discover and then connect to the Thor to control the rate at which the LED flashes. The connection and control should NOT come from controlling the Thor by logging into it like a normal remote connection and adjusting the rate. It should be more like the Thor runs an internal application that exposes itself to the connected WiFi network, and then allows someone to "connect" to it running their own application. You're not logging into the computer and getting full control - the computer is temporarily allowing you to control a specific set of functions. 

There should be 2 applications for this:  
1. The Thor application which connects to the WiFi and allows a successful external connection to control the flashing rate.
2. The External application which can connect to a Thor on the network and can control the LED flash rate.
