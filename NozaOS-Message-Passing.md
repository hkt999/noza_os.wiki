Message Passing is a fundamental concept in microkernel-based operating systems, where Inter-Thread Communication (IPC) is used as the primary mechanism for resource sharing and synchronization between threads. The microkernel is a minimal kernel that provides basic functions, such as thread scheduling, memory management (mainly virtual memory management, and because RP2040 is Cortex-M0+, there is no MMU, so virtual memory management has not yet been implemented) and IPC. All other services are provided by user-mode threads, which communicate with each other through message passing.

The main design of the microkernel uses two types of messaging mechanisms: synchronous (or blocking) and asynchronous (or non-blocking).
* Synchronous Messaging: In synchronous messaging, the sender thread blocks until the receiver acknowledges the message or the message has been processed. This mechanism ensures that messages are received in the order they were sent and provides reliable communication. However, it can lead to increased latency, and can lead to thread lockup if the thread waits for a response that never arrives.
* Asynchronous messaging: In asynchronous messaging, the sender does not wait for the receiver to acknowledge the message. Instead, the message is queued and the sender can continue execution. This approach provides greater concurrency, which can improve performance, but can result in out-of-order message delivery, and it can be more difficult to ensure reliable communication.

NozaOS chooses the most basic synchronous messaging mode, which avoids the complex management problems caused by asynchronous messaging using buffered message queues. If the application needs more complex messaging tools, such as publish/subscribe structure, or message queue Structure, it would be more appropriate to transfer these mechanisms to be completed outside the core (currently there are plans to make publish/subscribe and message queue, and they will be implemented outside the core).

![](https://cdn-images-1.medium.com/max/720/1*xjRjchEN5Z8O8kveMPsTSQ.png)

# Implementation of NozaOS messaging
The messaging system of NozaOS (https://github.com/hkt999/noza_os) is a simple inter-process communication (IPC) mechanism that enables threads to send and receive messages between each other. The main components of the messaging system are the message (noza_os_message_t) and thread (thread_t) structures, and the functions to send, receive, and reply to messages.

# Data structure
NozaOS messages are defined by noza_os_message_t, which defines the structure of messages in Noza IPC. The structure consists of a union (for the target and reply thread ID), a size field (indicating the message size), and a pointer to the message data.

```c
typedef struct {
    union {
        uint32_t   target;
        uint32_t   reply;
    } pid;
    uint32_t   size;
    void       *ptr;
} noza_os_message_t;
```
# Message passing function in NozaOS core
The following describes the implementation of the system call related to message passing provided by NozaOS in the kernel
* **noza_os_send()** : Send a message from the running thread to the target thread. If the target thread is in the PORT_READY state, the running thread is added to the target thread's reply list and the state of the target thread is changed to the PORT_WAIT_LISTEN state. If the target thread is in the PORT_WAIT_LISTEN state, the running thread is added to the target thread's waiting list.
* **noza_os_nonblock_send()**: Send a message to the target thread. If the target thread is not ready, it will return immediately, and return that the target thread cannot receive the message. The target thread will only receive messages when it is in the PORT_READY state.
* **noza_os_recv()**: A running thread receives messages from its pending list. If there is a message in the pending list, the running thread retrieves the message and moves the source thread to the reply list. If there are no messages, the status of the running thread is changed to PORT_READY and added to the waiting list.
* **noza_os_nonblock_recv()** : If the wait list is not empty, receive a message from its wait list without blocking the running thread. If there is no message, it returns an error code.
* **noza_os_reply()**: Reply to a message from a thread with a specific PID. The function searches the reply list for the target thread, changes its state to the ready list, and sets the return value for both the sender and receiver threads.

# Implementation of NozaOS communication unit (PORT)
In Noza OS, the term "PORT" refers to the messaging interface associated with each thread. It acts as an endpoint for sending, receiving, and replying to messages between threads. The port concept is implemented through the noza_os_port_t structure in the thread_t structure, which contains the list and status information necessary for message delivery.
The thread_t structure contains a port field of type noza_os_port_t. This field holds information about message delivery for each thread.
```c
// define a structure for thread management
typedef struct thread_s {
    uint32_t            *stack_ptr;          // pointer to the thread's stack
    cdl_node_t          state_node;          // node for managing the thread state
    info_t              info;                // thread information
    uint32_t            expired_time;        // time when the thread expires
    kernel_trap_info_t  trap;                // kernel trap information
    noza_os_port_t      port;                // port information
    noza_os_message_t   message;             // message passing mechanism for the thread
    thread_list_t       join_list;           // list of threads waiting to join this thread
    uint32_t            stack_area[NOZA_OS_STACK_SIZE]; // stack memory area for the thread
} thread_t;
```
* **pending_list**: Waiting to deliver messages to the list of threads associated with the port. When a thread sends a message to another thread, it is added to the target thread's pending list if the target thread is in the **PORT_WAIT_LISTEN** state.
* **reply_list**: A list of threads waiting for replies from threads associated with the port. When a thread sends a message to another thread and the target thread is in the **PORT_READY** state, the sender thread is added to the target thread's reply list.
* **port_state**: indicates the value of the current state of the port. The possible states are: **PORT_READY**: The thread is waiting for a message and is ready to receive it. When the thread is not ready to receive messages, the state of PORT changes to **PORT_WAIT_LISTEN**. **PORT_WAIT_LISTEN**: The thread has received a message and is waiting to receive another message or reply to a received message.

NozaOS uses different states to manage the messaging process. These states include PORT_READY, PORT_WAIT_LISTEN, and various lists such as reply, waiting, and ready lists. Threads transition between these states during message passing, ensuring correct message delivery and efficient thread management.

The Noza OS messaging system uses these port-related elements to manage the flow of messages between threads. When a thread sends, receives, or replies to a message, the messaging function updates the port state and manipulates the wait and reply lists accordingly. This ensures that messages are delivered correctly and threads are synchronized as needed.
The Noza OS messaging system is a simple and effective small operating system IPC mechanism. It provides threads with the basic functionality to send, receive, and reply to messages. NozaOS Port itself is only responsible for the transmission of messages, and does not parse the messages themselves, nor configure core-related memory for messages, which makes it easier to ensure the stability and security of NozaOS Microkernel itself.


