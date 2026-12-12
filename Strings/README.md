<p align="center">
  <img src="../assets/strings-banner.svg" alt="Strings in C — character arrays and null termination" width="100%">
</p>

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/SPL-Home-28617a?style=flat-square&amp;labelColor=091c30" alt="Home"></a>
  <a href="#practice-problems"><img src="https://img.shields.io/badge/Practice-15_Problems-28617a?style=flat-square&amp;labelColor=091c30" alt="15 Problems"></a>
  <a href="#additional-program"><img src="https://img.shields.io/badge/C-16_Programs-28617a?style=flat-square&amp;labelColor=091c30&amp;logo=c&amp;logoColor=white" alt="16 Programs"></a>
</p>

## Introduction

A string in C is a sequence of characters terminated by the null character (`\0`). Strings are stored in character arrays and are useful for processing names, messages and other text.

## Topics

- String input and output, declaration and indexing
- String length, copy, comparison and concatenation
- Character and word counting, case conversion
- Reversal, palindrome checking, sorting and frequency analysis

## Declaration and Initialization

```c
char str[] = "Hello";
```

```text
Index:    0    1    2    3    4    5
Value:    H    e    l    l    o   \0
```

The string has length 5 and occupies 6 bytes in this array, including the null terminator. Indexing starts at zero; `str[1]` is `'e'`.

## String Input and Output

Use `fgets()` to read a line, including spaces. It may retain the newline, which can be removed safely:

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char str[100];
    if (fgets(str, sizeof str, stdin) != NULL)
    {
        str[strcspn(str, "\n")] = '\0';
        printf("%s\n", str);
    }
    return 0;
}
```

## Traversing a String

Visit characters until the null terminator. For example, calculate length without `strlen()`:

```c
int i = 0;
while (str[i] != '\0')
{
    i++;
}
printf("Length: %d\n", i);
```

## Common String Operations

| Function (`<string.h>`) | Purpose |
|---|---|
| `strlen(s)` | Count bytes before the null terminator |
| `strcpy(dest, src)` | Copy a string into a sufficiently large destination |
| `strcat(dest, src)` | Append a string to a sufficiently large destination |
| `strcmp(a, b)` | Compare strings; returns zero when equal |

For worksheet questions 1 and 2, implement the logic manually instead of using the corresponding library functions.

## Practice Problem Sheet

<p align="center">
  <a href="./%20String%20Practice%20Problems.pdf">
    <img src="https://img.shields.io/badge/Problem_Sheet-View_PDF-28617a?style=for-the-badge&amp;labelColor=091c30" alt="View String Practice Problem Sheet">
  </a>
</p>

The original worksheet contains 15 questions with sample inputs, outputs and difficulty levels. Try each task independently before opening the related C program.

## Practice Problems

**Difficulty:** ★ Easy · ★★ Intermediate · ★★★ ·

| No. | Problem | Task | Difficulty | Source code |
|---|---|---|---|---|
| 01 | String length | Count characters without a string library function | ★ | [`01_Length.c`](./01_Length.c) |
| 02 | Concatenation | Join two strings without a string library function | ★ | [`02_Concatenate.c`](./02_Concatenate.c) |
| 03 | Count vowels | Count vowels in a string | ★ | [`03_Count_Vowels.c`](./03_Count_Vowels.c) |
| 04 | Count words | Count words separated by whitespace | ★ | [`04_Count_Words.c`](./04_Count_Words.c) |
| 05 | Reverse string | Reverse character order | ★★ | [`05_Reverse_String.c`](./05_Reverse_String.c) |
| 06 | Uppercase | Convert lowercase letters to uppercase | ★ | [`06_Lower_to_Upper.c`](./06_Lower_to_Upper.c) |
| 07 | Toggle case | Switch uppercase and lowercase letters | ★ | [`07_Toggle_Case.c`](./07_Toggle_Case.c) |
| 08 | Sort characters | Arrange characters in ascending order | ★★ | [`08_Sort_String.c`](./08_Sort_String.c) |
| 09 | Character frequency | Count a character regardless of case | ★ | [`09_Count_Character.c`](./09_Count_Character.c) |
| 10 | Palindrome | Check whether a string reads the same in reverse | ★★ | [`10_Palindrome.c`](./10_Palindrome.c) |
| 11 | Sum of digits | Add individual digit values in a string | ★★ | [`11_Add_Digits.c`](./11_Add_Digits.c) |
| 12 | Word frequency | Count occurrences of a word | ★★★ | [`12_Count_Word.c`](./12_Count_Word.c) |
| 13 | Remove repeated characters | Keep the first occurrence of each character | ★★★ | [`13_Remove_Repeated.c`](./13_Remove_Repeated.c) |
| 14 | Maximum frequency | Find a most frequently occurring character | ★★★ | [`14_Max_Occurring.c`](./14_Max_Occurring.c) |
| 15 | Reverse words | Reverse word order without reversing individual words | ★★★ | [`15_Reverse_Words.c`](./15_Reverse_Words.c) |

## Additional Program

| Source code | Topic |
|---|---|
| [`16_compare_strings.c`](./16_compare_strings.c) | Compare two strings |

## Important Notes About the Worksheet and Programs

- The worksheet examples generally show text without a separate length input. Programs 01–15 in the original repository read one or more sizes first. Check each program's input format before running it.
- These existing programs use `gets()`, which is unsafe and was removed in C11. Prefer bounded `fgets()` with enough space for the terminator. The source files are unchanged; modern compilers may reject them.
- Question 8's samples suggest character-code sorting, including spaces and symbols, rather than dictionary ordering.
- Question 13's second sample does not clearly match case-sensitive duplicate removal; the existing program keeps the first occurrence of each distinct character.
- Question 14's samples suggest case-insensitive counting and permit a tied maximum. The existing program counts case-sensitively and keeps the first maximum, so its output can differ.

## How to Practice

1. Start with length, concatenation and counting.
2. Trace the indexes and the null terminator on paper.
3. Move on to reversing, sorting and frequency problems.
4. Test empty strings, spaces, repeated letters and mixed case where applicable.

## Compile and Run

For a modern C-compatible program, for example:

```bash
cd Strings
gcc -std=c11 16_compare_strings.c -o program
./program
```

On Windows, run `program.exe`. Legacy examples using `gets()` need safe input updates before modern compilation; do not use `gets()` in new programs.

## Conclusion

Strings combine arrays, loops and conditions to solve text-processing problems. Understanding character indexing and null termination makes more advanced string operations easier.

---

<p align="center"><a href="../README.md">Repository Home</a> · <a href="#practice-problems">Practice Problems</a></p>
