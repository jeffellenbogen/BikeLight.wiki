Started printing the front and back Lamp shell on the Stratasys uPrint yesterday as well as the clear diffuser on the Form 3. Today, I was able to remove all three parts and begin post processing. The Stratasys parts are in the bath to dissolve support over the weekend and the clear resin diffuser got sanded with a variety of increasingly finer sandpaper to remove the small imperfections from the resin support on the Form 3. It is looking really good and I got a first glimpse of how it looks with the Fib 64 illuminating it. It looks awesome! I'll post pics next week. This led to my discovery and further investigation of a problem...

LiPo Booster / Charger challenges....
The LiPo booster / charger doesn't seem to be charging my 1000 mAh LiPo. I have left it charging several times and it appears to be charging based on the blue LED charge indicator, but when I flip the on/off switch to on (more on this in a moment) the PixelBlaze turns on and lights up the Fib 64 for for less than 10 seconds before it dies. After trying this same thing several times with several chargers, I decided it was time to do some research. I started in the most obvious place... The documentation on the [Sparkfun 5V/1A LiPo Charger Booster](https://learn.sparkfun.com/tutorials/sparkfun-5v1a-lipo-chargerbooster-hookup-guide) page where I purchased the board.

After reviewing the hookup guide several times, I found a few clues to help unravel the battery charging problem....

"The charger IC is making decisions based on the battery voltage and output load, and can be tricked into an invalid mode. Follow these rules to get a reliable charge:

* Turn on the battery switch before connecting the charger.
* Consume no more than 20mA from the output terminals during charging."

### Here's the problem
If the charge board switch is set to ON then the PixelBlaze AND LEDs will draw power and the battery will never charge fully and it certainly draws more than 20 mA.