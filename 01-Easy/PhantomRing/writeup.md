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

Next, I investigated how the malware behaves when it cannot connect to its C2
