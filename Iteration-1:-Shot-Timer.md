# Goals
**What I wanted:** For a timed shot triggered directly by the pump switch, removing the need to do this manually on my scale

**Things I wanted to learn:** The electrical circuits of the Cherub and some basic control code in C++ on a ESP32 microcontroller

## Tools Required
* [0.25-1.5mm² Ratchet Crimper Plier Crimping Tool](https://www.ebay.co.uk/itm/285847851734)
* Long Nose Pliers
* Wire Strippers
* 3D Printer and ABS, TPU Filament (Optional)
* [Parametric Junction Box Builer](https://makerworld.com/en/models/1817703-smart-parametric-enclosure-junction-box-builder)
* [Parametric Grommet Generator](https://makerworld.com/en/models/1657835-parametric-grommet-generator) - this particular one came up small on smaller grommets so you will need to tinker a bit
* Multimeter with Continuity Test option

## Materials Required
* [Tri-rated Panel & Conduit Cable 1mm² 18AWG](https://www.ebay.co.uk/itm/326367260647)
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

(To Do)

# Step 4: Printing ESP32 Case and Mounting it

(To Do)

# Step 5: Soldering Control Cables to ESP32

(To Do)



