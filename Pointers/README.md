<p align="center">
  <img src="../assets/pointers-banner.svg" alt="Pointers in C — addresses and values" width="100%">
</p>
<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/SPL-Home-344f80?style=flat-square&amp;labelColor=101a32" alt="Repository Home"></a>
  <a href="#foundation-examples"><img src="https://img.shields.io/badge/Examples-7-344f80?style=flat-square&amp;labelColor=101a32" alt="Foundation examples"></a>
  <a href="#practice-problems"><img src="https://img.shields.io/badge/Practice-8_Problems-344f80?style=flat-square&amp;labelColor=101a32" alt="Practice problems"></a>
</p>

## Introduction

A pointer is a variable that stores an address. In C, pointers help us access and modify variables indirectly, traverse arrays and strings, and share data with functions.

This folder contains seven foundation examples and eight worksheet solutions.

## Quick Pointer Notes

| Expression | Meaning |
|---|---|
| `&x` | Address of `x` |
| `int *p = &x;` | Declare a pointer to an integer and initialize it |
| `p` | Address stored in the pointer |
| `*p` | Value of the integer at that address |
| `%p` | Print an address using `(void *)` |

Actual memory addresses may differ between runs.

## Declaration and Dereferencing

```c
#include <stdio.h>

int main(void)
{
    int x = 25;
    int *p = &x;

    printf("%d\n", *p);
    *p = 50;
    printf("%d\n", x);
    return 0;
}
```

Output:

```text
25
50
```

`p` points to `x`, so changing `*p` changes `x` itself.

## Pointers and Arrays

An array name normally converts to a pointer to its first element when used in an expression. `p + 1` points to the next element, not necessarily the next byte.

```c
int a[] = {10, 20, 30};
int *p = a;
for (int i = 0; i < 3; i++)
    printf("%d ", *(p + i));
```

Output: `10 20 30`. Within bounds, `a[i]` and `*(a + i)` access the same element.

## Pointers and Strings

A character pointer can traverse a string until its null terminator (`\0`).

```c
char text[] = "Hello";
char *p = text;
while (*p != '\0') {
    printf("%c", *p);
    p++;
}
```

## Passing Addresses to Functions

C passes all arguments by value, including pointer values. Passing an address lets a function modify the original object.

```c
void swap(int *a, int *b)
{
    int temp = *a;
    *a = *b;
    *b = temp;
}
```

Call `swap(&x, &y)` with two integer variables.

## Foundation Examples

| Source code | What to learn |
|---|---|
| [pointer_basics.c](./pointer_basics.c) | Store an address and read a value |
| [print_variable_address.c](./print_variable_address.c) | Print addresses with `%p` |
| [pointer_declaration_examples.c](./pointer_declaration_examples.c) | Pointer declarations and dereferencing |
| [how_pointers_work.c](./how_pointers_work.c) | Modify a variable through a pointer |
| [print_array_using_pointer.c](./print_array_using_pointer.c) | Traverse integer arrays |
| [print_string_using_pointer.c](./print_string_using_pointer.c) | Traverse characters |
| [array_of_string_pointers.c](./array_of_string_pointers.c) | Store pointers to multiple strings |

## Practice Problem Sheet

<p align="center">
  <a href="./Pointer.pdf"><img src="https://img.shields.io/badge/Problem_Sheet-View_PDF-344f80?style=for-the-badge&amp;labelColor=101a32" alt="View Pointer Practice Problem Sheet"></a>
</p>

The original worksheet contains eight problems with sample inputs, outputs and difficulty levels. Attempt each problem before opening the solution.

## Practice Problems

| No. | Problem | Level | Source code |
|---|---|---|---|
| 01 | Add two numbers using pointers | ★ | [C code](./01_add_two_numbers_pointers.c) |
| 02 | Find the maximum of two numbers | ★ | [C code](./02_maximum_using_pointer.c) |
| 03 | Print array elements without indexing | ★ | [C code](./03_print_array_without_index.c) |
| 04 | Calculate string length | ★ | [C code](./04_string_length_using_pointer.c) |
| 05 | Swap two variables | ★ | [C code](./05_swap_using_pointers.c) |
| 06 | Count vowels and consonants | ★ | [C code](./06_count_vowels_consonants_pointer.c) |
| 07 | Sum all array elements | ★★★ | [C code](./07_sum_array_using_pointers.c) |
| 08 | Print an array in reverse order | ★ | [C code](./08_reverse_array_pointer.c) |

## Important Notes

- Problem 3's sample gives size `3` but lists five integers. Use size `5` to reproduce the full sample output.
- The array solutions allocate 100 integers; keep input sizes within the allocated capacity.
- Problems 4 and 6 use an unbounded scanset. Limit it to `%199[^\n]` for a 200-byte buffer (and check the input result), or use `fgets()`.
- Problem 8's original reverse loop decrements the pointer before the beginning of the array. That is undefined behavior. A safe traversal starts one past the last element and decrements before reading, as shown below. The original file has not been changed.

```c
for (int *p = arr + n; p != arr; ) {
    --p;
    printf("%d ", *p);
}
```

This assumes `n` is a valid nonnegative array length.

## Common Mistakes

- Dereferencing an uninitialized, null or invalid pointer.
- Confusing the address (`p`) with the value (`*p`).
- Moving a pointer beyond valid array bounds. A one-past-end pointer may be formed but must not be dereferenced.
- Forgetting the null terminator when traversing strings.

## Compile and Run

Compile one source file at a time from this folder:

```bash
gcc -std=c11 -Wall -Wextra pointer_basics.c -o program
./program
```

On Windows, run `program.exe` (or `./program.exe` in PowerShell). You can also open a C file in Code::Blocks and use Build and Run.

---
<p align="center"><a href="../README.md">Repository Home</a> · <a href="../Functions/">Functions</a> · <a href="../Arrays/">Arrays</a></p>
