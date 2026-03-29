# Fake `uname` Script – Wiki Page

---

## Overview
The **fake `uname`** script is a Termux utility designed to **mimic the standard `uname` command** for testing, fun, or demonstration purposes.  
> ⚠️ **Caution:** This script is for experimental use only. Do not rely on it for real system information.

---

## Features
- Outputs mock system information (kernel name, version, architecture, etc.)  
- Fully customizable via script variables  
- Lightweight and portable in Termux  
- Safe to run — does not modify system files

---

## Installation
You can download the fake `uname` script directly with `curl`:

```bash
curl -LO https://raw.githubusercontent.com/tanazd2/termux-utils/main/uname
chmod +x uname
./uname
```

Or, install via the full repo:

```bash
git clone https://github.com/tanazd2/termux-utils.git
cd termux-utils
chmod +x uname
./uname
```

---

## Usage
Run the script directly:

```bash
./uname
```

Supports standard-style options (fake outputs):

```bash
./uname -a
```
*(Options are simulated; output is for demonstration only.)*

---

## Configuration
You can customize the output inside the script:

```bash
KERNEL_NAME="Linux"
NODE_NAME="localhost"
KERNEL_RELEASE="6.1.1"
KERNEL_VERSION="#1 SMP PREEMPT Ubuntu"
MACHINE="x86_64"
```

Adjust these variables to show any system info you like.

---

## Why is it slow?
The script runs slower than compiled programs because it **performs each step manually in shell** instead of being written in C.  
This ensures readability and ease of modification but reduces execution speed.

---

## Contributing
- Follow the [CONTRIBUTING.md](https://github.com/tanazd2/termux-utils/blob/main/CONTRIBUTING.md) guidelines  
- Submit pull requests for enhancements, bug fixes, or new features  
- Report issues using [ISSUE_TEMPLATE.md](https://github.com/tanazd2/termux-utils/blob/main/ISSUE_TEMPLATE.md)

---

## References
- Standard `uname` documentation: `man uname`  
- Termux Wiki: [Termux Documentation](https://wiki.termux.com/wiki/Main_Page)

---

## License
This script is covered under the **LICENSE** of the `termux-utils` repo (MIT, Apache 2.0, GPL-3.0, etc.)