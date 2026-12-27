# ThetisSDR

ThetisSDR is a beta for the TCI server in Thetis. The dial
controls RX1, VFO A. Turning it sets the frequency in Thetis, and tuning in
Thetis moves the dial. The knob can play the receiver through its jack or
through a paired Bluetooth headset. Select **Transmit with** on the configuration page to use the knob
microphone or the microphone configured in Thetis. PTT requires an active
connection, TX on VFO A and permission from Thetis. Keep TCI receive-only
enabled for listening sessions. Test PTT release and the server timeout
with a dummy load before use. Verify that Thetis stops TX on link loss.

## Getting connected

1. Enable TCI in Thetis on the computer running the radio. Note the
   computer's address and the WebSocket port configured in Thetis.
   Use a trusted local network. This beta requires a plain WebSocket
   endpoint without PIN authentication.
2. Connect the knob to the same network and open its configuration page.
   Under **ThetisSDR**, enter the computer's IP address or local name and
   the TCI port. The default TCI port is 50001. Use the actual setting in
   Thetis if it differs. ThetisSDR stores its hosts separately from JupiterSDR.
3. Start the receiver. Check that the knob shows the same frequency as
   VFO A before turning the dial. To use wireless audio, pair the headset
   through the knob's existing Bluetooth controls.

The client requests mono PCM at 24 kHz with 16-bit samples. When the server
omits the frequency at connection time, the client asks for VFO A every
half second until it receives a positive value or the greeting times out.
It discards the previous session's frequency at reconnection. While Thetis
reports a lock or transmission the knob suppresses tuning commands.

## Switching firmware

Use the usual firmware picker. With the addresses visible, hold the
S-meter or the addresses for about three seconds. Turn the knob at
**FIRMWARE?** and select a firmware from the setup list. ThetisSDR uses
the same release index, microSD cache and signature checks as other radios.
A locally signed test build does not appear on the public release server.
The project maintainer must build, sign and publish a release before it
becomes available through the official picker.

## Thetis version compatibility

Standard Thetis reports TX on VFO B in field four of tx_frequency_ex. Enable initial frequency reporting on connection for immediate detection. The dev branch also sends vfo_tx, which takes precedence for the rest of that session. An unknown TX assignment keeps the knob in RECEIVER mode. TCI receive-only and TX permission checks remain in effect.
