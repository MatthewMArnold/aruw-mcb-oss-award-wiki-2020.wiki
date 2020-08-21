```mermaid
  graph TD
    MS(Motor Storage)
    PS(Property System)
    EL(Error Logger)

    MSP(Motor Storage Printer Tool)
    PSP(Property System Printer Tool)
    ELP(Error Logger Printer Tool)

    MS-->|single motor's raw data| MSP
    PS-->|single property's raw data| PSP
    EL-->|single SystemError| ELP

    MSPH(Motor Storage Print Handler)
    PSPH(Property System Printer Handler)
    ELPH(Error Logger Printer Handler)
    GPH(Generic Print Handler)

    MSP-->|formatted std::string| MSPH
    PSP-->|formatted std::string| PSPH
    ELP-->|formatted std::string| ELPH

    MSPH-->|extends| GPH
    PSPH-->|extends| GPH
    ELPH-->|extends| GPH

    GPHL(Generic Print Handler List)
    OLED(OLED display handler)
    Serial(Serial diaplay handler)

    GPH-->|stored as a list of generic print handlers| GPHL
    GPHL-->|used by| OLED
    GPHL-->|used by| Serial
```

I'm thinking the workflow using this design would be as follows:
OLED:
1. A request is made by the OLED display handler (this is a whole other task, keeping track of pages and button clicks, etc.). For example, a request "motor encoder id1 short" is created by the handler. This request string is passed to the list of print handlers. We would probably have the OLED have some identifier (like "short") so that when creating a message, it is in a shortened format that fits on the OLED.
2. The list of print handlers look at the first word and decides which print handler should handle the message. In the example given above, this would be "motor". The Motor Storage Print Handler will be associated with this word and so the rest of the string in the request will be passed down to that print handler.
3. The request is then processed by the individual print handler. The print handler parses the request and queries a printer tool, which just works to parse information into a readable format. In the example above, the motor storage print handler would parse "encoder id1 short", then query the motor printer tool to give it a string that the motor name and encoder information in a short format.
4. The string result is passed up and back to the OLED display handler.

Serial:
The architecture allows for the same workflow as with the OLED display.