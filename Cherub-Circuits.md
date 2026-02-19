# Cherub Power Circuits
In the "getting to know your Cherub" corner of the wiki, here are the circuits I have found on my adventure.

## Main Power Circuit
This maintains the boiler temperature. When cold, the pressurestat circuit is closed and the boiler element heats up. When the pressure hits whatever the pressurestat is calibrated to, the circuit opens to stop heating. The pressurestat indirectly controls the temperature of the boiler, this is not done with a temperature sensor. As the boiler maintains a pressure the boiling point is raised e.g. 1.1 bar is around 120 deg C. This is what generates the very generous amount of steam the Cherub can create - the steam wand is directly connected to the top of the boiler.

## Fill Level Circuit
If you use the steam or hot water tap (which is fed directly from the boiler using the boiler pressure to push it out) then the water level will drop in the boiler. There is a level sensor which closes a solenoid on the inlet manifold and activates the pump - this directs water into the boiler until the level sensor is triggered again. If you are interested in the "perfect shot" this can be bloody annoying if it does this in the middle of a shot - you will get a blip in the pressure as the pump is pushing water to the group and boiler. It can do it but it does do something funky to the flow into the group and ruin a shot.

## Pump Circuit
This is the circuit I tapped in [[Iteration 1: Shot Timer]]. It's probably the most basic one in that it has a switch all of it's own and you can hear it working. The only bit that you don't see is the brew solenoid - this closes the outlet in the group so when the pump is running pressure will build up in the portafilter. When the switch is deactivated, the solenoid opens and despressurises the group giving the characteristic "snort" into the drip tray.

## Temp Safety Circuit
There is a temp circuit but it appears to be just for safety. I don't know much about it but it looks like it will cut the power to the heating element when it hits a fixed upper temp.