# PLEASE DONT DO THIS. A PCB IS IN THE WORKS AND SO IS SIMPLER WAYS.
#  IF YOU WERE TO CONTINUE DOING THIS, YOU ARE AT YOUR OWN HANDS.

while paying 30ish dollars for a ups battery is safer, this is like 5-15 bucks and very unsafe (depending on your work)  
~this is all highly theoretical, i have my stuff on order and i am currently waiting for it to come~ **it works perfectly fine, actually is safe**  

***

### DISCLAIMER
i am not responsible for your bad soldering and any battery explosions; you are expected to take safety precautions and are responsible for all your wrong doings

***


things you will need:
- a multimeter
- a [134n3p](https://www.amazon.com/ALAMSCN-Converter-Lithium-Charging-Protection/dp/B08L6FYFNP)
  - if you dont have a 134n3p, you can harvest it from a powerbank; [scroll to bottom of page](#harvesting-a-power-supply-module-from-a-powerbank)
- a [3.7v battery with more than 100mah (HAS to be 3.7v)](https://www.amazon.com/Battery-Compatible-Nintendo-Switch-Joy-Controller/dp/B088Y81BX1)
  - a rule of thumb: around 25mah lasts around 5 minutes with a pi (full blast i think) (0.25 amp average); 100mah lasts around 20-30 minutes, you know the rest
  - you can get decently sized batteries from drones; you can buy batteries for drones too, since most of them are 3.7v circuits
  - prefer SLIM batteries; it will get you later on with size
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

grab your multimeter and make sure that the usb positive side is showing approx 5v; 5.1v and 4.9v is relatively fine  
(!!!STILL CONTINUE IF ITS NOT 5V!!!)  

now grab your phone charger, or something that uses usb to power itself, and plug it into the female usb a header  
if it were to be a phone, it should say that its charging  

### the "fun" part
1. unplug your battery (gotta have some sort of safety)  
2. desolder the female usb header  
 
![image](https://user-images.githubusercontent.com/42103041/221728083-61ab865a-328c-40b4-a0c5-83770a098001.png)

3. solder the ground wire to the far right (looking from the back), then split your power wire into 2 even ends and strip both ends so you have 2 wires, both with wire sticking out  
5. solder your switch to the wires, and then solder your wire with the switch to the far left (also looking from the back) of the N3P
(queue my shitty soldering)

![image](https://user-images.githubusercontent.com/42103041/221729301-459bb5e9-f113-4220-a8f6-c39560f840f6.png)



plug in your battery once everything is soldered and switch the switch  
grab your multimeter again and make sure that the positive output (the pi's) side is outputting 5v and you didnt mix up the wires

if its not showing 5v then the voltage is only chosen by power negotiation or by when its is actually being used; ~you can take the risk and keep going, or give up now and try to find a 134N3P that does constant 5V (i did the first option and got lucky)~ *FIXABLE WITH https://www.amazon.com/gp/product/B07L76KLRY?psc=1*  

![image](https://user-images.githubusercontent.com/42103041/221729018-c21567c1-77a9-4463-ad8c-22dd19a54bf1.png)


# wiring it to the pi
there is 2 ways of doing this; power via GPIO pins or by USB  

![image](https://user-images.githubusercontent.com/42103041/218296738-19eed77c-da6a-45d6-a706-17d4317fc75d.png)

powering via the USB pads is much safer; i believe the pi zero has protection there and not 5V gpio; it's also much easier  

once you've chosen what you'd like, solder the output wires to the spots you've chosen; i highly recommend going with usb  

for the people with 3d printers or resin printers or anything of that matter, you can "prettify" and not have to hot glue all the stuffs onto the pi zero: (stl file will be uploaded to a cdn eventually)  
for the people without 3d printers, you could use a cut piece of 3mm thick wood, or a cut perf board, or if you bought the iuniker usb stem, an acrylic "spacer" comes with it  

wrap your 134n3p in kapton tape to prevent shorts

hotglue the 134n3p to one side of the spacer (if your using the 3d printed spacer, the one with the notch on the right) with the micro usb header facing DOWN  

![image](https://user-images.githubusercontent.com/42103041/218323933-8122e921-6cd6-4fcb-a214-2b36c49c6604.png)

for a power via usb setup, it would MAYBE look like this  

![image](https://user-images.githubusercontent.com/42103041/218324294-6b23d3be-4a89-4429-bfca-e110842da725.png)  

you can change how you want it though, and you don't need to use my spacer; the iuniker usb stem has a acrylic "case" that you can use as a spacer  

if you dont have a 3d printer, use kapton tape or double sided tape to keep the 134n3p, battery, switch, and wires in place

# the finish?
once everything is wired up (your pi, the battery, the switch, the 134n3p) flick the switch and see if the pi turns on  
if it does, congrats! you now have a 10 dollar battery that is probably not that worth it  

- if it doesnt work, check all wires to see if they're outputting 5v; make sure that your switch isnt broken either  
- you can try connecting microusb power to the N3P and seeing if it works then, or just charge the battery
- some N3Ps dont support charging and discharging at the same time; try charging the battery for a while
- check your solder joints, and check for any shorts

# my work
i "followed" everything on this tutorial
with the iuniker stem, i soldered the 5v output of the n3p to the 5v pogo pin on the stem; the negative to the gnd side of the pogo pin  
i put the switch next to the pogo pin, the battery in the middle, and the n3p angled at the rear of the stem  

![image](https://user-images.githubusercontent.com/42103041/221730210-98161bc6-1caf-4976-9061-099c8d6ec7d1.png)
![image](https://user-images.githubusercontent.com/42103041/221731946-3b09a8b1-caaa-4406-9cb2-66ad892f3631.png)

with this configuration, the pi zero goes from 11mm (0.4in) to a chonky 30mm (1.2in); should still be enough to fit in your pocket, but still very thick; you can slim it down by NOT using the iuniker stem, which adds 6mm, and finding a slimmer battery; this battery i'm using is 500mah and comes around 12mm  
in total:  

the battery + stem: 6 + 12 = 18mm thick  
battery and stem + pi zero: 18 + 11 = 29mm thickness  

battery w/o stem = around 12-13mm (will use 13mm)  
battery w/o stem + pi zero: 13 + 11 = 24mm  

the bigger the mah, the bigger the battery will be, the thicker the pi will be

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

