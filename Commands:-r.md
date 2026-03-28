# r Script Wiki Page

## Overview

`r` is a small, lightweight Termux/Unix script that allows you to:

- Run normal bash commands from a single argument or multiple arguments.
- Send **hex bytes** to stdout, which can be used for sending control characters like Ctrl+D (`0x04`), newlines (`0x0A`), or any other byte sequence.
- Backup or copy the script to your SD card for portability.

It is **fully portable** and works on Termux or Linux terminals.

---

## Installation

1. Save the script to your Termux `bin` folder:

```bash
nano /data/data/com.termux/files/usr/bin/r
```

2. Paste the following script:

```bash
#!/data/data/com.termux/files/usr/bin/bash
# r: run commands or send hex bytes

if [ -z "$1" ]; then
    echo "Usage: r <hex or command>"
    echo "Example for command: r echo hello"
    echo "Example for hex: r 68 65 6C 6C 6F 0A"
    exit 1
fi

# Check if first argument is hex
if [[ "$1" =~ ^[0-9A-Fa-f]+$ ]]; then
    # Send all hex arguments as bytes
    for h in "$@"; do
        printf "\\x$h"
    done
else
    # Run normal command
    "$@"
fi
```

3. Make it executable:

```bash
chmod +x /data/data/com.termux/files/usr/bin/r
```

---

## Usage

### Running normal commands

```bash
r echo Hello
r ls -l
r pwd
```

### Sending hex bytes

Send arbitrary bytes via hex. Each argument is a hex byte:

```bash
# Print "hello" with newline
r 68 65 6C 6C 6F 0A

# Send Ctrl+D to a program (hex 04)
r 04 | cat
```

> Each hex argument is converted to a byte. Use this to simulate ASCII characters, control characters, or any binary input.

---

## Copying `r` to SD card

You can copy the script to `/sdcard` for backup or sharing:

```bash
cp /data/data/com.termux/files/usr/bin/r /sdcard/
```

Make it executable (if running via Termux):

```bash
chmod +x /sdcard/r
```

Run from SD card:

```bash
bash /sdcard/r echo Hello
bash /sdcard/r 68 65 6C 6C 6F 0A
```

> ⚠️ Direct execution from `/sdcard` may fail due to `noexec` mount restrictions. Always use `bash /sdcard/r`.

---

## Notes

- Unquoted hex input is supported.
- Normal bash commands still work with multiple arguments.
- Ctrl+D (`0x04`) and Ctrl+C (`0x03`) cannot be executed as commands in bash — they must be sent to stdin of a program.