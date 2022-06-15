<h1>Virtual Box</h1>



Virtual Box is open-source software for virtualizing the x86 computing architecture. It acts as a hypervisor, creating a VM (Virtual Machine) where the user can run another OS (Operating System).


The Operating System where Virtual Box is called the "host" OS. The operating system running in the VM is called the "guest" OS. Virtual Box supports Windows, Linux, or macOS as its host OS. When configuring a virtual machine, the user can specify how many CPU cores, and how much RAM and disk space should be devoted the VM. When the VM is running, it can be 
"paused". System execution is frozen at that moment in time, and the user can resume using it later.



## Linux


Linux is one the virtual machine that Virtual Box support. Basically Linux is an open source OS that connect between all of your software and the physical resources that do the work. In Linux there's a system called command line, the command line is your direct access to a computer. It's where you ask software to perform hardware actions that point-and-click graphical user interfaces (GUIs) simply can't ask. 


### Command Line

```

These are the few basic command line to use in Linux
To turn off the system you can type :
- poweroff shutdown -h now
- halt -p
- reboot shutdown -r now
- whoami to show your identity

```
![](https://github.com/WForU/sp110b/blob/master/whoami.png)
```

-F is use to separate the column

df -h is to show the directory file and showing you the size, the used size, availability, and use %

```
![](https://github.com/WForU/sp110b/blob/master/df.png)
```

cat command is used to list the contents of a file on the standart output
ex : - cat > filename creates a new file
     - type cat filename | tr a-z A-Z>output.txt to convert a file to upper or lower case use

cp command to copy files from the current directory to a different directory
ex : cp images.jpg/home/username/pictures would create a copy of images.jpg from your current to the picture directory

mkdir command to make a new directory
ex : if you type mkdir Music it will create a directory called Music

```
![](https://github.com/WForU/sp110b/blob/master/mkdir.png)
```

touch command allows you to create a blank new file through the Linux command line
ex : touch /home/username/documents/web.html to create an HTML file entitled web under the documents direcotry

grep command lets you search through all the text in a given file (this command is really useful)
ex : grep blue notepad.txt will search for the word blue in the notepad file.

sudo command is short for SuperUser Do, this command enables you to perform tasks that require administrative or root permissions

```
![](https://github.com/WForU/sp110b/blob/master/sudo.png)
```

tail command will display the last ten lines of a text file
ex : tail -n filename.ext.

```

## MacOS

VirtualBox, like Parallels Desktop and VMware Fusion, lets you run Windows either in a window on your Mac desktop or in full-screen mode. It also offers a third mode called Seamless that lets you run a single Windows app in a window on your Mac desktop, or full-screen, hiding the Windows taskbar and desktop

## Source : 

-https://www.hostinger.com/tutorials/linux-commands

-https://www.computerhope.com/jargon/v/virtualbox.htm

-few of the command line is from my notes from taking Linux class
      