# DisplayCaseCircuit
Current mirror circuit designed for use on an STM32 Nucleo microcontroller

## Overview 
Current mirror circuit, uses FQP30N06 N-channel MOSFETs to match current over two LED strips

C programming uses STM32 HAL libraries, GPIO takes input from a switch which causes the PWM to fade in from 0 to 99. You can press a button to switch the duty cycle until it turns off; then back up to max. 

The Current Mirror and degeneration resistor values were selected based on off-the-shelf parts to get as much forward current over the LED-strips as possible without going over the parts maximum rating. The circuit is being powered by a 5V supply from the microcontroller, the maximum safe value for LED strip is ~150mA, this setup pushes 130mA mirrored over both LED strips when simulated. I chose 22 ohms on the master transistor, and 1 on each of the mirrored transistors. These values were picked via iterating in SPICE with resistor values I had on hand.



## Motivation
I wanted some familiarity using SPICE to simulate a circuit I designed, as well as experience in analog circuit design, so I decided to make a circuit to drive a display case's LEDs using a microcontroller.

This project combines embedded programming with analog circuit design.

There are a few things I would improve/add to this project. I could see wireless comms being something I add, you can use serial communication to potentially turn on a system of 
display cases. I would also add hardware debouncing, and better control over turn on/off on the software side. 

I am thinking of converting this to bare metal embedded C and making it better that way, I am more comfortable with bare metal than using libraries. 

![Here's a video](https://github.com/user-attachments/assets/ea43dbbf-5963-471d-a7c7-eb0c0c4db3d6)

![LED strips lit using circuit](https://github.com/user-attachments/assets/77028f57-3529-4e2e-b72c-921ee4c20350)\
*LED strips lit using the circuit*

![Underside soldering on perfboard](https://github.com/user-attachments/assets/bdb61e92-b99a-4696-8f44-ba5159b9a741)\
*Underside soldering on perfboard*

![Schematic simulated in SPICE](https://github.com/user-attachments/assets/bf279ad7-8491-4eb9-993d-15fada4d6ef1)\
*SPICE Schematic with simulated values*

