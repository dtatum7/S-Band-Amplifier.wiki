# Output Low-Pass Filter Design Goals

* Low loss in the pass band
* High 2nd harmonic rejection

# COTS Filter Technology Overview

![image](https://github.com/user-attachments/assets/dda984d1-cc65-4e5f-ab1b-508c8149e4e4)

**Similar application COTS filter categories LTCC and MMIC designs**

* LTCC – compact size, <1 dB loss, >50 dB rejection, +36.5 dBm power, cheap, high availability

![image](https://github.com/user-attachments/assets/dec0e513-4dd5-47db-9e18-e1cd94864cbe)

* MMIC – small size, <2 dB loss, ~25 dB rejection, +37 dBm power, medium cost, high availability

![image](https://github.com/user-attachments/assets/dc81b12b-155c-4838-9893-fff9d5be061b)

# Discrete Output Low-Pass Filter Design

## Prototype Initial Values

Use the LC filter design tool so nicely created by the folks at Marki Microwave:

[https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/](https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/)

![image](https://github.com/user-attachments/assets/6183eb2d-175d-4acf-84d0-11a4b2f7a225)

1. Create a 3rd order elliptic low pass filter
1. Pick “Series First” because it lays out nice
1. Adjust the bandwidth, ripple and stopband attenuation to come up with realizable values

## Simulation in Qucs Studio

[https://qucsstudio.de/](https://qucsstudio.de/)

Use values from filter design tool as prototype in s-parameter simulation including:

![image](https://github.com/user-attachments/assets/e04c3bd5-549c-4537-a006-c02dc522674a)

* Substrate definition
* Practical microstrip sizes and lengths
* Capacitor loss
* Inductor model
* Grounding through vias

## Schematic Capture in KiCad

[https://www.kicad.org/](https://www.kicad.org/)

Use values from simulation in KiCad schematic capture:

* Include value, manufacturer, and part number in symbol
* Use common footprint with appropriate 3D body for discrete R, L, and C

![image](https://github.com/user-attachments/assets/c586f209-fd6d-4758-9125-e940f099b9b9)

## PCB Layout in KiCad

**Transmission Line Characteristics**

* 43 mil microstrip
* 34 mil separation to ground

**Component Layout**

![image](https://github.com/user-attachments/assets/cb8a94d8-01b8-4ad1-aa00-9809e8891347)

* Place components neatly on a 10 mil grid
* Use dense stitching vias along transmission line (15 mil via, 40 mil spacing used in this design)
* Place via at shunt component ground pads
* Add scale to shunt transmission line for capacitor C15 placement

![image](https://github.com/user-attachments/assets/c7dc00c2-1b8d-414c-9c15-b92968a75396)

