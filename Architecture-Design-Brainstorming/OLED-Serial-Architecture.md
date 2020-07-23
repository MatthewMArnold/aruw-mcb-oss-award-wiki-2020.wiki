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