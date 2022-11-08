# PNC Error Codes

The PNC bench reports error codes in the form of 4 hexadecimal digits, e.g.- `220E`.  The first byte of the error code indicates the mode the bench was in at the time of the error.  The second byte is the most important, indicating the actual error.  The mode and error codes are listed separately below.

## Modes

The codes for the first byte (two digits) are:

| Code | Operating Mode or Source |
|:----:|--------------------------|
| 20 | Initialization / Boot |
| 21 | Standby
| 22 | Shutdown
| 23 | Ready or Ready/Warmup
| 24 | Measurement
| 25 | Firmware Update
| 26 | Error mode
| 27 | UI (AK interface)
| 6x | Disc Sensor errors

## Error Codes

The error codes are grouped into categories:

### 00..01 - Peripheral On/Off

These errors cover a range of peripherals and indicate when they were not able to be turned on or off as required.

| Code | Summary | Details |
|:----:|---------|---------|
| 00 | Failed to turn peripheral off | One or more peripherals (heater, chiller, pumps, ET/Case fan, Disc Sensor) was unable to be turned off properly.
| 01 | Failed to turn peripheral on | One or more peripherals (heater, chiller, pumps, ET/Case fan, Disc Sensor) was unable to be turned on or set properly, or during a zeroing the Disc Sensor wasn't responding to a request to zero itself.

### 02..09 - Fresh Air Pump

The variable speed pump is PWM controlled by a firmware control loop that adjusts the pulse width to acheive a desired flow rate as measured by a related mass flow sensor.

| Code | Summary | Details |
|:----:|---------|---------|
| 02 | Adjustment error | The pump flow was being adjusted, but was still unable to be fully controlled and stabilized to within the required flow range in time.
| 03 | Control timeout | The pump control could not reach the target flow within the required time.
| 04 | Control stability | The pump flow had been controlled, but then the flow momentarily went outside of the allowed band around the target flow value.
| 05 | Invalid value | The flow sensor used to regulate the pump was not providing a valid measurement.
| 06 | General error | Unspecified control error
| 07 | Not initialized | The pump control loop was not initialized, so it was unable to control the pump.  This is a firmware error, and should not happen in a production unit.
| 08 | Turn off failed | Not used.  See error code 00.
| 09 | PWM setting failed | Not used.  See error code 01.

### 0A..11 - Measured Gas Pump

The variable speed pump is PWM controlled by a firmware control loop that adjusts the pulse width to acheive a desired flow rate as measured by a related mass flow sensor.

| Code | Summary | Details |
|:----:|---------|---------|
| 0A | Adjustment error | The pump flow was being adjusted, but was still unable to be fully controlled and stabilized to within the required flow range in time.
| 0B | Control timeout | The pump control could not reach the target flow within the required time.
| 0C | Control stability | The pump flow had been controlled, but then the flow momentarily went outside of the allowed band around the target flow value.
| 0D | Invalid value | The flow sensor used to regulate the pump was not providing a valid measurement.
| 0E | General error | Unspecified control error
| 0F | Not initialized | The pump control loop was not initialized, so it was unable to control the pump.  This is a firmware error, and should not happen in a production unit.
| 10 | Turn off failed | Not used.  See error code 00.
| 11 | PWM setting failed | Not used.  See error code 01.

### 12..18 - Evap Tube Heater

The evaporation tube heater ensures that any moisture in the sample gas is in a vaporized state when it enters the sample chamber.  The temperature is controlled by a firmware control loop that turns the heater on and off based on feedback from a temperature sensor.

| Code | Summary | Details |
|:----:|---------|---------|
| 12 | Adjustment error | The Evap Tube temperature was being adjusted, but was still unable to be fully controlled and stabilized to within the required temperature range in time.
| 13 | Control timeout | The target Evap Tube temperature could not be reached within the required time.
| 14 | Control stability | The Evap Tube temperature had been controlled, but then the temperature momentarily went outside of the allowed band around the target temperature.
| 15 | Invalid value | The temperature sensor circuit was not providing a valid measurement, so the heater control was unable to operate correctly.
| 16 | General error | Unspecified control error
| 17 | Not initialized | The heater firmware control loop was not initialized, so it was unable to control the temperature.  This is a firmware error, and should not happen in a production unit.
| 18 | Turn off failed | Not used.  See error code 00.

### 19..1F - Peltier Chiller

The Peltier chiller is kept at a cold temperature in order to dry the incoming fresh air by creating and collecting condensate.  The temperature is controlled by a firmware control loop governed by a temperature sensor in the chiller.

| Code | Summary | Details |
|:----:|---------|---------|
| 19 | Adjustment error | The chiller temperature was being adjusted, but was still unable to be fully controlled and stabilized to within the required temperature range in time.
| 1A | Control timeout | The target chiller temperature could not be reached within the required time.
| 1B | Control stability | The chiller temperature had been controlled, but then the temperature momentarily went outside of the allowed band around the target temperature.
| 1C | Invalid value | The temperature sensor circuit was not providing a valid measurement, so the chiller control was unable to operate correctly.
| 1D | General error | Unspecified control error
| 1E | Not initialized | The chiller firmware control loop was not initialized, so it was unable to control the temperature.  This is a firmware error, and should not happen in a production unit.
| 1F | Turn off failed | Not used.  See error code 00.

### 20..21 - Pressure Sensors

There are two absolute pressure sensors, one in the fresh air flow path from air inlet to the probe tip, and the other in the measured gas flow path that runs back from the probe tip through the PN measuring chamber and out the outlet.  Both sensors are checked during the boot up process to check if their pressures are within the expected range of pressures for the altitudes the instrument is designed for.

Note that this check only occurs during boot.  It is expected that the probe is attached and that the air inlet and sample exhaust outlet is not blocked during boot, so the sensors are subject to normal atmospheric pressure.

| Code | Summary | Details |
|:----:|---------|---------|
| 20 | Fresh air pressure out of range | The pressure reading during boot outside of the allowed 600 to 1200 mbar range.
| 21 | Measured gas pressure out of range | The pressure reading during boot outside of the allowed 600 to 1200 mbar range.

### 22..24 - Measured Gas Flow

A digital massflow sensor is used to measure the flow created by the associated pump.  The flow rates are reported in standard L/min, flow corrected to the STP (standard temperature and pressure).  The following errors indicate problems with the sensor or pump.

| Code | Summary | Details |
|:----:|---------|---------|
| 22 | Invalid value | Set any time the flow sensor was not communicating, or was returning invalid values such as NAN (not a number).
| | |This error may also be triggered during boot if the flow was reading zero when the valves were set to pump the same volume of air through the fresh air and measured gas paths, because the lack of a flow reading prevented the calculation of a correction factor to precisely match the two flow readings for better dilution factor results.
| | | This error may also be set during Rinsing if the measured gas flow exceeded the fresh air flow, indicating that the proper flow conditions for rinsing were not met.
| 23 | Flow value out of range | Not used.
| 24 | Flow not zero | Set during boot if the flow is not zero (+/- 0.015 standard L/min) when the pumps were turned off for the zero flow test.
| | | Similar to the boot test, this error may also be set at the beginning of a leak test when the pumps are turned off yet the flow sensor reads higher than 0.01 sL/min.

### 25..27 - Fresh Air Flow

A digital massflow sensor is used to measure the flow created by the associated pump.  The flow rates are reported in standard L/min, flow corrected to the STP (standard temperature and pressure).  The following errors indicate problems with the sensor or pump.

| Code | Summary | Details |
|:----:|---------|---------|
| 25 | Invalid value | Set any time the flow sensor was not communicating, or was returning invalid values such as NAN (not a number).
| 26 | Flow value out of range | Not used.
| 27 | Flow not zero | Set during boot if the flow is not zero (+/- 0.015 standard L/min) when the pumps were turned off for the zero flow test.
| | | Similar to the boot test, this error may also be set at the beginning of a leak test when the pumps are turned off yet the flow sensor reads higher than 0.01 sL/min.

### 28 - Dilution Factor

At the end of the Zeroing operation, the bench performs a HEPA filter test and prepares the system for the normal Measurement mode by configuring the flow controls for measurement.  During this test, the resulting dilution factor is checked and if it is out of range the following error will be generated:

| Code | Summary | Details |
|:----:|---------|---------|
| 28 | Dilution factor out of range | During the Zeroing HEPA filter test and measurement preparation phase, the dilution factor was outside the allowed range: 3 to 6 for NMI, or 0.1 to 3 for PTB.

### 29 - Adjustment Factor

The two flow sensors are calibrated in the factory, but there can always be some drift over time.  It is important that the two sensors be well matched in order to provide accurate measurement and control of the dulution factor since it is based on the ratio of the fresh air and measured gas flows.

For this reason, an adjustment is made during the boot process.  Two valves are actuated to cause the flow to bypass the probe and hose and flow directly from the fresh air path to the measured gas path.  This ensures that the actual flow is the same.  The fresh air pump is turned on and the flow is brought to 0.75 sL/min.  Once the flow is stabilized, a long term average is taken for both flow sensors.  An adjustment factor is recorded to provide a correction in later measurements to make the flow readings equivalent.  The adjustment factor is the ratio of the two flow values when the actual flow should have been equal.

The flow readings are expected to be reasonably close to each other, as indicated by the calculated adjustment factor being close to 1.0.  If the adjustment factor is too far from 1.0 then that would indicate a problem with the sensors, sensor calibration, pumps or plumbing of the system.

| Code | Summary | Details |
|:----:|---------|---------|
| 29 | Adjustment factor out of range | The ratio of the flow sensor readings with equal actual flow was outside of the 0.9 to 1.1 range.

### 2A..2B - Leak Test

The original Testo leak test was controlled by the bench.  This had some problems and went through a couple revisions before being replaced by a new "manual" leak test where the master controller has control of the decisions about when and whether the leak test passes or not, and the bench just acts as a slave to start and terminate the test by command.

The original automatic Testo leak test is still available through the original AK command, but has been deprecated.

| Code | Summary | Details |
|:----:|---------|---------|
| 2A | System already tight | **Applies only to the deprecated original Testo leak test.**  This indicates that at the start of the leak test, before the pumps were turned on, the vacuum and flow conditions for passing the test were already met.  This would log an error, yet pass the test (in later versions of the firmware).  With the newer master controller controlled leak test, the test would continue (and likely pass) without setting this error.
| 2B | Leak test timed out | **Applies only to the deprecated original Testo leak test.**  For the original test, this indicated that the leak test ran for 120 seconds after the main part of the test started, and the pass conditions (vacuums over 200 mbars, flow < 0.04 sL/min) still had not been met.  For the newer master controller controlled leak test, the timeout and test failure is reported by the master controller and new leak test API, not by the bench and its error codes.

### 2C..33 - Firmware Updates

The firmware update process is the primary difference between the Testo NXP and Opus Nordic firmware versions.  Different AK commands are used, but as much as possible the same errors were used.

Since so much of the firmware update process relies on the transfer of the firmware image and command files from the host, many of the errors that might occur are communicated through the AK error codes in the responses to individual messages.  In some cases there may be both an AK error and a logged bench error as listed below.

| Code | Summary | Details |
|:----:|---------|---------|
| 2C | Error entering the update mode | The host starts the update process with a request to enter the update mode (SUPx or RPWR commands).  This is only allowed when the bench is in certain modes and also requires that security be unlocked and that the calibration switch mode is active.  This error will be generated if any of these conditions are not met.  The bench modes that allow an update to be started are: Ready (including during warmup), Standby, Service (including Leak Test Required), Error, Shutdown.  In other words, an update request will be refused during Boot, Leak Test or Measurement modes, or if an update is already underway.
| 2D | Update command invalid | **Testo code only.** The Testo update process sends an SUPD command to start the update process.  This error indicates an invalid parameter in the command.  The Opus Nordic process uses file system commands and any invalid parameters are reported through the AK error system.
| 2E | Update packet invalid | The update files are transfered a packet at a time.  Each packet contains parameters to specify the file type, offset address of the packet and the packet data.  This error is set if any of the parameters is invalid.  The host may retry the packet transmission.
| 2F | Invalid state | A firmware update file packet was received and refused because the bench was not in an update mode.
| 30 | Invalid length | The length or offset of a file packet was invalid because it would place the data outside of the indicated size of the whole update file.
| 31 | Invalid Data Checksum | The SHA-256 hash of the received update file doesn't match the expected checksum.
| 32 | Update File Write Failed | Writing the firmware update file to the file memory in the bench failed.
| 33 | Update FW Type Check Failed | Each firmware update file has a type identifier that is checked to make sure it matches the hardware (circuit board) that it will be installed on, and that it is the right type (e.g.- LR vs. NLR code for the module controller board).

### 34..3D - AK Communication

These errors were used more in early Testo NXP code, but these have been largely abandoned in favor of using the more standard (and more efficient) AK error codes in the message response instead.  Only the buffer overflow error is still in use.  See the AK error code list in the AK protocol API documents.

| Code | Summary |
|:----:|---------|
| 34 | AK CRC Error
| 35 | Unknown AK command
| 36 | AK command not currently allowed
| 37 | AK command exec error
| 38 | AK command forwarding error
| 39 | AK command syntax error
| 3A | AK command channel error
| 3B | AK command buffer overrun
| 3C | AK command general error
| 3D | AK command decode error

### 3E - Adjustment Checksum

| Code | Summary | Details |
|:----:|---------|---------|
| 3E | Adjustment data checksum | Each group of adjustment/calibration data (e.g.- flow adjustment data, PN adjustments) stored in non-volatile memory is protected by a separate checksum.  This error indicates that at least one area was found with a mismatched checksum, indicating that the data hasn't been set yet, or has been corrupted.

### 3F..45 - Press/Temp Sensors

| Code | Summary | Details |
|:----:|---------|---------|
| 3F | Pressure Diff | During initialization (boot) the two pressure sensors (fresh air path and measured gas path) are assumed to both be reading atmospheric pressure.  This error will be set if the difference between the two sensors exceeds 10 mbar (hPa).
| 40 | NTC 10K out of range | The Peltier chiller reference junction temperature and PCB temperature is sensed by a 10K thermistor.  This error is set during boot if the resistance is outside of the range of 2.253K to 79.6K (equivalent to -15 to +60℃).  This most likely indicates a failed sensor or connection.
| 41 | NTC 5K out of range | The ambient temperature is sensed by a 5K thermistor.  This error is set during boot if the resistance is outside of the range of 1.8K to 36.486K (equivalent to -15 to +50℃).  This most likely indicates a failed sensor or connection.
| 42 | PT1000 out of range | The evaporation tube temperature is sensed by a PT1000 RTD device.  This error is set during boot if the resistance is outside of the range of 940 to 2013 ohms (equivalent to -15 to +270℃).  This most likely indicates a failed sensor or connection.
| 43 | Humidity out of range | At boot, the humidity sensor was reporting a relative humidity outside of the range of 0 to 90%, or an invalid value.
| 44 | Humidity temp out of range | The humidity sensor has its own internal temperature sensor for use in the relative humidity calculations and temperature corrections.  This error indicates that the humidity sensor was reporting a temperature outside the range of -10 to +60℃, or an invalid value.
| 45 | Temp difference too high | The humidity sensor's reported temperature is compare to the separate ambient temperature sensor.  This error is set if the difference exceeds 18℃.

### 46..4B - Fans

There are three fans in the bench:

- Evaporation Tube / Case Fan - A larger fan with 3 speed settings
- Gas Chiller Fan - Small on/off fan for cooling the Peltier heat exchanger
- Disc Sensor Fan - Small on/off fan for cooling the Disc Sensor assembly

All of the fans have a tachometer signal for checking that they are running properly.  If the speeds go outside of the ranges below when they are supposed to be running, an error is set.  Note that the Testo NXP code incorrectly calculates the RPM (about 70% lower than actual), so it has lower ranges.  The Opus Nordic firmware correctly calculates the RPMs.

A low RPM may indicate that the fan is failing or something is interfering with the fan blades.  An excessive speed may indicate that the air flow path is blocked.

| Fan | Setting | Testo NXP RPMs | Opus Nordic RPMs |
|-----|:-------:|:--------------:|:----------------:|
| Chiller | On | 2500 to 5200 | 3550 to 7450 |
| Disc    | On | 2500 to 5200 | 3550 to 7450 |
| Evap Tube | Low  | 2000 to 5500 | 2800 to 8300 |
|           | Med  | 3000 to 5500 | 4200 to 8300 |
|           | High | 3500 to 5500 | 5000 to 8300 |

| Code | Summary | Details |
|:----:|---------|---------|
| 46 | Disc Fan not running | RPM outside of allowed range when control is on
| 47 | Disc Fan control | The fan was running when the control was turned off
| 48 | Chiller Fan not running | RPM outside of allowed range when control is on
| 49 | Chiller Fan control | The fan was running when the control was turned off
| 4A | Evap Tube Fan not running | RPM outside of allowed range when control is on
| 4B | Evap Tube control | The fan was running when the control was turned off

### 4C..4E - Real Time Clock

The bench keeps the time for the PNC module with a Real Time Clock chip and a coin cell battery on the module controller board.  The chip differs between the Testo NXP and Opus Nordic boards.  Because of this, error code 4C doesn't apply to the Nordic board, but it adds error code 64.

| Code | Summary | Details |
|:----:|---------|---------|
| 4C | RTC voltage low | On the Testo NXP board, this indicates that the battery supply voltage to the RTC clock chip is low.  The battery should be replaced or the clock may lose its time setting.
| 4D | RTC set time fault | The local command to set the time was sent, but there was an error.  The time may be incorrect.
| 4E | RTC get time fault | Reading the time from the RTC chip failed, or it returned an invalid time.
| 64 | RTC time questionable | **(Nordic module controller board only)**  This error is set if the Real Time Clock chip has lost power at any time since the time was last set.  This can occur if the battery was removed for too long, if the battery is low, or if the time has not been set since a new battery was installed.  The time reported by the RTC when this error is set may not be reliable.  Setting the time will clear the RTC bit flag that sets this error.

### 4F..50 - FW Integrity

| Code | Summary | Details |
|:----:|---------|---------|
| 4F | Bootloader integrity | This indicates that the calculated bootloader SHA-256 hash does not match the expected value.
| 50 | Application integrity | This indicates that the calculated application SHA-256 hash does not match the expected value.

> On the Nordic module controller, the bootloader checks the application hash on boot.  If the application SHA-256 isn't correct, then the application will not start.

### 51..52 - AES Encryption

NOT USED

### 53..55 - Temperatures

| Code | Summary | Details |
|:----:|---------|---------|
| 53 | Operating temp out of range | Set if the ambient temperature is outside of the operating range of 0 to 50℃
| 54 | Evap Tube temp control | This error is set if the evaporation tube temperature control is active, but the temperature control is not able to be maintained.  This could indicate that the temperature is either too low or too high, or too unstable.
| 55 | Chiller temp control | This error is set if the Peltier chiller temperature control is active, but the temperature control is not able to be maintained.  This could indicate that the temperature is either too low or too high, or too unstable.

### 56..64 - Miscellaneous

| Code | Summary | Details |
|:----:|---------|---------|
| 56 | PN Sensor State | This error is set if the Disc Sensor (particle sensor) is in the wrong state for the conditions.  When the bench is Zeroing, the Disc Sensor should be in the Ready or Measure states.  When the bench is in Measurement mode, the Disc Sensor should be in the Measure state.
| 57 | PN Sensor not responding | The Disc Sensor is not responding to local serial communications from the module controller board.
| 58 | PN Sensor Error | The Disc Sensor is in its own Error state.  See the Disc Sensor errors for more details.
| 59 | PN Sensor not Zeroed | The Disc Sensor was not able to perform its own zeroing function, or the zeroing failed.
| 5A | PN Sensor No Corona Voltage | The Disc Sensor was unable to activate its corona voltage generation circuit.
| 5B | Water in WAG | The WAG condensate trap is full and needs to be emptied.
| 5C | PN Comm CRC Error | Each measurement value in the Disc Sensor response to the AMES command from the module controler board has its own 8 bit CRC.  This error indicates that one or more of the values had a CRC error, indicating possible data corruption.
| 5D | Not used | The bench used to store when the last successful leak test was performed.  This indicated that reading that data failed.  This function is now take care of by the Opus master controller board.
| 5E | Not used | The bench used to store when the last successful leak test was performed.  This indicated that writing that data failed.  This function is now take care of by the Opus master controller board.
| 5F | Max Acquire cycle time exceeded | The acquisition of each type of sensor data is managed by an acquisition task loop, with each sensor read at different times and rates.  Sometimes the period between measurements gets stretched due to other time consuming operations.  This error indicates that one of the periods exceeded the desired maximum time for that sensor.
| 60 | Max Control cycle time exceeded | Similar to the sensor acquisition loop, a control task manages four different control functions, the two flows controlled by the pumps, the evaporation tube heater temperature, and the Peltier chiller temperature.  Each of these operates on a different time period that may get stretched when the processor is busy with other time consuming operations.  This error indicates that one of the periods exceeded the desired maximum time for that control.
| 61 | Eventlogger is full | The event logger maintains a timestamped log of relevant historical events such as calibration/adjustment dates, when the RTC clock is set or changed, when new firmware is installed, etc.  Unlike the error log which acts like a FIFO (first in, first out) buffer to keep the last N errors, the event logger may eventually become full and be unable to accept any more entries.  When this happens the log must be cleared by factory or service personnel.
| 62 | Eventlogger hash error | The event logger integrity is checked by comparing a calculated checksum to the stored checksum.  This error indicates that the checksum test failed, so the event logger data may be corrupted.
| 63 | Zero Drift Test failed | Set if a zero drift test was performed during the zeroing before a measurement and the zero drift test failed.
| 64 | RTC time questionable | **(Nordic module controller board only)**  This error is set if the Real Time Clock chip has lost power at any time since the time was last set.  This can occur if the battery was removed for too long, if the battery is low, or if the time has not been set since a new battery was installed.  The time reported by the RTC when this error is set may not be reliable.  Setting the time will clear the RTC bit flag that sets this error.

### 96..CB - Disc Sensor Errors

This section includes Disc Sensor errors that the module controller board merges with its own errors for reporting by the `AFEH` and `AFET` commands.  This section does not have the detail that the previous sections have because the Disc Sensor source code was not examined to get that detail.  The descriptions below are taken directly from the comments in the original Testo module controller firmware.

| Code | Summary |
|:----:|---------|
| 96 | No pending error |
| 97 | CRC16 error in command string |
| 98 | Error in command data |
| 99 | Command not allowed now |
| 9A | Command with one or more invalid parameters |
| 9B | Checksum in EEPROM wrong |
| 9C | General Eeprom error (e.g. read/write error) |
| 9D | Invalid entry found in EEPROM |
| 9E | Filter current too high for zeroing |
| 9F | Diffusion current too high for zeroing |
| A0 | General zeroing error |
| A1 | An ADC input voltage is outside of the supply and measurement range |
| A2 | Stack overflow, firmware erroneous |
| A3 | Controller exception, firmware erroneous |
| A4 | Assertion detected, firmware erroneous |
| A5 | Dummy error for testing |
| A6 | Alternative dummy error for testing |
| A7 | Supply Voltage Vsupply out of tolerance |
| A8 | Voltage 5V out of tolerance |
| A9 | Voltage 8V out of tolerance |
| AA | Voltage -14V out of tolerance |
| AB | Voltage -8V out of tolerance |
| AC | Voltage -12V out of tolerance |
| AD | Voltage DVDD out of tolerance |
| AE | Voltage AVDD out of tolerance |
| AF | Voltage Feedback Trafo (Transformer) out of tolerance |
| B0 | Corona Voltage reached Warning value  |
| B1 | Corona Voltage above maximum value |
| B2 | Relative Humidity in Corona Chamber above maximum value |
| B3 | Commanded Temperature target value is out of range |
| B4 | Current Temperature value is out of range |
| B5 | Actual Temperature value did not reach target window in maximum time |
| B6 | General Temperature control error |
| B7 | Commanded Ioncurrent target value is out of range |
| B8 | Current Ioncurrent value is out of range |
| B9 | Actual Ioncurrent value did not reach target window in maximum time |
| BA | General Ioncurrent control error |
| BB | Wrong Mainboard Hardware Type |
| BC | Wrong Mainboard Hardware Revision |
| BD | Wrong Electrometer Hardware Type |
| BE | Wrong Electrometer Hardware Revision |
| BF | Particle adjust data invalid |
| C0 | Mainboard settings invalid |
| C1 | Electrometer adjust data invalid |
| C2 | Filter current drift too high for zeroing |
| C3 | Diffusion current drift too high for zeroing |
| C4 | Filter current noise too high for zeroing |
| C5 | Diffusion current noise too high for zeroing |
| C6 | Ion current out of tolerance at working point |
| C7 | Invalid device state |
| C8 | Bootloader Checksum not correct |
| C9 | Firmware Checksum not correct |
| CA | Password sent for granting permission is wrong |
| CB | Controller's Flash is protected and thus no update possible |
