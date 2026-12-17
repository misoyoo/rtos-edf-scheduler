# EDF Preemptive RTOS Scheduler

This repository contains the complete single-file C scheduler for assignment 3. It is based on the supplied RISC-V DE10-Lite/CPUlator example and selects the runnable job with the earliest absolute deadline.

## Files

- `edf_sched_hw.c` — full EDF implementation with task set A enabled in `main()`.
- `edf_sched_hw_set_B.c` — the same implementation with task set B enabled in `main()`.
- `implementation.md` — design choices and implementation notes.
- `video_script.md` — Korean narration and recording checklist.

## EDF rule

For a job released at tick `r` from a task with period `T`, the absolute deadline is `r + T`. Among READY and RUNNING tasks, the scheduler selects the job with the smallest absolute deadline. Equal deadlines are resolved by smaller task ID for deterministic behavior.

The task control block stores the current job's absolute deadline. It starts at the task period because every task is first released at tick 0. On each later release, the scheduler stores `tick_count + period`.

## Task sets

Task notation is period/execution time in ticks.

| Set | T1 | T2 | T3 | T4 | Total utilization |
|---|---:|---:|---:|---:|---:|
| A | 78/24 | 102/16 | 118/20 | 138/19 | 0.771728 |
| B | 101/90 | 103/3 | 107/3 | 109/3 | 0.975776 |

Set A is the assignment 2 set that misses under RM. Set B has utilization above 0.95 and pairwise non-multiple periods. Each set has four tasks, integer tick periods/execution times, and execution time less than period. The assignment asks to observe each set for at least three times its longest period: 414 ticks for A and 327 ticks for B.

## CPUlator

Open CPUlator at `https://cpulator.01xz.net/?sys=rv32-de10-lite`, select C, turn off the five Debugging Checks listed in the assignment, paste one complete C file, compile/load with F5, then continue with F3. Keep the VGA graph and JTAG UART visible together. The two source files differ only in the task set in `main()`.
