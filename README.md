# Pattern-Based-Digital-Lock-System
CSE231 pattern-based digital lock system in Logisim and Shift Register Application in Hardware. Hardware will foreseeably be more updated. This project was done for the CSE231 Digital Logic Design Course. A keypad lock that stores up to 3 four-digit patterns.

## Features
-User mode: In the user mode, the user is allowed to save at max 3 patterns. The user is also able to check and input against all three of them.
-Admin Mode: In admin mode, the admin can view all the patterns, delete and edit any pattern.

For the hardware, due to time constraints only the shift register segment was built where the keypad, octal D registers was used for input and 4 bit shifting connected with he 4 common anode 7-segment displays.

## Files
- logisim/: circuit files
- hardware/: 74HC147, 74HC04, 74LS30, 74LS10, 74HCT14, 74LS273, 74HC47, 0.1 uF capacitors, 10K ohm pull up resistors, 330 ohm resistors, 3V leds for testing, common anode 7 segment displays, jumper wires, 7805 5V regulator, push buttons


## Limitations
Patterns are lost at power-off. Fixed 4-digit length.

## Final Project Look
![The image goes here](https://github.com/Pam236/Pattern-Based-Digital-Lock-System/blob/main/Final%20Design/final%20project%20image.png?raw=true)

## For juniors
- Build it stage by stage and test each part before moving on.
- Debugging takes longer than building, so start early.
- Use this as a reference, not a copy. Your teacher will want to see that you understand it.

Best of luck, kiddos! ૮₍˶ᵔ ᵕ ᵔ˶₎ა
