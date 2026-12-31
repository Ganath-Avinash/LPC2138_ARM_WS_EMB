# Embedded Systems lab: LPC2138 (ARM7)

**Programming a microcontroller directly, register by register, in Embedded C.** Built in Keil µVision. Some exercises include a Proteus simulation.

| Exercise | Folder | What it does |
|---|---|---|
| 4 | `24118_4` | Writes text on an LCD |
| 5 | `24118_5` | Makes a ramp voltage with the DAC |
| 6 | `24118_6` | Reads a voltage with the ADC and shows it on the LCD |
| 7 | `24118_7` | Creates a PWM signal with a 50% duty cycle |
| 8 | `24118_8` | Shows the time and date on the LCD |
| 9 | `24118_9` | Makes exact delays with Timer 0 |
| 10 | `24118_10` | Switches an LED with an external interrupt |
| 11 | `24118_11` | Sends and receives characters over UART |

All folders are inside `EMB_From4_to11/`. The PDF worksheets for exercises 1 to 11 are in `ALL_LAB_WS_EMB.zip`.

## Run one

1. Open the `.uvproj` file in Keil µVision, or start with `main.c` in each folder.
2. Build it. A ready-made `.hex` file is in `Objects/`.
3. Load the `.hex` file into the LPC2138 in Proteus, or into a real board.

Coursework by [Ganath Avinash](https://github.com/Ganath-Avinash), B.Tech Computer Science, Amrita Vishwa Vidyapeetham, Chennai.
