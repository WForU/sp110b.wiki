<h1>POSIX</h1>

POSIX is a family of standards, specified by the IEEE, to clarify and make uniform the application programming interfaces (and ancillary issues, such as commandline shell utilities) provided by Unix-y operating systems. POSIX defines both the system and user level application programming interfaces (API) 

![](https://github.com/WForU/sp110b/blob/master/posix.svg)

<h1>Fork</h1>

In an operating system a fork is is a Unix or Linux system call to create a new process from an existing running process

<h1>Zombie Process</h1>

A zombie process is a process whose execution is completed but it still has an entry in the process table. Zombie processes usually occur for child processes, as the parent process still needs to read its child’s exit status. Once this is done using the wait system call, the zombie process is eliminated from the process table. This is known as reaping the zombie process.

![](https://github.com/WForU/sp110b/blob/master/Zombie%20Process%20in%20LInux.png)

<h1>Race Condition</h1>

A race condition is a condition where in program a thread was run or finished at an unexpected time, so it may cause unpredictable behavior, such as incorrect output or a deadlock. For example if the correct process should be

    Load variable X
    Load variable Y
    Check result of X + Y

but in race condition the program may run in incorrect sequence instead:

    Load variable X
    Check result of X + Y
    Load variable Y

The result from the incorrect sequence of function may result an inconsistence output because the variable Y has not been loaded yet when the function start to do the operation X + Y. 

<h1>Source : </h1>

* https://stackoverflow.com/questions/1780599/what-is-the-meaning-of-posix
* https://www.computerhope.com/jargon/f/fork.htm
* https://www.tutorialspoint.com/what-is-zombie-process-in-linux