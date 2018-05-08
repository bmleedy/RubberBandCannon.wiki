# What you will do
In this step, you will assemble all of the separate parts of your RubberBandCannon into one working mechanical assembly.

# What you need

* The RubberBandCannon Mechanical Parts (come with all kits)
 * Device base
 * Turret 
 * Barrel
* An assembled circuit board.
* Turret servos and cable harness 
* Hardware pack (comes with all kits)
* A 110 volt AC US-Standard wall outlet (comes with all kits)

# Steps

### Step 1: Attach your motor to the base

### Step 2: Install the turret

### Step 3: Install the barrel

### Step 4: Install the trigger servo

### Step 5: Install the circuit board

### Step 6: Attach servo cables

### Step 7: Power up the servos to "center" them

### Step 8: Attach the barrel.

### Step 9: Attach the turret motor connector

### Step 10: Test!

1. Plug the round connector of the AC power adaptor into the corresponding Jack on 
  * **Photo Here**
2. Plug the AC adaptor into the wall
  * **Photo Here**
------------
![caution](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/caution_sign.jpg)
**IF YOU SOLDERED THE BOARD YOURSELF** - Shorts and bad connections from soldering mistakes can cause permanent damage to your board when you power up!  Pay close attention to any smells, smoke, or heat coming from your board or power supply!
------------

3. What should happen when you plug in:
  * Lights on the circuit board should illuminate
  * The turret elevation servo should "center"
  * The "trigger" servo should move to the "armed position"
  * After a minute, you should detect a new WiFi Access point, named "cannon_ap" 

Mac: ![Mac WiFi](https://s3-us-west-2.amazonaws.com/rubberbandcannon/mac_wifi.jpeg) iPhone:
![iPhone WiFi](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/iphone_wifi.PNG)
  > If all of these things to not happen, visit the TROUBLESHOOTING page to de-bug the problem.  If you purchased the EASY DIY kit, you can skip straight to the CONTACT SUPPORT step.

### Step 2: Set up WiFi.

1. On your device, connect to the "cannon_ap" WiFi network. (see photos above for example menus)
2. Enter the password for the cannon_ap network when you are prompted: `cannon_pass_!@#$`

![Wifi Prompt](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/wifi_password.jpeg)

### Step 3: Connect to your RubberBandCannon
1. On the web browser of the device connected to "cannon_ap", open a web browser.
2. Type the following URL into the web browser's address bar and click "go": http://192.168.4.1:8080
![address bar](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/address_bar.jpeg)
3. You will arrive at the targeting page for the RubberBandCannon.
![Targeting Page](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/targeting_page.jpeg)
  > It's totally ok if you want to play with your device for a while at this point.  Go ahead, we'll wait.



### Step 4: Connect your RubberBandCannon to your WiFi network.
1. Now click on the configuration link at the top of the page.

![config_link](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/targeting_page_with_link_arrow.jpg)

2. You are now on the configuration page.  At the bottom of the page, you will see two text input boxes for "SSID" and "Password".  

![setup fields](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/targeting_page_with_link_arrow.jpg)

3. Enter your WiFi access point's network name and password in the corresponding fields then click "submit".

![network entries](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/network_entries.jpeg)

4. Refresh the page to re-load the network settings in the top section. Be sure to make note of the IP address of your device on the network.

![ip address on config page](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/config_page_with_ip.jpg)

5. Check that the network status says "Connected"
6. Now re-connect your web browser device back to your home WiFi Network

> **So what's happening here?**
> Your RubberBandCannon acts as a [WiFi](https://www.scientificamerican.com/article/how-does-wi-fi-work/) access point, like your home router.  Unlike your home WiFi router, the RubberBandShooter WiFi network does not connect to the internet.  When you connected your browser (laptop, phone, etc) onto the "cannon_ap" network, you joined a teeny two-device network that only has your browsing device and the RubberBandCannon on it.  The RubberBandCannon controls this network and always gives itself the [IP address](https://computer.howstuffworks.com/internet/basics/question549.htm) "192.168.4.1", so you can find it easily.  You can always hop on this small private network and play with your RubberBandCannon or change its settings, but you won't be able to browse the internet while you're doing that.  It's way more convenient to connect your RubberBandCannon to your home WiFi network along with all of your other devices, which is what you'll do in Step 5. 


### Step 5: Connect to your RubberBandCannon on your home WiFi Network
1. In your browser, type in the IP address of your device

![address bar](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/address_bar.jpeg)

2. Voila!  You're now connected to your RubberBandCannon through your home WiFi network!

> **So what's happening here?**
> When you point your web browser to the web address of your RubberBandCannon and press "go" it makes an [HTTP GET](https://learn.onemonth.com/understanding-http-basics/) request over your network to the device at the ip address of the RubberBandCannon.  The Microcontroller device in your RubberBandCannon receives that GET request and sends back the code for a web page.  If you want to see what the website code looks like, or if you want to tinker with the way the pages look, you can check it out [right here](https://github.com/bmleedy/RubberBandCannon/tree/master/arduino/ESP8266_webserver/html). If you want a full rundown of how internet requests work, there's a great Stanford class reading available [here](https://web.stanford.edu/class/msande91si/www-spr04/readings/week1/InternetWhitepaper.htm) If you want to learn how to edit HTML pages like the ones on the RubberBandCannon, I highly recommend watching this [3-minute youtube video](https://www.youtube.com/watch?v=CKlh1lwe2rY) by Daniel Davis then check out the [W3 Schools interactive Introduction to HTML](https://www.w3schools.com/html/html_intro.asp)


### OPTIONAL ADVANCED Step 6: Reserve an IP address for your RubberBandCannon
> When you connect a device to your home WiFi router, the router assigns it a unique address, called an IP Address (link).  This Function is called "DHCP" (link).  The "D" in DHCP stands for "Dynamic" and means that the IP address for your device can be changed by the router.  If you're using the IP address for your device to find it with your web browser, that's not ideal since it might change and you won't know what the new IP address is!  In this step we'll "reserve" an IP address for your RubberBandCannon on your router so that it will not change on you.  This step will be 100% dependent on the capabilities and settings of your home WiFi Router.  *If you can't log into your router and change the settings, you won't be able to complete this step*.

**These instructions are vague by design.  The exact steps are going to be specific to your home network setup and your home WiFi Access Point/Router hardware. Please do not contact us about how to set up your specific router - you are the owner of your own network!**
1. Browse to your home WiFi router's web interface on a web browser.
 * TIP: routers can usually be found at the ".1" ip address of your home network.  Whatever the first 3 numbers (called "octets" in the IP address of your device, replace the last number with a "1") and try to browse to it. So if you laptop or phone IP address is 192.168.1.25, you should try opening a browser window to http://192.168.1.1 .
 * TIP: you cannot perform this step if you are on a VPN.  Turn off any VPN's on your machine before starting.
2. When you're prompted for a username and password, enter it to get to the settings menu.
 * TIP: If you have never set the username and password for your WiFi router, probably no one has.  [Google Search](https://www.google.com/) the product documentation for your router model to figure out what the default login and password are.
 * IMPORTANT TIP: If your router still has the default password, **Take the time right now and change your password!**  Attackers use default passwords to hack routers and turn them into malicious "[botnets](https://searchsecurity.techtarget.com/definition/botnet)".  Don't be a victim, change your password!
 * Most routers have a "factory reset" button on them.  If you want to erase all of the settings on the router and re-set up your network, this is the sure-fire way of re-setting your router's passwords back to the defaults.  BEWARE, though.  **If you mess with your router settings and do not know what you are doing, you may not be able to watch Netflix again until you pay a professional, or your teenage nephew, to come fix the internet for you!**
3. If the web interface has one, click on the "Advanced" settings menu or tab.
4. Now, look around for a menu that says something like "DHCP Settings" or "LAN Settings".  You are trying to find an interface that let's you enter a [MAC address](https://www.youtube.com/watch?v=UrG7RTWIJak) and IP address to pair.  That's you're "reservation" of that IP address for your device's MAC address.
* Here's an example router setup page with reservation menu set up for a RubberBandCannon:

![netgear_settings](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/netgear.jpeg) 
5. Once you've inputted your setting and pressed "save" you are done!



