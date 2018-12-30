Welcome to the CFMLights wiki!

Here is the documentation for the project.

Starting in Version 2 two modes can be selected: Pulse Width Modulation (PWM) by software on the Raspberry Pi or in Hardware using I2C Bus. The Mode can be selected via config file. Add the parameter "PWMMode: HW" in the "Output" section of the file to use an external PWM-Bord or "PWMMode: SW" to use the Raspberry Pi's software PWM on the GPIO pins. Please not that the HW-option is prefered, as software may cause flickr in the LEDs illumination. The two different hardware options are described in more details in the Hardware section below.

1. Hardware:
* [[Pin-Connectivity GPIO|PinGPIO]]
* Setup [[I2C Bus|I2CBus]]

2. Software:
* [[Workflow of the Software|Workflow]]
* [[Modules|Modules]]
* [[Used Libraries|UsedLibraries]]