Watch dog timer(WDT) used to monitor micro controllers

Time out mode:
For example, every 5minutes of time WDT expects a trigger from MCU, if not received request for MCU reset.
Received multiple times, WDT don't care about it.

Window mode:
In this mode, WDT will expect every window of time and if multiple triggers received during single window then WDT treat it as error and request for reset.