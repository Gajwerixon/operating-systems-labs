# MINIX Process Scheduler

## Overview

This project modifies the process scheduling algorithm in MINIX to support three classes of user processes:

1. **Interactive** – processes that require fast response times and frequently interact with the user.
2. **I/O-bound** – processes that perform intensive input and output operations, such as reading and writing files.
3. **Batch** – processes that perform long computational tasks without requiring frequent user interaction.

Each class has a separate ready queue.

## Process Classes

| Class | Description |
|---|---|
| Interactive | User interaction and short operations |
| I/O-bound | Intensive file and input/output operations |
| Batch | Long-running computational tasks |

## Scheduling Priority

The scheduler uses the following priority order:

1. System tasks
2. System servers
3. Interactive processes
4. I/O-bound processes
5. Batch processes
6. Idle process

Processes with higher priority are selected before processes with lower priority.

## Ready Queues

The scheduler uses five ready queues:

- `TASK_Q` – system tasks
- `SERVER_Q` – system servers
- `INTERACTIVE_Q` – interactive user processes
- `IO_Q` – I/O-bound user processes
- `BATCH_Q` – batch user processes

Processes are added to the end of their corresponding queues. The scheduler uses FIFO ordering within each queue.

## Scheduling Algorithm

The scheduler selects processes according to the defined priority hierarchy.

Queue rotation allows processes of the same class to share CPU time. When a process is selected, the scheduler checks its class and handles the corresponding ready queue.

## Changing Process Classes

A new system call, `SETUSERCLASS`, allows a user process to change its scheduling class while running.

Supported class values:

| Constant | Value |
|---|---:|
| `USER_INTERACTIVE` | 0 |
| `USER_IO` | 1 |
| `USER_BATCH` | 2 |

The system call is handled through the Memory Manager and forwarded to the SYSTEM task.

A process can change its own scheduling class.

## Implementation

The main modifications are located in the following files:

| File | Changes |
|---|---|
| `kernel/proc.h` | Added process class information and scheduling queue definitions |
| `kernel/main.c` | Initialized default process classes |
| `kernel/proc.c` | Implemented ready queues, queue management and scheduling logic |
| `kernel/system.c` | Added handling of the `SYS_SETCLASS` request |
| `include/minix/callnr.h` | Added the `SETUSERCLASS` system call number |
| `include/minix/com.h` | Added the `SYS_SETCLASS` kernel call |
| `mm/table.c` | Registered the new system call in the Memory Manager |
| `mm/proto.h` | Added the system call function declaration |
| `mm/*.c` | Implemented the user-facing system call |

## Testing

Three types of test programs can be used:

1. **Interactive test** – simulates user interaction and short operations.
2. **I/O test** – repeatedly reads and writes files.
3. **Batch test** – performs long computational operations without input/output.

The tests can be used to observe process scheduling, queue selection, class changes and protection against class misuse.

## Goals

The main goals of this modification are:

- Improve responsiveness for interactive processes.
- Provide separate scheduling behavior for I/O-bound processes.
- Support efficient execution of computational tasks.
- Allow processes to change their scheduling class at runtime.
- Maintain a clear priority hierarchy between process classes.
- Prevent processes from abusing their declared scheduling class.