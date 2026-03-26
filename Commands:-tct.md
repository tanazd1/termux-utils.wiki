# tct

Test utility for `tc`.

> ⚡ Part of **termux-miscellaneous**

---

## 📌 Description

`tct` (test tc) is a helper command used to test and demonstrate
the behavior of the `tc` command.

It is mainly used for debugging, validation, and experimentation.

---

## ⚡ Usage

```bash
tct
```

---

## 🧪 Example

```bash
tct
```

Output (example):

```
Running test tasks...
Task 1 done
Task 2 done
All tasks completed
```

---

## 🧠 What it does

- Runs predefined test commands
- Demonstrates how `tc` executes tasks
- Helps verify that `tc` is working correctly

---

## 🔧 Behavior

May internally run something like:

```bash
tc "echo Task 1" "echo Task 2"
```

or other test workloads.

---

## 📁 Notes

- Mainly for development and testing
- Safe to run anytime
- No arguments required

---

## ⚠️ Limitations

- Not meant for general-purpose use
- Output depends on implementation

---

## 🚀 Tips

Use after installing or modifying `tc`:

```bash
tct
```

If output looks correct → `tc` is working properly.

---

## 🧩 Related

- [[tc]] → multitask commands  
- [[c]] → custom shell  
- [[ns]] → run scripts without shebang  
- [[x]] → extract archives  
- [[cdt]] → run commands in other directories  
- [[su]] → lightweight su-like command