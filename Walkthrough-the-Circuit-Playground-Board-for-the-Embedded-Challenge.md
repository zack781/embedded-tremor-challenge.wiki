# ** 

``
* buttons
* speaker
* slide switch (maybe switching mode
* microphone (if you want to use auditive cues)
* neopixels

there is a library that interfaces all these things
> go to PIO Home (on PlatformIO) > Libraries > "all in one adafruit libraries"
It will add the header file that gives you access to all the functionalities of the board (can be found in the platformio.ini file)
> find in PIO > libdeps : you'll find a whole bunch of things added (accelerometer is the ILI9341)
Alternatively, follow instructions at this website to include it in your project: https://registry.platformio.org/libraries/adafruit/Adafruit%20Circuit%20Playground/installation

Code in the library
https://github.com/adafruit/Adafruit_CircuitPlayground/tree/master

check out the "Hello_Accelerometer", you will find the set up for the accelerometer!

Find a way to configure Z such that it calibrates it to the height of the board.

Maybe use a button for calibration.

Use Teleplot
(don't forget to close teleplot when you reupload code to the board)
less delay, smoother measurement

send the outputs of the accelerometer to the fft then filter things out etc.

# **NeoPixels**
> Hello_NeoPixels

Play with this (when board turned on/off for example)
![image](https://github.com/zack781/embedded-tremor-challenge/assets/166949347/08ba4092-2ec6-417c-a6f8-4378dd80294e)


To access the class function, press control key then you get the access to hyperlink of the function.
If you decide to copy parts of code from a library, it's good practice to put the reference of your source :))





![circuit_playground_fabprint](https://github.com/zack781/embedded-tremor-challenge/assets/166949347/c46bc384-998a-4cdc-a086-de4afa4473ad)


** Note**
Prof and TAs are willing to help! so take advantage of that.