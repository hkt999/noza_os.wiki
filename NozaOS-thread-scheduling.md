# Thread Scheduling in NozaOS
The **noza_os_scheduler()** function located in *kernel/noza_os.c* is the main scheduler of NozaOS. Its purpose is to manage the execution of threads based on their priority, state, and other factors. Here's an explanation of how the feature works:

1. Get the current number of cores → If the system has multiple cores and the current core is core 0, start core 1 and let core 1 also run the **noza_os_scheduler()** function.
2. Set up and enable an interrupt handler for inter-kernel communication.
3. Call **noza_switch_handler(core)** to switch to the kernel stack and enter the privileged mode
4. Use **noza_os_lock(core)** to lock the scheduler.
5. Enter the Kernel main scheduling loop (main loop), and execute the following steps in the loop
* Update the CPU core ID (core 0 or core1) currently executing the loop.
Find the highest priority ready (ready) thread: traverse all priorities. If a ready thread is found, it is removed from the ready list and popped.
* If a ready thread is found, set its state to running and enter another loop:
Update the running thread of the core.
* If the thread is resuming from a system call, restore its scratchpad values.
Call the **SCHEDULE()** macro to switch to the thread's Context.
* If the thread makes a pending system call (System Call), use **serv_syscall(core)** to handle the call.
* If no running thread is set, the loop is broken.
* If a running thread was previously set, it is added back to the ready list (ready list) and the running thread (running) is cleared.
* If no ready thread is found, switch to an idle thread and wait for an interrupt.
* Handle any Hard Fault threads: take a core dump, remove the thread from the hard fault list, and terminate the thread.
* If the system has multiple cores and the current core is core 0: send a message to another core (core 1) to update the schedule for core . Updates the system timer with the expiration time of the next sleeping thread.
* Continues with the next iteration (Loop) of the main dispatch loop.

The main function of the NozaOS scheduler is to manage the execution of threads and ensure that the ready threads with the highest priority are executed first. It also handles system calls, idle tasks, and hardfaulting threads as needed. If the system has multiple cores, it also coordinates scheduling decisions among the cores.