<p align="center">
  <img src="../assets/functions-banner.svg" alt="Functions in C — parameters, calls and return values" width="100%">
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/SPL-Home-28547d?style=flat-square&amp;labelColor=0b1c30" alt="Repository Home"></a>
  <a href="#foundation-examples"><img src="https://img.shields.io/badge/Examples-18-28547d?style=flat-square&amp;labelColor=0b1c30" alt="18 examples"></a>
  <a href="#practice-problems"><img src="https://img.shields.io/badge/Practice-27_Problems-28547d?style=flat-square&amp;labelColor=0b1c30" alt="27 problems"></a>
</p>

## Introduction

A function is a named block of code that performs a specific task. Functions help break a large program into smaller, reusable parts. This folder contains 18 foundation examples and solutions for 27 numbered function-related problems.

## Topics

- Function declaration, definition and call
- Parameters, arguments and return values
- Four common types of functions
- Arrays, strings and pointers with functions
- Multiple functions and problem solving

## Function Structure

```c
return_type function_name(parameters)
{
    // statements
}
```

A declaration tells the compiler the function's name, return type and parameter types. A definition contains its implementation. A call executes the function.

```c
#include <stdio.h>

int add(int a, int b);  // Declaration

int main(void)
{
    int result = add(10, 20);  // Function call
    printf("%d\n", result);
    return 0;
}

int add(int a, int b)  // Definition
{
    return a + b;
}
```

**Output:** `30`

Here, `a` and `b` are parameters, `10` and `20` are arguments, and `30` is the returned value.

## Four Types of Functions

| Type | Example declaration |
|---|---|
| No arguments, no return value | `void greet(void);` |
| No arguments, with return value | `int readNumber(void);` |
| With arguments, no return value | `void printNumber(int n);` |
| With arguments and return value | `int add(int a, int b);` |

## Passing Values, Arrays and Addresses

C passes arguments by value. A function receives a copy of each argument. To modify a caller's variable, pass its address and use a pointer.

```c
void increment(int *p)
{
    (*p)++;
}
```

For example, `increment(&x)` increases `x` by one. An array parameter is adjusted to a pointer, so pass the array length separately when needed.

```c
int sumArray(int a[], int n)
{
    int sum = 0;
    for (int i = 0; i < n; i++)
        sum += a[i];
    return sum;
}
```

A function cannot return an array directly in C. It can return a pointer to valid storage, such as a static array. Never return a pointer to an ordinary local array.

## Foundation Examples

Start with these programs before attempting the numbered worksheet problems.

| No. | Source code | Topic |
|---:|---|---|
| 01 | [add_two_numbers.c](./add_two_numbers.c) | Function with arguments and return value |
| 02 | [no_argument_no_return.c](./no_argument_no_return.c) | No arguments, no return value |
| 03 | [no_argument_with_return.c](./no_argument_with_return.c) | No arguments, with return value |
| 04 | [with_argument_no_return.c](./with_argument_no_return.c) | With argument, no return value |
| 05 | [print_array_using_function.c](./print_array_using_function.c) | Passing and printing an array |
| 06 | [sum_of_array_using_function.c](./sum_of_array_using_function.c) | Sum of array elements |
| 07 | [find_minimum_using_function.c](./find_minimum_using_function.c) | Finding the minimum element |
| 08 | [find_even_numbers_using_function.c](./find_even_numbers_using_function.c) | Finding even numbers |
| 09 | [return_array_from_function.c](./return_array_from_function.c) | Returning a pointer to a static array |
| 10 | [swap_using_pointers.c](./swap_using_pointers.c) | Swapping two numbers using pointers |
| 11 | [pass_addresses_to_function.c](./pass_addresses_to_function.c) | Passing addresses to a function |
| 12 | [increment_using_pointer.c](./increment_using_pointer.c) | Incrementing a value using a pointer |
| 13 | [area_of_triangle_using_function.c](./area_of_triangle_using_function.c) | Arguments and return value |
| 14 | [check_prime_using_function.c](./check_prime_using_function.c) | Void function with loop |
| 15 | [generate_prime_numbers_using_function.c](./generate_prime_numbers_using_function.c) | Function with return value and loop |
| 16 | [multiplication_table_using_function.c](./multiplication_table_using_function.c) | Void function with loop |
| 17 | [square_of_sum_using_functions.c](./square_of_sum_using_functions.c) | Multiple functions |
| 18 | [sum_of_factorials_using_functions.c](./sum_of_factorials_using_functions.c) | Calculate the sum of three factorials using functions |

## Practice Problems

## Practice Problem Sheet

<p align="center">
  <a href="./Function.pdf">
    <img src="https://img.shields.io/badge/Problem_Sheet-View_PDF-28547d?style=for-the-badge&labelColor=0b1c30" alt="View Function Practice Problem Sheet">
  </a>
</p>

The practice sheet contains 27 function-related problems with sample inputs, expected outputs, and difficulty levels.

Try solving each problem independently before checking the provided C solutions.
| No. | Problem | Source code |
|---:|---|---|
| 01 | Print a message using a function | [C code](./01_custom_message.c) |
| 02 | Pass and print a character | [C code](./02_print_input_character.c) |
| 03 | Even or odd | [C code](./03_even_or_odd.c) |
| 04 | Positive, negative or zero | [C code](./04_positive_negative_zero.c) |
| 05 | Compare two numbers | [C code](./05_compare_two_numbers.c) |
| 06 | Sum numbers from one input line | [C code](./06_sum_numbers_from_console.c) |
| 07 | Sum array elements | [C code](./07_sum_array.c) |
| 08 | Reverse array output | [C code](./08_reverse_array.c) |
| 09 | Factorial | [C code](./09_factorial.c) |
| 10 | x to the power y | [C code](./10_power_xy.c) |
| 11 | String length | [C code](./11_string_length.c) |
| 12 | Swap using pass by value | [C code](./12_swap_pass_by_value.c) |
| 13 | Swap using pointers | [C code](./13_swap_pass_by_reference.c) |
| 14 | Print even array elements | [C code](./14_print_even_array_elements.c) |
| 15 | Minimum array value | [C code](./15_minimum_array_value.c) |
| 16 | Multiply array by 2 | [C code](./16_multiply_array_by_two.c) |
| 17 | Ascending sort | [C code](./17_sort_array_ascending.c) |
| 18 | Prime test | [C code](./18_is_prime.c) |
| 19 | Prime numbers less than N | [C code](./19_generate_primes_less_than_n.c) |
| 20 | N-th prime | [C code](./20_nth_prime.c) |
| 21 | Population standard deviation | [C code](./21_standard_deviation.c) |
| 22 | Find substring | [C code](./22_find_substring.c) |
| 23 | Find substring without `strlen()` | [C code](./23_find_substring_custom_length.c) |
| 24 | GCD and LCM repeatedly | [C code](./24_gcd_lcm_continuous.c) |
| 25 | 3x5 matrix scalar multiplication | [C code](./25_matrix_3x5_scalar_multiply.c) |
| 26 | MxN matrix scalar multiplication | [C code](./26_matrix_mxn_scalar_multiply.c) |
| 27 | Convert decimal to base 2–16 | [C code](./27_convert_number_base.c) |

## Important notes about the provided sheet

A few examples in the source sheet are internally inconsistent:

1. **Problem 19:** for input `40`, the sheet prints `Prime less than 17:` even though the listed primes are all primes less than 40. The solution prints `Prime less than 40:` because that matches the problem statement.
2. **Problems 22 and 23:** the statement says to return `-1` when the substring is not found, but the sample output shows `0`. These solutions use `0` so they match the sample output.
3. **Problems 25 and 26:** the second sample uses scalar `-1`, but the displayed matrix values are the original values multiplied by `-2`. The programs correctly multiply by the entered scalar, so input `-1` produces the mathematically correct negative of the matrix.
4. **Problems 6, 14, 15, 16, 17 and 21:** the sheet does not provide an array size. To keep the sample input format unchanged, the solutions read all values from a single input line.

## How to Compile and Run

Open a source file in Code::Blocks and select **Build and Run**, or use GCC from this folder:

```bash
gcc 01_custom_message.c -o program
./program
```

For Problem 21, link the math library because the program uses `sqrt()`:

```bash
gcc 21_standard_deviation.c -o program -lm
./program
```

## Practice Tips

- Identify the task, inputs and expected return value before writing a function.
- Test the function with simple inputs first, then test edge cases.
- Use `void` when no value needs to be returned.
- Keep each function focused on one task and use meaningful names.
- Check array bounds and pointer validity.

---

<p align="center"><a href="../">Back to Repository Home</a></p>
