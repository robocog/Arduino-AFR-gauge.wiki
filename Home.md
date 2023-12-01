Welcome to the Arduino-AFR-gauge wiki!

I got a Spartan2 wideband fitted in the car 

I wanted an inexpensive and easy to read at a glance analog gauge to show the AFR from its 0-5v output

I also wanted it to kind of match the gauges already in the car - so found a sweeping needle gauge for narrowband (0-1v input) and set about making it happen 

Of course it evolved as soon as an arduino was used as it meant I could also drive a small screen

I chose an SSD1306 screen, not ideal for bright daylight, but works great

The gauge I chose is however perfect - and I added a DAC to drive it from the arduino as it didn't like the PWM output from the arduino digtial pin

I am not a coder, nor am I a hardware guy...so please be kind

I will try and get as much info on here incase anyone else wants to make their own

I have included some STLs of the case I made which houses the screen, arduino nano, regulator and the DAC
I will be adding more as I am about to build another for my Dad as his requirements are slightly different

(will all be housed in a box, including the gauge as a standalone setup)

I am wishing I had documented my build as I made mine...hence this burst of inspiration to share it to this page


Hardware:

Arduino Nano

SSD1306 display

MCP4725 DAC

5v regulator circuit

Narrowband gauge expecting 0-1v input (52mm)


The Spartan2 wideband controller puts out a 0-5v linear output on the green wire - this goes to pin A0 on the nano
The value of A0 is read, and this value is converted into volts (input_voltage = (analog_value * 5) / 1024.0;)
This voltage is then converted into an AFR (afr= ((input_voltage / 0.5)+10);)
This also get converted into the values the DAC would need to display a sane gauge reading (gauge = ((afr - 10)/(20-10))*(0-4095)+4095;)

This stage took a bit of experimentation to get the uncalibrated cheap gauge (with no actual scale - just rich stoich and lean areas) to put the needle where seemed sane for the input value
Lots of back and forth feeding the arduino nano a known voltage at pin A0 and seeing where the needle went adjusting the code to suit

the output is then sent to the gauge, the display is then updated - and serial data is spat out if you hook the arduino to a serial monitor for debugging...rinse and repeat







