You want take part of the contest but have no idea? Here some ideas too choose from:

# FX5/10/20 thing
Anything with an FPGA and Infineon USB 3.x controller and FPGA that is not video related. It may use video drivers but must implement some none video function. Like logic analyzer.

# TLG The Last Gadget 
Framework for the last gadget you ever need. FPGA based thing that has some communication interface and user I/O. This project requires both software and hardware work. The hardware must be better than Glasgow V2. Problems: windows drivers.

# CrossLinkU-NX gadget.
A cool thing with Lattice CrossLinkU-NX. Starting from 2026 the CrossLinkU-NX is supported by the free tools. This could be poor man's TLG. Problems: windows drivers!

# Engine-V2
Bytecode interpreter based RISC-V system.

Developed from ground up new bytecode: 18 Bit wide code at least 4k words addressable. Implement in bytecode RV32IMA+SV32 MMU.

# DSD modulator
Implement PCM to DSD (Direct Stream Digital) conversion with 5th order modulator. I did try out DSD at 11Mhz bitrate using ft2232h fifo based DSD direct output. I used some host software tool to convert wave files to bitstream. The FPGA code was fifo receiver and serializer. As output I connected in-ear headphones to FPGA pins directly. The result was amazing quality. No noise or distortion, high dynamic range.

# Open source MPSSE
Somewhat similar to FTDI MPSSE bytecode to manipulate bits. Should work over different media, UART or Ethernet.

# ULi based thing
A thing that uses ULi as physical transmit channel.