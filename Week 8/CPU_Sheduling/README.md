# CPU Scheduling Solutions (Q1–Q10)

## CPU Scheduling Algorithms: Gantt Charts, Turnaround Time, and Waiting Time

### Introduction

This folder contains worked solutions to ten CPU scheduling problems. Each solution gives the Gantt chart, the completion time (CT), turnaround time (TAT), and waiting time (WT) of every process, along with the average TAT and average WT. It covers First Come First Served, Shortest Job First, Shortest Remaining Time First, Priority scheduling, and Round Robin.

### Formulas Used

- CT = completion time
- TAT = CT − Arrival
- WT = TAT − Burst

### Tie-Breaking Rules

- Lower priority number wins, then earlier arrival, then lower Process ID.
- In Round Robin, a process that arrives at the same instant a quantum expires is enqueued before the preempted process.

### Problems Covered

| Question | Algorithm | Notes |
|----------|-----------|-------|
| Q1 | FCFS | All processes arrive at 0 |
| Q2 | Non-Preemptive SJF | Shortest ready process runs next |
| Q3 | Round Robin (q = 2) | Arrival and quantum-expiry collision at t = 2 |
| Q4 | Non-Preemptive Priority | CPU idles from 0–2 and 7–12 |
| Q5 | SRTF | Shorter newcomers preempt |
| Q6 | Preemptive Priority | Equal priority does not preempt |
| Q7 | Round Robin (q = 3) | Queue order at collision points |
| Q8 | Preemptive Priority (Starvation Test) | P1 starves until t = 19 |
| Q9 | SRTF | CPU idles from 0–1; tie at t = 16 |
| Q10 | Round Robin (q = 2) | Eight processes, no idle time |

### Results Summary

| Question | Algorithm | Avg TAT | Avg WT |
|----------|-----------|---------|--------|
| Q1 | FCFS | 9.33 | 5.33 |
| Q2 | Non-Preemptive SJF | 10.25 | 5.75 |
| Q3 | Round Robin (q = 2) | 10.5 | 7.0 |
| Q4 | Non-Preemptive Priority | 4.5 | 1.0 |
| Q5 | SRTF | 14.2 | 8.2 |
| Q6 | Preemptive Priority | 11.4 | 7.4 |
| Q7 | Round Robin (q = 3) | 10.2 | 6.2 |
| Q8 | Preemptive Priority (Starvation Test) | 9.33 | 5.17 |
| Q9 | SRTF | 12.0 | 6.86 (48/7) |
| Q10 | Round Robin (q = 2) | 13.0 | 9.0 |

### Example: Q1 (FCFS)

All arrive at 0, so order by ID: P1 → P2 → P3.

```
| P1 0-6 | P2 6-10 | P3 10-12 |
```

| Process | CT | TAT | WT |
|---------|----|-----|----|
| P1 | 6 | 6 | 0 |
| P2 | 10 | 10 | 6 |
| P3 | 12 | 12 | 10 |

Avg TAT = 9.33, Avg WT = 5.33

### Verification

Each answer passes a check: total WT = total TAT − total burst.

### Files

- `README.md` - CPU scheduling documentation
- `CPU_Scheduling_Solutions__Q1_Q10__.pdf` - Full solutions with Gantt charts and tables for Q1–Q10

### Conclusion

These problems show how the choice of scheduling algorithm changes waiting and turnaround times. Non-preemptive priority gave the lowest averages in Q4, where only one process was ready at a time, while Q8 shows that preemptive priority scheduling can starve a low-priority process.
