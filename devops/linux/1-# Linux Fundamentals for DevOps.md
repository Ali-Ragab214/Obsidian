
## Contents

1. [Part 1: Operating Systems](#part-1-operating-systems)
2. [Part 2: Virtualization](#part-2-virtualization)
3. [Part 3: The Linux File System](#part-3-the-linux-file-system)
4. [Part 4: The Terminal and Basic Commands](#part-4-the-terminal-and-basic-commands)
5. [Part 5: Users, Groups and Service Accounts](#part-5-users-groups-and-service-accounts)
6. [Part 6: File Ownership and Permissions](#part-6-file-ownership-and-permissions)
7. [Part 7: Package Management](#part-7-package-management)
8. [Part 8: Vim Basics](#part-8-vim-basics)
9. [Part 9: Pipes, Redirection and Chaining](#part-9-pipes-redirection-and-chaining)
10. [Part 10: Finding Linux Documentation](#part-10-finding-linux-documentation)
11. [Part 11: Processes](#part-11-processes)
12. [Part 12: Task Scheduling and Service Management](#part-12-task-scheduling-and-service-management)

---
(It is preferred to open it using Obsidian)

# Part 1: Operating Systems

## 1.1 What is an OS?

The **Operating System** is the core software layer that:

- Manages **hardware** (CPU, RAM, disk, devices)
- Manages **software resources** (processes, files, memory)
- Provides **common services** to all programs (printing, networking, file access, drawing windows)

> [!TIP] **Key idea: abstraction**
> 
> The OS sits between applications and hardware. Programs ask for simple things ("write this file") and the OS handles the messy hardware details.

```
┌─────────────────────────┐
│   Applications          │  (Chrome, VS Code, ...)
├─────────────────────────┤
│   Operating System      │  ← abstraction layer
│   (Windows / Linux /    │    - isolates apps from each other
│    macOS / Android)     │    - hides hardware complexity
├─────────────────────────┤
│   Hardware              │  (CPU, RAM, disk, screen, NIC)
└─────────────────────────┘
```

**Isolation:** each app runs in its own protected space. If Chrome crashes, VS Code keeps running — the OS enforces this separation.

## 1.2 Main functions of an OS

### Process management (CPU)

- A **process** = a running program (code + current state: variables, open files, execution position).
- **1 CPU core runs only 1 process at a time.** The OS creates the illusion of multitasking by switching between processes thousands of times per second.
    - Dual-core → 2 processes truly in parallel; quad-core → 4.
- **Scheduling:** the OS decides _which_ process runs next, _when_, and _for how long_.

### Memory management (RAM)

- Allocates RAM to each process and protects one process's memory from others.
- **Swapping:** when RAM fills up, the OS moves memory of _idle_ processes to a **swap area** on disk. Disk is ~1000× slower than RAM, so heavy swapping = lag.

### Storage management (hard drive / secondary memory)

- RAM is **temporary** (lost on power off); disk is **permanent**.
- Example: while editing in VS Code, your work lives in RAM. Clicking **Save** makes the OS write it to disk.
- The OS also manages free space, file placement, and disk-access efficiency.

### File management

- Files live in a **file system**, organized into **directories** in a hierarchy.
- **Unix / Linux / macOS:** a _single tree_ with one root `/`
- **Windows:** _multiple roots_, one per drive (`C:\`, `D:\`, …)

### Device management

- The OS talks to hardware through **device drivers** — small programs translating OS commands into each device's own language (printer, mouse, GPU, NIC…).
- Responsibilities: track connected devices; decide which process gets a device, when, and for how long.

### Security

- Manages **users and permissions**: each user has an account, home directory, and permission set.
- Enforces rules like "this user can read this file but not modify it".

### Networking

- Manages **ports** and **IP addresses**:
    - _Outgoing:_ collects data from apps' ports and sends it to the network.
    - _Incoming:_ receives packets and forwards each to the correct process.

## 1.3 OS components

### The kernel: the heart of the OS

- Core program at the center; everything else is built on top of it.
- **First thing loaded at boot** (by the bootloader).
- Contains: **device drivers**, **scheduler/dispatcher**, **memory manager**, **file system**.
- Main jobs: start processes for apps → allocate resources (CPU, memory, devices) → clean up when an app shuts down.

**How do you "talk" to the kernel?**

- **GUI** — clicking, menus, windows
- **CLI** — typing commands (e.g. Linux terminal)
- Both end up as **system calls** (low-level requests apps make to the kernel).

### The application layer

The user-facing part on top of the kernel.

**Linux: many distributions, ONE kernel**

```
┌──────────────────────────┐
│ Ubuntu, Mint, Debian,    │  ← App layer (distributions)
│ CentOS, Fedora ...       │
├──────────────────────────┤
│ Linux Kernel             │  ← same kernel underneath
├──────────────────────────┤
│ Hardware                 │
└──────────────────────────┘
```

Distributions differ only in the apps, tools, and desktop environments bundled on top. **Android is also Linux-kernel-based** (its app layer is the Android framework):

```
┌──────────────────────────┐
│ User apps (Gmail, etc.)  │
├──────────────────────────┤
│ Android (app layer)      │
├──────────────────────────┤
│ Linux Kernel             │
├──────────────────────────┤
│ Hardware                 │
└──────────────────────────┘
```

- Each OS releases many versions, but the kernel architecture stays consistent.
- **macOS and iOS** use a different kernel: **XNU** (not Linux).
- macOS and Linux are both **Unix-like** → similar command line and file structure. **Windows is completely different.**

## 1.4 Client OS vs Server OS

|Client OS|Server OS|
|---|---|
|Runs on personal computers (laptops, desktops)|Runs on always-on servers serving requests|
|Has a GUI, designed for one user at a time|Linux and Windows both have server editions; **Linux dominates**|
|Bundles user apps (browser, media player)|Lightweight, performance-optimized — often **no GUI**, no user apps|

## 1.5 Why learn Linux as a DevOps engineer?

- **Linux is the dominant server OS** — most of the internet's servers run it.
- DevOps engineers constantly install, configure, monitor, and automate servers.
- You need it for package management, scripting, permissions, networking, and Linux-native tools (**Docker, Kubernetes, Ansible, Jenkins**).

---

# Part 2: Virtualization

## 2.1 What is a VM?

A **Virtual Machine** is a complete, software-based computer running _on top of_ a physical host. The hypervisor gives it dedicated slices of the host's real resources (CPU cores, RAM, disk).

**Virtualization** = creating that software-based computer using resources "borrowed" from the physical host.

## 2.2 The hypervisor

The software layer that enables virtualization and hosts VMs. Example: **VirtualBox** (open source) — lets you allocate RAM, CPU cores, and storage to a VM.

```
┌──────────────────────────┐
│ Guest OS (e.g., Linux)   │  ← the VM
├──────────────────────────┤
│ Hypervisor (VirtualBox)  │  ← allocates host resources
├──────────────────────────┤
│ Host OS (e.g., Windows)  │
├──────────────────────────┤
│ Hardware                 │
└──────────────────────────┘
```

### Types of hypervisor

|                 | **Type 1 — Native / Bare metal**                                                                                      | **Type 2 — Hosted**                                                                                                           |
| --------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **How it runs** | Directly on the host's hardware; controls it and monitors guest OSes. Guests run one level above the hypervisor       | Runs within a traditional OS; adds a software layer on top of the host OS, so the guest is a _third_ level above the hardware |
| **Examples**    | Oracle VM, Microsoft Hyper-V, VMware ESXi                                                                             | Oracle VirtualBox, VMware Workstation/Server, Parallels (KVM is often classed as Type 1 or hybrid)                            |
| **Used for**    | Servers                                                                                                               | Personal computers                                                                                                            |
| **Use cases**   | Efficient use of hardware (cloud providers): use all resources of a big server; users choose any resource combination | Learn & experiment; test your app on different OSes; back up your existing OS                                                 |

## 2.3 Key properties

- **Any OS on any host:** a Linux VM runs fine on a Windows machine.
- **Complete isolation:** the VM is partitioned from the rest of the system. If the guest crashes or is infected, the host stays safe.

## 2.4 Benefits

- **Learn any OS** without replacing your main one.
- **Test safely** (apps, configs, even malware analysis).
- **Reproducible environments:** "works on my machine" → "works everywhere" (VMs, and their lighter cousin, containers).
- One physical server hosts many VMs — the foundation of cloud computing (AWS, Azure, GCP).

## 2.5 Key terms

- **Host OS** — OS installed directly on the physical hardware.
- **Guest OS** — OS running inside the VM.

---

# Part 3: The Linux File System

- Handles data management of the storage.
- **Hierarchical tree** with **one root** folder `/`.
- **Everything in Linux is a file** (represented by a file descriptor):
    - Text docs, pictures
    - Commands (`pwd`, `ls`…)
    - Devices (printer, keyboard, USB)
    - Even directories — a directory is just a file containing the names of other files.

## 3.1 Directory reference

| Directory    | Purpose                                                                                                                                                                                                    |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/home`      | Home directories of all **non-root** users. Each user gets a private space for personal files and settings                                                                                                 |
| `/root`      | The **root user's** home directory (not the same as `/`, which is the top of the whole tree)                                                                                                               |
| `/bin`       | Essential **user** commands (`ls`, `cp`, `mkdir`). On modern distros it's a symlink to `/usr/bin`                                                                                                          |
| `/sbin`      | System **administration** commands (`fdisk`, `reboot`, `iptables`), usually requiring root privileges. Symlink to `/usr/sbin` on modern distros                                                            |
| `/lib`       | Shared libraries used by programs in `/bin` and `/sbin`, so each program doesn't need its own copy. Symlink to `/usr/lib` on modern distros                                                                |
| `/usr`       | Stands for **Unix System Resources**. Holds **most installed software**: programs, libraries, docs, and shared data. Historically non-essential for booting, but on modern systems it's the core of the OS |
| `/usr/local` | Software you build and install manually (e.g. make install). Mirrors the /usr structure, so an app's files are spread across bin/, lib/, share/… (e.g. /usr/local/bin/app, /usr/local/lib/app). The package manager doesn't touch it, so it never conflicts with system files. Available to all users                                 |
| `/opt`       | **Self-contained** third-party apps, each in its own folder with everything it needs (e.g. `/opt/google/chrome`). Available to all users                                                                   |
| `/etc`       | **System-wide configuration** files for the system and installed programs                                                                                                                                  |
| `/boot`      | Files required for booting: the kernel, initramfs, and bootloader files                                                                                                                                    |
| `/dev`       | **Device files** representing hardware (`/dev/sda` for a disk, `/dev/null`, `/dev/tty`). Programs talk to hardware through them, and the kernel's drivers handle the rest                                  |
| `/var`       | **Variable** data that changes while the system runs: `/var/log` → log files, `/var/cache` → cached data, `/var/lib` → app data like databases                                                             |
| `/tmp`       | **Temporary** files for any user or program, usually cleared on reboot. Writable by all users                                                                                                              |
| `/mnt`       | Conventional **mount point** for manually mounting filesystems (a USB drive or extra disk, for example)                                                                                                    |

> [!NOTE] **/usr/local vs /opt**
> 
> Apps in `/usr/local` are spread across the standard layout: their binaries go in `bin`, libraries in `lib`, config in `/etc`. Apps in `/opt` keep **everything in a single folder**. Both are available to all users.
> 
> If you want an app for **one user only**, install it inside that user's home directory.

> [!NOTE] **What does "mount" mean?**
> 
> Mounting = attaching a storage device or filesystem (USB drive, extra disk, network share) to a directory in the tree so you can access its contents. `/mnt` is the conventional place for manual mounts.

> [!NOTE] **You don't manage most of this by hand**
> 
> The OS and package manager handle placing files in these directories.

---

# Part 4: The Terminal and Basic Commands

On servers you work with the **CLI, not a GUI**, so practice it well.

## 4.1 Reading the prompt

```
guts@ubuntu:~$
```

|Part|Meaning|
|---|---|
|`guts`|username|
|`ubuntu`|host name|
|`:`|separator|
|`~`|current dir = home directory|
|`$`|regular user (`#` = root user)|

## 4.2 Core commands (files and directories)

|Command|What it does|Examples|
|---|---|---|
|`ls`|List files/folders|`ls`, `ls [path]`, `ls -l` (long format), `ls -a` (include hidden), `ls -la` (both)|
|`pwd`|Print working directory|`pwd`|
|`cd`|Change directory|`cd [path]`, `cd ..`, `cd ../..`|
|`mkdir`|Make directory|`mkdir [folder]`|
|`touch`|Create empty file|`touch [file]`|
|`rm`|Remove|`rm [file]`, `rm -r [folder]`|
|`mv`|Move **or rename**|`mv [file] [new-name]`|
|`cp`|Copy|`cp -r [dir] [new-dir]` (creates a copy with the same content)|
|`clear`|Clear the screen|`clear`|

> [!WARNING] **rm has no recycle bin**
> Deleted files are gone. Double-check wildcards before pressing Enter.

## 4.3 Viewing file contents

| Command | What it does                                                                                    |
| ------- | ----------------------------------------------------------------------------------------------- |
| `cat`   | Prints a file's contents. The name comes from **conc_at_enate**                                 |
| `head`  | Prints the **first** lines of a file (default 10)                                               |
| `tail`  | Prints the **last** lines of a file (default 10)                                                |

### `cat`

```bash
cat file.txt                 # print one file
cat file1 file2              # print file1 then file2 (concatenate)
cat file1 file2 > file3      # concatenate into a NEW file (overwrites file3)
cat file1 file2 >> file3     # ...or append to file3 instead

cat << EOF > notes.txt       # "here-document": create a file by typing its content
line one
line two
EOF                          # a line containing only EOF ends the input
```

> [!NOTE] **What is << EOF?** It tells the shell: "take everything I type until you see a line that is just `EOF`, and feed it to this command". `EOF` is only a convention, any word works. It's very common in scripts to write config files.

### `head` and `tail`

```bash
head -n 5 file.txt             # first 5 lines
tail -n 15 some.config         # last 15 lines
tail -f /var/log/syslog        # FOLLOW: keep printing new lines as they're added (Ctrl+C to stop)
```

## 4.4 Text manipulation

Linux tools each do **one small job**, and you combine them with pipes (see [Part 9](#part-9-pipes-redirection-and-chaining)). These are the most useful ones for logs and config files.

| Command | One-line summary                                 |
| ------- | ------------------------------------------------ |
| `sort`  | Sorts lines                                      |
| `uniq`  | Removes (or counts) **adjacent** duplicate lines |
| `diff`  | Shows the differences between two files          |

The examples below use this file:

```bash
cat fruits.txt
# banana
# apple
# cherry
# apple
# banana
# apple
```

### `sort`

```bash
sort fruits.txt         # alphabetical: apple apple apple banana banana cherry
sort -r fruits.txt      # reverse order
sort -n numbers.txt     # numeric order (otherwise "10" sorts before "2")
sort -u fruits.txt      # sort AND drop duplicates
sort -t, -k2 data.csv   # sort by the 2nd field, using "," as the separator
```

### `uniq`

> [!WARNING] `uniq` only removes **adjacent** duplicates, so you almost always **sort first**.

```bash
sort fruits.txt | uniq        # apple banana cherry
sort fruits.txt | uniq -c     # -c = count occurrences
#       3 apple
#       2 banana
#       1 cherry
sort fruits.txt | uniq -d     # -d = show only lines that ARE duplicated
```

The classic "most frequent first" pattern:

```bash
sort file | uniq -c | sort -nr
```

### `diff`

Given `a.txt` (`one`, `two`, `three`) and `b.txt` (`one`, `2`, `three`, `four`):

```bash
diff a.txt b.txt
# 2c2
# < two
# ---
# > 2
# 3a4
# > four
```

How to read it:

|Symbol|Meaning|
|---|---|
|`<`|line from the **first** file|
|`>`|line from the **second** file|
|`2c2`|line 2 **c**hanged|
|`3a4`|after line 3, line 4 was **a**dded (`d` = deleted)|

```bash
diff -u a.txt b.txt    # "unified" format, the one Git uses
diff -y a.txt b.txt    # side by side
```

## 4.5 Wildcards and working with multiple files

```bash
rm dir*        # remove all FILES beginning with "dir" (dird2, dir, dir42 …)
rm -r dir*     # remove all DIRECTORIES beginning with "dir"
ls -R          # recursive: show contents of the folder AND its subfolders
```

## 4.6 Useful info commands

```bash
history          # all previous commands
history 40       # last 40 commands
uname -a         # system info (kernel, architecture…)
lscpu            # CPU info
lsmem            # memory info
```

> [!TIP] **Shortcuts**
> 
> `Ctrl + U` deletes the whole current command line.

## 4.7 Running multiple commands

```bash
clear; sleep 5; echo "hope you enjoying the course"
```

`;` runs commands one after another on a single line.

## 4.8 Standard error

```bash
> ls -l Unid
ls: cannot access 'Unid': No such file or directory
```

Error messages go to a separate stream (**stderr**), different from normal output (**stdout**). That's why `>` only redirects normal output — to capture errors use `2>` (e.g. `ls Unid 2> errors.txt`).

## 4.9 `sudo` and superuser privileges

`sudo` runs **one command** with root privileges, as a normal user.

```bash
sudo adduser admin     # create a user called "admin"
ls /home               # → admin  guts
su - admin             # switch to that user
```

## 4.10 Searching and inspecting files

|Command|What it does|
|---|---|
|`find`|**Searches** a directory tree for files/folders by name, type, size, age… and can act on the matches|
|`du`|**Disk usage:** how much space files and folders take|
|`file`|Detects a file's **real type** from its contents|

> [!NOTE] **du vs df:** `du` measures what **files and folders** use. `df -h` shows how full each **filesystem/disk** is. Use `df -h` to see _that_ the disk is filling up, then `du` to find _what_ is filling it.

### `find`

**Syntax:** `find [where] [tests] [action]`

- If you leave out the path, `find` searches the **current directory**.
- It's **recursive**: it goes through all subfolders.
- With no action, it just **prints** the matching paths.

**Common tests:**

|Test|Matches|
|---|---|
|`-name "pattern"`|File name (case-sensitive). `-iname` ignores case|
|`-type f` / `-type d`|Regular **f**iles / **d**irectories (`l` = symlinks)|
|`-size +100M`|Larger than 100 MB (`-` = smaller, no sign = exactly; units `k`, `M`, `G`)|
|`-mtime -1`|**Modified** less than 1 day ago (`+7` = more than 7 days ago)|
|`-user name` / `-perm 644`|Owned by a user / with specific permissions|
|`-maxdepth 2`|Don't go deeper than 2 levels|

**Actions:**

|Action|Effect|
|---|---|
|`-print`|Print the path (the default)|
|`-delete`|Delete each match|
|`-exec cmd {} \;`|Run `cmd` on each match (`{}` = the current match)|
|`-exec cmd {} +`|Same, but passes many files to **one** `cmd` call (faster)|

```bash
find . -name "*.txt"                      # all .txt files under the current directory
find /var/log -type f -name "*.log"       # log files only (not folders)
find . -size +100M                        # files bigger than 100 MB
find . -mtime -1                          # changed in the last 24 hours
find . -name "*.tmp" -delete              # delete all .tmp files
find . -type f -exec chmod 644 {} \;      # set permissions on every file found
find /backups -type f -mtime +7 -delete   # delete backups older than 7 days
```

> [!WARNING]
> 
> - **Quote patterns:** write `"*.txt"`, otherwise the shell expands `*` **before** `find` runs.
> - **Preview before deleting:** run the command **without** `-delete` first and check the list.
> - **-exec ... \;:** the `\;` marks the end of the command, and the backslash stops the shell from treating `;` as its own separator (see [running multiple commands](#48-running-multiple-commands)).

> [!TIP] Searching `/` or system folders prints lots of `Permission denied`. Use `sudo find ...`, or hide the errors with `find / -name "x" 2>/dev/null` (see [stderr](#49-standard-error)).

> [!NOTE] The last example is exactly what you need for **Project 1**: a cron job that deletes old backups.

### `du`

|Option|Meaning|
|---|---|
|`-s`|**S**ummary: one total instead of every subfolder|
|`-h`|**H**uman-readable sizes (K, M, G)|
|`-a`|**A**ll: include files, not just folders|
|`--max-depth=1`|Show only one level of subfolders (`-d 1` also works)|

```bash
du -sh .                    # total size of the current directory
du -h --max-depth=1         # size of each subfolder, one level deep
du -ah [dir]                # every file and folder inside [dir]
du -sh * | sort -h          # sizes of items here, smallest to largest
du -h --max-depth=1 | sort -rh | head   # the 10 biggest subfolders, largest first
```

> [!NOTE] `*` doesn't match **hidden** files, so `du -sh *` can miss `.cache`, `.git` and similar. Use `du -h --max-depth=1` to include them.

### `file`

Linux doesn't trust file **extensions**. `file` looks at the **contents** (the "magic bytes" at the start of the file) to tell you what a file really is. It's useful for unknown files, downloads, and files with a wrong or missing extension.

```bash
file notes.txt         # notes.txt: ASCII text
file /usr/bin/ls       # /usr/bin/ls: ELF 64-bit LSB pie executable, x86-64, ...
file photo.jpg         # photo.jpg: JPEG image data, ...
file *                 # check every file in the current directory
file -i notes.txt      # -i = MIME type, e.g. text/plain; charset=us-ascii
file -b notes.txt      # -b = brief: type only, without the file name
```

---

# Part 5: Users, Groups and Service Accounts

## 5.1 Account types

|Superuser account|User account|Service account|
|---|---|---|
|Built-in **root** user, unrestricted permissions|Regular user created for login|Also called **system accounts**|
|For administrative tasks (log in as root or run commands as root)|e.g. `/home/aeid`|Relevant for Linux server distros|
|Always **UID 0**||Each service gets its own user (e.g. `mysql` user runs MySQL)|
|||⚠️ **Don't run services as root** — create a dedicated user|

- Always **1 root user** per computer, but **many regular and service users**.

## 5.2 Username vs UID

Every user account has two identifiers; the username is **mapped to a unique UID** at creation.

|Username|UID (User Identifier)|
|---|---|
|Used to access the account ("login name")|Number assigned by Linux to each user|
|Flexible — can be changed, but must be unique|Fixed — once assigned it never changes|
|Used by the **user**|Used by the **system** to authenticate and track activity|

## 5.3 Why multiple users?

Instead of one shared user, each team member gets their own account:

- **Permissions per person** (junior → fewer, senior → more)
- **Traceability** — who did what on the system

Permissions can be given at **user level** (directly) or **group level** (group users, give permissions to the group — _the way to go for multiple users_). Root always has **GID 0**.

## 5.4 `/etc/passwd`

- Lists all user accounts, one per line.
- Everyone can read it; only root can change it.

```bash
cat /etc/passwd
# admin:x:1001:1001:Qin Shi Huang,2,,:/home/admin:/bin/bash
#   │    │  │    │          │          │           └─ login shell
#   │    │  │    │          │          └─ home directory
#   │    │  │    │          └─ comment / full name and extra info (GECOS)
#   │    │  │    └─ GID (primary group)
#   │    │  └─ UID
#   │    └─ password placeholder (real hash is in /etc/shadow)
#   └─ username
```

## 5.5 User commands

```bash
sudo adduser mtaher     # create user (asks for password; adds a line to /etc/passwd)
sudo passwd mtaher      # change a user's password
su - mtaher             # switch to user mtaher
su -                    # switch to root
```

> By default, creating a user also creates a **group with the same name**.

## 5.6 Group commands

```bash
sudo groupadd devops    # create group
cat /etc/group          # list groups, e.g. devops:x:1002:
groups                  # groups of current user
groups mtaher           # groups of a specific user
sudo gpasswd -d mtaher devops   # remove user from a group
```

## 5.7 `adduser` vs `useradd`

|`adduser`, `addgroup`, `deluser`, `delgroup`|`useradd`, `groupadd`, `userdel`, `groupdel`|
|---|---|
|Interactive, friendly, **easier**|**Low-level utilities**|
|Picks suitable UID/GID for you|You supply everything yourself|
|Creates home directory with skeleton config||
|Asks for input interactively||

## 5.8 Primary vs supplementary groups

|Primary group|Supplementary group|
|---|---|
|**One and only one** per user|Can be **many**|
|User gains its permissions|User gains its permissions|
|**New files the user creates get this group**|Does not affect group of new files|

### Modifying groups with `usermod`

|Option|What it changes|
|---|---|
|`usermod -g` (lowercase)|**Primary** group (GID)|
|`usermod -G` (uppercase)|**Supplementary** groups|

```bash
sudo usermod -g devops mtaher     # make devops the primary group of mtaher
sudo delgroup mtaher              # delete the now-unneeded default group

sudo usermod -G admin mtaher      # ⚠️ REPLACES all supplementary groups with "admin"
sudo usermod -aG admin mtaher     # ✅ APPENDS "admin" (-a = append, always use with -G)
```

> [!WARNING] **-G without -a overwrites**
> 
> Any supplementary group not listed gets **removed**.

### Does primary vs supplementary actually matter?

Example: users **A** (primary `backend`, supplementary `devops`) and **B** (primary `devops`, supplementary `backend`).

| Aspect                                 | A                                              | B                                             |
| -------------------------------------- | ---------------------------------------------- | --------------------------------------------- |
| `id` output                            | `gid=backend groups=backend,devops`            | `gid=devops groups=devops,backend`            |
| Read/write files owned by either group | ✅                                              | ✅                                             |
| Effective permissions                  | Union of both                                  | Union of both                                 |
| **Access rights difference**           | **None**                                       | **None**                                      |
| **Group of new files**                 | `backend`                                      | `devops`                                      |
| New files in `/shared/backend/`        | ✅ correct group - files get group ID `backend` | ❌ wrong group - files get group ID `devops`   |
| New files in `/shared/devops/`         | ❌ wrong group - files get group ID `backend`   | ✅ correct group - files get group ID `devops` |

**Conclusion:** _access rights are identical; the difference is file ownership._ Wrong group on new files can break teammates' access.

**Fix for shared folders — setgid:**

```bash
chmod g+s /shared/backend/ 
# enables setgid on the folder so any new file created inside inherits the folder's group instead of the creator's primary group.
```

---

# Part 6: File Ownership and Permissions

## 6.1 Reading `ls -l`

```bash
drwxr-xr-x 6 guts guts     12288 Nov 30 13:57  Downloads
-rw-rw-r-- 1 guts guts 105232505 Oct 24 22:15  JetBrainsMono.zip
drwx------ 3 guts guts      4096 Sep  4 17:19  snap
#            │    │
#       owner user  owner group
```

- Each file/folder has **2 owners: a user and a group**.
- By default the owner is the **creator**, and the group is the creator's **primary group**.

## 6.2 Changing ownership

```bash
sudo chown admin:admin test.file   # change user AND group
sudo chown admin test.file         # change user only
sudo chgrp devops test.file        # change group only (takes a GROUP name)
```

`ls -l /etc/` shows nearly everything owned by `root root`.

## 6.3 Rights and access categories

|3 rights|3 categories|
|---|---|
|`r` Read|**Owner** (u): user who owns it|
|`w` Write|**Group** (g): group that owns it|
|`x` Execute|**Others** (o): everyone else. `a` = all three|

## 6.4 Anatomy of the permission string

```
-rw-rw-r--
│└┬┘└┬┘└┬┘
│ │  │  └─ Others: r--
│ │  └──── Group:  rw-
│ └─────── Owner:  rw-
└────────── File type
```

|File type char|Meaning|
|---|---|
|`-`|Regular file|
|`d`|Directory|
|`l`|Symbolic link|

`-` in a permission slot = no permission.

## 6.5 Three ways to change permissions (`chmod`)

### 1) Symbolic mode: `+` add, `-` remove

```bash
chmod +x test.file     # -rw-rw-r--  →  -rwxrwxr-x
chmod -x test.file     # -rwxrwxr-x  →  -rw-rw-r--
chmod g-w test.file    # -rw-rw-r--  →  -rw-r--r--
chmod u+x test.file    # -rw-r--r--  →  -rwxr--r--
chmod u-x test.file    # -rwxr--r--  →  -rw-r--r--
chmod a+x test.file    # -rw-r--r--  →  -rwxr-xr-x
```

### 2) Set mode: `=` overrides what was there

```bash
chmod g=rwx test.file  # -rw-r--r--  →  -rw-rwxr--
chmod o=rwx test.file  # -rw-rwxr--  →  -rw-rwxrwx
chmod o=r   test.file  # -rw-rwxrwx  →  -rw-rwxr--
```

### 3) Numeric mode: add the numbers per category

|Number|Right|
|---|---|
|4|Read|
|2|Write|
|1|Execute|
|0|None|

```bash
chmod 740 test.file    # owner 7 = rwx | group 4 = r-- | others 0 = ---
chmod 777 test.file    # owner rwx | group rwx | others rwx  (everyone, everything)
```

> [!TIP] **Quick math**
> 
> `rwx` = 4+2+1 = **7**, `rw-` = 4+2 = **6**, `r-x` = 4+1 = **5**, `r--` = **4**.

> [!NOTE] `sudo` is only needed with `chmod` if you don't own the file.

---

# Part 7: Package Management

## 7.1 Concepts

- A package manager comes **preinstalled** with the distro (Ubuntu → **APT**, _Advanced Package Tool_).
- **Repository:** a storage location hosting software packages (thousands of programs). The package manager **fetches** packages from repos.
- Some packages need **dependencies**; the package manager resolves them.

## 7.2 APT commands

```bash
sudo apt update              # ALWAYS run first
apt search openjdk           # search for a package
sudo apt install [package]
sudo apt remove [package]
```

> [!NOTE] **What does apt update actually do?**
> 
> It refreshes the **local package index** — a database listing which packages (and versions) are available in your configured repos. It doesn't upgrade anything; it just updates the "catalog" so `install` knows the latest versions. (`sudo apt upgrade` is what upgrades installed packages.)

- **`apt` vs `apt-get`:** `apt` is the newer, friendlier front-end (progress bars, better output) → use `apt` interactively.

## 7.3 Repositories and sources

```bash
ls /etc/apt
cat /etc/apt/sources.list    # repos APT uses to find and fetch packages
```

> On newer Ubuntu versions sources may be in `/etc/apt/sources.list.d/` (`.sources` files).

If the version you want isn't in the repos, look for alternatives: Ubuntu Software, **Snap**, or a **PPA**.

## 7.4 Snap

```bash
sudo snap install [package]
```

|APT|Snap|
|---|---|---|
|Dependencies|**Shared** between packages|**Bundled** inside the package (self-contained)|
|Size|Smaller installs|Larger|
|Updates|Manual|**Automatic**|

Some apps are available through both.

## 7.5 PPA

**Personal Package Archive** — a private repo used to distribute software outside the official repos.

---

# Part 8: Vim Basics

- Improved version of the `vi` editor.
- `vim x` opens file `x` (creating it if needed). Works with any file extension.
- **2 modes:**
    - **Command mode** (default): navigate, can't type text.
    - **Insert/Edit mode**: press `i` to enter, `Esc` to go back.
- Full command list → [Vim basics](<2. Vim.md>)

---

# Part 9: Pipes, Redirection and Chaining

Every command is a program with **input** and **output**. The output of one can become the input of the next.

```
command → output
            |
            → input → command → output
                                   |
                                   → input → command
```

## 9.1 Pipe `|`

Sends the output of the previous command as input to the next.

```bash
cat /var/log/syslog | less
```

### `less`

- Shows a file/command output **one page at a time**; navigate forward and backward.
- Doesn't load the entire file → fast on large files.
- `Space` = next page, `q` = quit.

### `grep`

- Searches for a pattern and prints **all lines containing it**.
- Most often used with a pipe:

```bash
history | grep clear
history | grep "sudo chmod"
```

## 9.2 Redirect `>` and `>>`

Sends command output to a file instead of the screen.

- `>` **overwrites** the file if it exists
- `>>` **appends**

```bash
history | grep "clear" > clear.txt
history | grep "clear" >> clear.txt
```

## 9.3 Chaining on one line

```bash
cmd1 ; cmd2     # run both, regardless of result
cmd1 && cmd2    # run cmd2 only if cmd1 succeeds
cmd1 || cmd2    # run cmd2 only if cmd1 fails
```

## 9.4 Putting it together

Small tools plus pipes make powerful one-liners:

```bash
cut -d: -f1 /etc/passwd | sort                    # sorted list of all usernames
ps aux | grep nginx                               # is nginx running?
history | awk '{print $2}' | sort | uniq -c | sort -nr | head -5   # your 5 most-used commands
journalctl -u nginx | grep -i error | tail -n 20  # last 20 nginx errors
```

---

# Part 10: Finding Linux Documentation

## 10.1 Where to look

|Source|Command|Best for|
|---|---|---|
|**Man pages**|`man ls`|In-depth reference for programs and utilities|
|**GNU info**|`info coreutils`|Longer, hyperlinked manuals for GNU tools|
|**Command help**|`ls --help`, `help cd`|Quick summary of options|
|**Other**|`/usr/share/doc`, `tldr`, distro wikis|Examples, tutorials, extra docs|

> [!TIP] **When you're stuck:** `command --help` (quick) → `man command` (full detail) → `man -k keyword` (if you don't know the command name) → web search.

## 10.2 Man pages

```bash
man ls
```

Man pages open in a pager (like `less`):

|Key|Action|
|---|---|
|`Space` / `b`|Page down / page up|
|`/word`|Search forward (`n` = next match, `N` = previous)|
|`q`|Quit|

### Man options

```bash
man socket          # shows the first match found
man -f socket       # (same as `whatis`) one-line description of every page NAMED exactly "socket"
man -k socket       # (same as `apropos`) search names AND descriptions for the keyword
                    #   → e.g. socket, socketpair, ... (use it when you don't know the exact command)
man 7 socket        # open a specific section
man -a socket       # show ALL matching pages one after another (q = move to the next)
```

> [!NOTE] On minimal installs (containers, some servers) man pages may be missing: `sudo apt install man-db manpages`. If `man -k` finds nothing, rebuild its index with `sudo mandb`.

## 10.3 GNU info

```bash
info             # list of manuals
info coreutils   # manual for the core utilities (ls, cp, cat, ...)
```

- Organized as **linked nodes** (like a small website in the terminal).
- Often more detailed and tutorial-like than the man page for the same tool.

|Key|Action|
|---|---|
|`Enter` on a `*` item|Follow the link|
|`n` / `p`|Next / previous node|
|`u`|Up one level|
|`Space`|Scroll down|
|`q`|Quit|

## 10.4 Command help

```bash
ls --help | less     # most programs support --help (sometimes -h)
help cd              # help for shell BUILT-INS (they don't have man pages)
type cd              # tells you if a command is a builtin, alias or a program
whatis ls            # one-line description
which python3        # path of the program that would run
```

## 10.5 Other sources

- `/usr/share/doc/<package>`: docs, examples and changelogs shipped with packages.
- `tldr <command>`: community-written practical examples (`sudo apt install tldr`).
- Distro wikis (Ubuntu docs, Arch Wiki) and Stack Overflow / Unix & Linux Stack Exchange.

---

# Part 11: Processes

## 11.1 Program vs process vs thread

|Term|Meaning|
|---|---|
|**Program**|Code stored on disk (e.g. `/usr/bin/ls`)|
|**Process**|A program **in execution**: one or more related tasks (threads) running, with its own memory and resources|
|**Thread**|A lightweight unit of execution **inside** a process; threads of the same process share its memory|

- Processes use system resources: **memory, CPU cycles, and devices** (network cards, disks, printers, displays).
- The OS (especially the **kernel**) gives each process a fair share of those resources and keeps overall utilization optimized.
- Some processes are independent, others are related.
- A **terminal window** (a command shell) is itself a process that runs as long as needed and lets you start other programs. You can run programs in the background too.

Every process has:

|Item|Meaning|
|---|---|
|**PID**|Process ID (unique number)|
|**PPID**|Parent process ID: who started it|
|**UID**|The user it runs as|
|**State**|Running, sleeping, stopped, zombie…|
|**Priority / nice value**|How much CPU preference it gets|

All processes form a **tree**: every process is started by a parent. The first process, **PID 1** (`systemd` on modern distros), is the ancestor of all others.

## 11.2 Types of processes

> [!NOTE] I couldn't see your screenshot, so this is the standard list from the Linux Foundation intro course. Compare it with yours.

|Type|Description|Example|
|---|---|---|
|**Interactive**|Started by a user in a terminal, can take input and show output; may run in the foreground or background|`vim`, `ls`|
|**Batch (automatic)**|Submitted and run without interaction, often scheduled|jobs run by `cron` or `at`|
|**Daemons**|Server processes that run **continuously in the background** and wait for requests. Names often end in `d`|`sshd`, `nginx`, `systemd`|
|**Threads**|Lightweight processes that share resources with their parent|threads in a browser|
|**Kernel threads**|Run inside the kernel for system tasks; users can't control them|`kthreadd`, `kworker`|

## 11.3 Process states

|Code|State|Meaning|
|---|---|---|
|`R`|Running / runnable|Using the CPU or waiting in the queue for it|
|`S`|Sleeping (interruptible)|Waiting for an event (input, timer…). Most processes are here|
|`D`|Uninterruptible sleep|Waiting on I/O (usually disk). Can't be killed until it finishes|
|`T`|Stopped|Paused (e.g. with `Ctrl+Z`)|
|`Z`|Zombie|Finished, but the parent hasn't collected its exit status yet|

**Process life cycle:** a parent **forks** a copy of itself, the child **execs** a new program, runs, then **exits**. The parent collects the result.

- **Zombie:** a dead process still listed because its parent hasn't read its exit code. It uses no CPU or memory, and disappears when the parent reaps it or exits.
- **Orphan:** a process whose parent died. It's adopted by PID 1.

## 11.4 Listing processes with `ps`

```bash
ps            # only processes in your current terminal
ps aux        # ALL processes, user-oriented format
ps -ef        # ALL processes, full format (shows PPID)
ps lf         # long format with a process tree (f = forest)
ps -u guts    # processes of a specific user
ps -p 1234    # one process by PID
pgrep nginx   # print PIDs of processes whose name matches
pstree        # tree view of all processes
```

Basic output:

```bash
ps
#   PID TTY          TIME CMD
# 104815 pts/0    00:00:00 zsh
# 105300 pts/0    00:00:00 ps
```

|Column|Meaning|
|---|---|
|`PID`|Process ID|
|`TTY`|Terminal it's attached to (`pts/0` = a pseudo-terminal; `?` = none, e.g. a daemon)|
|`TIME`|Total **CPU time** used (not wall-clock time)|
|`CMD`|The command|

### Long format (`ps lf`)

|Column|Meaning|
|---|---|
|`F`|Process flags|
|`UID`|User ID|
|`PID` / `PPID`|Process ID / parent process ID|
|`PRI`|Kernel priority (lower = more important)|
|`NI`|**Nice** value (user-adjustable priority)|
|`VSZ`|Virtual memory size (KB)|
|`RSS`|Resident set size: memory **actually in RAM** (KB)|
|`WCHAN`|Kernel function the process is sleeping in|
|`STAT`|State (see below)|
|`TIME` / `COMMAND`|CPU time / command (`\_` shows children)|

**`STAT` letters:** the first letter is the state (table above); extra characters add detail:

|Char|Meaning|
|---|---|
|`s`|Session leader|
|`l`|Multi-threaded|
|`+`|In the foreground process group of the terminal|
|`N`|Low priority (nice > 0)|
|`<`|High priority (nice < 0)|

So `Ss` = sleeping session leader, `R+` = running in the foreground, `SNs` = sleeping, niced, session leader.

|Shortcut|Action|
|---|---|
|`Ctrl+C`|Interrupt (SIGINT)|
|`Ctrl+Z`|Suspend (SIGTSTP)|
|`&` at the end|Run in the background|

---
# Part 12: Task Scheduling and Service Management

|Tool|Job|
|---|---|
|**cron**|Run commands **on a schedule** (backups, cleanups, reports)|
|**systemd**|Start, stop and manage **services**, and handle boot|
|**journalctl**|Read the **logs** that systemd collects|

## 12.1 cron

`cron` is a daemon that wakes up every minute and runs jobs that are due. Jobs live in a **crontab** (cron table).

```bash
crontab -e        # edit YOUR crontab
crontab -l        # list it
crontab -r        # remove ALL your jobs (careful!)
sudo crontab -u alice -e   # edit another user's crontab
```

### The 5 time fields

```
┌───────── minute        (0-59)
│ ┌─────── hour          (0-23)
│ │ ┌───── day of month  (1-31)
│ │ │ ┌─── month         (1-12)
│ │ │ │ ┌─ day of week   (0-7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *  command to run
```

|Symbol|Meaning|Example|
|---|---|---|
|`*`|Every value|`* * * * *` = every minute|
|`,`|List|`0 9,17 * * *` = 09:00 and 17:00|
|`-`|Range|`0 9 * * 1-5` = 09:00 Monday to Friday|
|`/`|Step|`*/15 * * * *` = every 15 minutes|

|Schedule|Meaning|
|---|---|
|`0 2 * * *`|Every day at 02:00|
|`*/5 * * * *`|Every 5 minutes|
|`30 3 * * 0`|Sundays at 03:30|
|`0 0 1 * *`|First day of every month at midnight|
|`@reboot`|Once at startup|

**Example for Project 1: daily backup at 02:00**

```bash
0 2 * * * /usr/local/bin/backup.sh >> /home/guts/backup.log 2>&1
```

`>> file 2>&1` appends both **stdout and stderr** to a log (see [stderr](#48-standard-error)), otherwise you never see why a job failed.

### Where cron jobs live

|Location|Notes|
|---|---|
|`crontab -e`|Per-user jobs|
|`/etc/crontab` and `/etc/cron.d/`|System jobs (have an extra **user** column)|
|`/etc/cron.hourly`, `.daily`, `.weekly`, `.monthly`|Drop a script in the folder to run it on that schedule|

## 12.2 systemd

`systemd` is the **init system**: the first process (**PID 1**). It boots the machine and manages **units**, most often **services** (`nginx.service`, `ssh.service`). Everything is controlled with `systemctl`.

```bash
systemctl status nginx          # state, PID, recent log lines
sudo systemctl start nginx      # start now
sudo systemctl stop nginx       # stop now
sudo systemctl restart nginx    # stop + start
sudo systemctl reload nginx     # reload config without dropping connections (if supported)
sudo systemctl enable nginx     # start automatically at BOOT
sudo systemctl disable nginx    # don't start at boot
sudo systemctl enable --now nginx   # enable AND start in one go
systemctl is-active nginx       # active / inactive
systemctl is-enabled nginx      # enabled / disabled
systemctl --failed              # list failed units
systemctl list-units --type=service   # all loaded services
```

> [!WARNING] **start vs enable:** `start` runs it **now** but not after a reboot. `enable` makes it start at **boot** but doesn't start it now.

## 12.3 journalctl

systemd collects logs from services and the kernel into the **journal**. `journalctl` reads it. It complements the plain-text logs in `/var/log` (Part 3).

```bash
journalctl                       # everything, oldest first
journalctl -u nginx              # one service
journalctl -u nginx -f           # FOLLOW live (like tail -f)
journalctl -u nginx -n 50        # last 50 lines
journalctl -e                    # jump to the end
journalctl -b                    # since the current boot (-b -1 = previous boot)
journalctl -p err                # only errors and worse
journalctl --since "1 hour ago"  # time filter
journalctl --since today --until "2 hours ago"
journalctl -k                    # kernel messages only
journalctl --disk-usage          # how much space the journal uses
```

Because it's plain output, it combines with pipes:

```bash
journalctl -u ssh | grep "Failed password"
```