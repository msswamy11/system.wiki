Reference:

# NAND SPI ROM:
* Memory accessing in Page wise

# NOR SPI ROM:
* NOR SPI ROM has similar accessing mechanism as RAM.
* Capability to execute code in place(XIP), without moving to RAM.
* Memory accessing in Byte wise

SPI ROM Read operation time calculation: <br />
__| <- 8 Clock cycles for command -> | <- 3 Bytes address (24 clock cycles) -> | <- n bytes of data read (n*8) -> |_ <br />
8+24+n*8 = 32+n8 = 8(4+n) <br />

> Example waveform for 1 byte command and 1 byte address
![image](https://github.com/msswamy11/system/assets/26703545/9448c05d-f14e-459b-b5ad-7df7e6850726)

For SPI with 50MHZ - 1 clock cycle time 1/50MHZ = 20ns. <br />
In 1 sec how many cycles it can complete = 1sec/20ns = 50000000 cycles. <br />
32+8n = 50000000. <br />
n = (50000000 - 32 ) / 8. <br />
n = 6249996. <br />
n = 6.25 M bytes per second.
