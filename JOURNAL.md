---
title: "Custom Devboard"
github: "https://github.com/marzanna-240/custom-devboard"
description: "A custom devboard using the ESP32-S3-WROOM-2 Microcontroller."
created_at: "25/11/2026"
total_time: "10h"
---

# November 29, 2026: started laying out the schematic
<!-- fabricate:entry 4228 -->

## 26/11/2026: <Entry no.0>

First journal entry!
I based the idea of this project off of the Arduino Uno Q, since I really liked the look of the charlieplexed LED matrix that the board uses. 
A lot of the time spent here was doing research from the Arduino and ESP32 datasheets, since I'm still figuring out which components are needed.
So far I've got the USB receptacle, LDO regulator, LED matrix and decoupling capacitors set up. Next I'll be figuring out the boot and reset buttons for the microcontroller since I don't really know how it works for the ESP32 yet. 

![](https://fabricate.hackclub-assets.com/afbceeb56440b45354cbc3920519cd57d59b6fdb91d9bbed188734f1ec2f70bf/image-png/image.png)

**Total time spent: 2h**

# November 29, 2026 (entry 2): Finished laying out the schematic
<!-- fabricate:entry 4229 -->

## 27/11/2026: <Entry no.1>

Today I've finished laying down my schematic. Everything is set up and should be ready for the PCB.
I had to create new footprints for the ESP32 and CP2102 since the ones I was using before had incorrect pinouts, then I set up all the supporting components for the CP2102 by following the ESP32 hardware documents. I've also set up the boot, reset buttons and auto programming circuit for convenience. There are now 8 designated pins for the LED matrix, I'm not sure if there's a way to do it without sacrificing the pin's GPIO functionality, since now they can only be used for the LED matrix instead of anything else, but maybe that's for a future project. For the rest of the pins there are two male header pins, one is 12x1 and the other is 20x1, each has 2 GND pins and the 12x1 header has a 3.3v pin and a 5v pin. 

![](https://fabricate.hackclub-assets.com/6504f8600b5e8a66cf5df90bd18721caf98dabe6c044838d280caae2af1b7bbc/image-png/image.png)

**Total time spent: 3h 30m**

# November 30, 2026: Updates to schematic + pcb layout
<!-- fabricate:entry 4252 -->

## 30/11/2026 <Entry no.2>

After taking a bit of a break, I'm back with another update to the project.
Ive made minor updates to the schematic, like changing the male pinheaders to 2 1x16 pins instead of two differently sized headers. I believe this gives the devboard a way better look, since they are now equal.
Ive also removed the 2 0ohm resistors between the TX and RX lines since I didn't really see a purpose in having them, since that was just borrowed from the ESP32 documents. Ive also renamed the BOOT and RESET buttons to their accurate labels, since before they were just SW1 and SW2.

![](https://fabricate.hackclub-assets.com/679d38a395c9d0320b3eecd846bcd9236a1306335b638a29624506f3ae1691ac/image-png/image.png)

Next, I finally started working on (and finished) the PCB layout. Below are the images for the PCB layout and 3d view.
Coming up with what shape I wanted it to be took me a little while, but eventually I figured out the layout that I think works the best. In the center I have the LED matrix as the main focus of the devboard, with the header pins to the sides and their appropriate pin names on the silkscreen besides them. To be honest, it was actually pretty difficult to get everything onto the board with the massive matrix taking up most of the space, I had to work around it constantly to get my traces in the right places. However, it did end up working out and I am actually really proud of how this board has turned out. I could probably have used smaller sized SMDs, but the goal here was to ensure I could hand-solder them if I had to. I added a little cute drawing and finally decided on a name for it lol, I always liked when circuit boards had small drawings on them so I wanted to incorporate it here since its just a little bit of added flair that I think personalises the board a lot more.
Thats about it for this journal! Next I'll be working out the BOM and submitting this so that I can get it reviewed.

![](https://fabricate.hackclub-assets.com/87a8b4a568441394eb6844e8cb77f6e54aa77fe539f6fb6294283c5ffb602b87/image-png/image.png)

![](https://fabricate.hackclub-assets.com/5b2cd0c01c9618315304b18f1e41fe354857658c16c00aec82202cb58ce78d4f/image-png/image.png)

![](https://fabricate.hackclub-assets.com/0e040b869d9f0724b68a9ba55ea96aaf757032a9f7f5aaf5b58ce66328b72327/image-png/image.png)

**Total time spent: 4h 30m**

---
title: "Custom Devboard"
github: "https://github.com/marzanna-240/custom-devboard"
description: "A custom devboard using the ESP32-S3-WROOM-2 Microcontroller."
created_at: "25/11/2026"
total_time: "11h"
---

# November 29, 2026: started laying out the schematic
<!-- fabricate:entry 4228 -->

## 26/11/2026: <Entry no.0>

First journal entry!
I based the idea of this project off of the Arduino Uno Q, since I really liked the look of the charlieplexed LED matrix that the board uses. 
A lot of the time spent here was doing research from the Arduino and ESP32 datasheets, since I'm still figuring out which components are needed.
So far I've got the USB receptacle, LDO regulator, LED matrix and decoupling capacitors set up. Next I'll be figuring out the boot and reset buttons for the microcontroller since I don't really know how it works for the ESP32 yet. 

![](https://fabricate.hackclub-assets.com/afbceeb56440b45354cbc3920519cd57d59b6fdb91d9bbed188734f1ec2f70bf/image-png/image.png)

**Total time spent: 2h**

# November 29, 2026 (entry 2): Finished laying out the schematic
<!-- fabricate:entry 4229 -->

## 27/11/2026: <Entry no.1>

Today I've finished laying down my schematic. Everything is set up and should be ready for the PCB.
I had to create new footprints for the ESP32 and CP2102 since the ones I was using before had incorrect pinouts, then I set up all the supporting components for the CP2102 by following the ESP32 hardware documents. I've also set up the boot, reset buttons and auto programming circuit for convenience. There are now 8 designated pins for the LED matrix, I'm not sure if there's a way to do it without sacrificing the pin's GPIO functionality, since now they can only be used for the LED matrix instead of anything else, but maybe that's for a future project. For the rest of the pins there are two male header pins, one is 12x1 and the other is 20x1, each has 2 GND pins and the 12x1 header has a 3.3v pin and a 5v pin. 

![](https://fabricate.hackclub-assets.com/6504f8600b5e8a66cf5df90bd18721caf98dabe6c044838d280caae2af1b7bbc/image-png/image.png)

**Total time spent: 3h 30m**

# November 30, 2026: Updates to schematic + pcb layout
<!-- fabricate:entry 4252 -->

## 30/11/2026 <Entry no.2>

After taking a bit of a break, I'm back with another update to the project.
Ive made minor updates to the schematic, like changing the male pinheaders to 2 1x16 pins instead of two differently sized headers. I believe this gives the devboard a way better look, since they are now equal.
Ive also removed the 2 0ohm resistors between the TX and RX lines since I didn't really see a purpose in having them, since that was just borrowed from the ESP32 documents. Ive also renamed the BOOT and RESET buttons to their accurate labels, since before they were just SW1 and SW2.

![](https://fabricate.hackclub-assets.com/679d38a395c9d0320b3eecd846bcd9236a1306335b638a29624506f3ae1691ac/image-png/image.png)

Next, I finally started working on (and finished) the PCB layout. Below are the images for the PCB layout and 3d view.
Coming up with what shape I wanted it to be took me a little while, but eventually I figured out the layout that I think works the best. In the center I have the LED matrix as the main focus of the devboard, with the header pins to the sides and their appropriate pin names on the silkscreen besides them. To be honest, it was actually pretty difficult to get everything onto the board with the massive matrix taking up most of the space, I had to work around it constantly to get my traces in the right places. However, it did end up working out and I am actually really proud of how this board has turned out. I could probably have used smaller sized SMDs, but the goal here was to ensure I could hand-solder them if I had to. I added a little cute drawing and finally decided on a name for it lol, I always liked when circuit boards had small drawings on them so I wanted to incorporate it here since its just a little bit of added flair that I think personalises the board a lot more.
Thats about it for this journal! Next I'll be working out the BOM and submitting this so that I can get it reviewed.

![](https://fabricate.hackclub-assets.com/87a8b4a568441394eb6844e8cb77f6e54aa77fe539f6fb6294283c5ffb602b87/image-png/image.png)

![](https://fabricate.hackclub-assets.com/5b2cd0c01c9618315304b18f1e41fe354857658c16c00aec82202cb58ce78d4f/image-png/image.png)

![](https://fabricate.hackclub-assets.com/0e040b869d9f0724b68a9ba55ea96aaf757032a9f7f5aaf5b58ce66328b72327/image-png/image.png)

**Total time spent: 4h 30m**

## 2/12/2026: <Entry no.3>

I noticed that I had one of the transistor pins for the auto program circuit set to the wrong net, so I changed the net and routed it up correctly.

![](https://fabricate.hackclub-assets.com/5dd2a33426e8ed6b965105039d3dec5d961711678e2c5ed7c2ee62afa79e62ed/image-png/image.png)

Moved the decoupling caps closer to the ESP32.

![](https://fabricate.hackclub-assets.com/599406a759780171071d5cd5e9f8bbefd04f6e06c1bc84a734994c43a2b2f43d/image-png/image.png)

Wrote up my BOM, most of the parts will be from LCSC but 2 important parts have to be from Digikey since I cant get them from LCSC.

![](https://fabricate.hackclub-assets.com/0bc993a4fa038a5c413cc7909a9683b1d77e4852484e85b44c9e9ab410d6d43d/image-png/image.png)

**Total time spent: 1h**
