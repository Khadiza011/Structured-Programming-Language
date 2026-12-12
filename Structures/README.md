<p align="center">
  <img src="../assets/structures-banner.svg" alt="Structures in C" width="100%">
</p>

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/SPL-Home-305b7c?style=flat-square&labelColor=0d2035" alt="Home"></a>
  <a href="#practice-problems"><img src="https://img.shields.io/badge/Practice-13_Problems-305b7c?style=flat-square&labelColor=0d2035" alt="Practice"></a>
  <a href="#additional-programs"><img src="https://img.shields.io/badge/C-14_Programs-305b7c?style=flat-square&labelColor=0d2035" alt="Programs"></a>
</p>

## Introduction

A structure is a user-defined data type that groups related values, possibly of different types, under one name. Unlike an array, its members do not need to share the same data type. Structures are useful for student records, product details and player statistics.

## Topics

- Structure declaration and initialization
- Accessing and updating members
- Arrays of structures
- Nested structures
- Passing structures to functions
- Pointers to structures

## Declaration and Initialization

```c
struct student
{
    char name[50];
    char id[20];
    float cgpa;
};

struct student s = {"Alex", "101", 3.5f};
```

The structure defines a type; `s` is a variable of that type. C does not support default member initializers inside a structure definition. Initialize each object when declaring it, or use `{0}` to initialize all members to zero values.

## Accessing Members

Use the dot operator (`.`) to access members.

```c
printf("%s\n", s.name);
printf("%s\n", s.id);
printf("%.1f\n", s.cgpa);
s.cgpa = 3.8f;
```

Character array members cannot be assigned with `=` after declaration. Use a suitably bounded copy or `strcpy()` only when the destination is large enough (include `<string.h>`).

## Taking Input

```c
scanf(" %49[^\n]", s.name);
scanf("%19s", s.id);
scanf("%f", &s.cgpa);
```

The field widths reserve space for the null terminator. Check input success in real programs; names longer than the buffer require additional handling.

## Array of Structures

```c
struct student students[3];
```

Each element is a separate student record. For example, `students[0].cgpa` accesses the first student's CGPA. Use loops to process multiple records.

## Passing Structures to Functions

```c
void display(struct student s)
{
    printf("%s %.1f\n", s.name, s.cgpa);
}
```

Calling `display(s)` passes a copy. To modify the original record, pass its address.

```c
void update(struct student *p)
{
    p->cgpa = 3.8f;
}
```

Call `update(&s)`. The arrow operator (`->`) accesses a member through a pointer.

## Nested Structures

A structure may contain another structure as a member.

```c
struct date { int day, month, year; };
struct record
{
    struct student info;
    struct date admission;
};
```

## Practice Problem Sheet

<p align="center">
  <a href="./Structure.pdf">
    <img src="https://img.shields.io/badge/Problem_Sheet-View_PDF-305b7c?style=for-the-badge&labelColor=0d2035" alt="View Structure Practice Problem Sheet">
  </a>
</p>

The original eight-page worksheet contains 13 numbered questions with difficulty levels and sample inputs and outputs where provided. Attempt each task before opening its source code.

## Practice Problems

| No. | Problem | Level | Source code |
|:---:|:---|:---:|:---|
| 01 | Declare the student structure | ★ | [C code](./01_declare_student_structure.c) |
| 02 | Initialize a student with default values | ★ | [C code](./02_student_default_values.c) |
| 03 | Declare a student variable | ★ | [Related example (Q01)](./01_declare_student_structure.c) |
| 04 | Display student information | ★ | [C code](./04_display_student_info.c) |
| 05 | Assign member values | ★ | [C code](./05_assign_student_values.c) |
| 06 | Read student information | ★ | [C code](./06_input_student_info.c) |
| 07 | Read and display two students | ★ | [C code](./07_two_students_info.c) |
| 08 | Find the student with higher CGPA | ★ | [C code](./08_higher_cgpa_student.c) |
| 09 | Compare CGPA using a function | ★★ | [C code](./09_higher_cgpa_function.c) |
| 10 | Calculate areas of three triangles | ★ | [C code](./10_triangle_area.c) |
| 11 | Find maximum triangle area using a function | ★★ | [C code](./11_maximum_triangle_area.c) |
| 12 | Calculate player points for three matches | ★★ | [C code](./12_player_match_points.c) |
| 13 | Find man of the match and man of the series | ★★★ | [C code](./13_mom_and_man_of_series.c) |

## Additional Programs

| Source code | Topic |
|---|---|
| [`14_array_of_structure.c`](./14_array_of_structure.c) | Store multiple student records |
| [`15_structure_with_function.c`](./15_structure_with_function.c) | Pass a structure to a function |

## Worksheet Notes

- **Q03:** There is no separate file numbered 03 in the repository snapshot. Q01 already declares `struct student s`, so it serves as a related example.
- **Q02:** Initialize a structure variable rather than placing default values inside the structure definition.
- **Q08–09:** The worksheet does not specify what to do if CGPAs are equal. The existing examples select the second student in a tie.
- **Q10–11:** Triangle area is `base * height / 2.0`. The existing examples print whole-number areas; use suitable precision for fractional results.
- **Q12–13:** Each wicket earns 12 points. Run points are 5 for runs up to 25, 10 for 26–50, 15 for 51–75, and 20 above 75. Compare per-match points for MOM and total points for the series. The Q13 example reports ties.
- **Q14 (additional):** The existing array has room for five records; keep `n` between 0 and 5. Several older examples use unbounded string input; prefer the bounded input shown above.

## How to Run

Compile each standalone file separately from the Structures directory:

```bash
gcc 04_display_student_info.c -o program
./program
```

On Windows, run `program.exe` after compiling to that filename. In Code::Blocks, open a standalone source file and select **Build and Run**.

## Key Takeaways

Structures keep related data together, make records easier to manage and work naturally with arrays, functions and pointers. Practise declaring a structure, accessing individual members and processing multiple records before attempting the advanced worksheet problems.

---

<p align="center"><a href="../README.md">Back to Repository Home</a></p>
