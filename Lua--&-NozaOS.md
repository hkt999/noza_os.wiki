After all, NozaOS also needs a bash-like scripting language to integrate the usual tasks. Here, Lua is chosen as the first language to be executed on NozaOS.

# Lua and NozaOS
Lua is a lightweight, easily embeddable scripting language commonly used in configuration files, game programming, and more. Lua interpreter is responsible for parsing and executing Lua scripts. Lua interpreter is simple in design, small in source code, and easy to integrate into other applications. Due to its small size, Lua is suitable for resource-constrained environments such as NozaOS. The modular nature of NozaOS makes it possible to run the Lua interpreter as a standalone server, so that it can be upgraded or replaced without affecting other system components. Under the NozaOS architecture, Lua interpreter can be used as an optional extension component, so that the operating system can choose to enable or disable Lua support according to needs. Running the Lua interpreter in NozaOS helps to sandbox it, reducing potential security risks. For example, if an error occurs in a Lua script, it will only affect the execution environment in which the script resides, without crashing the entire system. In addition, Lua itself is a very lightweight scripting language, which matches the design philosophy of NozaOS. This makes the overall system simpler, easier to maintain, and less demanding on resources. Under the architecture of NozaOS, Lua interpreter can be developed and debugged independently of other system components, which helps to reduce the difficulty of development and maintenance.

# Source code & Porting
Porting Lua is quite simple. In the NozaOS repository (https://github.com/hkt999/noza_os), Lua has been loaded as a git submodule, and the code related to the NozaOS platform is located in noza_os/3rd_party/lua_port/ , mainly related to input/output transplantation and exception handler transplantation. Compile directly by using NozaOs' CMakeLists.txt

# Cortex-M related setjmp/longjmp
Lua's exception handling is implemented in the form of setjmp/longjmp. When Lua throws an exception, longjmp will be called to restore the state to the state of setjmp at the time. This part is related to the transplanted platform. NozaOS currently uses the Rasperberry Pico (RP2040) platform , so it is necessary to write a set of setjmp/longjmp functions for Cortex-M0+. The following is the implementation and description of setjmp/longjmp on Cortex-M0+.

```asm
.global setjmp, longjmp

.type setjmp, %function
.type longjmp, %function

.macro save_context
    push {r4-r7}
    mov r4, r8
    mov r5, r9
    mov r6, r10
    mov r7, r11
    push {r4-r7}
    mov r4, r12
    push {r4}
    push {lr}
.endm

// macro to restore the saved context (register values) from the stack
.macro restore_context
    pop {r0}
    mov lr, r0
    pop {r4}
    mov r12, r4
    pop {r4-r7}
    mov r8, r4
    mov r9, r5
    mov r10, r6
    mov r11, r7
    pop {r4-r7}
.endm

setjmp:
	// save registers into _jmp_buf
    mov r1, sp          	// move the current stack pointer into r1
    str r1, [r0]        	// save the stack pointer using a low register
    add r0, r0, #4      	// adjust r0 to point to the next position in _jmp_buf

    // save r4 - r12
    stmia r0!, {r4-r7} 		// store r4-r7, lr to the _jmp_buf
    mov r1, r8
    mov r2, r9
    mov r3, r10
    stmia r0!, {r1-r3}
    mov r1, r11
    mov r2, r12
    stmia r0!, {r1-r2}
	mov r1, lr
	str r1, [r0]			// save the link register

    // return zero to indicate this is a direct call to setjmp
    mov r0, #0          	// set r0 to 0
    bx lr         

longjmp:
    // restore registers from _jmp_buf
    ldr r2, [r0]        	// load the stack pointer using a low register
    mov sp, r2          	// restore the stack pointer
    push {r1}                 // save r1 (the return value)
    add r0, r0, #4      	// adjust r0 to point to the next position in _jmp_buf

    // store r4 - r12
    ldmia r0!, {r1-r3}
    mov r4, r1
    mov r5, r2
    mov r6, r3
    ldmia r0!, {r1-r3}
    mov r7, r1
    mov r8, r2
    mov r9, r3
    ldmia r0!, {r1-r3}
    mov r10, r1
    mov r11, r2
    mov r12, r3

	ldr r2, [r0]
    mov lr, r2        		// load the link register

    // set the return value to 1
    pop {r0}

    // return
    bx lr                   // return
```

This source code defines two functions, setjmp and longjmp, which implement nonlocal calls. jmp_buf is a structure used to save the contents of the CPU scratchpad so that the context can be restored when calling between setjmp and longjmp.

There are also two macros in this code: save_context and restore_context. save_context is used to save the contents of the scratchpad, and restore_context is used to restore the contents of the scratchpad from the stack.

The role of the setjmp function is to save the current scratchpad content to the jmp_buf structure. This function saves the value of the current stack pointer into the r1 scratchpad and then stores it into the sp member of the jmp_buf structure. Next, save the values ​​of the r4 to r12 scratchpads into the jmp_buf structure. Finally, set the return value to 0, indicating that this call is a direct call to the setjmp function, and then returns.

The role of the longjmp function is to restore the contents of the scratchpad from the jmp_buf structure, and then call back to the setjmp function. First load the sp member value of the jmp_buf structure into the r2 scratchpad, and then set it as the current stack pointer. Next, r1 (the return value) is pushed onto the stack and the r4 to r12 scratchpad values ​​are restored. Finally, set the return value to 1, indicating that the call was made via longjmp, and return.

# Entry Points and Tests
Register Lua interpreter in the console command line in noza_os_demo.c to execute lua interpreter.
