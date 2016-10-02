There are many tools to dump a process' memory.

# MemoScope 

MemoScope has its own module to dump process memory.
If you want to dump a :   
* 64 bit process, run MemoScope x64
* 32 bit process, run MemoScope x86. No problem if you run a 64 bit OS.

In the "Main" toolbar, click on "Process" button.

[[/img/MemoScope_MainBar_DumpProcess.png]]

# Task Manager

If your OS is 64 bit but your process is 32 bit, you must run the 32 bit version of TaskManager.
It's located in **C:\Windows\SysWOW64\taskmgr.exe**

Note: unfortunately for you, I only have the french version of Windows 7 at home so screenshots are in french.

Select your process ([[MemoDummy]]) and right click on it:

[[/img/TaskManager_French.png]]

Click on "Create a dump file" / "Créer un fichier de vidage" 

[[/img/TaskManager_French_Dumped.png]]

Then your dump file is created.


# MemoScope API

# Others
* [ProcDump](https://technet.microsoft.com/en-us/sysinternals/dd996900.aspx)
