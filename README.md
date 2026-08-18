# Sum of N Numbers

## Project Description

This is a simple C project that calculates the sum of the first N natural numbers.

The program takes the value of N as input from the user and uses a `for` loop to add all numbers from 1 to N.

## Objective

* To understand basic C programming.
* To take input from the user.
* To use variables and arithmetic operators.
* To understand `for` loops.
* To calculate the sum of N numbers.

## Logic

The program follows these steps:

1. Read the value of N.
2. Initialize `sum = 0`.
3. Use a `for` loop from 1 to N.
4. Add each number to `sum`.
5. Display the final sum.

## Formula

```text
Sum = 1 + 2 + 3 + ... + N
```

## Requirements

* C Compiler
* GCC / Code::Blocks / VS Code

## Input

The program takes an integer N from the user.

Example:

```text
Enter the value of N: 5
```

## Run / Execution

Compile the program using:

```bash
gcc sum_of_n_numbers.c -o sum
```

Run the program using:

```bash
./sum
```

On Windows:

```bash
sum.exe
```

## Output

```text
Enter the value of N: 5
Sum of first 5 numbers = 15
```

## Test Cases

| Test Case | Input | Expected Output |
| --------- | ----: | --------------: |
| 1         |     5 |              15 |
| 2         |    10 |              55 |
| 3         |     1 |               1 |
| 4         |    20 |             210 |
| 5         |     0 |               0 |

## Conclusion

This project demonstrates how to calculate the sum of N numbers using user input, variables, arithmetic operations, and a `for` loop in C.
