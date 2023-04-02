# NozaOS Initialization Flow
This process initializes NozaOS, sets up the necessary structures, and starts the scheduler (preemptive scheduler). This process is written in the nozaos_start() function in kernel/noza_os.c. The following is an explanation of the flow of this function

1. **stdio_init_all()** → Initializes standard I/O for the RP2040 (Pico) system.
2. Set system handler priority for SVC and PENDSV interrupts. These are used for Context Switch and other system-related tasks later, because NozaOS will use Pending SV, and the interrupt permissions need to be set appropriately.
3. Initialize the noza_os structure by setting all bytes to zero.
4. Initialize the **noza_os_lock_init()** function to set up the locking mechanism for NozaOS.
5. Loop through all priorities, setting the state_id of each ready list to **THREAD_READY**.
6. Sets the state ID for the wait, sleep, idle, and hard-fault lists.
7. Loop through all available tasks in the **noza_os_t** structure, set the state_node value to the corresponding thread_t structure, and add the thread to the free list for use by the system call that creates the thread.
8. Set the state_id of pending_list, **reply_list** and **join_list** to **THREAD_WAITING**.
9. If it is a multi-core system, then we need to apply for an unused spin lock and initialize it to synchronize multiple cores to access the kernel data structure at the same time.
10. For all CPU cores (under RP2040, there are two cores) call **noza_make_idle_context()** function to create a Context for each core → call __WFI when the system enters IDLE state to save power.
11. Use the **noza_os_thread_create()** function to create the first user-level thread, which is responsible for the name lookup service. The function of Name lookup service will be explained in subsequent articles
12. Call the **noza_os_scheduler()** function to start the scheduler, which will manage the execution of threads in NozaOS.

The above will complete the initialization of the NozaOS data structure, and then enter the process scheduling core of NozaOS.