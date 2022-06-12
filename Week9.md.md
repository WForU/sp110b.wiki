<h1>MMU</h1>

A computer’s memory management unit (MMU) is the physical hardware that handles its virtual memory and caching operations. The MMU is usually located within the computer’s central processing unit (CPU), but sometimes operates in a separate integrated chip (IC). All data request inputs are sent to the MMU, which in turn determines whether the data needs to be retrieved from RAM or ROM storage. A memory management unit is also known as a paged memory management unit. 

The memory management unit performs three major functions: 

* Hardware memory management
* Operating system (OS) memory management
* Application memory management

Hardware memory management deals with a system's RAM and cache memory, OS memory management regulates resources among objects and data structures, and application memory management allocates and optimizes memory among programs. 

![](https://github.com/WForU/sp110b/blob/master/Mmu.png)

<h1>Linux</h1>

Linux Operating System has primarily three components : 
* **Kernel** − Kernel is the core part of Linux. It is responsible for all major activities of this operating system. It consists of various modules and it interacts directly with the underlying hardware. Kernel provides the required abstraction to hide low level hardware details to system or application programs.
* **System Library** − System libraries are special functions or programs using which application programs or system utilities accesses Kernel's features. These libraries implement most of the functionalities of the operating system and do not requires kernel module's code access rights.
* **System Utility** − System Utility programs are responsible to do specialized, individual level tasks.

![](https://github.com/WForU/sp110b/blob/master/linux_os.jpg)

<h1>Source :</h1>

* https://www.techopedia.com/definition/4768/memory-management-unit-mmu
* https://www.tutorialspoint.com/operating_system/os_linux.htm
