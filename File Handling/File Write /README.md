<p align="center">
  <img src="../../assets/file-write-banner.svg" alt="File Writing in C" width="100%">
</p>

<p align="center">
  <a href="../../"><img src="https://img.shields.io/badge/SPL-Home-32677e?style=flat-square&labelColor=0c2134" alt="Home"></a>
  <a href="../"><img src="https://img.shields.io/badge/Topic-File_Handling-32677e?style=flat-square&labelColor=0c2134" alt="File Handling"></a>
  <a href="#available-programs"><img src="https://img.shields.io/badge/Practice-2_Programs-32677e?style=flat-square&labelColor=0c2134" alt="Programs"></a>
</p>

## Introduction

File writing allows a C program to store information in a file so that it can be used later. This folder demonstrates writing user-entered integers and predefined text using `fprintf()`.

## Available Programs

| Source code | Task | Output file |
| :--- | :--- | :--- |
| [FileWrite.c](./FileWrite.c) | Write integers entered by the user | `sample.txt` |
| [FileWriting.c](./FileWriting.c) | Write predefined text | `data.txt` |

## How File Writing Works

1. Declare a file pointer using `FILE *fp`.
2. Open or create a file using `fopen()`.
3. Check whether the pointer is `NULL` before using it.
4. Write data using `fprintf()`.
5. Close the file using `fclose()`.

```c
FILE *fp = fopen("sample.txt", "w");
if (fp == NULL)
{
    printf("Can't create file.\n");
    return 1;
}
fprintf(fp, "%d\n", 25);
fclose(fp);
```

## 1. Writing Integers from User Input

The program [FileWrite.c](./FileWrite.c) first reads the number of integers, then writes each integer on a separate line.

### Sample input

```text
5
10 20 30 40 50
```

### Console output

```text
File created successfully.
How many numbers do you want to write? Enter 5 numbers:
Data written to sample.txt successfully.
```

The prompts appear alongside user input in an interactive terminal.

### Generated sample.txt

```text
10
20
30
40
50
```

## 2. Writing Predefined Text

[FileWriting.c](./FileWriting.c) creates `data.txt` and writes two fixed lines without taking user input.

### Writing logic

```c
fprintf(file, "Welcome to C programming.\n");
fprintf(file, "File handling is easy to learn.\n");
```

### Generated data.txt

```text
Welcome to C programming.
File handling is easy to learn.
```

### Console output

```text
Data saved successfully.
```

## File Opening Modes

| Mode | Meaning |
| :--- | :--- |
| `w` | Create a file or erase existing contents before writing |
| `a` | Create a file or append data to the end |
| `w+` | Open for reading and writing, truncating existing contents |
| `a+` | Open for reading and appending, preserving existing contents |

> **Important:** Both provided programs use `w` mode. Running them again replaces the contents of their respective output files.

## Functions Used

| Function | Purpose |
| :--- | :--- |
| `fopen()` | Open or create a file |
| `scanf()` | Read user input |
| `fprintf()` | Write formatted data to a file |
| `fclose()` | Close the file and flush buffered output |
| `exit()` | Terminate the program on failure |

## Compile and Run

Open a terminal in this folder and compile each program separately.

```bash
gcc FileWrite.c -o file_write
./file_write
```

```bash
gcc FileWriting.c -o file_writing
./file_writing
```

On Windows, use `gcc FileWrite.c -o file_write.exe` and run `file_write.exe` in Command Prompt (or `./file_write.exe` in PowerShell). The output files are created in the program's current working directory.

## Important Points

- Check the return value of `fopen()` before writing.
- Enter a valid nonnegative count and the requested number of integers in `FileWrite.c`. The existing program does not validate `scanf()` results.
- Use `a` mode if existing data should be preserved.
- For robust programs, also check the return values of `fprintf()` and `fclose()` for write failures.
- Close a file when it is no longer needed.

## Time and Space Complexity

| Program | Time | Auxiliary space |
| :--- | :--- | :--- |
| FileWrite.c | O(n), for n integers | O(1) |
| FileWriting.c | O(1), for fixed text | O(1) |

## Practice Ideas

- Append new numbers to an existing file.
- Save a student's name and marks to a text file.
- Read back the saved numbers using the examples in [File Read](../File%20Read/).

## Author

**Khadiza Rehan**

---

<p align="center"><a href="../">Back to File Handling</a> · <a href="../../">Repository Home</a></p>
