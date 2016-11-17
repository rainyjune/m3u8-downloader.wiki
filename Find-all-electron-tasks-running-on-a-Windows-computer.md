    tasklist /fi "ImageName eq electron.exe"

Will output something like this:


    Image Name                     PID Session Name        Session#    Mem Usage
    ========================= ======== ================ =========== ============
    electron.exe                  3056 Console                    1     57,444 K
    electron.exe                  7832 Console                    1     47,700 K
    electron.exe                  2064 Console                    1     54,596 K
    electron.exe                  4388 Console                    1     78,796 K


**More:**

1. [The tasklist command manual](https://technet.microsoft.com/en-us/library/bb491010.aspx)