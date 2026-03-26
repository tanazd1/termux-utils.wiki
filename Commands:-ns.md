# ns

Run scripts without a shebang.

> ⚡ Part of **termux-miscellaneous**

---

## 📌 Description

`ns` (no-shebang) allows you to run scripts that do not have a shebang (`#!`) line.

Normally, scripts need something like:

```bash
#!/data/data/com.termux/files/usr/bin/bash
```
With ns, this is not required.
⚡ Usage
Bash
ns script
🧪 Example
Script without shebang:
Bash
echo Hello from ns
Run:
Bash
ns test.sh
Output:

Hello from ns
🧠 What it does
Takes a file as input
Runs it using a shell (usually bash)
Ignores the need for a shebang line
🔧 Behavior
Equivalent to:
Bash
bash script
📁 Notes
File does NOT need executable permission
Works with .sh or any plain text script
Useful for quick testing
⚠️ Limitations
Only works with scripts compatible with the chosen shell
Not suitable for binaries
🚀 Tips
Use for quick scripts
Useful when copying code from the internet
Saves time adding shebangs