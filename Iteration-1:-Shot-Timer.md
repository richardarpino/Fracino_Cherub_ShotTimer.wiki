# Goals
**What I wanted:** For a timed shot triggered directly by the pump switch, removing the need to do this manually on my scale

**Things I wanted to learn:** The electrical circuits of the Cherub and some basic control code in C++ on a ESP32 microcontroller

## Tools Required
* [0.25-1.5mm² Ratchet Crimper Plier Crimping Tool](https://www.ebay.co.uk/itm/285847851734)
* Long Nose Pliers
* Wire Strippers
* Multimeter with Continuity Test option
* 3D Printer and ABS, TPU Filament (Optional)
* [Parametric Junction Box Builer](https://makerworld.com/en/models/1817703-smart-parametric-enclosure-junction-box-builder)
* [Parametric Grommet Generator](https://makerworld.com/en/models/1657835-parametric-grommet-generator) - this particular one came up small on smaller grommets so you will need to tinker a bit
* [TTGO T-Display Case](https://makerworld.com/en/models/1388397-ttgo-t-display-enclosure)

## Materials Required
* [Tri-rated Panel & Conduit Cable 1mm² 18AWG](https://www.ebay.co.uk/itm/326367260647)
* [Silicone 22 AWG Cable - you will need various colours](https://www.amazon.co.uk/gp/aw/d/B07G744V5Z/)
* [6.3MM Piggyback Spade Connectors 3 Way Adapter Dual Male to Single Female Crimp](https://www.ebay.co.uk/itm/317462661535)
* [240V 220V AC Mains Sensor optocoupler](https://www.ebay.co.uk/itm/272619019157)
* [Heat Shrink Tubing - in a range of sizes](https://www.ebay.co.uk/itm/187557502682)
* [6.3mm Spade Connectors for AWG 18-13](https://www.amazon.co.uk/Satisby-6-3mm-Spade-Connectors-Conductive/dp/B0CXDKD5Y6/ref)
* Electrical Conduit Box that is good for 40 deg C environments (Optional - if you don't have a 3d Printer and ABS then you will need to buy one)
* 6mm Rubber Grommets (Optional - if you don't have a 3d Printer and TPU then you will need to buy some)
* "Super" Instant Adhesive
* [ESP32 Microcontroller with built-in Display](https://www.aliexpress.com/item/1005005970553639.html)
* Case for chosen microcontroller - T-Display compatible/clones have plenty of 3d printable cases on MakerWorld or Thingverse
* Dinky 10cm Cable Ties
 
## Skills Required
* Creating a new Spade Connector using a Ratchet Crimp tool
* Using a multimeter to understand the circuits you are interested in, using continuity tests
* Using VS Code or similar to flash a microcontroller
* Using a 3d Printer (Optional - you can buy a lot of the things I printed, it's just more annoying)

# Step 1: Fitting Case

Your optocoupler will need a home. I 3d printed one with a parametric builder, allowing me to create one the size I wanted (59mm Wide, 99mm Long, 32mm Deep). If you are printing one bear in mind that if you are housing inside the case it does get hot so check the service temps of anything you put in it and print it in something that won't deform. I used ABS which is holding up nicely.

![Freshly minted ABS Case - see links above](https://github.com/user-attachments/assets/18797c90-814d-465d-9015-30131224628d)


I attached mine above the CIGAR control unit using an exist screw on the water tank assembly. (Picture to come)

I printed my case with holes - 2 on the bottom, one on the left (facing the front of the machine). I found I could get 2 of the 18 AWG Tri-rated cables through a 6mm hole with a grommet having a 4mm hole.

# Step 2: Tapping Pump Switch

You obviously know which one of the switches is the pump switch. You are interested in where the cables going into this come from and go. If you have tinkered with this stuff before, it might be obvious just looking at it! For the rest of us, we can use a multimeter to find out.

![Back of the Brew Pump Switch](https://github.com/user-attachments/assets/bd12d4a3-5ae8-4211-9647-ad88ed2ecb63)

With the machine off and unplugged, put the multimeter into Continuity test mode and use it to find which of the attached cables ends up at the pump terminals. I'm not going to try to teach that here - AI and Google are your friend. TL;DR version - the second row, left and right go to both the brew solenoid and the pump. So the solenoid closes the group head outlet and pump shoves water into the group head. 

There is already a tee there (one for the pump, one for the brew solenoid) but using the piggy back spade connectors, it's pretty easy to add a third. You will need to run 2 of the Tri-rated cables around to your box, fixing with cable ties against the existing loom that ends up back at the CIGAR unit. (Picture to come)

# Step 3: Cabling to Optocoupler and Testing

Once you get the Pump trigger tables from step two to the box, you can strip the ends and clamp these into the input junction of the Optocoupler.

![Optocoupler Board to isolate the high voltage pump world from the low voltage microcontroller world](https://github.com/user-attachments/assets/82c11532-ce53-494e-a11f-e1cf1e3b7743)

The optocoupler will turn the high voltage signal from the pump circuit into a sort of clean DC signal we can read on one of the pins on the microcontroller. As the optocoupler basically clips the positive part of the AC oscillation, although you can't see it the optocoupler is being switched off and on at 50Hz. We will need to 'debounce' that signal in some code to make a dependable trigger for the code we intend to run when the circuit is on.

Once you have connected the cable, you can power on and flick the pump switch. Most Optocoupler boards have an LED to indicate a trigger signal is being sent. At this point you can close up the box and put the case back on - I can't be missing a coffee each day so I did this a lot!

# Step 4: Printing ESP32 Case and Mounting it

My ESP32 board is a cheap knock off of a LILYGO T-Display. It has a tiny screen and 2 in built switches. It happens to be the same size as a T-Display and there are plenty of cases to look at. I tried to find one that had a back that would be easy to get some cables in and where there would be some space inside so things didn't get difficult when I added cables to the board.

My machine is "Willy Wonka" purple so metallic PLA is the only way to go here. The back was black ABS as the front of the machine does get quite warm. I stuck magents to the back so it would stick to the case of the machine.

![Printing the TTGO Display Case](https://github.com/user-attachments/assets/e7746e36-7908-474f-b6ab-92f9968b2108)


# Step 5: Flash ESP32 with the code from this project

Once you have a build on the board, you can configure OTA updates and that makes everything easier. Doing this before you solder the board is definitely helpful. Which is not what I did.

# Step 6: Soldering Control Cables to ESP32

I am not good at soldering. The board is tiny, the holes even smaller, the cables filaments are really fine and hard to see. The general guidance is to tin everything, flux like mad and then hopefully solder will flow nicely. I found there was so little space between the terminals and terminal holes that tinning was not an option. So I doubled down on the flux and found that if the cable entered from the back i could get a reasonable joint on the front. I had some stiff arm clips which worked well for holding everything - one on the board and one holding the cable in place. I used a tiny paint brush to add the flux and really, really whacked up the temp so I could get a good flow quickly.

![Soldering control and power to the board](https://github.com/user-attachments/assets/b1c990ad-cf40-4fc8-bcd2-7bdcbc012372)

By the end I was getting nice and bright solder joints which felt mechanically strong. Top Tip: Make sure you push the cables through the back FIRST! I forgot several times and had had trouble running the cable out of the hole at the back of brew solenoid (so I didn't have to create a new one) meaning I had to unsolder and redo it.

For this iteration, I powered via an "umbilical cord" with a USB-C cable and power adapter. This turned out to be handy for flashing the board and tweaking the code as I could power the board without powering the machine. I ran the board like this for a week or so while I got the code to a stable state.

At this stage, the project looked like this - only showing the timer and a lot of coffee stains (hey, it's a hard working machine and shiny steel is way too much effort to clean everyday!):

![Shot Timer in place and working with umbilical cord for power](https://github.com/user-attachments/assets/b2c3c54c-73da-47a1-ba44-0f7e90f1d904)
 