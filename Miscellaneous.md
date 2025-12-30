Miscellaneous.

# Running Multiple Applications Simultaneously.

# Distributed Control.
The Thor is great at high computation tasks, like running an LLM. But it's not designed for a lot of direct control over outputs in the same way that a Raspberry Pi is (with a GPIO 40 pin interface). So if you want to something simple like flash an LED or run some motors, it's not a simple thing to "connect" the Thor to the LED or motors and control them. 

I think the best thing is to connect other devices (like a Raspberry Pi) to the Thor somehow. So the Thor does all the thinking and can pipe high level commands to the Raspberry Pi which can then handle the motor control and other elements.

## Hello World
Connect two Raspberry Pi-like devices to the Thor and have the Thor issue commands to the two devices which respectively flash their own LED. Maybe wrap this process in a tiny GUI to have the Thor control the flash rates of two different LED's that are controlled by the respective RPi's. 