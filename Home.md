# Termux Miscellaneous — Yohan’s Inventor Suite

![GitHub stars](https://img.shields.io/github/stars/tanazd1/termux-miscellaneous?style=social&color=yellow)
![GitHub forks](https://img.shields.io/github/forks/tanazd1/termux-miscellaneous?style=social&color=blue)
![GitHub issues](https://img.shields.io/github/issues/tanazd1/termux-miscellaneous?style=social&color=red)
![GitHub license](https://img.shields.io/github/license/tanazd1/termux-miscellaneous?color=green)
![Last commit](https://img.shields.io/github/last-commit/tanazd1/termux-miscellaneous?color=orange)

---

## 🚀 Overview

This is **Yohan’s personal Termux toolbox**, a set of **custom utilities and inventions** for running scripts, managing archives, and experimenting inside Termux.  

> Only **5 humans in history** have invented a C shell — and **you’re reading the wiki of the youngest one** 😎.  

---

## 🛠 Tools / Inventions

### 1️⃣ `c` — The C Shell
- A **fully working C shell** for Termux.  
- Run commands, test experiments, explore, and automate.  
- Only 4 other humans ever thought of building a C shell.  

**Example:**
```bash
~ $ c
Welcome to C shell v1
>>> printf("Hello, World!\n")
Hello, World!
>>> exit
Exiting C shell
```

---

### 2️⃣ `x` — Extract Archive Tool
- Automatically extracts any common archive format: `.tar.gz`, `.zip`, `.tar.bz2`, etc.  
- Makes archive handling **fast and effortless**.  

**Example:**
```bash
~ $ x test.tar.gz
# Extracts automatically
```

---

### 3️⃣ `ns` — No Shebang Script Runner
- Run scripts **without a shebang** line.  
- Perfect for quick tests or snippets without modifying files.  

**Example:**
```bash
~ $ ns myscript
# Runs myscript.sh or myscript.py without #!/bin/bash
```

---

### 4️⃣ `tc` — Parallel Job Runner
- Run commands in **parallel threads**, with numeric or letter ranges.  
- Supports placeholders `{#}`, `{}`, and `{thread}` for advanced automation.  

**Example:**
```bash
~ $ tc -j2 "echo Job {#} running on thread {thread}"
```

---

## 📦 Releases
- Download **tarballs / zips** from GitHub Releases.  
- Restore your environment anytime if your local copy is lost or corrupted.  

---

## 📸 Demo

![Demo of C shell and x working](demo.png)

---

## 📜 License
This repository is **MIT Licensed**, free to use and experiment with.

---

## ⚡ Notes
- Created and maintained by **Yohan**, the youngest C shell inventor and independent developer.  
- Tools are **fully Termux-ready**, lightweight, and experimental.