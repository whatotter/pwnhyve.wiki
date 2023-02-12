while paying 30ish dollars for a ups battery is safer, this is like 5-15 bucks and very unsafe (depending on your work)  
this is all highly theoretical, i have my stuff on order and i am currently waiting for it to come  
so far i dont see why it would go wrong  

***

### DISCLAIMER
i am not responsible for your bad soldering and any battery explosions; you are expected to take safety precautions and are responsible for all your wrong doings

***


things you will need:
- a multimeter
- a [134n3p](https://www.amazon.com/ALAMSCN-Converter-Lithium-Charging-Protection/dp/B08L6FYFNP)
  - if you dont have a 134n3p, you can harvest it from a powerbank; [scroll to bottom of page](https://github.com/nototter/pwnhyve/wiki/making-your-own-pi-zero-battery-ups#harvesting-a-power-supply-module-from-a-powerbank)
- a [3.7v battery with more than 200mah (HAS to be 3.7v)](https://www.amazon.com/KBT-3-7V-400mAh-Li-Polymer-Battery/dp/B09SV34ZJC)
- a soldering iron with required tools (i recommend the pinecil but usually any other would work)
- a will to live
- probably some eye protection
- stranded wire
- [a small switch](https://www.aliexpress.us/item/2255801021214741.html)
- [desoldering wick](https://www.amazon.com/Lesnow-No-Clean-Desoldering-Removal-Dispenser/dp/B094GZ6CPZ) or some way to desolder stuff

# setting up the 134n3p
~if your n3p came with the female usb header pre-soldered, desolder it using your desoldering wick or your solder sucky~  
rip off the battery's JST header and strip the wire to expose the copper strands; solder positive to B+, and negative to B-

![image](https://user-images.githubusercontent.com/42103041/218296045-46719972-5ad9-42da-afb6-afae09d8b1b0.png)  

a light might come on if your battery came pre-charged, if it doesn't then use the micro-usb header to charge the battery for a bit; leave it for 3-10 minutes if charging  

grab your multimeter and make sure that the positive and negative power leads on the usb are showing approx 5v; 5.1v and 4.9v is relatively fine  

if its not showing about 5v then the voltage is only chosen by power negotiation or by when its is actually being used; you can take the risk and keep going, or give up now and try to find a 134N3P that does constant 5V

now grab your phone charger, or something that uses usb to power itself, and plug it into the female usb a header  
if it were to be a phone, it should say that its charging  

if you had the issue of the N3P not giving constant 5v, check again with your multimeter; if it says 5v then your n3p is not broken and it might still work; if its below 5v, it's a broken N3P

### the "fun" part
1. unplug your battery (gotta have some sort of safety)  
2. desolder the female usb header  
3. solder the ground wire to the far right (looking from the back), then split your power wire into 2 even ends and strip both ends so you have 2 wires, both with wire sticking out  
5. solder your switch to the wires, and then solder your wire with the switch to the far left (also looking from the back) of the N3P

![image](https://user-images.githubusercontent.com/42103041/218296527-d33d39e3-daf2-42d2-a4fa-8944000e2adc.png)

plug in your battery once everything is soldered and switch the switch  
grab your multimeter again and make sure that the positive wire is outputting 5v and you didnt mix up the wires

# wiring it to the pi
there is 2 ways of doing this; power via GPIO pins or by USB  

![image](https://user-images.githubusercontent.com/42103041/218296738-19eed77c-da6a-45d6-a706-17d4317fc75d.png)

powering via the USB pads is much safer; i believe the pi zero has protection there and not 5V gpio; it's also much easier  

once you've chosen what you'd like, solder the output wires to the spots you've chosen; i highly recommend going with usb  

for the people with 3d printers or resin printers or anything of that matter, you can "prettify" and not have to hot glue all the stuffs onto the pi zero: (stl file will be uploaded to a cdn eventually)  
for the people without 3d printers, you could use a cut piece of 3mm thick wood, or a cut perf board, or if you bought the iuniker usb stem, an acrylic "spacer" comes with it  

hotglue the 134n3p to one side of the spacer (if your using the 3d printed spacer, the one with the notch on the right) with the micro usb header facing DOWN  

![image](https://user-images.githubusercontent.com/42103041/218323933-8122e921-6cd6-4fcb-a214-2b36c49c6604.png)

for a power via usb setup, it would look like this  

![image](https://user-images.githubusercontent.com/42103041/218324294-6b23d3be-4a89-4429-bfca-e110842da725.png)  

you can change where the switch is though  

if you dont have a 3d printer, use kapton tape or double sided tape to keep the 134n3p, battery, switch, and wires in place

# the finish?
once everything is wired up (your pi, the battery, the switch, the 134n3p) flick the switch and see if the pi turns on  
if it does, congrats! you now have a 10 dollar battery that is probably not that worth it  

- if it doesnt work, check all wires to see if they're outputting 5v; make sure that your switch isnt broken either  
- you can try connecting microusb power to the N3P and seeing if it works then, or just charge the battery
- some N3Ps dont support charging and discharging at the same time; try charging the battery for a while
- check your solder joints, and check for any shorts

# harvesting a power supply module from a powerbank
if you already finished, you dont have to read this

### disclaimer
it's also more cost effective to buy a 134n3p off of amazon, but you might have spare power banks laying around; dont order a power bank just to harvest the n3p from it  
also most power supplies dont use the exact same 134n3p, but "clones" of it; dont expect it to be a genuine 134n3p  
i will refer to the power supply module from said powerbank as "clone n3p"

### finding the powerbank
usually, the cloned n3p is used in small power banks, ranging from 1800mah to 2800mah capacities, since they are usually powered by a singular 18650 battery  
another giveaway is that the usb power out port is right above/below the micro usb port, and is about 2-3mm separated from each other  

some examples:  

![image](https://user-images.githubusercontent.com/42103041/218325780-108b0699-a8c2-45fe-bd3b-80bc36c0fd85.png)  
![image](https://user-images.githubusercontent.com/42103041/218325950-e437625f-58ff-417e-a175-60ef323797d6.png)
![image](https://user-images.githubusercontent.com/42103041/218326064-73f01ae2-1b15-4bcb-98e1-95b66af2e5ad.png)
![image](https://user-images.githubusercontent.com/42103041/218326129-74ac8e99-4aad-41f5-b9ac-c3af9a8d49f6.png)

i think you understand now  
opening the power banks with the metal casing is really hard, since you cant just safely grind away the case without possibly blowing up  
the circular power banks usually have a screw top that you can unscrew and easily take out the clone n3p  
theres also some box power banks that are plastic that break open like legos  
once you have your thing, desolder the battery from the clone n3p and boom, you have your N3P and can possibly continue on with this tutorial

