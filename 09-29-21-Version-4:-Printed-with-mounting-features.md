Version 4 of the 3D model for the bike light has successfully printed! The heat sets for the 4 mm socket screws worked great and the enclosure fits really nicely. The new barrel jack terminal works well and was a good replacement for the micro-USB connector from the previous version.

### Mounting on the bike
The light mounts really nicely on the handlebars. The change to the back bracket so that it is connected beneath the handlebars, rather than on the back was a good choice. This feature has the benefit of keeping the whole light from rotating on the handlebars.

![Mounted_front_2](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Mounted_front_2.JPG)
![Mounted_side](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Mounted_side.JPG)
![Mounted_front](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Mounted_front.JPG)
![Mounted_back](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Mounted_back.JPG)
![Mounted_underneath](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Mounted_underneath.JPG)

### Moving Electronics
The next step was to remove the electronics from the earlier version and move everything into the new 3D printed model. That is where new and exciting challenges camp up. 
* Challenge 1: Switching the power supply - This required unsoldering the micro-usb wires from the charger/booster board and unfortunately when the new wires from the barrel jack terminal were soldered on.... it didn't work! :( After test connectivity on a variety of wires and places on the charging board, it was clear something was damaged in the unsoldering/re-soldering process. I had a short (or two). I ended up swapping in a new charging board and it fixed the short!
* Challenge 2: Power switch wiring - After fixing the power issues, I tested the functionality of the switch. The switch is used to bring the enable pin to ground and there for disable or enable the power output on the charging board to then power the rest of the project. I wired up the switch the same way I did previously, but had different results. The switch was not working as expected. After some testing, it seems that the first switch was likely malfunctioning and let to some misunderstanding on my behalf. I had thought that the two poles of the double pole switch were normally closed and switching the switch to either one position would open the circuit and thus disconnect the enable pin from ground, thus enabling the power output. 

![Solder Ready](https://github.com/jeffellenbogen/BikeLight/blob/main/images/solder_ready.JPG)
![Electronics v4 Assembly 1](https://github.com/jeffellenbogen/BikeLight/blob/main/images/electronics-v4-assembly-1b.JPG)
![Electronics v4 Assembly 2](https://github.com/jeffellenbogen/BikeLight/blob/main/images/electronics-v4-assembly-2.JPG)

It turns out that isn't true on a normally working On/Off/On switch. The best way I could get things working on this switch was to wire one of the two on sides of the switch and the common ground to the charging board, connecting ground and the enable pin. Unfortunately, this mean that one position of the switch functions as "Off", the middle position which should be off is actually "On" and the other on position is also "On". So the switch works in terms of turning on and off the project, but isn't perfect. If I make another version, I plan to use a simple on/off toggle to make the switch work more intuitively. 

I decided to created a circuit design flow chart so it would be easier to understand the setup and connections between all of the components when I come back to this later. I decided to try OmniGraffle to create this circuit design document.
![Circuit Design - version 4](https://github.com/jeffellenbogen/BikeLight/blob/main/images/CircuitDesign-v4.jpg)

* Challenge 3: Inconsistent Wifi Pairing on Pixelblaze - For some reason, after moving everything to the new 3D printed enclosure, the Pixelblaze is performing inconsistently. I was seeing it drop the AP - client mode connection regularly. I had to put it back into setup mode several times and had to power it off to get it to pair again. I opened up the lamp to check things out and found it was quite hot, particularly the LiPo battery...

* Challenge 4: Overheating - I am not sure why the battery was getting so hot. I am thinking this may be related to the inconsistent connectivity. One theory is that I was pulling too much current on the 64 LEDs. I increase the setting on the Pixelblaze to 100% brightness and had only previously used 50% brightness. I am going to try running it at 50% brightness to see if the overheating and poor connectivity improve.

* Challenge 5: Broken Fibonacci 64 LED PCB - When I took the enclosure apart to figure out the overheating problem, I unfortunately noticed the wiring was loose on the Fibonacci LED board and when I tried to fix the wires, they broke off at the header pins. Things got worse after that. I tried to remove the old solder pins and remove enough solder to add new pins, but I damaged the board in the process and it is no longer functional. I temporarily put in a small LED ring with 16 LEDs for testing and will have to wait for a new 64 LED board to arrive next week. Then I can test the full array of LEDs at 50% brightness and see if the other issue resolve.


