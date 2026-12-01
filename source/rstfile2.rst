.. START:section:1:0
**Introduction**
================

.. END:section:1:0

.. START:main_content:1:0
RS-485 (Recommended Standard 485) is a differential serial communication standard widely used in industrial automation, embedded systems, building management, and long-distance communication.

It allows multiple devices to communicate over a shared differential bus using two signal wires, commonly identified as A and B.

Unlike conventional UART communication, which uses separate TX and RX signals referenced to ground, RS-485 uses differential signaling to improve noise immunity and communication reliability.

RS-485 is commonly used with UART peripherals available in embedded processors such as the NXP i.MX 8M Plus.

.. END:main_content:1:0

**Use of RS485** 
~~~~~~~~~~~~~~~~~

RS-485 is useful when:

Multiple devices need to communicate with one controller.
Communication must work over long cable distances.
The system operates in electrically noisy environments.
Reliable communication is required in industrial applications.
A shared communication bus is preferred to multiple individual connections.

.. START:list:1:0:1

.. LIST_META: {"type": "bullet", "head": "**Typical applications include:**", "items": ["Industrial automation.", "PLC communication.", "Energy meters.", "Temperature and pressure sensors.", "HVAC controllers.", "Motor control systems.", "Modbus RTU networks."]}

.. container:: spx-list-head

    **Typical applications include:**

- Industrial automation.
- PLC communication.
- Energy meters.
- Temperature and pressure sensors.
- HVAC controllers.
- Motor control systems.
- Modbus RTU networks.

.. END:list:1:0:1

**Key Features** 
~~~~~~~~~~~~~~~~~

.. START:table:1:0:3

.. csv-table::
   :header: "Feature", "Description"

   "Signaling", "Differential"
   "Communication", "Half-duplex or full-duplex"
   "Number of devices", "Traditionally 32 unit loads; more with suitable transceivers"
   "Maximum distance", "Approximately 1200 m under suitable conditions"
   "Typical baud rates", "9600, 19200, 38400, 115200"
   "Noise immunity", "High"
   "Physical connection", "Twisted-pair cable"
   "Common protocol", "Modbus RTU"

.. END:table:1:0:3

**Note:** RS-485 defines the electrical interface, not the data protocol or device addressing.


**Working Principle of RS-485** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Differential Signaling** 

RS-485 uses two wires to transmit data.

A: One side of the differential pair.
B: The other side of the differential pair.
The receiver determines the transmitted logic state by measuring the voltage difference between the two wires.

Vdiff =VA − VB

The receiver detects the polarity of this voltage difference.

The conventional RS-485 receiver thresholds are approximately:

Differential voltage greater than +200 mV: one logic state.
Differential voltage below -200 mV: the opposite logic state.
The exact A/B naming convention can differ between transceiver manufacturers. Always follow the transceiver datasheet and PHYTEC connector documentation.


**Half-Duplex Communication** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In half-duplex communication, the same differential pair is used for transmitting and receiving.

Only one device should drive the bus at a time.

Example:

Controller → Sensor 1 → Sensor 2 → Sensor 3

The controller sends a request to a particular device, and that device responds.


**Full-Duplex Communication** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Full-duplex RS-485 uses two differential pairs:

One pair for transmission.
One pair for reception.
This allows simultaneous communication in both directions.

**RS-485 Bus Topology** 
~~~~~~~~~~~~~~~~~~~~~~~~

The recommended network arrangement is a daisy-chain topology.

The bus should have termination resistors at the two physical ends.

A star topology should generally be avoided because it introduces impedance discontinuities and signal reflections.

**Termination** 

For long RS-485 communication cables, a 120 Ω termination resistor is commonly installed between A and B at each end of the bus.

Only the two physical ends should normally be terminated.

Termination helps reduce signal reflections and improves communication reliability.



**RS-485 Hardware Architecture** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**General Architecture** 

An RS-485 interface consists of:

SoC UART peripheral.
UART transmit and receive signals.
RS-485 transceiver.
Differential A/B communication lines.
External RS-485 devices.

The UART generates and receives the serial data. The transceiver converts the UART logic signals into differential bus signals and converts incoming differential signals back into UART logic.

 **General Signal Flow**
~~~~~~~~~~~~~~~~~~~~~~~~

Transmission:

SoC UART TX → RS-485 Transceiver → A/B Bus → Remote Device

Reception:

Remote Device → A/B Bus → RS-485 Transceiver → SoC UART RX

**RS-485 Communication Architecture** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


       PHYTEC SoC
    +----------------+
    |                       |
    | UART TX        |
    | UART RX        |
    |                       |
    +-------+--------+
                |
                | UART signals
                |
    +-------v--------+
    | RS-485           |
    | Transceiver    |
    +-------+--------+
                |
                | 
   Differential signals
                |
             A / B
                |
    +-------+--------+
    | RS-485 Bus     |
    +-------+--------+
               |
       +----+----+
       |               |
    Device 1  Device 2

**PHYTEC Hardware Implementation** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Target Hardware** 
This guide uses the following PHYTEC hardware as its reference:

System-on-Module: phyCORE-i.MX 8M Plus
Carrier Board: phyBOARD-Pollux
Processor: NXP i.MX 8M Plus
BSP: BSP-Yocto-Ampliphy-i.MX8MP-PD24.1.2
According to the official PHYTEC BSP manual, the phyCORE-i.MX 8M Plus supports up to four UART interfaces.


 **On the phyBOARD-Pollux:**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:1:0:16

.. csv-table::
   :header: "UART", "Hardware connection"

   "UART1", "Standard console and USB-to-UART converter"
   "UART2", "Multiprotocol RS-232/RS-485 transceiver"
   "UART3", "Expansion connector X6, TTL level"
   "UART4", "USB-to-UART converter expansion"

.. END:table:1:0:16

UART2 is the interface used for the onboard RS-232/RS-485 functionality.

The operating mode of the onboard multiprotocol transceiver is selected using jumpers JP3 and JP4.

Important: Refer to the phyBOARD-Pollux Hardware Manual for the exact jumper positions and connector pin assignments.

**PHYTEC RS-485 Hardware Architecture** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   phyCORE-i.MX 8M Plus
       +---------------------+
       |                             |
       |      i.MX 8M Plus   |
       |                             |
       |      UART2            |
       |                           |
       +--------|------------+
                   |
                   |
       +--------v------------+
       | phyBOARD-Pollux |
       |                             |
       | Multiprotocol       |
       | RS232/RS485       |
       | Transceiver         |
       |                            |
       | JP3 / JP4              |
       +--------|------------+
                |
                |
           Connector X2
                |
                |
          RS-485 A / B
                |
           External Bus
                |
  Remote RS-485 Device

**Hardware Configuration** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before testing RS-485:

Connect the PHYTEC development board to the power supply.
Check the phyBOARD-Pollux Hardware Manual.
Configure jumpers JP3 and JP4 for RS-485 operation.
Connect the RS-485 cable to the appropriate X2 connector pins.
Connect the remote RS-485 device.
Check the A/B signal connections.
Install termination resistors when required by the bus arrangement.
Do not assume the jumper positions from another PHYTEC board revision.


**SoC-Level Implementation of RS-485** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**UART Peripheral** 

UART Peripheral

The i.MX 8M Plus provides UART peripherals that support serial communication.

The UART peripheral performs:

Serial data transmission.
Serial data reception.
Baud-rate generation.
Start-bit and stop-bit handling.
Data framing.
Parity configuration.

The RS-485 transceiver handles the conversion between UART logic levels and differential bus signals.

UART TX and RX
The two main UART signals are:

TX - Transmits serial data
RX - Receives serial data

For an external RS-485 transceiver, UART TX connects to the transceiver's driver input and UART RX connects to its receiver output.

For the onboard PHYTEC implementation, use the existing UART2 and multiprotocol transceiver hardware.

**Device Tree Configuration** 

Linux uses the device tree to describe hardware configuration, including UART peripherals and pin multiplexing.

PHYTEC documents the same device tree UART node for RS-232 and RS-485 operation.

RS-485 mode is enabled through the Linux RS-485 ioctl interface rather than by creating a separate RS-485 UART device.

The relevant PHYTEC device tree is:

imx8mp-phyboard-pollux-rdk.dts

**Official device tree reference:** 

https://github.com/phytec/linux-phytec/blob/v6.6.21-phy1/arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts

The BSP manual also provides the device tree reference in its RS-232/RS-485 section.

Do not add a generic GPIO-based DE configuration unless the hardware design requires it. The Pollux implementation uses its existing multiprotocol transceiver and UART configuration.



**Routing Between SoM and Carrier Board** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Signal Routing
The SoC UART signals are routed through the SoM and carrier-board hardware.

For the PHYTEC Pollux implementation, the onboard multiprotocol transceiver provides the conversion between UART signals and RS-485 differential signals.

The signal path is:
i.MX 8M Plus SoC
       |
       | UART2
       |
phyCORE SoM
       |
       |
phyBOARD-Pollux
       |
       | Multiprotocol Transceiver
       |
       +------ A
       |
       +------ B
       |
    Connector X2
       |
    External Bus

 **PCB Design Considerations**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When designing a custom carrier board:

Route differential A/B signals together.
Maintain suitable differential-pair impedance according to the transceiver and cable requirements.
Avoid unnecessary stubs.
Keep the differential pair away from noisy switching-power traces.
Provide appropriate ESD protection.
Provide termination at the bus ends.
Follow the transceiver manufacturer's layout recommendations.
The exact PCB layout must be determined from the selected transceiver datasheet and board-level requirements.

**Linux BSP Configuration** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Checking the UART Interface
Boot the PHYTEC board and open the Linux console.

Display the available serial interfaces:

.. START:code:1:0:25

.. code-block:: python

   bash
   ls /dev/tty*

.. END:code:1:0:25

For the PHYTEC PD24.1.2 example, the UART2 interface is accessed through:


.. START:code:1:0:27

.. code-block:: python

   bash
   stty -F /dev/ttymxc1 -a

.. END:code:1:0:27

**Enabling RS-485 Mode** 
The PHYTEC BSP uses the Linux TIOCSRS485 ioctl to configure RS-485 mode.

The rs485conf utility can be used to configure the interface.

**Enable half-duplex RS-485:** 

.. START:code:1:0:29

.. code-block:: python

   bash
   rs485conf /dev/ttymxc1 -e 1 -r 0

.. END:code:1:0:29

Display the current configuration:

.. START:code:1:0:31

.. code-block:: python

   bash
   rs485conf /dev/ttymxc1

.. END:code:1:0:31

.. START:table:1:0:32

.. csv-table:: **The expected configuration includes:**
   :header: "RS485 enabled:  ", "true"

   "RTS on send:", "high"
   "RTS after send:   ", "low"
   "RTS delay before send: ", "0"
   "RTS delay after send: ", "0"
   "Receive during sending data: ", "false"

.. END:table:1:0:32

The actual configuration should be checked on the target board.

**Understanding the Configuration** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:1:0:35

.. csv-table::
   :header: "Parameter", "Description"

   "RS485 enabled", "Enables RS-485 operation"
   "RTS on send", "Defines RTS state during transmission"
   "RTS after send", "Defines RTS state after transmission"
   "RTS delay before send", "Delay before transmitting"
   "RTS delay after send", "Delay after transmission"
   "Receive during sending", "Enables receiver during transmission"

.. END:table:1:0:35

The correct RTS polarity and timing depend on the hardware implementation.

**Testing RS-485 Communication** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Testing Using linux-serial-test
PHYTEC provides instructions for testing RS-485 using linux-serial-test.

Example:

.. START:code:1:0:39

.. code-block:: python

   bash
   linux-serial-test -p /dev/ttymxc1 -b 115200 --rs485 0

.. END:code:1:0:39

This utility configures RS-485 using ioctl calls and transmits a continuous data stream.

Half-Duplex Communication Test
Connect two RS-485 interfaces using a suitable differential cable.

Configure the first target as receiver:


bash
cat /dev/ttymxc1

Configure the second target as transmitter:

.. START:code:1:0:43

.. code-block:: python

   bash
   echo test > /dev/ttymxc1

.. END:code:1:0:43

Continuous Data Transmission Test

On the receiving target:


.. START:code:1:0:45

.. code-block:: python

   bash
   linux-serial-test -s -e -f \
   -p /dev/ttymxc1 -b 115200 \
   --rs485 0 -t -i 8

.. END:code:1:0:45

On the transmitting target:

.. START:code:1:0:47

.. code-block:: python

   bash
   linux-serial-test -s -e -f \
   -p /dev/ttymxc1 -b 115200 \
   --rs485 0 -r -o 5

.. END:code:1:0:47

The receiver should be started first.

The receiver runs for eight seconds, while the transmitter sends for five seconds.

At the end of the test, check the transmitted and received byte counts.

The expected result is that all transmitted data is received without errors.

 Testing with USB-to-RS485 Adapter

An alternative is to connect the PHYTEC target to a host PC using a USB-to-RS485 adapter.

Connect:

PHYTEC A to adapter A.
PHYTEC B to adapter B.
Reference ground where required by the interface design.
Use a terminal application on the host PC to receive or transmit serial data.

Ensure both sides use the same baud rate and serial framing.


**RS-485 Full-Duplex Configuration** RS-485 also supports full-duplex communication using two differential pairs.

The PHYTEC BSP provides ioctl-based configuration for full-duplex operation.

Example:

.. START:code:1:0:51

.. code-block:: python

   
   bash
   rs485conf /dev/ttymxc1 -e 1 -r 1

.. END:code:1:0:51

Display the configuration:

.. START:code:1:0:53

.. code-block:: python

   bash
   rs485conf /dev/ttymxc1

.. END:code:1:0:53

The expected setting includes:


text
RS485 enabled:                true
Receive during sending data:  true
Full-duplex testing can be performed using:


.. START:code:1:0:55

.. code-block:: python

   bash
   linux-serial-test -s -e -f \
   -p /dev/ttymxc1 -b 115200 \
   --rs485 0 -o 10 -i 15 -W 2

.. END:code:1:0:55

Run the same command on both targets.

Both targets transmit and receive simultaneously.

At the end of the test, compare the TX and RX counts.

Important: Full-duplex operation requires suitable hardware connections with separate transmit and receive differential pairs. Enabling the software option alone does not convert a two-wire half-duplex physical connection into a full-duplex connection.

**Hardware-Level Debugging** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Tool	Purpose

.. START:table:1:0:58

.. csv-table::
   :header: "Multimeter", "Check supply voltage and continuity"

   "Oscilloscope", "Observe differential waveforms"
   "USB-to-RS485", "Test communication with a host"
   "Logic analyzer", "Inspect UART TX/RX signals"
   "Terminal software", "Send and receive serial data"
   "RS-485 cable", "Test the physical bus"

.. END:table:1:0:58

**Test Case HW-01: Power Supply Check** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Purpose: Verify the transceiver power supply.


Steps:

Power on the development board.
Identify the transceiver supply pins using the hardware manual.
Measure the supply voltage.
Compare the measured voltage with the transceiver datasheet.
Pass: Supply voltage is within the specified operating range.

Fail: Check the power rail and board connections.



**Test Case HW-02: A/B Connection Check** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Purpose: Verify differential bus wiring.

Steps:

Power off the system.
Check continuity of A and B.
Verify that A is connected to A and B to B.
Check for accidental shorts between the lines.
Pass: No wiring errors or unintended shorts.

**Test Case HW-03: Differential Waveform Check** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Purpose: Verify RS-485 signal transmission.

Steps:

Connect an oscilloscope using an appropriate differential measurement method.
Start serial data transmission.
Observe the A/B differential waveform.
Check the signal polarity and transitions.
Pass: The differential waveform is clean and meets the transceiver specifications.

Fail: Check termination, wiring, transceiver operation, and signal integrity.


**Test Case HW-04: Termination Check** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Purpose: Verify bus termination.

Steps:

Power off the equipment.
Isolate the bus from other connected circuits where necessary.
Measure resistance across A and B.
Verify that the two end terminations are appropriate for the cable.
With two 120 Ω termination resistors connected in parallel, the approximate resistance measured across the isolated bus is 60 Ω.

**Test Case HW-05: Communication Check** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Purpose: Verify physical-layer communication.

Steps:

Connect the PHYTEC board to a remote RS-485 device.
Configure the baud rate on both sides.
Enable RS-485 mode.
Transmit test data.
Verify the received data.
Pass: Received data matches transmitted data.


**Software-Level Debugging** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Checking the UART Device

.. START:code:1:0:65

.. code-block:: python

   bash
   ls -l /dev/ttymxc*
   
   //Verify that the expected UART device exists.
   
   //Checking Serial Configuration
   
   bash
   stty -F /dev/ttymxc1 -a
   
   //Verify:
   
   Baud rate.
   Data bits.
   Parity.
   Stop bits.
   Flow control. // 
   
   //Checking RS-485 Configuration
   
   bash
   rs485conf /dev/ttymxc1
   
   //Verify that RS-485 mode is enabled and the RTS configuration is correct.
   
   Checking Kernel Messages
   
   bash
   dmesg | grep -i uart
   Check for UART initialization and driver errors.
   
   //Testing Data Transmission
   bash
   echo test > /dev/ttymxc1
   
   //On the receiving target:
   
   bash
   cat /dev/ttymxc1

.. END:code:1:0:65

**Common Problems and Troubleshooting** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:1:0:67

.. csv-table::
   :header: "Problem", "Possible Cause", "Corrective Action"

   "No communication", "Incorrect jumper settings", "Verify JP3 and JP4"
   "UART device unavailable", "Incorrect device configuration", "Check device tree and UART driver"
   "No response", "Incorrect A/B wiring", "Verify connector wiring"
   "Corrupted data", "Baud-rate mismatch", "Configure identical baud rates"
   "Intermittent communication", "Missing termination", "Check bus termination"
   "Communication works only one way", "Incorrect direction configuration", "Check RS-485 ioctl settings"
   "CRC errors", "Signal noise or framing mismatch", "Check cable and serial configuration"
   "No RS-485 mode", "Unsupported driver or incorrect configuration", "Verify ioctl support"
   "Full-duplex test fails", "Hardware uses half-duplex wiring", "Verify physical connection type"

.. END:table:1:0:67

**PHYTEC BSP Reference Informatio** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

BSP: BSP-Yocto-Ampliphy-i.MX8MP-PD24.1.2

Platform: phyCORE-i.MX 8M Plus / phyBOARD-Pollux

Relevant BSP chapter: 7.2 – RS232/RS485

Important topics covered by the official documentation:

UART interface availability.
UART2 multiprotocol transceiver.
Connector X2.
JP3 and JP4 jumper configuration.
Linux RS-485 ioctl configuration.
Half-duplex communication.
Full-duplex communication.
linux-serial-test utility.
rs485conf utility.
Device tree reference.
Official documentation:

https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/pd24.1.2.html

Relevant device tree:

https://github.com/phytec/linux-phytec/blob/v6.6.21-phy1/arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts

14. Final Conclusion
RS-485 is an important communication interface for industrial and embedded applications.

It provides differential communication, high noise immunity, and support for multi-device networks.

The PHYTEC phyCORE-i.MX 8M Plus platform provides UART-based RS-485 functionality through the multiprotocol transceiver available on the phyBOARD-Pollux.

The PHYTEC PD24.1.2 BSP supports configuring RS-485 using Linux ioctl interfaces and provides utilities such as rs485conf and linux-serial-test for validation.

The following points are important when implementing RS-485:

Verify hardware jumper configuration.
Use the correct UART interface.
Configure RS-485 mode through ioctl.
Verify baud rate and serial framing.
Use appropriate differential cabling.
Provide correct termination.
Perform hardware and software validation.
RS-485 provides a reliable solution for industrial communication between embedded controllers and external devices.
