The control loop is very simple thanks to the command/subsystem framework. modm is designed around
polling and as such does not provide interrupt callbacks. UART and CAN buffers are filled in
interrupt handlers by modm HALs and then polled by drivers in the main loop at a high frequency. A
high level diagram is as follows:

For more detailed control loops for individual subsystems, see [Controllers](TODO).

```mermaid
graph TD;
    InitializeIO[Initialize IO];
    InitializeSubCommand[Initialize Subsystems/Commands]
    WhileTrue{while true}
    UpdateIO[Update IO that must be done at > 500 Hz<br>This includes updating the following drivers:<br>- canRxHandler<br>- xavierSerial<br>- refSerial<br>- remote]
    Every2MS{2 MS passed}
    Delay[10 microsecond delay]
    UpdateMPU[Read and update Mpu6500 calculations]
    UpdateErrorController[Update LED error controller]
    UpdateCommandSchedueler[Run command scheduler]
    SendCANData[Send CAN data]

    InitializeIO-->InitializeSubCommand
    InitializeSubCommand-->WhileTrue
    WhileTrue-->UpdateIO
    UpdateIO-->Every2MS
    SendCANData-->Delay
        Every2MS-->|yes|UpdateMPU
        UpdateMPU-->UpdateErrorController
        UpdateErrorController-->UpdateCommandSchedueler
        UpdateCommandSchedueler-->SendCANData
    Every2MS-->|no|Delay
    Delay-->WhileTrue
```
