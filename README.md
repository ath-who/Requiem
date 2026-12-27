# Requiem

## Overview


Its a cnc machine , ;-; 

## Why


There is no one particular why but if i had to say :
i really really like making cool hardware and usually prototyping for box related stuff or aluminium stuff costs a ton over time , after doomscrolling for hours i landed on making your own 3d printer and cnc machine type videos and i was like "YOOO THATS SO COOL, MAYBE I CAN COOK LIKE THIS", and so i spent bunch more time doomscrolling but what i found were arduino based cnc, mostly wired. :((((((

knowing myself for loosing cables and falling due to them :D , i started to look for alternatives such as ESP32 Based builds and I found my type, wait that sounds wron- anyway , i got so locked in on this project that i whipped this up nicely , im proud of this cuz this took my brain power, a LOT of pcb problems , and that drc just wanting to end me , but alas i survived.

OH and the actual answer to this main question is , making my own makerspace by myself, i mean its so cool like im tony no i mean victor uhhh no tony UHHHH LIKE Robert Downey Jr.

## Technical Specifications


1) **Working Area**: X 300x200x50 mm (smol but enough trust bro trust)
2) **Spindle**: 500W air cooled spindle
3) **Motors & drivers:** 3× NEMA17 48 mm with 3× TB6600 drivers (1.2 A, 1/16 microstep)
4) **Controller:** ESP32 devkit + FluidNC (GRBL-based) on a custom KiCad carrier board with 74HCT245 3.3 -> 5 V level shifter, Wi-Fi WebUI + USB-C
5) **Mains / e-stop:** custom 100×62 mm mains board

## Limitation

Cannot be used for steel as the spindle is not strong enough T_T

## 3d Render

![render](Images/cad_main.png)

## PCBs

![pcb1](Images/kicad-pcb-silkscreen-3d.png)  
![pcb2](Images/mains-pcb-3d.png)

## Wiring Diagram

![Wiring](wiring-diagram.png)

## Box 
![box](Tha_Box.png)
