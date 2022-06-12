<h1>IO System</h1>

**Standard File Descriptors**

File descriptor is integer that uniquely identifies an open file of the process. It will return a positive integer for normal return value while a value of -1 is returned when error.

On a Unix-like OS there are mainly three file descriptors :

0-stdin, stand for standard input

1-stdout, stand for standard output

2-stderr, stand for standard error
I/O System Calls

1). open

This system call is used to access a file in file system for reading, writing, or both.

Syntax :

#include<sys/types.h>
#include<sys/stat.h>
#include <fcntl.h>  
int open (const char* Path, int flags [, int mode ]); 
