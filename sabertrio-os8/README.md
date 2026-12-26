# Sabertrio buttons for ProffieOS 8

Sabertrio's prop and V3 config, modified so they build on an unmodified ProffieOS 8 tree.
Sabertrio's own firmware needs their modified ProffieOS 7.12. With these files, a Sabertrio
saber runs standard ProffieOS 8.

Based on Sabertrio's Proffie Preconfiguration 5.1, the version named in their prop's header. A
newer Sabertrio may do things this version does not.

Unofficial. This is not made, endorsed, or supported by Sabertrio.

## Files

- `saber_sabertrio_os8_buttons.h` is the prop. Put it in the `props` folder of your ProffieOS tree.
- `s3config_v3_os8.h` is Sabertrio's V3 config, changed only to include the prop above, to
  carry their buffer size as a commented-out line, and to drop `FETT263_ENABLE_SPIN_MODE`, which
  nothing in ProffieOS or the prop reads. Put it in the `config` folder.

With the display enabled (`ENABLE_SSD1306`, as in Sabertrio's config), the menu screens show
the images Sabertrio ships in the card's `common` folder (`volumemenu.bmp`, `length.bmp`,
`no_blade.bmp`, `kyber.bmp`, and the rest).

**The OLED menu screens are in beta:** they compile, but have not yet been tested on a saber with
a display. Everything else has been tested on a saber.

Tested on ProffieOS 8.10, on a Sabertrio with a Proffieboard V3.

## What changed

Many of the changes in Sabertrio's ProffieOS 7.12 tree are fixes that later shipped in ProffieOS
itself. The rest are handled in the prop: menu sounds, the sound queue clear, menu music, low
battery behavior, the OLED menu screens, and Kyber Dial. ProffieOS 8 runs color change as a mode
that takes every button event, so the prop routes Kyber Dial's own select (AUX) and true revert
(release Power) to it, and closes color change properly if the saber turns off with it open.

A stray `#endif` in the original prop that broke its include guard is also fixed, and the prop's
state is protected rather than private, so a wrapper prop can build on it.

## Trade-offs

Against Sabertrio's own firmware:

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
