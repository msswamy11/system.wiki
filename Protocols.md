Challenges:
How bytes transferred from SPI flash storage to Micro controller
For example:
Data stored in SPI Flash is Little endian
Data stored in SPI flash is Big endian.


SPI: 
Ref: https://www.circuitbasics.com/basics-of-the-spi-communication-protocol/

1. Master outputs the clock to slave
Master[SCLK]  ---->  Slave[SCLK]

2. Master pull down the CS/SS pin to activate or to select Slave.
Master[CS/SS]  ------->  Slave[CS/SS]

3. Master send data one bit at a time.
Master[MOSI]  ---->    Slave[MOSI]   //MSB bit sent first.

4. If master requires response
Master[MISO] <----------- Slave [MISO]


