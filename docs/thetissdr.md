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

## Noise reduction

In Classic view, swipe left from the right edge, turn the dial to NR3 and tap to activate it.
Tap the active mode again to disable noise reduction. NR1, NR2 and NR3 are
mutually exclusive. NR2 and NR3 appear when Thetis reports the extended
RX noise reduction state. Changing modes in Thetis updates the menu.

## Choose a display view

With RX1 connected, **tap the top of the S-meter** to cycle through
**Classic → Combined → Panorama → Classic**. In Panorama, tap the horizontal
meter above the frequency. The knob remembers your choice. In all three
views, turn the dial to tune VFO A.

| Classic (*Klassisch*) | Combined (*Kombiniert*) | Panorama |
|:---:|:---:|:---:|
| ![Classic view with a large frequency readout, curved S-meter and PTT area](thetissdr/01-classic.png) | ![Combined view with a 20 kHz spectrum and waterfall above the PTT area](thetissdr/02-combined.png) | ![Panorama view with a horizontal S-meter and a larger 20 kHz spectrum and waterfall](thetissdr/03-panorama.png) |
| Use the large frequency digits and normal controls. This view stops the knob’s spectrum stream. | Watch signals while keeping the curved S-meter, band, mode, filter width and touch PTT area visible. | Inspect signals in a larger plot. The band, mode and span appear below the waterfall. Touch PTT is unavailable. |

All three screenshots show VFO A tuned to **3.667900 MHz on 80 m in LSB**.
The orange line marks VFO A. The shaded area to its left shows the LSB
receive filter. The trace shows current signal levels. Each new waterfall
row appears at the top and older signals move down.

## Spectrum and waterfall

**Only the span can vary by band.** The knob stores one default span and
up to 17 individual band settings. The view, frame rate, waterfall speed,
colours, signal levels and markers apply across all bands.

The examples below reproduce the **20 kHz** span in the screenshots.
Choose **±10 kHz** to see 10 kHz on each side of VFO A. The number on
the display is the **total** span. Menu labels in italics match the German
text on the device and its configuration page.

### Set a band profile on the knob

1. Switch to **Combined** or **Panorama**. Press and hold the spectrum
   or waterfall until the settings menu opens. While the menu is open,
   turning the dial changes the selection or value instead of tuning VFO A.
2. The menu opens at *Breite* (width) for the current band. Check the
   band at the top. To edit another band, turn to *Bandprofil* (band profile),
   tap, turn to **80m** and tap again. This leaves the receiver tuned
   to its current frequency.
3. Turn to *Breite*, tap, select **+/-10 kHz** and tap to confirm the value.
   For a custom span, use *Eigene kHz je Seite* (custom kHz per side).
4. Turn to *Speichern* (save) and tap to apply all changes. To discard
   the edits, select *Abbrechen* (cancel). The menu wraps around, so
   turning back from *Ansicht* (view) reaches *Abbrechen* and then *Speichern*.

To change the default for all bands, choose *Standard* under *Bandprofil*.
To remove an individual override, select that band under *Bandprofil* and
choose *Standard* under *Breite*.

### Set a band profile in the web interface

1. On the same network, open the [knob configuration page](http://vfo-knob.local/config)
   and sign in. If the name does not resolve, use the knob’s IP address
   followed by `/config`. In Classic, hold the S-meter arc to see the addresses.
2. Under **ThetisSDR**, expand *Spektrum & Wasserfall* (spectrum and
   waterfall). Choose a view under *Ansicht*.
3. Under *Breite einstellen für* (set width for), select **80m**.
   Under *Ausschnitt um VFO A* (span around VFO A), choose **±10 kHz**.
   The page shows the total width. To enter a different value, choose
   *Benutzerdefiniert* (custom) and enter the kHz per side.
4. You can edit several bands before saving. Choose *Standard für alle
   Bänder* to set the default, or select a band and choose *Standard
   übernehmen* to remove its override. Review the *Bandprofile* summary.
5. Click *Spektrum speichern* (save spectrum settings). The knob applies
   the settings without a reboot.

Both editors use the same settings. The open web panel checks for changes
every 2.5 seconds. If the other editor saves first, the knob rejects the
older draft. In the browser, click *Neu laden* (reload) to discard the draft.
On the knob, choose *Abbrechen* and reopen the menu. Reapply your edits.

### Choose a span

| Width setting | What you see |
|---|---|
| Automatic (*Bandauto* on the knob, *Automatisch nach Bandplan* on the web) | The knob uses its band limits. With 353 kHz available, it requests 300 kHz on 80 m and 200 kHz on 40 m. This is the default. |
| Maximum (*Maximum*) | The full spectrum available from RX1. Automatic mode also uses this outside the band table or when the band is wider than the receiver coverage. |
| Fixed | Choose ±5, ±10, ±25, ±50, ±75 or ±100 kHz. The window follows VFO A. For example, ±50 kHz gives a 100 kHz span. |
| Custom | Enter a whole number from 1 to 10,000 kHz per side. The same receiver limits apply as for fixed spans. |

The knob cannot display frequencies outside the samples supplied by Thetis.
Near an edge, the window shifts as far as the available samples allow.
With CTUN, the VFO marker may appear off centre. The knob never retunes
the receiver to fit the window. The displayed span reflects the actual
coverage, rounded to the nearest kHz.

### Adjust the display

| Setting | On the knob | In the web interface | Options and defaults |
|---|---|---|---|
| Frame rate | *Bilder/s* | *Bilder pro Sekunde* | Request 10, 15, 20, 25 or **30 fps**. Actual refresh depends on the receiver, connection and knob. |
| Waterfall speed | *Wasserfall* | *Wasserfallgeschwindigkeit* | Add a row every **1**, 2, 4 or 8 received frames. At 30 fps, 1 / 2 gives 15 rows per second while the trace still updates on every frame. |
| Palette | *Farben* | *Farbpalette* | **Blue–yellow–red**, fire (*Glut*), ocean (*Ozean*) or greyscale (*Graustufen*). |
| Signal range | *Minimum dBm*, *Maximum dBm* | *Minimum (dBm)*, *Maximum (dBm)* | The default range is **−135 to −45 dBm**. Use whole values from −200 to +200 dBm, at least 5 dB apart. Raise the minimum if the noise floor looks too bright. |
| VFO marker | *VFO-Linie* | *VFO markieren* | Show or hide the orange tuning line. **On** by default. |
| Receive filter | *Filter* | *Filterbereich zeigen* | Show or hide passband shading. **On** by default. This does not change the receiver filter. |

Changing the band, span or display settings clears the waterfall history.

### If the spectrum disappears or zoom is locked

- During transmission or a connection loss, the knob hides the plot.
  The saved view resumes when reception returns.
- After three seconds without a valid frame, the knob falls back to Classic.
  Tap the meter to retry. Check that Thetis supports `display_start` and
  compact TD v1 raw 8-bit frames. The knob requests 304 samples per frame
  for the 304-pixel Panorama plot or the 272-pixel Combined plot.
- Some versions of Thetis lock the desktop zoom and pan controls while
  a TCI display stream is active. Switch to Classic to stop the knob’s
  stream. Other TCI display clients may keep the controls locked.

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
