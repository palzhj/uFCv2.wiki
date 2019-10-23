# uFC - MicroTCA fast control board

To provide the generic clock, trigger and control function and fulﬁll the data transmission performance requirement in high  energy physics (HEP) experiments, a MicroTCA Fast Control board (uFC) was developed based on the Advanced Mezzanine  Card (AMC) speciﬁcation. Built around the Xilinx Kintex-7 FPGA, the uFC provides users with a platform with data memory, reference clock, trigger and SFP+ (Small Form-factor Pluggable) connections that are required in general experiments. In  addition, it has access to two on-board FPGA Mezzanine Card (FMC) sockets with a large array of conﬁgurable I/O and
high-speed links up to 10 Gbps. T

<img src="https://github.com/palzhj/uFC/blob/master/readme/uFCv2.jpg" width="400px">

## Specification：
* Core: Xilinx Kintex FPGA XC7K325T-2FFG900I
* Memory
  * Up to 8G-Byte DDR3L SODIMM with 64-bit wide data bus, capable of data transfer rate up to 64 Gbps at 500 MHz
  * 2K-bit I2C Serial EEPROM with EUI-48™ Identity, providing a unique node Ethernet MAC address for mass-production process
  * 32M-Byte Quad SPI Flash for storing the FPGA ﬁrmware bitstreams
* Configuration
  * JTAG header provided for use with Xilinx download cables such as the Platform Cable USB II or Digilent usb cable
  * JTAG from AMC backboard 
<img src="https://github.com/palzhj/uFC/blob/master/readme/jtag.jpg" width="400px">

* Communication & Networking
  * SFP/SFP+ cage x2
  * UART To USB Bridge
  * Expansion Connectors
    * FMC-HPC (Partial Population) connector x2(4 GTX Transceiver, 116 single-ended or 58 differential (34 LA & 24 HA) user defined signals), Vadj can support 1.8V, 2.5V, or 3.3V
  * Control & I/O
    * 8x DIP Switches
    * FAN Header (2 I/O)
    * LEMO input/output x2
* Clocking
  * Fixed Oscillator with differential 200MHz output
    * Used as the “system” clock for the FPGA
  * Programmable Oscillator with 156.250 MHz as the default output
    * Default frequency targeted for Ethernet applications but oscillator is programmable for many end uses
  * AMC clock input/output
  * LEMO clock input
  * White Rabbit clocking which provides sub-nanosecond synchronization
  * Jitter attenuated clock
    * Based on cross-point switches and programmable clock multipliers, the clock distribution circuit offers a large selection of input clock sources (e.g. the LEMO connectors in the front/rear panel, the AMC clocks, the FMC clocks, or onboard oscillators). This makes the uFC give users the possibility of implementing various high speed serial data protocols for custom applications.
<img src="https://github.com/palzhj/uFC/blob/master/readme/clocking.jpg">

* Power
  * In bench-top prototyping, a 12V adapter is used as input power, and a switch helps to bypass the AMC initialization in
MMC and 3.3V Management Power.
  * Voltage and Current measurement and management capability
<img src="https://github.com/palzhj/uFC/blob/master/readme/power.jpg">

