# Lab 5: Classification of C Functions by Arguments and Return Values

## C Functions, Argument Passing, and Return Values

### Introduction

This lab focuses on classifying C functions by two properties: whether they accept input arguments and whether they return a value to the caller. It covers function signatures, control flow, argument passing, and return value mechanisms.

### Tasks

#### 1. Type 1: Without Arguments and Without Return Value
The first program defines a `void` function with no parameters that prints a message. It performs an action without receiving or producing any data.

#### 2. Type 2: Without Arguments But With Return Value
The second program defines a function with no parameters that returns a fixed `int` value, which the caller stores and prints.

#### 3. Type 3: With Arguments and No Return Value
The third program defines a `void` function that accepts two integers and prints their sum as a side effect.

#### 4. Type 4: With Arguments and With Return Value
The fourth program defines a function that accepts two integers, adds them, and returns the result to the caller. This is the most common type.

### Technologies Used

- C Programming Language
- GCC Compiler
- Linux Terminal
- Standard C Library

### How to Compile and Run

Open the terminal in the Lab 5 folder and use the following commands.

#### Type 1: No Arguments, No Return

```bash
gcc no_args_no_return.c -o no_args_no_return
./no_args_no_return
```

#### Type 2: No Arguments, With Return

```bash
gcc no_args_with_return.c -o no_args_with_return
./no_args_with_return
```

#### Type 3: With Arguments, No Return

```bash
gcc args_no_return.c -o args_no_return
./args_no_return
```

#### Type 4: With Arguments, With Return

```bash
gcc args_with_return.c -o args_with_return
./args_with_return
```

### Expected Output

| Program | Output |
|---------|--------|
| `no_args_no_return` | `No arguments and No return!` |
| `no_args_with_return` | `Got: 42` |
| `args_no_return` | `Sum is: 8` |
| `args_with_return` | `Result: 8` |

### Files

- `README.md` - Lab 5 documentation
- `no_args_no_return.c` - Type 1 function with no arguments and no return value
- `no_args_with_return.c` - Type 2 function with no arguments and a return value
- `args_no_return.c` - Type 3 function with arguments and no return value
- `args_with_return.c` - Type 4 function with arguments and a return value

### Conclusion

This lab provides a practical understanding of how C functions are structured. By isolating argument passing and return mechanisms, it becomes easier to design functions for specific tasks, avoid common errors like unused return values or missing parameters, and build reusable code modules.
