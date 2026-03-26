# tc

Run multiple commands / multitask in Termux.

> ⚡ Part of **termux-miscellaneous**

---

## 📌 Description

`tc` (task control) lets you execute multiple commands from a single line.

It simplifies multitasking and quick command batching.

---

## ⚡ Usage

```bash
tc command1 command2 command3
```

---

## 🧪 Example

```bash
tc "echo Hello" "date" "ls"
```

Output:

```
Hello
Fri Mar ...
file1 file2
```

---

## 🧠 What it does

- Accepts multiple commands
- Executes them sequentially or in parallel (depends on implementation)
- Reduces need for manual chaining (`;`, `&&`, `&`)

---

## 🔧 Behavior

### Sequential mode
Commands run one after another:

```bash
cmd1
cmd2
cmd3
```

---

### Parallel mode (if supported)
Commands run simultaneously:

```bash
cmd1 &
cmd2 &
cmd3 &
wait
```

---

## 📁 Notes

- Use quotes for commands with spaces
- Useful for automation and quick workflows
- Works in Termux shell environment

---

## ⚠️ Limitations

- Output may mix in parallel mode
- Complex shell features may not fully work
- Depends on underlying shell behavior

---

## 🚀 Tips

Run extraction + message together:

```bash
tc "x file.zip" "echo Done"
```

Quick system info:

```bash
tc "date" "uptime" "whoami"
```

---

## 🧩 Related

- [[c]] → custom shell  
- [[ns]] → run scripts without shebang  
- [[x]] → extract archives