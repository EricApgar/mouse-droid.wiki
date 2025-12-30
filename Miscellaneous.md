Miscellaneous.

# Running Multiple Applications Simultaneously.
Eventually, there are going to be a dozen different applications that need to run simultaneously.  
For example:
* The speech-to-text module needs to be running all the time to understand when someone is talking to it.
* As the droid is moving around and navigating from A to B, some part of it needs to be handling the motor control while it's simultaneously tracking its location and making decisions on where to move next while also simultaneously processing camera input to make decisions. 

This is a lot of somewhat independent tasks that need to operate in alongside and with each other. Most projects I've developed have had a fairly linear execution - you might check status from several inputs and make decisions but they aren't running two completely semi-independent processes that are sending information back and forth.

Figure out the best way to have two applications run at the same time and send information to each other which is then used to make a decision. I want to make a process that is very friendly to interrupts - Application A is running and doing its own thing with an open channel for "interrupts". If some external application sends a ping through that channel, it interrupts the current process intelligently to give it that data.

## Hello World
Create an application that counts from 0 to X (one count per second, printing each count) and then starts over. Make it have an interrupt channel that can receive a numerical input from another running application which it immediately prints to the display. When it reaches a specific number in its counting sequence, it sends that number over the communication channel to another instance of the application. Run two instances of these applications and connect them to each other with a different magic number and total count sequence for each application. You should see a clear counting process on each application and occasionally a print out of the other application's notification that it just got to its magic number.

# Distributed Control.
The Thor is great at high computation tasks, like running an LLM. But it's not designed for a lot of direct control over outputs in the same way that a Raspberry Pi is (with a GPIO 40 pin interface). So if you want to do something simple like flash an LED or run some motors, it's not a simple thing to "connect" the Thor to the LED or motors and control them. 

I think the best thing is to connect other devices (like a Raspberry Pi) to the Thor somehow. So the Thor does all the thinking and can pipe high level commands to the Raspberry Pi which can then handle the motor control and other elements. I'll have to figure out how to do this given the Thor doesn't have a lot of IO ports.

### Ports
* USB-A (2x)
* USB-C (2x)
* Ethernet
* HDMI
* Display Port
* HSB (Holoscan Bridge)

Some of these are needed for specific things, like power, so I don't know the practicality of connecting 2 RPi's to this unless you have a single dedicated Pi act as the bridge between the Thor and the other Pi's. I'm not sure of the best hardwired connection for this (Ethernet??). Maybe I can just connect a bunch of devices via some Ethernet hub?

## Hello World
Connect two Raspberry Pi-like devices to the Thor and have the Thor issue commands to the two devices which respectively flash their own LED. Maybe wrap this process in a tiny GUI to have the Thor control the flash rates of two different LED's that are controlled by the respective RPi's. 