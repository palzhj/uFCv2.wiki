# uFC - MicroTCA fast control board

The uFC is a double-width Advanced Mezzanine Card (AMC) conceived to serve a small and simple system residing either inside a MicroTCA crate or on a bench with a link to a PC and it is based on a high-performance Kintex FPGA. The uFC can interface with two SFP+ transceiver modules, each operating at bi-directional data rates of up to 10Gbps. The uFC I/O capability can be further enhanced with two FPGA Mezzanine Cards (FMCs).The two high-pin-count FMC sockets each provide up to 58 user-specific differential I/O pairs directly connected to the FPGA as well as two differential clock inputs and two differential clock outputs. Concerning the AMC high speed serial connectivity, the uFC provides two Gigabit Ethernet (GbE) and one 2nd generation four-lane PCI Express (PCIe x4 GEN2) interfaces. The uFC offers a large selection of input clock sources (AMC clocks, FMC clocks, front panel clock connector or on-board oscillators).

<img src="https://github.com/palzhj/uFC/blob/master/readme/uFCv2.jpg" width="400px" align="middle">

## Specification：

* FPGA: Kintex XC7K325T-2FFG900I
* Configuration
  * JTAG header provided for use with Xilinx download cables such as the Platform Cable USB II or Digilent usb cable
  * 32M-Byte Quad SPI Flash
  * AMC backboard JTAG
* Memory
  * 8G-Byte DDR3L SODIMM 500MHz / 64Gbps
  * 2K-bit I2C Serial EEPROM with EUI-48™ Identity
* Communication & Networking
  * SFP/SFP+ cage x2
  * UART To USB Bridge
* Expansion Connectors
  * FMC-HPC (Partial Population) connector x2(4 GTX Transceiver, 116 single-ended or 58 differential (34 LA & 24 HA) user defined signals)
  * Vadj can support 1.8V, 2.5V, or 3.3V
* Clocking
  * Fixed Oscillator with differential 200MHz output
    * Used as the “system” clock for the FPGA
  * Programmable Oscillator with 156.250 MHz as the default output
    * Default frequency targeted for Ethernet applications but oscillator is programmable for many end uses
  * AMC clock input
  * LEMO clock input
  * WR clocking
  * Jitter attenuated clock
    * Used to support CPRI/OBSAI applications that perform clock recovery from a user-supplied SFP/SFP+ module
* Control & I/O
  * 8X DIP Switches
  * FAN Header (2 I/O)
  * LEMO input/output x3
* Power
  * 12V wall adapter
  * Voltage and Current measurement and management capability
