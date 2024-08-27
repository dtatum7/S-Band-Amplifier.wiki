# Input Band Pass Filter Design Goals

* Low loss in the passband to minimize impact to system noise figure
* Enough selectivity to minimize the impact of out-of-band interferers

# COTS Filter Technology Overview

![image](https://github.com/user-attachments/assets/f7ca026b-e948-4a23-ac32-856247e69975)

**Similar application COTS filter categories LTCC, coaxial, and lumped element designs**

* LTCC – compact size, 1-2 dB loss, 35-40 dB rejection, cheap, high availability

     ![image](https://github.com/user-attachments/assets/56c3978c-1ad4-4d23-af76-cfa333f36e1d)

* Coaxial – large size, <1 dB loss, 35-40 dB rejection, high cost, low availability

     ![image](https://github.com/user-attachments/assets/22c9d149-c371-4004-9dce-51377fc6ee86)

* Lumped element – medium size, <1.5 dB loss, 30-35 dB rejection, medium cost, no availability

     ![image](https://github.com/user-attachments/assets/7671b232-6295-490f-aba5-43b090bbe805)

# Discrete Input Preselect Filter Design

## Prototype Initial Values

Use the LC filter design tool so nicely created by the folks at Marki Microwave:

[https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/](https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/)

![image](https://github.com/user-attachments/assets/fb7305f7-538d-40db-b4ba-5884777fcbd9)

1. Create a 3rd order elliptic band pass filter
1. Pick “Conventional, series first” because it lays out nice, more on that later
1. Adjust the bandwidth, ripple and stopband attenuation to come up with realizable values

## Simulation in Qucs Studio

https://qucsstudio.de/

Use values from filter design tool as prototype in s-parameter simulation including:

![image](https://github.com/user-attachments/assets/304dae61-74ad-4d5e-a2ac-72e0f4597d5a)

* Substrate definition
* Practical microstrip sizes and lengths
* Capacitor loss
* Inductor model
* Grounding through vias

## Schematic Capture in KiCad

https://www.kicad.org/

Use values from simulation in KiCad schematic capture:

* Include value, manufacturer, and part number in symbol
* Use common footprint with appropriate 3D body for discrete R, L, and C

![image](https://github.com/user-attachments/assets/176af8b7-31b6-4dad-a26a-f7aeb49c66bc)

## PCB Layout in KiCad

**Transmission Line Calculator**

50Ω transmission line width can be calculated with TXLINE from AWR:

https://www5.cadence.com/awr-tx-line-calculator.html

**Microstrip Calculator**

Input the design dielectric constant and loss tangent for Rogers RO4350B. Good conductors such as gold, silver, or copper don't appreciably affect results.

Input impedance, frequency, electrical length, dielectric height (H), and plating thickness (T). Note both 0.5oz and 1oz plating thickness produce ~43mil width transmission line.

![image](https://github.com/user-attachments/assets/007c0ca4-1e06-403c-875f-26c43c9dbf82)

**Grounded Coplanar Waveguide Calculator**

Input the design dielectric constant, loss tangent, input impedance, frequency, electrical length, dielectric height (H), and plating thickness (T) used in the microstrip calculation, and vary the gap (G).

In this case, gaps <34mils begin to reduce the characteristic impedance of the transmission line with edge coupling to the top ground, so we'll use a 34mil gap to accommodate 0603 shunt components.

![image](https://github.com/user-attachments/assets/5b9df36b-6dfb-4193-b4be-2dc98ea79d3b)

**Transmission Line Characteristics**

* 43 mil microstrip
* 34 mil separation to ground

**Component Layout**

![image](https://github.com/user-attachments/assets/47d63f6f-88dd-4874-b2b9-8b34c0897c35)

* Lay out components in a cross pattern
* Place components neatly on a 10 mil grid
* Use dense stitching vias along transmission line (15 mil via, 40 mil spacing used in this design)
* Place via at shunt component ground pads

![image](https://github.com/user-attachments/assets/353e946d-f913-4eea-ae00-600f316e2d74)