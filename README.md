# Smart IoT Electrical Fault Detection System — V6.2 Development Build

Target: ESP32 DevKit V1 (30-pin). Demonstration use only with an isolated 12 V DC supply.

## What is included
- ESP32 local web dashboard and Wi-Fi setup portal
- Input/output voltage and total-current readings
- Indicative fault status and software fault simulation
- 20x4 I2C LCD support
- Admin settings, relay dashboard control, event history and CSV export
- Saved Wi-Fi settings and event history using ESP32 Preferences

## Before flashing
1. Open `Smart_IoT_Fault_System_V1.ino`.
2. Change `AP_PASSWORD` to your own password (at least 8 characters).
3. Change `ADMIN_PASSWORD` to a different, strong password.
4. Do not commit real passwords to a public repository.
5. Confirm your sensor modules, voltage dividers and relay logic against the exact hardware. Never allow an ESP32 ADC/GPIO pin to exceed 3.3 V.

The setup Wi-Fi name is generated as `Smart-Electrical-FaultXXXX`, where `XXXX` is derived from the ESP32 MAC address. The password is the value configured in `AP_PASSWORD`. Open `http://192.168.4.1` while connected to the setup AP.

## Network and security limitations
- ESP32 uses 2.4 GHz Wi-Fi; a 5 GHz-only network will not connect.
- The dashboard uses local HTTP, not encrypted HTTPS. Do not port-forward it or expose it to the public internet.
- Wi-Fi credentials are stored in ESP32 Preferences/NVS; this sketch does not encrypt them itself.
- HTTP Basic Authentication does not encrypt credentials over HTTP.

## Electrical safety
- Use only an isolated low-voltage DC demonstration supply.
- Never connect this student project to household 230 V AC mains.
- Never create a physical short circuit; use software simulation.
- ESP32 GPIO/ADC pins are not 5 V tolerant. Verify all sensor outputs and divider voltages with a multimeter.
- Adjust and measure the LM2596 output before connecting compatible modules.
- Check the ACS712 board's supply, sensitivity and output range. Its output must be conditioned to stay within the ESP32 ADC range.
- Relay output is OFF by default and is not certified automatic protection.
- The system reports indicative faults; it is not a certified protective device.
- One current sensor measures total current only; it cannot identify an individual parallel branch or exact physical fault location.

## Validation status
JavaScript in both embedded web pages was checked with Node.js syntax validation, and the ZIP archive was checked for integrity. The firmware has **not** been compiled against a specific ESP32 Arduino core/library set and has **not** been tested on physical hardware. Treat this as a development build, not a verified release.
