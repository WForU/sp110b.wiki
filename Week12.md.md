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


<h1>Source : </h1>

* https://gitlab.com/ccc109/sp
* https://www.tutorialspoint.com/unix/unix-what-is-shell.htm
