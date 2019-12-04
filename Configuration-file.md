= Configuration file structure =

The configuration file that is stored on SD card as file **/AA/CONFIG/CONFIG.BIN** is actually
a serialized dump of array in device memory. Each parameter is stored as a little-endian value in 4-byte slot.
Floating point values are stored as IEEE 754 single-precision binary floating-point format (binary32).
Parameters that are shorter than 4 bytes are padded with zeroes.

Changing some of these parameters is available from the Configuration menu right on the device. Some parameters are dynamically changeable (e.g. frequency in measurement, panoramic or generator window). Some parameters are hidden, but they can be changed by manually editing the configuration file in a hex editor and placing it back on SD card, if you need to hack the device and you definitely know what you're doing.

It is guaranteed that newer parameters will be added at the end of the file, so that the offsets for configuration parameters remains the same. Obsolete parameters will not be deteted.

| Byte offset | Name  | Size in bytes | Description | Type | Default value |
| ----------- | ----- | ------------- | ----------- | ---- | ------------- |
| 00h | CFG_PARAM_VERSION | 4 | 4-character string representation of FW version | char[4] | |
| 04h | CFG_PARAM_PAN_F1  | 4 | Panoramic window initial frequency, kHz | uint32_t | 14000 |
| 08h | CFG_PARAM_PAN_SPAN | 4 | Span for panoramic window (0..9) | uint32_t | 2 |
| 0Ch | CFG_PARAM_MEAS_F | 4 | Measurement window frequency, Hz | uint32_t | 14000000 |
| 10h | CFG_PARAM_SYNTH_TYPE | 4 | Frequency synthesizer type. 0 for Si5351, do not change: other values are reserved for future use. | uint32_t | 0 |
| 14h | CFG_PARAM_SI5351_XTAL_FREQ | 4 | Si5351a nominal crystal frequency, Hz | uint32_t | 27000000 |
| 18h | CFG_PARAM_SI5351_BUS_BASE_ADDR | 1 | Si5351a address on I2C bus. Can be changed to any even number in the range 02h..FEh. Default is 00h (autodetect at the initialization). | uint8_t | 00h |
| 1Ch | CFG_PARAM_SI5351_CORR | 2 | Si5351a crystal frequency offset from nominal frequency, Hz | int16_t | 0 |
| 20h | CFG_PARAM_OSL_SELECTED | 1 | Selected OSL file index (0..15 for files A .. P, other values - no OSL file selected) | uint32_t | FFFFFFFFh |
| 24h | CFG_PARAM_R0 | 4 | Base Z0 for VSWR measurements and Gamma calculation | uint32_t | 50 |
| 28h | CFG_PARAM_OSL_RLOAD | 4 | OSL calibration standard for the Load measurement, Ohm | uint32_t | 50 |
| 2Ch | CFG_PARAM_OSL_RSHORT | 4 | OSL calibration standard for the Short measurement, Ohm | uint32_t | 5 |
| 30h | CFG_PARAM_OSL_ROPEN | 4 | OSL calibration standard for the Open measurement, Ohm. Use value >100000 for purely open load. | uint32_t | 500 |
| 34h | CFG_PARAM_OSL_NSCANS | 4 | Number of scans to average during OSL calibration | uint32_t | 1 |
| 38h | CFG_PARAM_MEAS_NSCANS | 4 | Number of scans to average in measurement window | uint32_t | 1 |
| 3Ch | CFG_PARAM_PAN_NSCANS | 4 | Number of scans to average in panoramic window | uint32_t | 1 |
| 40h | CFG_PARAM_LIN_ATTENUATION | 4 | Linear audio input attenuation. Applied during audio input device initialization after reset. Sets the linear audio input volume to (100 - ATTENUATION). One unit is approximately 1 dB.  | uint32_t | 6 |
| 44h | CFG_PARAM_F_LO_DIV_BY_TWO | 4 | **Deprecated, references in the code have been removed. Leave at default setting (0).** Set to non zero if LO frequency is divided by two in quadrature mixer. Intended to be used with obsolete version 2 RF frontend. | uint32_t | 0 |
| 48h | CFG_PARAM_GEN_F | 4 | Frequency for generator window, Hz | uint32_t | 14000000 |
| 4Ch | CFG_PARAM_PAN_CENTER_F | 4 | Way of setting panoramic window. 0: F0+bandspan, 1: Fcenter +/- Bandspan/2 | uint32_t | 0 |
| 50h | CFG_PARAM_BRIDGE_RM | 4 | Value of measurement resistor (R4, R11) in bridge, Ohm | float | 5.1 |
| 54h | CFG_PARAM_BRIDGE_RADD | 4 | Value of series resistor (R5, R9) in bridge, Ohm | float | 200.0 |
| 58h | CFG_PARAM_BRIDGE_RLOAD | 4 | Value of load resistor in bridge (R7, R10), Ohm | float | 51.0 |
| 5Ch | CFG_PARAM_COM_PORT | 4 | Serial (COM) port to be used: 0 for COM1, 1 for COM2 | uint32_t | 0 |
| 60h | CFG_PARAM_COM_SPEED | 4 | Serial (COM) port speed, bps | uint32_t | 38400 |
| 64h | CFG_PARAM_LOWPWR_TIME | 4 | Time in milliseconds after which to lower power consumption by switching off LCD. (0 - disabled) | uint32_t | 0 |
| 68h | CFG_PARAM_3RD_HARMONIC_ENABLED | 4 | **Deprecated, references in the code have been removed. Leave at default setting (0).** Experimental. 1 enables setting frequency on 3rd harmonic: (1) above BAND_FMAX to extend frequency range to 450 MHz, 0 disables. Support is not fully implemented yet. | uint32_t | 0 |
| 6Ch | CFG_PARAM_S11_SHOW | 4 | Reflection S11 (module in dB) graph in the panoramic window: 1 enabled, 0 disabled | uint32_t | 0 |
| 70h | CFG_PARAM_S1P_TYPE| 4 | Type of Touchstone S1P file saved with panoramic screenshot: 0 - S MA R 50, 1 - S RI R 50. | uint32_t | 0 |
| 74h | CFG_PARAM_SHOW_HIDDEN| 4 | 1: Show hidden options in configuration menu. 0: hide. | uint32_t | 0 |
| 78h | CFG_PARAM_SCREENSHOT_FORMAT| 4 | Screenshot image file format. 1: PNG, 0: BMP. | uint32_t | 0 |
| 7Ch | CFG_PARAM_BAND_FMAX | 4 | Maximum operating frequency of the device, Hz. Must be a multiple of 100000, and not above 450000000. | uint32_t | 150000000 |
| 80h | CFG_PARAM_SI5351_MAX_FREQ | 4 | Maximum frequency in Hz that Si5351a can reiably output. Can be 160MHz or 200 MHz. See rev. 281 description in history.txt for details. | uint32_t | 160000000 |
| 84h | CFG_PARAM_SI5351_CAPS| 1 | Si5351 built-in quartz capacitors setting. 1 for 6pF, 2 for 8pF, 3 for 10 pF | uint8_t | 3 |
| 88h | CFG_PARAM_TDR_VF | 1 | Velocity factor for TDR distance calculation, percent (valid range 1..100) | uint8_t | 66 |
| 8Ch | CFG_PARAM_THICK_LINES | 1 | 1: thick lines in panoramic window, 0: single pixel lines | uint8_t | 0 |