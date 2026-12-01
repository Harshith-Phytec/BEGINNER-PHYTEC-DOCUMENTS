.. START:section:0:0
.. _uart:

**UART**
========

**Introduction to UART**
------------------------

.. END:section:0:0

.. START:main_content:0:0
UART stands for Universal Asynchronous Receiver/Transmitter. It is a hardware communication interface used to exchange serial data between two devices. Serial communication sends data one bit at a time over a data line.

UART is asynchronous: there is no separate clock wire between the transmitter and receiver. Both sides must be configured with compatible communication parameters, especially baud rate and frame format.

.. END:main_content:0:0

.. START:table:0:0:0

.. csv-table:: **Main signals**
   :header: "Signal", "Direction / purpose", "Description"

   "TX", "Transmit output", "Carries serial data out of the device."
   "RX", "Receive input", "Receives serial data from the other device."
   "GND", "Reference", "Provides the common voltage reference for single-ended UART."

.. END:table:0:0:0

**Typical applications** 
~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:list:0:0:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Bootloader and Linux kernel console output during board bring-up", "Debug logs and command-line access through a serial terminal", "Communication with GPS, GSM, Bluetooth and industrial modules", "Point-to-point communication between microcontrollers, processors and host PCs"]}

- Bootloader and Linux kernel console output during board bring-up
- Debug logs and command-line access through a serial terminal
- Communication with GPS, GSM, Bluetooth and industrial modules
- Point-to-point communication between microcontrollers, processors and host PCs

.. END:list:0:0:2

.. START:table:0:0:3

.. csv-table:: **Advantages and limitations**
   :header: "Advantages", "Limitations"

   "Simple interface and low hardware cost", "Normally point-to-point rather than a multi-drop bus"
   "No separate clock signal", "Both endpoints must agree on baud rate and frame format"
   "Widely supported by SoCs and MCUs", "Single-ended UART is sensitive to ground and noise"
   "Useful for early boot and debugging", "Cable length and speed depend on electrical design"

.. END:table:0:0:3

**Full-duplex communication** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

UART can transmit and receive at the same time because TX and RX are separate signal lines. Connect the transmitter of each device to the receiver of the other device.
Device A TX  -------------------->  Device B RX
Device A RX  <--------------------  Device B TX
Device A GND --------------------   Device B GND

**Connection rule**   TX must connect to the other device's RX, RX to the other device's TX, and both devices must share a valid ground reference.

**How UART Communication Works** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Asynchronous timing** 

Because UART has no clock line, the receiver detects the start of a frame and uses its configured baud rate to sample the incoming bits. A baud-rate mismatch can cause incorrect sampling, garbage characters or framing errors.

.. START:table:0:0:5

.. csv-table::
   :header: "Common baud rate", "Approximate bit time"

   "9,600 bit/s", "104.17 µs"
   "19,200 bit/s", "52.08 µs"
   "38,400 bit/s", "26.04 µs"
   "57,600 bit/s", "17.36 µs"

.. END:table:0:0:5

**UART frame format** 
~~~~~~~~~~~~~~~~~~~~~~

A UART frame normally contains a start bit, data bits, an optional parity bit and one or more stop bits. A common configuration is 8 data bits, no parity and 1 stop bit (8-N-1). Data bits are normally transmitted least-significant bit (LSB) first.

.. START:table:0:0:7

.. csv-table::
   :header: "Field", "Typical value", "Purpose"

   "Idle", "HIGH", "Line remains at logic HIGH when no frame is being transmitted."
   "Start bit", "LOW, 1 bit time", "Indicates the beginning of a frame."
   "Data", "Usually 7 or 8 bits", "Carries the character or byte; LSB first."
   "Parity", "None / Even / Odd", "Optional simple error-detection bit."
   "Stop", "Usually 1 or 2 bits HIGH", "Marks the end of the frame and returns the line to idle."

.. END:table:0:0:7

**Example: 8-N-1** 
Idle HIGH | Start LOW | D0 D1 D2 D3 D4 D5 D6 D7 | Stop HIGH
For 8-N-1, each byte uses 10 bit times: one start bit, eight data bits and one stop bit. At 115200 bit/s, one bit takes approximately 8.68 microseconds.

.. START:list:0:0:9

.. LIST_META: {"type": "bullet", "head": "**Parity and common errors**", "items": ["Even parity: the total number of logic-1 bits, including the parity bit, is even.", "Odd parity: the total number of logic-1 bits, including the parity bit, is odd.", "Framing error: the expected stop-bit level is not detected.", "Parity error: the received parity does not match the configured parity.", "Overrun error: new data arrives before previously received data is removed from the receive buffer/FIFO.", "Configuration must match  Both endpoints should use the same baud rate, data-bit count, parity, stop-bit count and compatible flow-control settings."]}

.. container:: spx-list-head

    **Parity and common errors**

- Even parity: the total number of logic-1 bits, including the parity bit, is even.
- Odd parity: the total number of logic-1 bits, including the parity bit, is odd.
- Framing error: the expected stop-bit level is not detected.
- Parity error: the received parity does not match the configured parity.
- Overrun error: new data arrives before previously received data is removed from the receive buffer/FIFO.
- Configuration must match  Both endpoints should use the same baud rate, data-bit count, parity, stop-bit count and compatible flow-control settings.

.. END:list:0:0:9

**Electrical Interface and Safe Connections** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

UART describes the data framing, but the physical voltage interface must also be compatible. Common SoC-level UART signals use CMOS/TTL-style logic such as 1.8 V or 3.3 V. These logic-level signals are not the same as an RS-232 electrical interface.

.. START:table:0:0:11

.. csv-table:: **Logic levels**
   :header: "Term", "Meaning"

   "VOH", "Minimum output voltage guaranteed to represent logic HIGH."
   "VOL", "Maximum output voltage guaranteed to represent logic LOW."
   "VIH", "Minimum input voltage recognized as logic HIGH."
   "VIL", "Maximum input voltage recognized as logic LOW."

.. END:table:0:0:11

The exact limits must be taken from the transmitter and receiver datasheets. A voltage between the receiver's VIL and VIH limits is not guaranteed to be interpreted reliably.

**Voltage compatibility**

Identify the SoM UART I/O voltage (for example, 1.8 V or 3.3 V) from the board documentation.
Check the external device's TX output voltage before connecting it to the SoM RX input.
Use a suitable level shifter when voltage domains are incompatible.
Do not assume a SoC pin is 5 V tolerant. Check the absolute maximum ratings.

**Electrical safety**   Never connect an RS-232 ± voltage signal directly to a 1.8 V or 3.3 V SoC UART pin. Use the correct RS-232 transceiver. A USB-to-TTL UART adapter and an RS-232 adapter are not interchangeable.

**Ground, idle state and pull-ups** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ingle-ended UART measures the signal voltage relative to ground. A common ground is therefore required. The idle state of a conventional UART TX line is logic HIGH. An RX input that is left floating may pick up noise and appear to receive false start bits.

Verify GND continuity between the SoM, carrier board and external adapter.
Check TX and RX idle voltage against the relevant I/O domain.
Use an RX pull-up only where required by the design; confirm its value and rail from the schematic.

**Signal integrity and protection** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Long traces, cables, capacitive loading, poor return paths and switching noise can degrade UART waveforms. Series resistors, pull-ups and TVS/ESD devices may be used depending on the board design.
    • Keep UART routing reasonably short and provide a continuous ground return path.
    • Avoid routing close to noisy switching power components where practical.
    • Use ESD protection on signals exposed at external connectors, selected for the signal voltage and data rate.
    • Check series resistors and protection components against the schematic; do not add or remove components without design review.

**SoM and carrier-board signal path** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

SoC UART peripheral
   -> SoC pin / IOMUX
   -> SoM PCB trace and any fitted components
   -> SoM connector
   -> Carrier-board routing / protection / level shifting
   -> External connector or device


When diagnosing a failure, isolate each section of this path rather than assuming the UART peripheral itself is defective.

**UART Inside the SoC** 
~~~~~~~~~~~~~~~~~~~~~~~~

Main internal blocks

.. START:table:0:0:16

.. csv-table::
   :header: "Block", "Function"

   "Control registers", "Configure baud rate, data format, enable bits and flow control."
   "Status registers", "Report data availability, FIFO state and error conditions."
   "TX FIFO and shift register", "Buffer outgoing bytes and serialize them onto TX."
   "RX sampling logic and shift register", "Detect the start bit, sample incoming bits and reconstruct bytes."
   "RX FIFO", "Buffer received bytes until software reads them."
   "Clock / baud generator", "Creates the timing used to transmit and sample bits."
   "Interrupt / DMA logic", "Notifies the CPU or transfers data with reduced CPU involvement."

.. END:table:0:0:16

**Transmit and receive data flow** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Transmit: Application -> TTY driver -> UART TX FIFO -> Shift register -> TX pin
Receive:   RX pin -> Sampling logic -> RX shift register -> RX FIFO -> TTY driver -> Application

**Pin multiplexing (IOMUX / pinctrl)** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Many SoC pins are multiplexed and can serve different functions such as UART, GPIO, I²C, SPI or PWM. Device Tree pinctrl configuration selects the UART function and configures relevant pad settings. A UART device may be registered in Linux while the physical pins are still incorrectly muxed.

 **Interrupts and DMA**
~~~~~~~~~~~~~~~~~~~~~~~

UART hardware may generate interrupts when data is received, a transmit FIFO reaches a threshold, or an error occurs. Some controllers also support DMA for moving data between the UART and memory. Exact interrupt behavior depends on the SoC UART controller and driver.


**Linux / Yocto Software Configuration** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Confirm the Linux device node** 

First identify the UART device nodes present on the target. The naming convention depends on the SoC and serial driver.

.. START:code:0:0:18

.. code-block:: python

   ls -l /dev/tty*
   ls -l /dev/ttymxc*

.. END:code:0:0:18

**Do not assume the port number**  The console UART, external UART connector and internal SoM UART may map to different device nodes. Use the board schematic, BSP documentation and kernel log to identify the correct port.

**Review Device Tree configuration** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A simplified example for an i.MX-style UART node is shown below. The actual node label, compatible string, pinctrl group and properties must match the target SoC and BSP.

.. START:code:0:0:20

.. code-block:: python

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };

.. END:code:0:0:20

.. START:list:0:0:21

.. LIST_META: {"type": "bullet", "head": "**Check the following:**", "items": ["The UART node is enabled with status = \"okay\".", "The correct pinctrl group is assigned.", "The TX and RX pads are muxed to the UART function.", "No other peripheral claims the same pins.", "Required clocks, power domains and interrupts are correctly described by the SoC include files."]}

.. container:: spx-list-head

    **Check the following:**

- The UART node is enabled with status = "okay".
- The correct pinctrl group is assigned.
- The TX and RX pads are muxed to the UART function.
- No other peripheral claims the same pins.
- Required clocks, power domains and interrupts are correctly described by the SoC include files.

.. END:list:0:0:21

**Configure the terminal parameters** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

stty -F /dev/ttymxc1 115200 cs8 -cstopb -parenb

This example configures 115200 baud, 8 data bits, no parity and one stop bit. Replace the device node and parameters for the actual board and test.

**Basic userspace tools** 
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:23

.. csv-table::
   :header: "Tool", "Typical use"

   "microcom", "Open a serial port and interactively send/receive characters."
   "minicom", "Terminal application for serial communication."
   "stty", "Read or configure terminal/serial line settings."
   "cat", "Simple receive test when data is expected on a port."
   "echo", "Send a short test string to a configured device node."

.. END:table:0:0:23

.. START:code:0:0:24

.. code-block:: python

   microcom -s 115200 /dev/ttymxc1

.. END:code:0:0:24

**Console warning**  Do not run a receive or loopback test on the active Linux console without understanding its use. The console may be occupied by getty, boot messages or a login shell. Select a free UART port for functional testing.

**Hardware Test Procedure** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Perform hardware checks in a controlled order. Record the board revision, SoM part number, UART port, adapter type and voltage domain before testing.

.. START:table:0:0:26

.. csv-table::
   :header: "Equipment", "Purpose"

   "Digital multimeter", "Continuity, ground and DC voltage checks."
   "USB-to-TTL UART adapter", "Connect the board UART to a host PC."
   "Jumper wire", "Create a temporary TX-to-RX loopback."
   "Logic analyzer", "Decode digital UART frames and bit timing."
   "Oscilloscope", "Inspect analog voltage levels, edges, ringing and noise."

.. END:table:0:0:26

**HW-01: Wiring and continuity** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Board power should be OFF before continuity measurements.

.. START:list:0:0:28

.. LIST_META: {"type": "bullet", "head": "", "items": ["Identify TX, RX and GND pins using the board schematic or connector pinout.", "Measure continuity from the SoM TX path to the external connector TX output path.", "Measure continuity from the external connector RX input path to the SoM RX path.", "Verify common ground between the SoM and carrier/external interface.", "Expected result: no open connections or unintended shorts. Remember that signal direction at the external device is TX-to-RX."]}

- Identify TX, RX and GND pins using the board schematic or connector pinout.
- Measure continuity from the SoM TX path to the external connector TX output path.
- Measure continuity from the external connector RX input path to the SoM RX path.
- Verify common ground between the SoM and carrier/external interface.
- Expected result: no open connections or unintended shorts. Remember that signal direction at the external device is TX-to-RX.

.. END:list:0:0:28

**Idle voltage check**

.. START:list:0:0:30

.. LIST_META: {"type": "bullet", "head": "", "items": ["Power the board and leave the UART idle.", "Set the multimeter to DC voltage.", "Measure TX relative to GND, then RX relative to GND.", "Compare the readings with the board's specified I/O voltage and datasheet limits.", "Expected result: the idle line is at a valid logic HIGH for the selected interface. Investigate a line stuck LOW, floating or above the permitted input voltage before connecting external equipment."]}

- Power the board and leave the UART idle.
- Set the multimeter to DC voltage.
- Measure TX relative to GND, then RX relative to GND.
- Compare the readings with the board's specified I/O voltage and datasheet limits.
- Expected result: the idle line is at a valid logic HIGH for the selected interface. Investigate a line stuck LOW, floating or above the permitted input voltage before connecting external equipment.

.. END:list:0:0:30

**HW-03: SoM-side loopback**

.. START:list:0:0:32

.. LIST_META: {"type": "bullet", "head": "**Caution  Only perform a loopback on pins explicitly identified as the UART TX and RX pins. Avoid shorting adjacent pins, power rails or ground. Use ESD-safe handling.**", "items": ["Power off if required to safely fit the jumper; connect the selected SoM UART TX pin to its RX pin.", "Power up and open the corresponding Linux UART device, for example:", "microcom -s 115200 /dev/ttymxc1", "Type a short string such as UART_TEST_123 and check whether it is echoed.", "Exit microcom using the documented exit key sequence for the installed version.", "Expected result: transmitted characters are received unchanged. A successful test validates the selected UART path up to the loopback point; it does not by itself prove the carrier connector path."]}

.. container:: spx-list-head

    **Caution  Only perform a loopback on pins explicitly identified as the UART TX and RX pins. Avoid shorting adjacent pins, power rails or ground. Use ESD-safe handling.**

- Power off if required to safely fit the jumper; connect the selected SoM UART TX pin to its RX pin.
- Power up and open the corresponding Linux UART device, for example:
- microcom -s 115200 /dev/ttymxc1
- Type a short string such as UART_TEST_123 and check whether it is echoed.
- Exit microcom using the documented exit key sequence for the installed version.
- Expected result: transmitted characters are received unchanged. A successful test validates the selected UART path up to the loopback point; it does not by itself prove the carrier connector path.

.. END:list:0:0:32

**HW-04: Carrier connector loopback**

.. START:list:0:0:34

.. LIST_META: {"type": "bullet", "head": "", "items": ["Remove the SoM-side jumper.", "At the carrier connector, loop the board's UART TX output to its UART RX input, following the connector pinout.", "Open the matching UART device and transmit a known string.", "Confirm that all characters are returned without corruption.", "Expected result: the signal path through the carrier routing and any fitted components is functional. If the test fails but SoM loopback passed, inspect connector mapping, level shifter direction, protection devices and PCB continuity."]}

- Remove the SoM-side jumper.
- At the carrier connector, loop the board's UART TX output to its UART RX input, following the connector pinout.
- Open the matching UART device and transmit a known string.
- Confirm that all characters are returned without corruption.
- Expected result: the signal path through the carrier routing and any fitted components is functional. If the test fails but SoM loopback passed, inspect connector mapping, level shifter direction, protection devices and PCB continuity.

.. END:list:0:0:34

**Software Test Procedure** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

SW-01: Device enumeration and driver check

.. START:code:0:0:36

.. code-block:: python

   ls -l /dev/ttymxc*
   dmesg | grep -i -E 'uart|serial|ttymxc'

.. END:code:0:0:36

Expected result: the intended device node exists and the kernel log shows successful controller/driver initialization without relevant errors.

**SW-02: Configure line settings**

.. START:code:0:0:38

.. code-block:: python

   stty -F /dev/ttymxc1 115200 cs8 -parenb -cstopb
   //Use the same settings on the host adapter. For a full check, read the configured settings with:
   stty -F /dev/ttymxc1 -a

.. END:code:0:0:38

**SW-03: Board-to-host and host-to-board** 

Connect a USB-to-TTL adapter with TX/RX crossed and GND shared. Ensure the adapter's logic voltage is compatible with the board.

.. START:list:0:0:40

.. LIST_META: {"type": "bullet", "head": "", "items": ["On the host, identify the adapter device:", "dmesg | tail", "ls -l /dev/ttyUSB* /dev/ttyACM*", "Open the host serial port in a terminal program at the agreed settings.", "Send a known string from the board or host and verify that the other side receives exactly the same bytes.", "Expected result: both directions work independently. Test TX and RX separately if only one direction fails."]}

- On the host, identify the adapter device:
- dmesg | tail
- ls -l /dev/ttyUSB* /dev/ttyACM*
- Open the host serial port in a terminal program at the agreed settings.
- Send a known string from the board or host and verify that the other side receives exactly the same bytes.
- Expected result: both directions work independently. Test TX and RX separately if only one direction fails.

.. END:list:0:0:40

**SW-04: Flow control** 
UART may support hardware flow control (RTS/CTS) or software flow control (XON/XOFF). Enable flow control only when both endpoints and the board wiring support it. If flow control is enabled at one end but not the other, communication may stop or become intermittent.

**SW-05: Interrupt observation** 

cat /proc/interrupts
Identify the UART interrupt line using the kernel log and platform documentation, then compare the interrupt count before and during receive/transmit activity. Interrupt counters and behavior depend on the driver, FIFO configuration and whether polling or DMA is used; a counter that does not change is not by itself proof of a fault.

**SW-06: Baud-rate mismatch recovery**
 
Temporarily configure the two endpoints to different baud rates and observe that the received data becomes unreadable or invalid. Restore matching settings and verify communication resumes without rebooting. Do not leave the production console at an incorrect baud rate.

**Optional Python test** 
Where pySerial is installed on the host, a short script can send and receive test data. Select the correct host device and ensure no other terminal program owns it.
import serial

ser = serial.Serial("/dev/ttyUSB0", 115200, timeout=1)
ser.write(b"UART_TEST\r\n")
received = ser.readline()
print(received)
ser.close()
Troubleshooting

**Troubleshooting Guide** 
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:0:0:43

.. csv-table::
   :header: "Symptom", "Possible causes", "Checks / actions"

   "No data in either direction", "Baud or frame mismatch, noise, wrong voltage level", "Confirm pinout, device node, Device Tree and ground."
   "Garbled characters", "Baud or frame mismatch, noise, wrong voltage level", "Match baud/8-N-1 settings; inspect waveform and voltage domain."
   "TX works, RX fails", "RX path open, wrong connector pin, floating RX, damaged input", "Check continuity, idle level, pull-up design and RX waveform."
   "RX works, TX fails", "TX path open, wrong mux, output pin damaged", "Probe TX at SoM and connector; review pinctrl and routing."
   "Intermittent communication", "Poor ground, cable too long, noise, weak connection", "Check ground, connector, cable, routing and scope waveform."
   "Works at low baud only", "Signal integrity, loading, clock error or marginal hardware", "Measure bit time and edges; reduce loading and verify clock configuration."
   "No device node", "UART disabled or driver/probe failure", "Check Device Tree, kernel config, dmesg and platform support."
   "SoC pin stuck HIGH/LOW", "Short, wrong mux, external contention or possible damage", "Disconnect external device and measure the isolated signal path."

.. END:table:0:0:43
