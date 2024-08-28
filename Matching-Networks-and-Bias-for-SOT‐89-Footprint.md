# Matching Network Design Goals

* Optimize matching network bandwidth and loss
* Improve manufacturability
* Validate performance on required Rogers RO4350B substrate

# Vendor Evaluation PCB Performance

The Qorvo TQP7M9103 is a 1W high linearity amplifier in SOT-89 package used as an example.

There are many other amplifiers available in the SOT-89 package.

![image](https://github.com/user-attachments/assets/42f2aa37-2093-4f20-88eb-c493e855f7db)

Inspection of the datasheet reveals questionable evaluation board design:

* C1 presents a 1.0pF capacitor = 69Ω series reactance between a 50Ω source and <50Ω amplifier input
* In contrast, C2 is well sized at 22pF presenting a mostly negligible 3Ω series resistance between the 50Ω amplifier output and load

# Matching Network Design

## Simulation in Qucs Studio

[https://qucsstudio.de/](https://qucsstudio.de/)

Instead of copying questionable work, download the s-parameter file from the manufacturer

* Comments in the file claim that the data is de-embedded to the device leads

![image](https://github.com/user-attachments/assets/1aeff6a9-a1da-462a-8ed0-d272f3387246)

* Inspection of the simulation data reveal an input impedance of about 20Ω and an output impedance of about 8Ω

![image](https://github.com/user-attachments/assets/df0c2679-c39f-40b7-aa8e-20dbdf6550fd)

## Discrete Matching Network Simulation

Series inductors and shunt capacitors lend themselves well to matching networks

* The quality factor of real inductors is lower than real capacitors, and a low series resistance is less detrimental to overall system performance
* Additional transmission line can be cooked into effective series inductance
* Shunt capacitors can be moved along the transmission line to effectively shorten or lengthen the series inductors
* Design a nice curl around the center of the Smith chart

![image](https://github.com/user-attachments/assets/edc671a2-3852-4600-b12c-60a9bd111f71)

## Microstrip Connected Discrete Matching Network Simulation

Fill in the simulation with practical microstrip models and retune as necessary

* Replace low, difficult to realize inductances with transmission lines
* Size the drain inductor to handle the required current and present at least tenfold the reactance of the drain impedance
* Size DC blocking and RF bypass capacitors to present a reactance of less than one tenth of the system impedance, i.e. <5Ω reactance in a 50Ω system
* Some experimentation will be required to optimize results

![image](https://github.com/user-attachments/assets/c8a519b1-8265-4e66-92cd-8fab8ae14279)

## Schematic Capture in KiCad

* Use values from simulation in KiCad schematic capture
* Include value, manufacturer, and part number in symbol
* Use common footprint with appropriate 3D body for discrete R, L, and C

![image](https://github.com/user-attachments/assets/292aa3f5-2594-4e57-b6d8-1c16d9656905)

**Design Comments:**

C6 bulk storage capacitor

C5 pads for a extra bulk storage capacitor

C7 low frequency bypass capacitor

C8, C9, C10 20pF are included in Johanson S0603DS kit

* Presents 3.5Ω series reactance in 50Ω system

L5 12nH drain inductor estimated using simulation tuner

* Presents 173Ω reactance to 8Ω drain impedance

* Coilcraft 0603DC-12N is good for >1A at 125⁰C

R2 added to design to dissipate RF power that leaks through the inductor L5 and bypasses through C8

Do not fit R3, R4 other than to see impact to performance

## PCB Layout in KiCad

**Transmission Line Characteristics**

* 43 mil microstrip
* 34 mil separation to ground

**Component Layout**

![image](https://github.com/user-attachments/assets/bd8512b4-ea06-4d91-a44f-8d2e2ff371d0)

* Keep soldermask off of RF transmission lines
* Place components neatly on a 10 mil grid
* Use dense stitching vias along transmission line(15 mil via, 40 mil spacing used in this design)
* Place via at shunt component ground pads
* Add scale referenced to U1 leads for matching network capacitor placement

![image](https://github.com/user-attachments/assets/f3a85676-6232-4ed2-b55c-89fb8413702e)
