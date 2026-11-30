---
title: "Custom Devboard"
github: "https://github.com/marzanna-240/custom-devboard"
description: "A custom devboard using the ESP32-S3-WROOM-2 Microcontroller."
created_at: "25/11/2026"
total_time: ""
---

## 26/11/2026: <Entry no.0>

First journal entry!
I based the idea of this project off of the Arduino Uno Q, since I really liked the look of the charlieplexed LED matrix that the board uses. 
A lot of the time spent here was doing research from the Arduino and ESP32 datasheets, since I'm still figuring out which components are needed.
So far I've got the USB receptacle, LDO regulator, LED matrix and decoupling capacitors set up. Next I'll be figuring out the boot and reset buttons for the microcontroller since I don't really know how it works for the ESP32 yet. 

<img width="2220" height="1555" alt="image" src="https://github.com/user-attachments/assets/075f84fd-080a-46b3-812d-a36d0c4e1917" />

**Total time spent: 2h**

## 27/11/2026: <Entry no.1>

Today I've finished laying down my schematic. Everything is set up and should be ready for the PCB.
I had to create new footprints for the ESP32 and CP2102 since the ones I was using before had incorrect pinouts, then I set up all the supporting components for the CP2102 by following the ESP32 hardware documents. I've also set up the boot, reset buttons and auto programming circuit for convenience. There are now 8 designated pins for the LED matrix, I'm not sure if there's a way to do it without sacrificing the pin's GPIO functionality, since now they can only be used for the LED matrix instead of anything else, but maybe that's for a future project. For the rest of the pins there are two male header pins, one is 12x1 and the other is 20x1, each has 2 GND pins and the 12x1 header has a 3.3v pin and a 5v pin. 

<img width="2495" height="1692" alt="image" src="https://github.com/user-attachments/assets/716b7dd8-f5f0-4ba9-baab-f38c0af7ec81" />

**Total time spent: 3h 39m**

## 30/11/2026 <Entry no.2>

After taking a bit of a break, I'm back with another update to the project.
Ive made minor updates to the schematic, like changing the male pinheaders to 2 1x16 pins instead of two differently sized headers. I believe this gives the devboard a way better look, since they are now equal.
Ive also removed the 2 0ohm resistors between the TX and RX lines since I didn't really see a purpose in having them, since that was just borrowed from the ESP32 documents. Ive also renamed the BOOT and RESET buttons to their accurate labels, since before they were just SW1 and SW2.

<img width="1198" height="826" alt="image" src="https://github.com/user-attachments/assets/19704eb8-b8b1-4e8b-aabd-34887ebbb471" />

Next, I finally started working on (and finished) the PCB layout. Below are the images for the PCB layout and 3d view.
Coming up with what shape I wanted it to be took me a little while, but eventually I figured out the layout that I think works the best. In the center I have the LED matrix as the main focus of the devboard, with the header pins to the sides and their appropriate pin names on the silkscreen besides them. To be honest, it was actually pretty difficult to get everything onto the board with the massive matrix taking up most of the space, I had to work around it constantly to get my traces in the right places. However, it did end up working out and I am actually really proud of how this board has turned out. I could probably have used smaller sized SMDs, but the goal here was to ensure I could hand-solder them if I had to. I added a little cute drawing and finally decided on a name for it lol, I always liked when circuit boards had small drawings on them so I wanted to incorporate it here since its just a little bit of added flair that I think personalises the board a lot more.
Thats about it for this journal! Next I'll be working out the BOM and submitting this so that I can get it reviewed.

<img width="380" height="778" alt="image" src="https://github.com/user-attachments/assets/d39d22f0-4bb0-4c7b-9050-d43c9ba9a495" />

<img width="476" height="856" alt="image" src="https://github.com/user-attachments/assets/0cd1cd72-77a9-45a3-8e81-cf2a7b939433" />

<img width="352" height="662" alt="image" src="https://github.com/user-attachments/assets/825a7c7b-0b7d-402b-8063-13f7652df25c" />

**Total Time Spent: 4h 30m**

