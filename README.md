# Installing Oracle Database 12c Release 2 on Fedora (40/41/42)

> **A step-by-step guide born from real pain.**
> Modern Fedora ships with newer libraries and tools than Oracle expects, so the installation requires several workarounds. This guide documents every issue we hit and how to fix it.

---

## Table of Contents

1. [Prerequisites & System Requirements](#1-prerequisites--system-requirements)
2. [Step 1: Install Required Libraries](#2-step-1-install-required-libraries)
3. [Step 2: Configure Kernel Parameters](#3-step-2-configure-kernel-parameters)
4. [Step 3: Configure User Resource Limits (ulimits)](#4-step-3-configure-user-resource-limits-ulimits)
5. [Step 4: Create Oracle User and Groups](#5-step-4-create-oracle-user-and-groups)
6. [Step 5: Create the OFA Directory Structure](#6-step-5-create-the-ofa-directory-structure)
7. [Step 6: Set Environment Variables](#7-step-6-set-environment-variables)
8. [Step 7: Download Oracle 12c and Java 8 JDK](#8-step-7-download-oracle-12c-and-java-8-jdk)
9. [Step 8: Run the Installer](#9-step-8-run-the-installer)
10. [Step 9: Fix Post-Installation Linking Errors](#10-step-9-fix-post-installation-linking-errors)
11. [Step 10: Verify the Installation](#11-step-10-verify-the-installation)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Prerequisites & System Requirements

Before installing Oracle, make sure your system meets these minimums:

| Requirement | Minimum | How to check |
|---|---|---|
| RAM | 1 GB (2 GB+ recommended) | `free -h` |
| Swap | 4 GB | `free -h` |
| Temp space | 500 MB | `df -h /tmp` |
| Disk space | ~8 GB for Oracle software | `df -h /u01` (after creating the mount) |

### Why do we need to prepare the system manually?

Unlike most software you install with `dnf`, Oracle Database manages **huge amounts of data in memory**, runs **many processes simultaneously**, and performs **constant high-speed disk I/O**. If the OS isn't configured to allow this, Oracle can fail mid-operation — leading to data corruption. Every preparation step below is a guarantee to Oracle that the OS will cooperate.

---

## 2. Step 1: Install Required Libraries

Oracle depends on system libraries for things like math operations, memory management, file I/O, and networking. These are pre-built toolboxes that Oracle calls at runtime — it doesn't reinvent them.

```bash
sudo dnf install -y gcc gcc-c++ glibc glibc-devel libaio libaio-devel \
libgcc libstdc++ libstdc++-devel make sysstat unixODBC unixODBC-devel \
binutils
```

### Fedora-specific fix: `libnsl`

Modern Fedora removed the old NIS networking library (`libnsl`), but Oracle still depends on it. Without it, the installer will fail with `no oraInstaller in java.library.path`.

```bash
sudo dnf install -y libnsl
```

**How we found this:** We ran `ldd` on Oracle's native library to check for missing dependencies:

```bash
ldd /tmp/OraInstall*/oui/lib/linux64/liboraInstaller.so
```

The output showed `libnsl.so.1 => not found`. Installing `libnsl` fixed it.

---

## 3. Step 2: Configure Kernel Parameters

These parameters tell the Linux kernel how much shared memory, how many open files, and what network resources Oracle is allowed to use. Without them, Oracle could be denied memory mid-transaction — causing corruption.

### What is shared memory?

Oracle's main memory zone (called the SGA — System Global Area) lives in **shared memory**. The kernel parameters below tell Linux: "Allow Oracle to reserve big chunks of RAM for itself."

### Create the configuration file

We create a **dedicated file** instead of editing `/etc/sysctl.conf` directly. This keeps Oracle's settings isolated and easy to remove if needed.

```bash
sudo nano /etc/sysctl.d/98-oracle.conf
```

Add the following:

```ini
fs.aio-max-nr = 1048576
fs.file-max = 6815744
kernel.shmall = 2097152
kernel.shmmax = 536870912
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
```

> **Note:** `kernel.shmmax = 536870912` means 512 MB in bytes (divide by 1024 three times). This is the minimum — in production you'd set it higher.

### Apply the changes immediately (no reboot needed)

```bash
sudo sysctl -p /etc/sysctl.d/98-oracle.conf
```

### Verify

```bash
sysctl kernel.shmmax
# Should return: kernel.shmmax = 536870912
```

### How to undo

If anything goes wrong, simply delete the file and reboot:

```bash
sudo rm /etc/sysctl.d/98-oracle.conf
sudo reboot
```

---

## 4. Step 3: Configure User Resource Limits (ulimits)

While kernel parameters set limits for the **entire OS**, ulimits set limits for a **specific user**. Oracle's user needs to open thousands of files and run many processes simultaneously. Linux's default limits are too conservative for this.

### Create the configuration file

```bash
sudo nano /etc/security/limits.d/oracle.conf
```

Add:

```
oracle soft nproc 2047
oracle hard nproc 16384
oracle soft nofile 1024
oracle hard nofile 65536
oracle soft stack 10240
```

### What's the difference between soft and hard limits?

- **soft** = the limit currently enforced, but the user can raise it up to the hard limit
- **hard** = the absolute ceiling that only root can change

Think of it as a speed limit (soft) vs your car's top speed (hard). Oracle starts conservative but can scale up when needed — without exceeding the hard ceiling.

---

## 5. Step 4: Create Oracle User and Groups

Oracle needs a dedicated OS user and specific groups to manage privileges.

| Group | Purpose |
|---|---|
| `oinstall` | Owns Oracle installation files |
| `dba` | Grants SYSDBA privilege (full admin) |
| `oper` | Grants SYSOPER privilege (limited admin) |

```bash
# Create groups
sudo groupadd oinstall
sudo groupadd dba
sudo groupadd oper

# Create the oracle user
# -g = primary group, -G = secondary groups
sudo useradd -g oinstall -G dba,oper oracle

# Set a password
sudo passwd oracle
```

### Verify

```bash
id oracle
# Should show: uid=...(oracle) gid=...(oinstall) groups=...(oinstall),...(dba),...(oper)
```

---

## 6. Step 5: Create the OFA Directory Structure

OFA (Optimal Flexible Architecture) is Oracle's standardized directory naming convention. It ensures installations are predictable and organized — especially when running multiple Oracle versions on the same server.

```bash
# Create the full directory tree in one command (-p creates parent directories)
sudo mkdir -p /u01/app/oracle/product/12.2.0/db_1

# Give ownership to the oracle user (-R = recursive, applies to all subdirectories)
sudo chown -R oracle:oinstall /u01

# Set permissions (rwx for owner and group, r-x for others)
sudo chmod -R 775 /u01
```

### Verify

```bash
ls -la /u01
# Should show: oracle oinstall as owner and group
```

---

## 7. Step 6: Set Environment Variables

These variables tell Oracle (and your shell) where everything is installed. We add them to the oracle user's `~/.bash_profile` so they load automatically on every login.

```bash
sudo su - oracle
nano ~/.bash_profile
```

Add these lines at the end:

```bash
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/12.2.0/db_1
export ORACLE_SID=orcl
export PATH=$PATH:$ORACLE_HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH
export DISPLAY=:0.0
```

> **ORACLE_SID** = System Identifier — a unique name for your database instance. We use `orcl` (the classic default).
>
> **DISPLAY** = tells graphical applications where to render their GUI. `:0.0` means your local screen.
>
> **LD_LIBRARY_PATH** = tells the system where to find Oracle's shared libraries at runtime.

### Load the variables

```bash
source ~/.bash_profile
```

### Verify

```bash
echo $ORACLE_BASE
# Should return: /u01/app/oracle
```

---

## 8. Step 7: Download Oracle 12c and Java 8 JDK

### Download Oracle 12c

1. Go to Oracle eDelivery: [https://edelivery.oracle.com](https://edelivery.oracle.com)
2. Search for **Oracle Database 12c Enterprise Edition 12.2.0.1.0**
3. Download: `V839960-01.zip` (~3.2 GB) — the **Oracle Database 12.2.0.1.0** for Linux x86-64

### Why do we need Java 8?

Oracle 12c's installer was built for Java 8. Modern Fedora ships with Java 21, which is **not compatible**. We'll install Java 8 in an isolated directory so it doesn't affect the rest of your system.

### Download Java 8 JDK

1. Go to: [https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html)
2. Download: `jdk-8u202-linux-x64.tar.gz`
3. **IMPORTANT:** Make sure it says `x64`, NOT `i586` (that's 32-bit and won't work)

### Extract Oracle installer

```bash
# As your regular user (not oracle):
sudo mv ~/Downloads/V839960-01.zip /u01/
cd /u01
sudo unzip V839960-01.zip

# Fix ownership (important — oracle needs to own these files)
sudo chown -R oracle:oinstall /u01/database/

# Clean up the zip
sudo rm /u01/V839960-01.zip
```

### Set up Java 8 JDK (isolated installation)

```bash
# Switch to oracle
sudo su - oracle

# Create the jdk directory
mkdir /u01/database/jdk

# Extract Java 8 (from wherever you downloaded it)
# --strip-components=1 removes the top-level folder from the archive
tar -xzf /home/<your_username>/Downloads/jdk-8u202-linux-x64.tar.gz \
    -C /u01/database/jdk --strip-components=1
```

> Replace `<your_username>` with your actual Linux username.

### Add Java 8 to oracle's environment

```bash
nano ~/.bash_profile
```

Add:

```bash
export JAVA_HOME=/u01/database/jdk
export PATH=$JAVA_HOME/bin:$PATH
```

```bash
source ~/.bash_profile
java -version
# Should say: java version "1.8.0_202"
```

> **Why isolate Java 8?** Each Linux user has their own `~/.bash_profile`. Your regular user keeps Java 21, the oracle user uses Java 8. They never interfere with each other.

---

## 9. Step 8: Run the Installer

### Allow display access

In a **separate terminal** as your regular user, run:

```bash
xhost +
```

This allows the oracle user to display graphical windows on your screen.

### Launch the installer

As the oracle user:

```bash
/u01/database/runInstaller -jreLoc /u01/database/jdk/jre
```

> The `-jreLoc` flag forces the installer to use our Java 8 instead of trying (and failing) to use its bundled one.

### Installer steps

You'll get a warning about the OS not being certified — **this is safe to ignore** (Fedora is RPM-based like RHEL, it works fine).

| Step | What to choose |
|---|---|
| 1. Security Updates | Leave email blank, **uncheck** the update checkbox |
| 2. Installation Option | **Install database software only** (we'll create the DB later) |
| 3. Database Installation | **Single instance** |
| 4. Database Edition | **Enterprise Edition** |
| 5. Installation Location | Should auto-fill from your environment variables — verify paths match |
| 6. Create Inventory | Accept defaults (`oinstall` group) |
| 7. OS Groups | Accept defaults (`dba`, `oper`) |
| 8. Summary | Review everything, then click **Install** |

### During installation: linking errors

You will likely see errors about `client_sharedlib` around 82%. **Click Continue** for each one. We'll fix them after the installer finishes.

### Root scripts

Near the end, the installer asks you to run scripts as root. Open a terminal as your regular user:

```bash
sudo /u01/app/oraInventory/orainstRoot.sh
sudo /u01/app/oracle/product/12.2.0/db_1/root.sh
```

When `root.sh` asks:
- **Local bin directory** → press Enter (accept `/usr/local/bin`)
- **Setup TFA?** → type `no`

Click **OK** in the installer after running the scripts, then **Close** when it says installation was successful.

---

## 10. Step 9: Fix Post-Installation Linking Errors

### The problem

Oracle 12c tries to link against `libpthread_nonshared.a`, which modern Fedora removed (pthread is now fully integrated into glibc).

### The fix

```bash
# As your regular user:

# Install glibc-static (provides some static libraries)
sudo dnf install -y glibc-static

# Create an empty stub file for the missing library
# Oracle's linker just needs to find the file — the actual
# pthread functions are already inside glibc
sudo touch /usr/lib64/libpthread_nonshared.a
```

### Relink Oracle's libraries

```bash
# Switch to oracle
sudo su - oracle

# Rebuild the client shared library
cd $ORACLE_HOME/rdbms/lib
make -f ins_rdbms.mk client_sharedlib
```

### Verify the library was built correctly

```bash
ls -la $ORACLE_HOME/lib/libclntsh.so.12.1
# Should show a file of ~70 MB (NOT 0 bytes)
```

If the file is 0 bytes, something went wrong during relinking — check the output for errors.

---

## 11. Step 10: Verify the Installation

```bash
# As oracle user:
sqlplus / as sysdba
```

You should see:

```
SQL*Plus: Release 12.2.0.1.0 Production
...
ERROR:
ORA-12547: TNS:lost contact
```

**This is expected!** We installed the software only — no database exists yet. SQL*Plus works, it just has nothing to connect to. You'll create the database in the next module using DBCA or manually.

Type `exit` to leave SQL*Plus.

---

## 12. Troubleshooting

### `DISPLAY not set` error

```bash
# As your regular user:
xhost +

# As oracle user:
export DISPLAY=:0.0
```

### `no oraInstaller in java.library.path`

Install `libnsl`:

```bash
sudo dnf install -y libnsl
```

### `cannot execute: required file not found` (Java)

You downloaded the **32-bit JDK** (`i586`). Download the **64-bit** version (`x64`) instead.

### `file too short` when running sqlplus

The shared libraries were not built correctly. Rerun the linking step:

```bash
cd $ORACLE_HOME/rdbms/lib
make -f ins_rdbms.mk client_sharedlib
```

Then verify `libclntsh.so.12.1` is ~70 MB, not 0 bytes.

### `libpthread_nonshared.a: No such file or directory`

```bash
sudo dnf install -y glibc-static
sudo touch /usr/lib64/libpthread_nonshared.a
```

### How to completely uninstall and start over

```bash
# As your regular user:
sudo rm -rf /u01/app/oracle
sudo rm -rf /u01/app/oraInventory
sudo rm /etc/sysctl.d/98-oracle.conf
sudo rm /etc/security/limits.d/oracle.conf
sudo userdel -r oracle
sudo groupdel oinstall
sudo groupdel dba
sudo groupdel oper
```

---

## Environment Summary

For reference, here's the complete `~/.bash_profile` for the oracle user:

```bash
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/12.2.0/db_1
export ORACLE_SID=orcl
export PATH=$PATH:$ORACLE_HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH
export DISPLAY=:0.0
export JAVA_HOME=/u01/database/jdk
export PATH=$JAVA_HOME/bin:$PATH
```

---

## What's Next?

With the software installed, the next step is **creating a database** — either using the DBCA graphical assistant or manually via SQL commands.

---

*Tested on Fedora 42 with kernel 6.19.11, GCC 15, glibc 2.41, and Oracle Database 12c Enterprise Edition 12.2.0.1.0.*

*Guide created: April 2026*
