# PhantomRing – Hack The Box Sherlock Write-up

**Platform:** Hack The Box  
**Challenge:** PhantomRing  
**Difficulty:** Very Easy  
**Category:** Blue Team / Malware Analysis  
**Operating Environment:** Kali Linux  
**Analysis Type:** Static Malware Analysis  
**Target:** Suspicious Linux ELF binary

---

## 1. Introduction

PhantomRing is a malware analysis Sherlock challenge. The objective is to investigate a suspicious Linux executable, understand its capabilities, identify its Command and Control (C2) infrastructure, and extract useful Indicators of Compromise (IOCs).

The scenario describes a suspicious binary discovered in:

```text
/var/tmp
```

The binary has an unusual filename and has attempted to establish outbound network connections. It may be a post-exploitation agent, meaning that it could be used by an attacker after gaining access to a Linux system.

My investigation focused on understanding the binary without executing it.

The main questions were:

- What is the SHA256 hash of the binary?
- Which IP address and port does it use for C2 communication?
- How frequently does it retry a failed connection?
- How many commands does the agent support?
- Which Linux technologies and system files does it use?
- Does it contain functionality that could interfere with security monitoring?

This write-up explains the investigation step by step, including the purpose of each command and how the findings contribute to the analysis.

## 2. Important Concepts Before Starting

Before analysing the binary, it is useful to understand a few basic concepts.

### 2.1 What is malware analysis?

Malware analysis is the process of examining suspicious software to understand:

- What the program is designed to do.
- Which systems or files it interacts with.
- Which network destinations it communicates with.
- What commands or capabilities it supports.
- Whether it attempts to avoid detection.
- What evidence can help defenders identify it.

There are two common approaches.

**Static analysis**

Static analysis means examining a program without running it.

For example, we can inspect:

- File type and architecture.
- Hashes.
- Readable strings.
- Imported libraries.
- Function names.
- Assembly instructions.

This is the approach used in this investigation.

**Dynamic analysis**

Dynamic analysis means executing a program in a controlled environment and observing its behaviour.

For example, an analyst might monitor:

- Files created or modified.
- Processes started.
- Network connections.
- System calls.
- Changes to system configuration.

Dynamic analysis can provide useful evidence, but it introduces additional risk when dealing with malware. This walkthrough focuses on static analysis.

**Important:** Do not execute the suspicious binary on your normal machine.

### 2.2 What is an ELF file?

ELF stands for Executable and Linkable Format.

It is a common executable file format used by Linux.

Windows commonly uses PE files, while Linux executables commonly use ELF files.

An ELF binary can contain:

- Machine instructions.
- Program data.
- Information about required libraries.
- Function and symbol information.
- Metadata describing the executable.

Understanding the ELF format helps us identify what kind of program we are investigating.

### 2.3 What is reverse engineering?

Reverse engineering means examining a compiled program to understand how it works.

Normally, a developer writes source code in a programming language such as C or C++. The compiler converts that source code into machine instructions that the processor can execute.

The original source code is not necessarily included in the compiled binary.

Reverse engineering works in the opposite direction: we inspect the compiled program and try to understand its logic.

For this challenge, I used several tools:

| Tool | Purpose |
|---|---|
| `file` | Identify the file type |
| `sha256sum` | Calculate the file hash |
| `strings` | Extract readable text |
| `grep` | Search for specific information |
| `less` | Navigate large command output |
| `nm` | Examine symbols and function names |
| `readelf` | Inspect ELF metadata and symbols |
| `radare2` | Examine functions and disassemble instructions |

We do not need to understand every assembly instruction immediately. We can start with readable strings and function names, then move towards disassembly when we need to understand how a particular function works.

---

## 3. Investigation Environment Preparation

I used Kali Linux as my analysis environment.

Before analysing the binary, I created a separate working directory.

### Step 1 – Create an investigation directory

Command:

```bash
mkdir -p ~/HTB/PhantomRing
```

**What does this command do?**

- `mkdir` creates a directory.
- `-p` creates any missing parent directories.
- It also avoids an error if the directory already exists.
- `~/` represents the current user's home directory.

The command creates:

```text
~/HTB/PhantomRing
```

**Why did I use it?**

Keeping investigation files in a separate directory helps organise the evidence and prevents confusion with files from other challenges.

### Step 2 – Enter the working directory

```bash
cd ~/HTB/PhantomRing
```

`cd` means Change Directory.

It moves the terminal into the investigation directory.

### Step 3 – Confirm the current location

```bash
pwd
```

`pwd` means Print Working Directory.

It displays the full path of the directory where the terminal is currently working.

This is useful because it helps prevent accidentally copying files into the wrong location or analysing the wrong directory.

### Step 4 – Copy the suspicious binary

If the evidence has already been extracted, copy the binary into the working directory.

Example:

```bash
cp /path/to/suspicious_binary .
```

**Understanding the command:**

- `cp` copies a file.
- `/path/to/suspicious_binary` represents the original file location.
- `.` means the current working directory.

The dot is important because it tells Linux where to place the copied file.

I kept the original evidence separate from the working copy.

**Safety reminder:** Copying the binary does not require executing it. Do not run the suspicious file.

---

## 4. Identify the Suspicious Binary

Before analysing the program's behaviour, I first needed to understand what kind of file I was dealing with.

### Step 1 – List the files

```bash
ls -lah
```

**What does this command do?**

`ls` lists files and directories.

The options provide additional information:

| Option | Meaning |
|---|---|
| `-l` | Displays detailed file information |
| `-a` | Includes hidden files |
| `-h` | Displays file sizes in a human-readable format |

**Why use it?**

I wanted to inspect the working directory and identify the suspicious binary.

The detailed listing can help reveal:

- The filename.
- File size.
- File permissions.
- File ownership.
- Modification time.

An unusual filename or unexpected file permissions can be useful investigative clues, although neither alone proves that a file is malicious.

### Step 2 – Identify the file type

```bash
file suspicious_binary
```

Replace `suspicious_binary` with the actual filename.

**What does `file` do?**

Linux does not determine a file's real format simply from its extension.

For example, a file named `document.txt` could contain something completely different from a text document.

The `file` command examines the file's contents and signatures to identify its likely format.

The guidance for this challenge describes an ELF executable with characteristics similar to:

```text
ELF 64-bit LSB pie executable, x86-64, dynamically linked
```

Here is how to understand that information:

| Term | Meaning |
|---|---|
| ELF | Linux executable file format |
| 64-bit | Built for a 64-bit architecture |
| LSB | Least Significant Byte first; little-endian byte order |
| PIE | Position Independent Executable |
| x86-64 | 64-bit Intel/AMD processor architecture |
| Dynamically linked | Uses external shared libraries |

**Why is this useful?**

It tells us that we are investigating a Linux executable designed for a 64-bit x86 architecture.

It also helps us choose suitable analysis tools and understand the binary's dependencies.

---

## 5. Calculate the SHA256 Hash

After identifying the binary, I calculated its SHA256 hash.

Command:

```bash
sha256sum agent
```

**What is a hash?**

A hash is a fixed-length value calculated from the contents of a file.

You can think of it as a digital fingerprint.

If the contents of a file change, its hash will normally change as well.

SHA256 produces a 256-bit hash, usually represented as 64 hexadecimal characters.

**Why use SHA256 in malware analysis?**

Security analysts use hashes to:

- Identify a particular sample.
- Compare files collected from different systems.
- Search threat-intelligence databases.
- Check whether a suspicious file matches a previously identified sample.
- Record the evidence used during an investigation.

The command produced the following hash in the supplied investigation results:

```text
2d7b1b2178f76c26893b2a56cbf9b36700235259e76b893d53817d5b66b634a5
```

### Sherlock Question 1

**What is the SHA256 hash of the suspicious binary?**

Answer:

```text
2d7b1b2178f76c26893b2a56cbf9b36700235259e76b893d53817d5b66b634a5
```

**Investigation takeaway:** The hash gives us a stable identifier for this particular sample. It does not, by itself, tell us what the malware does.

---

## 6. Extract Readable Strings from the Binary

This was one of the most important steps in the investigation.

Command:

```bash
strings agent
```

### What does `strings` do?

A compiled executable contains machine instructions and other binary data.

Not everything inside the file is readable by humans. However, some data is stored as readable text.

Examples include:

- IP addresses.
- Port numbers.
- File paths.
- Error messages.
- Function names.
- Commands.
- URLs.
- Configuration values.

The `strings` command extracts readable sequences from a binary file.

### Why use it?

Instead of immediately trying to understand machine instructions, I can first search for readable clues.

This is a useful beginner-friendly approach because it gives us an initial idea of what the program might do.

**Important limitation:** Finding a string in a binary does not prove that the program actually uses it. We need to investigate its context and references before making a strong conclusion.

### Step 1 – Navigate large output with `less`

```bash
strings agent | less
```

This command introduces the pipe symbol (`|`).

A pipe takes the output from one command and passes it as input to another command.

Here:

1. `strings agent` extracts readable strings.
2. `|` passes the output to `less`.
3. `less` allows us to browse the output page by page.

Useful `less` keyboard shortcuts:

| Key | Purpose |
|---|---|
| `/192` | Search for text containing `192` |
| `/connect` | Search for `connect` |
| `n` | Move to the next match |
| `N` | Move to the previous match |
| `q` | Quit |

This is much easier than allowing a large amount of output to flood the terminal.

### Step 2 – Search for network-related strings

```bash
strings agent | grep -Ei '192\.168|connect|socket|port|http|https'
```

Let's break this down.

**`grep`**

Searches text for a particular word or pattern.

**`-E`**

Enables extended regular expressions. This allows more flexible search patterns.

**`-i`**

Makes the search case-insensitive.

For example, it matches `CONNECT`, `Connect`, and `connect`.

**`192\.168`**

Searches for the beginning of an IP address pattern.

The backslash before the dot matters because a dot in a regular expression normally represents any character. Escaping it makes it a literal dot.

**Why search for these terms?**

I was looking for possible network-related configuration and communication information.

The investigation identified:

```text
192.168.56.1
```

This was the hardcoded C2 IP address reported in the challenge analysis.

### Sherlock Question 2

**What is the hardcoded C2 IP address?**

Answer:

```text
192.168.56.1
```

### What is C2?

C2 means Command and Control.

It refers to infrastructure used by an attacker to communicate with compromised systems.

A simplified communication pattern looks like this:

1. Malware runs on a compromised machine.
2. The malware attempts to connect to a remote server.
3. The remote server may send instructions.
4. The malware processes those instructions.
5. The malware may send information or command results back.

The IP address found in the binary is a useful network indicator.

However, a hardcoded address alone does not prove that a successful connection occurred.

---

## 7. Identify the C2 Port

An IP address identifies a network host, but we also need to identify the port used by the malware.

I searched for network-related values:

```bash
strings agent | grep -E '4445|port|connect'
```

### Why use this command?

The command combines three operations:

1. `strings agent` extracts readable text.
2. The pipe sends that text to `grep`.
3. `grep -E` searches for any of the specified patterns.

The expression:

```text
4445|port|connect
```

means that `grep` should find matches for `4445`, `port`, or `connect`.

The investigation identified:

```text
4445
```

The supplied analysis also notes that the port's meaning should be verified through disassembly rather than assuming that every occurrence of the number represents a network port.

### Sherlock Question 3

**Which port does the malware use for C2 communication?**

Answer:

```text
4445
```

### Complete C2 endpoint

Combining the IP address and port gives:

```text
192.168.56.1:4445
```

**Why is this important?**

- The IP address identifies the remote host.
- The port identifies the application endpoint on that host.

Together, they provide a more useful network indicator for a SOC investigation.

---

## 8. Identify the Reconnection Interval

Next, I investigated how the malware behaves when it cannot connect to its C2 server.

A malware agent may attempt to reconnect after a failed connection.

Understanding the retry interval can help analysts identify repeated connection attempts in network logs.

### Step 1 – Search for connection and sleep-related strings

```bash
strings agent | grep -Ei 'sleep|reconnect|retry'
```

The investigation identified an error message:

```text
connect() failed: trying to reconnect
```

### Does this tell us the exact retry interval?

No.

The message tells us that the program contains reconnect-related behaviour, but it does not reveal how long the malware waits.

To understand the timing, we need to inspect the program's symbols and code.

### Step 2 – Examine the binary's symbols

```bash
nm -C agent | less
```

### What is `nm`?

`nm` is a Linux utility that displays symbol information from executable files and object files.

A symbol is a name associated with something inside a program.

For example, symbols can represent:

- Functions.
- Global variables.
- Static variables.

Function names are especially useful during reverse engineering because they can provide clues about the program's internal structure.

### What does `-C` mean?

The `-C` option demangles C++ symbol names.

C++ compilers often change function names during compilation to encode information such as namespaces, classes, and function parameters.

This process is called name mangling.

Demangling converts those encoded names into a more readable form.

### Why use `less`?

A binary can contain many symbols.

Using `less` lets us search and navigate the output without displaying everything at once.

The supplied analysis identifies the binary as not stripped.

A stripped binary has much of its symbol and debugging information removed. A non-stripped binary can retain useful function names, making analysis easier.

### Step 3 – Understand the reconnect behaviour

The relevant connection-handling analysis identified a reconnect delay of:

```text
120 seconds
```

### Sherlock Question 4

**What is the reconnection interval?**

Answer:

```text
120
```

This means the agent waits 120 seconds before attempting another connection after a failed connection, according to the supplied analysis.

**SOC relevance:** If this behaviour is observed on a monitored host, repeated connection attempts at a consistent interval may provide a useful clue during network investigation.

---

## 9. Identify the Number of Commands Supported by the Agent

A post-exploitation agent may contain several built-in commands.

These commands can allow an attacker to interact with a compromised system without needing to manually type every operating-system command.

The next step was to identify the command handlers inside the binary.

### Step 1 – Search for possible command names

```bash
strings agent | grep -E 'users|netstat|privesc|sdestruct|killbpf|exit|kick'
```

### Why use this command?

I searched for terms that could represent the agent's capabilities.

The investigation identified strings including:

```text
get
recv
users
netstat
kick
privesc
sdestruct
killbpf
exit
```

These names provide clues about the functionality implemented by the agent.

For example:

| String | Possible meaning |
|---|---|
| `users` | User enumeration |
| `netstat` | Network information |
| `privesc` | Privilege-escalation-related functionality |
| `sdestruct` | Self-destruction-related functionality |
| `killbpf` | BPF-related functionality |
| `exit` | Exit command |

These are interpretations of the names, not proof of every function's exact behaviour.

### Step 2 – Identify command handler functions

```bash
nm agent | grep 'cmd_'
```

### Why use this command?

The command has two parts:

1. `nm agent` lists the binary's symbols.
2. `grep 'cmd_'` filters the output for symbol names containing `cmd_`.

The purpose is to identify functions that appear to handle commands.

This is more reliable for counting command handlers than simply counting interesting strings, because a string might appear more than once or might not represent an actual command handler.

The supplied investigation reports that the agent supports 11 commands.

### Sherlock Question 5

**How many commands does the agent support?**

Answer:

```text
11
```

### Why does this matter?

A post-exploitation agent is not necessarily just a basic reverse shell.

It may contain multiple built-in capabilities for interacting with a compromised Linux system.

For a SOC analyst, understanding these capabilities helps build an idea of what an attacker may be able to do after gaining access.

---

## 10. Identify the Networking Technology: io_uring

The next finding involved a Linux technology called `io_uring`.

### Step 1 – Search for io_uring references

```bash
strings agent | grep -i uring
```

### Why use this command?

- `strings` extracts readable text from the executable.
- `grep` searches the extracted text.
- `-i` makes the search case-insensitive.

I searched for `uring` because it is part of the name of the Linux interface `io_uring`.

The investigation identified these function names:

```text
io_uring_queue_init
io_uring_get_sqe
io_uring_submit
io_uring_wait_cqe
```

These names provide evidence that the binary contains references to the io_uring interface.

### Step 2 – Inspect ELF symbols

```bash
readelf -Ws agent | grep -i uring
```

### What is `readelf`?

`readelf` is a utility for examining ELF files.

It can display information about:

- ELF headers.
- Program headers.
- Section headers.
- Symbol tables.
- Dynamic linking information.

### Understanding the options

**`-W`**

Displays wide output instead of truncating long lines.

**`-s`**

Displays the symbol table.

The pipe then sends that output to `grep`, which searches for `uring`.

### Why use both `strings` and `readelf`?

They provide different types of information.

- `strings` finds readable text embedded in the binary.
- `readelf` helps inspect the executable's symbol information.

Using both gives us additional context about the binary's references to io_uring.

### What is io_uring?

`io_uring` is a Linux asynchronous I/O interface.

It allows programs to submit I/O operations through queues and receive completion notifications.

A simplified explanation:

- A program places an I/O request into a submission queue.
- The kernel processes the request.
- The result is made available through a completion queue.

This allows applications to handle I/O operations asynchronously.

### Why is this interesting in malware analysis?

It tells us something about the technology used by the binary.

It is also a useful clue when investigating unusual Linux programs that use less familiar I/O interfaces.

However, the presence of io_uring does not automatically mean the malware is malicious. It is one technical characteristic that should be considered alongside the other findings.

### Sherlock Question 6

**Which networking technology does the malware use?**

Answer:

```text
io_uring
```

---

## 11. Identify the File Used to Enumerate Logged-in Users

Next, I investigated how the malware identifies currently logged-in users.

This is useful because an attacker may want to know which users are active on a compromised machine.

### Step 1 – Search for login-related strings

```bash
strings agent | grep -Ei 'utmp|wtmp|users'
```

### Why use this command?

The search looks for:

- `utmp`
- `wtmp`
- `users`

These terms are associated with Linux login and session information.

The investigation identified:

```text
/var/run/utmp
```

### What is `/var/run/utmp`?

`utmp` is a Linux system database that records information about current login sessions.

Depending on the system and its implementation, the records can contain information such as:

- Username.
- Terminal.
- Login session information.
- Host information.

This can help a program identify users who are currently logged in.

### Sherlock Question 7

**Which file does the malware use to enumerate logged-in users?**

Answer:

```text
/var/run/utmp
```

### SOC relevance

Unexpected access to login-session information can be worth investigating when it is associated with suspicious processes.

It may indicate that a program is collecting information about the current system environment.

The presence of this path in the binary is a useful clue, but additional analysis is needed to establish exactly how and when the file is accessed.

---

## 12. Identify the Directory Associated with Privilege Escalation

The next question involved a directory associated with the malware's privilege-escalation-related functionality.

### Step 1 – Search for relevant strings

```bash
strings agent | grep -E '/usr/bin|privesc'
```

### Why use this command?

I searched for two related clues:

- `/usr/bin`
- `privesc`

The first is a Linux directory path, while the second appears to be associated with privilege-escalation functionality.

The investigation identified:

```text
/usr/bin
```

### What is `/usr/bin`?

On many Linux distributions, `/usr/bin` contains a large collection of executable programs.

These can include:

- Standard user commands.
- Administrative utilities.
- System tools.
- Other installed applications.

### What is privilege escalation?

Privilege escalation occurs when a user or process obtains permissions beyond those it originally had.

For example:

- A normal user obtains root privileges.
- A process gains access to restricted files.
- A program abuses a permission or configuration weakness.

### Sherlock Question 8

**Which directory is associated with the privilege-escalation functionality?**

Answer:

```text
/usr/bin
```

### Important forensic note

Finding `/usr/bin` in a binary does not prove that privilege escalation successfully occurred.

The path is a clue associated with the relevant functionality. To understand exactly how it is used, an analyst should inspect the corresponding function and its instructions.

---

## 13. Identify the BPF-related Artifact

The next step was to investigate strings associated with BPF.

### Step 1 – Search for BPF-related information

```bash
strings agent | grep -Ei 'bpf|anon_inode'
```

### Why use this command?

I searched for:

- `bpf`
- `anon_inode`

These terms can reveal references to Linux BPF-related functionality.

The investigation identified:

```text
anon_inode:bpf-map
```

### What is BPF?

BPF originally stood for Berkeley Packet Filter.

Modern Linux uses extended BPF, commonly called eBPF, for several types of kernel-level operations.

Examples include:

- Network monitoring.
- Performance analysis.
- Security observability.
- Tracing.
- Monitoring system activity.

### What is a BPF map?

A BPF map is a data structure that allows BPF programs and user-space applications to store and exchange information.

Different map types support different kinds of data and access patterns.

### What does `anon_inode:bpf-map` mean?

Linux can represent certain kernel objects through anonymous inodes.

The string:

```text
anon_inode:bpf-map
```

is associated with an anonymous inode representing a BPF map.

This is a useful clue that the binary contains functionality related to BPF objects.

### Sherlock Question 9

**Which BPF-related artifact was identified?**

Answer:

```text
anon_inode:bpf-map
```

### Why is this important?

The investigation also identified a command handler named:

```text
killbpf
```

This suggests that the agent contains functionality related to BPF.

The supplied analysis associates this functionality with interference in BPF-based monitoring.

To determine exactly what it does, we need to examine the function's instructions rather than relying only on its name.

---

## 14. Identify the First Kernel Tracing File Disabled by the Malware

This was the point where I moved from basic string analysis towards reverse engineering.

So far, I had mostly searched for readable information inside the executable.

Now I needed to understand what a particular function actually does.

For this, I used radare2.

### Step 1 – Install radare2

If it is not already installed:

```bash
sudo apt install radare2
```

**What does this command do?**

- `sudo` runs the command with elevated privileges.
- `apt` is the package manager used by Debian-based distributions.
- `install` tells the package manager to install a package.
- `radare2` is the package name.

I needed radare2 because it provides tools for inspecting compiled programs and understanding their internal instructions.

### Step 2 – Open the binary in radare2

```bash
r2 -A agent
```

### What does this command do?

- `r2` starts radare2.
- `-A` performs automatic analysis when opening the binary.
- `agent` is the executable being examined.

Automatic analysis attempts to identify useful information such as functions and code references.

**Important:** Opening a file in radare2 for static analysis does not mean that we are executing the malware.

### Step 3 – Understand the basic radare2 commands

Once inside radare2, the following commands are useful:

| Command | Purpose |
|---|---|
| `afl` | List discovered functions |
| `iz` | Display strings |
| `ii` | Display imported functions |
| `s main` | Seek to the main function |
| `pdf` | Disassemble the current function |
| `axt` | Find cross-references to an address |
| `q` | Quit radare2 |

These commands are useful because reverse engineering is often about moving between functions, strings, and the instructions that use them.

### Step 4 – List discovered functions

```text
afl
```

**What does `afl` mean?**

- `a` relates to analysis.
- `f` relates to functions.
- `l` means list.

It displays functions discovered by radare2.

A function is a section of a program that performs a particular task.

For example, a program may contain separate functions for:

- Establishing network connections.
- Handling commands.
- Enumerating users.
- Managing files.
- Cleaning up resources.

### Step 5 – Find the BPF-related function

```text
afl~killbpf
```

The `~` operator filters radare2 output.

Here, I searched the function list for:

```text
killbpf
```

This helped identify the function associated with the BPF-related behaviour.

### Step 6 – Navigate to the function

```text
s sym.cmd_killbpf
```

**What does `s` do?**

The `s` command changes the current analysis location, also called the seek position.

In this case, I navigated to the function:

```text
sym.cmd_killbpf
```

This allows us to inspect the function directly instead of searching through the entire executable.

### Step 7 – Disassemble the function

```text
pdf
```

**What does `pdf` do?**

It displays the disassembly of the current function.

Disassembly converts machine instructions into assembly-language representations that are easier for analysts to inspect.

For example, a function might contain instructions that:

1. Load a file path.
2. Open a file.
3. Write a value.
4. Close the file.

By examining these instructions and their arguments, we can understand what the function is attempting to do.

The relevant path identified during this analysis was:

```text
/sys/kernel/debug/tracing/tracing_on
```

### Sherlock Question 10

**What is the first kernel tracing file disabled by the malware?**

Answer:

```text
/sys/kernel/debug/tracing/tracing_on
```

### What is this file?

Linux provides kernel tracing capabilities through frameworks such as ftrace.

The `tracing_on` control file is used to enable or disable tracing.

Disabling tracing can reduce visibility into certain kernel activities.

### Why is this important for a SOC analyst?

Security monitoring depends on visibility.

If suspicious software attempts to interfere with monitoring or tracing, it may make it harder for defenders to investigate system activity.

This can be an indication of possible defense evasion.

**Important:** The presence of this path and the relevant function provide evidence of the malware's intended capability. Whether the action successfully occurred on an affected machine would require execution or system-level evidence.

---

## 15. Investigate the Malware's Self-Deletion Target

The supplied investigation also began examining whether the malware contains self-deletion functionality.

This is important because malware may attempt to remove its executable after running.

### Step 1 – Search for deletion-related strings

```bash
strings agent | grep -Ei 'unlink|proc/self|destruct'
```

### Why use this command?

I searched for three terms:

- `unlink`
- `proc/self`
- `destruct`

`unlink` is a Linux system call and command-related term associated with removing filesystem directory entries.

`/proc` is a virtual filesystem that exposes information about processes and the running system.

The search identified:

```text
/proc/self/exe
```

### What is `/proc/self/exe`?

Linux provides process information through the `/proc` filesystem.

The path:

```text
/proc/self
```

refers to the current process.

The special path:

```text
/proc/self/exe
```

is a symbolic link referring to the executable associated with the current process.

It can be useful when a program needs to refer to its own executable.

### Why is this interesting?

The combination of:

- A self-destruction-related function name.
- Deletion-related strings.
- `/proc/self/exe`.

provides a reason to investigate whether the program attempts to remove its own executable.

However, the supplied investigation text ends before showing the relevant function disassembly or confirming the deletion operation.

Therefore, I am recording this as an investigative lead, not a confirmed conclusion.

**Current finding:**

```text
/proc/self/exe
```

**Status:** Identified in the binary's strings; exact self-deletion behaviour requires further verification through function analysis.

---
## 16. Investigate the Self-Destruction Mechanism

The final two questions focus on how the agent identifies its own executable and how it receives the instruction to delete itself.

This is important because some malware attempts to remove its executable after performing its tasks. This can make later forensic investigation more difficult.

### Task 11 – Identify the procfs path used to locate the executable

The first step was to search the binary for references to its own process and executable.

Command:

```bash
strings agent | grep -Ei 'unlink|proc/self|destruct'
```

The investigation identified:

```text
/proc/self/exe
```

**What is `/proc/self/exe`?**

Linux provides process information through a virtual filesystem called `/proc`.

- `/proc` contains information about running processes and the system.
- `self` refers to the process accessing the path.
- `exe` is a symbolic link pointing to the executable associated with that process.

Therefore, `/proc/self/exe` allows a running program to refer to its own executable.

**Why is this important?**

If malware wants to remove its own executable, it first needs a way to identify the file associated with its running process.

The `/proc/self/exe` path provides a way to locate that executable.

**Task 11 Answer:**

```text
/proc/self/exe
```

### Task 12 – Identify the command string that triggers self-deletion

Next, I investigated the command handler associated with self-destruction.

Earlier string analysis identified:

```text
sdestruct
```

This is a clue that the agent contains a self-destruction-related command.

However, finding a string is not enough to prove that it is the exact command compared by the program. To verify this, we need to inspect the corresponding function.

Open the binary:

```bash
r2 -A agent
```

List functions containing the relevant name:

```text
afl~sdestruct
```

**Why use this command?**

- `afl` lists functions discovered by radare2.
- `~sdestruct` filters the output for functions containing `sdestruct`.

If the function is named `sym.cmd_sdestruct`, navigate to it:

```text
s sym.cmd_sdestruct
```

Then display its instructions:

```text
pdf
```

**What should we look for?**

Inspect the function for string comparisons or conditional checks.

For example, a program may compare an incoming command with a specific string. If the comparison succeeds, it may execute the self-destruction routine.

The important point is to identify the actual command string used in that comparison, rather than relying only on the function name.

**Likely Task 12 Answer from the earlier string findings:**

```text
sdestruct
```

**Verification note:** Confirm this value against the comparison inside the `cmd_sdestruct` function before treating it as a fully verified finding.

### Why are these findings important?

Together, these findings help explain the possible self-destruction mechanism:

1. The agent can refer to its own executable using `/proc/self/exe`.
2. It contains a self-destruction-related command handler.
3. The command may trigger the deletion routine.
4. This behaviour could make later malware collection and forensic analysis more difficult.

A SOC analyst should investigate whether the command was actually received and whether the executable was successfully deleted. Static analysis alone does not prove that either event occurred.
## 16. Indicators of Compromise (IOCs) and Important Findings

During this investigation, I identified the following indicators and technical characteristics.

### Network indicators

| Indicator | Finding |
|---|---|
| C2 IP address | `192.168.56.1` |
| C2 port | `4445` |
| Complete endpoint | `192.168.56.1:4445` |
| Reconnection interval | `120` seconds |

### File and system indicators

| Indicator | Finding |
|---|---|
| User enumeration file | `/var/run/utmp` |
| Privilege-escalation-related directory | `/usr/bin` |
| BPF-related artifact | `anon_inode:bpf-map` |
| Kernel tracing file | `/sys/kernel/debug/tracing/tracing_on` |
| Self-deletion-related path | `/proc/self/exe` |

### Malware characteristics

| Characteristic | Finding |
|---|---|
| File format | ELF |
| Architecture described in guidance | 64-bit x86-64 |
| Linking | Dynamically linked |
| Networking technology | `io_uring` |
| Supported commands | 11 |
| BPF-related handler | `killbpf` |
| Reconnection behaviour | 120-second delay |

### SHA256

```text
2d7b1b2178f76c26893b2a56cbf9b36700235259e76b893d53817d5b66b634a5
```

---

## 17. SOC Analyst Perspective

The purpose of malware analysis is not simply to collect strings or answer challenge questions.

The important part is understanding what the findings mean for defenders.

Based on the supplied static-analysis findings, the binary contains several capabilities that would be important to investigate in a real environment.

### 17.1 Command and Control communication

The binary contains a C2 endpoint:

```text
192.168.56.1:4445
```

A SOC analyst could use this information to search:

- Firewall logs.
- Network connection records.
- IDS/IPS alerts.
- Proxy logs, where applicable.
- EDR network telemetry.

The analyst would need to determine whether a host actually communicated with this endpoint.

### 17.2 User enumeration

The binary references:

```text
/var/run/utmp
```

This suggests functionality associated with identifying active login sessions.

If related activity were observed on a compromised Linux host, an analyst could investigate which process accessed the file and what happened around the same time.

### 17.3 BPF-related activity

The presence of:

```text
anon_inode:bpf-map
```

and the `killbpf` function is important because the binary contains BPF-related functionality.

The analyst should investigate whether the process attempted to interfere with BPF-based monitoring or other kernel-level security controls.

### 17.4 Kernel tracing interference

The identified path:

```text
/sys/kernel/debug/tracing/tracing_on
```

is associated with Linux kernel tracing.

An attempt to disable tracing could reduce visibility into system activity.

This is a potential defense-evasion concern.

### 17.5 Possible self-deletion

The path:

```text
/proc/self/exe
```

is an additional investigative lead.

If self-deletion behaviour is confirmed, defenders should consider collecting forensic evidence before the file disappears.

---

## 18. Final Sherlock Answers

| Question | Answer |
|---|---|
| Q1 – SHA256 hash | `2d7b1b2178f76c26893b2a56cbf9b36700235259e76b893d53817d5b66b634a5` |
| Q2 – C2 IP address | `192.168.56.1` |
| Q3 – C2 port | `4445` |
| Q4 – Reconnection interval | `120` |
| Q5 – Number of supported commands | `11` |
| Q6 – Networking technology | `io_uring` |
| Q7 – Logged-in user enumeration file | `/var/run/utmp` |
| Q8 – Privilege-escalation-related directory | `/usr/bin` |
| Q9 – BPF-related artifact | `anon_inode:bpf-map` |
| Q10 – First kernel tracing file disabled | `/sys/kernel/debug/tracing/tracing_on` |

---

## 19. What I Learned

PhantomRing helped me understand the basic workflow of static Linux malware analysis.

Before this challenge, reverse engineering could seem difficult because compiled programs contain machine instructions rather than readable source code.

This investigation showed me that I can start with simpler tools and gradually move towards more advanced analysis.

My main takeaways:

1. **File identification:** The `file` command helps identify the format and architecture of a suspicious executable.
2. **Hashing:** SHA256 provides a useful identifier for malware samples.
3. **String extraction:** The `strings` command can reveal useful information hidden inside compiled binaries.
4. **Searching:** `grep` helps narrow down large amounts of output.
5. **Symbol analysis:** `nm` helps identify functions and understand the structure of a program.
6. **ELF analysis:** `readelf` provides information about the executable and its symbols.
7. **Reverse engineering:** radare2 allows analysts to inspect functions and understand their instructions without executing the malware.
8. **IOC extraction:** IP addresses, ports, hashes, and file paths can support detection and incident response.
9. **Defence evasion:** BPF and kernel tracing-related functionality can be important clues when investigating suspicious Linux software.

## 20. Conclusion

PhantomRing was a useful introduction to static malware analysis and reverse engineering.

By combining basic Linux commands with binary-analysis tools, I identified the sample's SHA256 hash, C2 endpoint, reconnection interval, supported command count, and several Linux-specific capabilities.

The most valuable lesson was learning how to move from a simple readable string to a deeper investigation of the function that uses it.

I also learned that finding a suspicious string does not automatically prove that the associated action occurred. A good malware investigation must distinguish between what the binary contains, what its code appears designed to do, and what actually happened on an affected system.

This challenge strengthened my understanding of Linux malware analysis, ELF binaries, IOC extraction, and the importance of evidence-based reporting.
