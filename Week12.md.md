<h1>IO System</h1>

**Standard File Descriptors**

File descriptor is integer that uniquely identifies an open file of the process. It will return a positive integer for normal return value while a value of -1 is returned when error.

On a Unix-like OS there are mainly three file descriptors :

0-stdin, stand for standard input

1-stdout, stand for standard output

2-stderr, stand for standard error
I/O System Calls

1. Open

This system call is used to access a file in file system for reading, writing, or both.

Syntax :

```
#include<sys/types.h>
#include<sys/stat.h>
#include <fcntl.h>  
int open (const char* Path, int flags [, int mode ]); 
```

2. Read

This read() function used to read for file data and put it into memory area indicated by buf

Syntax :

```
size_t read (int fd, void* buf, size_t cnt);  
```

3). Write

the write system call is used to write data from buf into a file associated with fd.

Syntax :

```
#include <fcntl.h>
size_t write (int fd, void* buf, size_t cnt);
```

<h1>Shell</h1>

A Shell provides you with an interface to the Unix system. It gathers input from you and executes programs based on that input. When a program finishes executing, it displays that program's output.

Shell is an environment in which we can run our commands, programs, and shell scripts. There are different flavors of a shell, just as there are different flavors of operating systems. Each flavor of shell has its own set of recognized commands and functions.

**Example Script**

Assume we create a test.sh script. Note all the scripts would have the .sh extension. Before you add anything else to your script, you need to alert the system that a shell script is being started. This is done using the shebang construct
Ex : 

```
#!/bin/sh
```

This tells the system that the commands that follow are to be executed by the Bourne shell. It's called a shebang because the # symbol is called a hash, and the ! symbol is called a bang.

To create a script containing these commands, you put the shebang line first and then add the commands

```
#!/bin/bash
pwd
ls
```

<h1>Echo</h1>

The echo command is a built-in Linux feature that prints out arguments as the standard output. echo is commonly used to display text strings or command results as messages.

**Echo Command Syntax**

The echo command in Linux is used to display a string provided by the user.

The syntax is:

```
echo [option] [string]
```

For example, use the following command to print Hello, World! as the output:

```
echo Hello, World!
```

The echo command uses the following options:

* -n: Displays the output while omitting the newline after it.
* -E: The default option, disables the interpretation of escape characters.
* -e: Enables the interpretation of the following escape characters:
* \\: Displays a backslash character (\).
* \a: Plays a sound alert when displaying the output.
*\b: Creates a backspace character, equivalent to pressing Backspace.
* \c: Omits any output following the escape character.
* \e: The escape character, equivalent to pressing Esc.
* \f: The form feed character, causes the printer to automatically advance to the start of the next page.
* \n: Adds a new line to the output.
* \r: Performs a carriage return.
* \t: Creates horizontal tab spaces.
* \v: Creates vertical tab spaces.
* \NNN: Byte with the octal value of NNN.
* \xHH: Byte with the hexadecimal value of HH.

<h1>Source : </h1>

* https://gitlab.com/ccc109/sp
* https://www.tutorialspoint.com/unix/unix-what-is-shell.htm
