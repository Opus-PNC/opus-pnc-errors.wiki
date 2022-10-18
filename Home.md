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
| 01 | Failed to turn peripheral on | One or more peripherals (heater, chiller, pumps, ET/Case fan, Disc Sensor) was unable to be turned on properly, or during a zeroing the Disc Sensor wasn't responding to a request to zero itself.
