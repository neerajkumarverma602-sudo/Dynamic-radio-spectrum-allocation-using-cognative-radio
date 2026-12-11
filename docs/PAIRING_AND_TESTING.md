# Pairing and testing the cognitive-radio prototype

The transmitter and receiver sketches contain the MAC addresses of the boards used during the original bench setup. Those addresses are hardware-specific. If different boards are used, print each board's MAC address at startup and replace the address in the other sketch before uploading.

## Pairing order

1. Upload the receiver sketch and record RX_MAC.
2. Put that value in receiverMAC in the transmitter sketch.
3. Upload the transmitter and record TX_MAC.
4. Put that value in transmitterMAC in the receiver sketch.
5. Start both boards on channel 1.
6. Check ESP_NOW_READY in both serial outputs.
7. Close the Arduino Serial Monitor before opening the MATLAB port.

The current experiment considers channels 1, 6 and 11. The score and 20 percent hysteresis rule are experimental choices for this setup; they are not a general measure of Internet or radio quality.