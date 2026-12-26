# STM32 Ultrasonic Distance Measurement

An ultrasonic distance-measurement project using the **STM32F103C8T6 (Blue Pill)** and an **HC-SR04 ultrasonic sensor**. The project is configured in STM32CubeIDE and demonstrated in PICSimLab.

## Project overview

The HC-SR04 sends an ultrasonic burst when its TRIG input is activated. Its ECHO output remains high for a period related to the sound wave's round-trip travel time. The STM32 measures that pulse duration and calculates the distance. The measured value is sent to a serial terminal for viewing.

## Hardware / simulated components

- STM32F103C8T6 (Blue Pill)
- HC-SR04 ultrasonic distance sensor
- PICSimLab Blue Pill simulation
- PICSimLab Virtual Terminal

## Development tools

- STM32CubeIDE
- STM32CubeMX (project configuration through `ultrasonic.ioc`)
- Embedded C
- STM32 HAL drivers
- PICSimLab

## Pin configuration

The following connections are visible in the supplied PICSimLab and STM32CubeIDE screenshots.

### HC-SR04 to STM32F103C8T6

| HC-SR04 pin | STM32 connection | Purpose |
|---|---|---|
| VCC | +5 V (simulator supply) | Sensor power |
| TRIG | PA0 (`GPIO_Output`) | Trigger pulse from STM32 |
| ECHO | PA1 (`GPIO_Input`) | Echo pulse measured by STM32 |
| GND | GND | Common ground |

### USART1 serial terminal

The STM32CubeIDE pinout shows these USART1 assignments:

| STM32 pin | Function | Virtual Terminal connection |
|---|---|---|
| PA9 | USART1_TX | Terminal RX |
| PA10 | USART1_RX | Terminal TX |

The PICSimLab Virtual Terminal screenshot shows a baud rate of **115200**. Use matching serial settings when opening the terminal.

> For a physical circuit, check the HC-SR04 ECHO output voltage against the STM32 input pin's electrical limits. Use an appropriate level shifter or voltage divider if required. The +5 V connection above reflects the simulator setup shown in the screenshot.

## Working principle

1. The STM32 drives PA0 high to trigger the HC-SR04, then returns it low.
2. The HC-SR04 emits an ultrasonic burst and raises ECHO when the measurement starts.
3. The sensor lowers ECHO after the reflected sound is received.
4. The STM32 measures the ECHO pulse width on PA1.
5. The firmware calculates the distance and outputs the result through USART1.

## Distance calculation

Using the approximate speed of sound at room temperature:

```text
distance_cm = (echo_time_us * 0.0343) / 2
```

- `echo_time_us` is the measured ECHO pulse duration in microseconds.
- `0.0343 cm/µs` is the approximate speed of sound.
- Divide by 2 because the sound travels to the object and back.

## Simulation evidence

### PICSimLab simulation and serial output

The screenshot shows the HC-SR04 connected to PA0 (TRIG) and PA1 (ECHO), with distance readings displayed in the Virtual Terminal. The displayed sample output is `Distance = 74 cm` and the terminal is set to 115200 baud.

![PICSimLab simulation showing the HC-SR04 and Virtual Terminal output](images/picsimlab-simulation.webp)

### STM32CubeIDE pin configuration

The `.ioc` pinout screenshot shows PA0 configured as `GPIO_Output`, PA1 as `GPIO_Input`, PA9 as `USART1_TX`, and PA10 as `USART1_RX`.

![STM32CubeIDE STM32F103C8Tx pin configuration](images/stm32cubeide-pinout.webp)

## Project files

```text
ultrasonic/
├── Core/
│   ├── Inc/
│   ├── Src/
│   └── Startup/
├── Drivers/
│   ├── CMSIS/
│   └── STM32F1xx_HAL_Driver/
├── Debug/                  # Generated build output (also committed in this repository)
├── .settings/
├── .project
├── .cproject
├── .mxproject
├── STM32F103C8TX_FLASH.ld
├── ultrasonic.ioc           # STM32CubeMX configuration
├── untitled.pzw             # PICSimLab project file
├── README.md
└── images/
    ├── picsimlab-simulation.webp
    └── stm32cubeide-pinout.webp
```

## Open the project

1. Open STM32CubeIDE.
2. Import the existing project from the repository's `ultrasonic` folder.
3. Open `ultrasonic.ioc` to inspect the pin configuration.
4. Build the project in STM32CubeIDE.
5. Open the matching Blue Pill (`stm32f103c8t6`) setup in PICSimLab and load the firmware output supported by your simulator configuration.
6. Open the PICSimLab Virtual Terminal and set it to 115200 baud to view the serial distance output.

## Author

**SaiReshmi Katta**  
Electronics and Communication Engineering  
GitHub: [KattaSaiReshmi](https://github.com/KattaSaiReshmi)

## Repository

[STM32-Ultrasonic-Distance-Measurement](https://github.com/KattaSaiReshmi/STM32-Ultrasonic-Distance-Measurement)
