Reference:  <br />
  https://www.youtube.com/watch?v=IjKDKGqCm_4

GPIOs cacn be configured as input and ouput using configuration register. In general by default all GPIOs configured as input. <br />

### Input mode:
  If left unconnected, act as floating hence high impedence mode. Power leakage from Vcc to GND and wastage of power. <br />

### Output mode:
  1. Push-pull: Both PMOS and NMOS transistors are present.
![image](https://github.com/msswamy11/system/assets/26703545/498dcfbd-c426-4a7f-b699-7b2983a96856)
   * If input 0, output is 0. 
   * If input 1, output is 1. 
  1. Open drain: Only NMOS transistor present. 
![image](https://github.com/msswamy11/system/assets/26703545/6ca32250-c514-4579-a104-eb40ea9c2696)
   * If input is 0, output is 0. 
   * If input is 1, output is Floating. (Not useful)
  1. Open drain with pull up(Internal/External).
![image](https://github.com/msswamy11/system/assets/26703545/562e6e03-f6c7-4ded-a8e2-38f8094f8d20)
   * I/P 0 -> O/P 0 
   * I/P 1 -> O/P 1 
