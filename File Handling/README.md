<p align="center">
  <img src="../assets/file-handling-banner.svg" alt="File Handling in C" width="100%">
</p>

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/SPL-Home-376486?style=flat-square&amp;labelColor=0c1c30" alt="Repository Home"></a>
  <a href="#foundation-examples"><img src="https://img.shields.io/badge/C-10_Programs-376486?style=flat-square&amp;labelColor=0c1c30" alt="10 C Programs"></a>
  <a href="#file-opening-modes"><img src="https://img.shields.io/badge/Files-Read_%26_Write-376486?style=flat-square&amp;labelColor=0c1c30" alt="File Opening Modes"></a>
</p>

## Introduction

File handling allows a C program to store information in files and retrieve it later. Unlike ordinary local variables, data saved to a file can remain available after a program ends.

This folder contains beginner-friendly examples of opening, reading, writing and closing text files using `<stdio.h>`.

## Explore the Folder

| Section | What you will learn |
| :--- | :--- |
| [File Read](./File%20Read/) | Reading integers and text from existing files |
| [File Write](./File%20Write%20/) | Creating files and saving numbers or text |

## Basic File Handling Steps

1. Declare a file pointer using `FILE *`.
2. Open a file using `fopen()` with the appropriate mode.
3. Check whether the returned pointer is `NULL`.
4. Read or write data using the appropriate function.
5. Close the file using `fclose()`.

```c
FILE *fp = fopen("student.txt", "w");

if (fp == NULL)
{
    printf("File could not be opened.\n");
    return 1;
}

fprintf(fp, "Learning file handling.\n");
fclose(fp);
```

This snippet belongs inside `main()` with `#include <stdio.h>`. It creates or overwrites `student.txt` in the program's working directory.

## File Opening Modes

| Mode | Purpose | If the file does not exist | Existing contents |
| :---: | :--- | :--- | :--- |
| `r` | Read | Fails | Preserved |
| `w` | Write | Creates file | Erased on opening |
| `a` | Append | Creates file | Preserved; writes go to end |
| `r+` | Read and write | Fails | Preserved on opening |
| `w+` | Read and write | Creates file | Erased on opening |
| `a+` | Read and append | Creates file | Preserved; writes go to end |

> **Important:** Opening an existing file in `w` or `w+` mode removes its previous contents. Use `a` when you want to add new data without deleting existing data.

## Common File Functions

| Function | Purpose |
| :--- | :--- |
| `fopen()` | Open or create a file |
| `fclose()` | Close an open file |
| `fprintf()` | Write formatted data to a file |
| `fscanf()` | Read formatted data from a file |
| `fgets()` | Read text into a bounded character array |
| `fputs()` | Write a string to a file |

## Foundation Examples

| Source code | Description |
| :--- | :--- |
| [fopen.c](./fopen.c) | Open or create `student.txt` |
| [fclose.c](./fclose.c) | Open and close a file |
| [fprintf.c](./fprintf.c) | Save formatted student information |
| [fscanf.c](./fscanf.c) | Write and read a name and age |
| [fgets.c](./fgets.c) | Write and read a line of text |
| [fputs.c](./fputs.c) | Save strings in a text file |

## File Reading and Writing Programs

| Source code | Description | Data file |
| :--- | :--- | :--- |
| [FileRead.c](./File%20Read/FileRead.c) | Read integers until scanning stops | `demo.text` |
| [FileReading.c](./File%20Read/FileReading.c) | Read text using `fgets()` | `data.txt` |
| [FileWrite.c](./File%20Write%20/FileWrite.c) | Save user-entered integers | `sample.txt` |
| [FileWriting.c](./File%20Write%20/FileWriting.c) | Save predefined lines of text | `data.txt` |

## How to Compile and Run

Open a terminal in this folder. A C compiler such as GCC is required.

```bash
gcc fopen.c -o fopen
./fopen
```

On Windows (PowerShell):

```powershell
gcc fopen.c -o fopen.exe
.\fopen.exe
```

For programs inside the subfolders, open the corresponding folder first and compile its actual source filename. In Code::Blocks, open the C file and select **Build and Run**.

## Important Points

- Always check whether `fopen()` returns `NULL` before using the file pointer.
- Relative filenames are resolved from the program's working directory, which may differ from the source folder in an IDE.
- Create `demo.text` and `data.txt` before running the corresponding read-only examples. The name `demo.text` is intentional in the existing code.
- `fscanf()` returns the number of successfully matched items; an integer-reading loop stops at the first non-integer token or end of file.
- `fgets()` reads at most the buffer size minus one characters and adds a null terminator on success.
- Check read and write results in production programs, and close every successfully opened file.

## Learning Goal

Understand how programs create, open, read, write and close files. Practise the foundation examples first, then explore the separate File Read and File Write sections.

---

<p align="center"><a href="../README.md">Back to Repository Home</a></p>
