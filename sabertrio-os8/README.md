# Sabertrio buttons for ProffieOS 8

Sabertrio's prop and V3 config, modified so they build on an unmodified ProffieOS 8 tree.
Sabertrio's own firmware needs their modified ProffieOS 7.12. With these files, a Sabertrio
saber runs standard ProffieOS 8.

Unofficial. This is not made, endorsed, or supported by Sabertrio.

## Files

- `saber_sabertrio_os8_buttons.h` is the prop. Put it in the `props` folder of your ProffieOS tree.
- `s3config_v3_os8.h` is Sabertrio's V3 config, changed only to include the prop above and to
  carry their buffer size as a commented-out line. Put it in the `config` folder.

Tested on ProffieOS 8.10, on a Sabertrio with a Proffieboard V3.

## What changed

Many of the changes in Sabertrio's ProffieOS 7.12 tree are fixes that later shipped in ProffieOS
itself. The rest are handled in the prop: menu sounds, the sound queue clear, menu music, and low
battery behavior.

A stray `#endif` in the original prop that broke its include guard is also fixed.

## Trade-offs

Against Sabertrio's own firmware:

- **OLED:** theirs shows an image for each settings menu item (volume, blade length, brightness,
  clash threshold, control settings, and the rest), a NO BLADE image, and a Kyber Dial image.
  Here those images do not show. The menus speak as before, and the display shows the standard
  ProffieOS images (boot, font, ignition, clash, and so on).
- **Menu music:** theirs plays straight through a preset change. Here it carries on from the same
  point after a short gap while the new font loads.
- **Spoken errors:** theirs stay quiet below 2.9 V. Here ProffieOS speaks them at any battery level.
- **Sound buffers:** theirs are twice the size (1024 bytes) and refill as soon as the SD card is
  free. Here they are ProffieOS's standard size and refill on its normal schedule, which leaves
  slightly less margin when many sounds play at once. The config carries the larger size as a
  commented-out `AUDIO_BUFFER_SIZE_BYTES` line, for anyone who wants it.

## Credits

- ProffieOS by profezzorn (Fredrik Hubinette)
- Fett263 prop by Fernando da Rosa (Fett263)
- Sabertrio's prop and config, based on the Fett263 prop
- Modified for ProffieOS 8 by JMT Sabers

## License

GNU General Public License v3. See [LICENSE](../LICENSE).
