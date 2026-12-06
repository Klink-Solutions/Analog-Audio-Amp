# Analog-Audio-Amp
### A low cost Audio Amplifier with input amplifier, bandpass filter & analog display
 A through-hole analog headphone amplifier built on a test board (no PCB). It has adjustable high-pass and low-pass filters, a volume knob, a stereo/mono switch, and a fully analog 10-segment LED level meter for each channel. Designed and simulated in Fusion (schematic and electronics), with SPICE models for simulation.
 
<img width="915" height="568" alt="AMP Render 1" src="https://github.com/user-attachments/assets/0053a674-355c-4dc8-893a-60895fbf5ecb" />
<img width="1015" height="707" alt="Screenshot 2026-10-25 at 20 18 22" src="https://github.com/user-attachments/assets/423b42e8-c21d-49e1-88b1-06b55c958235" />


## What is this?

A through-hole analog headphone amplifier with  adjustable high-pass and low-pass filters, a volume knob, a stereo/mono switch, and a fully analog 10-segment LED level meter for each channel. Designed in KiCad and simualted with its built in NgSpice tools.

## The goals:

* Take a stereo line-level signal in, filter it, amplify it, and drive headphones.
* Adjustable Treble and Bass gain, each set with a knob.
* Stereo or Mono mode set with a switch.
* Physical 10-segment LED bar per channel, driven fully analog.
* Through-hole parts only.
* Total cost under $30. 

## Repository content
| Path | Contents |
|------|----------|
|[CAD/](CAD/)| Fusion and step file of amplifier enclosure|
|[Schematics/](Schematics/)| KiCad project (schematics and simulation file)|
|[BOM.md](BOM.md)|	Bill of materials|
|[JOURNAL.md](JOURNAL.md)|	Devlog, synced from Half Life|
|[LICENSE](LICENSE)|	MIT licence|
|[README.md](README.md)| You are here|


## Bill of materials for purchace
| Item | Qty | Supplier | Cost/item | Total Cost | link |
| --- | --- | --- | --- | --- | --- |
| LM3915N(XBLW) | 2 | LCSC | $0.52 | $1.04 | https://www.lcsc.com/product-detail/C55109574.html |
| NE5532P | 10 | LCSC | $0.35 | $3.50 | https://www.lcsc.com/product-detail/C5326.html |
| Rectangular leds | 60 | LCSC |$0.03 | $1.80 | https://www.lcsc.com/product-detail/C5440571.html?s_z=n_q_t_led |
| Hong Cheng HC-DC-005-1.6-03A | 5 | LCSC | $0.11 | $0.55 | https://www.lcsc.com/product-detail/C55122129.html |
| SHOU HAN PJ-313 5JCJ | 5 | LCSC |$0.11 | $0.55 | https://www.lcsc.com/product-detail/C668607.html |
| RK16312101A2 | 2 | LCSC | $2.96 | $5.92 | https://www.lcsc.com/product-detail/C470593.html |
| Resistors |  | LCSC | | $2.5 | |
| Capacitors|  | LCSC | | $2.5 | |
| Estimated total shipping | 1 |  | $ 11.87 |

## Full BOM 
| Reference Designator | Quantity | Value | Description |
| :--- | :---: | :--- | :--- |
| R1, R2 | 2 | 10k | 1/4W 1% Metal Film Resistor |
| R3 | 1 | 10R | 1/4W 1% Metal Film Resistor |
| R4 | 1 | 2.2k | 1/4W 1% Metal Film Resistor |
| R5, R6 | 2 | 100k | 1/4W 1% Metal Film Resistor |
| R7, R8 | 2 | 680R | 1/4W 1% Metal Film Resistor |
| R9, R10 | 2 | 470R | 1/4W 1% Metal Film Resistor |
| R11, R12 | 2 | 10k | 1/4W 1% Metal Film Resistor |
| R13, R14 | 2 | 10k | 1/4W 1% Metal Film Resistor |
| R15, R16 | 2 | 10k | 1/4W 1% Metal Film Resistor |
| R17, R18, R19, R20 | 4 | 1.2k | 1/4W 1% Metal Film Resistor |
| R21, R22, R23, R24 | 4 | 4.7R | 1/2W 1% Metal Film Resistor |
| R25, R26 | 2 | 100k | 1/4W 1% Metal Film Resistor |
| R27, R28 | 2 | 470k | 1/4W 1% Metal Film Resistor |
| R29, R30 | 2 | 2.4k | 1/4W 1% Metal Film Resistor |
| R31, R32 | 2 | 3.0k | 1/4W 1% Metal Film Resistor |
| R33, R34 | 2 | 82R | 1W 5% Metal Oxide Resistor |
| R35, R36 | 2 | 100R | 1/4W 1% Metal Film Resistor |
| C1, C13, C14 | 3 | 470uF 25V | Radial Electrolytic Capacitor |
| C3, C4 | 2 | 100uF 25V | Radial Electrolytic Capacitor |
| C5, C6, C11, C12, C17, C18 | 6 | 10uF 25V | Radial Electrolytic Capacitor |
| C15, C16 | 2 | 1uF 50V | Polyester / Mylar Film Capacitor |
| C7, C8 | 2 | 470nF 50V | Polyester / Mylar Film Capacitor |
| C2, C19, C20, C21, C22, C23, C24, C25, C26 | 9 | 100nF 50V | MLCC Ceramic X7R Capacitor |
| C9, C10 | 2 | 15nF 50V | Polyester / Mylar Film Capacitor |
| RV1 | 1 | 10k_LIN | Dual-Gang Linear Potentiometer |
| RV2 | 1 | 10k_LIN | Dual-Gang Linear Potentiometer |
| RV3 | 1 | 50k_LOG | Dual-Gang Logarithmic Potentiometer |
| SW1 | 1 | SW_DPDT | DPDT Toggle Switch (On-On) |
| SW2 | 1 | SW_SPST | SPST Toggle Switch (On-Off) |
| U1, U2, U3, U4, U6 | 5 | NE5532P | Dual Low-Noise Audio Op-Amp |
| U5 | 1 | LM358P | Dual Single-Supply Op-Amp |
| U7, U8 | 2 | LM3915N | Logarithmic 10-LED Display Driver |
| Q1, Q2 | 2 | BC337 | NPN Epitaxial Silicon Transistor |
| Q3, Q4 | 2 | BC327 | PNP Epitaxial Silicon Transistor |
| D1 | 1 | 1N5819 | 40V 1A Schottky Barrier Diode |
| D3, D4, D5, D6, D7, D8 | 6 | 1N4148 | Fast Switching Signal Diode |
| D2 | 1 | LED_3MM_GREEN | 3mm Round Diffused Green LED |
| D9–D28 | 20 | LED_RECT_2x5 | 2x5x7mm Rectangular Diffused LED |
| J1 | 1 | HC-DC-005-1.6-03A | 5.5x2.1mm Switched DC Barrel Jack |
| J2, J3 | 2 | PJ-313_TRS | 3.5mm Stereo TRS Phone Jack |

## Help

Contact author 

## Author

Lucas Klemmer  
klinksolutions22@gmail.com

## License
MIT LIcense

If anyone ends up reproducing this project  or making it even better I would be happy to see your improvements and add them to the official release.
