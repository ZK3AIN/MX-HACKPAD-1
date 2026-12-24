# MxHackpad


A 4 button Macropad with a rotary encoder and a 0.91" OLED screen to be used with my Huion H580x drawing board.

it uses zmk firmware using LVGL to power the display.\
it also includes a battery and bluetooth/wired modes (bluetooth functionality will be added in a future firmware update, that why a battery is included in the BOM)

# Features:
- OLED screen  
- Metal Dial for volume and media control
- 4 GATERON Milky Blue Switchs
- swappable MCU

# FREECAD MODEL:
it is made of a 2 part design (top + bottom) screwed together by 4 M2.5 screws


<img width="1166" height="815" alt="Screenshot From 2026-12-24 21-04-19" src="https://github.com/user-attachments/assets/db480069-c3e0-430d-a8a7-6caeec497876" />

<img width="1166" height="815" alt="Screenshot From 2026-12-24 21-03-34" src="https://github.com/user-attachments/assets/2c7e76a6-09ce-4175-8206-c07ca4ef71c1" />

<img width="1325" height="830" alt="Screenshot From 2026-12-24 21-02-51" src="https://github.com/user-attachments/assets/5be1c94f-38c9-41c7-8110-85e495e2b845" />


# KICAD:
Custom designed 2 layer PCB 


<img width="1266" height="716" alt="Screenshot From 2026-12-22 11-22-00" src="https://github.com/user-attachments/assets/468cb21d-2267-43ae-920f-fabd15771cb9" />

<img width="1013" height="870" alt="Screenshot From 2026-12-22 11-22-48" src="https://github.com/user-attachments/assets/68b3d9c8-4030-4d0c-96f4-cd82778d19f7" />

<img width="1052" height="902" alt="Screenshot From 2026-12-22 11-23-04" src="https://github.com/user-attachments/assets/82defab9-32e4-43f5-b8b6-43b24cb24e1a" />

<img width="964" height="823" alt="Screenshot From 2026-12-22 11-23-32" src="https://github.com/user-attachments/assets/0aa71242-0c57-468e-a4b7-f04736616322" />


# FIRMWARE
MxHackpad uses ZMK firmware. 
Its my first time writing firmware so it took the most time of the whole project.

Key 1: Ctrl + C \
Key 2: Ctrl + V \
Key 3: Ctrl + Z \
Key 4: ENTER \
Rotary Encoder Rotate: Volume Up/Down \
Rotary Encoder Click: Toggle Mute\
All can be reprogrammed later\

### Full source code:
https://github.com/ZK3AIN/zmk-config

# Bill of Materials (BOM)
The full Bill of Materials is available in [BOM.csv](./BOM.csv).

## AI Disclosure:
During this project, I used AI to assist in writing firmware and how to use FREECAD and Kicad.
