# NozaOS core system service architecture and schedule synchronization
NozaOS is not just another embedded operating system, it represents the implementation of microkernel design ideas. On this basis, we hope to provide new perspectives and thinking on embedded operating system (Embedded System) research and design patterns.

![NozaOS](https://miro.medium.com/v2/resize:fit:600/format:webp/1*83uJtgAIjAT7y7ZzmQgXEA.png)> > 

# Key features of NozaOS
Microkernel Architecture: NozaOS provides an empirical microkernel implementation. This design strategy encourages modularity, isolation, and flexibility, making the system more scalable and robust.
Message passing system: As the core of the micro-core strategy, the messaging system of NozaOS is a focus of research. It may provide new methods and techniques for cross-module and cross-thread communication in the operating system.
Multi-thread management for multi-core: Understanding how to effectively handle multi-threading in a micro-core environment is another major part of this research. This is valuable for in-depth exploration of modern computing problems, especially on embedded systems.

Why consider designing and implementing a NozaOS?
Challenging Research Topics: Microkernel operating system design and implementation offers an exciting range of research challenges, from basic resource allocation to advanced cross-module communication.
Educational significance: NozaOS provides an excellent academic platform that allows students and researchers to deeply understand and explore the core principles of operating systems.
Interdisciplinary collaboration: The implementation of NozaOS based on RP2040 provides a suitable platform that is not only beneficial to computer science students, but also provides practical research scenarios for researchers in electrical engineering and embedded systems.

# Current NozaOS schedule synchronization design
After completing the design and implementation of the first NozaOS microkernel kernel, the next goal is to implement a POSIX system on NozaOS so that subsequent POSIX interface applications can be easily ported to NozaOS. Therefore, we began to design and implement services around NozaOS, because the microkernel only provides the most basic functions of multi-core threads and message passing. In addition, the operating system services, including thread synchronization, memory management or other high-level services such as file systems, networks, etc., must be completed in user space without using kernel space. The architecture will look like this.

![](https://miro.medium.com/v2/resize:fit:700/format:webp/1*FryHHd8hsQRnqg9d2AhX-A.png)

Synchronization (synchronization) service, refer to the definition of POSIX, there is a most basic mutex lock (pthread_mutex) that must be implemented first, and there are two more advanced status locks (pthread_cond) and semaphores (semaphore) that also need to be implemented.

Traditionally, using an embedded system is usually not that complicated. When you want to update a variable, you usually just turn off the interrupt directly. However, because it is a multi-core system, just turning off the interrupt is not enough, because you don’t know other things. Whether the core is updating or reading that variable will add some complexity to the system. Usually, functions such as mutex locks are provided by the OS core. However, under the microkernel architecture, we will use the external user-level services to accomplish this task. Of course, using message passing will increase system overhead (overhead, latency), but the complexity of implementing multi-core mutex locks can be greatly reduced.
The SYNC service provides three commonly used synchronization methods between threads:
* Mutex
* Condition variable (Cond — Condition Variable)
* Semaphore

## Mutex (mutex lock)
Mutex is the abbreviation of "mutual exclusion", which means "mutually exclusive". It is a programming concept used to prevent two threads from executing a specific block of program at the same time, which usually accesses or modifies shared resources. When a thread owns a mutex, other threads trying to obtain the same mutex will be blocked until the thread that owns it releases the mutex.
## Condition Variable
Often abbreviated as cond, it is a synchronization primitive used in multi-threaded programming to synchronize specific conditions between threads. It allows a thread to wait for a specific condition to be true, or to notify other threads that a certain condition has been true. Suppose you have multiple threads, and they all need to work based on the state of some shared data. These states may be changed by other threads. In this case, you not only want to protect the shared data from being modified by multiple threads at the same time (this can be done using mutex), but you also want to wait until certain conditions are true.
For example, imagine a producer-consumer problem where one thread is responsible for producing items and putting them into a buffer, while another thread is responsible for consuming those items. When the buffer is empty, the consumer should wait until an item becomes available. Likewise, if the buffer is full, the producer should wait until space becomes available. In this case, you need condition variables to make the consumer wait for the item's availability, and to make the producer wait for the space's availability.
## Semaphore (Semaphore)
Is a synchronization primitive used to provide synchronized access between multiple threads or processes. It is an integer value with two basic operations: wait (or P operation) and signal (or V operation). These operations are used to increment or decrement the value of a semaphore and are atomic. Below are some application scenarios that require Semaphore.
* Resource counting: Counting semaphores can be used to track the number of available resources, such as the number of printers or database connections available in the system.
* Synchronization: Semaphores can be used to ensure that threads or processes execute in a specific order. For example, one thread might be waiting for another thread to complete a task.
* Limit concurrency: In some situations, you may not want too many threads to execute a certain program block at the same time. Semaphores can be used to limit the number of threads accessing the block at the same time.
* Solve the producer-consumer problem: Synchronization between producers and consumers is a typical problem in multi-threaded programming. Producers generate items and consumers consume them. Semaphores can be used to ensure that producers do not produce when the buffer is full and consumers do not consume when the buffer is empty.


# Look at the code directly
The open source code of NozaOS is on github. The code for the synchronization service is located on GITHUB (https://github.com/hkt999/noza_os.git). You can build it directly after downloading it. The code related to the synchroization service is located in the service/sync directory. Because of the micro-core architecture, a server needs to be written to handle synchronization-related tasks. Sync_serv.h defines the message content and format of this service, and sync_serv.c is the implementation part of the server.

![](https://miro.medium.com/v2/resize:fit:300/format:webp/1*6ocwZUjDj5Qjp5NIGWKArQ.png)

# UNIT-TEST
The test code for synchronization and other modules is located in user/noza_unit_test.c and user/posix_unit_test.c. You can query or supplement the deficiencies of the current test cases by yourself.
The current version on github already supports ccmake, which can be used to select the configuration of NozaOS. In addition to porting POSIX to NozaOS, the next weekend goal is to start thinking about device driver architecture and more complex applications.

