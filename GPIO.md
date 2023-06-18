Reference:  <br />
  https://www.youtube.com/watch?v=IjKDKGqCm_4

GPIOs cacn be configured as input and ouput using configuration register. In general by default all GPIOs configured as input. <br />

Input mode: <br />
  If left unconnected, act as floating hence high impedence mode. Power leakage from Vcc to GND and wastage of power. <br />

Output mode: <br />
  Push-pull: Both PMOS and NMOS transistors are present. <br />
    If input 0, output is 0. <br />
    If input 1, output is 1. <br />
  Open drain: Only NMOS transistor present. <br />
    If input is 0, output is 0. <br />
    If input is 1, output is Floating. (Not useful) <br />
  Open drain with pull up(Internal/External):- <br />
    I/P 0 -> O/P 0 <br />
    I/P 1 -> O/P 1 <br />
