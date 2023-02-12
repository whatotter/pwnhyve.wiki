while paying 30ish dollars for a ups battery is safer, this is like 5-15 bucks and very unsafe (depending on your work)  
this is all highly theoretical, i have my stuff on order and i am currently waiting for it to come  
so far i dont see why it would go wrong  

things you will need:
- a multimeter
- a [134n3p](https://www.amazon.com/ALAMSCN-Converter-Lithium-Charging-Protection/dp/B08L6FYFNP)
  - if you dont have a 134n3p, you can harvest it from a powerbank; scroll to bottom
- a [3.7v battery with more than 200mah (HAS to be 3.7v)](https://www.amazon.com/KBT-3-7V-400mAh-Li-Polymer-Battery/dp/B09SV34ZJC)
- a soldering iron with required tools
- a will to live
- probably some eye protection
- stranded wire
- a small switch
- desoldering wick or some way to desolder stuff

# setting up the 134n3p
~if your n3p came with the female usb header pre-soldered, desolder it using your desoldering wick or your solder sucky~  
rip off the battery's JST header and strip the wire to expose the copper strands; solder positive to B+, and negative to B-

![image](https://user-images.githubusercontent.com/42103041/218296045-46719972-5ad9-42da-afb6-afae09d8b1b0.png)  

a light might come on if your battery came pre-charged, if it doesn't then use the micro-usb header to charge the battery for a bit; leave it for 3-10 minutes if charging  

grab your multimeter and make sure that the positive and negative power leads on the usb are showing approx 5v; 5.1v and 4.9v is relatively fine  

if its not showing +/-5v then the voltage is only chosen by power negotiation or by when its is actually being used; you can take the risk and keep going, or give up now and try to find a 134N3P that does constant 5V

now grab your phone charger, or something that uses usb to power itself, and plug it into the female usb a header  
if it were to be a phone, it should say that its charging  

if you had the issue of the N3P not giving constant 5v, check again with your multimeter; if it says 5v then your n3p is not broken and it might still work; if its below 5v, it's a broken N3P

### the "fun" part
unplug your battery (gotta have some sort of safety)  
desolder the female usb header  
solder 2 wires to the edges of where the usb is (please dont mix up the wires) 

![image](https://user-images.githubusercontent.com/42103041/218296527-d33d39e3-daf2-42d2-a4fa-8944000e2adc.png)

plug in your battery once everything is soldered  
grab your multimeter again and make sure that the positive wire is outputting 5v and you didnt mix up the wires

# wiring it to the pi
there is 2 ways of doing this; power via GPIO pins or by USB  

![image](https://user-images.githubusercontent.com/42103041/218296738-19eed77c-da6a-45d6-a706-17d4317fc75d.png)

powering via the USB pads is much safer; i believe the pi zero has protection there and not 5V gpio  
it's also much easier  

* continuing tomorrow *