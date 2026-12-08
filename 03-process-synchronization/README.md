# Process Synchronization – Operating Systems

## 1. Project Description

This project demonstrates process synchronization between multiple client processes and a single service process using:

- System V shared memory,
- System V semaphores,
- Processes created with `fork()`.

The program simulates a system in which multiple clients submit elements to a single service process for processing.

## 2. Program Requirements

- The program runs one service process.
- The number of clients is specified at startup.
- Each client has its own number of elements to process.
- The shared buffer consists of a configurable number of slots.
- Clients place elements into available slots.
- The service process retrieves and processes one element at a time.
- The service process simulates a variable processing time.
- Each element contains its owner's PID and an element ID.
- Clients must receive only their own processed elements.
- Access to the shared buffer is synchronized using semaphores.

## 3. Program Architecture

The program consists of three types of processes.

### Main Process (Parent)

Responsible for:
- Reading command-line arguments.
- Creating shared memory.
- Initializing the shared buffer.
- Creating and initializing semaphores.
- Creating client processes.
- Creating the service process.
- Waiting for child processes to terminate.
- Releasing system resources.

### Client Process

Responsible for:
- Creating its own elements.
- Placing elements into the shared buffer.
- Waiting for elements to be processed.
- Retrieving only its own processed elements.

### Service Process

Responsible for:
- Waiting for new elements.
- Retrieving elements from the shared buffer.
- Releasing occupied buffer slots.
- Simulating processing time.
- Placing processed elements back into the shared buffer.
- Notifying the appropriate client when an element is ready.

## 4. Shared Memory

Shared memory contains the `SharedData` structure, which stores:

| Field | Description |
|---|---|
| `slots` | Array of shared buffer slots |
| `client_pids` | Array of client process IDs |
| `slot_count` | Number of buffer slots |
| `client_count` | Number of clients |

Each buffer slot stores an `Element` structure:

| Field | Description |
|---|---|
| `owner_id` | PID of the element's owner |
| `element_id` | Element identifier |
| `serviced` | Indicates whether the element has been processed |
| `occupied` | Indicates whether the slot is occupied |

## 5. Synchronization – Semaphores

The program uses a System V semaphore set.

| Semaphore | Purpose |
|---|---|
| `MUTEX` | Provides exclusive access to the shared buffer |
| `EMPTY` | Tracks the number of available buffer slots |
| `PENDING` | Tracks the number of elements waiting for processing |
| `DONE_BASE + i` | Notifies a specific client that a processed element is ready |

### Semaphore Operations

- `sem_wait()` – Decreases the semaphore value by 1. The process may block if the value is 0.
- `sem_signal()` – Increases the semaphore value by 1 and may wake up a waiting process.

Both operations are implemented using the `semop()` system call.

## 6. Compilation

Compile the program using GCC:

```bash
gcc main.c -o program
```

## 7. Running the Program

The program accepts the following command-line arguments:

```bash
./program <number_of_slots> <number_of_clients> <client_1_elements> ...
```

Example:

```bash
./program 10 3 2 3 5
```

This means:
- 10 shared buffer slots,
- 3 client processes,
- Client 0 submits 2 elements,
- Client 1 submits 3 elements,
- Client 2 submits 5 elements.

## 8. System Calls Used

| Function | Purpose |
|---|---|
| `fork()` | Creates child processes |
| `shmget()` | Creates a shared memory segment |
| `shmat()` | Attaches shared memory |
| `shmdt()` | Detaches shared memory |
| `shmctl()` | Manages shared memory segments |
| `semget()` | Creates a semaphore set |
| `semctl()` | Initializes and removes semaphores |
| `semop()` | Performs semaphore operations |
| `waitpid()` | Waits for child processes to terminate |
| `getpid()` | Returns the current process ID |

## 9. Project Status

Current implementation progress:

- [x] Data structure definitions.
- [x] Shared memory creation.
- [x] Buffer slot initialization.
- [x] Semaphore creation and initialization.
- [x] Client process creation.
- [x] Service process creation.
- [x] Basic client element submission.
- [x] Basic element retrieval and processing by the service process.
- [X] Retrieving processed elements by clients.
- [X] Complete synchronization of element submission and result retrieval.
- [ ] Correct termination of all processes.
- [ ] Correctness and performance tests with a large number of elements.
- [ ] Comparison of program behavior with and without synchronization.

## 10. Final Goal

The goal of this project is to correctly synchronize multiple processes accessing a shared buffer, prevent race conditions, and ensure that each client receives only its own processed elements.