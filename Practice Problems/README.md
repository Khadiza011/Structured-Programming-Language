<p align="center">
  <img src="../assets/practice-problems-banner.svg" alt="Practice Problems in C" width="100%">
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/SPL-Home-355985?style=flat-square&amp;labelColor=101e35" alt="Repository Home"></a>
  <a href="#problem-index"><img src="https://img.shields.io/badge/Practice-17_Programs-355985?style=flat-square&amp;labelColor=101e35" alt="17 Programs"></a>
  <a href="#explore-by-topic"><img src="https://img.shields.io/badge/Topics-4-355985?style=flat-square&amp;labelColor=101e35" alt="4 Topics"></a>
</p>

## Overview

This folder contains additional C programming problems solved outside the laboratory. The exercises bring together concepts from the SPL course and help develop independent problem-solving skills through practice.

## Sources

- Class practice
- Online judges
- Personal practice
- Previous questions

## Explore by Topic

| Topic | Focus | Programs |
| :--- | :--- | ---: |
| [Array](./Array/) | Data processing and practical calculations | 4 |
| [Function](./Function/) | Reusable functions and problem decomposition | 2 |
| [Loop](./Loop/) | Number logic, repetition and mathematical series | 9 |
| [Structure](./Structure/) | Record management and real-world calculations | 2 |

## Problem Index

Open **Problem** for the explanation and **C code** for the implementation. The categories follow the existing repository layout.

### Array

| Problem | What to practise | Solution |
| :--- | :--- | :--- |
| [Convert 12 Hour To 24 Hour](./Array/Convert%2012%20Hour%20To%2024%20Hour/README.md) | Convert AM/PM time to 24-hour format | [C code](./Array/Convert%2012%20Hour%20To%2024%20Hour/Convert12HourTo24Hour.c) |
| [Restaurant Billing System](./Array/Restaurant%20Billing%20System/README.md) | Store orders in arrays and calculate a bill | [C code](./Array/Restaurant%20Billing%20System/restaurant_billing.c) |
| [Smart Agriculture Monitoring](./Array/Smart%20Agriculture%20Monitoring/README.md) | Analyze farm temperature data using 2D arrays | [C code](./Array/Smart%20Agriculture%20Monitoring/Smart_Agriculture_Monitoring.c) |
| [Student Result](./Array/Student%20Result/README.md) | Calculate total, average and pass/fail status | [C code](./Array/Student%20Result/StudentResult.c) |

### Function

| Problem | What to practise | Solution |
| :--- | :--- | :--- |
| [Mersenne Prime Checker](./Function/Mersenne%20Prime%20Checker/README.md) | Check primality and the Mersenne form | [C code](./Function/Mersenne%20Prime%20Checker/MersennePrime.c) |
| [Unique Character & Lucky Number Checker](./Function/Unique%20Character%20%26%20Lucky%20Number%20Checker/README.md) | Check name uniqueness and age; transform characters | [C code](./Function/Unique%20Character%20%26%20Lucky%20Number%20Checker/Checker.c) |

### Loop

| Problem | What to practise | Solution |
| :--- | :--- | :--- |
| [Alternating Series](./Loop/Alternationg%20Series/README.md) | Sum an alternating even-power factorial series | [C code](./Loop/Alternationg%20Series/alternating_series_sum.c) |
| [Armstrong Number](./Loop/Armstrong%20Number/README.md) | Check the sum of powered digits | [C code](./Loop/Armstrong%20Number/ArmstrongNumber.c) |
| [Check Special Number](./Loop/Check%20Special%20Number/README.md) | Check the sum of digit factorials | [C code](./Loop/Check%20Special%20Number/special_number_check.c) |
| [Even Power Series](./Loop/Even%20Power%20Series/README.md) | Sum even powers divided by factorials | [C code](./Loop/Even%20Power%20Series/even_power_series_sum.c) |
| [Perfect Number](./Loop/Perfect%20Number/README.md) | Compare a number with the sum of its proper divisors | [C code](./Loop/Perfect%20Number/PerfectNumber.c) |
| [Power Factorial](./Loop/Power%20Factorial/README.md) | Sum the first n power-factorial terms | [C code](./Loop/Power%20Factorial/power_factorial_series_sum.c) |
| [Restaurant Billing System](./Loop/Restaurant%20Billing%20System/README.md) | Process restaurant orders using loops | [C code](./Loop/Restaurant%20Billing%20System/restaurant_billing.c) |
| [Sum of Two Primes](./Loop/Sum%20of%20Two%20Primes/README.md) | Search for a pair of primes with the given sum | [C code](./Loop/Sum%20of%20Two%20Primes/SumOfTwoPrimes.c) |
| [Ugly Number](./Loop/Ugly%20Number/README.md) | Check whether prime factors are limited to 2, 3 and 5 | [C code](./Loop/Ugly%20Number/UglyNumber.c) |

### Structure

| Problem | What to practise | Solution |
| :--- | :--- | :--- |
| [Harry Potter Character Management System](./Structure/Harry%20Potter%20Character%20Management%20System/README.md) | Store, search and summarize character records | [C code](./Structure/Harry%20Potter%20Character%20Management%20System/01_harry_potter_character_management.c) |
| [Pokemon Card Price Calculator](./Structure/Pokemon%20Card%20Price%20Calculator/README.md) | Calculate card prices from structure members | [C code](./Structure/Pokemon%20Card%20Price%20Calculator/CardCalculator.c) |

## How to Practise

1. Read the problem statement and identify the inputs and expected outputs.
2. Write a simple algorithm or dry-run the logic on paper.
3. Implement your own solution before opening the provided code.
4. Test the sample cases and edge cases.
5. Compare your approach and improve it.

## Compile and Run

Open the relevant problem folder in a terminal. For a typical standalone C program:

```bash
gcc -std=c99 filename.c -o program
./program
```

Replace `filename.c` with the actual source filename. On Windows, run `program.exe` (or `.\program.exe` in PowerShell). Some mathematical programs may require `-lm` with GCC; refer to the individual problem README.

## Notes

- The two Restaurant Billing System exercises are listed separately because they use different approaches.
- The time conversion exercise is retained under Array to match the existing folder organization.
- Source files are learning examples; check input limits and test edge cases before relying on them.

---

<p align="center"><a href="../">Back to Repository Home</a></p>
