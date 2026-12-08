# DisplayCaseCircuit
Circuit designed for use with a SMT32 Nucleo-FR466RE

Current mirror circuit, uses FQP30N06 N-channel MOSFETs to match current over two LED strips

C programming uses STM32 HAL libraries, GPIO takes input from a switch which causes the PWM to fade in from 0 to 99. You can press a button to switch the duty cycle until it turns off; then back up to max. 

I wanted some familiarity using SPICE to simulate a circuit I designed, as well as experience in analog circuit design, so I decided to make a circuit to drive a display case's LEDs using a microcontroller.

This project combines two things I enjoy a lot, embedded programming, transistors, and circuit design.

There are a few things I would improve/add to this project. I could see wireless comms being something I add, you can use serial communication to potentially turn on a system of display cases. I would also add hardware debouncing, and better control over turn on/off on the software side. 

There's a video of it functioning in the Pictures_Video folder. 



<img width="3019" height="1258" alt="20261208_013220041_iOS" src="https://github.com/user-attachments/assets/58056d77-73ce-45c2-92cb-5fb5b37278f3" />
<img width="4015" height="2405" alt="20261208_014239337_iOS" src="https://github.com/user-attachments/assets/16732379-d06e-49e9-9314-70eebe450270" />
