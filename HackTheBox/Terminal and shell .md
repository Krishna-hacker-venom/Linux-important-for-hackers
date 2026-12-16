# 💻 Terminal Emulators and the Shell

[⬅ Back to Linux Fundamentals](README.md)

**Jump to:** [Terminal and shell](#-terminal-vs-shell) · [The prompt](#-reading-the-prompt) · [PS1 symbols](#-prompt-symbols-ps1) · [Customise](#-customise-your-prompt) · [Quiz](#-self-quiz)

💡 Click any **▶** arrow to open a section.

---

## 🐚 Terminal vs shell

| Term | What it is | Examples |
|------|------------|----------|
| **Terminal** | Originally a physical screen and keyboard connected to a computer | VT100 |
| **Terminal emulator** | A program that acts like a terminal inside a graphical desktop | GNOME Terminal, Konsole, xterm, Alacritty, kitty |
| **Shell** | The program inside the terminal that reads and runs your commands | Bash, Zsh, Fish, Ksh, Tcsh |

```mermaid
flowchart LR
    U([You]) -->|type| T["Terminal emulator<br/>shows text"]
    T --> S["Shell<br/>reads the command"]
    S --> K["Kernel<br/>does the low level work"]
    K --> S
    S --> T
    T -->|output| U
```

---

## 👀 Reading the prompt

The prompt shows that the shell is ready for a command. A common layout is:

```text
<username>@<hostname>[<current folder>]$
```

A normal user in their home folder:

```text
<username>@<hostname>[~]$
```

The `root` user (administrator):

```text
root@<hostname>[/etc]#
```

| Symbol | Meaning |
|--------|---------|
| `~` | Your **home directory**, the folder you start in when you log in |
| `$` | You are a **normal user** |
| `#` | You are **root** |

> Root's home directory is `/root`, so root also sees `~` while inside it.

```mermaid
flowchart TD
    L([Log in]) --> Q{"Are you root?"}
    Q -->|No| D["Prompt ends with $<br/>limited permissions"]
    Q -->|Yes| H["Prompt ends with #<br/>full control, be careful"]
```

<details>
<summary><b>🧪 Try it: who am I, and where?</b></summary>

```bash
whoami     # current username
hostname   # computer name
pwd        # current folder
echo ~     # your home directory
```

</details>

---

## 🔤 Prompt symbols (PS1)

Bash builds the prompt from a variable called **`PS1`**. These codes are replaced with live information.

```bash
echo "$PS1"   # show your current prompt setting
```

<details open>
<summary><b>👤 User, host and shell</b></summary>

| Code | Shows |
|------|-------|
| `\u` | Current username |
| `\h` | Hostname up to the first dot |
| `\H` | Full hostname |
| `\s` | Name of the shell |
| `\v` | Bash version |
| `\V` | Bash version with patch level |
| `\l` | Name of the terminal device |

</details>

<details>
<summary><b>📁 Folder</b></summary>

| Code | Shows |
|------|-------|
| `\w` | Full path of the current folder, with home shortened to `~` |
| `\W` | Only the last part of the current folder |

</details>

<details>
<summary><b>🕒 Date and time</b></summary>

| Code | Shows | Example |
|------|-------|---------|
| `\d` | Date | `Mon Feb 6` |
| `\D{%Y-%m-%d}` | Date in a custom format | `2026-02-06` |
| `\t` | Time, 24-hour with seconds | `14:05:09` |
| `\T` | Time, 12-hour with seconds | `02:05:09` |
| `\@` | Time, 12-hour with AM/PM | `02:05 PM` |
| `\A` | Time, 24-hour without seconds | `14:05` |

</details>

<details>
<summary><b>🔢 Counters and status</b></summary>

| Code | Shows |
|------|-------|
| `\$` | `#` for root, otherwise `$` |
| `\j` | Number of jobs managed by the shell |
| `\!` | History number of this command |
| `\#` | Command number in this session |

</details>

<details>
<summary><b>✨ Formatting and special characters</b></summary>

| Code | Does |
|------|------|
| `\n` | Newline |
| `\r` | Carriage return |
| `\\` | A literal backslash |
| `\a` | Rings the terminal bell |
| `\e` | Escape character, used for colours |
| `\nnn` | The character with octal code `nnn` |
| `\[` | Starts a group of non-printing characters |
| `\]` | Ends that group |

</details>

> These codes are for **Bash**. Other shells such as Zsh use different ones.

---

## 🎨 Customise your prompt

```mermaid
flowchart LR
    A["\u"] --- B["@"] --- C["\h"] --- D["[\w]"] --- E["\$"]
```

*`\u@\h[\w]\$` produces a prompt like `alex@lab[~]$`.*

**Test it first.** This lasts only until you close the terminal:

```bash
PS1='\u@\h[\w]\$ '
```

<details>
<summary><b>🕒 Add the time on its own line</b></summary>

```bash
PS1='\t\n\u@\h[\w]\$ '
```

</details>

<details>
<summary><b>🌈 Add colour</b></summary>

```bash
PS1='\[\e[32m\]\u@\h\[\e[0m\][\w]\$ '
```

`32` is green. Try `31` for red or `34` for blue. Keep colour codes inside `\[` and `\]` so long commands wrap correctly.

</details>

<details>
<summary><b>💾 Make it permanent</b></summary>

Back up your settings, then edit them:

```bash
cp ~/.bashrc ~/.bashrc.bak
nano ~/.bashrc
```

Add your `PS1=...` line at the end, save, then reload:

```bash
source ~/.bashrc
```

</details>

---

## ❓ Self-quiz

**1. What does `~` mean?**
<details><summary>Show answer</summary>

Your home directory.

</details>

**2. Your prompt ends with `#`. Who are you?**
<details><summary>Show answer</summary>

The `root` user.

</details>

**3. What is the difference between `\h` and `\H`?**
<details><summary>Show answer</summary>

`\h` stops at the first dot. `\H` shows the full hostname.

</details>

**4. Which code shows the full current folder?**
<details><summary>Show answer</summary>

`\w`

</details>

**5. Which file keeps your Bash prompt setting for new terminals?**
<details><summary>Show answer</summary>

Usually `~/.bashrc`.

</details>

**6. Is a terminal emulator the same as a shell?**
<details><summary>Show answer</summary>

No. The terminal emulator displays text. The shell runs your commands.

</details>
