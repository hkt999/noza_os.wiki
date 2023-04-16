When designing microkernel OS (microkernel operating system), we need an easy-to-use console (console), whether it is to develop software at the service layer or application level, it is very necessary, so here we also design a simple Yes, it is a User Level NozaOS application that can record commands and historical records. The code is located at https://github.com/hkt999/noza_os/tree/main/user/console. The design of this simple console application layer has the following considerations

![Console](https://miro.medium.com/v2/resize:fit:1272/format:webp/1*OuOnl1jeOO6U4WckKhpScA.png)

* Easy to operate and manage: An easy-to-use console interface allows developers and users to operate and manage the operating system more easily, such as executing commands, managing processes and services, and debugging applications.
* Scalability and flexibility: The console interface needs to allow developers to easily add new commands and functions to adapt to the changing needs of the operating system. In addition, scalability helps support the integration of third-party applications.
* Cross-platform compatibility: A good console should have cross-platform compatibility so that developers can use and test microkernel operating systems on different hardware and virtualization environments. This helps increase the portability and popularity of the operating system.
* Learning and Education: The microkernel operating system serves as an educational tool that helps students and developers learn the basic concepts and principles of the operating system. An easy-to-use console enables learners to understand the operation of the system more intuitively and to operate it in practice.
The following is an introduction to the program code and data structure related to the Console

# cmd_line.h
```c
#define BUFLEN  80
enum {
    STATE_STANDBY = 0,
    STATE_ESCAPE,
    STATE_FUNCTION1,
    STATE_FUNCTION2,
    NUM_STATE
};

typedef struct {
    int (*getc)(void);
    void (*putc)(int c);
} char_driver_t;

typedef struct cmd_line_t {
    void *user_data;
    char_driver_t driver;
    history_t history;
    int cursor;
    int len;
    char working_buffer[BUFLEN];
    void (*process_command)(char *cmd_str, void *user_data);
    void (*state_func)(struct cmd_line_t *obj, int c);
} cmd_line_t;

void cmd_line_init(cmd_line_t *cmd, char_driver_t *driver, void (*process_command)(char *cmd_str, void *user_data), void *user_data);
void cmd_line_putc(cmd_line_t *edit, int c);
```
This code is a terminal-based implementation of a command-line editor that provides a simple command-line interface. Its functions include reading and writing characters from buffers, processing commands, and tracking history.

* Define BUFLEN to be 80, which is used as the size of the command line buffer.
* Defines the states of the command line editor, including STATE_STANDBY (wait state), STATE_ESCAPE (jump state), STATE_FUNCTION1 (function 1) and STATE_FUNCTION2 (function 2).
* Defines a char_driver_t structure for handling input and output of characters. The getc function pointer is used to read characters, and the putc function pointer is used to write characters.
* Defines the cmd_line_t structure, which contains the following members:
> * user_data: A generic indicator for storing user data.
> * driver: character driver structure.
> * history: History structure for tracking command line history.
> * cursor: An integer representing the command line cursor position.
> * len: Indicates the length of the command line buffer.
> * working_buffer: A byte group of size BUFLEN used to buffer incoming commands.
> * process_command: Function indicator for processing the entered command.
> * state_func: function indicator, process the input characters according to the current state.

## Function declaration
* cmd_line_init: Initializes the command line editor, requires a pointer to a cmd_line_t structure, a pointer to a char_driver_t structure, a pointer to a function that handles the command, and a pointer to user data.
* cmd_line_putc: Write characters to the command line editor. Needs a pointer to a cmd_line_t structure and the characters to write

# history.h
The command line should be able to remember the commands entered before, and it should be able to use the up and down keys to switch between the historical command lines, so that the console will be easier to use. This code defines a command history structure and related functions, which are used in Record and manipulate historical commands in the command line editor

```c
#pragma once

#define HISTORY_SIZE  10
typedef struct {
	char *commands[HISTORY_SIZE];
	int count;
	int iter;
} history_t;

void history_init(history_t *h);
void history_new_line(history_t *h);
void history_save(history_t *h, char *p);
void history_load(history_t *h, char **dst);
void history_backward(history_t *h);
void history_forward(history_t *h);
```
Define the history record size (HISTORY_SIZE) as 10, indicating the maximum number of historical commands saved.

## history_t structure
* **commands**: an indicator group used to store historical commands.
* **count**: Indicates the number of historical commands that have been saved.
* **iter**: Indicates the historical command index of the current traversal.
## Function declaration
* **history_init**: Initializes the history structure, which requires a pointer to the history_t structure.
* **history_new_line**: Creates a new line in the history, requires a pointer to a history_t structure.
* **history_save**: Saves a command to history, requires a pointer to a history_t structure and a pointer to a command string.
* **history_load**: Read commands from the history, takes a pointer to a history_t structure and a pointer to a target string.
* **history_backward**: Traversing history backwards requires a pointer to a history_t structure.
* **history_forward**: Forward traversal of the history, requires a pointer to the history_t structure.

Through these functions, we can easily add, read and traverse historical commands in the command line editor. This will be very helpful to improve the efficiency of command line operations.

# noza_term.h
This code defines a terminal structure called noza_term_t and related functions for more abstract functionality in the command line editor. Here is a detailed explanation of the code:

```c
typedef struct {
	cmd_line_t 			cmd;
	const char 			*prompt;
	int					num_cmd;
	int					line_end;
	int					max_len;
	char				*line;
} noza_term_t;

void	term_init(noza_term_t *term, const char *prompt);
char *	term_readline(noza_term_t *term, char *line, int max_len);
void	term_release(noza_term_t *term);
```

This code defines a terminal structure called noza_term_t and related functions for more advanced functionality in the command line editor. Here is a detailed explanation of the code:

## noza_term_t structure
* **cmd**: Command line editor structure (cmd_line_t).
* **prompt**: Pointer to the prompt string.
* **num_cmd**: Indicates the number of executed commands.
* **line_end**: A marker indicating the end of the command line.
* **max_len**: Indicates the maximum length of the command line.
* **line**: Pointer to the command line string.

## Function declaration
* **term_init**: Initializes the terminal structure, requires a pointer to the noza_term_t structure and a pointer to the prompt string (prompt).
* term_readline**: reads a line of commands from the terminal, requires a pointer to a noza_term_t structure, a pointer to a command line string, and an integer representing the maximum command line length.
* term_release**: Release the resources of the terminal structure, which needs a pointer to the noza_term_t structure.
This code extends the basic command line editor functionality, adding advanced features such as prompts, command counts, and more. By using 

the noza_term_t structure and related functions, the command line editor can be managed more conveniently and richer terminal operations can be realized.