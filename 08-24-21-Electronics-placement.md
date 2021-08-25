Today I began considering how the main three electronics components (beyond the Fib 64 RGB PCB) will fit into the Lamp. I measured the usable space on the backside of the Lamp shell front that wasn't underneath the small lip around the edge and figured that I have 3" of workable space.

#### Electronic placement
I tried various orientations of the LiPo Battery, the battery booster board, and the Pixelblaze and unfortunately couldn't get them to all fit in any configuration. As I was talking with Sarena about the problem, we came to the idea to build a structure kind of like a bunk bed or a simple bench that the Battery could sit underneath that would also provide a platform for mounting the LiPo battery booster on top of it. After several experiments and adjustments, I came up with a configuration that fit the battery as snuggly up to one of the walls of the Lamp shell front as possible and still gave barely enough room for the Pixelblaze next to it (which goes almost right up to the opposite side)

#### Holes for Heat Set for mounting Lipo Booster and Pixelblaze
After working talking through options for heat set hardware I decided to use the smaller 2-56 size screws to mount the LiPo battery booster to the bunk bed platform and the Pixelblaze to the back of the Lamp shell front piece. The size for the holes is .123". 

![Electronics Placement](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Lamp_shell_front_electronics.png)

#### Adding standoffs for attaching the Lamp Shell Front and Back pieces together
I modeled a set of circles on the lip of the Lamp front shell and extended them down to the surface and then extruded holes all the way through to make room for the heat set inserts. For these inserts, I decided to use the larger 4-40 size screw which required .157" holes (Thanks Glenn) Then, I projected the sketch used to make these standoffs onto the opposite part, the Lamp shell back. For these, I extruded the   standoffs up beyond the end of the curved part and then created an extrude cut beyond the surface of the standoff in order to clean up the edge of the lamp shell back. Finally, I added counter bore holes to allow the head of the screw to drop in below the surface of the standoff.

![Section view of Heat Set holes and Standoffs](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Lamp_standoff_section_view.png)

![Lamp Standoffs](https://github.com/jeffellenbogen/BikeLight/blob/main/images/Lamp_standoffs.png)
