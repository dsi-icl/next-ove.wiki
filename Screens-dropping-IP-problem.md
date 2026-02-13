Previously:
- There was no locking or pooling mechanism, so multiple TCP commands using the MDC protocol could be sent to the same screen at the same time. 
- When that happened, the screen would malfunction (“freak out”) and sometimes even drop its IP connection.

Now:
- To fix this, a per-device mutex is implemented.
- A mutex (short for mutual exclusion) is a synchronization mechanism to prevent multiple threads from accessing the same resource at the same time, so ensuring only one thread can enter a critical section at a time.
- Each device (screen) has its own lock.
- When a command is sent to a specific screen, it must first acquire that screen’s mutex.
- While one command is running, any additional commands for that same screen must wait.
- Once the first command completes, the mutex is released and the next command proceeds.
