# 🔍 System Information

[⬅ Getting Help](getting-help.md) · [🏠 Linux Fundamentals](README.md)

> Before working on any Linux system, find out **who you are, where you are and what is running**.

**Jump to:** [Command map](#-command-map) · [SSH](#-logging-in-with-ssh) · [hostname, whoami, id](#-who-and-where) · [uname](#-uname) · [Quiz](#-self-quiz)

💡 Click any **▶** arrow to open a section. Stuck on a command? See [Getting Help](getting-help.md).

---

## 🧰 Command map

```mermaid
flowchart LR
    R(("System<br/>info")) --> U["User<br/>whoami, id, who"]
    R --> S["System<br/>hostname, uname, env, pwd"]
    R --> N["Network<br/>ip, ifconfig, ss, netstat"]
    R --> P["Processes and files<br/>ps, lsof"]
    R --> H["Hardware<br/>lsblk, lsusb, lspci"]
```

<details open>
<summary><b>👤 User and system</b></summary>

| Command | What it shows |
|---------|---------------|
| `whoami` | Your current username |
| `id` | Your user ID, group ID and groups |
| `who` | Who is logged in |
| `hostname` | The computer's name (it can also set it) |
| `uname` | Kernel, system and hardware details |
| `pwd` | The folder you are in |
| `env` | Environment variables (it can also run a command with changed ones) |

</details>

<details>
<summary><b>🌐 Network</b></summary>

| Command | What it shows | Note |
|---------|---------------|------|
| `ip` | Interfaces, addresses, routes and tunnels | Modern tool |
| `ifconfig` | Network interface settings | Older, may need installing |
| `ss` | Sockets and connections | Modern tool |
| `netstat` | Network status | Older, may need installing |

```bash
ip a         # addresses on every interface
ip route     # routing table
ss -tuln     # listening TCP and UDP ports, as numbers
```

</details>

<details>
<summary><b>⚙️ Processes, files and hardware</b></summary>

| Command | What it shows |
|---------|---------------|
| `ps` | Running processes |
| `lsof` | Open files |
| `lsblk` | Block devices such as disks and partitions |
| `lsusb` | USB devices |
| `lspci` | PCI devices |

```bash
ps aux           # all processes
lsblk            # disks as a tree
sudo lsof -i     # open network connections
```

</details>

---

## 🔌 Logging in with SSH

**SSH (Secure Shell)** lets you run commands on a remote computer over an encrypted connection. It needs no graphical interface, so it is light and fast.

```bash
ssh htb-student@<IP-address>
```

```mermaid
sequenceDiagram
    participant Y as Your computer
    participant T as Remote machine
    Y->>T: Connect with ssh
    T->>Y: Send host key
    Note over Y: Check and accept the fingerprint
    Y->>T: Log in with password or key
    T->>Y: Shell prompt
    Y->>T: Commands
    T->>Y: Output
```

<details>
<summary><b>💡 First connection tips</b></summary>

- On the first connection SSH shows the server's **fingerprint** and asks you to confirm it.
- Nothing appears on screen while you type a password. That is normal.
- Type `exit` to close the session.

</details>

---

## 👤 Who and where

### `hostname`

Prints the name of the computer you are logged in to.

```console
user@htb[/htb]$ hostname
nixfund
```

### `whoami`

Prints your username. It works on Linux and Windows. In a security assessment, it is one of the first checks after getting a shell.

```console
user@htb[/htb]$ whoami
cry0l1t3
```

### `id`

Goes further than `whoami`: it shows your IDs and every group you belong to.

```console
user@htb[/htb]$ id
uid=1000(cry0l1t3) gid=1000(cry0l1t3) groups=1000(cry0l1t3),1337(hackthebox),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),116(lpadmin),126(sambashare)
```

| Part | Meaning |
|------|---------|
| `uid` | User ID |
| `gid` | Primary group ID |
| `groups` | All groups the user belongs to |

<details>
<summary><b>🚨 Which groups here deserve attention?</b></summary>

| Group | Why it matters |
|-------|----------------|
| `sudo` | May run some or all commands as `root` |
| `adm` | Can read many log files in `/var/log`, which may hold sensitive data |
| `hackthebox` | Not a standard group, so find out what it grants |

A tester sees possible privilege escalation. An administrator sees permissions to review: remove anything the user does not need.

</details>

### ID ranges

Every user has a **UID** and every group has a **GID**. The number hints at what kind of account it is.

```mermaid
flowchart LR
    A["0<br/>root"] --- B["1 to 999<br/>system accounts"] --- C["1000 to 59999<br/>regular users"] --- D["65534<br/>nobody"]
```

| UID / GID | Used for | Examples |
|-----------|----------|----------|
| `0` | The `root` user and group | `root` |
| `1` to `99` | Fixed system accounts and groups | `adm` (4), `sudo` (27) |
| `100` to `999` | System accounts created as software is installed | `lpadmin` (116), `sambashare` (126) |
| `1000` to `59999` | Regular users and groups | `cry0l1t3` (1000), `hackthebox` (1337) |
| `65534` | Account with minimal rights | `nobody` |

> These are the **Debian and Ubuntu** defaults. Other distributions can differ, and group numbers such as `27` for `sudo` are not the same everywhere.

<details>
<summary><b>🧪 Try it: check the ranges on your system</b></summary>

```bash
grep -E '^(SYS_)?[UG]ID_(MIN|MAX)' /etc/login.defs   # configured ranges
id -u                                                # your UID
awk -F: '$3 >= 1000 && $3 < 65534 {print $3, $1}' /etc/passwd   # regular users
```

</details>

<details>
<summary><b>❓ Quick check: which UID does root have?</b></summary>

`0`. The system grants root's powers based on this number, not on the name.

</details>

---

## 🧬 uname

`uname` prints system information. With no option it prints only the kernel name.

| Option | Prints |
|--------|--------|
| `-a` | All of the information |
| `-s` | Kernel name |
| `-n` | Network hostname |
| `-r` | Kernel release |
| `-v` | Kernel version (build details) |
| `-m` | Machine hardware type |
| `-p` | Processor type (not portable) |
| `-i` | Hardware platform (not portable) |
| `-o` | Operating system |

```console
user@htb[/htb]$ uname -a
Linux box 4.15.0-99-generic #100-Ubuntu SMP Wed Apr 22 20:32:56 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux
```

<details>
<summary><b>🔬 Read that line piece by piece</b></summary>

| Piece | Meaning |
|-------|---------|
| `Linux` | Kernel name |
| `box` | Hostname |
| `4.15.0-99-generic` | Kernel release |
| `#100-Ubuntu SMP Wed Apr 22 20:32:56 UTC 2020` | Kernel version |
| `x86_64` (first) | Machine |
| `x86_64` (second) | Processor |
| `x86_64` (third) | Hardware platform |
| `GNU/Linux` | Operating system |

`-a` leaves out processor and hardware platform if they are unknown.

</details>

### Kernel release and security

```console
user@htb[/htb]$ uname -r
4.15.0-99-generic
```

```mermaid
flowchart LR
    A["uname -r"] --> B["Note the release"]
    B --> C["Search for known<br/>vulnerabilities"]
    C --> D["Check the distro's<br/>security notices"]
    D --> E["Patch, or report"]
```

> ⚠️ A version number alone does not prove a system is vulnerable, because distributions often add security fixes without changing the main version. Only test systems you have permission to test.

---

## 🏋 Practice

Run these on your lab machine and write down what you find:

- [ ] Your username and groups
- [ ] The hostname
- [ ] The kernel release
- [ ] Your current folder and home folder
- [ ] The network interfaces
- [ ] The disks

<details>
<summary><b>Show the commands</b></summary>

```bash
id
hostname
uname -r
pwd; echo "$HOME"
ip a
lsblk
```

</details>

---

## ❓ Self-quiz

**1. Which command shows your groups?**
<details><summary>Show answer</summary>

`id`

</details>

**2. Which option of `uname` shows the kernel release?**
<details><summary>Show answer</summary>

`-r`

</details>

**3. Which tools are the modern replacements for `ifconfig` and `netstat`?**
<details><summary>Show answer</summary>

`ip` and `ss`.

</details>

**4. Why is membership of the `sudo` group important?**
<details><summary>Show answer</summary>

The user may be able to run commands as `root`.

</details>

**5. Which protocol gives you a shell on a remote machine securely?**
<details><summary>Show answer</summary>

SSH.

</details>

**6. Which command lists block devices?**
<details><summary>Show answer</summary>

`lsblk`

</details>
