# EDF scheduler implementation notes

## Goal

The supplied scheduler uses Rate Monotonic (RM): a shorter period always has higher priority. This implementation replaces that fixed ordering with Earliest Deadline First (EDF). At each scheduling decision, it chooses the READY or RUNNING job whose absolute deadline is nearest.

## Deadline data and tie rule

The task control block contains an unsigned `deadline` field for the current job. The deadline is an absolute tick value, not a duration.

- Every task is initially released at tick 0, so `create_task()` initializes its first deadline to `period_ticks`.
- When a WAITING task is released again, `release_tasks()` sets its deadline to `tick_count + period` and restores `remain` to `exec_ticks`.
- If a job has just finished at the same tick as its next release, `release_tasks()` records `pending` and stores the next absolute deadline. `wait_next_period()` then consumes the pending release and initializes the next job.
- If a job still has work at its deadline, the existing miss counter and JTAG log remain in place. An unfinished job retains its old deadline until it completes and a later job is released.
- Equal absolute deadlines are resolved by lower task ID. This makes the result deterministic; the tie rule does not change the EDF deadline order.

## Scheduling changes

`higher_prio(a,b)` compares `tcb[a].deadline` and `tcb[b].deadline`. `pick_task()` continues to inspect only READY and RUNNING tasks, so the existing preemption path remains in use. When a timer or MSWI causes `trap_handler()` to pick a different task, the existing saved stack pointer and context restoration switch execution to that task.

The RM priority rule based on period and execution time is no longer used. `release_tasks()` still detects deadline misses using the current job's remaining execution time. Timer handling, VGA drawing, JTAG output, and task context switching otherwise follow the provided structure.

## Experiment sets

### Set A

T1=78/24, T2=102/16, T3=118/20, T4=138/19. The utilization is:

24/78 + 16/102 + 20/118 + 19/138 = 0.771728.

This is the set used in assignment 2 to demonstrate an RM miss. EDF should complete all jobs without a miss when run for at least 414 ticks, which is three times the longest period, 138.

### Set B

T1=101/90, T2=103/3, T3=107/3, T4=109/3. The utilization is:

90/101 + 3/103 + 3/107 + 3/109 = 0.975776.

The periods are pairwise non-multiples. EDF should complete all jobs without a miss when run for at least 327 ticks, which is three times the longest period, 109.

Both task sets have four tasks, integer periods and execution times in ticks, and execution time smaller than period. The values in `edf_sched_hw.c` and `edf_sched_hw_set_B.c` make each set available as a complete file for CPUlator.

## Expected recording evidence

For each file, show the task values and utilization, then show VGA and JTAG UART together while the scheduler runs. For set A, show at least 414 ticks. For set B, show at least 327 ticks. Neither run should print a DEADLINE MISS line with EDF.
