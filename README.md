# EXIF-Editor

View, strip or edit EXIF metadata in JPEG and WebP images. Remove GPS coordinates, camera info and other identifying data before sharing photos - instantly, privately, for free.

Everything runs locally in your browser (pure JS binary parsing of TIFF/EXIF and RIFF/WebP structures). No upload, no server, no tracking, no ads, no dependencies. Works fully offline once loaded.

## Usage

Download [`exif-editor.html`](./exif-editor.html) and open it in any modern browser. That's it - no install, no build step, no internet connection required.

- **View** - inspect embedded EXIF tags: camera model, date/time, GPS coordinates, artist/copyright
- **Strip** - remove all metadata losslessly, byte-for-byte, from JPEG or WebP
- **Edit** - rewrite date/time, artist, copyright and description fields, or remove just the GPS data
- WebP files are also checked for XMP metadata, which Edit mode does not touch - use Strip mode to remove XMP as well

## Security notice

EXIF and XMP data can reveal your location, device and the exact time a photo was taken. Always strip metadata before publishing images publicly.

## Online version

A hosted, always up-to-date version of this tool is available at [ascend-digital.net/tools/exif-editor](https://ascend-digital.net/tools/exif-editor/), available in many other languages, alongside other privacy-first browser tools (seed phrase validation, steganography, and more).

## License

GPL-3.0 - see [LICENSE](./LICENSE).
