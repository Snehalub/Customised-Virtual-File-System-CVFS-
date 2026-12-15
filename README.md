# Marvellous CVFS – Customised Virtual File System

A C-based Virtual File System that simulates basic file management operations using in-memory data structures. It demonstrates important Operating System concepts such as inode management, file descriptors, file permissions, linked lists, and dynamic memory allocation.

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Why Virtual File System?](#2-why-virtual-file-system)
- [3. Key Features](#3-key-features)
- [4. System Architecture](#4-system-architecture)
- [5. Project Workflow](#5-project-workflow)
- [6. Important Data Structures](#6-important-data-structures)
- [7. Available Commands](#7-available-commands)
- [8. Technologies and Concepts Used](#8-technologies-and-concepts-used)
- [9. Compilation and Execution](#9-compilation-and-execution)
- [10. Sample Execution](#10-sample-execution)
- [11. Project Limitations](#11-project-limitations)
- [12. Learning Outcomes](#12-learning-outcomes)
- [Author](#author)

---

## 1. Project Overview

**Marvellous CVFS (Customised Virtual File System)** is a simplified implementation of a file system developed using the C programming language.

The project simulates how an operating system manages files internally. It provides a command-line interface through which users can create, read, write, list, view information about, and delete files.

Unlike a traditional file system, CVFS does not store user-created files on the computer's hard disk. All file information and contents are maintained in RAM using dynamically allocated memory.

The main purpose of this project is to understand the internal working of file management in an operating system.

---

## 2. Why Virtual File System?

CVFS is called a **Virtual File System** because it simulates file system operations without creating actual physical files on the computer's storage.

It manages files using memory-based structures such as:

- **Inodes** for storing file information.
- **File Tables** for maintaining file access information.
- **File Descriptors** for identifying opened files.
- **Memory Buffers** for storing actual file contents.

### In-Memory Storage Design

One of the main properties of CVFS is that it works entirely in **RAM**.

- Files are not stored permanently on the hard disk.
- File contents are stored in dynamically allocated memory buffers.
- File metadata is maintained using inode structures.
- File operations are performed on these in-memory structures.

**This is an intentional design choice, not a limitation caused by an incomplete implementation.**

Since the system uses RAM for storage, all file data is temporary and is lost when the program terminates.

---

## 3. Key Features

- Interactive command-line interface.
- File creation with permission settings.
- File reading and writing.
- File listing (`ls` and `ls -a`).
- File information display using inode metadata (`stat`).
- File deletion (`unlink`).
- Inode management.
- File descriptor handling.
- Dynamic memory allocation.
- RAM-based file storage.
- Command help and manual information (`help` and `man`).

---

## 4. System Architecture

The following diagram represents the major components of CVFS in `CVFS.c` and their actual relationships:

```mermaid
flowchart TD
    U["User"] <--> CLI["CVFS Command Interface (main loop)"]
    CLI -->|"Startup"| INIT["System Initialization (StartAuxillaryDataInitialisation)"]
    CLI --> CP["Command Parsing and Processing"]
    CP --> CH["Command Handlers"]

    INIT --> BB["BootBlock (bootobj)"]
    INIT --> UA["UAREA (uareaobj)"]
    INIT --> SB["SuperBlock (superobj)"]
    INIT --> DILB["DILB (Singly Linked List via head)"]

    CH -->|"creat / write / read / unlink"| UA
    CH -->|"creat / unlink"| SB
    CH -->|"creat / ls / ls -a / stat / unlink"| DILB

    UA --> UFDT["UFDT - User File Descriptor Table (slots 0-2 reserved; 3-4 usable)"]
    UFDT --> FT["FileTable"]
    FT --> IN["Inode"]
    IN --> BUF["File Buffer (Temporary Content in RAM)"]

    DILB -->|"head links Inode chain via next"| IN
    SB -. "Maintains TotalInodes & FreeInodes" .-> DILB
```

### Architecture Explanation

**1. User and Command Interface**

The user enters commands through the CVFS terminal. The command interface accepts the input and passes it for processing.

**2. Command Processing**

The entered command is parsed and the appropriate command handler is executed.

**3. BootBlock**

Contains boot-related initialization information populated during system startup.

**4. SuperBlock**

Maintains information about the total number of inodes and the number of free inodes.

**5. UAREA**

Maintains process-related information and the **User File Descriptor Table (UFDT)**.

**6. UFDT (User File Descriptor Table)**

Contains 5 entries (`0` to `4`) that refer to **FileTable** structures. File descriptor slots `0`, `1`, and `2` are reserved, leaving only **two usable user file descriptor slots (`3` and `4`)** to identify files during operations.

**7. FileTable**

Maintains information about an opened file, including its access mode, read offset, write offset, and pointer to its inode.

**8. Inode**

Stores file metadata such as:

- File name
- Inode number
- Maximum file size
- Actual file size
- File type
- Reference count
- File permissions
- Pointer to the file buffer

**9. DILB**

**DILB** is implemented as a **singly linked list** containing inode structures. It maintains the available inode entries used by the virtual file system.

**10. File Buffer**

Each file has a dynamically allocated memory buffer that stores its actual content. This buffer exists in RAM and is not a physical file on the hard disk.

---

## 5. Project Workflow

The following diagram explains how CVFS works from program startup to termination:

```mermaid
flowchart TD
    A(["Program Start"]) --> B["Initialize BootBlock"]
    B --> C["Initialize UAREA"]
    C --> D["Initialize SuperBlock"]
    D --> E["Initialize DILB and Inodes"]
    E --> F["Display CVFS Command Prompt"]

    F --> G["Accept User Command"]
    G --> H["Parse Command"]
    H --> I{"Identify Command"}

    I -->|"creat"| J["Create Inode and FileTable"]
    J --> K["Allocate File Buffer in RAM"]
    K --> L["Assign File Descriptor (3 or 4)"]

    I -->|"write"| M["Access File Using FD"]
    M --> N["Write Data into RAM Buffer"]

    I -->|"read"| O["Access File Using FD"]
    O --> P["Read Data from RAM Buffer"]

    I -->|"ls / ls -a"| Q["List Available Files"]
    I -->|"stat"| R["Display Inode Information"]
    I -->|"unlink"| S["Delete File and Release Resources"]
    I -->|"help / man / clear"| T["Execute Utility Command"]
    I -->|"Invalid / Unknown"| ERR["Display Command or Parameter Error"]
    I -->|"exit"| EXIT["Print Exit Message"]

    L --> RES["Display Result"]
    N --> RES
    P --> RES
    Q --> RES
    R --> RES
    S --> RES
    T --> RES
    ERR --> RES

    RES --> F
    EXIT --> W(["Terminate Program"])
```

### File Creation and Management Flow

When a user creates a file:

1. The `creat` command is entered.
2. CVFS checks the available resources.
3. An inode is assigned to the new file.
4. A **FileTable** structure is created.
5. Memory is allocated for the file buffer.
6. A **file descriptor** is assigned to identify the file.

When the user writes data, the content is copied into the file's RAM buffer.

When the user reads data, CVFS accesses the corresponding file through its file descriptor and reads the content from the buffer.

When the user deletes a file using `unlink`, its allocated resources are released and the inode becomes available again.

---

## 6. Important Data Structures

| Data Structure | Purpose |
| :--- | :--- |
| **BootBlock** | Maintains boot-related initialization information. |
| **SuperBlock** | Maintains total and free inode counters. |
| **UAREA** | Stores process information and `UFDT`. |
| **UFDT** | Maintains references to `FileTable` structures (slots `0–2` reserved; only slots `3` and `4` available for user files). |
| **FileTable** | Stores file access mode, read offset, write offset, and inode pointer. |
| **Inode** | Stores file metadata, permissions, and buffer pointer. |
| **DILB** | Singly linked list containing inode structures. |

### Relationship Between Data Structures

The file access relationship can be understood as:

```text
UAREA
  |
  v
UFDT
  |
  v
FileTable
  |
  v
Inode
  |
  v
File Buffer (RAM)
```

**DILB** maintains the singly linked list of inode structures, while **SuperBlock** maintains inode counters.

---

## 7. Available Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `help` | Displays available commands. | `help` |
| `clear` | Clears the terminal screen. | `clear` |
| `creat` | Creates a new file with permissions. | `creat Demo.txt 3` |
| `write` | Writes content into a file. | `write 3` |
| `read` | Reads content from a file. | `read 3 10` |
| `ls` | Lists available files. | `ls` |
| `ls -a` | Lists files with inode number and actual file size. | `ls -a` |
| `stat` | Displays file information. | `stat Demo.txt` |
| `unlink` | Deletes a file. | `unlink Demo.txt` |
| `man` | Displays manual information for supported commands (`exit`, `ls`, `clear`, `creat`, `unlink`, `stat`). | `man creat` |
| `exit` | Terminates the CVFS program. | `exit` |

### File Permission Values

| Permission | Meaning |
| :--- | :--- |
| `1` | Read |
| `2` | Write |
| `3` | Read + Write |

> [!NOTE]
> The `open` and `close` commands are not implemented in the current version.

---

## 8. Technologies and Concepts Used

| Technology / Concept | Usage |
| :--- | :--- |
| **C Programming** | Main programming language. |
| **GCC** | Compiles the C source code. |
| **Structures** | Organizes file system information. |
| **Pointers** | Connects different data structures. |
| **Singly Linked List** | Maintains inode structures. |
| **Dynamic Memory Allocation** | Allocates memory for file contents and structures. |
| **File Descriptors** | Identifies files during operations. |
| **Operating System Concepts** | Demonstrates file management and memory handling. |

---

## 9. Compilation and Execution

### Prerequisites

- Windows operating system.
- GCC compiler installed.
- C source code (`CVFS.c`).

### Step 1: Open the Project Directory

Open Command Prompt or PowerShell and navigate to the project folder:

```powershell
cd C:\Users\sneha\OneDrive\Desktop\CVFS
```

### Step 2: Compile the Program

```powershell
gcc CVFS.c -o myexe
```

### Step 3: Execute the Program

```powershell
.\myexe
```

The CVFS command prompt will appear after successful initialization.

---

## 10. Sample Execution

The following example demonstrates the basic file management operations.

### Create a File

```text
Marvellous CVFS : > creat Demo.txt 3
```

### Write Content

```text
Marvellous CVFS : > write 3
Enter the data : Hello CVFS
10 bytes gets successfully written
```

### Read Content

```text
Marvellous CVFS : > read 3 10
Hello CVFS
```

### Display File Information

```text
Marvellous CVFS : > stat Demo.txt
```

The command displays information such as inode number, maximum size, actual size, reference count, permissions, and file type.

### List Files

```text
Marvellous CVFS : > ls
Demo.txt
```

### Delete a File

```text
Marvellous CVFS : > unlink Demo.txt
```

### Exit

```text
Marvellous CVFS : > exit
```

*Note: The output above is illustrative. Exact formatting and messages may vary depending on the program execution.*

---

## 11. Project Limitations

- File contents are stored only in RAM.
- Data is not preserved after program termination.
- The system supports a maximum of **5 inode structures**.
- Each file has a maximum buffer capacity of **50 bytes**.
- File descriptor slots `0`, `1`, and `2` are reserved, leaving only **2 usable file descriptor slots (`3` and `4`)**.
- It is a simplified file system simulation and does not replace a real operating system file system.

---

## 12. Learning Outcomes

Through this project, I explored:

- How file systems organize and manage files.
- How inode structures maintain file metadata.
- How file descriptors and file tables are related.
- How linked lists can be used to manage system resources.
- How dynamic memory allocation works in C.
- How read and write operations work with memory buffers.
- How an operating system manages file permissions and file information.

---

## Author

**Snehal Balsaraf**

Project: Marvellous CVFS – Customised Virtual File System

Language: C
