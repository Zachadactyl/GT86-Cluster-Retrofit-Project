---
title: "GT86 Digital Cluster Interface & EEPROM Calibration Module"
github: "GT86-Cluster-Retrofit-Project"
description: "An open-source automotive hardware interface and custom 3D-printed switch console designed to retrofit a 2017+ Toyota 86 digital LCD instrument cluster into a first-generation Scion FR-S/GT86. Because earlier models lack steering-wheel menu controls and updated cluster calibration profiles, this project combines a custom KiCad PCB, a microcontroller (Arduino/RP2040), an OEM-fit 3D-printed switch blank housing with tactile navigation buttons, and an onboard SOIC-8 SPI/Microwire EEPROM interface. I am building this to bridge the hardware gap between older and newer 86-platform interiors while creating a clean, plug-and-play controller for LCD menu navigation, shift-indicator configuration, and cluster parameter tuning that maintains an OEM+ look in the car."
created_at: "2026-12-01"
total_time: "1.5h"
---

## December 2, 2026: <Found parts and identified circuit needs>

The first step was to identify what I was mapping out and how I planned to do that.

Step 1:
Group things into tasks and areas of focus

Designing buttons and PCB to control the cluster
Making buttons talk/understood by the cluster
Making a custom holder for the buttons to mount in the car.
EEPROM .bin editing and customization
Installation of new cluster
Connection of buttons to new cluster
Ensuring full functionality
In order to do this, I had to research how the buttons were wired in and how they controlled the cluster. I plan to have 6 actions via two interactable objects. One 5-position joystick (up/down/left/right/center) and a button for a "back" function. After researching Toyota specifications and looking on old forums, I found Toyota’s specified resistance ranges; I haven’t tested my circuit to know if each button sends the proper signal to control what I need. I then had to make a rough idea of how I wanted to make this since it's going to be a very small form factor.

Toyota specifies separate directions and Enter/Back signal lines, plus a 100 kΩ reading when no button is pressed, meaning I have to work that into my design. I wonder why they did it that way, maybe electrical interference?

After knowing more about my layout and how I planned on doing this, I started to put together my list of materials to know what I'm going to need. This helps me because I can then refer to my material list while laying out my PCB in KiCAD.

My next step is going to be opening KiCAD and trying to start sketching out my proposed design, and taking some photos in the car to get an idea of where I want to mount this and what I need to print to mold it to fit right.

[Link to Reference](https://www.jdmfsm.info/Auto/Japan/Toyota/86/ZN6%2086%20GT86%20Scion%20FR-S%20%282012-2021%29/2012-2019%2086%20ZN6%20Service%20Manual%20General%20%28N00274%29/N00274/manual/repair/contents/RM1000000011CM2.html)


<img width="1469" height="816" alt="image" src="https://github.com/user-attachments/assets/048903a4-7c69-4dfb-8646-04194a5affd4" />
<img width="978" height="584" alt="image" src="https://github.com/user-attachments/assets/b8b717e3-6077-4d88-baa4-3cdac2a7bbaa" />



**Total time spent: 1.5h**
