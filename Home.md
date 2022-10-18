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

| Code | Summary | Details |
|:----:|---------|---------|
| 00 | Failed to turn peripheral off | One or more peripherals (heater, chiller, pumps, ET/Case fan, Disc Sensor) was unable to be turned off properly.
| 01 | Failed to turn peripheral on | One or more peripherals (heater, chiller, pumps, ET/Case fan, Disc Sensor) was unable to be turned on or set properly, or during a zeroing the Disc Sensor wasn't responding to a request to zero itself.

### 02..09 - Fresh Air Pump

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

| Code | Summary | Details |
|:----:|---------|---------|
| 12 | Adjustment error | The Chiller temperature was being adjusted, but was still unable to be fully controlled and stabilized to within the required temperature range in time.
| 13 | Control timeout | The target Chiller temperature could not be reached within the required time.
| 14 | Control stability | The Chiller temperature had been controlled, but then the temperature momentarily went outside of the allowed band around the target temperature.
| 15 | Invalid value | The temperature sensor circuit was not providing a valid measurement, so the Chiller control was unable to operate correctly.
| 16 | General error | Unspecified control error
| 17 | Not initialized | The Chiller firmware control loop was not initialized, so it was unable to control the temperature.  This is a firmware error, and should not happen in a production unit.
| 18 | Failed to turn off | Not used.  See error code 00.
