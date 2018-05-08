# What's on this page?
This page is a summary discussion of the research we did to design the RubberBandCannon with helpful links which you can use to learn more about all of the hardware and software that makes up the whole system.

There are **far better resources than this wiki** to learn about the rest of the world of DIY smart electronics.  Here are our absolute favorites:
* https://learn.adafruit.com/ is a wonderland of project ideas linked with step-by-step directions linked with a nice little web store to buy the parts you need.  We recommend begginers start [here](https://learn.adafruit.com/series/ladyadas-learn-arduino  When you're ready to dive deeper, go for the tutorials [here(https://learn.adafruit.com/series/learn-arduino).
* https://www.w3schools.com/ teaches you how to do web developer stuff. They have examples and tutorials for all website technologies.  The best part is the "Try It Yourself" feature where you get to play with the code they're teaching right there on the tutorial page.  Their tutorials were crucial for the development of the RubberBandCannon.

# 3D Printing

The mechanical parts of your RubberBandCannon are made of PLA material on a 3D printer.  3D printers come in many shapes, sizes, and quality.  As we researched printers, we found was that there's a spectrum of cost-versus-ease-of-use and quality.

**Here are the things you typically pay for in a printer**:
* Build volume - This is the overall size of the things you can print. If you want to print big things, or multiple things at once, you need a big build volume.  If you only want to print keychains, a small build volume might be fine.
* Quality of print - Some printers are just more precise than others. Check reviews for any printer you're considering.
* Heated bed - The bane of any 3D hobby printer's existence is "warping", where your part peels off of your printing bed surface and messes up your print.  One thing to prevent this is to print on a heated glass bed.
* Auto calibration - The level-ness of the printing bed and the precision of the motion of the extruder nozzle are super-important for the printer to be able to print your part.  If all of the leveling and adjustments are manual, you will spend a lot more time fiddling with your printer to get it working the way you want. You will also pay more for automation of calibration.
* Reliability - Look at reviews for any printer you're looking at.  If it looks like the printer was made in a high school machine shop, be sure to scrutinize it extra carefully
* Material compatibility - There are 2 main materials PLA and ABS.  See this link for a useful description.

**In Short -** If you're a hard-core DIY-er and you take joy in adjusting, fixing, tweaking, and programming a printer, then buy a large-volume printer that you build yourself to get the best value.  If you just want to print parts and get on with your life, get a printer that comes fully assembled and requires little or no manual calibration.  For the most part, you get what you pay for.

# Stepper Motors

The left-right "pan" direction is driven by a small stepper motor.  Stepper motors are a bit more complicated than a standard DC motors, but they have a really cool property that you drive them in "steps", which means that you tell them to go a certain distance an they only go that far and stop.  That's super-useful for something like the RubberBandCannon turret.

To control a stepper motor with the digital outputs of a tiny microcontroller, you need the microcontroller to send low-power signals to a motor controller H-bridge chip.  The H-Bridge chip powers the motor coils based on digital output signals from the microcontroller.


The 28BYJ-48 stepper motor that we use is a stepper "gearmotor", which means that it has a built-in gearbox that lets the motor move more slowly and produce more torque - perfect for using a little bit of power to move heavy loads!

If you want to buy your own motor and try it out, [Adafruit Industries has a fantastic tutorial](https://learn.adafruit.com/adafruit-arduino-lesson-16-stepper-motors) where you can buy well-documented parts with drawings, documentation, etc and build your own motor-enabled device.  There is nothing better than getting the (relatively cheap) parts and trying it yourself.

# Servos

# Circuit boards

# WiFi Modules

# Web Pages

# Programming with Arduino

 * RESEARCH LINKS: 
 *     https://github.com/sleemanj/ESP8266_Simple/blob/master/README.md <br>
 *     https://nurdspace.nl/ESP8266 <br>
 *     http://www.electrodragon.com/w/images/f/ff/4a-esp8266_at_instruction_set_en_%281%29.pdf <br>
 *     https://github.com/sleemanj/ESP8266_Simple/blob/master/arduino-wiring-diagram.jpg <br>
 *     https://smile.amazon.com/gp/product/B01EA3UJJ4/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1 <br>
 *     https://hackingmajenkoblog.wordpress.com/2016/02/04/the-evils-of-arduino-strings/ <br>
 *     https://www.youtube.com/watch?v=ETLDW22zoMA&t=9s <br>
 * 
 * ESP8266 SETUP:
 *     Default baud rate on the chips: 115200bps
 *     To enable the chips: set all middle pins to +3.3v
 *     Default baud rate is 115200 (software serial port is flaky at this rate)
 *     Use AT+UART_DEF=19200,8,1,0,0 to switch to 19200
 * 
 * SOFTWARESERIAL SETUP:
 *  The pin used for RX must support change interrupts: 
 *                https://playground.arduino.cc/Code/Interrupts 
 *                
 *                
 * REFERENCE LINKS: 
 *        https://os.mbed.com/users/wim/notebook/sc16is750-i2c-or-spi-to-uart-bridge/
 *        https://www.nxp.com/docs/en/brochure/75015676.pdf
 *        https://www.maximintegrated.com/en/products/interface/controllers-expanders/MAX3107.html
 *        https://forum.arduino.cc/index.php?topic=419359.0
 *        http://arduino-esp8266.readthedocs.io/en/latest/PROGMEM.html
 * Add start-line per https://tools.ietf.org/html/rfc2616#page-31 
 * ref: https://www.arduino.cc/reference/en/language/variables/utilities/progmem/
 * https://tools.ietf.org/html/rfc2616#page-31
 * http://www.nongnu.org/avr-libc/user-manual/group__avr__pgmspace.html
 * https://www.w3schools.com/jquery/jquery_ajax_intro.asp
 * https://www.w3schools.com/jquery/jquery_examples.asp