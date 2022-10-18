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
| 08 | Failed to turn off | Not used.  See error code 00.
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
| 10 | Failed to turn off | Not used.  See error code 00.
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
| 18 | Failed to turn off | Not used.  See error code 00.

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
| 1F | Failed to turn off | Not used.  See error code 00.

### 20..21 - Abs Pressure Sensors

There are two absolute pressure sensors, one in the fresh air flow path from air inlet to the probe tip, and the other in the measured gas flow path that runs back from the probe tip through the PN measuring chamber and out the outlet.  Both sensors are checked during the boot up process to check if their pressures are within the expected range of pressures for the altitudes the instrument is designed for.

Note that this check only occurs during boot.  It is expected that the probe is attached and that the air inlet and sample exhaust outlet is not blocked during boot, so the sensors are subject to normal atmospheric pressure.

| Code | Summary | Details |
|:----:|---------|---------|
| 20 | Fresh air pressure out of range | The pressure reading during boot outside of the allowed 600 to 1200 mbar range.
| 21 | Measured gas pressure out of range | The pressure reading during boot outside of the allowed 600 to 1200 mbar range.

### 22..24 - Measured Gas Massflow

A digital massflow sensor is used to measure the flow created by the associated pump.  The flow rates are reported in standard L/min, flow corrected to the STP (standard temperature and pressure).  The following errors indicate problems with the sensor or pump.

| Code | Summary | Details |
|:----:|---------|---------|
| 22 | Invalid value | Set any time the flow sensor was not communicating, or was returning invalid values such as NAN (not a number).
| | |This error may also be triggered during boot if the flow was reading zero when the valves were set to pump the same volume of air through the fresh air and measured gas paths, because the lack of a flow reading prevented the calculation of a correction factor to precisely match the two flow readings for better dilution factor results.
| | | This error may also be set during Rinsing if the measured gas flow exceeded the fresh air flow, indicating that the proper flow conditions for rinsing were not met.
| 23 | Flow value out of range | Not used.
| 24 | Flow not zero | Set during boot if the flow is not zero (+/- 0.015 standard L/min) when the pumps were turned off for the zero flow test.
| | | Similar to the boot test, this error may also be set at the beginning of a leak test when the pumps are turned off yet the flow sensor reads higher than 0.01 sL/min.

### 25..27 - Fresh Air Massflow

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
