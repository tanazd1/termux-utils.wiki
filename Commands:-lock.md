# Termux Lock Script Wiki

## Overview

**`lock`** is a secure terminal lock script for Termux that:

- Locks the terminal until a password is entered.
- Supports **emergency mode** for quick access (`-e`).
- Supports **forgot password reset** (`-x`).
- Rate-limits password attempts to prevent brute-force attacks.
- Fully self-contained with no external dependencies except `sha256sum` and `cut`.

It is designed to run in **any login shell**, making Termux safe even if someone opens it while you’re away.

---

## Features

| Feature | Description |
|---------|-------------|
| Lock Terminal | Locks every shell until password is entered. |
| Password Set | `lock -s` sets a new password. |
| Clear Password | `lock -c` clears password and logs. |
| Emergency Mode | Type `-e` at the password prompt to run up to 50 commands. |
| Forgot Password | Type `-x` at the prompt to reset the password immediately. |
| Rate Limit | Max 15 password attempts per 60 seconds to prevent brute force. |
| Temp Storage | Password and logs stored in `$PREFIX/opt/lock`. |
| Full Shebang | Uses `#!/data/data/com.termux/files/usr/bin/bash`. |

---

## Installation

1. **Copy the script to Termux bin directory:**

```bash
mkdir -p $PREFIX/bin
cp lock $PREFIX/bin/
chmod +x $PREFIX/bin/lock
```

2. **Optional:** Add to `.bashrc` or `.zshrc` to lock terminal on every login:

```bash
echo "lock" >> ~/.bashrc
```

---

## Usage

### Commands

```bash
lock -s   # Set a new password
lock -c   # Clear password and logs
lock      # Lock terminal (password prompt appears)
```

### Password Prompt Behavior

- `[sudo] password for $USER:` appears on every lock.
- **Type your password** → unlock.
- **Type `-e`** → enter emergency mode (50 commands max).
- **Type `-x`** → forgot password flow → reset password immediately.

### Emergency Mode

- After typing `-e`, you get an interactive prompt:

```bash
emergency> ls
emergency> whoami
...
```

- Max 50 commands before the terminal locks again automatically.

### Forgot Password

- Typing `-x` at the prompt triggers:

```
Forgot Password triggered.
Please set a new password.
```

- You can set a new password immediately.

---

## Files and Storage

| File | Purpose |
|------|---------|
| `$PREFIX/opt/lock/Lockfile` | Stores hashed password (`sha256sum`) |
| `$PREFIX/opt/lock/attempts.log` | Logs timestamps of password attempts |
| `$PREFIX/opt/lock/emergency_count` | Tracks commands in emergency mode |

All files are **created automatically** by the script.  

---

## Dependencies

- `bash` (Termux default)
- `sha256sum` (comes with Termux coreutils)
- `cut` (coreutils)

> No need for `awk` — all hashing uses `cut` for compatibility.

---

## Rate Limiting

- Password attempts are limited to **15 per 60 seconds**.
- Prevents brute force attacks.
- Emergency mode bypasses attempts but is limited to **50 commands max**.

---

## Security Notes

- Password is **stored hashed with SHA256**.  
- Emergency mode and forgot password are **available directly at prompt** but can optionally be secured with a secret key (future feature).  
- Logs and Lockfile are stored in `$PREFIX/opt/lock` and protected with `chmod 600`.

---

## Backup

To backup your `lock` script:

```bash
cp $PREFIX/bin/lock /sdcard/lock
```

- Saves a copy to internal storage for safekeeping or sharing.

---

## Troubleshooting

- If `awk: command not found` occurs, script is already **awk-free** using `cut`.  
- If emergency commands stop working, check `$PREFIX/opt/lock/emergency_count`.  
- If too many attempts occur, wait 60 seconds before retrying.