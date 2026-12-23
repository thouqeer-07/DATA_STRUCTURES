# Question 1 – Hostel Mess Billing

## Objective
To implement hostel mess billing using an array of structures and parallel arrays.

## Technologies
- Language: C
- Standard: C99
- Compiler: GCC
- Operating System: Windows 11
- Compile Flags: `-std=c99 -Wall -Wextra -O2`

## Files
- `src/mess_billing.c` – Main C program.
- `input/mess.txt` – 10 sample records.
- `input/mess_1000.txt` – 1,000 records.
- `input/mess_10000.txt` – 10,000 records.
- `screenshots/` – Execution screenshots.

## Compilation

```bash
gcc -std=c99 -Wall -Wextra -O2 src/mess_billing.c -o mess_billing
```

## Execution

```bash
./mess_billing
```

On Windows:

```bash
mess_billing.exe
```

## Expected Results
1. Display all valid raw meal records.
2. Calculate each student's total bill.
3. Identify the student with the highest bill.
4. Report malformed input lines with their line numbers.

## Testing
Test the program with 10, 1,000 and 10,000 records.

Record execution timings from actual runs and include the results in the assignment report.
