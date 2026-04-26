# 🧭 Bash PATH Explained — How Linux Finds Commands (2026)

![Linux](https://img.shields.io/badge/Linux-Guide-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green)
![Updated](https://img.shields.io/badge/Updated-2026-orange)
![Focus](https://img.shields.io/badge/Focus-Bash%20PATH-important)

> Ever wondered how Linux knows where commands like `ls` or `python` live?  
> It’s all controlled by the `$PATH` — and understanding it fixes many “command not found” errors.

📖 **[Full Guide (lookup order + examples + fixes → linuxteck.com)](https://www.linuxteck.com/bash-path-explained-command-lookup/?utm_source=github&utm_medium=repo&utm_campaign=path-guide)**

---

## ⚡ 1-Minute Understanding

If you remember just this:

- `$PATH` = list of directories where Linux looks for commands  
- Order matters — first match wins  
- Missing path = “command not found”  

💡 Fix the PATH → fix the problem.

---

## 🖼️ Preview

> How Bash searches commands using PATH

![Preview](https://github.com/linuxteck/bash-path-explained-command-lookup/blob/main/Bash-Part-2.png)

---

## 🧠 Why This Guide Exists

Many Linux errors come from misunderstanding `$PATH`.  
Once you understand it, debugging becomes much easier.

This guide helps you:
- Understand command lookup order  
- Fix missing command issues  
- Customize your environment  

---

## 🔄 Command Lookup Order

When you run a command, Bash checks in this order:

1. Aliases  
2. Functions  
3. Built-in commands  
4. `$PATH` directories  

👉 If not found → error.

---

## 👉 Want full explanation with real examples?  
Read here:  
https://www.linuxteck.com/bash-path-explained-command-lookup/?utm_source=github&utm_medium=repo

---

## 🚀 Check Your PATH (Copy-Paste Ready)

```bash
# Show PATH
echo $PATH

# Show each directory line-by-line
echo $PATH | tr ':' '\n'

# Find command location
which python
whereis python
```

---

## 🧪 Fix “Command Not Found”

```bash
# Add directory to PATH temporarily
export PATH=$PATH:/new/path

# Add permanently (example)
echo 'export PATH=$PATH:/new/path' >> ~/.bashrc

# Reload config
source ~/.bashrc
```

---

## 🎯 When Should You Use This?

```bash
# Command not found errors
# Custom tool installations
# Dev environment setup
# Debugging scripts
```

---

## 🎯 Who Gets the Most Value

| You Are | Benefit |
|---------|--------|
| 🟢 Beginner | Understand command execution |
| 🔵 Sysadmin | Fix system issues faster |
| 🔴 DevOps Engineer | Manage environments |
| 🟡 Developer | Configure tools properly |

---

## 🔗 More LinuxTeck Guides You'll Want

> 📂 *Part of the **LinuxTeck Master Series** — practical Linux guides*

- ⚡ https://www.linuxteck.com/modern-linux-tools/
- 📊 https://www.linuxteck.com/linux-logging-best-practices/
- 🔐 https://www.linuxteck.com/uefi-secure-boot-linux/
- 🔤 https://www.linuxteck.com/sort-command-in-linux/
- 🔍 https://github.com/linuxteck?tab=repositories

---

## ✍️ About LinuxTeck

**https://www.linuxteck.com** publishes practical, real-world Linux guides — no fluff, no filler.  
If you use Linux daily, these guides will save you hours.

⭐ Found this useful? Star this repo — it helps more users understand Linux better  
🔁 Share with your team — especially if they see “command not found” 😄  
👤 https://github.com/linuxteck

---

**Topics:** linux • bash • path • environment-variables • shell • linux-commands • sysadmin • devops • terminal • troubleshooting
