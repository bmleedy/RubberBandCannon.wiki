# What you will do
<span style="color:red;">
In this step, you will connect your RubberBandCannon to wall power and your local WiFi network.  You will also create a link to your device so that you can connect
</span>

# What you need

* A device with a web browser (in this example, I use [FireFox](https://www.mozilla.org/en-US/firefox/) on a laptop)
* Access to select your device's WiFi Settings
* A WiFi access point for which you know the SSID (name) and password
* A 110 volt AC US-Standard wall outlet
* A fully assembled RubberBandCannon kit with software loaded, including wall adapter

# Steps

### Step 1: Connect your device to power.

1. Plug the round connector of the AC power adaptor into the corresponding Jack on 
  * **Photo Here**
2. Plug the AC adaptor into the wall
------------
<span>style="background-color:powderblue;">
![bang](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/exclamation.jpeg)
**NOTE:** If you soldered the board yourself, soldering mistakes can cause permanent damage to your board!  Pay close attention to any smells, smoke, or heat coming from your board!</span>
------------
  * **Photo Here**
3. What should happen:
  * Lights on the circuit board should illuminate **Photo Here**
  * The turret elevation servo should "center" **Photo Here**
  * The "trigger" servo should move to the "armed position" **Photo Here**
  * After a minute, you should detect a new WiFi Access point, named "cannon_ap" 

Mac: ![Mac WiFi](https://s3-us-west-2.amazonaws.com/rubberbandcannon/mac_wifi.jpeg) iPhone:
![iPhone WiFi](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/iphone_wifi.PNG)
  > If all of these things to not happen, visit the TROUBLESHOOTING page to de-bug the problem.  If you purchased the EASY DIY kit, you can skip straight to the CONTACT SUPPORT step.

### Step 2: Set up WiFi.

1. On your device, connect to the "cannon_ap" WiFi network. (see photos above for example menus)
2. Enter the password for the cannon_ap network when you are prompted: "cannon_pass_!@#$"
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
4. Refresh the page to re-load the network settings in the top section.
 > Make note of the IP address of your device on the network
![ip address on config page](https://s3-us-west-2.amazonaws.com/rubberbandcannon/Wiki/config_page_with_ip.jpg)
5. Check that the network status says "Connected"
6. Now re-connect your web browser device back to your home WiFi Network

**Add a paragraph about what's happening here**

### Step 5: Connect to your RubberBandCannon on your home WiFi Network
1. In your browser, type in the IP address of your device
 * **Photo Here**
2. Voila!  Your RubberBandCannon is now connected through tyou


**Add a paragraph about what's happening here, with helpful links to learn more.**

### OPTIONAL ADVANCED Step 6: Reserve an IP address for your RubberBandCanon
> When you connect a device to your home WiFi router, the router assigns it a unique address, called an IP Address (link).  This Function is called "DHCP" (link).  The "D" in DHCP stands for "Dynamic" and means that the IP address for your device can be changed by the router.  If you're using the IP address for your device to find it with your web browser, that's not ideal since it might change and you won't know what the new IP address is!  In this step we'll "reserve" an IP address for your RubberBandCannon on your router so that it will not change on you.
1. 




