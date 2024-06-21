# DIY Mobile Robot Controller
A white paper for a _Do-It-Yourself_ (DIY) **Mobile Robot Controller (MRC)**, and a _Community_-developed and supported **MRC Framework**.

The "**MRC**" is a component of the “**Robot Control System (RCS)**” described in Section 1.1 on page 4 of _FIRST_’s [Request for Proposal – 2027 and Beyond _FIRST_<sup>®</sup> Robot Controller](../tree/main/Assets/Docs/frc-ftc-RFP-2027-robot-controller.pdf):

> **1.1 Complete Control System Capabilities** <br>
> _FIRST_ requires a **Robot Control System (RCS)** that consists of the following devices/capabilities: <br>
>  - **Mobile Robot Controller (MRC)** – Main robot controller capable of controlling motor controllers and other actuators and receiving sensor data inputs (I2C, SPI, CAN, Serial, USB, and analog/digital inputs) …
>  - [...]

The "**Community**" is a vast network of highly capable mentors and students both inside and outside _FIRST_.  Thousands of willing and capable mentors and students just within _FIRST_.

The _Community_ is a free and virtually unlimited resource pool of prerequisite expertise in every aspect of MRC design and quality assurance.
# Executive Summary
Over the past decade we've experienced the commoditization and wide scale adoption of inexpensive yet powerful general purpose MCUs, SoCs, Crossovers, and SBCs (“**Platforms**”).

The capabilities and price points of these general purpose _Platforms_, together with the ever-expanding open source software offerings, have quickly obsoleted function specific device sectors.  Commoditization and wide scale adoption of the _Platforms_ means that designers and manufacturers will continue to improve their _Platforms_ while maintaining compelling price points.

The availability of rich and mature cross-_Platform_ RTOS ecosystems make it feasible for teams to design and build custom MRCs for their robots (“**DIY-MRC**”).

Cost savings, customizability, scalability, agility, and future-proofing are just the surface benefits of the DIY-MRC.  A team designed and built MRC:
- broadens opportunities for team and student engagement, creativity, and innovation,
- broadens the suite of essential skills that students can acquire through _FIRST_ programs, and
- showcases the capabilities of the students of _FIRST_ programs. 

In short, the DIY-MRC brings substantial value to _FIRST_ stakeholders.  Not to mention that a DIY-MRC is fundamental to DIY-Robot programs such as [_FIRST_<sup>®</sup> Tech Challenge](https://firstinspires.org/robotics/ftc) and [_FIRST_<sup>®</sup> Robotics Competition](https://firstinspires.org/robotics/frc).

## Platforms
A “**Platform**” is a Development Board (“**Dev Board**”) or a Single Board Computer (“**SBC**”);
* _Dev Boards_ such as:
  - RP2040 “MCU” based boards,
  - ESP32 and STM32 “SoC” based boards,
  - NXP iMX RT “Crossover” based boards,
* and _SBCs_ such as: 
  - RPi, 
  - RPi Zero,
  - 96Boards compliant SBCs.

A wide variety of COTS _Platforms_ are available. For the purpose of the DIY-MRC, a _Platform_:
* has a 32-bit processor or greater; dual-core or greater
* has one or more networking ports such as USB, RS485, I2C, SPI, CAN Bus 
* has zero or more I/O ports such as PWM, GPIO, UART, I2S, ADC, DAC, MIPI
* is supported by a RTOS

### Firmware Development
Over the past few decades, a wide variety of cross-_Platform_ RTOS ecosystems have been developed. Among the popular ecosystems are: 
- [FreeRTOS](https://freertos.org) from Amazon Web Services
- [ThreadX](https://threadx.io) from Eclipse Foundation
- [Zephyr](https://zephyrproject.org) from Linux Foundation

The open source RTOS ecosystems are supported by cross-platform development tools, debuggers, and IDEs such as [VS Code](https://code.visualstudio.org), [PlatformIO](https://platformio.org), and [CLion](https://jetbrains.com/clion), together with a growing number of open source libraries.

These ecosystems and development tools have brought firmware development to the mainstream.

> [!NOTE]
> The referenced tools and open source works have permissive and/or complimentary licensing.

## Framework
The MRC Framework/SDK ("**Framework**") is built on a cross-_Platform_ RTOS. 

Vertical scalibility of the MRC is inherent to the cross-_Platform_ _Framework_.  In many cases, however, horizontal scaling of the MRC is the only feasible solution or otherwise the proper solution.

The _Framework_ ensures that an OpMode (i.e. team code):
* can be coded to run distributively over a network of _Platforms_ as simply and as seamlessly as running on a single _Platform_.
* can be coded in any language runtime available on the RTOS: 
  * available runtimes include Python, JavaScript, and Java ME
  * likely any open source runtime can be ported to the RTOS

The _Community_ designs, develops, and maintains the open source _Framework_.

[**[Continued]**](architecture)
## Motor Drivers
Any COTS Motor Driver or Motor Controller that has a PWM interface is supported by the _Framework_.  Support for other interfaces are added as needed.

Teams purchase inexpensive 10A, 20A, …, 60A, brushed or brushless DC Motor Drivers as needed.

The DC Motor leads and the switching circuitry of a Motor Driver or Motor Controller are sources of electromagnetic noise.  Thus Motor Drivers and Motor Controllers should be placed:
- as far as possible from the MRC components, and 
- as close as possible to the motors they drive.

## Environmental Protections
Analysis and mitigation of environmental threats (shock, electromagnetic noise, ESD, ...) is yet another opportunity for students to acquire essential skills and to innovate.

The COTS _Platforms_ can be plugged into a PCB.  PCB design is now mainstream in virtue of the many online PCB design and production services.

Teams can design and produce custom PCBs and enclosures for their _Platforms_, or choose from a variety of PCBs, templates, and enclosures that are created by the _Community_.

A Team designed PCB can have environmental protections such as: 
- A Custom mix of PWM, DIO, I2C, SPI, ADC, DAC, RS485, CAN Bus ports.  
  - unneeded connectors are a vulnerability and can get in the way of the proper placement and orientation of necessary connection points.  
- Shock proof connectors
- Isolation transceivers, optocouplers, and/or opto-emulators 
- Voltage regulators and noise filters
- Protective enclosures that provide:
  - electromagnetic shielding
  - water proofing

Teams perform an analysis of the type and level of protections needed for their particular application.  Teams also perform an analysis of the type of connectors, wiring, and shielding necessary, and in consideration of the level of serviceability needed.

Teams can scale environmental protections as needed.  Typically,
- No protection is needed for development and bench testing,
- Medium level of protection may be needed for dev bots and demo bots, and
- High level of protection is needed for competition.

Teams can engineer their bot and then engineer their MRC to fit neatly within the physical confines of their bot and/or the physical confines of the proper placement of the components of the MRC for maximum protection or isolation.

[**[Continued]**](environmental-protections)
## Competition Considerations
A competition has game constraints and wireless constraints.  Therefore communication with the Driver Station, the Field Management System, or any other competition system should be via closed-source library provided by _FIRST_, or via a device provided by _FIRST_ (“**Competition Controller**”).

In addition to providing wireless interfaces and control over wireless communication with competition systems, the _Competition Controller_ might also provide watchdog services, kill services, and/or automated inspection services to the DIY-MRC.

## Turnkey MRC
The _Community_ can develop several inexpensive turnkey MRC solutions for teams that prefer turnkey solutions ("**_Community_-MRC**"). 

Also, the Control Hub, Expansion Hub, and roboRIO can continue to be options to cater to teams that desire the features provided by those devices.

Teams have hardware and software options:

|  | Beginner | Intermediate | Advanced
| -: | :-: | :-: | :-:
| **Structure:** | **COTS Build System**<br>(REV, VEX, goBILDA,<br>Studica, Robits, ...) | &#x276e;&#x2796; **Hybrid** &#x2796;&#x276f;  | CAD/Print/CNC<br>the bot
| **Coding:** | Blocks | Java, Python, Lua | C/C++
| **Controller:** | **Turnkey**<br>(_Community_-MRC,<br>NI roboRIO, REV Hubs) | **DIY-MRC**<br>(Single-_Platform_) | **DIY-MRC-Network**<br>(Multi-_Platform_)


# TurboHUB
The "**TurboHUB**" is a [Virtual Device](Architecture#virtual-device) that emulates the [REV Expansion Hub](https://www.revrobotics.com/rev-31-1153).  The _TurboHUB_ provides:
- all of the functionality of the REV Expansion Hub
- all of the features of the underlying _Framework_ and _Platform(s)_ that are not available on the REV Expansion Hub, such as SPI, CAN Bus, DAC, MIPI, ...
- the ability to distribute the processing of an OpMode across several _Platforms_

The REV Expansion Hub protocol ("**EH-Protocol**") is found in the [Extracted-RC](/../../../OpenFTC/Extracted-RC) repo. 

With the _TurboHUB_, teams can replace the REV Expansion Hub and/or the REV Control Hub with inexpensive COTS devices. Teams can also use the _TurboHUB_ to replace the roboRIO on their FRC demo bots.

Where the _Platform_ or _Framework_ has features that are not supported by the _EH-Protocol_, the _TurboHUB_ uses virtual I2C devices to provide those features to the OpMode. 

> [!NOTE]
> A virtual I2C device is not an actual I2C device. The virtual I2C device is a proxy for the corresponding _Framework_ virtual device. There is no communication on a I2C bus. This technique allows the OpMode to have access to _Platform_ and _Framework_ features without requiring any changes to be made to the FTC control system software (i.e. FTC SDK, Driver Station App, and Robot Controller App).

Some examples of virtual I2C devices for _Platform_ features not available on the REV Hubs:
- `PlatformSPI`
- `PlatformDAC`
- `PlatformMIPI`
- `PlatformCANBus`
- `PlatformEncoderPort`

Any number of _TurboHub_ instances, running on any number of _Platforms_, can be connected to a REV Control Hub or to an Android phone. 

The _TurboHUB_ virtual device is intended to:
- Serve as proof of concept of the DIY-MRC,
- Inform the finer architectural details of the _Framework_,
- Provide concrete solutions to teams, and
- Turbocharge the OpModes, and turbocharge opportunities for creativity.

## Turbochargers
Teams can turbocharge their OpModes by distributing the processing and/or I/O over several _TurboHUB_ instances where each instance may be running on a separate _Platform_.

Distributing the processing of the OpMode increases performance.  It also increases fidelity and responsiveness by reducing or eliminating latencies between:
- Sensor data and OpMode logic, and
- OpMode logic and motor or actuator control.

The following are some "turbochargers" that teams might develop for the _TurboHUB_:
- `PlatformProc:` Performs some sort of processing capability unique to the _Platform_ and returns the results to the OpMode.

- `PlatformActuator:` Converts a position value from the OpMode to a power value.  Uses encoders, pots, and/or limit switches connected to the same _Platform_ as the motor or actuator.  The main OpMode is not involved in limiting the movement of the motor or actuator.

- `PlatformOdometry:` Fuses data from the encoders and any IMUs that are connected to the _Platform_ and streams the result to the OpMode.

- `PlatformOmniController:` Converts _Axial_, _Lateral_, and _Yaw_ values from the OpMode to power values of the drive motors. `PlatformOmniController` is instantiated on the _Platform_ that the Motor Drivers are connected to.  It can use `PlatformOdometry` for course correction. 

- `PlatformLocalization:` Analyzes video from a camera connected to the _Platform_ and streams localization info to the OpMode.

- `PlatformObjectTracker:` Streams position and trajectory info of an object to the OpMode.

- `PlatformData:` Streams _Platform_ data such as telemetry to the OpMode.

> [!IMPORTANT]
> When turbochargers are instantiated on separate _Platforms_, processing is performed in parallel with the other turbochargers, and in parallel with the OpMode.
