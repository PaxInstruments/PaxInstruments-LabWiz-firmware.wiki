# Overview
LabWizOS is the core software that manages the hardware on the LabWiz board. It provides an API through which module boards can interface with that hardware.

The goal is to provide an API for which new modules can be easily developed. A developer should have to know only the very basics of what and RTOS is. They should not be required to know anything about FreeRTOS or have to interface with the FreeRTOS API.

New modules can be added to LabWizOS without recompiling the operating system. We will need a method of loading the binary files onto flash. On boot LabWizOS will load the modules and determine in which slots those hardware modules are physically located. Otherwise, the use can be presented with a menu to select which module is in each slot. User configuration might be easier since it might be impossible to distinguish between two modules. Could be dangerous to drive modules the wrong way.

# Software Stack
- FreeRTOS

# LaWizOS API

**Header info**
Each module provides header information for LabWizOS to read. This will contain any information the user needs to identify this module int he configuration process.

**sensorInputQueue()**
A module places a packet on this queue. LabWizOS handles formatting and sending that information to the LCD, SD, and USB interfaces as necessary. Each packet will contain enough information to identify the module and data channel on that module.

- Module ID
- Table of data readings and units
- Timestamp