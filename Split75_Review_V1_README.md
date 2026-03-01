----------

# Split 75 V1 Schematic Breakdown

First off, thank you for reviewing this schematic. This is my first time going through the full PCB production process, so all feedback is greatly appreciated.

I've put this file together to help streamline the review process.

## Notice

This is a split keyboard design. The schematic provided is for **one half** of the full keyboard. Each half will have its own MCU, battery, and wireless connection. The **right side** is presented here because it has the most keys, and will therefore require the most circuitry and consideration for power draw.



## Components

Datasheets for major ICs are included in the `Major Components Datasheets` folder. The naming convention for each file is:

```
</CIRCUIT_GROUP/>_</PART_NUMBER/>_</MANUFACTURER/>

```

My current BOM is provided as a component export from Digikey.com.

### Packages

-   All passive components (non-ICs) are 0603 packages unless stated otherwise.
    
-   The 1N4148 diodes used in the `SWITCH_MATRIX` group are SOD-123 packages.
    

## Circuit Groups

Below is additional information about the circuit groups found in the schematic.

### RGB_STATUS_LED

-   Based on the [NEOPIXEL Uber Guide](https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections).
    
-   Added a MOSFET to allow the LED to be completely powered off from firmware. The LEDs onboard controller uses ~1 mA even when the emitter is off, so this helps save battery.
    
-   Added a diode on `DIN` to protect against parasitic power through the data line when `LED_GND` is disconnected.
    
-   Considering the SK6803 Mini-E as a lower-power alternative to the current LED.
    
-   The gate resistor is 374 Ω, chosen to stay under the 10 mA GPIO current limit of the nRF52840 MCU (see page 370 of the datasheet).  
    Calculation: `I = 3.3 V / 374 Ω ≈ 8.9 mA`.
    

**Question**: I'd like the MOSFET to switch as quickly as possible without damaging the MCU. How low of a resistance can I safely use for the gate resistor?

----------

### MCU_BREAKOUT

-   Referred to as the “menorah” group.
    
-   The NiceNano is being attached to an interposer board I've designed seperately.

-   The interposer allows the MCU to "straddle" a standard 1U switch, and makes it easier to switch MCUs in the future.
   
-   Unused pins have test points added.
    

----------

### SWITCH_MATRIX

-   A standard switch matrix: each switch includes a hot-swap socket and diode.
    
-   Switch naming convention:
    
    ```
    </KEYBOARD_SIDE/>_</COLUMN_N/>_</ROW_N/>_</KEY_LETTER/>
    
    ```
-   GPIO Pin naming convention:
    
    ```
    </KEYBOARD_SIDE/>_</COLUMN_N/>_</ROW_N/>
    
    ```
    

----------

### ROTARY_ENCODER_DEBOUNCE

-   The three encoder pins are connected via a JST connector to the `ENCODER_DAUGHTER_BOARD` group.
    
-   A simple RC filter is included, based on [this schematic](https://media.discordapp.net/attachments/718847575234445453/1040401570942165002/Screenshot_2022-11-10_at_10.58.29_pm.png?ex=6876de78&is=68758cf8&hm=38aeb03d9d8c48406723cf7d83e4a8058cb92555dd6723791ae9a1d064bfb21e&=&format=webp&quality=lossless&width=928&height=515) shared in a keyboard design Discord channel.
    

----------

### BACKLIGHT_LED_PWM_CONTROL

-   Uses the same MOSFET and resistor values as the `RGB_STATUS_LED` group.
    
-   The MOSFET is driven by a PWM signal — faster switching is preferable.
    

----------

### BACKLIGHT_LED_MATRIX

-   The MCU can provide ~500 mA from the 3.3 V rail.
    
-   LEDs are undervolted and run at 10 mA (~50% brightness).
    
-   There are 41 LEDs, each with a 36 Ω resistor, resulting in a total current draw of ~410 mA.
    
-   Each LED has its own resistor, allowing individual tuning or removal.
    
-   PWM control is handled by the `BACKLIGHT_LED_PWM_CONTROL` group.
    

----------

### ESD_PROTECTION

-   Every GPIO pin is protected by an SRV05 TVS diode.
    
    



