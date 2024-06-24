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
Over the past decade we've experienced the commoditization and wide scale adoption of inexpensive yet powerful general purpose MCUs, SoCs, Crossovers, SoMs, and SBCs (“**Platforms**”).

The capabilities and price points of these general purpose _Platforms_, together with the ever-expanding open source software offerings, have quickly obsoleted function specific device sectors.  Commoditization and wide scale adoption of the _Platforms_ means that designers and manufacturers will continue to improve their _Platforms_ while maintaining compelling price points.

The availability of rich and mature cross-_Platform_ RTOS ecosystems make it feasible for _Teams_ to design and build custom MRCs for their robots (“**DIY-MRC**”).

Cost savings, customizability, scalability, agility, and future-proofing are just the surface benefits of the DIY-MRC.  A _Team_ designed and built MRC:
- broadens opportunities for _Team_ and student engagement, creativity, and innovation,
- broadens the suite of essential skills that students can acquire through _FIRST_ programs, and
- showcases the capabilities of the students of _FIRST_ programs. 

In short, the DIY-MRC brings substantial value to _FIRST_ stakeholders.  Not to mention that a DIY-MRC is fundamental to DIY-Robot programs such as [_FIRST_<sup>®</sup> Tech Challenge](https://firstinspires.org/robotics/ftc) and [_FIRST_<sup>®</sup> Robotics Competition](https://firstinspires.org/robotics/frc).

## Platforms
A “**Platform**” is a Development Board (“**DevBoard**”), System on Module ("**SoM**"), or Single Board Computer (“**SBC**”);
* _DevBoards_ and _SoMs_ such as:
  - RP2040 “MCU” based _DevBoards_ and _SoMs_,
  - ESP32 and STM32 “SoC” based _DevBoards_ and _SoMs_,
  - NXP iMX RT “Crossover” based _DevBoards_ and _SoMs_,
  - RPi CM4 _SoM_,
* and _SBCs_ such as: 
  - RPi, 
  - RPi Zero,
  - 96Boards compliant SBCs.

A wide variety of COTS _Platforms_ are available. For the purpose of the DIY-MRC, a _Platform_:
* has a 32-bit processor or greater; dual-core or greater,
* has one or more networking ports such as USB, RS485, I2C, SPI, CAN Bus, 
* has zero or more I/O ports such as PWM, GPIO, UART, I2S, ADC, DAC, MIPI, and
* is supported by a RTOS.

### Firmware Development
Over the past few decades, a wide variety of cross-_Platform_ RTOS ecosystems have been developed. Among the popular ecosystems are: 
- [FreeRTOS](https://freertos.org) from _Amazon Web Services_
- [ThreadX](https://threadx.io) from _Eclipse Foundation_
- [Zephyr](https://zephyrproject.org) from _Linux Foundation_

The open source RTOS ecosystems are supported by cross-platform (Windows/Linux/Mac) development tools, debuggers, and IDEs such as [VS Code](https://code.visualstudio.org), [PlatformIO](https://platformio.org), and [CLion](https://jetbrains.com/clion), together with a growing number of open source libraries.

These ecosystems and development tools have brought firmware development to the mainstream.

> [!NOTE]
> The referenced tools and open source works have permissive and/or complimentary licensing.

## Framework
The MRC Framework/SDK ("**Framework**") is built on a cross-_Platform_ RTOS. 

Vertical scalability of the MRC is inherent to the cross-_Platform_ _Framework_.  In many cases, however, horizontal scaling of the MRC is the only feasible solution or otherwise the proper solution.

The _Framework_ ensures that _Team_ code, called "**OpMode**":
* can be coded to run distributively over a network of _Platforms_ as simply and as seamlessly as running on a single _Platform_.
* can be coded in C/C++, plus any language runtime available on the RTOS: 
  * available runtimes include Python, JavaScript, and Java ME.
  * likely any open source runtime can be ported to the RTOS.

The _Community_ designs, develops, and maintains the open source _Framework_.

[**[Continued]**](architecture)
## Motor Drivers
Any COTS Motor Driver or Motor Controller that has a PWM interface is supported by the _Framework_.  Support for other interfaces are added as needed.

_Teams_ purchase inexpensive 10A, 20A, …, 60A, brushed or brushless DC Motor Drivers as needed.

The high current switching circuitry of a Motor Driver or Motor Controller, and the high current pulses carried by DC Motor leads, are sources of electromagnetic noise.  Thus Motor Drivers and Motor Controllers should be placed:
- as far as possible from the MRC components, **_and_** 
- as close as possible to the motors they drive.

## Environmental Protections
Analysis and mitigation of environmental threats (shock, electromagnetic noise, ESD, ...) presents yet another opportunity for students to acquire essential skills and to innovate.

The COTS _Platforms_ can be plugged into a "**I/O Board**" (a "Carrier Board" or "Baseboard").  In the case of a _SBC_, the _I/O Board_ is a "shield" or "hat" or "mezzanine". 

An _I/O Board_ is a PCB.  PCB design is now mainstream in virtue of the many online PCB design and production services.

_Teams_ can design and produce custom _I/O Boards_ and enclosures for their _Platforms_, or choose from a variety of boards, templates, and enclosures that are created by the _Community_.

A _Team_ designed _I/O Board_ can have environmental protections such as: 
- A Custom mix of PWM, DIO, I2C, SPI, ADC, DAC, RS485, CAN Bus ports.  
  - unneeded connectors are a vulnerability and can get in the way of the proper placement and orientation of necessary connection points.  
- Shock proof connectors.
- Isolation transceivers, optocouplers, and/or opto-emulators.
- Voltage regulators and noise filters.
- Protective enclosures that provide:
  - electromagnetic shielding
  - water proofing

_Teams_ perform an analysis of the type and level of protections needed for their particular application.  _Teams_ also perform an analysis of the type of connectors, wiring, and shielding necessary, and in consideration of the level of serviceability needed.

_Teams_ can scale environmental protections as needed.  Typically,
- No protection is needed for development and bench testing,
- Medium level of protection may be needed for development bots and demo bots, and
- High level of protection is needed for competition bots.

_Teams_ can engineer their bot and then engineer their MRC to fit neatly within the physical confines of their bot and/or the physical confines of the proper placement of the components of the MRC for maximum protection or isolation.

[**[Continued]**](environmental-protections)
## Agility
_FIRST_ competitions take place all around the world and in different climates and environments. Also:
- the MRC must function within all kinds of different mobile devices,
- the mobile devices change drastically from season to season, and 
- the demands on the MRC change from season to season.

It is impossible for a commercially produced MRC to test for all climates, all environments, all devices, and all seasons. Invariably the commercially produced MRC will have significant flaws.  It can take years for fixes or enhancements to be available.  

The DIY-MRC has the advantage that fixes and enhancements can be available in a matter of days or weeks instead of years.  Also, the _I/O Board_ can be fixed or enhanced without having to change the _Platform_, and the _Platform_ can be enhanced without having to change the _I/O Board_.

Moreover, if there is a disruption in supply of any given _Platform_, _Teams_ can switch to another _Platform_.

## Quality and DEI
A commercially produced MRC is likely to cost around $500 plus shipping and duties. Not all _Teams_ can afford a commercial MRC for the competition bot, plus additional commercial MRCs for each developer on the _Team_, and for each demo bot.

Moreover, a commercial producer does not have nearly as many resources, nor the global reach, nor the competition testing ability, nor the agility, that the _Community_ has.

## Competition Considerations
A competition has game constraints and wireless constraints.  Therefore, communication with the _Driver Station_, the _Field Management System_, or any other competition system should be via closed-source library provided by _FIRST_, or via a device provided by _FIRST_ (“**Competition Controller**”).

The _Competition Controller_ (or library):
- provides wireless connections to the _Driver Station_ and competition systems, and
- manages wireless activity in the competition venue.

Additionally, the _Competition Controller_ might provide watchdog services, kill services, and/or automated inspection services to the DIY-MRC.

## Turnkey MRC
The _Community_ can develop several inexpensive turnkey MRC solutions for _Teams_ that prefer turnkey solutions ("**_Community_-MRC**"). 

Also, the Control Hub, Expansion Hub, and roboRIO can continue to be options to cater to _Teams_ that desire the features provided by those devices.

_Teams_ have hardware and coding options.  Likewise, _Teams_ have options for their competition controller:

|  | Beginner | Intermediate | Advanced
| -: | :-: | :-: | :-:
| **Structure:** | **COTS Build System**<br>(REV, VEX, goBILDA,<br>Studica, Robits, ...) | &#x276e;&#x2796; **Hybrid** &#x2796;&#x276f;  | CAD/Print/CNC<br>the bot
| **Coding:** | Blocks | Java, Python, Lua | C/C++
| **Controller:** | **Turnkey**<br>(_Community_-MRC,<br>NI roboRIO, REV Hubs) | **DIY-MRC**<br>(Single-_Platform_) | **DIY-MRC-Network**<br>(Multi-_Platform_)


# TurboHUB
The "**TurboHUB**" is a [Virtual Device](Architecture#virtual-device) that emulates the [REV Expansion Hub](https://www.revrobotics.com/rev-31-1153).  The _TurboHUB_ provides:
- all of the functionality of the REV Expansion Hub,
- all of the features of the underlying _Framework_ and _Platform(s)_ that are not available on the REV Expansion Hub, such as SPI, CAN Bus, DAC, MIPI, ..., and
- the ability to distribute the processing of an _OpMode_ across several _Platforms_.

The REV Expansion Hub protocol ("**EH-Protocol**") is found in the [Extracted-RC](/../../../OpenFTC/Extracted-RC) repo. 

With the _TurboHUB_, _Teams_ can replace the REV Expansion Hub and/or the REV Control Hub with inexpensive COTS _Platforms_ and devices. _Teams_ can also use the _TurboHUB_ to replace the roboRIO on their FRC demo bots.

Where the _Platform_ or _Framework_ has features that are not supported by the _EH-Protocol_, the _TurboHUB_ provides those features to the _OpMode_ via virtual I2C devices. 

> [!NOTE]
> A virtual I2C device is not an actual I2C device. The virtual I2C device stub or proxy to a _Framework_ [Virtual Device](Architecture#virtual-device). There is no communication on a I2C bus. This technique allows the _OpMode_ to have access to _Platform_ and _Framework_ features without requiring any changes to be made to the FTC control system software, namely the FTC SDK, the Robot Controller App, and the Driver Station App.

Some examples of virtual I2C devices for _Platform_ or _Framework_ features not available on the REV Hubs:
- `PlatformSPI`
- `PlatformDAC`
- `PlatformMIPI`
- `PlatformCANBus`
- `PlatformEncoderPort`

Any number of _TurboHub_ instances, running on any number of _Platforms_, can be connected to a REV Control Hub or to an Android phone. 

The _TurboHUB_ virtual device is intended to:
- Serve as proof of concept of the DIY-MRC,
- Inform the finer architectural details of the _Framework_,
- Provide concrete solutions, enhancements, and cost savings to _Teams_, and
- Turbocharge the _OpModes_, and turbocharge opportunities for creativity.

## Turbochargers
_Teams_ can turbocharge their _OpModes_ by distributing the processing and/or I/O over several _TurboHUB_ instances, where each instance may be running on a separate _Platform_.

Distributing the processing of the _OpMode_ increases performance.  It also increases fidelity and responsiveness by reducing or eliminating latencies between:
- Sensor data and _OpMode_ logic, **_and_**
- _OpMode_ logic and motor or actuator control.

The following are some "turbochargers" that _Teams_ might develop for the _TurboHUB_:
- `PlatformProc:` Performs some sort of processing capability unique to the _Platform_ and returns the results to the _OpMode_.

- `PlatformActuator:` Converts a position value from the _OpMode_ to a power value of an actuator.  Uses encoders, pots, and/or limit switches connected to the same _Platform_ as the motor or actuator.  The main _OpMode_ is not involved in acting on data from the sensors.

- `PlatformOdometry:` Fuses data from the encoders and any IMUs that are connected to the _Platform_ and streams the result to the _OpMode_.

- `PlatformOmniController:` Converts _Axial_, _Lateral_, and _Yaw_ values from the _OpMode_ to power values of the drive motors. `PlatformOmniController` is instantiated on the _Platform_ that the Motor Drivers are connected to.  It can use `PlatformOdometry` for course correction. 

- `PlatformLocalization:` Analyzes video from a camera connected to the _Platform_ and streams localization info to the _OpMode_.

- `PlatformObjectTracker:` Streams position, velocity, and trajectory info of an object to the _OpMode_.

- `PlatformData:` Streams _Platform_ data such as telemetry to the _OpMode_.

> [!IMPORTANT]
> When turbochargers are instantiated on separate _Platforms_, processing is performed in parallel with the other turbochargers, and in parallel with the _OpMode_.
