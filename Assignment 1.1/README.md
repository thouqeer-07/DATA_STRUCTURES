# Question 1 – Data, Data Objects and Data Structures: Hostel Mess Billing

## 1. Problem Statement

A hostel mess maintains records of every meal consumed by students. Each record contains the following information:

- Student ID
- Student Name
- Meal Type (B – Breakfast, L – Lunch, D – Dinner)
- Quantity
- Rate per Meal

The objective is to read the meal records from a file named `mess.txt`, organise the data using different data structures, calculate the total bill for every student and identify the student with the highest bill.

The program also reports malformed input records with their corresponding line numbers.

## 2. Objectives

1. Understand data, data objects and data structures.
2. Define and implement a structure in C.
3. Read and store records using an array of structures.
4. Display raw meal records in an aligned format.
5. Calculate individual student bills.
6. Identify the student with the highest bill.
7. Implement the same billing calculation using parallel arrays.
8. Compare the organisation of data using structures and parallel arrays.

## 3. Tasks and Implementation

### Task 1 – Structure Definition and File Handling

A structure named `MealRecord` is defined to combine different attributes of a meal record into a single data object.

Structure definition:

```c
struct MealRecord {
    int id;
    char name[30];
    char meal;
    int qty;
    float rate;
};
```

An array of structures is created to store up to 10,000 records.

```c
struct MealRecord records[10000];
```

The program reads records from `mess.txt` using file handling functions such as `fopen()` and `fgets()`.

The `sscanf()` function extracts individual fields from each line.

Input validation is performed to identify malformed records, invalid meal types, invalid quantities and negative rates. Invalid records are skipped, and their line numbers are reported.

**Outcome:** Valid meal records are stored in an array of structures.

### Task 2 – Display Records and Calculate Student Bills

The program uses separate functions to display the raw records and calculate the billing information.

**A. Display raw records**

The `printRecords()` function displays all valid meal records in aligned columns.

**B. Calculate student bills**

The cost of each meal is calculated using:

`Meal Cost = Quantity × Rate`

The total bill of a student is calculated by adding the costs of all meal records belonging to that student ID.

`Total Bill = Sum of all meal costs for each student`

**C. Identify the highest-bill student**

The program compares the calculated bills of all students and identifies the student with the maximum bill.

**Outcome:** The program displays all raw records, individual student bills and the highest-bill student.

### Task 3 – Parallel Arrays Implementation

In this task, the same meal data is stored using separate arrays instead of an array of structures.

The following arrays are used:

```c
int ids[10000];
int qty[10000];
float rate[10000];
```

Each array stores a specific attribute of the meal records.

All arrays use the same index to represent the corresponding record.

For example, `ids[0]`, `qty[0]` and `rate[0]` belong to the same meal record.

The billing calculation is implemented using the same formula as Task 2.

The program groups records by student ID, calculates individual bills and identifies the highest-bill student.

**Outcome:** The same billing information is generated using parallel arrays.

## 4. Input Files

The program uses the following input datasets:

| File Name | Number of Records | Purpose |
|---|---:|---|
| `mess.txt` | 10 | Basic functionality testing |
| `mess_1000.txt` | 1,000 | Medium-sized dataset testing |
| `mess_10000.txt` | 10,000 | Large-sized dataset testing |

### Sample Input

```text
101 Ahmed B 2 50
102 Rahul L 1 80
103 Kumar D 2 100
101 Ahmed L 1 80
102 Rahul B 2 50
104 Arjun D 1 100
103 Kumar B 3 50
101 Ahmed D 1 100
104 Arjun L 2 80
102 Rahul D 1 100
```

## 5. Compilation and Execution

### Requirements

- Programming Language: C
- Standard: C99 or later
- Compiler: GCC
- Operating System: Windows 11
- Compilation Flags: `-std=c99 -Wall -Wextra -O2`

### Compile the Program

```bash
gcc -std=c99 -Wall -Wextra -O2 mess_billing.c -o mess_billing
```

### Execute the Program

On Windows:

```bash
mess_billing.exe
```

On Linux:

```bash
./mess_billing
```

Ensure that the input file `mess.txt` is available in the program's working directory.

## 6. Sample Output

```text
Total Valid Records: 10

========== RAW MEAL RECORDS ==========

ID         NAME       MEAL     QTY     RATE
101        Ahmed      B        2       50.00
102        Rahul      L        1       80.00
103        Kumar      D        2       100.00
101        Ahmed      L        1       80.00
102        Rahul      B        2       50.00
104        Arjun      D        1       100.00
103        Kumar      B        3       50.00
101        Ahmed      D        1       100.00
104        Arjun      L        2       80.00
102        Rahul      D        1       100.00

========== STUDENT BILLS ==========

Student ID: 101 | Total Bill: Rs. 280.00
Student ID: 102 | Total Bill: Rs. 280.00
Student ID: 103 | Total Bill: Rs. 350.00
Student ID: 104 | Total Bill: Rs. 260.00

Highest Bill Student:
Student ID: 103
Total Bill: Rs. 350.00
```

## 7. Data Structure Comparison

| Feature | Array of Structures | Parallel Arrays |
|---|---|---|
| Data organisation | Groups related fields | Stores fields separately |
| Access | Through structure members | Through individual arrays |
| Readability | Easier to manage complete records | Requires multiple arrays |
| Memory organisation | Array of complete structures | Separate arrays |
| Billing calculation | Same result | Same result |
| Space complexity | O(n) | O(n) |

The current billing implementation uses a linear search to identify existing student IDs, resulting in O(n²) time complexity in the worst case for n meal records.

Both implementations require O(n) space.

## 8. Screenshots and Execution Evidence

The `screenshots/` directory contains screenshots of the program execution.

- `raw_records.png` – Display of raw meal records.
- `student_bills.png` – Student-wise billing information.
- `highest_bill.png` – Highest-bill student result.
- `compilation.png` – Successful compilation using GCC.

## 9. Conclusion

The Hostel Mess Billing program demonstrates how raw data can be organised and processed using different data structures in C.

An array of structures groups all related meal information into a single record, whereas parallel arrays store individual attributes separately.

Both approaches successfully calculate student-wise bills and identify the student with the highest bill. The implementation also demonstrates file handling, input validation, arrays, structures, functions and basic time and space complexity analysis.
