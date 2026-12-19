# metacopy

Lightroom exports often lose the original photo's capture time, GPS and phone/camera info.
`metacopy` copies them from your original file into the exported file(s).

## Requirements

- Python 3 and [exiftool](https://exiftool.org) (`brew install exiftool`)
- Node (only to install/run it via `npx`/`pnpm`/`npm`)

## Install (run it from anywhere)

```bash
pnpm add -g github:futurist-raghav/metacopy     # or: npm i -g github:futurist-raghav/metacopy
metacopy
```

Or without installing: `npx github:futurist-raghav/metacopy`

## Use

```bash
metacopy                                   # prompts: drag the original, then the exports, into the terminal
metacopy ORIGINAL EXPORT1 [EXPORT2 ...]    # no prompts
```

## What is copied

Capture date/time (+ timezone offset), all GPS fields, make/model/lens/software,
exposure, aperture, ISO, focal length, flash. The export's file dates are set to the capture time.

**No EXIF in the original?** (WhatsApp, screenshots, ...) the date is taken from the file's own created/modified time
(earlier of the two), else from a `YYYYMMDD` in the filename, and written into the export as real EXIF. That is when the file
was saved, which can be later than when the photo was taken. GPS and phone details can't be recovered.

## Formats

| Format | Where the data goes |
|---|---|
| JPEG, HEIC, PNG, TIFF, DNG, PSD, JP2 | inside the file (EXIF), in place, no backup |
| WebP, AVIF, JXL | inside the file if exiftool can write it, otherwise a `name.xmp` sidecar |
| GIF | inside the file as XMP |
| RAW (CR2/CR3, NEF, ARW, RAF, ORF, RW2, ...) | `name.xmp` sidecar next to the file; the RAW is never modified |
| BMP and anything that can't hold metadata | `name.xmp` sidecar |

After each write the date is read back, so `OK` means it really landed. The original can be any format exiftool reads.
Exported files are edited in place; re-export from Lightroom if something goes wrong.
