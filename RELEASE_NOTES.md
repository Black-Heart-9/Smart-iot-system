# V6.2 Development Build — Release Notes

## Source changes
- Uses `analogReadMilliVolts()` for ESP32 ADC voltage readings rather than assuming a fixed 3.3 V ADC conversion.
- Detects near-zero input as low voltage.
- Open-circuit suspicion is evaluated only when the relay is commanded ON.
- Keeps the fault side consistent with the displayed fault while diagnosis is debounced.
- Allows a zero output-voltage reading when requesting relay ON, avoiding a deadlock when the output sensor is downstream of an OFF relay; input supply and fault interlocks still apply.
- Preloads the active-low relay OFF level before configuring its GPIO as an output.
- Replaces the exposed Wi-Fi/admin passwords with placeholders that must be changed before flashing.
- Corrects documentation to match the actual SSID format and the three LEDs currently used by this firmware.

## Checks completed
- Both embedded JavaScript blocks pass `node --check`.
- ZIP archive integrity check passes.

## Not verified
- Arduino C++ compilation against the user's exact ESP32 board package and LCD library.
- Actual ADC calibration, sensor wiring, relay active level, buzzer driver, LCD backpack voltage, or physical hardware behavior.
- Network provisioning and admin workflows on a real phone/router.

This is not a bug-free or safety-certified firmware release. Use only on an isolated 12 V DC demonstration setup.
