# gmove2usb

A tiny Bash helper for moving `*.gcode` files from the current folder onto a mounted USB drive — handy when you slice a model and want to shuttle it to your printer's SD card or USB stick. (Yes I know who tf is using physical media in 2026 hehe)

## What it does

- Lists every `*.gcode` in the current directory with total size
- Auto-detects USB drives mounted under `/media/$USER` or `/run/media/$USER`
- Auto-picks the drive if there's only one; shows a numbered menu otherwise
- Optional subfolder on the drive (some printers expect a particular path)
- Checks free space before moving
- Uses `mv -i` so it asks before overwriting existing files
- Runs `sync` to flush writes
- Offers to unmount the drive via `udisksctl` (no sudo required)

## Install

```bash
git clone https://github.com/gegirti/gmove2usb.git
install -m 755 gmove2usb/gmove2usb ~/.local/bin/gmove2usb
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```bash
cd /path/to/your/gcodes
gmove2usb
```

Press Enter at each prompt to accept the default (`Y` for confirm, `Y` for unmount).

## Requirements

- Linux with Bash
- `udisks2` (for the unmount step — standard on Ubuntu/Fedora desktops)
- `findmnt`, `numfmt`, `du`, `df` (all from coreutils/util-linux)

## License

MIT
