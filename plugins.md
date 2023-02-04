# networks.py

both of these are still WIP
### evilESP
evilesp windows dos, [CVE-2022-34718](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2022-34718)
### arpSpoof
arp spoof a target

***


# onIdle.py
if the name doesn't say anything, its whats being ran when your pwnhyve's screen goes idle  
edit it as much as you'd like

***


# usbPayloads.py
### payloads
is a folder of the duckyscript scripts you have in `.\core\plugins\payloads`
### wxHoaxShell
a windows10 hoax shell, assuming that powershell is already opened in a window, since on most restricted systems run is disabled  
a step by step way of using this:
- make sure you are ssh'd into pwnhyve, and start the modified villain script by doing `sudo python3 ./core/villain/villain.py`
- it should start a custom socket server to generate payloads, wait for it to start
- once done starting, keep your ssh session open and open powershell (must be powershell) on your victim's system
- run the payload
- victim should come up in villain
- profit
### pullIP
pull ipv4 address of a system, by using tcp sockets and accessing it through a browser  
make sure that the browser is already open beforehand

***


# utils.py
## usbUtils
- usbSteal
    * steal files from a usb; dongle required
- umountUSB
    * unmount or mount piusb.bin file from usb host system, able to be readable on pwnhyve's os
- mountUSB
    * mount piusb.bin file to be read by pwnhyve, or you; do umountUSB before running this
- toggleUSB
    * toggle usb mass storage device capabilites; also restarts hid, but completely removes usb from the host system
## nwkUtils
- monitorMode
   * self explanatory, toggle monitor mode on specified interface in config.json
## systemUtils
- shutdown
   * i wonder what this does
- reboot
   * i wonder what this one does too
- system_info
   * show system info about the pi; feel free to make an issue to add more things to here; other than the ip address of the pi
- localSSHMode
   * a work-in-progress RNDIS mode for the pi so you can ssh and ping the pi over usb (for some reason doesnt work (atleast for me))
   * will be moved to a modified version of usb serial
***

# wifi.py
## marauder
  functions inspired by JustCallMeKoko's esp32 marauder + more
  - pwnagotchi
    * actively deauthenticate and steal wpa2 handshakes; uses the same backend as the pwnagotchi, just without the ai
  - beaconSpam
    * spam beacons using scapy; very hit or miss (for me) for some reason
  - rssiReader
    * more like a router info reader, show data and info bettercap got from broadcasting beacons like access points and routers