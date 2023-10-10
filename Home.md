# Noza OS
Noza is a lightweight, minimalist microkernel inspired by the mythical figure Noza from Eastern culture, known for being small, agile, and incredibly fast. In the legends, Noza is said to ride the Wind Fire Wheels, which allow for swift and effortless movement. The Noza microkernel embodies these qualities, providing a unique and efficient solution for embedded systems and IoT devices. By focusing on core functionality like thread management and IPC, Noza offers a fast and efficient operating system tailored for embedded systems and IoT devices.

# Motivation
The design of Noza is partly inspired by the limitations of some real-time operating systems like FreeRTOS, which do not enforce strict separation between user mode and kernel mode. Noza aims to provide a more secure and robust environment by implementing features such as memory protection and a clear distinction between user and kernel modes, making it a more suitable solution for embedded systems and IoT devices with security and stability concerns.

# Key Features
* Thread management: Noza supports thread creation, termination, and synchronization through system calls, enabling efficient multi-threading.
* Inter-process communication (IPC): Noza facilitates communication between threads using message passing, ensuring seamless and synchronized execution of tasks.

# System Calls
* `noza_thread_yield()`: Yields the current thread's execution, allowing other threads to run. 
* `noza_thread_join(uint32_t thread_id)`: Waits for the specified thread to terminate before continuing. 
* `noza_thread_sleep(int64 us, int64 &remain)`: Puts the current thread to sleep for the specified number of microseconds.
* `noza_thread_kill(uint32_t thread_id, int sig): Send signal to specified thread.
* `noza_thread_create(void (*entry)(void *), void *param, uint32_t priority)`: Creates a new thread with the given entry function, parameter, and priority. 
* `noza_thread_change_priority(uint32_t thread_id, uint32_t priority)`: Changes the priority of the specified thread. 
* `noza_thread_terminate()`: Terminates the current thread. 
* `noza_recv(noza_msg_t *msg)`: Receives a message from another process, blocking until a message is received. 
* `noza_reply(noza_msg_t *msg)`: Replies to a message received from another process. 
* `noza_call(noza_msg_t *msg)`: Sends a message to another process and waits for a reply, blocking until the reply is received. 
* `noza_nonblock_call(uint32_t pid, noza_msg_t *msg)`: Sends a message to another process without waiting for a reply, returning immediately. 
* `noza_nonblock_recv(uint32_t pid, noza_msg_t *msg)`: Receives a message from another process without blocking, returning immediately.

All these functions make use of the `noza_syscall` function, which is a thin wrapper around the actual system call mechanism. This function takes four arguments (r0, r1, r2, r3) and passes them to the kernel. Each system call has a unique identifier, such as `NSC_YIELD`, `NSC_THREAD_JOIN`, etc., which is used as the first argument to `noza_syscall`. The other arguments depend on the specific system call being made.

