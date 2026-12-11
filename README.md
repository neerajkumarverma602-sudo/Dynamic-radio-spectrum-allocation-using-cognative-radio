# Dynamic Radio Spectrum Allocation Using Cognitive Radio

This was a practical experiment with two NodeMCU ESP8266 boards. I wanted to see whether the boards could look at nearby Wi-Fi activity, choose a less busy channel and keep communicating when the selected channel changed.

The transmitter scans channels 1, 6 and 11. It counts the networks it finds, checks their average RSSI and calculates a score. The receiver shows the current information on an I²C LCD, while MATLAB displays the live serial data.

## Hardware

- 2 × NodeMCU ESP8266 boards
- DHT11 temperature and humidity sensor
- 16×2 I²C LCD
- ESP-NOW wireless link
- USB connections for programming and MATLAB serial monitoring

### Connections

| Component | Pin |
| --- | --- |
| DHT11 data on the transmitter | D5 / GPIO14 |
| LCD SDA on the receiver | D2 / GPIO4 |
| LCD SCL on the receiver | D1 / GPIO5 |
| LCD power and ground | As required by the LCD backpack |

The LCD address in the firmware is 0x27. Some backpacks use 0x3F, so that address may need to be changed after checking the module.

## Channel-selection logic

For each candidate channel, the firmware records the number of access points and their average RSSI. It then calculates:

- signalPenalty = (average RSSI + 100) / 100
- score = access-point count + 0.25 × signalPenalty

The lowest score is preferred. A 20% hysteresis condition prevents the boards from changing channels for very small score differences.

When a change is needed, the boards use the ESP-NOW messages REQUEST, READY, COMMIT and SWITCHED to coordinate the switch.

## MATLAB and Simulink

The receiver sends records beginning with DATA_CSV at 115200 baud. My MATLAB dashboard plots temperature, packet count, RSSI, access-point count, channel score, active channel and estimated packet loss.

The Simulink model is included as a separate representation of the channel-selection process. The live ESP8266 firmware is responsible for the actual wireless communication.

## Getting it running

1. Upload the receiver sketch to one NodeMCU and note its MAC address.
2. Put that address in the transmitter sketch.
3. Upload the transmitter, note its MAC address and put it in the receiver sketch.
4. Start both boards and check the serial output.
5. Connect the receiver to the computer.
6. Set the correct serial port in the MATLAB script. The current example uses COM5.
7. Close Arduino Serial Monitor before starting MATLAB.

The experiment only covers channels 1, 6 and 11 and depends on the Wi-Fi environment around the boards. For comparable results, repeat it in the same location and record the board distance and surrounding access points.

## Files

| File | Purpose |
| --- | --- |
| transmitter_code.ino | Scanning, channel scoring, DHT11 readings and transmitter-side switching |
| receiver_code.ino | ESP-NOW reception, LCD display, packet tracking and serial telemetry |
| matlab_live_dashboard.m | MATLAB live plots |
| docs/PROJECT_OVERVIEW.md | Architecture and working process |
| docs/EXPERIMENTAL_RESULTS.md | Recorded observations |

## Team

- Deepak Kumar
- Neeraj Kumar Verma
- Sreyan Bhar

Project guide: Dr. Amit Kumar, Assistant Professor, EECE Department, DIT University

Course: Principles of Communication (ECN302)

## Photos

![Cognitive radio hardware](docs/media/cognitive-radio-hardware.webp)

![Cognitive radio architecture](docs/media/cognitive-radio-architecture.webp)

![Data flow](docs/media/cognitive-radio-data-flow.png)

![Wiring diagram](docs/media/cognitive-radio-wiring-diagram.png)

![Channel decision](docs/media/cognitive-radio-channel-decision.png)

![Packet and LCD output](docs/media/cognitive-radio-packet-and-lcd.png)

![Channel results](docs/media/cognitive-radio-channel-results.jpeg)

## Pairing the boards

The MAC-address setup and the test order are written in [docs/PAIRING_AND_TESTING.md](docs/PAIRING_AND_TESTING.md).