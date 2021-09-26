Using the Commodore 64 to control a remote control car. Control of the RC car can be via a joystick and recorded (to a floppy disk) for later autonomous 'play back' by the C64. The C64 will use RS232 to a microcontroller with a wireless transceiver that can connect to the RC car. Commodore 64 control on an RC car By Steve Smit Started in September 2021

The code on the Arduinos used in this project is written using the IDE in the standard C++.

The code on the Commodore 64 will initially be in BASIC, but will likely be re-written in either Forth (DurexForth) or assembler.

This project has been entered in the RetroChallenge 2021/10 competition.

First piece of progress, get C64 to send bytes representing the directions of the joystick by RS232 to a transceiver to a receiver to confirm 'commands' can be sent. Code on C64 written in DurexForth:
https://youtu.be/1RyrSl5RLjI

First update: Sunday 26th of September:

First piece of progress, get C64 to send bytes representing the directions of the joystick by RS232 to a transceiver to a receiver to confirm 'commands' can be sent. Code on C64 written in DurexForth: https://youtu.be/1RyrSl5RLjI


2nd update : 26th of September 2021: More set-backs rather than progress. After getting a pair of wireless modules ‘talking’ in the video I shot on my first day, they simply stopped working for no apparent reason. I have ordered another pair and will use them to confirm if the issue is either with one of the previous modules, or elsewhere in the setup. I then turned my attention to modifying a remote control car.

I first tried to ‘hack’ the controller to see if perhaps this might mean I could leave the electronics in the car unmodified. This initially worked!:
https://youtu.be/TNTKXlKmA1Y

But, for no apparent reason, the ‘steering’ motor, while making a straining noise, now doesn’t seem to have the torque to turn the car anymore. Hacking the controller wasn’t ideal in any case, as I wanted to have more control via the Commodore 64. I decided to open the car up, firstly to see if I could address the steering motor issue, but also to replace the motor controller with a l298n dual h-bridge motor controller module and hook up an Arduino to do some testing.

Even directly connecting to the ‘steering’ motor didn’t fix the lack of movement issue. I have ordered a few replacement DC motors as an option to fix the issue. An alternative is to replace the steering mechanism with a servo motor. Here is how the current DC motor controls the steering:
