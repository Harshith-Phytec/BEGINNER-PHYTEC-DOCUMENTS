.. START:section:1:0
**Introduction to I²C Protocol**
================================

.. END:section:1:0

.. START:main_content:1:0
I²C stands for Inter-Integrated Circuit. It is a synchronous, serial communication protocol used to transfer data between a controller (such as a microcontroller or processor) and peripheral devices such as sensors, EEPROMs, RTCs, display controllers and power-management ICs.
I²C uses only two communication lines:
    • SDA (Serial Data): Transfers data between devices.
    • SCL (Serial Clock): Provides the clock signal that synchronises data transfer.
Both lines are shared by all devices connected to the same I²C bus.
Unlike UART, which commonly uses separate transmit and receive lines, I²C uses a shared, bidirectional data line. Unlike SPI, it does not require a separate chip-select line for every target device; devices are selected using their addresses.

.. END:main_content:1:0

**Where is I²C used?** 
~~~~~~~~~~~~~~~~~~~~~~~

1. Temperature Sensing
    • Example Device: Temperature Sensor
    • Purpose: Measures board or ambient temperature.
2. Motion Sensing
    • Example Device: Accelerometer / Gyroscope
    • Purpose: Detects movement and orientation.
3. Memory
    • Example Device: EEPROM
    • Purpose: Stores configuration and calibration data.
4. Timekeeping
    • Example Device: RTC (Real-Time Clock)
    • Purpose: Maintains date and time.
5. Power Management
    • Example Device: PMIC (Power Management IC)
    • Purpose: Controls power rails and system settings.
6. Display
    • Example Device: Display Controller
    • Purpose: Controls display-related functions.

Basic I²C architecture
~~~~~~~~~~~~~~~~~~~~~~

An I²C bus normally consists of one or more controllers and one or more target devices. Every connected device shares SDA and SCL, and each target has an address used for communication.
Basic connection:

.. START:table:1:0:3

.. csv-table::
   :header: "Controller pin", "Target device pin"

   "SDA", "SDA"
   "SCL", "SCL"
   "GND", "GND"
   "Suitable power supply", "VCC, if required by the module"

.. END:table:1:0:3

Important: SDA must connect to SDA, SCL to SCL, and the devices must share a common ground. Confirm the target's supply and logic-voltage requirements before connecting it.

An I²C bus normally consists of one or more controllers and one or more target devices. Every connected device shares SDA and SCL, and each target has an address used for communication. Basic connection:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

    • Two-wire communication.
    • Synchronous serial communication.
    • Supports multiple addressed devices on a shared bus.
    • Bidirectional data transfer.
    • Uses acknowledgement (ACK) and non-acknowledgement (NACK).
    • Uses pull-up resistors on SDA and SCL for standard bidirectional I²C.

**How I²C Communication Works** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Controller and target roles
The controller initiates communication and generates the clock signal. The target responds when its address is selected.
For example, an embedded Linux processor may act as the controller and communicate with a temperature sensor acting as the target.
1. Controller
    • Initiates communication with the target device.
    • Generates the SCL clock signal.
    • Sends the target address.
    • Sends data or requests data from the target.
    • Generates START and STOP conditions.
    • Controls the overall communication process.

.. START:list:1:0:7

.. LIST_META: {"type": "definition", "head": "", "items": ["Controller and target roles", "The controller initiates communication and generates the clock signal. The target responds when its address is selected.", "For example, an embedded Linux processor may act as the controller and communicate with a temperature sensor acting as the target.", "1. Controller :: • Initiates communication with the target device. • Generates the SCL clock signal. • Sends the target address. • Sends data or requests data from the target. • Generates START and STOP conditions. • Controls the overall communication process."]}

Controller and target roles
The controller initiates communication and generates the clock signal. The target responds when its address is selected.
For example, an embedded Linux processor may act as the controller and communicate with a temperature sensor acting as the target.
1. Controller
    • Initiates communication with the target device.
    • Generates the SCL clock signal.
    • Sends the target address.
    • Sends data or requests data from the target.
    • Generates START and STOP conditions.
    • Controls the overall communication process.

.. END:list:1:0:7

**I²C addressing** 
~~~~~~~~~~~~~~~~~~~

Each target device has an address. Most commonly, I²C uses 7-bit addressing.
The 7-bit address is followed by one Read/Write (R/W) bit:
    • 0 – Write operation.
    • 1 – Read operation.
For example, a target with a 7-bit address of 0x1D is selected using that address.
Some devices also support 10-bit addressing, but 7-bit addressing is more commonly used in typical embedded applications.
Important distinction: The address shown in Linux tools is normally the 7-bit address. Some datasheets show an 8-bit address byte that already includes the R/W bit. Do not accidentally shift an address that is already in 7-bit format.


 **START and STOP conditions**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Every normal I²C transaction begins with a START condition and ends with a STOP condition.
    • START (S): SDA changes from HIGH to LOW while SCL is HIGH.
    • STOP (P): SDA changes from LOW to HIGH while SCL is HIGH.
A repeated START can be used when the controller wants to begin another part of a transaction without releasing the bus.

ACK and NACK
~~~~~~~~~~~~

After every transmitted byte, the receiver responds during the ninth clock pulse.
    • ACK: The receiver pulls SDA LOW during the ninth clock pulse. This indicates that the byte was acknowledged.
    • NACK: SDA remains HIGH during the ninth clock pulse. This indicates that the byte was not acknowledged, or that the receiver is signalling the end of a read transfer.
A missing ACK after the address phase often indicates that the target did not respond to the address.

**Basic I²C transaction format** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

I²C Communication Sequence
1. START Condition
- The controller initiates communication with the target device.
2. Address
- The controller sends the target device's address to identify the device.
3. R/W Bit (Read/Write Bit)
- Specifies whether the controller wants to read data from or write data to the target.
4. ACK/NACK
- The target acknowledges (ACK) or does not acknowledge (NACK) the received address.
5. Data Transfer
- Data is transferred between the controller and target in 8-bit bytes.
6. ACK/NACK
- The receiver responds with ACK or NACK after each byte of data.
7. STOP Condition
- The controller terminates the communication.

Data transfer rule: SDA should remain stable while SCL is HIGH. Data normally changes while SCL is LOW. START and STOP are special transitions that occur while SCL is HIGH.

**I²C Read, Write and Speed Modes** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Write operation
A write operation is used when the controller needs to send data or configure a target device.
Example: Writing to a sensor register
    1. Controller generates START.
    2. Controller sends the target's 7-bit address with the Write bit (0).
    3. Target responds with ACK.
    4. Controller sends the register address.
    5. Target responds with ACK.
    6. Controller sends the data byte.
    7. Target responds with ACK.
    8. Controller generates STOP.
Example transaction:
START → Address + Write → ACK → Register → ACK → Data → ACK → STOP

Read operation
A read operation is used when the controller needs to obtain data from a target.
For example, the processor may read a temperature value from a temperature sensor.
A common register-read sequence is:
    1. Controller generates START.
    2. Sends target address with Write bit.
    3. Target responds with ACK.
    4. Controller sends the register address to be read.
    5. Target responds with ACK.
    6. Controller generates a repeated START.
    7. Controller sends the target address with Read bit.
    8. Target responds with ACK.
    9. Target sends the requested data byte.
    10. Controller sends NACK to indicate that it has finished reading.
    11. Controller generates STOP.
Example transaction:
START → Address + Write → ACK → Register → ACK → Repeated START → Address + Read → ACK → Data → NACK → STOP
This register-read sequence is particularly important when testing sensors and other register-based devices.

**I²C speed modes** 
~~~~~~~~~~~~~~~~~~~~

Different I²C devices support different maximum communication speeds.

.. START:table:1:0:15

.. csv-table::
   :header: "Mode", "Maximum clock frequency"

   "Standard Mode", "100 kHz"
   "Fast Mode", "400 kHz"
   "Fast Mode Plus", "1 MHz"
   "High-Speed Mode", "3.4 MHz"

.. END:table:1:0:15

The actual operating speed must be supported by the controller, target device, board design and bus electrical characteristics.
Testing point: If a device works at 100 kHz but fails at 400 kHz, investigate signal rise time, pull-up resistance, bus capacitance, wiring and the device's supported speed before concluding that the device is faulty.

**I²C Hardware: Electrical Connections and Signal Checks** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 Hardware requirements
Before testing I²C communication, verify the physical connections and electrical requirements.
I²C Hardware Components and Verification
1. SDA (Serial Data Line)
    • Purpose: Carries bidirectional data between the controller and target.
    • What to Verify: Correct pin connection and signal level.
2. SCL (Serial Clock Line)
    • Purpose: Carries the clock signal generated by the controller.
    • What to Verify: Correct pin connection and presence of clock pulses.
3. GND (Ground)
    • Purpose: Provides a common electrical reference for communication.
    • What to Verify: Controller and target share a common ground.
4. VCC (Power Supply)
    • Purpose: Supplies power to the target device.
    • What to Verify: Correct supply voltage as specified in the device datasheet.
5. Pull-up Resistors
    • Purpose: Pull the SDA and SCL lines HIGH when no device is pulling them LOW.
    • What to Verify: Correct connection and suitable resistor values.
6. Connector / Cable
    • Purpose: Provides the physical connection between the controller and target.
    • What to Verify: No loose connections, damaged cables, or short circuits.

**Open-drain / open-collector operation** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

I²C devices generally use open-drain or open-collector outputs.
This means a device can pull the SDA or SCL line LOW, but it does not actively drive the line HIGH. External pull-up resistors bring the bus lines HIGH when no device is pulling them LOW.
Both SDA and SCL require appropriate pull-ups.
Why are pull-ups important?
    • They establish the HIGH logic level.
    • They allow multiple devices to share the same bus safely.
    • They support the wired-AND behaviour of I²C.
    • Incorrect pull-up values can cause communication failures.

**Pull-up resistor selection** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A common starting value in many embedded designs is 4.7 kΩ, but this is not a universal value.
The correct value depends on:
    • Bus voltage.
    • Total bus capacitance.
    • Communication speed.
    • Devices' LOW-level sink-current capability.
    • Board layout and wiring length.
A resistor that is too weak (too high in resistance) can cause slow rising edges. A resistor that is too strong (too low in resistance) can cause excessive LOW-level current.
Also check whether pull-ups are already present on the development board or sensor module. Multiple pull-ups connected in parallel reduce the effective resistance.

Voltage compatibility
~~~~~~~~~~~~~~~~~~~~~

Before connecting two devices, check their I/O voltage levels.
For example:
    • Processor I/O: 3.3 V
    • Sensor I/O: 3.3 V
These may be compatible if their specifications allow it.
However, connecting a 3.3 V processor directly to a 5 V-pulled-up bus may damage the processor if its I/O pins are not 5 V tolerant.

Always verify the processor and target datasheets. Use a suitable bidirectional I²C level shifter if voltage translation is required.

**Hardware checks before powering ON** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


    1. Confirm the SDA and SCL pins from the board schematic.
    2. Confirm the target device's supply voltage.
    3. Check whether pull-up resistors are present.
    4. Verify common ground.
    5. Check for shorts between SDA, SCL, VCC and GND.
    6. Confirm the target address from its datasheet.
    7. Power the board and measure the idle SDA and SCL voltage.
Expected idle condition: SDA and SCL should normally be HIGH when the bus is idle and the pull-ups are correctly powered.

**Common hardware observations** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. SDA and SCL Both Remain LOW
    • Observation: Both I²C bus lines remain at a LOW logic level.
    • Possible Reasons:
        ◦ Short circuit on the bus.
        ◦ A target device holding the bus LOW.
        ◦ Incorrect wiring or pin connections.
        ◦ Power supply issue.
2. SDA or SCL Remains HIGH and No Clock Appears
    • Observation: The signal remains HIGH, and no clock pulses are observed.
    • Possible Reasons:
        ◦ Controller is not initiating communication.
        ◦ Incorrect pinmux configuration.
        ◦ I²C interface is disabled.
3. Slow Rising Edges
    • Observation: SDA or SCL takes longer than expected to transition from LOW to HIGH.
    • Possible Reasons:
        ◦ Weak pull-up resistors.
        ◦ High bus capacitance.
        ◦ Excessive cable length or bus loading.
4. Distorted Waveform
    • Observation: The signal waveform appears irregular or does not have clean transitions.
    • Possible Reasons:
        ◦ Long wires.
        ◦ Electrical noise or interference.
        ◦ Poor grounding.
        ◦ Excessive bus loading.
5. Clock Pulses Appear but No ACK
    • Observation: Clock pulses are present, but the target does not acknowledge the address.
    • Possible Reasons:
        ◦ Incorrect target address.
        ◦ Target device is not powered.
        ◦ Wiring or connection issue.
        ◦ Incompatible voltage levels.

 **Understanding I²C from the software side**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In an embedded Linux system, the I²C controller is managed by the Linux kernel. The kernel provides an I²C framework that allows device drivers and userspace applications to communicate with I²C devices.
The general software communication path is:
Application / Userspace → Linux I²C interface → I²C controller driver → SDA/SCL pins → Target device
The Linux I²C userspace interface commonly exposes bus devices as:
/dev/i2c-0, /dev/i2c-1, /dev/i2c-2, etc.
The bus number is platform-dependent. For example, I²C0 on the processor does not always appear as /dev/i2c-0 in Linux.

Basic software requirements
Before starting software testing, confirm:
    • The board boots successfully into Linux.
    • The I²C interface is enabled in the board configuration.
    • The required I²C controller driver is loaded.
    • The corresponding /dev/i2c-* node is available.
    • The i2c-tools package is installed.
    • The target device is physically connected and powered.

Step-by-step I²C testing using Linux commands
The following commands are commonly used to test I²C from a Linux terminal.
Step 1: Check available I²C interfaces
ls /dev/i2c*
Example output:
/dev/i2c-0
/dev/i2c-1
This lists the I²C device nodes available in Linux.
Step 2: List I²C bus adapters
i2cdetect -l
This displays the I²C adapters registered with the Linux kernel.
Example output:
i2c-0   i2c   OMAP I2C adapter
i2c-1   i2c   OMAP I2C adapter
Step 3: Scan the I²C bus
i2cdetect -y -r 0
This scans bus 0 and displays responding device addresses.
Example output:
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
In this example, no device is shown as responding in the displayed address range.
If a device responds at address 0x1D, the scan may display 1d at the corresponding position.

**Linux BSP, Device Tree and Functional Testing** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A Board Support Package (BSP) provides the software required to support the hardware platform. For I²C, the BSP must configure the controller, pin multiplexing, clock settings and connected devices.
A typical I²C setup involves:
    1. Enabling the I²C controller in the Device Tree.
    2. Configuring the correct SDA and SCL pin multiplexing.
    3. Ensuring the controller driver is available in the Linux kernel.
    4. Adding the target device under the correct I²C controller node.
    5. Booting Linux and checking whether the bus and device are detected.

 **Understanding Device Tree configuration**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In embedded Linux, the Device Tree describes the hardware connected to the processor.
A simplified example:
&i2c1 {
    status = "okay";

    sensor@1d {
        compatible = "vendor,sensor-model";
        reg = <0x1d>;
        status = "okay";
    };
};
Explanation:
1. &i2c1
    • Description: Refers to an existing I²C controller node in the Device Tree.
    • Used to configure or modify the I²C controller.
2. status = "okay"
    • Description: Enables the I²C controller.
    • Allows the Linux kernel to initialize and use the controller.
3. sensor@1d
    • Description: Represents a child device node connected to the I²C bus.
    • The @1d indicates the device address is 0x1D.
4. compatible
    • Description: Identifies the device using a compatible string.
    • Helps the Linux kernel match the device with the appropriate driver.
5. reg
    • Description: Specifies the target device's I²C address.
    • For example, reg = <0x1d>; specifies the address 0x1D.
6. status = "okay" (Target Device)
    • Description: Enables the target device node.
    • Allows the Linux kernel to recognize and initialize the device, provided the required driver is available.

This is only a generic example. The actual controller label, pin configuration, compatible string and device properties must match the processor, kernel and target device documentation.

Understanding kernel driver binding
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When a target device is described in the Device Tree and its driver is loaded, Linux may bind that device to a kernel driver.
When scanning with i2cdetect, you may see:
    • An address such as 0x1d: A device responded and is not indicated as owned by a kernel driver.
    • UU: The address is marked as being used by a kernel driver.
UU does not mean the hardware is faulty. It usually means the kernel has claimed that address.
If a device is managed by a kernel driver, use the relevant driver interface, such as a sysfs entry, an IIO interface or a device-specific application, rather than attempting to access the same registers directly through userspace commands.

Functional testing example – Sensor communication
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Consider an accelerometer connected to an embedded Linux board.
Test procedure:
    1. Connect the accelerometer to the correct I²C bus.
    2. Power ON the board.
    3. Check the available I²C interfaces.
    4. Scan the bus and identify the sensor address.
    5. Refer to the accelerometer datasheet to identify its device identification register.
    6. Read the identification register.
    7. Compare the received value with the expected value.
    8. Configure the sensor using documented register values, if required.
    9. Read acceleration data registers.
    10. Change the sensor's orientation and verify that the measured values change accordingly.
Expected result: The sensor should acknowledge its address, return the expected identification value and provide changing measurement data when its orientation changes.

**Common I²C Troubleshooting Scenarios** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. I²C Device Not Detected
    • Possible Cause: Incorrect I²C device address.
    • Recommended Check: Verify the 7-bit I²C address from the device datasheet.
2. No /dev/i2c-* Node
    • Possible Cause: I²C controller is not enabled or the required driver is missing.
    • Recommended Check: Check kernel configuration and Device Tree settings.
3. No ACK from Target
    • Possible Cause: Target device is not powered or wiring is incorrect.
    • Recommended Check: Verify VCC, GND, SDA and SCL connections.
4. SDA Stuck LOW
    • Possible Cause: Target device is holding the bus LOW or a short circuit is present.
    • Recommended Check: Check physical connections and inspect the SDA waveform.
5. SCL Stuck LOW
    • Possible Cause: Target clock stretching, faulty connection or bus lockup.
    • Recommended Check: Inspect the SCL signal and check the target device datasheet.
6. Communication Works at 100 kHz but Fails at 400 kHz
    • Possible Cause: Signal integrity or timing issues.
    • Recommended Check: Check pull-up resistor values, bus capacitance and supported communication speed.
7. Incorrect Register Data
    • Possible Cause: Wrong register address or incorrect transaction format.
    • Recommended Check: Verify the register address and read/write sequence from the datasheet.
8. Intermittent Communication
    • Possible Cause: Electrical noise, loose connections or weak pull-up resistors.
    • Recommended Check: Inspect the signal waveform and physical connections.
9. UU Displayed by i2cdetect
    • Possible Cause: The device address is already occupied by a device bound to a Linux kernel driver.
    • Recommended Check: Use the appropriate driver interface instead of directly accessing the device through i2c-tools.
10. Read/Write Command Fails
    • Possible Cause: Incorrect I²C bus number, target address or access method.
    • Recommended Check: Verify the command syntax, bus number, device address and 
test and check for unexpected errors, timeouts or intermittent failures.

**Conclusion** 
~~~~~~~~~~~~~~~

I²C is a widely used communication protocol in embedded systems. Successful I²C testing requires both hardware and software validation.
Hardware testing confirms the electrical connections, voltage levels, pull-up resistors and signal quality. Software testing confirms that the Linux BSP has enabled the controller correctly and that the target device can be detected and accessed.
A combination of Linux I²C tools, device datasheets, schematics, oscilloscopes and logic analysers helps identify and isolate communication issues during board bring-up and validation.
