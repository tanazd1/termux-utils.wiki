# x

Extract archives easily.

> ⚡ Part of **termux-miscellaneous**

---

## 📌 Description

`x` is a simple extraction tool that automatically detects archive types
and extracts them using the correct command.

No need to remember different extraction commands.

---

## ⚡ Usage

```bash
x file
``` 
🧪 Examples
Bash
x archive.zip
x file.tar.gz
x data.tar.xz
🧠 Supported formats
.zip
.tar
.tar.gz
.tar.xz
.gz
.bz2 (if supported)
🔧 What it does
Detects file type
Runs correct extraction command
Extracts into current directory
📁 Notes
Requires relevant tools (unzip, tar, etc.)
Output goes to current folder
⚠️ Errors
If format is unsupported:

Unsupported file type
🚀 Tips
Use instead of remembering:
unzip
tar -xvf
tar -xzf
Works great for quick extraction