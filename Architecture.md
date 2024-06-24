[**[Continued]**](../wiki#framework)

# Framework Architecture
The proposed _Framework_ provides services, libraries, and constructs.  
## Libraries
The _Framework_ provides libraries such as motion control libraries (open-loop, closed-loop).  Teams can customize the open source libraries.
## Virtual Device
The "**Virtual Device**" is a key construct of the _Framework_. A _Virtual Device_:
* is bound to zero or more _Platform_ I/O ports
* can have exclusive or shared access to the _Platform_ I/O port
* can be bound to other _Virtual Devices_
* can run on any _Platform_ of the MRC-Network that has the prerequisite ports
* can run team code

Any number of _Virtual Devices_ can be instantiated on a _Platform_ subject to availability of resources.  

_Virtual Devices_ are portable.  A virtual device can be moved to another _Platform_ of the MRC-Network for horizontal scaling and/or load balancing.

### Stock Devices
The _Framework_ provides stock _Virtual Devices_ such as:
- `EncoderPort`, bound to:
  - DIO + DIO
- `MotorController`, bound to:
  - PWM + DIO, or
  - PWM + DIO + `EncoderPort`, or
  - PWM + PWM [...]

### Custom Devices
Teams can customize the stock devices or create custom devices such as:
- `Localization`, bound to:
  - `EncoderPort`(x3), or
  - `EncoderPort`(x2) + IMU
- `OmniController`, bound to:
  - `MotorController`(x4), or
  - `MotorController`(x4) + `Localization`
- `ObjectTracker`, bound to:
  - MIPI Camera, or
  - USB Camera
- `Actuator`, bound to:
  - `MotorController` + DIO + DIO, or
  - `MotorController` + ADC [...]

## MRC App
The MRC App hosts the _OpModes_.  The App communicates with the _Competition Controller_ or the _Driver Station_.

[**[Back]**](../wiki#framework)
