# 🐧 Linux Fundamentals: Study Notes

> Linux in one line: **small tools, plain text, everything is a file.**

**Jump to:** [Philosophy](#-philosophy) · [Components](#-components) · [Architecture](#-architecture) · [File system](#-file-system-hierarchy) · [Quiz](#-self-quiz) · [Cheat sheet](#-one-minute-cheat-sheet)

💡 Click any **▶** arrow to open a section.

---

## 🧠 Philosophy

Linux favours **simplicity, modularity and openness**: build small programs that each do one job well, then combine them.

```mermaid
mindmap
  root((Linux philosophy))
    Everything is a file
    Small single purpose programs
    Chain programs together
    Avoid captive interfaces
    Config in text files
```

| # | Principle | What it means |
|---|-----------|---------------|
| 1 | **Everything is a file** | Devices, processes and network connections can be read and written with file-style tools |
| 2 | **Small, single-purpose programs** | Each tool does one thing |
| 3 | **Chain programs together** | Combine tools to solve bigger tasks |
| 4 | **Avoid captive user interfaces** | The shell comes first and gives you more control |
| 5 | **Configuration in text files** | Settings are readable and editable, e.g. `/etc/passwd` lists users |

### Chaining in action

This pipeline counts which login shells the accounts on a system use:

```bash
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr
```

```mermaid
flowchart LR
    A[("/etc/passwd")] --> B["cut<br/>take field 7"]
    B -->|pipe| C["sort<br/>group equal lines"]
    C -->|pipe| D["uniq -c<br/>count each"]
    D -->|pipe| E["sort -nr<br/>biggest first"]
```

<details>
<summary><b>🧪 Try it: "everything is a file"</b></summary>

```bash
cat /proc/cpuinfo          # CPU details, read like a file
cat /proc/uptime           # seconds since boot
ls -l /dev/null /dev/zero  # devices listed like files
echo "gone" > /dev/null    # write to a device that discards input
```

</details>

---

## 🧩 Components

```mermaid
flowchart TB
    P([Power on]) --> B["Bootloader<br/>e.g. GRUB"]
    B --> K["OS kernel"]
    K --> D["Daemons<br/>background services"]
    D --> S["Shell<br/>text interface"]
    D --> G["Graphics server<br/>X or Wayland"]
    G --> W["Desktop environment<br/>GNOME, KDE, MATE"]
    S --> U["Utilities and applications"]
    W --> U
```

*A simplified startup order.*

<details>
<summary><b>🚀 Bootloader</b></summary>

Code that guides the boot process and starts the operating system. Parrot Linux uses **GRUB**.

</details>

<details>
<summary><b>⚙️ OS kernel</b></summary>

The main part of the operating system. It manages hardware resources, including input and output devices.

```bash
uname -r   # show the running kernel version
```

</details>

<details>
<summary><b>👻 Daemons</b></summary>

Background services that keep key functions working, such as scheduling, printing and multimedia. They start at boot or login.

```bash
systemctl list-units --type=service --state=running   # on systemd distros
```

</details>

<details>
<summary><b>💻 Shell</b></summary>

The command-line interpreter: you type commands and it asks the OS to carry them out. Common shells: **Bash, Zsh, Fish, Ksh, Tcsh/Csh**.

```bash
echo $SHELL   # your default shell
```

</details>

<details>
<summary><b>🖼️ Graphics server</b></summary>

Provides the graphical subsystem. The classic one is the **X server** (X Window System), which can run programs locally or remotely. Many modern distros now use **Wayland**.

</details>

<details>
<summary><b>🪟 Window manager and desktop environment</b></summary>

The graphical user interface (GUI). A **window manager** places and decorates windows. A **desktop environment** (GNOME, KDE, MATE, Cinnamon, Unity) bundles a window manager with apps such as file and web browsers.

</details>

<details>
<summary><b>🧰 Utilities</b></summary>

Programs that do particular jobs for the user or for another program.

</details>

---

## 🏗️ Architecture

```mermaid
flowchart TB
    USER([You]) --> UT["System utilities<br/>the OS features you use"]
    UT --> SH["Shell<br/>command line interface"]
    SH --> KE["Kernel<br/>manages and virtualizes resources"]
    KE --> HW["Hardware<br/>CPU, RAM, disks, peripherals"]
```

*A learning model: programs can also ask the kernel for services directly, without a shell.*

| Layer | Role |
|-------|------|
| **System utility** | Makes the operating system's functions available to the user |
| **Shell** | Takes your commands and passes requests on to the kernel |
| **Kernel** | Gives each process its own virtual resources and prevents conflicts between processes |
| **Hardware** | RAM, hard drive, CPU and peripheral devices |

---

## 🌳 File System Hierarchy

Linux uses a single tree that starts at `/` (the **root**). The layout is described by the [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/fhs.shtml).

```mermaid
flowchart LR
    R(("/")) --> SYS["Boot and system"]
    R --> PRG["Programs and libraries"]
    R --> USR["Users"]
    R --> MNT["Mount points"]
    R --> RUN["Live and changing data"]

    SYS --> boot["/boot"]
    SYS --> etc["/etc"]
    SYS --> dev["/dev"]

    PRG --> bin["/bin"]
    PRG --> sbin["/sbin"]
    PRG --> lib["/lib"]
    PRG --> usr["/usr"]
    PRG --> opt["/opt"]

    USR --> home["/home"]
    USR --> root["/root"]

    MNT --> media["/media"]
    MNT --> mnt["/mnt"]

    RUN --> var["/var"]
    RUN --> tmp["/tmp"]
    RUN --> run["/run"]
    RUN --> proc["/proc"]
    RUN --> sysd["/sys"]
```

*The groups are a memory aid, not real folders.*

<details>
<summary><b>⚙️ Boot and system</b></summary>

| Path | Contents |
|------|----------|
| `/boot` | Bootloader files, kernel and other files needed to boot |
| `/etc` | System-wide configuration files, including many for installed apps |
| `/dev` | Device files for accessing hardware |

</details>

<details>
<summary><b>📦 Programs and libraries</b></summary>

| Path | Contents |
|------|----------|
| `/bin` | Essential command binaries |
| `/sbin` | System administration binaries |
| `/lib` | Shared libraries needed to boot |
| `/usr` | Most programs, libraries and manual pages |
| `/opt` | Optional third-party software |

> On many modern distros, `/bin`, `/sbin` and `/lib` are links into `/usr`.

</details>

<details>
<summary><b>👤 Users</b></summary>

| Path | Contents |
|------|----------|
| `/home` | A personal folder for each regular user |
| `/root` | The home folder of the `root` (administrator) user |

> ⚠️ `/` is the root **of the file system**. `/root` is the root **user's home**.

</details>

<details>
<summary><b>🔌 Mount points</b></summary>

| Path | Contents |
|------|----------|
| `/media` | Removable media such as USB drives |
| `/mnt` | Temporary mount point for file systems |

</details>

<details>
<summary><b>🔄 Live and changing data</b></summary>

| Path | Contents |
|------|----------|
| `/var` | Data that changes: logs, mail, web files, cron files |
| `/tmp` | Temporary files. Often cleared at boot, so keep nothing important here |
| `/run` | Runtime data for services since the last boot |
| `/proc` | Virtual files describing processes and the kernel |
| `/sys` | Virtual files describing devices and drivers |

</details>

---

## ❓ Self-quiz

Answer first, then open the arrow.

**1. Which file lists the users on a system?**
<details><summary>Show answer</summary>

`/etc/passwd`

</details>

**2. Which component manages hardware resources?**
<details><summary>Show answer</summary>

The **kernel**.

</details>

**3. What is a background service called?**
<details><summary>Show answer</summary>

A **daemon**.

</details>

**4. Where do log files usually live?**
<details><summary>Show answer</summary>

`/var`, mostly in `/var/log`.

</details>

**5. What is the difference between `/` and `/root`?**
<details><summary>Show answer</summary>

`/` is the top of the file system. `/root` is the home folder of the `root` user.

</details>

**6. Where would a USB drive usually appear?**
<details><summary>Show answer</summary>

Under `/media`.

</details>

**7. Why keep programs small and single-purpose?**
<details><summary>Show answer</summary>

So they can be combined in many ways, for example with pipes.

</details>

---

## ⚡ One-minute cheat sheet

| Remember | Answer |
|----------|--------|
| Starts the OS | Bootloader (GRUB) |
| Core of the OS | Kernel |
| Background services | Daemons |
| Text interface | Shell |
| Top of the tree | `/` |
| Settings | `/etc` |
| Your files | `/home` |
| Logs | `/var/log` |
| Devices | `/dev` |
| Temporary files | `/tmp` |
