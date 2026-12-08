# Lab 6: Function, Process Creation, Execution and Synchronization

## Process Creation with fork() and Synchronization with wait()

### Introduction

This lab focuses on the core lifecycle stages of a process: creation, substitution, execution control, and termination. It covers multi-processing, parallel execution, process isolation, and basic synchronization between a parent process and its children.

### Tasks

#### 1. Multi-Processing and Parallel Execution
The program uses `fork()` to create three child processes from a single parent. Each child calls `calculate_sum()` to perform a simple addition (10 + 5, 50 + 25, and 100 + 200), prints the result, and exits with `return 0;`.

#### 2. Synchronization with wait()
The parent process calls `wait(NULL)` three times, once for each child. This acts as an execution barrier, so the final message is printed only after all three children have finished.

#### 3. Output Reordering Observation
The program is compiled and executed multiple times to observe that the output order of Child 1, Child 2, and Child 3 is decided by the operating system CPU scheduler and is not always in numerical order.

### Technologies Used

- C Programming Language
- GCC Compiler
- Linux Terminal
- POSIX System Calls (`fork`, `wait`)
- Standard C Library

### How to Compile and Run

Open the terminal in the Lab 6 folder and use the following commands.

#### Process Approach (Parallel Summation)

```bash
gcc process_approach.c -o process_approach
./process_approach
```

#### Run Many Times to Observe Output Order

```bash
for i in $(seq 1 300); do ./process_approach | grep "Child" | sed 's/.*Child Process \([0-9]\).*/\1/' | tr -d '\n'; echo; done | sort | uniq -c
```

### Example Output

```
[Parent Process] Forking children to perform parallel calculations...

[Child Process 1] Math: 10 + 5 = 15
[Child Process 2] Math: 50 + 25 = 75
[Child Process 3] Math: 100 + 200 = 300

[Parent Process] All children finished their work. Exiting.
```

The order of the three child lines can change from run to run.

### Files

- `README.md` - Lab 6 documentation
- `process_approach.c` - Creates three child processes with `fork()` and waits for them with `wait()`

### Conclusion

This lab provides a practical understanding of how processes are created, isolated, and synchronized. By running the program multiple times, it becomes easier to see that parallel processes are scheduled asynchronously by the operating system, and that a parent uses `wait()` to coordinate with its children.
