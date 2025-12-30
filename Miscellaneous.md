Miscellaneous.

# Running Multiple Applications Simultaneously.
Eventually, there are going to be a dozen different applications that need to run simultaneously.  
For example:
* The speech-to-text module needs to be running all the time to understand when someone is talking to it.
* As the droid is moving around and navigating from A to B, some part of it needs to be handling the motor control while it's simultaneously tracking its location and making decisions on where to move next while also simultaneously processing camera input to make decisions. 

This is a lot of somewhat independent tasks that need to operate in alongside and with each other. Most projects I've developed have had a fairly linear execution - you might check status from several inputs and make decisions but they aren't running two completely semi-independent processes that  

# Distributed Control.
The Thor is great at high computation tasks, like running an LLM. But it's not designed for a lot of direct control over outputs in the same way that a Raspberry Pi is (with a GPIO 40 pin interface). So if you want to something simple like flash an LED or run some motors, it's not a simple thing to "connect" the Thor to the LED or motors and control them. 

I think the best thing is to connect other devices (like a Raspberry Pi) to the Thor somehow. So the Thor does all the thinking and can pipe high level commands to the Raspberry Pi which can then handle the motor control and other elements.

## Hello World
Connect two Raspberry Pi-like devices to the Thor and have the Thor issue commands to the two devices which respectively flash their own LED. Maybe wrap this process in a tiny GUI to have the Thor control the flash rates of two different LED's that are controlled by the respective RPi's. 