# 🆘 Getting Help in Linux

[⬅ Terminal Emulators and the Shell](terminal-and-shell.md) · [🏠 Linux Fundamentals](README.md)

> Nobody remembers every option. The real skill is **knowing how to look it up**.

**Jump to:** [First command](#-first-command-ls) · [Which help?](#-which-help-should-i-use) · [man](#-man-pages) · [--help and -h](#-quick-help) · [apropos](#-apropos-search-by-keyword) · [Quiz](#-self-quiz)

💡 Click any **▶** arrow to open a section.

---

## 📂 First command: `ls`

`ls` lists the files and folders in the current folder, or in one you name.

```console
user@htb[/htb]$ ls
cacert.der  Documents  Music     Public     Videos
Desktop     Downloads  Pictures  Templates
```

<details>
<summary><b>🧪 Try it: useful ls options</b></summary>

```bash
ls -l          # long list with permissions, owner, size and date
ls -a          # include hidden files (names starting with a dot)
ls -lh         # long list with readable sizes such as K and M
ls /etc        # list another folder
```

</details>

---

## 🧭 Which help should I use?

```mermaid
flowchart TD
    Q{"What do you know?"}
    Q -->|"Not the command name"| A["apropos keyword"]
    Q -->|"The command name"| B{"How much detail?"}
    B -->|"Full manual"| M["man command"]
    B -->|"Quick list of options"| H["command --help"]
    A --> M
```

| Need | Use | Example |
|------|-----|---------|
| Full manual | `man <tool>` | `man ls` |
| Quick option list | `<tool> --help` | `ls --help` |
| Short help, in some tools | `<tool> -h` | `curl -h` |
| Find a tool by keyword | `apropos <keyword>` | `apropos sudo` |
| Break down a long command | [explainshell.com](https://explainshell.com/) | Paste the command there |

---

## 📖 Man pages

**Man** is short for **manual**. It gives the detailed documentation for a command.

```bash
man ls
```

A man page is usually laid out like this:

| Heading | Tells you |
|---------|-----------|
| **NAME** | The command and a one-line summary |
| **SYNOPSIS** | How to type it. `[ ]` means optional, `...` means you can repeat it |
| **DESCRIPTION** | What it does, followed by its options |

So `ls [OPTION]... [FILE]...` means: `ls`, then any number of options, then any number of files.

### Keys inside a man page

| Key | Action |
|-----|--------|
| <kbd>Space</kbd> | Next page |
| <kbd>b</kbd> | Previous page |
| <kbd>/</kbd> then a word | Search |
| <kbd>n</kbd> | Next search match |
| <kbd>h</kbd> | Help on these keys |
| <kbd>q</kbd> | Quit |

<details>
<summary><b>🔢 What does the number in <code>ls(1)</code> mean?</b></summary>

It is the manual **section**.

| Section | Covers |
|---------|--------|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions |
| 5 | File formats and configuration files |
| 8 | System administration commands |

```bash
man 5 passwd   # the /etc/passwd file format
man 1 passwd   # the passwd command
```

</details>

---

## ⚡ Quick help

For a short list of options, without reading the whole manual:

```bash
ls --help
curl -h
```

> ⚠️ **`-h` does not always mean help.** In `ls`, `-h` means *human-readable sizes*. When unsure, try `--help`.

<details>
<summary><b>🐚 When <code>man</code> has no page: shell built-ins</b></summary>

Some commands, such as `cd`, are part of the shell itself.

```bash
type cd     # shows that cd is a shell builtin
help cd     # Bash help for builtins
type ls     # shows whether ls is a program or an alias
```

</details>

---

## 🔎 apropos: search by keyword

Every man page has a short description. `apropos` searches those descriptions for your keyword.

```console
user@htb[/htb]$ apropos sudo
sudo (8)             - execute a command as another user
sudoedit (8)         - execute a command as another user
sudoers (5)          - default sudo security policy plugin
visudo (8)           - edit the sudoers file
...
```

```mermaid
flowchart LR
    K["Your keyword"] --> S["apropos searches<br/>man page descriptions"]
    S --> R["List of matching pages"]
    R --> M["Open one with man"]
```

<details>
<summary><b>🧪 Try it: related commands</b></summary>

```bash
man -k sudo     # same search as apropos
whatis ls       # one-line description of one command
```

If `apropos` reports nothing appropriate for every word, the search index may need building:

```bash
sudo mandb
```

</details>

---

## 🏋 Practice

- Open `man ls` and find the option that sorts by file size.
- Use `apropos` to find a command that copies files.
- Use `--help` to see what `mkdir -p` does.

<details>
<summary><b>Check your answers</b></summary>

- `ls -S` sorts by size, largest first.
- `cp` copies files and directories.
- `mkdir -p` creates missing parent folders and does not complain if the folder exists.

</details>

---

## ❓ Self-quiz

**1. Which command opens the full manual for `ls`?**
<details><summary>Show answer</summary>

`man ls`

</details>

**2. How do you leave a man page?**
<details><summary>Show answer</summary>

Press <kbd>q</kbd>.

</details>

**3. You want a tool but don't know its name. What do you use?**
<details><summary>Show answer</summary>

`apropos` with a keyword.

</details>

**4. Does `ls -h` show help?**
<details><summary>Show answer</summary>

No. It asks for human-readable sizes, and shows them when used with `-l`. Use `ls --help`.

</details>

**5. Which website explains a long command piece by piece?**
<details><summary>Show answer</summary>

[explainshell.com](https://explainshell.com/)

</details>
