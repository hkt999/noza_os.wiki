# Implementation of NozaOS on Cortex-M0+ multi-core
The ARM Cortex-M0+ is a processor designed for microcontroller applications. Each CPU core has two execution modes: Thread mode and Handler mode. These modes enable the processor to manage the execution of tasks and handle exceptions, respectively.

## Thread Mode
Thread mode is the normal execution mode of application software. After NozaOS is running, if the processor is in thread mode, it will run tasks or threads created and managed by NozaOS. Tasks in thread mode can run in a privileged or non-privileged state, but after NozaOS is running, Thread Mode is usually in a non-privileged state, allowing only general applications to be executed. The following explains the two states of Cortex-M0+:
* Privileged state: In the privileged state, software has full access to all processor resources, including system control registers, GPIOs, and more. The NozaOS kernel typically runs in a privileged state to manage system resources, tasks, and handle system calls from user-level applications.
* Unprivileged state: In the unprivileged state, software has limited access to processor resources. User-level applications typically run in an unprivileged state to provide isolation and protection from inadvertent access to system resources or other tasks.
# Handle Mode
Handle Mode is used to handle exceptions, such as interrupts or failures. In Handler mode, the processor always runs in a privileged state. When an exception occurs, the processor automatically switches from Thread mode to Handler mode, replaces the stack (from PSP to MSP) and executes the corresponding exception handler, returns to Thread mode after the exception is resolved, and the stacked SP will be switched back by MSP PSP.

The Cortex-M0+ processor automatically switches between Thread mode and Handler mode when an exception occurs or an exception completes. When an exception is triggered, the handler performs the following steps:

1. Save the current Context (that is, the contents of the scratchpad) on the stack.
2. Switch to Handler mode and enter the privileged state.
3. Load the address of the exception handler from the interrupt vector table.
4. Execute the exception handler.
5. When the exception handler completes, restore the saved Context from the stack and return to thread mode

The main difference between Trap and Interrupt lies in the events and processing methods handled. Trap mainly handles system calls issued by applications, while Interrupt mainly handles hardware interrupts.

Trap is used to handle system calls, that is, a system call initiated by an application. When an application needs system resources or performs privileged operations, it will call SVC instrution to issue a system call (System Call), then the hardware will switch to Handle mode and transfer control to isr_svcall (code located in kernel/context_switch.S), Entering the NozaOS core, NozaOS switches back to Thread Mode after executing the requested system call and returns the result to the application.

In addition, Interrupt is a core design for handling hardware interrupts. When a hardware device needs to handle input devices such as keyboards and mice, it sends an interrupt, and then the hardware interrupts the currently executing thread, switches to Handle mode and handles the interrupt, after processing, switches back to Thread Mode, and then Return control to the previous process.

![Trap](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*d8Xcxmep-pwMvRBuJBsyzA.png)
![Interrupt](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*i8iyZl9teXoo2WV_du1jVg.png)

Now that we have discussed the two execution modes of the ARM Cortex-M0+ processor (thread mode and handler mode) and the privileged and unprivileged states in thread mode, let's explore how NozaOS utilizes these modes and states to manage tasks and Provide system services.


