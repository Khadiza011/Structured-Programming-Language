<p align="center">
  <img src="../../assets/file-read-banner.svg" alt="File Reading in C" width="100%">
</p>

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/SPL-Home-34658a?style=flat-square&amp;labelColor=10243a" alt="Repository home"></a>
  <a href="../README.md"><img src="https://img.shields.io/badge/Topic-File_Handling-34658a?style=flat-square&amp;labelColor=10243a" alt="File Handling"></a>
  <a href="#available-programs"><img src="https://img.shields.io/badge/Practice-2_Programs-34658a?style=flat-square&amp;labelColor=10243a" alt="Practice programs"></a>
</p>

## Introduction

File reading allows a C program to retrieve information from an existing file. This folder demonstrates two approaches: reading integers with `fscanf()` and reading text with `fgets()`.

## Available Programs

| Source code | Task | Required input file |
|---|---|---|
| [FileRead.c](./FileRead.c) | Read and display integers, count successful reads | `demo.text` |
| [FileReading.c](./FileReading.c) | Read and display text | `data.txt` |

## How File Reading Works

1. Declare a file pointer (`FILE *`).
2. Open an existing file using `fopen()` with mode `"r"`.
3. Check whether the pointer is `NULL` before reading.
4. Read and display the contents using a loop.
5. Close the file using `fclose()`.

```c
FILE *fp = fopen("demo.text", "r");
if (fp == NULL)
{
    perror("Error opening file");
    return 1;
}
```

Read mode does not create a missing file or erase its contents.

## 1. Reading Integers

[Open source code](./FileRead.c)

The program reads integers one by one using `fscanf()`, prints each number, and counts successful conversions.

```c
while (fscanf(fp, "%d", &n) == 1)
{
    printf("The number from the file is: %d\n", n);
    numbers_found++;
}
```

Create a file named **`demo.text`** in the working directory with the following content:

```text
10
20
30
40
50
```

**Expected output**

```text
The number from the file is: 10
The number from the file is: 20
The number from the file is: 30
The number from the file is: 40
The number from the file is: 50
```

If no integer is successfully read, the program displays:

```text
No valid integers found in the file.
```

Note that `fscanf()` stops at the first invalid integer token, even if more integers appear later in the file. The message above also appears if the first token is invalid.

## 2. Reading Text

[Open source code](./FileReading.c)

The program uses a character buffer and `fgets()` to read text until no further data can be read.

```c
char text[100];
while (fgets(text, sizeof(text), file) != NULL)
{
    printf("%s", text);
}
```

Create **`data.txt`** in the working directory:

```text
Hello, C!
Learning file handling.
```

**Expected output**

```text
Hello, C!
Learning file handling.
```

If the file cannot be opened, the program prints `File not found.` A long line may be read in several chunks because the buffer holds at most 99 characters plus the null terminator.

## Functions Used

| Function | Purpose |
|---|---|
| `fopen()` | Open an existing file in read mode |
| `fscanf()` | Read formatted values |
| `fgets()` | Read bounded text into a buffer |
| `printf()` | Display output on the console |
| `perror()` | Report a file-opening error |
| `fclose()` | Close the file |

## Compile and Run

Open a terminal in the `File Read` folder. Create the required input files before running the programs.

```bash
gcc FileRead.c -o file_read
gcc FileReading.c -o file_reading
```

Linux/macOS:

```bash
./file_read
./file_reading
```

Windows (PowerShell):

```powershell
.\file_read.exe
.\file_reading.exe
```

In Code::Blocks, open one source file at a time and use **Build and Run**. Make sure the input file is in the program's current working directory, which may differ from the source directory.

## Important Points

- Always check the result of `fopen()` before using the file pointer.
- Check the return value of reading functions rather than using `while (!feof(fp))`.
- Match the filename exactly: `demo.text` and `demo.txt` are different names.
- Close the file when reading is complete.
- For production code, use `ferror()` to distinguish read errors from normal end-of-file.

## Complexity

Both programs process the input sequentially: O(n) time in the amount of input processed and O(1) auxiliary space with a fixed-size buffer or fixed number of variables.

## Practice Ideas

- Read five integers and calculate their sum and average.
- Find the maximum integer in a file.
- Count characters in a text file.
- Try an empty file and a missing file to understand error handling.

## Author

**Khadiza Rehan**

---

<p align="center">
  <a href="../README.md">Back to File Handling</a> &nbsp;·&nbsp; <a href="../../README.md">Repository Home</a>
</p>
