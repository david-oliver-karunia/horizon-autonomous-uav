# Bill of Materials

This document lists the main components used in the Horizon autonomous mapping UAV platform.

The project is under active development. Component quantities, wiring, and selected parts may change as the platform is tested and improved.

## Propulsion System

| Quantity | Component | Specification | Purpose |
|---:|---|---|---|
| 4 | Gemfan 1045 propeller | 2-blade propeller | Generates thrust for the quadcopter |
| 4 | A2212 brushless motor | 1000 KV | Converts electrical power into rotational thrust |
| 4 | Generic brushless ESC | 30 A | Controls the speed of each brushless motor |

## Power Management

| Quantity | Component | Specification | Purpose |
|---:|---|---|---|
| 1 | Matek PDB-XT60 | Power distribution board with XT60 input | Distributes battery power to the ESCs and provides regulated outputs |
| 1 | Low-ESR electrolytic capacitor | 1000 uF, 35 V | Reduces voltage spikes and electrical noise from the propulsion system |
| 1 | Buck converter | Specification to be confirmed | Steps down battery voltage for lower-voltage electronics |
| 1 | LiPo battery | 3S1P, 4000 mAh | Main rechargeable power source for the UAV |

The Matek PDB-XT60 is designed to distribute power from a LiPo battery to multiple ESCs and provides regulated outputs for peripherals. [Matek PDB-XT60 documentation](http://www.mateksys.com/downloads/PDB-XT60_Manual_EN.pdf)

## Flight Control and Computing

| Quantity | Component | Specification | Purpose |
|---:|---|---|---|
| 1 | SpeedyBee F405 Mini flight controller | STM32F405-based flight controller | Runs the flight-control firmware and manages sensors, motors, and peripherals |
| 1 | Raspberry Pi 3 Model B+ | Single-board computer | Provides onboard computing for mission logic, image processing, data handling, and future autonomy features |

The SpeedyBee F405 Mini uses an STM32F405 microcontroller and provides multiple UART interfaces for peripherals such as GPS, telemetry, and other sensors. [SpeedyBee F405 Mini documentation](https://www.speedybee.com/speedybee-f405-mini-bls-35a-20x20-stack/)

## Sensors and Payload

| Quantity | Component | Specification | Purpose |
|---:|---|---|---|
| 1 | EMAX ES08MA servo | Metal-gear micro servo | Controls camera angle or payload orientation |
| 1 | Raspberry Pi Camera Module | Camera module compatible with Raspberry Pi | Captures aerial imagery for mapping and environmental observation |
| 1 | BMP280 sensor | Barometric pressure and temperature sensor | Provides pressure and temperature data for altitude estimation and environmental monitoring |
| 1 | Cyclone M1025C GPS module | GPS module with built-in magnetometer | Provides positioning data and compass heading information |
| 1 | Active buzzer | Buzzer module | Provides audible alerts for system status, warnings, or mission events |
| 1 | MicroSD card | 32 GB | Stores flight logs, sensor data, images, and mission-related files |

## Telemetry System

| Quantity | Component | Specification | Purpose |
|---:|---|---|---|
| To be confirmed | Telemetry radio module | Specification to be confirmed | Provides wireless communication between the UAV and ground station |
| To be confirmed | Telemetry antenna | Specification to be confirmed | Improves radio communication range and reliability |
| To be confirmed | Ground-side telemetry module | Specification to be confirmed | Receives telemetry data on the ground station |

The telemetry components will be added after the exact radio modules and communication setup are confirmed.

## Handheld Controller

The handheld controller components will be documented separately after the controller design and component selection are finalised.

## Notes

- The propulsion system uses four brushless motors, four electronic speed controllers, and four propellers.
- The 3S1P 4000 mAh LiPo battery supplies the main propulsion and power-distribution system.
- The buck converter must be selected according to the voltage and current requirements of the Raspberry Pi, camera, servo, and other peripherals.
- The 1000 uF, 35 V capacitor should be a low-ESR electrolytic capacitor suitable for UAV power systems.
- The Raspberry Pi Camera Module is intended for aerial imagery collection; its exact model and mounting method will be documented separately.
- The BMP280 provides barometric pressure and temperature readings, but it is not a replacement for a dedicated altitude sensor or GPS-based altitude estimation.
- The Cyclone M1025C GPS module includes a built-in magnetometer for compass heading.
- The MicroSD card is used for onboard data storage and must be formatted and tested before flight operations.

## Safety Notes

- Do not connect or disconnect the LiPo battery while the system is powered.
- Do not use a damaged, swollen, or punctured LiPo battery.
- Do not charge the LiPo battery unattended.
- Ensure correct motor rotation direction and propeller orientation before powering the motors.
- Remove propellers during bench testing, firmware configuration, and sensor testing.
- Keep hands, tools, and loose objects away from spinning propellers.
- Test the telemetry link and failsafe behaviour before any outdoor flight.
