# Question 1 – Hostel Mess Billing

## 1. Problem Statement

A hostel mess maintains records of meals consumed by students. Each record contains student ID, name, meal type (B, L or D), quantity and rate. The program reads these records from a file, calculates each student's total bill and identifies the student with the highest bill.

## 2. Task Explanation

### Task 1 – Structure and File Handling

Define a `MealRecord` structure containing student ID, name, meal type, quantity and rate. Read all valid records from `mess.txt` into an array of structures and report malformed lines with their line numbers.

### Task 2 – Display and Billing Calculation

Display all raw meal records in an aligned format. Calculate the total bill for every student using quantity multiplied by rate and identify the student with the highest bill.

### Task 3 – Parallel Arrays

Store the same data using separate arrays (`ids[]`, `qty[]`, `rate[]`) and perform the same billing calculations to compare the two data organisation methods.

## 3. Technologies Used

- **Language:** C
- **Standard:** C99
- **Compiler:** GCC
- **Operating System:** Windows 11
- **Compile Flags:** `-std=c99 -Wall -Wextra -O2`


## 4. Time and Space Complexity

| Operation | Time Complexity |
|---|---|
| Reading records | O(n) |
| Printing records | O(n) |
| Calculating bills using nested loops | O(n²) |
| Finding highest bill | O(n) |

**Space Complexity:** O(n).

## 5. Screenshots

The `screenshots/` folder contains:

- Successful program compilation.
- Raw meal record output.
- Student-wise billing output.
- Highest-bill student output.

## 6. Conclusion

This program demonstrates how structures and parallel arrays can be used to organise and process hostel mess billing records in C. Both methods calculate student-wise bills and identify the highest-bill student, demonstrating different approaches to data organisation and processing.
