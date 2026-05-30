# gmove2usb

A tiny Bash helper for moving `*.gcode` files from the current folder onto a mounted USB drive — handy when you slice a model and want to shuttle it to your printer's SD card or USB stick. (Yes I know who tf is using physical media in 2026 hehe)

## What it does

- Lists every `*.gcode` in the current directory with total size
- Auto-detects USB drives mounted under `/media/$USER` or `/run/media/$USER`
- Auto-picks the drive if there's only one; shows a numbered menu otherwise
- **Arrow-key folder browser** for choosing the destination on the drive: navigate
  with ↑/↓ (or `j`/`k`), press Enter to drill into a subfolder, `..` to go back up,
  pick "move files HERE" at any level, or create a new folder on the spot — no more
  retyping the same folder name every time
- Checks free space before moving
- Uses `mv -i` so it asks before overwriting existing files
- Runs `sync` to flush writes
- Offers to unmount the drive via `udisksctl` (no sudo required)

### Tidy up with `--archive`

Over time your drive's folders fill up with old prints. Run:

```bash
gmove2usb --archive      # or the alias: gmove2usb --clean
```

to sweep them aside. It shows a checkbox list of the folders on the drive that
contain `*.gcode` files (with file count and size); use ↑/↓ to move, **Space** to
tick the folders you want, and Enter to confirm. Each selected folder's `*.gcode`
files are **moved** into `archive/<folder>/` at the drive root — non-destructive,
folder names preserved so you always know where a print came from. The `archive/`
folder itself is skipped, and folders with no `*.gcode` aren't listed.

## Install

```bash
git clone https://github.com/gegirti/gmove2usb.git
install -m 755 gmove2usb/gmove2usb ~/.local/bin/gmove2usb
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```bash
cd /path/to/your/gcodes
gmove2usb               # move local *.gcode onto the drive
gmove2usb --archive     # tidy the drive: sweep folders into archive/
gmove2usb --help        # show all options
```

Press Enter at each prompt to accept the default (`Y` for confirm, `Y` for unmount).

## Requirements

- Linux with Bash
- `udisks2` (for the unmount step — standard on Ubuntu/Fedora desktops)
- `findmnt`, `numfmt`, `du`, `df` (all from coreutils/util-linux)

## License

MIT
