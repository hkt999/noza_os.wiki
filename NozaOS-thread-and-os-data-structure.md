Thread scheduling is a very low-level and basic function in Microkernel. NozaOS (https://github.com/hkt999/noza_os) puts the main functions of the entire microkernel only in kernel/noza_os. c and context_switch.S, this article explains how to deal with the thread scheduling details between the two cores (core0 and core1) of RP2040 (Pico) in *noza_os.c*.

# NozaOS Configuration (noza_config.h)
The configuration of NozaOS is described in noza_config.h. The design concept of NozaOS is simple, but it must also have certain security. Therefore, the data structure used in NozaOS is pre-configured, and the data itself and the application program are not shared. . Therefore, all the resources used need to be configured in advance. This file is used to describe how NozaOS is configured.
```C
#define NOZA_OS_STACK_SIZE       256         // size of our user task stacks in words
#define NOZA_OS_TASK_LIMIT       32          // number of user task
#define NOZA_OS_TIME_SLICE       10000       // scheduler timer, in us
#define NOZA_OS_PRIORITY_LIMIT   4           // levels of priority
#define NOZA_OS_NUM_CORES        2           // number of cores
```
* **NOZA_OS_STACK_SIZE**

This is used to specify the stack size configured for the user level. Here, 256 is specified as the space of 1K bytes. Sometimes this is a bit too small for the application layer, but it doesn’t matter, because NozaOS switches to the app_bootstrap of the user level (Located in /usr/libc/source/app_bootstrap.S, you can call the memory configuration of the user level and switch to the stack configured by yourself. The stack provided by the kernel is only for switching to the stack required by the user level That's all.
* **NOZA_OS_TASK_LIMIT**

Specifies how many threads NozaOS can parallelize (Thread). Here, setting it to 32 means that 32 user threads can be parallelized at the same time.
* **NOZA_OS_TIME_SLICE**

Specify the time slice, how often to do rescheduling (rescheduling) in the preemptive system, the unit is microseconds (us), here 10000 means 10ms to perform a rescheduling. This setting will be the same for each core in the system. For example, there are dual-core Cortex-M0+ in the RP2040. This setting means that the two cores, core0 and core1, will be rescheduled every 10ms.
* **NOZA_OR_PRIORITY_LIMIT**

Specifies several Priorities in NozaOS, here it is set to 4, which means that Thread will have 4 priority levels available.
* **NOZA_OS_NUM_CORES**

Specifies how many cores can be managed by NozaOS. If it is set to 1, NozaOS will not start core 1. If it is set to 2, both cores of RP2040 will be included in the management of NozaOS.

# NozaOS core code (noza_os.c)
NozaOS core code, the logic part is mainly written in *kernel/noza_os.c*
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

// Define a structure for Noza OS management
typedef struct {
    thread_t        *running[NOZA_OS_NUM_CORES];         // array of currently running threads for each core
    thread_list_t   ready[NOZA_OS_PRIORITY_LIMIT];       // array of ready threads for each priority level
    thread_list_t   wait;                                // list of threads in waiting state
    thread_list_t   sleep;                               // list of threads in sleeping state
    thread_list_t   hardfault;                           // list of threads in hardfault state
    thread_list_t   free;                                // list of free/available threads
    #if NOZA_OS_NUM_CORES > 1
    uint32_t        interrupt_state[NOZA_OS_NUM_CORES];  // array of interrupt states for each core
    int             spinlock_num_count;                  // count of spinlocks
    spin_lock_t     *spinlock_count;                     // pointer to spinlock count
    #endif

    // context
    thread_t thread[NOZA_OS_TASK_LIMIT];                 // array of thread_t structures for task management
} noza_os_t;
```
# thread_t structure
This structure defines the properties of threads in NozaOS. In NozaOS, a thread_t corresponds to a thread.
* **stack_ptr:** The thread pointer to the thread stack.
* **state_node:** A node used to manage the state of the thread in different lists (for example, Ready (Ready), Wait (Wait), Sleep (Sleep).
* **info:** The information that needs to be recorded when trap enters the kernel.
expired_time:** The time when the thread's time slice expires or should wake up from sleep.
* **trap:** Kernel Trap information, used when a thread encounters a hardware exception or needs to interact with the kernel.
* **port:** Port information, which may be used for inter-thread communication or synchronization.
* **message:** The messaging mechanism for threads to interact with other threads.
* **join_list:** List of threads waiting to join this thread (synchronized with its termination).
* **stack_area:** The memory area of ​​the thread stack.

# noza_os_t structure
This structure is to manage the overall state of NozaOS, including threads in various states. A noza_os_t structure corresponds to a NozaOS Instance.

* **running:** Points to the currently running thread per CPU core.
* **ready:** An array of lists containing threads in the ready state for each priority.
* **wait:** A list of threads in the waiting state, possibly waiting for an event or resource.
* **sleep:** A list of threads that are sleeping, waiting for a specific time to elapse.
* **hardfault:** List of threads in hardfault state, indicating serious errors.
* **free:** list of free threads available for new tasks.
* **interrupt_state:** An array of interrupt states per core, possibly used to manage interrupt handling and priority.
* **spinlock_num_count:** count of spinlocks, used for synchronization and mutual exclusion in multi-core systems
* **spinlock_count:** pointer to spinlock count.
* **thread:** An array of thread_t structures used for task management up to the specified task limit.