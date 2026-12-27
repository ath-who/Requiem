---
title: "Requiem"
github: "https://github.com/ath-who/Requiem/tree/main"
description: "making a whole ahh cnc-machine from scratch"
created_at: "2026-12-24"
total_time: "21h 48m"
---

# December 24, 2026: Made Progress on Fusion
<!-- fabricate:entry 7724 -->

I started this out like 7 hrs ago with the design and parts i wanted to use, that took like 2 hrs to find (trying to find sellers which ship to me is hard)
the biggest expense in the entire thing is the spindle(ofc) so i searched extra hard for it and came across some good ones.

After that last 6 hrs in thinking of plus making the basic design of the CNC - Machine.
The main idea for making this is to actually be able to process everything I need for a future project
(a very cool one indeed). this way i save alot of cost in sourcing prototypes again and again.
It took me this much time because im not a Fusion360 God ofc, 

oh also all the youtube i consumed , im basically making a gogeta out of em :p

i will now try to color code them a bit for easy understanding and will journal after a short break!!

The base frame photo is just before i was starting, T_T , i was pretty scared lowk.

![](https://fabricate.hackclub-assets.com/a0d3ac1f44a33fe2aeccdc0ca65ee34c07fdde21ce0945d8de8388f16e2e9218/image-png/V_1.png)
![](https://fabricate.hackclub-assets.com/2148b01ccf1e09d769cd777aba19b37da33f71927f36588efa6d787e6e70f14d/image-png/starting.png)

**Total time spent: 5h**

# December 24, 2026 (entry 2): Finer Details On Fusion360
<!-- fabricate:entry 7730 -->

Nearly Completed with the entire Fusion360 work , made finer details, screw areas with actual measurements, added limit switches, and also color coded most stuff to match it.
the only remaining things are measurements for the electronics box and the mains switch which i may do right now or at the end.
Im pretty happy with the work i did, considering its my first full sized big ahh machine.

TY FOR READING !!!

![](https://fabricate.hackclub-assets.com/34c141872c34e4b51155c324a84073622f6822ac9d4592776ac91d9a9d6059f6/image-png/Screenshot%202026-12-25%20112006.png)
![](https://fabricate.hackclub-assets.com/93375cb98e3e6af0010c32270453db6932ebcf3dc80bcb05cbb0cb961774992b/image-png/Screenshot%202026-12-25%20112022.png)

**Total time spent: 2h**

# December 25, 2026: Fully Completed The CAD work and Started PCB
<!-- fabricate:entry 7850 -->

Im finally done with the cad work fully , was confused where the electronics and stop switch would be so made an electronics box for all that.

Completed the schematic , labeling part and placement of electronics in the pcb
making a custom pcb to a)have less wiring problems  b)have upgradability in the future if i switch to a better spindle 

the red crossed ones are dnps (do not process parts) i added just so that in the future these are what i have to upgrade if i make a bigger/stronger build :p

![](https://fabricate.hackclub-assets.com/f1d4f64bb16c3f64482063bb545dea57ede26403cdc675848948462602aca21e/image-png/Screenshot%202026-12-26%20112319.png)
![](https://fabricate.hackclub-assets.com/3e1e53b401bd3c4cdd4a7ce95a5eeabf0a07bf3de443dfbe096a83007ecebf75/image-png/11-kicad-schematic-render.png)
![](https://fabricate.hackclub-assets.com/d19a9b268e0f9992b739decbbe69dd5d16df710ebc8cc12a729a419e4ec6dc9b/image-png/13-kicad-placement-render.png)

**Total time spent: 2h**

# December 26, 2026: FINALLY made the PCB
<!-- fabricate:entry 7875 -->

After SOOOO many wirings , getting stuck in loops and SO MANY ERRORS im finally done with this,
the wiring might not be the cleanest but it is what it is now </3 .

the DNP parts are disconnected and except those all things are working fine,
so the incomplete looking wiring is its, not a problem.
made the gerbers for all of it.

just found out i have to also make a box for it, sooooo..... a lil bit of cad is needed after this the electronics box is left and then the firmware

![](https://fabricate.hackclub-assets.com/9180f2fc60a4a08db7679577fbe7da31ade833ddbc7dbcbd447dd11e1a66d759/image-png/14-kicad-pcb-silkscreen-window.png)
![](https://fabricate.hackclub-assets.com/aa0db25481fe2070ecb2695ae508de2db0a865c0b7ba60e0c140cb999792d306/image-png/15-kicad-pcb-silkscreen-3d.png)

**Total time spent: 2h 48m**

# December 26, 2026 (entry 2): Made the Cover and the Wiring Diagram!!!
<!-- fabricate:entry 7962 -->

built the cover , not quite sure how it will fit into my budget but oh well, did not take long, plus im going for a mixed build for the box, some part wood rest either print/find plastic coverings.

also completed the wiring diagram for the electronics box , the on/off box , main brain and the motors built it on diagram.net was pretty fun , but did ragebait me a bit NOT AS MUCH AS THE PCB THO , OH MY DAYS.

anyways , not alot is left, 1)firmware <- started searching on how to build this 
2) gcode ofc will have to cook for all 3 axis
3) final bom check
4) readme

![](https://fabricate.hackclub-assets.com/5694971dd88fe516bd130983ff1111cb55ec4be4bb45f9c82df842e15ceff7ad/image-png/Screenshot%202026-12-27%20010316.png)
![](https://fabricate.hackclub-assets.com/88a39f631a9cc0c2c20b5e25c8cda6702df26ac57d7b2db3a49fdf52462e95e1/image-png/19-wiring-diagram.png)

**Total time spent: 2h**

# December 26, 2026 (entry 3): Made The Mains, Done with the firmware AND the BOM
<!-- fabricate:entry 8022 -->

Making Mains was probably the easiest thing of all honestly, its like a kill switch which a big mush button which looks funny, 
It runs FluidNC, the open-source ESP32 GRBL port. What I built is the machine config and pin map for my own carrier board.
and this build supports 2.4 Ghz Wifi connection due to being built around an ESP32 and can be plugged to laptop to use.

Tho what i made is NOT hardware tested till now, but i did try my best to make it :P

also made basic gcode so that once its in working condition (hopefully) I can just start with those on mfd boards to basically check routing and proper working.

I WENT ALL IN ON BOM ONG, 
found all the parts one by one found the nearest seller , then took all their screenshots added to a folder so if someone nearby wants to build this feel free !!!! tho i would say some parts are still locally needed to be searched or 3d-printed ( in india seller <- reason for this is alibaba stuff takes more shipping plus 130% i would have to pay considering all the customs :(  ) 
(All the searched pricings are for 27th - December 2027)
(And im like 70 dollars over budget T_T)

took me like 2 ish hrs making the perfect BOM and photos plus their organisation T_T.

REMEMBER THAT THIS BUILD IS ON A 500W spindle , it can do wood , plastic , copper , and light aluminium
 
YOU CANT DO STEEL WITH A 500W spindle 

Im basically done with it all now just Readme is left!!!!!

Im just uploading the final things to github too :D !!!!

![](https://fabricate.hackclub-assets.com/3810f497be20a470eae3af1260d4e7e543f3ffa1406d45dfee971316d74666bd/image-png/17-mains-pcb-3d-top.png)
![](https://fabricate.hackclub-assets.com/829e17543102c2d4f1d762f1af61aa17878e7aeac0916b7e732e12db2d1ab78c/image-png/18-mains-pcb-3d-angle.png)
![](https://fabricate.hackclub-assets.com/8b055d7e6c1fac795a7a70ee8ca10fd7dd827762a8585028650c8fbda5903013/image-png/Screenshot%202026-12-27%20111736.png)
![](https://fabricate.hackclub-assets.com/2377e27b976f684f7d37fbf77f7fb0b5108091aa50394de6fb64d5ec9a600678/image-png/Screenshot%202026-12-27%20111832.png)
![](https://fabricate.hackclub-assets.com/82f413e89219e0bb5e57f37e0f3f862114f62ec8709749c6989260faa10acf99/image-png/Screenshot%202026-12-27%20112654.png)

**Total time spent: 7h 30m**

# December 27, 2026: Completed The Readme
<!-- fabricate:entry 8032 -->

Completed the readme file and added everything , just getting it sanity checked by it.sJH YAYAY 
all the bom shopping related items can be found in bom-prices in my git page.

![](https://fabricate.hackclub-assets.com/2016d3503ed1280bae14aabf3f3e519ce5879a27abce69ac03605e5a3227f94a/image-png/Screenshot%202026-12-27%20145059.png)

**Total time spent: 30m**
