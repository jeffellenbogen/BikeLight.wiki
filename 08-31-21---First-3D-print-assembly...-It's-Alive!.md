### 3D print issues
The 3D printed shell parts came out of the bath yesterday and they look great. One issue I noticed is that I used the auto-orient feature in GrabCad and while that might be the most efficient way to print the parts, it place the parts on the bed slightly askew and that made the faces of the part a bit rough. This means the two shell parts don't fit together as seamlessly as I had hoped. Next time, I will print them flat on the bed to get smoother layers. I also noticed that the Fib 64 LED board didn't fit properly into the front shell. I must have measured wrong. I will adjust in version 3 to make it fit.

![Here's a cool photo of the Fib 64 lit up](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Fib64board.JPG)
![Heat set screws and USB-micro pot photo](https://github.com/jeffellenbogen/BikeLight/blob/main/images/shell_charging_port.JPG)

### Heat set design 
The heat set worked great for mounting the small electronics parts inside the lamp shell. For the larger heat set used to hold the two shell pieces together, the plastic was slightly displaced in the process of using the soldering iron to install the inserts. This make the two shell pieces fit together with more imperfection. If I design an area of gap / tolerance on the back shell, the parts will likely fit more snugly next time.

### Limited space inside
![Inside View 1](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Electronics_version2.JPG)
![Inside View 2](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Electronics_version2b.JPG)

Actually installing and connecting all of the electronics was a detailed process that went generally very well. The electronics fit is very tight. I had to shorten USB micro extension cable in order to have it not interfere with the leads on the toggle switch. Shortening the cable helped, but it still was interfering with the charger board when the two pieces were put together. A few solutions might be to use Barrel jack  terminal instead of the USB micro extension and then solder it directly to the charging board instead of using USB micro port. I am not sure how much space that will save, but I will try it out in Onshape in version 3. The other idea I have to consider is slightly increasing the volume instead the shell pieces to give more room. I also noticed the LiPo battery moves around a little too much once it is all closed up and  I could reduce the size of the battery bunk bed a little to make it a bit more snug. I could also use a tiny bit of hot glue to hold it in place but not permanently install the battery in case it needs to be replace in the future.

### Charging problem solved!
Connecting the switch to enable pin and ground worked! It took some experimentation to determine which part of the switch to connect to the Enable Pin and Ground on the charger board to get desired effect. I needed to connect to both sides of the on/off/on toggle switch rather than one side and the common ground. It makes sense now, because the Enable pin is on by default and connecting it to Ground turns it off. By connecting to both sides of the on/off/on switch, the circuit will be closed by default when switched off thus connecting ground and the enable pin and disabling power output. Toggling to either of the two on positions opens the circuit thus breaking the connection between the enable pin and ground which enables power output. It took a variety of attempts before I got it to work right and to figure out what was going on.

[Link to video of first prototype in action](https://drive.google.com/file/d/1xkd5fUhQiWVo-k_GPHO6-r6nmmvKYZH_/view?usp=sharing)

